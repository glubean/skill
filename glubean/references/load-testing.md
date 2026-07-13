# Load Testing

Glubean runs **load tests** — concurrent, sustained traffic against an API to
measure latency percentiles, throughput, and error rate under pressure — as a
first-class primitive alongside `test`, `contract`, and `workflow`. Load plans
live in `*.load.ts` files, run with `glubean load`, and upload as `kind=load`
runs that produce a rich **LoadArtifact** (per-endpoint/step breakdown, latency
distribution, timeline, threshold pass/fail, bounded failure samples).

This is distinct from `patterns/metrics.md` (which records single-request
metrics inside a functional test). Load testing is about **aggregate behaviour
under concurrency**.

## When to use it

Suggest a load test when the user asks about: performance under load, capacity,
throughput/RPS, p95/p99 latency, "can it handle N concurrent users", soak/stress
tests, or threshold-gating perf in CI. Do **not** auto-write load tests during
normal functional/contract coverage — load is opt-in (it generates real traffic).

## Define a load plan

A load plan = a **scenario** (the workload, reused across runs) + a **runner**
(concurrency, duration, thresholds). Load APIs live under the `@glubean/sdk/load`
subpath (not the main `@glubean/sdk` entry); HTTP is `ctx.http` inside a step:

```typescript
import { loadScenario, loadRunner, feeder } from "@glubean/sdk/load";

// 1. Scenario — the steps each virtual user repeats. Steps run in order;
//    each step's requests are attributed to its endpoint + step in the report.
const shopScenario = loadScenario<{ q: string }>("shop")
  .step("browse", async (ctx) => {
    const res = await ctx.http.get("load/catalog", { searchParams: { q: ctx.input.q } });
    ctx.expect(res).toHaveStatus(200);
  })
  .step("checkout", async (ctx) => {
    const res = await ctx.http.post("load/checkout", { json: { items: [{ sku: "A1", qty: 1 }] } });
    ctx.expect(res).toHaveStatus(201);
  });

// 2. Runner — concurrency + duration + thresholds. EXPORT it so the CLI finds it.
export const shopLoad = loadRunner("shop-load", {
  scenario: shopScenario,
  concurrency: 25,                 // virtual users in flight
  duration: "20s",                 // "60s" / "2m" / ms — total run length
  rampUp: "3s",                    // optional: ramp concurrency up over this window
  feeders: { term: feeder.fromArray([{ q: "pen" }, { q: "notebook" }], { key: "q" }).roundRobin() },
  input: ({ feed }) => ({ q: (feed.term as { q: string }).q }),  // per-iteration input
  thresholds: {
    transaction: { errorRate: "<5%", p95: "<400ms" },           // whole-scenario gate
    endpoints: {
      "GET /load/catalog":  { p95: "<120ms", p99: "<400ms", errorRate: "<0.5%" },
      "POST /load/checkout": { p95: "<180ms", errorRate: "<4%" },
    },
  },
  report: { failureTraces: 10, slowTransactionSummaries: 10 },   // bounded sample caps
});
```

## LoadContext (`ctx` in a load step)

Load steps get a **LoadContext**, not the full TestContext. Kept: `http`, `vars`,
`secrets`, `session`, `expect`, `assert`, `skip`, `fail`, `log`, `warn`,
`pollUntil`, `setTimeout`. Added for load: `input` (per-iteration input from
feeders), `iteration` (`{ id, index }`), `producerSlot` (`{ id, index }`),
`now()`, `report` (checkpoint / primaryComplete), `metrics` (custom-metric
handles — see below).

**Removed** (don't fit concurrent load): `validate`, `trace`, `metric`
(singular), `action`, `event`, `getMemoryUsage`, `retryCount`. The functional
`ctx.metric()` is gone, but load has its **own** custom metrics: declare
`rate` / `trend` / `counter` from `@glubean/sdk/load`, expose them via the
runner's `metrics`, and record inside a step through `ctx.metrics.<name>` (gate
them with `thresholds.customMetric`).

## Config keys

