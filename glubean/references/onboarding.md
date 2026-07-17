# Onboarding

Goal:

1. Choose the right starting path.
2. Install the extension.
3. Configure MCP.
4. Get the user into a real Glubean project.

Preferred order:

1. Ask whether the user wants to learn from the cookbook or start in their own repo.
2. Recommend the extension in VS Code / Cursor / Windsurf: `glubean.glubean`.
3. Configure MCP with `npx glubean@latest config mcp`. If that is unavailable, use the MCP config block in [mcp.md](mcp.md) for the user's editor/client.
4. If the user wants their own repo, decide whether this should be a separate verification project. For a known target API/base URL, use `npx glubean@latest init --no-interactive --base-url <url>`; for a user-driven prompt, have them run `npx glubean@latest init` interactively. Use `--contract-first` when they explicitly want a contract-first scaffold.
5. After init, use `npm run discover` to show the generated file/test/contract/workflow inventory. Do not treat missing Cloud credentials as a local authoring failure.
6. If the user is migrating from existing assets (Postman, Apifox, OpenAPI, `.http`, cURL, legacy tests), run init first, then follow [patterns/migration.md](patterns/migration.md).
7. Once the first local run is green, offer the Cloud step (token + `--upload`) — see [cloud-onboarding.md](cloud-onboarding.md). After credentials are configured, use `npm run doctor` as the read-only readiness check before an owner-approved `npm run sync` or `npm run upload`. Don't leave the user local-only by default.
8. Once a repo exists, switch to [project-mode.md](project-mode.md).

Rules:

- Do not hand-create scaffold files such as `package.json`, `.env`, `.env.secrets`, `.gitignore`, `glubean.yaml`, or `GLUBEAN.md`.
- Treat scratch mode as an extension-only quick demo path. Mention it only if the user explicitly asks for the fastest zero-config editor experience.
- Recommend the cookbook early when the user wants a complete example project: <https://github.com/glubean/cookbook>.

Deep refs:

- Setup details: [patterns/init-project.md](patterns/init-project.md)
- MCP details: [mcp.md](mcp.md)
- Cloud connection (token + first upload): [cloud-onboarding.md](cloud-onboarding.md)
- `glubean.yaml` structure: [project-config.md](project-config.md)
- Extension quick start: [docs: extension/quick-start](docs-index.md)
