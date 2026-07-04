# Cloud Sync — Publish Contracts to Dashboard Specs

## Why this pattern

**Problem:** `contracts/` and `glubean contracts` produce great *local* projection reports (Markdown, JSON, OpenAPI), but a local report is not what a PM, reviewer, or teammate without repo access ever sees. Contract/workflow specs are now meant to surface in Glubean Cloud's **Dashboard Specs** view, not only as files under `reports/projections/`. Skipping the sync step leaves Cloud out of date and the team back to screenshotting local output.

**This pattern:** after writing or updating contracts, generate the project's configured projections for local review, then run `glubean sync` — which independently publishes the *whole project's* tests, contracts, and workflows to Cloud, not just the files the projection step wrote — and **verify** what actually landed by opening Dashboard Specs. Don't just trust a green CLI exit code: sync and Specs are still young, and the CLI can report success while the Dashboard shows something stale. Verifying closes that loop, and a mismatch is itself a finding worth surfacing to the user (or filing as a product issue), not something to silently retry until it looks right.

## When to trigger

- The user asks to "publish contracts to Cloud", "sync specs", "share this with the team", "update Dashboard Specs", or "make this reviewable without the repo"
- Contract or workflow files changed and the project already has a configured Cloud project (`GLUBEAN_PROJECT_ID` / `glubean.yaml` `upload.projectId`, a `glb_` token, and `projections.contracts` in `glubean.yaml`)
- Right after a [projection report](projection.md) — sync is the natural next step once local coverage looks right
- **Proactively**, at the end of a contract-first session, if the project is already wired to Cloud: ask whether the user wants to sync before ending the session

This *pattern* — generate configured projections, sync, then verify Specs against them — assumes a contract-first project with `contracts/` and `projections.contracts` declared; that's what Step 1 needs. (`glubean sync` itself has no such requirement — a bare `sync` on any project still publishes whatever tests/contracts/workflows exist — but skip straight to plain `sync` only if the user isn't asking about contract projections or Dashboard Specs coverage.) If the project has no `contracts/` at all, write contracts first (see [contract-first.md](contract-first.md)), or read [projection.md](projection.md) if only a local report is wanted.

## Prerequisites

- For the full 4-step pattern below: `contracts/` with `contract.http.with()` specs, and `projections.contracts` declared in `glubean.yaml` (each entry has `suite` or `target`, `format`, `title`, `output` — see [projection.md](projection.md) and [init-project.md](init-project.md))
- A Cloud project: `GLUBEAN_PROJECT_ID` (or `--project prj_…` / `proj_…`)
- A `glb_` token with write access, via `GLUBEAN_TOKEN` / `.env.secrets` / `--token` / `--token-env`
- **glubean 0.9.4+.** `glubean sync` publishes to Cloud out of the box on 0.9.4 and newer with no host configuration — it auto-derives the right ingest host from the same connection `run --upload` already uses. Check with `npx glubean --version`; if it reports 0.9.3, upgrade to the latest published packages before syncing (see Step 2).

## Step 1 — generate configured projections

```bash
npx glubean contracts --projection all           # every declared projections.contracts entry
npx glubean contracts --projection <name>         # one named entry
```

This reads `projections.contracts` from `glubean.yaml` and writes each entry to its configured `output` path (e.g. `reports/projections/openapi.json`). `--projection` ignores `--dir`/`--format`/`--title` — those only apply to the ad-hoc `glubean contracts --format <fmt>` form. Read any `⚠ Description warnings` in the output (technical jargon, HTTP method as description prefix, status codes in prose) and fix the flagged descriptions before moving on — the same descriptions are what a PM sees in Dashboard Specs.

## Step 2 — `glubean sync`

`glubean sync` publishes the repo's test-definition projection (metadata + dry-run shape: tests, contracts, workflows, and an OpenAPI projection) to Cloud for team review. It does not run tests and does not upload run results — that's what `--upload` on `glubean run` / `glubean ci run` is for (see [Upload your first run](../docs/getting-started/upload-to-cloud.mdx)). Sync is about *what the API surface promises*, not *what a run proved*.

```bash
glubean sync --project prj_abc --env-file .env
```

Options (`glubean sync --help`):

| Flag | Purpose |
|---|---|
| `-d, --dir <path>` | Locate the project from this directory (the whole project is always synced) |
| `--project <id>` | Cloud project ID (or `GLUBEAN_PROJECT_ID`) |
| `--token <token>` | Auth token (or `GLUBEAN_TOKEN`) |
| `--token-env <name>` | Read the token from this env var instead of `GLUBEAN_TOKEN` |
| `--env-file <name>` | Env file basename to load (prod-like active envs are refused implicitly) |
| `--allow-empty` | Allow clearing the project's synced projections when no tests, contracts, or workflows are found |

Success output looks like:

