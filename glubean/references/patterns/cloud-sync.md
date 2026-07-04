# Sync Contracts/Tests to Cloud Specs

## Why this pattern

**Problem:** `glubean contracts` / projection reports only exist as local files or terminal
output. Nobody on the team sees API surface coverage, spec descriptions, or endpoint gaps
unless they run the CLI themselves and read the raw output. The team needs a shared,
browsable view — and an agent surface to act on it.

**This pattern:** publish the project's test/contract/workflow definitions (declared
metadata + dry-run shape, NOT run results) to Glubean Cloud with `glubean sync`, then verify
what landed by opening the project's **Specs** page in the Dashboard.

## When to trigger

- The user asks: "sync my contracts to Cloud", "publish specs", "push this to the dashboard",
  "why doesn't Cloud show my latest contracts", "set up Cloud Specs for this project"
- Proactively, once a contract-first project (`contracts/`) has stabilized and the user has
  Cloud credentials configured — suggest sync as the way to get team-visible spec review
- **Not** the same trigger as `glubean run --upload` / `glubean_open_get_run` — those upload
  RUN EVIDENCE (pass/fail results for a target). Sync uploads the PROJECT'S DECLARED SHAPE
  (tests, contracts, workflows, generated OpenAPI) — no test execution happens.

## Prerequisites

- A Glubean project with `tests/`, `contracts/`, and/or `workflows/` — sync projects
  whatever the scanner can extract from the whole repo (never a subdirectory; see below)
- Cloud auth: a project token (`glb_…`) and a Cloud project ID. Get both from the
  Dashboard (Project → Tokens), or run `glubean login --token glb_xxx` once
- `GLUBEAN_API_URL` pointed at the user's Dashboard host (e.g. `https://api.glubean.com` or
  `https://api.staging.glubean.com`) — see **Auth & API URL** below

## Step 1 — (optional) generate local projections first

If the project declares named projections in `glubean.yaml` (`projections.contracts`), you
can render them to files before syncing — useful for a human-readable artifact (e.g. an
OpenAPI file to hand to a frontend team) independent of Cloud:

```yaml
# glubean.yaml
projections:
  contracts:
    openapi:
      suite: contracts          # or: target: ./contracts/dashboard
      format: openapi
      title: My API Contracts
      output: reports/projections/openapi.json
```

```bash
npx glubean contracts --projection openapi   # render one named projection
npx glubean contracts --projection all       # render every declared entry
```

This step is independent of Cloud — it only writes local files at each entry's `output`
path. It does **not** need to run before `sync`; `sync` re-derives everything itself from
source. Skip this step entirely if the user only cares about the Cloud Specs view.

## Step 2 — sync to Cloud

```bash
npx glubean sync                              # uses GLUBEAN_TOKEN / GLUBEAN_PROJECT_ID from env or .env.secrets
npx glubean sync --project prj_abc            # explicit project (or GLUBEAN_PROJECT_ID)
npx glubean sync --token glb_xxx              # explicit token (or GLUBEAN_TOKEN)
npx glubean sync --env-file .env.staging      # load a specific env file for token/project/API URL
```

What this actually does:

- Scans the **whole project** (repo root, never just `--dir`'s target — `--dir` only
  *locates* the project root; a partial scan would make the server delete every test outside
  the scanned slice)
- Publishes four projection kinds, each a **full-snapshot replace** (removed tests/contracts/
  workflows are deleted from Cloud, not just left stale): `test`, `contract`, `workflow`, `openapi`
- Redacts secret-bearing fields before anything leaves the machine
- Prints a summary line, e.g.:

  ```text
  ✓ 12 test  ✓ 7 contract  ✓ 1 workflow  ✓ openapi (6 paths) → project prj_abc
  ```

  Treat this line as the source of truth for "did it work" — cross-check the counts against
  what you expect (test count, contract count, workflow count, OpenAPI path count) before
  telling the user sync succeeded.

- Aborts (non-zero exit) instead of syncing a partial/broken snapshot if any file fails to
  import, or any test file yields zero extractable tests — fix those files and re-run rather
  than forcing a sync
- If the project has zero tests/contracts/workflows, sync refuses to run (would wipe Cloud's
  existing projections) unless you pass `--allow-empty`

