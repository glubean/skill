# Glubean SDK Reference

Quick reference for `@glubean/sdk` and `@glubean/browser`. For full type details, check the source via go-to-definition.

## Imports

```typescript
import { test, workflow, contract, configure, httpCase, inboundCase, definePlugin, defineSession, fromDir, fromCsv, fromJson, fromYaml, fromJsonl } from "@glubean/sdk";
import { loadScenario, loadRunner, feeder } from "@glubean/sdk/load";  // load APIs are a subpath
import { browser } from "@glubean/browser";
import type { InstrumentedPage } from "@glubean/browser";
import {
  createExtensionTest,
  resolveUnpackedExtension,
} from "@glubean/browser/chrome-extension";
import type {
  ExtensionPage,
  ExtensionSidePanelHandle,
} from "@glubean/browser/chrome-extension";
```

---

## test()

```typescript
// Quick mode
test(id: string | TestMeta, fn: (ctx: TestContext) => Promise<void>): Test

// Builder mode (multi-step)
test(id: string | TestMeta): TestBuilder

// Modifiers
test.only(...)   // Run only this test
test.skip(...)   // Skip this test
```

### TestMeta

```typescript
{
  id: string                    // Unique kebab-case ID
  name?: string                 // Human-readable name
  tags?: string | string[]      // e.g. ["smoke", "api"]
  timeout?: number              // Default 30000ms
}
```

### TestBuilder (multi-step)

```typescript
test("my-test")
  .meta({ name: "...", tags: ["api"] })
  .setup(async (ctx) => {
    return { token: "..." };         // State passed to steps
  })
  .step("step-name", async (ctx, state) => {
    // Use state from setup or previous step
    return { ...state, newData };     // Return new state (optional)
  })
  .teardown(async (ctx, state) => {
    // Always runs, even on failure — use for cleanup
  });
```

`.build()` is optional. Exported builders auto-finalize after synchronous chaining and are auto-built by the runner.

### TestBuilder control

```typescript
test("checkout")
  .step("create cart", async (ctx) => ({ cartId: "cart_1", status: "draft" }))
  .group("payment", (b) => b
    .step("quote", async (ctx, state) => ({ ...state, total: 42 }))
  )
  .condition(
    { message: "has total", predicate: async (_ctx, state) => state.total > 0 },
    (b) => b.step("pay", async (ctx, state) => ({ ...state, status: "paid" })),
    (b) => b.step("reject empty cart", async (ctx) => ctx.fail("Cart total must be positive")),
  )
  .switchOn((_ctx, state) => state.status)(
    [
      { value: "paid", then: (b) => b.step("send receipt", async (_ctx, state) => state) },
    ],
    (b) => b.step("skip receipt", async (_ctx, state) => state),
  )
  .poll("wait for fulfillment", async (ctx, state) => {
    return ctx.http.get(`/orders/${state.cartId}`).json<{ state: string }>();
  }, {
    timeout: 60000,
    every: 2000,
    until: (_ctx, res) => res.state === "fulfilled",
  });
```

Builder control APIs:

- `.use(fn)` — reusable typed step fragments
- `.group(id, fn)` — visual grouping for newly-added steps
- `.condition(spec, then, else?)` — runtime predicate branch
- `.switchOn(lens)(cases, default)` — scalar runtime switch
- `.switchCond(cases, default)` — ordered predicate runtime switch
- `.poll(name, attempt, opts)` — bounded runtime polling step

### test.each (one file = one case)

```typescript
const data = await fromDir<{ username: string }>("data/users/");

export const tests = test.each(data)(
  "user-$username",                   // $field interpolates from row
  async (ctx, row) => { ... },
);
```

### test.pick (named cases, merged files)

```typescript
const cases = await fromDir.merge<{ q: string }>("data/search/");

export const tests = test.pick(cases)(
  "search-$_pick",                    // $_pick = case name
  async (ctx, row) => { ... },
);
```

### test.extend (fixtures)

```typescript
import { test, type ExtensionFn } from "@glubean/sdk";

const pageFixture: ExtensionFn<Page> = async (ctx, use) => {
  const pg = await createPage();
  try { await use(pg); }
  finally { await pg.close(); }
};

const myTest = test.extend({ page: pageFixture });

export const t = myTest({ id: "..." }, async ({ page }) => {
  // page is available here
});
```

---

## TestContext

Every test function receives `ctx` with:

