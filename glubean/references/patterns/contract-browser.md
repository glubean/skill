# contract.browser — journey contracts (Mode A runtime + Mode B agent QA)

> One declarative browser-journey contract, two ways to consume it. Authoring a
> `contract.browser` is standard glubean work (like `contract.http`); this guide
> is what the skill teaches. See also [browser.md](browser.md) (the lower-level
> `browser()` page-automation client that Mode A drives).

## What it is

One declarative browser-journey contract, two ways to consume it (proposal `contract-browser-two-tier.md`):

- **Mode A (`glubean run`)** — the runner replays each step's `action` with `@glubean/browser`, freezes an
  evidence window (network trace + console + screenshots + terminal URL), and judges `expect` **authoritatively**.
- **Mode B (agent self-QA)** — an agent reads `intent` + `expect` + `agentNotes`, drives its own browser, and
  self-checks each `expect` with evidence. Judgement is **referential**, output is the fixed `agent-qa-report/v1`.

Same spec feeds both. Authoring the contract is standard (like contract.http).

## Wiring a project

```ts
// glubean.setup.ts  (project root — the runner auto-discovers + bootstraps it)
import { installPlugin } from "@glubean/sdk";
import browserPlugin from "@glubean/browser";
await installPlugin(browserPlugin);       // registers contract.browser (Mode A adapter)

// surfaces/dashboard-ui.ts
import { configure, contract } from "@glubean/sdk";
import { browser } from "@glubean/browser";
const { chrome } = configure({ plugins: { chrome: browser({ launch: true, baseUrl: "BASE_URL" }) } });
export const dashboardUI = contract.browser.with("dashboardUI", {
  client: chrome,                         // the Mode A executor (resolved GlubeanBrowser)
  baseUrl: "https://app.staging.glubean.com", // projection/display only; navigation uses the client baseUrl
  feature: "dashboard",
  tags: ["dashboard", "staging"],
});
```

`browser()` (the client, via `configure`) and `browserPlugin` (the adapter, via `installPlugin`) are TWO
separate install paths — you need both for Mode A.

When the scoped client comes from `browser({ launch: true, extensions })`,
each `contract.browser` step action infers `ExtensionPage` at authoring and
typecheck time. The Mode A runtime can call
`page.extension.sidePanel.open()` / `current()` and close the returned handle.
The handle's `page` is a separate raw Puppeteer page, outside the host page's
single-page evidence window; assert panel UI imperatively in the action.
Declarative `expect[]` does not yet judge extension-owned panel pages.
Extension-backed clients launch visible Chrome, so mark these cases
`requires: "browser"` and run them with `--include-browser`; see
[case-execution.md](case-execution.md) and [browser.md](browser.md).

## Contract shape

```ts
import { dashboardUI } from "../surfaces/dashboard-ui.ts";
import { browserCase } from "@glubean/browser";
import { signInEmail } from "./auth.contract.ts";   // reuse the contract.http case

export const loginJourney = dashboardUI("auth.login.journey", {
  entry: "/login",
  feature: "auth",
  agentNotes: [                              // Mode B attention (spec-external coverage); NOT in the hash
    "watch login/dashboard layout overlap",
    "watch for double-submit on the sign-in button",
  ],
  cases: {
    happyPath: browserCase(z.object({ email: z.email() }))({   // schema types action(page, input)
      description: "valid creds land on the dashboard and trigger the backend sign-in",
      steps: [
        { id: "open",   intent: "open /login, wait for the form",
          action: async (page) => { await page.goto("/login", { waitUntil: "domcontentloaded" }); } },
        { id: "fill",   intent: "type email {{input.email}} and password; don't click OAuth",
          action: async (page, input, ctx) => {
            await page.fill('input[type="email"]', input.email);
            await page.fill('input[type="password"]', ctx.secrets.require("TEST_LOGIN_PASSWORD"));
          } },
        { id: "submit", intent: "submit and wait for the redirect off /login",
          action: async (page) => { await page.click('button[type="submit"]');
                                    await page.waitForURL(/\/(?!login)/, { timeout: 20_000 }); } },
      ],
      // Fixed questionnaire — stable ids. P1 vocabulary: url / dom / calls / console.
      expect: [
        { id: "url-dashboard", url: { path: ["/", "/dashboard"], notPath: "/login" } },
        { id: "dom-welcome",   dom: { visible: { role: "heading", name: "Welcome back" }, containsText: "Welcome back" } },
        { id: "calls-signin",  calls: signInEmail.case("validStagingCredentials") },   // ← killer feature
        { id: "console-clean", console: { errors: 0, allow: ["favicon"] } },           // allow = noise substrings
      ],
      screenshot: "final",                   // "final" | "each-step" | "on-failure"
      verify: (ctx, evidence, input) => {    // escape hatch over the frozen evidence; input = logical needs
        const signin = evidence.network.find((r) => r.url.endsWith("/api/auth/sign-in/email"));
        ctx.expect(signin?.status).toBe(200);
      },
    }),
  },
});
```