### Auth & API URL

Sync needs a token, a project ID, and an API URL, resolved in this order (CLI flag > env var
> `.env`/`.env.secrets` > `~/.glubean/credentials.json`):

- **Token**: `--token` / `GLUBEAN_TOKEN`, or persisted once via `glubean login --token glb_xxx`
- **Project**: `--project` / `GLUBEAN_PROJECT_ID`
- **API URL**: set `GLUBEAN_API_URL` to the user's **Dashboard host** — the same host they
  log into in the browser (e.g. `https://api.glubean.com`, `https://api.staging.glubean.com`).
  The CLI derives the correct ingest endpoint from this automatically. **Do not tell the user
  to pass `--api-url` or set `GLUBEAN_PLATFORM_API_URL`** — both are undocumented internal
  overrides (hidden from `--help`) for self-hosted/non-standard deployments only. If
  `GLUBEAN_API_URL` is unset, sync falls back to the production default; for staging/local
  setups the user must set it explicitly.
- If sync exits with a config error saying the API URL "doesn't look like a standard Glubean
  host," the project's `GLUBEAN_API_URL` value is unusual (not `api.<env>.glubean.com` or
  `platform.<env>.glubean.com`) — ask the user for the correct Dashboard host rather than
  guessing an override.

## Step 3 — verify in Dashboard Specs

Open the project in the Dashboard and go to the **Specs** page. This is the Cloud surface
sync populates — verify it actually reflects what was just synced, do not assume:

- **Endpoint/spec count** matches the sync summary line (same test/contract/workflow counts,
  same OpenAPI path count)
- **Coverage** — endpoints group by surface; gaps (endpoints with no contract, or contracts
  with no test) should be visible, not silently missing
- **Descriptions render** — each test's `description` and each assertion's `message` should
  show up as reviewable prose (this is why SKILL.md rule 20 requires complete, non-generic
  `description`/`message` strings — Specs renders exactly these, nothing else, for a test
  that hasn't been run)
- **Endpoint grouping** — raw `ctx.http` calls without `.track("METHOD /path")` show up as
  fragmented one-off paths instead of joining the contract's endpoint entry (SKILL.md rule 21)
- **Examples, auth, request/response schema** — if the contract declares `expect.schema`,
  `expect.example`, or instance security, confirm they appear on the endpoint detail, not just
  the bare shape
- **Sync timestamp / source** — the page should reflect this sync, not a stale prior one

If any of these don't match what was just synced, that's a real product bug — do not
rationalize it away or claim sync "worked" because the CLI exited 0. Tell the user the exact
mismatch (what sync reported vs. what Specs shows) so they can report it upstream.

## Step 4 — validate the Specs agent, not just the static page

Cloud's Specs page has an agent surface (chat-style actions scoped to the synced specs), not
only a read-only render. If the user's task involves the agent (e.g. "ask the Specs agent to
scaffold a Playground test from this endpoint"), actually drive that flow — don't assume it
works because the static page looks right. Static rendering and agent behavior are different
surfaces and can diverge (known gaps exist here; do not claim a capability works without
having exercised it).

## Product-user handoff

When you've synced on behalf of a user (or asked them to), tell them plainly:

- what was synced (counts, from the summary line)
- where to look (Dashboard → project → Specs)
- what "done" looks like (coverage, no unexpected gaps)
- that sync is a full-replace: the NEXT sync will remove anything no longer in the repo — if
  they deleted tests/contracts intentionally, that's expected; if not, warn them before they
  sync

## Common mistakes

- Teaching or defaulting to `--api-url` / `GLUBEAN_PLATFORM_API_URL` — these are internal
  escape hatches. The user-facing var is `GLUBEAN_API_URL` (their Dashboard host)
- Confusing `sync` (project-scoped spec/definition snapshot) with `run --upload`
  (target-scoped run evidence) — they populate different Cloud surfaces
- Running `sync --dir <subdir>` expecting a partial sync — the whole project is always synced;
  `--dir` only locates the project root
- Declaring sync "done" from the CLI exit code alone without opening Specs to confirm the
  Cloud surface actually reflects it
- Assuming the Specs agent can complete an action because the static Specs view renders
  correctly — verify agent actions separately
