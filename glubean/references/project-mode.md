# Project Mode

Glubean has two common project modes. Prefer contract/workflow-first for stable API behavior, and use simple `test()` mode for imperative checks, UI/plugin scenarios, reproductions, and existing test files.

## Shared setup

1. Run [diagnose.md](diagnose.md) only when: first time seeing this project, something fails unexpectedly, or the user explicitly asks. The initial project checks in SKILL.md are enough for normal visits.
2. If `@glubean/sdk` is missing from dependencies, stop and have the user run `npx glubean@latest init --no-interactive` or `npx glubean@latest init`. Other missing pieces (directories, env files) are not blocking — note them and continue.
3. Read `GLUBEAN.md` when it exists. Read any user-specified context locations before guessing.

Design-first override:

- If the user is asking to define behavior before implementation, do **not** default to simple mode.
- Read [contract-first.md](contract-first.md) first, then [patterns/contract-first.md](patterns/contract-first.md) when you are actually writing the contracts.

Existing-implementation override:

- If the requested behavior already exists and the user asks for tests,
  contracts, coverage, or verification, read
  [implementation-derived-verification.md](implementation-derived-verification.md)
  before choosing the output artifact.
- Do not make the user enumerate cases. Inspect accessible implementation and
  derive the case matrix. Only use shallow status-only coverage when the user
  explicitly asks for smoke.

Then pick a mode based on intent and project structure.

## Cloud diagnosis

**When to use:**
- User provides a Glubean Cloud run ID or run URL
- User asks to diagnose an uploaded run, CI failure, or Cloud failure
- User asks the agent to fetch failures or run evidence from Cloud

**Steps:**
1. Read [patterns/cloud-diagnosis.md](patterns/cloud-diagnosis.md) before calling Cloud APIs or asking for tokens.
2. Prefer a focused failure summary over full event pagination.
3. If the user wants a code fix after the diagnosis, then route to simple mode or contract-first based on the failing test source.

## Simple mode (test-after)

**When to use:**
- API already exists and is callable
- User asks "write tests", "improve coverage", "fix this test", "test endpoint X"
- Project has `explore/` and/or `tests/` directories and the user wants imperative checks rather than contract/spec work

**Workflow:**
- `explore/` — optional fast local iteration, interactive discovery
- `tests/` — stable regression, runs in CI
- Promote stable files from `explore/` to `tests/` when they're CI-ready

**Steps:**
1. Read [test-after-workflow.md](test-after-workflow.md) for the step-by-step writing workflow.
2. If implementation exists, apply [implementation-derived-verification.md](implementation-derived-verification.md) even for a single endpoint; scale down the report, not the source analysis.
3. If the ask is broad coverage work, also read [patterns/test-planning.md](patterns/test-planning.md) before writing code.
4. If the user is migrating from Postman, Apifox, OpenAPI, `.http`, cURL, or another test codebase, read [patterns/migration.md](patterns/migration.md) before generating files.
5. Use extension + MCP for local run/fix loops.
6. Move stable coverage into `tests/`, then suggest CI. See [patterns/promotion.md](patterns/promotion.md).

## Contract-first mode (structured API truth)

**When to use:**
- API doesn't exist yet — define behavior first, implement to satisfy
- API already exists and the user wants stable, structured promises — derive
  behavior first with `implementation-derived-verification.md`, then author contracts
- User wants structured spec with scanner-extractable metadata, coverage matrix, Cloud Specifications, OpenAPI projection, or agent/spec context
- Project has `contracts/` with `contract.http.with()` files or workflow files exporting `workflow()`
- User explicitly says "contract", "spec", "define API"

**Workflow:**
- `contracts/` — `contract.http.with()` endpoint promises, plus colocated `workflow()` lifecycle specs when the project keeps workflows with contracts
- `workflows/` — optional home for top-level `workflow()` lifecycle specs in larger projects
- `schemas/` — reusable Zod response schemas
- `tests/` — imperative runtime evidence that contract/workflow should not project
- **No `explore/ → contracts/` transition, no `contracts/ → tests/` promotion.** A `contract.http.with()` contract produces `Test[]` directly.

**Steps:**
1. For new behavior, read [contract-first.md](contract-first.md). For existing
   behavior, read [implementation-derived-verification.md](implementation-derived-verification.md)
   and do not apply the design-first intent gate as a substitute for source analysis.
   Then read [patterns/contract-first.md](patterns/contract-first.md) for syntax.
2. Write contracts in `contracts/` using a `contract.http.with(name, defaults)` scoped instance, then declare contracts as `myApi(id, { cases })`. Each case has a required `description`.
3. Keep Zod schemas in `schemas/`. Use `expect.schema` for response validation.
4. Use `workflow()` for cross-endpoint lifecycle verification.
5. If the user asks about coverage status, or `contracts/` has 5+ files, suggest a projection report. Read [patterns/projection.md](patterns/projection.md).

## Rules

- Prefer contract-first for stable endpoint behavior that should become a durable product/API promise.
- Use simple mode when the user explicitly wants an imperative check, browser/extension/plugin runtime behavior, or a quick reproduction probe.
- Do not jump straight into code when the user really needs a gap report or test plan first.
- If the user shifts intent mid-task (simple ↔ contract-first), re-route here.
- Prefer stable `package.json` scripts before wiring CI providers.
- Prefer the init-generated `discover`, `doctor`, `sync`, and `upload` scripts
  over retyping Cloud commands. Use doctor as a read-only preflight; still get
  explicit authorization before sync/upload.
- When stable coverage lives in `tests/` or `contracts/`, point the user to CI next.
- Ensure the project has `typecheck` + `lint` gates and run both before "done" (SKILL rule 29). A green `glubean run` alone misses type errors and deprecated APIs — retrofit the gates if missing. See [patterns/type-safety.md](patterns/type-safety.md).

## Deep refs

- Promotion (simple mode only): [patterns/promotion.md](patterns/promotion.md)
- Type safety + deprecation gates: [patterns/type-safety.md](patterns/type-safety.md)
- CI: [ci-workflow.md](ci-workflow.md)
- MCP: [mcp.md](mcp.md)