| Key | Meaning |
|-----|---------|
| `concurrency` | Virtual users in flight |
| `duration` | Total run length (`"60s"`, `"2m"`, or ms) |
| `iterations` | Alternative to duration: fixed iteration count |
| `rampUp` | Ramp concurrency up over this window |
| `feeders` | Data providers (`feeder.fromArray/fromCsv/...`, `.roundRobin()` / `.random()`) |
| `input` | `({ feed, iteration, producerSlot }) => sceneInput` per iteration |
| `pacing.thinkTime` | Delay between steps (`"100ms"` or a distribution) |
| `thresholds` | Pass/fail gates (see below) |
| `metrics` | Custom-metric declarations (`rate` / `trend` / `counter`) exposed to `ctx.metrics` |
| `continuation` | Async continuation / backlog control: `maxOutstanding`, `maxConcurrent`, `minPollInterval`, `drainTimeout`, `onBacklogFull` (`"block-producer"` \| `"fail-iteration"`) |
| `report` | Bounded sample caps: `failureTraces`, `slowTransactionSummaries` |
| `assertions.onFailure` | `"continue"` \| `"skipRemainingSteps"` \| `"abortIteration"` |
| `abort` | `"precise"` (default) \| `"coarse"` — how a run abort reaches in-flight requests |

### Thresholds — the pass/fail gate

Thresholds turn a load run green/red (and gate CI). Scopes:

```typescript
thresholds: {
  transaction: { errorRate: "<1%", p95: "<2000ms", p99: "<4000ms", throughputPerSec: ">500" },
  endpoints: { "GET /api/foo": { p95: "<200ms", errorRate: "<0.5%" } },
  steps:     { "checkout":    { p95: "<800ms" } },
}
```

Expressions are comparison strings: `"<400ms"`, `"<5%"`, `">500"`. Each evaluated
threshold lands in the artifact's `summary.thresholds[]` with `actual` + `pass`.

Beyond `transaction` / `endpoints` / `steps`, thresholds also accept `primary`
and `endToEnd` scopes (for async-continuation workloads), `continuation` (the
continuation phase), and `customMetric` (gate a `rate`/`trend`/`counter` you
declared in `metrics`).

### Stable endpoint keys

Performance and Benchmarks group load evidence by endpoint key. Static paths are
easy, but dynamic load URLs can otherwise fragment into many literal endpoints.
When a load step hits a templated endpoint, pass the canonical endpoint through
the non-wire `context.glubeanRoute` option:

```typescript
const itemScenario = loadScenario<{ id: string }>("item")
  .step("get item", async (ctx) => {
    const res = await ctx.http.get(`items/${ctx.input.id}`, {
      context: { glubeanRoute: "GET /items/:id" },
    });

    ctx.expect(res).toHaveStatus(200);
  });
```

The endpoint key is used only by Glubean reporting; it is not sent to the system
under test. Contracts add this metadata automatically. Load scenarios are raw
runtime workloads, so declare it when you want clean per-endpoint comparisons.

## Traffic mix & table expansion

Multiple weighted scenarios in one run:

```typescript
export const mixedLoad = loadRunner("mixed", {
  scenarios: [
    loadMixEntry({ id: "checkout", scenario: checkoutScenario, weight: 70 }),
    loadMixEntry({ id: "refund",   scenario: refundScenario,   weight: 30 }),
  ],
  concurrency: 300,
  duration: "60s",
});
```

One plan per data row (e.g. per region):

```typescript
export const regionLoad = loadRunner.each(REGIONS)("region-$region", (row) => ({
  scenario: scenarioForRegion(row.region),
  concurrency: 100,
  duration: "30s",
}));
```

## Run & upload

```bash
glubean load                                   # Discover and run *.load.ts under the project
glubean load tests/load/shop.load.ts           # Run one plan file ad hoc
glubean load tests/load/                       # Run every *.load.ts under a dir ad hoc
glubean load --profile perf                    # Run the profile's named load plans (CLI ≥ 0.10.1)
glubean load --profile perf --plan checkout    # One plan from that profile's list
glubean load tests/load/ --upload              # Upload each completed load artifact
glubean load tests/load/ --upload-target tgt_abc   # Override the upload target
```

Two selection modes:

- **Ad hoc** — explicit target (`file`, `dir`, or glob).
- **Profile** (CLI ≥ 0.10.1, GLU-244) — `glubean.yaml` declares named plans in a
  top-level `load:` block; a profile opts in via `load.plans` and binds its own
  `envFile` and `upload` destination (`projectId` / `targetId` / `tokenEnv`):

