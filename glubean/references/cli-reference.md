# Glubean CLI Reference

> **Skill install:** The Glubean skill is now installed via Agent Skills standard: `npx skills add glubean/skill`. SDK reference docs are bundled with the skill — no separate download needed.

## Commands Overview

| Command | Purpose |
|---------|---------|
| `glubean run` | Run tests locally (a profile, a target, or both) |
| `glubean load` | Run load tests locally (a .load.ts plan) + optional upload |
| `glubean ci run` | Run the `ci` profile (= `glubean run --profile ci`) |
| `glubean discover` | Write an asset/environment catalog and show sync/upload readiness |
| `glubean doctor` | Print actionable asset/readiness diagnostics; exit non-zero when blocked |
| `glubean sync` | Sync source-derived projections to Cloud Specifications/OpenAPI |
| `glubean contracts` | Project contract specs as markdown, JSON, OpenAPI, or named projections |
| `glubean env` | Show or switch the active `.env` file |
| `glubean scan` | Generate metadata.json from test files |
| `glubean dry-run` | Project test shape without executing tests |
| `glubean login` | Authenticate via device authorization (RFC 8628) — issues a `glb_` token |
| `glubean init` | Initialize a new test project |
| `glubean redact` | Preview redaction on a result JSON file |
| `glubean config mcp` | Install MCP server via `npx add-mcp` (auto-detects installed AI tools) |
| `glubean spec split` | Dereference $refs and split OpenAPI spec into per-endpoint files |
| `glubean patch` | Merge an OpenAPI spec with its `.patch.yaml` overlay |
| `glubean validate-metadata` | Validate metadata.json against local test files |

---

## glubean run

Run tests from a file, directory, or glob pattern.

```bash
glubean run                              # Run the `local` profile (from glubean.yaml)
glubean run --profile ci                 # Run a named profile
glubean run tests/api/                   # Run a directory (ad-hoc, no profile)
glubean run tests/api/health.test.ts     # Run a single file
glubean run "tests/**/*.test.ts"         # Run by glob pattern
```

### Filtering

```bash
glubean run --filter smoke               # Match test name or ID substring
glubean run --tag api                    # Match exact tag
glubean run --tag api --tag auth         # Multiple tags (OR by default)
glubean run --tag api --tag auth --tag-mode and  # All tags must match
glubean run --pick basic,edge-case       # Select specific test.pick examples by key
```

### Output & Debugging

```bash
glubean run --verbose                    # Show traces, assertions in console
glubean run --log-file                   # Write logs to <testfile>.log
glubean run --log-file --pretty          # Pretty-print JSON in log files
glubean run --result-json                # Write results to .result.json
glubean run --result-json results.json   # Write to custom path
glubean run --reporter junit             # JUnit XML output
glubean run --reporter junit:report.xml  # JUnit to specific file
glubean run --emit-full-trace            # Include full request/response in traces
glubean run --inspect-brk                # Attach V8 debugger (pauses until attached)
```

### Failure Handling

```bash
glubean run --fail-fast                  # Stop on first failure
glubean run --fail-after 3               # Stop after 3 failures
```

For CI mode (fail-fast + junit reporter), define a `ci` profile in
`glubean.yaml` and run `glubean ci run` — there is no `--ci` flag.

### Cloud Upload

Uploads are **target-scoped** — every run belongs to a target under a project.

```bash
glubean run --upload                                                  # Run + upload to Cloud
glubean run --upload --upload-target tgt_abc                          # Specify target (or GLUBEAN_TARGET_ID env)
glubean run --upload --project prj_abc --upload-target tgt_abc --token glb_xxx  # Full explicit
```

Uploads POST to `/v1/projects/{projectId}/targets/{targetId}/runs`. The CLI sends a
`clientRunId` (a UUID generated once per run, reused across retries) so re-uploads
**replace** rather than duplicate — ingest is idempotent.

### Profile & config

```bash
glubean run --profile ci                 # Resolve a named profile from glubean.yaml
glubean run --profile ci --suite tests   # Narrow a multi-suite profile to one suite
glubean run --env-file .env.staging      # Use alternate .env file
glubean run --config ./other/glubean.yaml  # Load an alternate glubean.yaml
glubean run --trace-limit 50             # Keep up to 50 trace files per test (default: 20)
```

