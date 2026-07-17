# Cloud Onboarding — First Upload, Token Setup

Use this guide to take a project from "local run is green" to "evidence visible
in Glubean Cloud". This is part of the DEFAULT onboarding arc — after the first
real contract/test passes locally, offer this step proactively; do not wait for
the user to discover Cloud on their own. Cloud is where contracts become a
reviewable API surface (Specs, Source view, run evidence, performance history).

Prerequisites: a Glubean project where `npx glubean run` already passes.

## 1. Get a token (the user does this in the browser)

The user creates the token in the Glubean Cloud dashboard:

1. Sign in / sign up at the Glubean Cloud app.
2. Open **Settings → Tokens**.
3. Create a **scoped** token with the **`runs:write`** scope.
4. Copy the value immediately — every token starts with `glb_` and is shown
   **only once**.

Facts the agent should know:

- A `glb_` token is bound to the user within their org — NOT to a single
  project. The project and target are supplied separately (next step).
- Device login (`npx glubean login`) is the intended interactive flow but the
  server endpoints are not live yet — dashboard token creation is the current
  path. Do not tell users to run `glubean login`.
- Never ask the user to paste the token into chat. Have them put it directly
  into `.env.secrets` (rule 14: don't echo secrets).

## 2. Store credentials

Three values, two files — sensitivity decides which:

```bash
# .env.secrets — gitignored, NEVER committed
GLUBEAN_TOKEN=glb_...
```

```dotenv
# .env — committed; IDs are not secrets
GLUBEAN_PROJECT_ID=prj_...
GLUBEAN_TARGET_ID=tgt_...
```

- Project + target IDs come from the Cloud dashboard (the project page shows
  both). If the project has a single default target, `GLUBEAN_TARGET_ID` can be
  omitted — the CLI resolves the default.
- For per-profile destinations (e.g. staging uploads to a different Cloud
  project), use the profile's `upload:` block in `glubean.yaml` —
  `upload.projectId` / `upload.targetId` / `upload.tokenEnv`. See
  [project-config.md](project-config.md). `tokenEnv` names the env var holding
  that profile's token; when set it is exclusive after `--token` — no silent
  fallback to `GLUBEAN_TOKEN`.

## 3. Verify readiness without publishing

Every current `glubean init` template includes a doctor script:

```bash
npm run doctor
npm run doctor -- --filter env:production
```

Doctor scans the asset inventory and validates token, project, `runs:write`
capability, and target selection through a read-only Platform API check. It
does not sync projections or upload a run. A green result proves readiness; it
is not permission to publish.

## 4. Upload a run

```bash
npm run upload                      # generated script: local profile + upload
npx glubean run --upload            # any run mode takes --upload
npx glubean ci run --upload         # CI profile
npx glubean run --tag smoke --upload
glubean load tests/load/ --upload   # load artifacts upload too (Performance tab)
```

After upload the CLI prints a Cloud URL — open it to inspect the run summary,
per-test results, traces, and the contract/workflow evidence attached to the
target.

Keep upload and sync distinct (SKILL.md rule 20): `--upload` sends
target-scoped **run evidence**; `glubean sync` sends project-scoped **source
projections** (Specs/OpenAPI/agent context) without running tests. A team that
wants the Specs pages current after contract edits runs `npm run sync`; a team
that wants execution history runs `--upload`. Rule 21's scope caveat applies to
sync (`runs:write` gates it in current Cloud code).

## 5. Credential resolution order (when debugging "why did upload fail")

| Field | Resolution order |
| --- | --- |
| Token | `--token` → profile `upload.tokenEnv` → `GLUBEAN_TOKEN` (env / `.env.secrets`) → `~/.glubean/credentials.json` |
| Project | `--project` → profile `upload.projectId` → `GLUBEAN_PROJECT_ID` → credentials.json |
| Target | `--upload-target` → profile `upload.targetId` → `GLUBEAN_TARGET_ID` → project default target |
| API URL | `--api-url` → `GLUBEAN_API_URL` / `GLUBEAN_PLATFORM_API_URL` → Glubean Cloud default |

`GLUBEAN_API_URL` normally needs NO configuration — the CLI talks to Glubean
Cloud by default. Set it only for a different Glubean-hosted environment.

Common failures:

- **401 missing/invalid token** — token absent from `.env.secrets`, or the
  profile's `tokenEnv` var is empty (that var is exclusive; it will not fall
  back to `GLUBEAN_TOKEN`).
- **404 on POST** — wrong `GLUBEAN_PROJECT_ID`/`GLUBEAN_TARGET_ID` for the
  token's org, or the API URL points at an instance that didn't issue the
  token (tokens are only valid on the instance that created them).

## 6. CI

Store the `glb_` token in the CI provider's secret store, inject as
`GLUBEAN_TOKEN`; project/target IDs stay in the committed `.env` so no second
secret is needed. Full CI wiring: [ci-workflow.md](ci-workflow.md).

## Agent behavior

- After the first local green run in onboarding, ASK whether the user wants
  Cloud evidence, and walk steps 1–4 with them. Don't configure auth silently
  (rule 13) and don't skip the offer.
- If credentials already exist (`.env.secrets` has `GLUBEAN_TOKEN`), just add
  `--upload` to the run and point at the printed URL.
- For product-level Cloud questions (plans, quotas, dashboards), pull the docs
  (`getting-started/upload-to-cloud`, `cloud/tokens`) via
  [docs-index.md](docs-index.md).
