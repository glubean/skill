# Glubean CLI Reference

> **Skill install:** The Glubean skill is now installed via Agent Skills standard: `npx skills add glubean/skill`. SDK reference docs are bundled with the skill — no separate download needed.

## Commands Overview

| Command | Purpose |
|---------|---------|
| `glubean run` | Run tests locally (a profile, a target, or both) |
| `glubean load` | Run load tests locally (a .load.ts plan) + optional upload |
| `glubean ci run` | Run the `ci` profile (= `glubean run --profile ci`) |
| `glubean scan` | Generate metadata.json from test files |
| `glubean login` | Authenticate via device authorization (RFC 8628) — issues a `glb_` token |
| `glubean init` | Initialize a new test project (interactive wizard) |
| `glubean redact` | Preview redaction on a result JSON file |
| `glubean config mcp` | Install MCP server via `npx add-mcp` (auto-detects installed AI tools) |
| `glubean contracts` | Project contract specs as a local report (markdown/JSON/OpenAPI), or write configured `glubean.yaml` projections |
| `glubean sync` | Publish the project's test/contract/workflow definitions to Glubean Cloud (Dashboard Specs) |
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
glubean login --auth-url <url>           # Override the auth endpoint (or GLUBEAN_AUTH_URL)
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

## glubean contracts

Project contract specs (from `contract.http.with()` / `workflow()`) as a local report, or
write the named projections declared in `glubean.yaml`. See [patterns/projection.md](patterns/projection.md).

```bash
glubean contracts                        # Human-readable markdown (md-outline) report
glubean contracts --format json          # Machine-readable report
glubean contracts --format openapi --title "My API"  # Generate an OpenAPI doc
glubean contracts --projection openapi   # Render one named entry from glubean.yaml `projections.contracts`
glubean contracts --projection all       # Render every declared entry, each to its configured `output` path
glubean contracts --config ./other/glubean.yaml --projection all  # Alternate config path
```

`--projection` ignores `--dir`/`--format`/`--title` — those only apply to the ad-hoc report.
This is a **local** operation — it writes files or prints to stdout, it does not talk to
Cloud. For the Cloud-visible equivalent, see `glubean sync` below.

---

## glubean sync

Publish the project's test/contract/workflow definitions (declared metadata + dry-run shape)
to Glubean Cloud, so the team can review them in the Dashboard's **Specs** page. This is
**not** the same as `glubean run --upload` — sync uploads the project's declared SHAPE
(no tests are executed), scoped to the whole project; `run --upload` uploads RUN EVIDENCE,
scoped to a target. See [patterns/cloud-sync.md](patterns/cloud-sync.md) for the full
workflow (generate projections → sync → verify in Dashboard Specs → validate the Specs agent).

```bash
glubean sync                             # Uses GLUBEAN_TOKEN / GLUBEAN_PROJECT_ID / GLUBEAN_API_URL from env or .env.secrets
glubean sync --project prj_abc           # Explicit project (or GLUBEAN_PROJECT_ID)
glubean sync --token glb_xxx             # Explicit token (or GLUBEAN_TOKEN)
glubean sync --env-file .env.staging     # Load a specific env file
glubean sync --allow-empty               # Allow clearing Cloud's projections when the repo has 0 tests/contracts/workflows
```

Always scans the WHOLE project (`--dir` only locates the project root — a subdirectory scan
would make Cloud delete everything outside it, since each sync is a full-snapshot replace).
Set `GLUBEAN_API_URL` to the user's Dashboard host (e.g. `https://api.glubean.com`); the CLI
derives the ingest endpoint automatically. Do not use `--api-url` — it's an internal,
undocumented override for self-hosted setups, hidden from `--help`.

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
| `GLUBEAN_API_URL` | The user's Dashboard host (e.g. `https://api.glubean.com`, `https://api.staging.glubean.com`) — the CLI auto-derives the correct ingest endpoint from it | `run --upload`, `load --upload`, `ci run --upload`, `sync`, `login` |

There is also an internal `GLUBEAN_PLATFORM_API_URL` override (and a hidden `--api-url` flag on every cloud-facing command) for self-hosted/non-standard deployments. Do not tell users to set these as the normal path — `GLUBEAN_API_URL` is the one variable users need.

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