```typescript
ctx.http                              // Pre-configured HTTP client
ctx.expect(value)                     // Soft assertion (returns Expectation)
ctx.assert(condition, message?, details?)  // Hard assertion ({ actual, expected })
ctx.warn(condition, message)          // Warning (non-failing)
ctx.log(message, data?)              // Structured log
ctx.vars.require("KEY")              // Read env var (throws if missing)
ctx.secrets.require("KEY")           // Read secret (auto-redacted)
ctx.trace({ method, url, status, duration, ... })  // Record API trace
ctx.metric("name", value, { unit?, tags? })        // Record metric
ctx.validate(data, zodSchema, label?) // Schema validation — returns `T | undefined`
ctx.validate(data, zodSchema, label, { severity: "fatal" })  // aborts on failure, so it returns `T` (no `!` needed)
ctx.skip(reason?)                     // Skip test
ctx.fail(message)                     // Fail test immediately
ctx.pollUntil({ timeoutMs, intervalMs? }, fn)      // Poll until fn returns truthy
ctx.setTimeout(ms)                    // Override timeout
```

> **Not available in quick mode:** `setup()`, `step()`, `teardown()` are builder-mode-only APIs.
> If your test needs cleanup, use builder mode — see `patterns/crud.md`.

---

## HTTP Client

From `configure()` or `ctx.http`. Auto-traces requests. In real user projects,
prefer a configured client exported from a surface module so base URL, auth,
timeouts, and secrets stay centralized. Use `ctx.http` directly for scratch
probes, low-level fixtures/session/bootstrap glue, and load scenario steps
where the runner context is the intended execution surface.

```typescript
http.get(url, options?).json<T>()
http.post(url, options?).json<T>()
http.put(url, options?).json<T>()
http.patch(url, options?).json<T>()
http.delete(url, options?).json<T>()

// Also: .text(), .blob(), .arrayBuffer()
```

### Response typing

For real projects, keep API response types in a dedicated `types/` directory and import them into tests. Do not define response types inline in test files unless you are writing a tiny scratch demo.

Prefer importing shared types over inline:

```typescript
// types/directions.ts
export interface DirectionsResponse {
  status: string;
  routes: { geometry: string; distance: number }[];
}

// ✅ Shared type — reusable, stays in sync
import type { DirectionsResponse } from "../types/directions.ts";
const res = await api.get("directions/json").json<DirectionsResponse>();

// ❌ Inline type — duplicated across tests, drifts over time
const res = await api.get("directions/json")
  .json<{ status: string; routes: { geometry: string; distance: number }[] }>();
```

If `types/` does not exist yet, create it before adding more typed tests.

### Schema organization

For real projects, keep reusable Zod schemas in a dedicated `schemas/` directory and import them into tests. Do not define reusable Zod schemas inline in test files unless you are writing a tiny scratch demo.

```typescript
// schemas/directions.ts
import { z } from "zod";

export const DirectionsSchema = z.object({
  status: z.string(),
  routes: z.array(
    z.object({
      geometry: z.string(),
      distance: z.number(),
    }),
  ),
});

// tests/maps/directions.test.ts
import { DirectionsSchema } from "../schemas/directions.ts";

const data = await api.get("directions/json").json();
ctx.validate(data, DirectionsSchema, "Directions response");

// Or in one step — a client built by `configure()` takes the schema in `.json()`
// and resolves to the validated, typed value:
const directions = await api.get("directions/json").json(DirectionsSchema);
```

If `schemas/` does not exist yet, create it before adding more Zod-schema-based tests.

### Options

```typescript
{
  json: { ... },                       // JSON body (auto-serialized)
  body: formData | string,             // Raw body
  searchParams: { key: "value" },      // Query string
  headers: { "X-Custom": "value" },    // Headers
  timeout: 5000,                       // ms (default 10000, false = no timeout)
  retry: 3,                            // Retry count (or { limit, statusCodes, methods })
  throwHttpErrors: false,               // Throw on 4xx/5xx (default false)
  schema: {                             // Per-call Zod validation (any safeParse/parse schema)
    request: BodySchema,                // validates options.json before sending
    response: ResponseSchema,           // validates parsed body on .json()
    query: QuerySchema,                 // validates options.searchParams
    requestHeaders: HeadersSchema,      // validates per-call options.headers
    responseHeaders: HeadersSchema,     // validates final response headers
    // any field also accepts { schema, severity: "error" | "warn" | "fatal" }
  },
}
```

Use `schema:` for inline per-call validation. For file-level endpoint specs covering every case, use `contract.http.with()(id, { cases })` — see [patterns/contract-first.md](patterns/contract-first.md).

### Extend

```typescript
const authed = http.extend({
  headers: { Authorization: "Bearer ..." },
});
```

---

## contract.http.with()

