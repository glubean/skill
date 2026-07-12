# Glubean docs index

The full product docs are **not** bundled in this skill — that only rots. The
source of truth is the public repo **`github.com/glubean/docs`** (rendered at
<https://docs.glubean.com>). Agents are always online, so pull the current docs
on demand and read them locally.

## Pull once per session (then read local)

```bash
gh repo clone glubean/docs /tmp/glubean-docs -- --depth 1
# or: gh api repos/glubean/docs/tarball | tar -xz -C /tmp/glubean-docs --strip-components=1
```

Docs live under `/tmp/glubean-docs/content/<path>.mdx`. **Clone once and reuse it
for the whole session** — don't re-pull per question. If `/tmp/glubean-docs`
already exists this session, read it directly.

Below, every doc reference is a `content/…` path in that pulled tree.

## Map (what exists, so you know what to open)

| Area | Path under `content/` | Covers |
|------|-----------------------|--------|
| Getting started | `getting-started/` | `installation`, `concepts`, `first-test`, `ci`, `upload-to-cloud` |
| SDK core | `sdk/` | `configuration`, `contract-http`, `contract-flow` (workflow), `contract-browser`, `load-testing` |
| SDK — test API | `sdk/test/` | `http-client`, `assertions`, `control-flow`, `data-driven`, `env-and-secrets`, `shared-state`, `observability`, `local-data` |
| SDK — plugins | `sdk/plugins/` | `auth`, `browser`, `graphql`, `grpc` |
| CLI | `cli/` | `reference`, `recipes`, `config`, `environments`, `redaction`, `sync`, `result-files`, `debugging` |
| Cloud & webapp | `cloud/` | `dashboard`, `analytics`, `performance`, `quotas`, `tokens`, `agent-access`, `benchmarks`, `notifications`, `specifications/`, `targets/`, `explore/`, `apis-portals/`, `validate-against-contracts` |
| VS Code extension | `extension/` | `quick-start`, `writing-tests`, `running-tests`, `result-viewer`, `editor-experience`, `generate-with-ai`, `migrate-from-postman`, `comparison`, `for-qa-teams` |
| Reference | `reference/` | `limitations`, `artifacts` |
| Overview / narrative | `getting-started/concepts`, `how-glubean-works/`, `why-glubean/` | product model + positioning (for "what is / why Glubean", also fetch <https://glubean.com>) |

Authoring how-to (writing/running/fixing tests) usually lives in this skill's
`patterns/` — richer and more current than the docs for that. Use these docs for
product/concept/Cloud/extension questions the skill's own files don't cover.