---

## glubean load

Run load-test plans — `.load.ts` files that define a `loadRunner(...)`.
`glubean load` selects plans by explicit target (`file`, `dir`, or glob). It
does not resolve `glubean.yaml` profiles for load selection in the current CLI.
The `loadRunner(...)` owns virtual-user concurrency, duration, traffic mix, and
load thresholds.

```bash
glubean load                             # Discover and run *.load.ts under the project
glubean load tests/load/shop.load.ts     # Run a single load plan ad hoc
glubean load tests/load/                 # Run every *.load.ts under a dir ad hoc
glubean load tests/load/ --upload        # Upload load artifacts
glubean load tests/load/ --upload-target tgt_abc    # Override the upload target
```

A load run produces a **LoadArtifact**: latency percentiles, throughput, error rate,
per-endpoint/step breakdown, and threshold results.

See [load-testing.md](load-testing.md) for authoring load plans.

---

## glubean ci run

Run the `ci` profile from `glubean.yaml`. Equivalent to `glubean run --profile ci`.
Suites, fail-fast, reporters, and thresholds all come from `profiles.ci` — see
[ci-workflow.md](ci-workflow.md).

```bash
glubean ci run                           # Run the ci profile
glubean ci run --upload                  # ...and upload results to Cloud
glubean ci run --suite tests             # Narrow to one suite
```

---

## glubean discover

Build a deterministic catalog of recognized source files, tests, contracts and
cases, workflows, load plans, OpenAPI paths, environments, and separate
sync/upload readiness. It never syncs or uploads.

```bash
glubean discover                         # Write <project>/catalog.yml
glubean discover --out catalog.json      # Infer JSON from the extension
glubean discover --out - --format yaml   # Catalog on stdout
glubean discover --filter type:contract  # type:, file:, tag:, id:, env:
glubean discover --offline               # Skip the read-only Cloud check
glubean discover --strict                # Exit non-zero on blocking issues
```

When credentials exist, the read-only Cloud check verifies the token, project,
writable role, `runs:write` scope, and upload target and returns the canonical
project URL. The catalog records only `tokenPresent`; it never writes the token
value.

## glubean doctor

Use the same discovery engine for problem-focused output. Doctor writes no file
by default and exits 1 for blocking asset or readiness failures.

```bash
glubean doctor
glubean doctor --filter env:production
glubean doctor --out doctor.json
```

Current init templates expose both commands plus the Cloud actions as stable
scripts:

```bash
npm run discover
npm run doctor
npm run sync      # glubean sync --env-file .env
npm run upload    # glubean run --profile local --upload
```

Doctor is only a read-only preflight. Do not infer authorization to execute
`sync` or `upload` from a successful result.

---

## glubean sync

Sync source-derived projections to Cloud without running tests.

```bash
glubean sync                             # Sync current project projections
glubean sync --env-file .env.staging     # Load project/token vars from an env pair
glubean sync --project prj_abc123        # Override destination project
glubean sync --allow-empty               # Intentionally clear project projections
```

Sync is **project-scoped**, not target-scoped. It publishes `test()`,
`contract.http.with()`, `contract.browser.with()`, plugin-backed contracts,
`workflow()`, and OpenAPI-shaped projections for Specifications and agent/spec
context. It does not upload run evidence. Current Cloud code authorizes these
writes with `runs:write`; see the token note in [docs: cloud/tokens](docs-index.md).

---

## glubean contracts

Project contract specs locally.

```bash
glubean contracts                         # Markdown outline
glubean contracts --format json           # Machine-readable projection
glubean contracts --format openapi        # OpenAPI output
glubean contracts --projection all        # Run named glubean.yaml projections
```

Use this for local reviews, coverage reports, and OpenAPI generation before or
alongside `glubean sync`.

---

## glubean scan

Generate metadata.json from test files. Used for inspecting test inventory and as a CI drift gate (with `validate-metadata`).

```bash
glubean scan                             # Scan current directory
glubean scan --dir ./tests               # Scan specific directory
glubean scan --out metadata.json         # Custom output path
```

---

## glubean login