```text
✓ 1 test  ✓ 5 contract (1 removed)  ✓ 1 workflow  ✓ openapi (4 paths) → project prj_abc
```

### Zero host configuration (0.9.4+)

`sync` reuses the same Cloud connection as `glubean run --upload` — the same `glb_` token and project ID (sync is project-scoped; unlike uploads it has no target/`GLUBEAN_TARGET_ID` concept) — and auto-derives the correct ingest host from the `GLUBEAN_API_URL` you already have set (see [Tokens](../docs/cloud/tokens.mdx) and [Upload your first run](../docs/getting-started/upload-to-cloud.mdx)). There is nothing sync-specific to configure on **glubean 0.9.4+**: if uploads already work for this project, `sync` connects the same way.

If `npx glubean --version` reports 0.9.3, upgrade first — out-of-the-box host derivation ships in 0.9.4:

```bash
npm install glubean@latest @glubean/sdk@latest @glubean/runner@latest @glubean/browser@latest
npx glubean --version    # 0.9.4 or newer
```

If `sync` still 404s on a `/v1/projects/...` URL after confirming 0.9.4+, check `.env`/`.env.secrets` for a leftover `GLUBEAN_PLATFORM_API_URL` — an old or incorrect value there overrides the 0.9.4+ auto-derivation and is a common stale-config trap, not a sync bug. If there's no such override and the 404 persists, that's a genuine Cloud connection problem — surface it and point the user at [Tokens](../docs/cloud/tokens.mdx) / [Upload your first run](../docs/getting-started/upload-to-cloud.mdx) rather than guessing at a workaround.

## Step 3 — open Dashboard Specs and verify

Open the org's Cloud Dashboard and go to **Specs**, and check it against what `sync` reported, not just that the page loads:

- **Endpoint/spec count** — does the number of endpoints and paths on the page match the `✓ openapi (N paths)` count sync reported? A stale page after a successful sync (old sample endpoints, missing paths, no change after reload) is a real mismatch — surface it, don't assume caching will resolve it on its own.
- **Coverage** — does Specs show the same contracted/tested/deferred state per endpoint that the local projection report showed?
- **Examples, auth, request/response schema** — spot-check at least one endpoint's detail view against its contract's `expect.schema`, `expect.example(s)`, and `security` declaration.
- **Sync source/timestamp** — Specs should make clear which sync produced what's currently displayed. If there's no visible indicator of freshness, note that as a gap too.

If what Cloud shows doesn't match what the CLI reported, don't keep re-running sync hoping it resolves — that's a sync/Specs mismatch worth reporting (see "When something doesn't match" below).

## Step 4 — validate the Specs agent, not just the static page

If the Dashboard has an AI assistant available on the Specs page, exercise it as a user would, not just read the page yourself:

- Ask it about a selected endpoint's coverage gap (e.g. "what test should I create next for this endpoint?") and check the answer is grounded in the actual selected endpoint/contract, not generic advice.
- If the user's request implies a handoff — e.g. "draft a test for this into the playground" — check whether the agent can actually **complete** the action (open/create a Playground test prefilled from the spec), not just describe what a human should click next. An agent that can explain but can't act is a real limitation; say so plainly to the user rather than claiming the workflow is done.

## When something doesn't match

Sync, Specs, and the Specs agent are new and still stabilizing. Treat any of these as worth surfacing (to the user directly, or filed against the product if you have a tracker for it) rather than working around silently:

- `sync` fails with a 404 on `/v1/projects/...` on glubean 0.9.4+ despite correct `GLUBEAN_TOKEN`/`GLUBEAN_PROJECT_ID` — check for a stale `GLUBEAN_PLATFORM_API_URL` override first, then treat it as a Cloud connection problem, not this pattern (see Step 2)
- `sync` succeeds but Specs shows stale or partial data after a reload
- The endpoint/path count or coverage differs between the CLI's sync summary and what Specs displays
- The Specs agent can describe a gap but cannot complete the implied action (e.g. spec → Playground test handoff)

Do not silently retry, guess a fix, or tell the user the sync "worked" if Specs doesn't reflect it — describe exactly what the CLI reported vs. what Cloud shows.

## Agent behavior

- `sync` doesn't require `projections.contracts` — a bare `glubean sync` still publishes the whole project's test-definition projection without it. But run Step 1 first when it *is* configured: fixing the `⚠ Description warnings` it surfaces improves what the synced OpenAPI projection (and therefore Dashboard Specs) shows, so don't skip straight to `sync` on a project that has a projections config.
- Prefer the exact `--projection all` output paths already declared in `glubean.yaml` over inventing new ones.
- Do not echo the `glb_` token value back to the user — see the secret-handling rule in [cloud-diagnosis.md](cloud-diagnosis.md).
- If the user only wants a local coverage report (no Cloud project configured, or they explicitly say "just show me locally"), stop after [projection.md](projection.md) — do not push them toward `sync` unprompted.
