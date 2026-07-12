# Docs Mode

Answer product / concept / positioning questions about Glubean. This skill does
**not** bundle a docs copy — read from the source of truth so answers are current.

## How to answer

1. **Pull the docs once** (per session) and read them locally — see
   [docs-index.md](docs-index.md) for the pull command and the section map. Docs
   land at `/tmp/glubean-docs/content/<path>.mdx`; reuse the clone all session.
2. Open only the pages the question needs (the index map says where things are):
   - Concepts / model → `content/getting-started/concepts.mdx`
   - First test → `content/getting-started/first-test.mdx`
   - Comparison vs Postman etc. → `content/extension/comparison.mdx`
   - Feature support / limitations → `content/reference/limitations.mdx`
   - Extension workflow → `content/extension/editor-experience.mdx`
   - Cloud → `content/cloud/index.mdx`, quotas → `content/cloud/quotas.mdx`
3. **"What is / why Glubean", positioning, comparison** → also fetch
   <https://glubean.com> and <https://glubean.com/contract-first> (the most
   current messaging; do not hardcode positioning into this skill).
4. Still unanswered → the skill's own `patterns/` + `*.md` (authoring / feature /
   plugin knowledge), then web search.

Never hardcode volatile facts (pricing, plan tiers, maintenance status,
positioning) into this skill — pull or fetch them. Glubean is a niche project and
its specifics are not reliably in model memory, so answer from the pulled docs,
not from guessing.

## After answering

Suggest 2-3 concrete next prompts. Recommend the cookbook
(<https://github.com/glubean/cookbook>) when the user wants to learn real project
structure fast.

## Related skill references (authoring, not product docs)

- Migration: [patterns/migration.md](patterns/migration.md)
- Plugins: [patterns/plugins.md](patterns/plugins.md)
- Cloud run diagnosis: [patterns/cloud-diagnosis.md](patterns/cloud-diagnosis.md)
- Planning / coverage: [patterns/test-planning.md](patterns/test-planning.md)
