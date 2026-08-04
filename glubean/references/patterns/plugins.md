# Plugins

Glubean plugins extend `configure()` with additional capabilities. Each plugin is a separate npm package.

| Plugin | Purpose | Install | Docs |
|--------|---------|---------|------|
| `@glubean/auth` | Auth strategies: bearer, basic, apiKey, OAuth2, withLogin | `npm install @glubean/auth` | [auth.md](auth.md) |
| `@glubean/oauth-code` | OAuth authorization code flow (interactive, explore mode) | `npm install @glubean/oauth-code` | [auth.md](auth.md) |
| `@glubean/browser` | Browser testing: Puppeteer, auto-tracing, screenshots, unpacked Chrome extensions, native Side Panels | `npm install @glubean/browser` | [browser.md](browser.md) |
| `@glubean/graphql` | GraphQL query/mutation helpers | `npm install @glubean/graphql` | [graphql.md](graphql.md) |
| `@glubean/grpc` | gRPC client with proto loading | `npm install @glubean/grpc` | [docs: sdk/plugins/grpc](../docs-index.md); `defineGrpcCase` usage in [attachment-model.md](attachment-model.md) |

## Manifest-based plugins: install the manifest

Some plugins ship two things: a **client factory** (used in `configure()`) and a **manifest** (registers custom matchers and protocol adapters globally). The client factory alone is not enough — the manifest must be installed exactly once per process, before any test or contract file loads.

Install manifests in `glubean.setup.ts` at the project root:

```typescript
// glubean.setup.ts
import { installPlugin } from "@glubean/sdk";
import graphqlPlugin from "@glubean/graphql";

await installPlugin(graphqlPlugin);
```

`glubean run`, the VS Code extension, and MCP all discover and execute `glubean.setup.ts` automatically before loading any test or contract file. The file runs exactly once per process.

### Which plugins need a manifest?

| Plugin | Needs manifest in `glubean.setup.ts`? |
|--------|--------------------------------------|
| `@glubean/auth` | No — configure via `configure({ plugins: { auth: authPlugin(...) } })` |
| `@glubean/oauth-code` | No |
| `@glubean/browser` | No — configure via `configure({ plugins: { chrome: browser({...}) } })` |
| `@glubean/graphql` | **Yes** — registers `graphql` contract protocol and `toHaveGraphql*` matchers |
| `@glubean/grpc` | **Yes** — registers `grpc` contract protocol and gRPC matchers |

### If `glubean.setup.ts` doesn't exist

Create it at the project root. If the project only uses HTTP contracts and built-in matchers, the file can stay empty:

```typescript
// glubean.setup.ts
export {};
```
