# Type safety & deprecation guardrails

Glubean projects are TypeScript. Two failure modes slip past a passing `glubean run`:

1. **Type errors** — the runner executes via `tsx` (no typecheck), so a contract can
   run green while `tsc` would reject it. Untyped `verify(ctx, res)` callbacks hide
   real mistakes.
2. **Deprecated APIs** — **`tsc` has NO deprecation diagnostic at all** (not an error,
   not a warning). `@deprecated` is only a *suggestion* the editor renders as a
   strikethrough. The only CLI/CI way to catch it is ESLint's
   `@typescript-eslint/no-deprecated`. Zod 4 deprecated a large surface that Zod 3
   used freely (`.passthrough()`, `z.string().uuid()`, …), so projects written for
   Zod 3 silently accumulate deprecated calls.

Add both gates to **any** Glubean project — new or existing, template-scaffolded or
hand-made. They are the difference between "the run passed" and "the code is correct."

## Retrofit recipe (works on old projects too)

Apply this whenever a Glubean project lacks a `typecheck` or `lint` script. Detect
with: no `tsconfig.json`, or `package.json` has no `typecheck`/`lint` script, or no
`eslint.config.js`.

**1. `tsconfig.json`** (if missing):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ES2022"],
    "types": ["node"],
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["contracts/**/*.ts", "tests/**/*.ts"]
}
```

Adjust `include` to the project's actual dirs (`schemas/`, `explore/`, `config/`).

**2. `eslint.config.js`** — focused on deprecation detection. Do **not** pull in
`recommendedTypeChecked`; it drowns the deprecation signal in `any`/style noise.

```js
import tseslint from "typescript-eslint";

// Its job is to surface what tsc cannot — chiefly @deprecated API usage.
export default tseslint.config({
  files: ["contracts/**/*.ts", "tests/**/*.ts"],
  extends: [tseslint.configs.base],
  languageOptions: {
    parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname },
  },
  rules: { "@typescript-eslint/no-deprecated": "error" },
});
```

**3. `package.json`** — scripts + devDeps:

```json
{
  "scripts": {
    "typecheck": "tsc -p tsconfig.json",
    "lint": "eslint contracts tests"
  },
  "devDependencies": {
    "@types/node": "^22",
    "eslint": "^9",
    "typescript": "^5",
    "typescript-eslint": "^8"
  }
}
```

Then `npm install`. Verify both gates run clean: `npm run typecheck` (exit 0) and
`npm run lint` (exit 0). If `lint` reports deprecations, fix them (table below).

## Authoring rules (so the gates stay green)

- **`verify` is async.** The contract-case `verify` type is
  `(ctx, res: T) => Promise<void>`. Write `async verify(ctx, res: T) { … }` — a
  sync `verify(ctx, res) { … }` fails typecheck. Type the `res` parameter (the SDK
  infers it as `any`, which makes every `.some`/`.every` callback an implicit-any
  error under `strict`).

- **Use Zod 4 forms.** Glubean ships Zod 4; the Zod 3 spellings are deprecated:

  | Deprecated (Zod 3) | Zod 4 |
  | --- | --- |
  | `z.object({…}).passthrough()` | `z.object({…}).loose()` (or `z.looseObject({…})`) |
  | `z.object({…}).strict()` | `z.strictObject({…})` |
  | `z.string().email()` | `z.email()` |
  | `z.string().url()` | `z.url()` |
  | `z.string().uuid()` | `z.uuid()` |
  | `z.string().datetime()` | `z.iso.datetime()` |
  | `z.string().ip()` | `z.ipv4()` / `z.ipv6()` |

- **Before "done", run `npm run typecheck` AND `npm run lint`** and report both exit
  0 alongside the `glubean run` result. A green run is not enough on its own.

When scaffolding a new project, include all three files above so the project has the
gates from day one; when a template omits them (older `glubean init` output does),
retrofit them.
