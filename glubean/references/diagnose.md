# Diagnose — Project Health Checklist

Use this reference to evaluate whether a Glubean project is set up correctly.
Agents should run through this checklist before writing tests in a project they haven't seen before, or when something feels off.

## Project structure

A well-initialized project has this layout. Items marked **(required)** must exist; **(recommended)** should exist for best-practice projects.

```
package.json          (required)  — @glubean/sdk + @glubean/runner in dependencies
.env                  (required)  — must contain BASE_URL
.env.secrets          (required)  — gitignored, holds credentials
.gitignore            (required)  — must ignore .env.secrets, .env.*.secrets, node_modules/, .glubean/, *.result.json, local/
GLUBEAN.md            (recommended) — project-specific conventions for AI skill
contracts/            (recommended) — contract.http.with() endpoint specs; may colocate workflow() specs
workflows/            (optional)     — workflow() lifecycle specs when separated from contracts/
tests/                (recommended) — permanent regression tests, run in CI
explore/              (recommended) — exploratory tests, interactive iteration
schemas/              (recommended) — shared Zod response schemas
types/                (recommended) — shared TypeScript response types
data/                 (recommended) — test data files (JSON, CSV, YAML)
context/              (recommended) — OpenAPI specs, endpoint docs for AI reference
local/                (optional)  — personal tests, gitignored
config/               (optional)  — shared HTTP client configuration (configure())
```

### What to check

| Check | How to verify | Fix |
|---|---|---|
| package.json exists | File exists at project root | See init rule below |
| @glubean/sdk in dependencies | Read package.json | See init rule below |
| @glubean/runner in dependencies | Read package.json | Must be a DIRECT dep in `dependencies` (NOT devDependencies, NOT only transitive via the `glubean` CLI). pnpm skips devDependencies under `--prod`/`NODE_ENV=production`; the VSCode extension probes `node_modules/@glubean/runner` at startup — if missing, falls back to its bundled runner which resolves a SECOND `@glubean/sdk` instance → `configure()` throws "values can only be accessed during test execution". Fix: `npm i @glubean/runner@<sdk-version>`. See [patterns/configure.md](patterns/configure.md) "Runner must be installed" |
| .env exists with BASE_URL | File exists, contains `BASE_URL=` | See init rule below, then set the real URL |
| .env.secrets exists | File exists (can be empty) | See init rule below |
| .gitignore has Glubean entries | Contains `.env.secrets`, `.glubean/`, `*.result.json` | See init rule below; for partially initialized repos, `--overwrite` may be appropriate |
| contracts/ exists when using contract-first workflow | Directory exists | Create during project setup or contract-first adoption |
| workflow files use `workflow()` | Search for `workflow(` exports in contracts/ or workflows/ | Convert old `contract.flow()` files when touching them |
| tests/ or explore/ exists | Directory exists | See init rule below |
| types/ exists | Directory exists | Create `types/` if the project is otherwise initialized; otherwise see init rule below |
| No inline types in tests/ | Grep for `\.json<{` in tests/ files | Move inline types to `types/*.ts` |
| No inline types in explore/ | Acceptable — explore/ allows inline types for speed | No action needed |
| GLUBEAN.md exists | File exists at project root | See init rule below |

### Runner resolution pitfall — wrong version, not just "not found" (VSCode)

The `@glubean/runner` row above covers the **missing** runner case (falls back to
the bundled runner → second sdk instance → `configure()` throws). There is a
second, subtler shape: the editor resolves a runner that **is present but is the
wrong version**, with the same end symptom.

The VSCode extension resolves runner in three steps — (1) probe
`<project>/node_modules/@glubean/runner`; (2) if absent but the `glubean` CLI is
installed, resolve runner *through the CLI* via Node module resolution; (3)
bundled fallback. Step 1 checks only the project's own top level; **step 2 walks
up every ancestor `node_modules` plus global / `npm link` locations.** So when the
project level has no runner, step 2 can bind a runner from a **monorepo root**, a
**globally-installed / linked** copy, or one **pinned by a different CLI version**
— any of which may differ from the project's `@glubean/sdk`. That runner pulls
its *own* sdk → dual instance → `configure() values can only be accessed during
test execution`, identical to the missing-runner symptom.

