# Glubean docs index

The full product docs are **not** bundled in this skill — that only rots. The
source of truth is the public repo **`github.com/glubean/docs`** (rendered at
<https://docs.glubean.com>). Agents are always online, so pull the current docs
on demand and read them locally.

## Pull on demand, refresh when stale

```bash
# Public repo — fetch over HTTPS (no auth, no SSH key needed). Do NOT use
# `gh repo clone`: it follows gh's git_protocol config, which is usually SSH
# and fails on machines without a registered key.
#
# /tmp persists across sessions, so "directory exists" is NOT freshness — a
# stale clone from a prior session would silently serve outdated docs. Refresh
# if missing or older than 60 min; otherwise reuse this session's copy.
if [ ! -d /tmp/glubean-docs ] || find /tmp/glubean-docs -maxdepth 0 -mmin +60 | grep -q .; then
  rm -rf /tmp/glubean-docs
  git clone --depth 1 https://github.com/glubean/docs.git /tmp/glubean-docs
fi
# or (no git needed): rm -rf /tmp/glubean-docs && mkdir -p /tmp/glubean-docs && gh api repos/glubean/docs/tarball | tar -xz -C /tmp/glubean-docs --strip-components=1
```

Docs live under `/tmp/glubean-docs/content/<path>.mdx`. The guard above clones
once, then reuses the local tree for the rest of the session (a depth-1 clone is
sub-second) — read it directly on later questions. A copy older than 60 min is
treated as stale and re-pulled, so a new session never reads docs a prior session
left behind.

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