```yaml
load:
  plans:
    checkout: { target: ./tests/load/checkout.load.ts }

profiles:
  perf:                     # a load-only profile needs no `suites`
    envFile: .env.staging
    load: { plans: [checkout] }
    upload: { targetId: tgt_..., tokenEnv: STAGING_GLUBEAN_TOKEN }
```

Full schema: [project-config.md](project-config.md).

The `loadRunner(...)` owns virtual-user concurrency, duration, traffic mix,
thresholds, and the emitted `LoadArtifact`. Upload flags include `--upload`,
`--upload-target <id>` (or
`GLUBEAN_TARGET_ID`, else the project default), `--token`, `--project`,
`--env-file`, `--upload-receipt-json`. In profile mode the profile's
`upload.tokenEnv` is honored the same way as `glubean run --profile` —
exclusive after `--token`, no silent `GLUBEAN_TOKEN` fallback.

See [cli-reference.md](cli-reference.md) for auth/upload details and
[ci-workflow.md](ci-workflow.md) for gating perf in CI.

## What a load run produces (LoadArtifact)

`schemaVersion: "glubean.load.v1"`. Key fields the Cloud dashboard renders:

- `summary` — `pass` (threshold verdict), `totalIterations`,
  `successfulIterations`, `failedIterations`, `errorRate`, `throughputPerSec`,
  `latency` (`{ p50, p90, p95, p99, max }` ms), `latencyDistribution[]`
  (fixed-ladder histogram), `thresholds[]` (each `{ scope, metric, expression,
  actual, pass }`), `advisories[]`.
- `endpoints[]` — per route (`routeKey`, `method`): `requestCount`, `errorRate`,
  `latency`, `throughputPerSec`, `latencyDistribution`, `statusCounts`.
- `steps[]` — per scenario step: `invocationCount`, `errorRate`, `latency`.
- `scenarios[]` — per scenario aggregate.
- `matrix[]` — scenario-step × endpoint (which endpoint each step hit).
- `timeline` — fixed-width windows over the run: `{ offsetMs, requests, errors,
  throughputPerSec, latency, iterations, peakInFlight }`.
- `samples` — bounded `failureTraces[]` (failed iterations) +
  `slowTransactions[]` (slow-but-passing), capped by `report`.

On the Cloud dashboard these surface in the target's **Performance** tab
(load-run table + run-vs-run comparison) and the **Runs** tab (per-run detail:
config, KPI cards, over-time timeline, latency histogram, per-endpoint table,
transaction breakdown, threshold table, samples).

## Performance vs Benchmarks

Both surfaces read uploaded `kind=load` evidence, but they answer different
questions:

- **Performance** — one target/source over time, plus guarded run-vs-run
  comparison inside that target. Use it for drift, baselines, capacity, and SLA
  threshold monitoring.
- **Benchmarks** — the intended cross-source comparison model: several source
  targets under the same `loadRunner` plan id. Treat it as product-surface
  dependent; if the user's Cloud does not show a Benchmarks area, direct them to
  the target's Performance tab and record the product/docs mismatch instead of
  inventing a workflow.

## Agent behavior

- **Opt-in only.** Never author load tests as part of routine coverage — they
  generate real concurrent traffic. Write one when the user asks about
  performance / capacity / throughput / latency-under-load.
- **Start small.** Default to modest `concurrency` + short `duration` (e.g. 25 /
  "20s") and let the user scale up — don't open with 1000 VUs.
- **Always set thresholds** so the run has a pass/fail verdict and can gate CI;
  base them on the user's SLOs, or propose conservative ones and ask.
- **Reuse functional knowledge.** A load scenario is the same `ctx.http` calls as
  a functional test, just without per-request assertions beyond status/shape.
- **Set stable endpoint keys** for dynamic URLs with `context.glubeanRoute` so
  Cloud does not split one endpoint across literal IDs.
- **Custom metrics use the load API, not `ctx.metric()`.** The functional
  `ctx.metric()` isn't available in a load step; declare `rate` / `trend` /
  `counter` from `@glubean/sdk/load`, wire them through the runner's `metrics`,
  record via `ctx.metrics.<name>`, and gate with `thresholds.customMetric`.
- Point the user at the **Performance** tab after `--upload` to inspect one
  target over time. Mention **Benchmarks** only when their Cloud instance exposes
  that surface and they are comparing several source targets under the same
  authored load plan.