### Case typing (`browserCase`, `@glubean/browser` 0.14.0)
- `browserCase(Schema)({ ... })` declares the case's logical input ONCE, in the factory call. A `needs` key
  inside the case literal is a compile error and a runtime error. No logical input → zero-arg `browserCase()`.
- The schema types every step's `action(page, input, ctx)` — destructuring a key that isn't on it is a compile
  error, the same drift guard `httpCase` gives contract.http cases.
- **The page type comes from the client**, by exactly two routes: (1) the case's own `client`, or (2) the
  enclosing `contract.browser.with("x", { client })` — which only reaches the case when the case is written
  **inline in the `cases` literal**, as in the example above. A case hoisted to its own `const` with no
  `client` of its own falls back to `InstrumentedPage` — fine for an ordinary journey, so keep using
  `browserCase` there; only an extension-backed journey has to stay inline or carry `client:` itself.
- **Known gap:** a client passed on the contract SPEC — `dashboardUI("id", { client: chrome, cases })` — does
  NOT type the pages, inline case or not; put it on `.with(...)`. A case-level client types only that case and
  cannot widen the contract it sits in.
- **Escape hatch — three conditions at once:** the case lives outside the contract literal, carries no `client`
  of its own, AND needs a non-default page type such as `ExtensionPage` (`page.extension.sidePanel`). Only then
  keep the deprecated `defineBrowserCase<Input, ExtensionPage>`; annotating the `action`'s `page` parameter more
  narrowly cannot recover the type (parameter contravariance rejects it). Satisfy any one of the three
  differently — inline it, give it a `client`, or accept `InstrumentedPage` — and `browserCase` is the answer.

### Field rules
- `action` OPTIONAL. A step with no action → Mode A marks the whole case **unimplemented** and skips it (a
  visible debt in the projection); Mode B is unaffected (`intent` is its instruction). Empty `steps: []` is
  runnable (page-load contract: open `entry`, judge url/dom/console).
- `intent` is in the canonical hash (journey semantic identity). `action` / `agentNotes` are NOT.
- `expect` variants (exactly one kind per entry, stable `id`):
  - `url: { path?: string|string[]; pattern?: string; notPath?: string|string[] }` — terminal URL.
  - `dom: { visible?: Locator; absent?: Locator; containsText?: string }` — `absent` = ZERO matches (a
    hidden-but-present element FAILS). Locator = `{ role, name?, text?, label?, testId?, selector? }`.
  - `calls: httpContract.case("key")` — asserts the journey triggered that contract.http case (§3.1: method +
    normalized `:param` path template + status + atLeastOnce + best-effort response-schema; body absent/truncated
    → `unverified`, NOT a fail; unknown caseKey → fail loudly).
  - `console: { errors?: number; allow?: string[] }` — product-domain console/uncaught errors count; `allow`
    substrings (message or source) mark third-party/resource noise.

## Mode B execution discipline (proposal §2.3) — agent QA
1. Execute `steps` in order; `intent` is an instruction, not a suggestion. Resolve `{{secret:...}}` from local creds.
2. After the journey, self-check EVERY `expect` — each verdict MUST carry evidence (screenshot / network line /
   DOM excerpt). No bare pass.
3. `agentNotes` → spec-external findings go to `extraFindings` only (never affect an `expect` verdict).
4. Output MUST be the `agent-qa-report/v1` schema (not prose), tagged `provenance: agent-judged`.

## Output contract (proposal §2.4 / agent-qa-report-v1.md)
Every round emits the same schema: `expect[]` answered one-by-one (missing answer = report INVALID =
automation failure), `steps[]` (completed step needs ≥1 evidence), `extraFindings[]` (empty array is valid),
`contractRevision` (aligns cross-round diffs). **Network evidence for `calls` = method+url+status only; NO
request/response body** (secret carrier; body schema is the runtime judge's job — §3).

## extraFindings exit pipeline (proposal §2.6 / agent-finding-v1.md)
Capture → cross-round dedup → Linear (steward taxonomy, `source:agent` + `awaiting-owner`, ≤10 open circuit
breaker) → ratchet up into a contract `expect`/case after a fix. extraFindings is the nursery for new `expect`s.

## Secret stance (proposal §5-③ — WRITE INTO SKILL)
Mode B agents genuinely operate the browser, so the password DOES enter agent context — this is inherent, not
solvable by tooling. **Only dedicated low-sensitivity test credentials** (e.g. a shared dogfood staging account)
may run Mode B. **High-sensitivity credential journeys go Mode A only.** Secrets/tokens must NEVER appear in any
report field (email may). The runner redacts network bodies downstream; Mode B evidence stays method+url+status.

## Failure semantics (four-way — proposal §2.6)
| situation | meaning |
|---|---|
| Mode A `expect` fail | authoritative test failure (assertion-tier) |
| Mode B `expect` fail | agent-attested finding (not a test failure) |
| Mode B report invalid (missing answer / no evidence / bad schema) | automation failure |
| Mode B blocked | QA incomplete |
