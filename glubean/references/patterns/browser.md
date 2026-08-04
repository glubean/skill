# Browser Testing

## Contents

- [Why this pattern](#why-this-pattern)
- [Setup](#setup-see-also-configuremd)
- [Unpacked Chrome extensions](#unpacked-chrome-extensions)
- [Options page](#options-page)
- [Content scripts](#content-scripts)
- [Native Side Panel lifecycle](#native-side-panel-lifecycle)
- [Smoke test](#smoke-test)
- [Form + navigation](#form--navigation)
- [Data extraction](#data-extraction)
- [Dynamic elements](#dynamic-elements-dropdown)
- [Page API quick reference](#page-api-quick-reference)
- [Connecting to an existing Chrome](#connecting-to-an-existing-chrome-instead-of-launching)

## Why this pattern

**Problem:** you need to test a web UI (login form, dashboard rendering, data extraction) but raw Puppeteer has no integration with Glubean's assertion reporting, traces, or Cloud dashboard.
**Alternative:** use Puppeteer directly — but you lose automatic screenshots on failure, HTTP trace capture, structured assertion reporting, and Cloud result upload. You also need a separate test runner and reporter.
**This pattern:** `@glubean/browser` wraps Puppeteer (`puppeteer-core`) with auto-tracing, screenshot capture, and Glubean assertion integration. Tests use the same `test()` / `expect()` / `configure()` API as HTTP tests, results appear in the same reports, and everything uploads to Cloud together.

> **Requires:** `npm install @glubean/browser`

## Setup (see also configure.md)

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
    }),
  },
});

export const browserTest = test.extend({
  page: async (ctx, use: (instance: InstrumentedPage) => Promise<void>) => {
    const pg = await chrome.newPage(ctx);
    try { await use(pg); }
    finally { await pg.close(); }
  },
});
```

## Unpacked Chrome extensions

> Requires `@glubean/browser` >= 0.11.0. The extension-aware
> `ExtensionPage` typing and `ctx.page.extension` capability require >= 0.12.0.
> The package peer range requires `puppeteer-core >=24.41.0 <26`.

Use `createExtensionTest()` when Chrome must load one or more unpacked
extensions. Starting in 0.12.0, it returns a test fixture whose `ctx.page` is
inferred as an `ExtensionPage`, so extension-only behavior stays under
`ctx.page.extension` instead of polluting every browser page. Options-page and
content-script tests can still use the fixture on 0.11.x without that typed
capability.

```typescript
// config/extension.ts
import path from "node:path";
import {
  createExtensionTest,
  resolveUnpackedExtension,
} from "@glubean/browser/chrome-extension";

export const extension = resolveUnpackedExtension(
  path.resolve(process.env.CHROME_EXTENSION_PATH ?? "apps/extension/dist"),
);

export const { test: extensionTest, chrome } = createExtensionTest({
  extensions: extension.path,
  baseUrl: "{{APP_URL}}",
  launchOptions: {
    userDataDir: ".glubean/chrome-profile",
  },
});
```

Use a unique `userDataDir` per concurrent worker, or omit it for an isolated
temporary profile. Extension mode defaults to visible Chrome; use Xvfb on a
display-less runner or explicitly verify the target surfaces before enabling
headless mode. Pipe transport is required for extension launch, so that Chrome
session has no CDP WebSocket URL and cannot be reused by `glubean qa attach`.
For launch-only configuration, `extensions` also accepts a literal path,
`"{{EXTENSION_PATH}}"`, or the bare runtime variable key `"EXTENSION_PATH"`.
Resolve a concrete path as above when the test also needs manifest metadata.

These visible-Chrome `test()` fixtures accept `requires: "browser"` in their
metadata, as shown below. Ordinary runs skip them; `--include-browser` opts them
in, and a non-headless requirement also auto-implies `defaultRun: "opt-in"`
unless explicitly overridden. Run them only on a Chrome-capable host. A
dedicated suite or directory can organize and narrow explicit runs, but tags
alone do not prevent default execution. See
[case-execution.md](case-execution.md).

## Options page

Resolve the manifest-declared options document, discover Chrome's runtime
extension id, and navigate the instrumented page to the resulting
`chrome-extension://` URL.

```typescript
import {
  extensionPageUrl,
  getInstalledExtension,
  resolveExtensionPagePath,
} from "@glubean/browser/chrome-extension";
import { extension, extensionTest } from "../../config/extension.ts";

const optionsPath = resolveExtensionPagePath(extension, "options");

export const optionsPage = extensionTest(
  {
    id: "extension-options-page-renders-and-toggles",
    description: "The manifest-declared options page renders its controls and accepts a setting change.",
    tags: ["browser", "extension", "options"],
    requires: "browser",
  },
  async (ctx) => {
    const loaded = await getInstalledExtension(ctx.page.raw.browser(), {
      path: extension.path,
    });
    await ctx.page.goto(extensionPageUrl(loaded.id, optionsPath), {
      waitUntil: "domcontentloaded",
    });

    await ctx.page.expectVisible("[data-testid=options-root]");
    ctx.expect(await ctx.page.title()).toBe(
      "Extension Options",
      "the manifest-declared options document renders",
    );
    const initiallyEnabled = await ctx.page.raw.$eval(
      "#enabled",
      (element) => (element as HTMLInputElement).checked,
    );
    await ctx.page.click("#enabled");
    ctx.expect(await ctx.page.raw.$eval(
      "#enabled",
      (element) => (element as HTMLInputElement).checked,
    )).toBe(!initiallyEnabled, "the options control changes state");
  },
);
```

For persisted settings, change a control and reopen the document or evaluate
`chrome.storage` from the options page, then assert the saved value. This proves
the options document; discoverability through `chrome://extensions` is a
separate Chrome-owned UI acceptance case.

## Content scripts

Exercise content scripts through a matching web URL and observable behavior,
not by navigating to an extension document. Install a ready-message watcher
before navigation so a `document_start` signal cannot race past the listener.

```typescript
import {
  installExtensionReadyWatcher,
} from "@glubean/browser/chrome-extension";
import { extensionTest } from "../../config/extension.ts";

export const contentScriptInjection = extensionTest(
  {
    id: "extension-content-script-injects-on-matching-page",
    description: "A matching page receives the content script's ready envelope and extension version.",
    tags: ["browser", "extension", "content-script"],
    requires: "browser",
  },
  async (ctx) => {
    const ready = await installExtensionReadyWatcher(ctx.page.raw, {
      keys: ["__myExtension"],
    });
    try {
      await ctx.page.goto("/content-script-fixture", {
        waitUntil: "domcontentloaded",
      });
      const event = await ready.wait();
      ctx.expect(event.version).toBeDefined(
        "the ready envelope identifies the loaded extension version",
      );
    } finally {
      await ready.dispose();
    }
  },
);
```

The content script posts `{ __myExtension: "ready", version }` to the top-level
page. The object key must be listed in `keys`; the value must be `"ready"`.
If the script does not publish a ready envelope, wait for and assert a stable
DOM marker or message-bridge response. The final URL must match
`content_scripts.matches`; redirects and deliberately non-matching URLs need
separate cases. Prefer black-box page behavior over isolated-world inspection.
The watcher observes the top-level page. For a manifest entry with
`all_frames: true`, add an explicit iframe probe for frame-level injection.

## Native Side Panel lifecycle

> Requires `@glubean/browser` >= 0.12.0.

Trigger the real toolbar action through `page.extension.sidePanel.open()`.
Do not call `chrome.sidePanel.open()` from an arbitrary page script: Chrome
requires the open call to follow a user action.

```typescript
import { extension, extensionTest } from "../../config/extension.ts";

export const nativeSidePanel = extensionTest(
  {
    id: "extension-side-panel-opens-and-closes",
    name: "The toolbar action opens and closes the native Side Panel",
    description:
      "Trigger the extension toolbar action, verify the declared Side Panel UI, and close the native panel.",
    tags: ["browser", "extension", "sidepanel"],
    requires: "browser",
  },
  async (ctx) => {
    await ctx.page.goto("/sidepanel-fixture");

    const panel = await ctx.page.extension.sidePanel.open({
      extension: { path: extension.path },
    });
    try {
      await panel.page.waitForSelector("[data-testid=sidepanel-root]");
      ctx.expect(await panel.page.title()).toBe(
        "Extension Side Panel",
        "the toolbar action opens the declared Side Panel document",
      );
    } finally {
      await panel.close();
    }
  },
);
```

`open()` defaults to the selected extension's manifest
`side_panel.default_path`; pass `pagePath` to override it. With one loaded
extension, omit `extension`. With several, select by id, name, or unpacked path.
The optional `timeout` is one total discovery-and-open budget. Opening an
already active matching panel throws; use `current()` to recover its handle.
`close()` is idempotent, and `{ windowId }` selects the owning window in
multi-window tests.

Keep these proof levels distinct:

- Navigating directly to a `chrome-extension://...` Side Panel document proves
  its UI in isolation, not the toolbar action or Chrome's native panel.
- `panel.page` is the raw Puppeteer page for the extension-owned document.
  Assert its UI imperatively inside the step action; it is outside the host
  page's single-page evidence window.
- An extension-backed `contract.browser` client infers `ExtensionPage` in step
  actions, so the same `page.extension.sidePanel` API is available there.
  Declarative multi-page `expect[]` does not yet judge the panel page.

The extension must declare the `sidePanel` permission and call
`chrome.sidePanel.setPanelBehavior({ openPanelOnActionClick: true })`. Opening
and discovery use the package peer range stated above; closing through
`chrome.sidePanel.close({ windowId })` requires Chrome 141+.

## Smoke test

```typescript
import { browserTest } from "../../config/browser.ts";

export const dashboardLoads = browserTest(
  { id: "dashboard-loads", name: "Dashboard renders", tags: ["e2e", "smoke"] },
  async ({ page, vars }) => {
    await page.goto(vars.require("APP_URL"));
    await page.expectVisible(".dashboard");
    await page.expectText("h1", "Dashboard");
  },
);
```

## Form + navigation

```typescript
export const loginFlow = browserTest(
  { id: "login-flow", name: "User can log in via form", tags: ["e2e", "auth"] },
  async ({ page }) => {
    await page.goto("https://the-internet.herokuapp.com/login");
    await page.type("#username", "tomsmith");
    await page.type("#password", "SuperSecretPassword!");
    await page.clickAndNavigate('button[type="submit"]');
    await page.expectURL("/secure");
    await page.expectText("#flash", /logged into a secure area/);
  },
);
```

## Data extraction

```typescript
export const extractTableData = browserTest(
  { id: "extract-table", name: "Extract data from table", tags: ["e2e"] },
  async ({ page, expect, log }) => {
    await page.goto("https://the-internet.herokuapp.com/tables");
    const rows = await page.evaluate(() => {
      const trs = document.querySelectorAll("#table1 tbody tr");
      return Array.from(trs).map((tr) => ({
        lastName: tr.querySelector("td:nth-child(1)")?.textContent?.trim(),
        firstName: tr.querySelector("td:nth-child(2)")?.textContent?.trim(),
        email: tr.querySelector("td:nth-child(3)")?.textContent?.trim(),
      }));
    });
    expect(rows.length).toBeGreaterThan(0);
    log(`Extracted ${rows.length} rows`, rows);
  },
);
```

## Dynamic elements (dropdown)

```typescript
export const dynamicDropdown = browserTest(
  { id: "dynamic-dropdown", name: "Select from dropdown", tags: ["e2e"] },
  async ({ page, expect }) => {
    await page.goto("https://the-internet.herokuapp.com/dropdown");
    await page.select("#dropdown", "2");
    const value = await page.inputValue("#dropdown");
    expect(value).toBe("2");
  },
);
```

## Page API quick reference

```typescript
// Navigation
await page.goto(url);

// Interaction
await page.click(selector);
await page.clickAndNavigate(selector);  // Click + wait for navigation
await page.type(selector, text);
await page.fill(selector, value);       // Clear + type
await page.select(selector, value);
await page.hover(selector);
await page.press("Enter");
await page.upload(selector, filePath);

// Assertions (soft-fail, auto-waiting)
await page.expectText(selector, text | regex);
await page.expectURL(path | regex);
await page.expectVisible(selector);
await page.expectHidden(selector);

// DOM queries
const text = await page.textContent(selector);
const visibleText = await page.innerText(selector);  // visible (rendered) text
const value = await page.inputValue(selector);
const visible = await page.isVisible(selector);

// Evaluate JS in browser
const result = await page.evaluate(() => { ... });

// Screenshots
await page.screenshot();

// Wait
await page.waitForURL(url);

// Locator — CSS selector
await page.locator(selector).click();
await page.locator(selector).fill(text);

// Semantic locators (prefer these over brittle CSS)
await page.byRole("button", { name: "Submit" }).click();
await page.byText("Welcome back").click();
await page.byLabel("Email").fill("a@b.com");
await page.byTestId("submit").click();
```

## Connecting to an existing Chrome (instead of launching)

`browser()` also accepts `{ endpoint }` — a `ws://` CDP endpoint or an `http://`
host to auto-discover — to attach to a Chrome you already run, instead of
`launch: true`:

```typescript
browser({ endpoint: "ws://127.0.0.1:9222/devtools/browser/…", baseUrl: "BASE_URL" });
```
