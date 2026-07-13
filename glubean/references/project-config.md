# Project Config — `glubean.yaml` v1

The single source of project configuration (docs/06 consolidation: the legacy
`package.json` `glubean` field is gone). `glubean init` generates a working
default — read this when the user wants to UNDERSTAND or CUSTOMIZE it: add a
profile, wire an env file, target Cloud uploads, or register load plans.
Credential VALUES never live here (rule 14 / `upload.tokenEnv` is a var *name*).

## Shape at a glance

```yaml
version: 1

defaults:                 # merged into every profile first
  envFile: .env           # per-profile envFile overrides this
  selection: { excludeTags: [manual] }
  execution: { timeoutMs: 30000 }
  reporters: { console: detailed }
  redaction: { replacementFormat: simple }
  thresholds: { http_duration_ms: { p95: 800 } }   # per-profile overrides per metric

suites:                   # WHERE runnable items live
  tests:
    target: ./tests       # file, dir, or glob
    kinds: [test]         # what to extract from target
  contracts:
    target: ./contracts
    kinds: [contract, flow]   # authored workflow() specs are discovered as `flow`

profiles:                 # named run plans — `glubean run --profile <name>`
  local:
    suites: [tests, contracts]
    selection:            # tags / excludeTags / filter / pick / tagMode
      tags: [smoke]
      excludeTags: [manual]
    execution: { failFast: true, concurrency: 2 }
  staging:
    suites: [contracts]
    envFile: .env.staging # this profile binds its own env file
    upload:               # per-profile Cloud destination
      projectId: prj_...
      targetId: tgt_...
      tokenEnv: STAGING_GLUBEAN_TOKEN   # env var NAME, never a token value
  ci:
    suites: [tests, contracts]
    reporters:
      junit: .glubean/results/junit.xml
      resultJson: .glubean/results/ci.result.json
  perf:                   # a load-only profile needs no `suites`
    envFile: .env.staging
    load: { plans: [checkout] }         # references top-level load.plans
    upload: { targetId: tgt_..., tokenEnv: STAGING_GLUBEAN_TOKEN }

load:                     # named load plans (CLI ≥ 0.10.1, GLU-244)
  plans:
    checkout: { target: ./tests/load/checkout.load.ts }

projections:              # declarative artifacts — `glubean contracts --projection <name>`
  contracts:
    openapi:
      suite: contracts    # or explicit `target:` path (mutually exclusive)
      format: openapi     # openapi | md-outline | json | registered kind
      title: My API
      output: reports/projections/openapi.json

mcp:                      # read by @glubean/mcp, not the run path
  trace:
    keepRequestHeaders: [content-type]
    keepResponseHeaders: [content-type, x-request-id]
```

## Field notes (the non-obvious ones)

- **`suites` vs `profiles`** — suites define *where* items are; profiles define
  *which* suites run, with what selection/execution/reporters/upload/env. One
  suite can appear in many profiles.
- **`selection.excludeTags`** is always-OR — any match drops the case,
  independent of `tagMode`. `tagMode` (`or`|`and`, default `or`) governs
  positive `tags` only.
- **`profiles.<name>.envFile`** binds an env file to the profile without a
  sticky env switch — read by both `glubean run --profile` and
  `glubean load --profile`. Falls back to `defaults.envFile`, then `.env`.
- **`upload` is per-profile** so different profiles can target different Cloud
  projects. `tokenEnv` is exclusive when set (after `--token`) — it does NOT
  silently fall back to `GLUBEAN_TOKEN`. Resolution order:
  [cloud-onboarding.md](cloud-onboarding.md).
- **`load` is a top-level block, not a suite kind** — load's execution model
  (child-process runner, LoadArtifact output) is deliberately separate from the
  run path. Profiles opt in via `load.plans: [name, ...]`; run with
  `glubean load --profile <name>` (optionally `--plan <name>` for one plan).
  A profile without a `load:` block is not load-capable.
- **`projections.contracts.<name>`** gives `glubean contracts --projection
  <name>` a declared output — suite or explicit target, format, output path.
  Multiple named projections = multi-surface OpenAPI from one repo.
- **Config merge chain**: defaults → profile → CLI flags. With `--config
  <files>`, files merge left-to-right instead of the automatic lookup.

## Where things do NOT go

- Tokens/passwords → `.env.secrets`, referenced by NAME (`tokenEnv`,
  `{{KEY}}`). A token value in committed yaml is a leak.
- Endpoint/case inventories → `contracts/` (rule 17), not yaml, not GLUBEAN.md.
- Business rules → `GLUBEAN.md`.

## See also

- [cloud-onboarding.md](cloud-onboarding.md) — token setup + first upload.
- [ci-workflow.md](ci-workflow.md) — the `ci` profile in CI, JUnit/result
  artifacts.
- [patterns/multi-env.md](patterns/multi-env.md) — env file conventions the
  profiles bind to.
- [load-testing.md](load-testing.md) — authoring `.load.ts` plans the `load:`
  block references.
