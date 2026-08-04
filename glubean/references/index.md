# Glubean Reference Index

Quick lookup for AI agents. Read one mode guide first, then only the references you actually need.

## Modes

| Mode | Read first |
|------|------------|
| Docs | [docs-mode.md](docs-mode.md) |
| Onboarding | [onboarding.md](onboarding.md) |
| Project | [project-mode.md](project-mode.md) — routes to implementation-derived verification, test-after, or contract-first |

## Core refs

| File | Use when needed |
|------|------------------|
| [diagnose.md](diagnose.md) | Check project health and structure |
| [test-after-workflow.md](test-after-workflow.md) | Step-by-step test-after writing workflow |
| [implementation-derived-verification.md](implementation-derived-verification.md) | Derive contracts, workflows, and tests from existing implementation without requiring the user to enumerate cases |
| [mcp.md](mcp.md) | Configure MCP or understand MCP tool behavior |
| [cloud-onboarding.md](cloud-onboarding.md) | Connect a project to Cloud: create + store the token, first `--upload`, credential resolution order |
| [project-config.md](project-config.md) | `glubean.yaml` v1 structure: defaults, suites, profiles, upload, load plans, projections |
| [ci-workflow.md](ci-workflow.md) | Wire stable tests into CI |
| [sdk-reference.md](sdk-reference.md) | Look up SDK API details |
| [cli-reference.md](cli-reference.md) | Look up CLI commands |
| [docs-index.md](docs-index.md) | Pull the product docs (not bundled) from source of truth + section map |
| [load-testing.md](load-testing.md) | Author + run load tests — concurrency, throughput, p95/p99, thresholds |

## Common patterns

| File | Use when needed |
|------|------------------|
| [patterns/configure.md](patterns/configure.md) | Shared client, env, secrets, plugins |
| [patterns/contract-first.md](patterns/contract-first.md) | Full contract authoring workflow |
| [patterns/cloud-diagnosis.md](patterns/cloud-diagnosis.md) | Diagnose uploaded Cloud or CI runs from run IDs, focused failures, or run events |
| [patterns/projection.md](patterns/projection.md) | Contract coverage report: API surface, deferred cases, gap analysis |
| [docs: sdk/workflow](docs-index.md) | `workflow()` lifecycle API: call, action, check, compute, branch, switch, route, poll, each |
| [patterns/test-planning.md](patterns/test-planning.md) | Shared verification coverage planning and gap reports |
| [patterns/migration.md](patterns/migration.md) | Migrate from Postman, Apifox, OpenAPI, `.http`, cURL, or legacy test code |
| [patterns/promotion.md](patterns/promotion.md) | Promote `explore/` work into `tests/` (contracts don't need promotion) |
| [patterns/context-setup.md](patterns/context-setup.md) | Set up `context/` and `GLUBEAN.md` for better generation |
| [patterns/smoke.md](patterns/smoke.md) | Single-endpoint smoke coverage |
| [patterns/crud.md](patterns/crud.md) | CRUD lifecycle coverage |
| [patterns/data-driven.md](patterns/data-driven.md) | `test.each` and `test.pick` workflows |
| [patterns/builder-reuse.md](patterns/builder-reuse.md) | Reusable builder step sequences |
| [patterns/session.md](patterns/session.md) | Cross-file shared state and workflow reuse |
| [patterns/assertions.md](patterns/assertions.md) | Assertion depth |
| [patterns/errors.md](patterns/errors.md) | Negative-path coverage |
| [patterns/repair.md](patterns/repair.md) | Structured failure repair without weakening assertions |
| [patterns/schema.md](patterns/schema.md) | Zod schema validation |
| [patterns/type-safety.md](patterns/type-safety.md) | Typecheck + eslint `no-deprecated` gates; Zod 4 forms; async `verify`; retrofit onto any project |
| [patterns/polling.md](patterns/polling.md) | Async jobs and eventual consistency |
| [patterns/webhook.md](patterns/webhook.md) | Webhook delivery testing: tunnel, verify, cleanup |
| [patterns/metrics.md](patterns/metrics.md) | Custom metrics and performance tracking |
| [patterns/attachment-model.md](patterns/attachment-model.md) | v10 attachment model: protocol `defineXCase<Needs>` factories, `contract.bootstrap()` overlays, `*.bootstrap.ts` files, `runnability.requireAttachment`, §6.3 dispatch table |
| [patterns/runner-input.md](patterns/runner-input.md) | CLI bypass channels: `--input-json`, `--bootstrap-json`, `--force-standalone`; `runCase()` programmatic equivalents |
| [patterns/session-auth.md](patterns/session-auth.md) | Dynamic token for contracts: session bypass + real OAuth dual path (alternative to attachment-model overlays for single-token projects) |
| [patterns/case-execution.md](patterns/case-execution.md) | `requires` / `defaultRun` / `runnability` — mark cases that need browser, OOB, opt-in, or attachment |
| [patterns/auth.md](patterns/auth.md) | Auth strategies after user confirmation |
| [patterns/graphql.md](patterns/graphql.md) | GraphQL testing |
| [patterns/browser.md](patterns/browser.md) | Browser testing with `browser()` and `createExtensionTest()`, including unpacked extension surfaces and native Side Panel proof |
| [patterns/contract-browser.md](patterns/contract-browser.md) | `contract.browser` journeys — Mode A (`glubean run`) + Mode B (agent QA `glubean qa`) |
| [patterns/plugins.md](patterns/plugins.md) | Plugin index: `@glubean/auth`, `@glubean/browser`, `@glubean/graphql`, `@glubean/oauth-code` |
| [patterns/multi-env.md](patterns/multi-env.md) | Multi-environment setup: env files, `${HOST_VAR}` passthrough, switching |
| [patterns/init-project.md](patterns/init-project.md) | Project init wizard details and setup sequence (renamed from `bootstrap.md`; not to be confused with `contract.bootstrap()` overlays — see attachment-model.md) |

## Product docs

Not bundled — pull on demand from the source of truth. See [docs-index.md](docs-index.md) for the pull command + section map, then read the docs locally. Use this for product/concept/Cloud/extension questions the skill's own files don't cover.

## Notes

- Hard rules live in [../SKILL.md](../SKILL.md).
- Keep reads shallow: mode guide first, then only the next file that answers the current question.
