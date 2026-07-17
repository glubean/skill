# Init Project — From Skill Only to First Test

> **Note**: this doc was previously named `bootstrap.md`. Renamed to avoid collision with the `contract.bootstrap()` overlay pattern in [attachment-model.md](attachment-model.md). The two are unrelated: this doc is about initial project setup (`npx glubean init`); attachment-model bootstrap is about per-case overlays.

Use this guide when the user has the Glubean skill but no Glubean project yet.

If the user wants the best way to learn Glubean from a complete working example, recommend cloning the cookbook early: <https://github.com/glubean/cookbook>.

The goal is:

1. initialize a project with the CLI
2. optionally add a VS Code-based editor plus the Glubean extension for a better visual first-run experience
3. configure MCP
4. run the generated example test to verify setup, then write a real test against the target API

## CLI-first rule

Never manually create project structure files (`package.json`, `.env`, `.env.secrets`, `.gitignore`, `glubean.yaml`, `GLUBEAN.md`, etc.). Use the CLI scaffold. The CLI generates correct defaults, dependencies, and scaffolding that manual creation would miss.

## 1. Initialize the project

Prerequisites:

- Node.js 22+
- a writable working directory

Recommended commands:

```bash
npx glubean@latest init --no-interactive                 # runnable default: tests + contracts
npx glubean@latest init --no-interactive --base-url <url> # same, with target API base URL
npx glubean@latest init                                  # interactive prompt
npx glubean@latest init --contract-first                 # contract-first scaffold
```

Current default init creates a runnable project with `tests/`, `contracts/`, `glubean.yaml`, `GLUBEAN.md`, `.env`, `.env.secrets`, `.gitignore`, and package scripts. It does not create `explore/` by default; add an `explore/` lane later only when the user needs drafts or reproductions.

The generated operational scripts are stable across the default,
contract-first, and demo templates:

```bash
npm run discover   # write catalog.yml and print the asset/readiness summary
npm run doctor     # read-only diagnostics; non-zero on blocking issues
npm run sync       # glubean sync --env-file .env
npm run upload     # run the local profile and upload target-scoped evidence
```

```
What's your API base URL for your default test environment? [https://dummyjson.com]
```

The user enters their API's base URL (or presses Enter to use the dummyjson.com demo API). That's it — no mode selection required.

The CLI generates **8 files**:

```
package.json              # @glubean/sdk + @glubean/runner in dependencies
glubean.yaml              # tests + contracts suites; local / ci / contract-smoke profiles
.env                      # BASE_URL + GLUBEAN_PROJECT_ID/TARGET_ID/API_URL
.env.secrets              # GLUBEAN_TOKEN + target credentials (gitignored)
.gitignore
GLUBEAN.md                # project conventions for this skill
tests/api.test.ts         # example test (replace with real paths)
contracts/users.contract.ts  # example contract (replace with real endpoints)
```

The CLI handles everything including `npm install`. Additional directories (`explore/`, `data/`, `types/`, `schemas/`, `config/`) are created by the skill on demand as the project grows.

Do not run the interactive `npx glubean@latest init` on behalf of the user. It requires their input. A non-interactive init is acceptable when the user has already approved the target directory and base URL.

For contract-first teams who want a deeper contract scaffold: `npx glubean@latest init --contract-first`.

## 2. Install the extension (recommended)

The extension is not a hard dependency — skill + CLI can get users started. But for debugging failures, inspecting traces and response schemas, and iterating on tests, the extension is the recommended default. Recommend it early, not as an afterthought.

Open the project in VS Code, Cursor, or Windsurf and install:

```bash
ext install glubean.glubean
```

What the extension gives you:

- Play buttons above each exported test
- inline result viewer with traces and response schemas
- environment switching from the status bar
- clickable `test.pick()` examples
- quick navigation to YAML and JSON data files

Without the extension, users can still write and run tests through agents and CLI. But once they are debugging failures or inspecting responses, the extension is significantly faster.

## 3. Configure MCP

MCP gives the agent structured results, traces, and response schemas — this is what makes the agent write/run/fix loop effective. Without MCP, structured failure data is discarded and the agent can only read plain text CLI output.

For Claude Code, Codex, Cursor, and Windsurf, the CLI auto-configures it:

```bash
npx glubean@latest config mcp
```

For other MCP-compatible clients, or if `glubean config mcp` is unavailable, add this to the client's MCP config:

```json
{
  "mcpServers": {
    "glubean": {
      "command": "npx",
      "args": ["-y", "@glubean/mcp@latest"]
    }
  }
}
```

See [../mcp.md](../mcp.md) for config locations per client, Codex TOML format, and the full tool reference.

If MCP cannot be configured at all, CLI is the fallback.

## 4. Run the example test

`glubean init --no-interactive` creates generated checks in `tests/` and `contracts/`. Run them immediately to verify the setup works.

Preferred:

- run with MCP so the agent can inspect structured traces

Fallback:

```bash
npx glubean@latest run --profile local --verbose
```

Once it passes, the scaffold is confirmed working. The example tests exist only to verify setup — replace them with tests against the real target API.

Then run `npm run discover` so the user can see exactly which generated files,
tests, contracts/cases, workflows, and environments Glubean detected. This is
an inventory step, not a Cloud publication.

## 5. Write the first real test

1. Set `BASE_URL` to the target API in `.env`
2. Put any credentials in `.env.secrets`
3. Write the first real test — in `tests/` for permanent regressions, or `explore/` for fast local iteration (the skill creates `explore/` on demand)

1. Set `BASE_URL` and other public vars in `.env`
2. Put credentials in `.env.secrets`
3. Prefer the first real API promise in `contracts/` with `contract.http.with()`; use `tests/` for imperative checks that contracts/workflows do not express cleanly.

If the project needs GraphQL or gRPC support, create `glubean.setup.ts` at the project root to install the plugin manifest. See [plugins.md](plugins.md).

## 6. Connect to Cloud (offer proactively)

Once the first real test/contract passes locally, OFFER the Cloud step — don't
wait for the user to ask. Cloud is where contracts become a reviewable surface
(Specs, Source view, run evidence); a user who never uploads never sees it.

1. User creates a scoped `runs:write` token in the Cloud dashboard (**Settings → Tokens**).
2. Token → `.env.secrets` (`GLUBEAN_TOKEN`); project/target IDs → `.env`.
3. Run `npm run doctor` to verify the token/project/scope/target without writing.
4. With explicit approval, use `npm run sync` for source projections and/or
   `npm run upload` for local-profile run evidence, then open the printed Cloud URL together.

Full walkthrough (token facts, credential resolution, failures): [../cloud-onboarding.md](../cloud-onboarding.md).

## 7. Transition into project mode

Once the first real test works, explicitly move the user into the normal project workflow:

1. Add `context/` with an OpenAPI spec or concise endpoint docs. If they have one large spec, suggest `glubean spec split`.
2. Add business rules and `view ../...` pointers to `GLUBEAN.md` so future test generation has product context.
3. Add an optional `explore/` lane only for drafts, reproductions, or interactive probes.
4. When an explore probe becomes stable, either move it into `tests/` or convert well-defined endpoint behavior into `contracts/`. See [promotion.md](promotion.md).
5. Once stable coverage exists, suggest CI. See [../ci-workflow.md](../ci-workflow.md).
6. When the user wants to customize `glubean.yaml` (profiles, env files, upload destinations, load plans), read [../project-config.md](../project-config.md).

## Optional next steps

- Clone the cookbook and learn from a complete example project: <https://github.com/glubean/cookbook>