```typescript
const userApi = contract.http.with("user", {
  client: api,
  security: "bearer",
  tags: ["users"],
  errorEnvelope: ErrorSchema,
});

// @contract
export const getUser = userApi("get-user", {
  endpoint: "GET /users/:id",
  description: "Read a user profile.",
  cases: {
    found: {
      description: "Existing user returns full profile.",
      params: { id: "u_1" },
      expect: { status: 200, schema: UserSchema },
    },
  },
});
```

Rules:

- Create a scoped instance with `contract.http.with(name, defaults)`; bare `contract.http("id", spec)` throws.
- `client` belongs in `.with()`; per-case `client` overrides are allowed for auth-boundary cases.
- Case `description` is required in HTTP cases and should describe business behavior.
- Use `expect.schema` / `expect.headers` for response validation.
- Use `given` for world-state preconditions and `verifyRules` to project opaque `verify()` logic.
- Declare per-case logical input with `httpCase(Schema)({ ... })` when `body` / `headers` / `params` / `query` depend on it — the schema is the only place the input shape is written.
- Do not put `setup` / `teardown` on cases; use `contract.bootstrap()` overlays, `defineSession()`, `workflow()`, or `test()` depending on ownership.

### httpCase

```typescript
const authorized = httpCase(z.object({ token: z.string() }))({
  description: "Valid bearer token returns caller profile.",
  headers: ({ token }) => ({ Authorization: `Bearer ${token}` }),
  expect: { status: 200, schema: ProfileSchema },
});
```