Authenticate to Glubean Cloud. The intended flow is **device authorization**
(RFC 8628): the CLI requests a device code, opens the browser to a verification
URL, polls until you approve, then stores a `glb_` token in
`~/.glubean/credentials.json` (optionally bound to a default project).

> **Today, use `--token`.** The device-authorization server endpoints are not
> live yet, so create a `glb_` token in the dashboard and persist it with
> `glubean login --token glb_…` (or just set `GLUBEAN_TOKEN` in `.env.secrets`).

```bash
glubean login --token glb_xxx            # Persist a token directly (current path)
glubean login --project prj_abc          # Bind a default project
glubean login                            # Device-authorization flow (browser) — pending server support
glubean login --no-browser               # Print the URL instead of opening it
glubean login --auth-url <url>           # Override the auth endpoint
```

---

## glubean init

Initialize a new test project.

```bash
glubean init --no-interactive            # Runnable default scaffold: tests + contracts
glubean init --no-interactive --base-url https://api.example.com
glubean init                             # Interactive prompt in current directory
glubean init --contract-first            # Contract-first scaffold
```

Current default init creates: `package.json`, `glubean.yaml` (tests + contracts suites, `local`/`ci`/`contract-smoke` profiles), `tests/`, `contracts/`, `.env`, `.env.secrets`, `.gitignore`, and `GLUBEAN.md`. It does not create `explore/` by default. Its package scripts include `discover`, `doctor`, `sync`, and `upload`; the upload script runs the stable `local` profile.

---

## glubean redact

Preview redaction on a result JSON file. Applies configured redaction rules to see what would be masked.

```bash
glubean redact                           # Redact default glubean-run.result.json
glubean redact -i results.json           # Redact specific file
glubean redact --stdout                  # Output to stdout
```

---

## glubean config mcp

Configure the Glubean MCP server for AI coding tools.

```bash
glubean config mcp                            # Install via npx add-mcp (auto-detects all tools)
glubean config mcp --remove                   # Remove MCP configuration
glubean config mcp --remove --target cursor   # Remove for a specific tool
```

---

## glubean spec split

Dereference `$ref`s and split an OpenAPI spec into per-endpoint files for AI consumption.

```bash
glubean spec split openapi.yaml          # Split to <name>-endpoints/ directory
glubean spec split openapi.yaml -o out/  # Custom output directory
```

---

## glubean patch

Merge an OpenAPI spec with its `.patch.yaml` overlay and write the complete spec.

```bash
glubean patch openapi.yaml               # Auto-discover .patch.yaml
glubean patch openapi.yaml --patch custom.patch.yaml
glubean patch openapi.yaml -o merged.json
glubean patch openapi.yaml --stdout      # Write to stdout
```

---

## glubean validate-metadata

Validate metadata.json against local test files to detect drift.

```bash
glubean validate-metadata                # Validate in current directory
glubean validate-metadata -d ./tests     # Specify project root
```

---

## Environment Variables

| Variable | Purpose | Used by |
|----------|---------|---------|
| `GLUBEAN_TOKEN` | Auth token (`glb_` prefix) | `run --upload`, `load --upload`, `ci run --upload`, `sync` |
| `GLUBEAN_PROJECT_ID` | Project short ID (e.g. `prj_…`) | `run --upload`, `load --upload`, `ci run --upload`, `sync` |
| `GLUBEAN_TARGET_ID` | Target short ID (e.g. `tgt_…`) | `run --upload`, `load --upload` |
| `GLUBEAN_API_URL` | Glubean Cloud API host, e.g. `https://api.staging.glubean.com`; the CLI derives the platform ingest host | cloud uploads and sync |
| `GLUBEAN_PLATFORM_API_URL` | Platform ingest host override | cloud uploads and sync |

---

## Workflow: AI-Assisted Test Writing

```bash
# 1. Write tests (manually or with AI — point AI at your OpenAPI spec directly)

# 2. Inventory, run, and verify
npm run discover
glubean run --verbose

# 3. Store a glb_ token in .env.secrets or pass --token

# 4. Read-only Cloud readiness check
npm run doctor

# 5. With publication approval, upload evidence and sync source projections
npm run upload
npm run sync
```
