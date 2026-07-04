# Glubean CLI Reference

> **Skill install:** The Glubean skill is now installed via Agent Skills standard: `npx skills add glubean/skill`. SDK reference docs are bundled with the skill — no separate download needed.

## Commands Overview

| Command | Purpose |
|---------|---------|
| `glubean run` | Run tests locally (a profile, a target, or both) |
| `glubean load` | Run load tests locally (a .load.ts plan) + optional upload |
| `glubean ci run` | Run the `ci` profile (= `glubean run --profile ci`) |
| `glubean scan` | Generate metadata.json from test files |
| `glubean contracts` | Project contract specs as md-outline/json/openapi; `--projection` writes configured `glubean.yaml` projections |
| `glubean sync` | Publish the repo's test-definition projection (tests, contracts, workflows, OpenAPI) to Cloud Dashboard Specs |
| `glubean login` | Authenticate via device authorization (RFC 8628) — issues a `glb_` token |
| `glubean init` | Initialize a new test project (interactive wizard) |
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
glubean run --upload --target tgt_abc                                 # Specify target (or GLUBEAN_TARGET_ID env)
glubean run --upload --project prj_abc --target tgt_abc --token glb_xxx  # Full explicit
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

Run load-test plans — `.load.ts` files that define a `loadRunner(...)`. Mirrors the
flags of `glubean run`.

```bash
glubean load                             # Run the load suite/profile from glubean.yaml
glubean load tests/load/shop.load.ts     # Run a single load plan
glubean load --upload                    # Run + upload the load run (kind=load)
glubean load --upload --target tgt_abc   # Upload to a specific target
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

## glubean scan

Generate metadata.json from test files. Used for inspecting test inventory and as a CI drift gate (with `validate-metadata`).

```bash
glubean scan                             # Scan current directory
glubean scan --dir ./tests               # Scan specific directory
glubean scan --out metadata.json         # Custom output path
```

---

## glubean contracts

Project contract specs (`contract.http.with()` cases, `workflow()` lifecycle specs) as
human-readable or machine-readable output. See [patterns/projection.md](patterns/projection.md)
for the full coverage-report workflow.

```bash
glubean contracts                        # md-outline (human-readable) from --dir (default ".")
glubean contracts --format json          # Machine-readable
glubean contracts --format openapi --title "My API"  # Ad-hoc OpenAPI spec
glubean contracts --projection all       # Write every projections.contracts entry from glubean.yaml
glubean contracts --projection <name>    # Write one named projections.contracts entry
```

`--projection` reads the `projections.contracts` block in `glubean.yaml` (each entry has
`suite`/`target`, `format`, `title`, `output`) and writes every declared entry to its configured
path — it ignores `--dir`/`--format`/`--title`, which only apply to the ad-hoc form above. Use
`--config <path>` to point at a non-default `glubean.yaml`.

---

## glubean sync

Publish the repo's test-definition projection — tests, contracts, workflows, and an OpenAPI
projection — to Cloud for team review in **Dashboard Specs**. This does not run tests and does not
upload run results (`--upload` on `run`/`ci run` does that); sync is about what the API surface
promises, not what a run proved. See [patterns/cloud-sync.md](patterns/cloud-sync.md) for the full
workflow (generate projections → sync → verify Dashboard Specs → validate the Specs agent).

```bash
glubean sync --project prj_abc --env-file .env    # publishes to Cloud, no host setup (0.9.4+)
glubean sync --allow-empty                         # Allow clearing projections when nothing is found
```

| Flag | Purpose |
|---|---|
| `-d, --dir <path>` | Locate the project from this directory (the whole project is always synced) |
| `--project <id>` | Cloud project ID (or `GLUBEAN_PROJECT_ID`) |
| `--token <token>` | Auth token (or `GLUBEAN_TOKEN`) |
| `--token-env <name>` | Read the token from this env var instead of `GLUBEAN_TOKEN` |
| `--env-file <name>` | Env file basename to load (prod-like active envs are refused implicitly) |
| `--allow-empty` | Allow clearing the project's synced projections when no tests, contracts, or workflows are found |

**No host to configure (0.9.4+):** `sync` resolves its token/project the same way `run --upload`
does (sync itself is project-scoped — no `--target`), and auto-derives the correct ingest host from
`GLUBEAN_API_URL`. Nothing sync-specific to set up; on 0.9.3, upgrade first. A 404 on
`/v1/projects/...` on 0.9.4+ usually means a stale `GLUBEAN_PLATFORM_API_URL` override in
`.env`/`.env.secrets` — check that before treating it as a connection problem (see
[Tokens](docs/cloud/tokens.mdx)). See [patterns/cloud-sync.md](patterns/cloud-sync.md) for the full
workflow.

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

Initialize a new test project with interactive wizard.

```bash
glubean init                             # Start wizard in current directory
```

Creates: `package.json`, `glubean.yaml` (suites + `local`/`ci`/`explore` profiles), `tests/`, `explore/`, `types/`, `.env`, `.env.secrets`, `.gitignore`.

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
| `GLUBEAN_API_URL` | Your Glubean host (default: `https://api.glubean.com`) | `run --upload`, `load --upload`, `sync` |

`sync` resolves its token/project the same way `run --upload` does (`sync` is project-scoped, so it
has no `GLUBEAN_TARGET_ID` equivalent), and auto-derives the correct ingest host from
`GLUBEAN_API_URL`. Nothing sync-specific to configure on glubean **0.9.4+** (on 0.9.3, upgrade
first). See [glubean sync](#glubean-sync) above.

---

## Workflow: AI-Assisted Test Writing

```bash
# 1. Write tests (manually or with AI — point AI at your OpenAPI spec directly)

# 2. Run and verify
glubean run --verbose

# 3. Authenticate once (get a glb_ token)
glubean login

# 4. Upload results
glubean run --upload
```