| Check | How to verify | Fix |
|---|---|---|
| Editor resolved a matching runner | Open the **Glubean output channel**; read the `runner: ...` line. `resolved via glubean CLI from <path>` with a version ≠ your `@glubean/sdk`, or a `<path>` outside the project (monorepo root / global / linked), is the smell. `vendored ...` means it found none. | Install runner at the matching version **in the package you open** (not only the monorepo root): `npm i @glubean/runner@<sdk-version>`, then reload the window so step 1 wins. See [patterns/configure.md](patterns/configure.md) "When the editor resolves a *wrong-version* runner". |

> Note (mechanism): the extension reads the resolved runner's version only for
> that log line — it does **not** gate on sdk/runner version compatibility. A
> mismatched-but-resolvable runner loads silently; the output-channel line is the
> only signal.

### If project structure is missing

Do not create these files manually. Prompt the user to run:

```bash
npx glubean@latest init                  # asks for base URL, generates 8-file scaffold
npx glubean@latest init --contract-first # deeper contract-first scaffold
```

The CLI handles package.json, dependencies, .env, .env.secrets, .gitignore, example tests + contracts, and runs `npm install`.

## Environment and secrets

| Check | How to verify | Fix |
|---|---|---|
| BASE_URL is set and valid | .env contains `BASE_URL=https://...` | Edit .env — must be absolute http/https URL |
| Secrets are in .env.secrets, not .env | Grep .env for tokens, passwords, keys | Move credentials to .env.secrets |
| .env.secrets is gitignored | .gitignore contains `.env.secrets` | Add to .gitignore |
| No hardcoded secrets in test files | Grep tests/ and explore/ for API keys, passwords | Replace with `{{SECRET_NAME}}` via configure() |
| Multi-environment files follow naming | .env.staging, .env.staging.secrets | Consistent `{name}` and `{name}.secrets` pairing |

## Test file conventions

| Check | How to verify | Fix |
|---|---|---|
| Files use `.test.ts` extension | Glob `**/*.test.ts` | Rename — only `.test.ts`, `.test.js`, `.test.mjs` are discovered |
| Tests are exported | Each test uses `export const` | Add `export` — unexported tests are invisible |
| Test IDs are kebab-case | Read test id parameters | Rename to kebab-case |
| Test IDs are unique across project | Scan all test files for duplicate IDs | Fix duplicates |
| Every test has tags | Check for `tags: [...]` in test metadata | Add tags — `["smoke"]`, `["api"]`, `["explore"]`, etc. |
| One export per endpoint | Count exports vs endpoints per file | Split multi-endpoint exports into separate tests |
| Builder mode used for teardown | Tests that create resources use `.setup()` / `.teardown()` | Refactor to builder — quick mode has no teardown |
| No `.json<any>()` | Grep for `.json<any>` | Replace with a proper type from types/ |

## Directory conventions

| Directory | Purpose | Style rules |
|---|---|---|
| `contracts/` | `contract.http.with()` endpoint specs; optional colocated `workflow()` specs | Contract source of truth; `description` / `given` on each case explains intent; may be draft or expected-red before implementation catches up |
| `workflows/` | `workflow()` lifecycle specs | Cross-endpoint business journeys composed from contract cases |
| `tests/` | Regression, CI | Types in `types/`, builder for CRUD, full assertions |
| `explore/` | Interactive exploration | Inline types OK, individual exports per operation, quick iteration |
| `data/` | Test data | JSON, CSV, YAML — never hardcode payloads in test files |
| `types/` | Shared response types | One file per service/domain, used by tests/ |
| `schemas/` | Shared Zod schemas | One file per validation domain |
| `context/` | API reference | OpenAPI specs, endpoint docs — AI reads these before writing tests |
| `local/` | Personal scratch | Gitignored, for experiments that won't be shared |
| `config/` | Shared clients | `configure()` calls, plugin setup |

## Agent workflow

When entering a project for the first time:

1. Check the project structure above.
2. If the project is missing core structure, prompt the user to run `npx glubean@latest init` — do not create files by hand.
3. Detect the mode:
   - `contracts/` present with `.contract.ts` files → **contract-first mode**
   - Only `tests/` and/or `explore/` → **simple mode** (default)
   - Both present → read `GLUBEAN.md` for project convention, fall back to simple mode if unclear
4. If the project exists but has convention issues (inline types in tests/, missing tags, hardcoded secrets), fix them by refactoring.
5. Read `GLUBEAN.md` if it exists — it overrides defaults. If it contains `view ./...` or `view ../...`, read those files too.
6. Proceed per the detected mode:
   - Simple mode → [test-after-workflow.md](test-after-workflow.md)
   - Contract-first mode → [contract-first.md](contract-first.md)