The schema is written once, in the factory call, and the case literal is checked against it — `headers: ({ tkoen }) => ...` is a compile error instead of a request that silently sends `undefined`. No hand-written input type, no explicit generics. The case also keeps its literal type, so `expect.schema` still types `res.body` in a `workflow().call(...)` / `.poll(...)` lens. Full form, including the zero-arg variant and migration from the deprecated `defineHttpCase`: [`httpCase(Schema)(spec)`](#httpcaseschemaspec--case-at-its-own-const-site).

### inboundCase

```typescript
const paymentReceived = inboundCase({
  description: "Payment provider posts a signed payment event.",
  expect: {
    bodySchema: PaymentEventSchema,
    signature: { scheme: "hmac-sha256", header: "x-signature", secretRef: "WEBHOOK_SECRET" },
    within: 60000,
  },
});
```

Inbound cases are counterparty promises. They are not runnable as standalone tests; await them with `workflow().poll(ref, { via, ... })`.

```typescript
workflow("payment-webhook")
  .setup(async () => ({ receiver, orderId: "ord_123" }))
  .poll("wait-for-payment-event", paymentWebhook.case("created"), {
    via: (s) => s.receiver,
    correlate: {
      event: (event) => event.data.object.metadata.orderId,
      state: (s) => s.orderId,
    },
    timeout: 60000,
  });
```

---

## workflow()

```typescript
export const userLifecycle = workflow({ id: "user-lifecycle", tags: ["users", "e2e"] })
  .setup(async (ctx) => ({ tenantId: ctx.vars.require("TENANT_ID") }))
  .call("create-user", createUser.case("success"), {
    in: (s) => ({ body: { tenantId: s.tenantId } }),
    out: (s, res) => ({ ...s, userId: res.body.id as string }),
  })
  .check("user-id-created", {
    expect: (w) => [w.when((s: { userId: string }) => s.userId).exists()],
  })
  .teardown(async (ctx, s) => {
    await ctx.http.delete(`/users/${s.userId}`);
  });
```

Workflow APIs:

- `.meta(...)` — workflow metadata
- `.setup(fn, { timeout?, note? })` — initial state
- `.teardown(fn, { timeout?, note? })` — cleanup
- `.call(id, contract.case("key"), { in?, out?, accept?, retry? })` — call existing contract case
- `.action(id, fn, { project?, retry? })` — arbitrary async state-producing work
- `.check(id, { expect })` or `.check(id, fn, { project? })` — declarative or imperative assertion
- `.compute(id, fn)` — pure synchronous state transform
- `.use(fragment)` — reusable typed workflow fragment
- `.group(id, fn)` — display-only grouping
- `.branch(id, { when | whenRuntime, then, else? })` — two-way branch
- `.switch(id, opts)` — converging N-way branch
- `.route(id, opts)` — terminal N-way branch
- `.poll(id, contract.case("key"), opts)` — bounded contract polling; supports inbound cases with `via`
- `.pollAction(id, fn, opts)` — bounded polling for non-contract probes
- `.build()` — optional; exported builders auto-build

`workflow.each(table)(meta, factory)` creates deterministic workflow matrices. There is no `workflow.pick()`.

---

## loadScenario() + loadRunner()

Load tests live in `*.load.ts` files — concurrent traffic with latency/throughput
thresholds. `loadScenario()` defines the per-iteration workload; `loadRunner()`
sets concurrency, duration, and thresholds. Load steps get a **LoadContext**
(`http`, `vars`, `secrets`, `expect`, `input`, `iteration`, `producerSlot`) — NOT
the full TestContext (no `ctx.metric` / `validate` / `trace` in load).

```typescript
import { loadScenario, loadRunner, feeder } from "@glubean/sdk/load";

const shop = loadScenario<{ q: string }>("shop")
  .step("browse", async (ctx) => {
    const res = await ctx.http.get("load/catalog", { searchParams: { q: ctx.input.q } });
    ctx.expect(res).toHaveStatus(200);
  });

export const shopLoad = loadRunner("shop-load", {
  scenario: shop,
  concurrency: 25,
  duration: "20s",
  rampUp: "3s",
  feeders: { term: feeder.fromArray([{ q: "pen" }], { key: "q" }).roundRobin() },
  input: ({ feed }) => ({ q: (feed.term as { q: string }).q }),
  thresholds: { transaction: { errorRate: "<5%", p95: "<400ms" } },
});
```

Run with `glubean load`. Full API (traffic mix, `loadRunner.each`, threshold
scopes, the LoadArtifact result shape) is in [load-testing.md](load-testing.md).

---

## Assertions — ctx.expect()

```typescript
// Equality
expect(x).toBe(y)
expect(x).toEqual(y)

// Truthiness
expect(x).toBeTruthy()
expect(x).toBeFalsy()
expect(x).toBeNull()
expect(x).toBeUndefined()
expect(x).toBeDefined()

// Numeric
expect(n).toBeGreaterThan(5)
expect(n).toBeGreaterThanOrEqual(5)
expect(n).toBeLessThan(10)
expect(n).toBeLessThanOrEqual(10)
expect(n).toBeWithin(1, 10)

// Strings & collections
expect(s).toContain("sub")
expect(s).toMatch(/regex/)
expect(s).toStartWith("pre")
expect(s).toEndWith("suf")
expect(arr).toHaveLength(3)

// Objects
expect(obj).toMatchObject({ key: "val" })
expect(obj).toHaveProperty("path.to.key", expectedValue?)
expect(obj).toHaveProperties(["a", "b"])

// HTTP responses
expect(res).toHaveStatus(200)
await expect(res).toHaveJsonBody({ key: "val" })
expect(res).toHaveHeader("content-type", /json/)

// Modifiers
expect(x).not.toBe(y)                // Negate
expect(x).toBe(y).orFail()           // Hard fail (stop test)

// Custom
expect(x).toSatisfy(v => v > 0)
expect(x).toBeType("string")
```

---

## configure()

File-level setup. Binds env vars, creates HTTP client, registers plugins.

```typescript
const { http, vars, secrets } = configure({
  vars: { user: "{{GITHUB_USER}}" },    // {{KEY}} → resolved from .env
  secrets: { token: "{{API_KEY}}" },   // {{KEY}} → resolved from .env.secrets
  http: {
    prefixUrl: "{{BASE_URL}}",         // {{KEY}} → resolved at runtime
    headers: {
      Authorization: "Bearer {{API_KEY}}",  // {{var}} interpolation
      Accept: "application/json",
    },
    timeout: 15000,
    retry: 2,
  },
});

// vars.user → reads process.env.GITHUB_USER
// secrets.token → reads from .env.secrets
// http → pre-configured client with base URL + auth headers
```

### With plugins

```typescript
const { http, chrome } = configure({
  http: { prefixUrl: "{{BASE_URL}}" },
  plugins: {
    chrome: browser({ launch: true, launchOptions: { headless: true } }),
  },
});
```

### defineClientFactory() — per-file client

For sharing a client across tests in one file via `configure({ plugins })`:

```typescript
import { configure, defineClientFactory } from "@glubean/sdk";

const myClient = defineClientFactory((runtime) => {
  const apiKey = runtime.requireSecret("MY_KEY");
  return {
    doSomething: () => { ... },
  };
});

const { myClient: instance } = configure({
  plugins: { myClient },
});
```

### definePlugin() + installPlugin() — global matchers / protocols

For shipping an npm plugin that registers matchers, protocol adapters, or one-time setup:

```typescript
// my-plugin/src/index.ts
import { definePlugin } from "@glubean/sdk";
export default definePlugin({
  name: "@me/my-plugin",
  matchers: { toBeMyThing(actual) { return { pass: ..., message: () => "..." }; } },
  contracts: { myproto: myprotoAdapter },
  setup() { /* optional one-time hook */ },
});
```

Consumers must install it in `glubean.setup.ts` at the project root:

```typescript
// glubean.setup.ts
import { installPlugin } from "@glubean/sdk";
import myPlugin from "@me/my-plugin";
await installPlugin(myPlugin);
```

The manifest has no effect until `installPlugin` runs. `glubean.setup.ts` is discovered and run exactly once per process by CLI / MCP / VSCode before any test file or `.contract.ts` loads.

---

## Data Loading

```typescript
// Directory: one JSON/YAML file = one row
const rows = await fromDir<T>("data/users/");
// Returns: [{ username: "alice", _name: "alice", _path: "data/users/alice.json" }, ...]

// Directory: merge shared + *.local.json overrides
const cases = await fromDir.merge<T>("data/search/");
// Returns: { "case-name": { q: "test", min: 5 }, ... }

// Directory: concatenate arrays from files
const items = await fromDir.concat<T>("data/items/");

// CSV
const rows = await fromCsv<T>("data/file.csv");
const rows = await fromCsv<T>("data/file.tsv", { separator: "\t" });
const rows = await fromCsv<T>("data/file.csv", { headers: false }); // numeric keys

// YAML
const rows = await fromYaml<T>("data/file.yaml");
const rows = await fromYaml<T>("data/nested.yaml", { pick: "data.testCases" }); // dot-path to array

// JSONL (one JSON object per line)
const rows = await fromJsonl<T>("data/file.jsonl");
```

### Data file conventions

- `data/` directory at project root
- Prefer bare `data/...` paths for shared project data
- `shared.json` for committed defaults
- `*.local.json` for personal overrides (gitignored)
- Each JSON or YAML file in `fromDir()` becomes one test case; filename = case name (default extensions: `.json`, `.yaml`, `.yml`)

---

## defineSession()

Define session setup/teardown for cross-file state sharing. Place in `session.ts` at your test root — the runner auto-discovers it.

```typescript
import { defineSession } from "@glubean/sdk";

export default defineSession({
  async setup(ctx) {
    const { access_token } = await ctx.http
      .post("/auth/login", {
        json: { user: ctx.vars.require("USER"), pass: ctx.secrets.require("PASS") },
      })
      .json<{ access_token: string }>();
    ctx.session.set("token", access_token);
  },
  async teardown(ctx) {
    await ctx.http.post("/auth/logout", {
      headers: { Authorization: `Bearer ${ctx.session.get("token")}` },
    });
  },
});
```

In tests, read session values with `ctx.session.require("key")` or `ctx.session.get("key")`.

---

## Browser Plugin (@glubean/browser)

### Setup

```typescript
// config/browser.ts
import { test, configure } from "@glubean/sdk";
import { browser } from "@glubean/browser";
import type { InstrumentedPage } from "@glubean/browser";

export const { chrome } = configure({
  plugins: {
    chrome: browser({
      launch: true,
      launchOptions: { headless: true },
      baseUrl: "{{APP_URL}}",           // {{KEY}} → resolved from .env
      screenshot: "on-failure",        // "off" | "on-failure" | "every-step"
      networkTrace: true,              // Auto-capture HTTP traces
    }),
  },
});

export const browserTest = test.extend({
  page: async (ctx, use) => {
    const pg = await chrome.newPage(ctx);
    try { await use(pg); }
    finally { await pg.close(); }
  },
});
```

### Unpacked Chrome extensions and native Side Panel (`@glubean/browser` >= 0.12.0)

`createExtensionTest({ extensions, ...browserOptions })` returns an
extension-aware test fixture and `ExtensionBrowser`. Its pages expose
extension-only capabilities as `ExtensionPage["extension"]`.

```typescript
const extension = resolveUnpackedExtension("apps/extension/dist");
const { test: extensionTest } = createExtensionTest({
  extensions: extension.path,
  baseUrl: "{{APP_URL}}",
});

export const nativeSidePanel = extensionTest(
  {
    id: "native-side-panel",
    description:
      "The toolbar action opens the declared native Side Panel and its handle closes cleanly.",
    tags: ["browser", "extension"],
    requires: "browser",
  },
  async (ctx) => {
    await ctx.page.goto("/sidepanel-fixture");

    const panel: ExtensionSidePanelHandle =
      await ctx.page.extension.sidePanel.open({
        extension: { path: extension.path },
        timeout: 10_000,
      });

    ctx.expect(await panel.page.title()).toBe(
      "Extension Side Panel",
      "the toolbar action opens the declared native Side Panel document",
    );
    await panel.close({ timeout: 10_000 });
    ctx.expect(await ctx.page.extension.sidePanel.current({
      extension: { path: extension.path },
    })).toBe(
      null,
      "closing the Side Panel handle leaves no matching active panel",
    );
  },
);
```

- `open(options?)` triggers the real extension toolbar action and returns the
  matching native panel handle.
- `current(options?)` returns the matching active handle or `null` without
  triggering the action.
- `handle.page` is a raw Puppeteer `Page`; `handle.close(options?)` is
  idempotent and waits until that panel page is no longer active.
- `extension` may select by id, name, or unpacked path; `pagePath`, `timeout`,
  and `interval` refine discovery.

For setup, proof boundaries, and a complete test, read
[patterns/browser.md](patterns/browser.md).

### Page API

```typescript
// Navigation
await page.goto("https://example.com");
await page.goto("/relative");          // Uses baseUrl

// Interaction
await page.click("#button");
await page.clickAndNavigate("#link");   // Click + wait for navigation
await page.type("#input", "text");
await page.fill("#input", "value");     // Clear + type
await page.select("#dropdown", "option-value");
await page.hover("#element");
await page.press("Enter");
await page.upload("#file-input", "./path/to/file");

// Assertions (soft-fail, auto-waiting with timeout)
await page.expectText("#msg", "Welcome");
await page.expectText("#msg", /pattern/);
await page.expectURL("/dashboard");
await page.expectVisible(".success");
await page.expectHidden(".loading");

// DOM queries
const text = await page.textContent("#el");
const visibleText = await page.innerText("#el");
const value = await page.inputValue("#input");
const visible = await page.isVisible("#el");

// Evaluate JS in browser
const count = await page.evaluate(() => document.querySelectorAll("li").length);

// Screenshots
await page.screenshot();               // Auto-saved as artifact

// Wait
await page.waitForURL("/target");

// Locator (auto-waiting)
await page.locator("#btn").click();
await page.locator("#input").fill("text");
```

---

## Contract API

For full contract authoring workflow: [patterns/contract-first.md](patterns/contract-first.md). For the v10 attachment model (Needs / overlays / dispatch): [patterns/attachment-model.md](patterns/attachment-model.md). This section is signature lookup only.

### `contract.http.with(name, defaults)` — scoped contract instance

Creates a reusable factory that binds a protocol name, client, and optional auth/tags. Required entry point — bare `contract.http("id", spec)` throws at runtime.

```typescript
const userApi = contract.http.with("user", {
  client: api,
  security: "bearer",   // | "basic" | { type: "apiKey", name, in } | { type: "oauth2", flows } | null
  tags: ["users"],
  extensions: { "x-owner": "platform-team" },
});
```

Returns a function `(id, spec) => Test[]`.

### `contract.http(id, spec)` — legacy (deprecated)

Bare `contract.http()` is removed. Use `contract.http.with()` and call the returned factory. Bare calls throw at runtime; the SDK does not auto-recover.

### `workflow(idOrMeta)` — lifecycle verification

Composes existing contract cases into a workflow. State flows through pure synchronous `in` / `out` callbacks; async work goes in `.action()`, synchronous transforms go in `.compute()`, and assertions go in `.check()`.

```typescript
workflow("user-lifecycle")
  .meta({ description: "...", tags: ["e2e"] })
  .call("create-user", createUser.case("success"), { out: (_s, res) => ({ userId: res.body.id }) })
  .call("read-user", getUser.case("success"),      { in: (s) => ({ params: { id: s.userId } }) })
  .call("delete-user", deleteUser.case("success"), { in: (s) => ({ params: { id: s.userId } }) });
```

Full reference in [docs: sdk/workflow](docs-index.md).

### `httpCase(Schema)(spec)` — case at its own const site

The case's logical input schema goes in the first call; the case literal goes in the second and is type-checked against it. Use it whenever the case has runtime input.

```typescript
const authorized = httpCase(z.object({ token: z.string() }))({
  description: "Valid bearer token returns the caller's profile.",
  // `input` is { token: string } — inferred from the schema, never annotated.
  headers: ({ token }) => ({ Authorization: `Bearer ${token}` }),
  expect: { status: 200, schema: ProfileSchema },
});

// Then reference shorthand inside the contract:
export const getMe = userApi("get-me", {
  endpoint: "GET /me",
  cases: { authorized },   // shorthand — no `: { ... }` inline body
});
```

- **The schema is written once.** No hand-written duplicate input type, no explicit generics — `httpCase` infers the input type from the schema value.
- **Drift guard on all four function-valued action fields** (`body` / `pathParams` / `query` / `headers`): destructuring a key that isn't on the schema is a compile error, not a silently `undefined` request field.
- **Typed flow `res.body`.** The case keeps its literal type, so `expect.schema` types `res.body` inside a `workflow().call(...)` / `.poll(...)` `out` lens.
- **One declaration site for `needs`** — the factory argument. A `needs` schema inside the case literal is both a compile error and a runtime error. (An explicit `needs: undefined` is tolerated; it declares nothing.)
- **No logical input?** Call it with no argument: `httpCase()({ ... })`. Same case-shape check, nothing attached.
- **`verify(ctx, res)`'s `res` is NOT inferred from `expect.schema`.** Annotate it when you want it typed: `verify: async (ctx, res: z.infer<typeof ProfileSchema>) => { ... }`. The schema still validates the response at runtime.

**Migrating off the `defineXCase` factories** — one move, all four protocols. `defineHttpCase` (deprecated at `@glubean/sdk` 0.13.0) and `defineGraphqlCase` / `defineGrpcCase` / `defineBrowserCase` (deprecated at 0.14.0, each in its own protocol package) all migrate the same way: move the `needs` schema expression verbatim into the factory argument, then delete the `needs` key and the explicit generics.

```typescript
// before
const authorized = defineHttpCase<{ token: string }>({
  description: "Valid bearer token returns the caller's profile.",
  needs: z.object({ token: z.string() }),
  headers: ({ token }) => ({ Authorization: `Bearer ${token}` }),
  expect: { status: 200, schema: ProfileSchema },
});

// after
const authorized = httpCase(z.object({ token: z.string() }))({
  description: "Valid bearer token returns the caller's profile.",
  headers: ({ token }) => ({ Authorization: `Bearer ${token}` }),
  expect: { status: 200, schema: ProfileSchema },
});
```

The same two edits apply to `graphqlCase` / `grpcCase` / `browserCase` (below). In every protocol the runtime output is value-identical, so projections and `canonicalHash` do not move. The deprecated factories also erased the response type, so migrated code can drop any `Schema.parse(res.body)` / `as` cast that existed only to recover it in a workflow `out` lens.

### `graphqlCase` / `grpcCase` / `browserCase` — same shape, protocol specifics

Since 0.14.0 every protocol has the curried factory, with the same mechanics as `httpCase`: schema written once, drift guard on the action fields, literal type preserved, `needs` inside the case literal rejected, zero-arg form for no logical input. Only the action fields and the escape hatches differ.

**Import each one from its own protocol package** — `graphqlCase` from `@glubean/graphql`, `grpcCase` from `@glubean/grpc`, `browserCase` from `@glubean/browser`. Only `httpCase` lives in `@glubean/sdk`; importing the other three from there is a TS2305 "has no exported member".

**One exception to "literal type preserved":** `browserCase` restates `steps` as `BrowserStep<Needs, PageType>[]`, so step literals — a step's `id`, for instance — widen to `string`. That is the price of inferring the page type; every other property keeps its literal type, and nothing at runtime reads the step literals.

```typescript
import { graphqlCase } from "@glubean/graphql";

const byId = graphqlCase(z.object({ token: z.string(), userId: z.string() }))({
  description: "Fetches a user by authenticated id",
  query: "query User($id: ID!) { user(id: $id) { id name } }",
  variables: ({ userId }) => ({ id: userId }),                      // drift-guarded
  headers: ({ token }) => ({ Authorization: `Bearer ${token}` }),   // drift-guarded
  expect: { httpStatus: 200, errors: "absent" },
});
```

```typescript
import { grpcCase } from "@glubean/grpc";

const greet = grpcCase(z.object({ name: z.string() }))({
  description: "Greets the requested user",
  request: ({ name }) => ({ name }),   // `request` / `metadata` are drift-guarded
  expect: { statusCode: 0 },
});
```

```typescript
import { browserCase } from "@glubean/browser";

const signIn = browserCase(z.object({ email: z.email() }))({
  description: "Valid credentials land on the dashboard",
  client: chrome,   // pins the page type for a case defined at its own const site
  steps: [
    {
      id: "fill",
      intent: "type the email into the sign-in form",
      // `input` comes from the schema; `page` from the client (see below).
      action: async (page, { email }) => { await page.fill('input[type="email"]', email); },
    },
  ],
  expect: [{ id: "url-dashboard", url: { path: "/dashboard" } }],
});
```

Protocol specifics worth knowing:

- **graphql** — the drift guard covers `variables` / `headers`; `Vars` / `Res` resolve from the case literal instead of hand-written generics.
- **grpc** — the drift guard covers `request` / `metadata`. A STATIC `request` must be a plain message object: function values, `async` builders, and primitives are rejected by design (each one silently produced a corrupt request before). The cost of that guard: a message with a field literally named `apply`, `call`, `bind`, or `then` cannot go through `grpcCase` — that shape keeps the deprecated `defineGrpcCase<Needs, Req, Res>` as its escape hatch.
- **browser** — a step's `action(page, input)` gets `input` from the schema. The `page` type has exactly two routes: the case's own `client` (as above), or — when the case is written INLINE inside the contract literal — the enclosing `contract.browser.with("x", { client })`. A standalone, client-less case falls back to `InstrumentedPage` — perfectly fine for the vast majority of journeys — and annotating the `action`'s `page` parameter more narrowly cannot recover a wider type (parameter contravariance). **Known gap:** a client passed on the contract SPEC (`journeys("id", { client, cases })`) does NOT type the pages even for an inline case — pass it to `.with(...)` instead; a case-level client types only that case and cannot widen the contract it sits in. Keep `defineBrowserCase<Input, ExtensionPage>` only when all three hold together: the case lives outside the contract literal, carries no `client` of its own, AND needs a non-default page type (e.g. `page.extension.sidePanel`).
- **graphql / grpc `verify`** — do NOT annotate `res` there. Its type is contract-level, so a narrowed parameter makes the case unassignable to the contract's `cases`; narrow `res.data` / `res.message` inside the body instead. (`httpCase` is the opposite — annotate it, see above.)

See [patterns/attachment-model.md](patterns/attachment-model.md) for the overlay and runner input flow.

### `contract.bootstrap(caseRef, attachment)` — overlay registration

Registers a setup/cleanup overlay for a contract case. Lives in `*.bootstrap.ts` files, eagerly loaded by the harness before any test discovery.

```typescript
// me.bootstrap.ts (sibling of me.contract.ts)
import { contract } from "@glubean/sdk";
import { getMe } from "./me.contract.ts";

// Plain-function form
export const meAuthorizedOverlay = contract.bootstrap(
  getMe.case("authorized"),
  async (ctx) => {
    const res = await ctx.http.post(/* login */).json<...>();
    ctx.cleanup(/* logout / fixture cleanup */);
    return { token: res.accessToken };  // matches case `needs` shape
  },
);

// Structured form (with bootstrap-json params support)
export const meAttachOverlay = contract.bootstrap(
  getMe.case("requiresAttachment"),
  {
    params: z.object({ username: z.string(), password: z.string() }),
    run: async (ctx, { username, password }) => { /* ... */ },
  },
);
```

Full mechanics, including §5.1 dispatch and §6.3 runnability table: [patterns/attachment-model.md](patterns/attachment-model.md).

### `runCase()` — programmatic single-test entry

```typescript
import { runCase } from "@glubean/runner";

const result = await runCase({
  filePath: "me.contract.ts",
  testId: "auth.me.authorized",
  sharedConfig: { /* ... */ },

  // One of these (mutually exclusive):
  input: { token: "..." },              // explicit input — overlay skipped
  bootstrapInput: { username: "...", password: "..." },  // overlay params
  forceStandalone: true,                // debug bypass for requireAttachment
});
```

CLI equivalents: `--input-json`, `--bootstrap-json`, `--force-standalone`. See [patterns/runner-input.md](patterns/runner-input.md).

---

## CLI Commands

```bash
glubean run                            # Run all tests
glubean run tests/api/                 # Run specific directory
glubean run tests/api/health.test.ts   # Run single file
glubean run --filter smoke             # Filter by tag
glubean run --upload                   # Upload results to Cloud
glubean run --upload --tag ci          # Tag the run

# Data-driven (test.pick) — see patterns/data-driven.md
glubean run --pick all                 # Run every key (default is random-pick-1)
glubean run --pick keyA,keyB           # Run specific keys
glubean run --pick 'us-*'              # Glob pattern

# Attachment-model channels — see patterns/runner-input.md
glubean run --filter X --input-json '<JSON>'      # Explicit input bypass
glubean run --filter X --bootstrap-json '<JSON>'  # Overlay params
glubean run --filter X --force-standalone         # Debug bypass for requireAttachment
```

---

## Project Structure Convention

```
config/              # Shared HTTP clients, browser fixtures, plugin configs
  api.ts             # configure() for API under test
  browser.ts         # browser plugin + browserTest fixture
tests/
  api/               # API integration tests
  e2e/               # Browser end-to-end tests
data/                # Test data files (JSON, CSV, YAML)
glubean.yaml         # Config: suites + profiles + defaults (redaction, thresholds)
.env                 # Public variables (BASE_URL, APP_URL, GLUBEAN_PROJECT_ID)
.env.secrets         # Credentials (API_KEY, GLUBEAN_TOKEN) — gitignored
package.json         # npm deps + scripts
AGENTS.md            # AI agent instructions
```
