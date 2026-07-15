# Implementation-Derived Verification

Use this workflow whenever the user asks for tests, contracts, coverage, or
verification for behavior that is already implemented. Do not require the user
to enumerate cases. Derive the useful cases from the implementation and the
available product evidence.

This is a shared analysis workflow. After the analysis, express stable API
promises as contract cases, lifecycle promises as `workflow()`, and imperative
or non-projectable evidence as `test()`.

## Contents

1. [Route](#route)
2. [Authority model](#authority-model)
3. [Locate the behavior](#1-locate-the-behavior)
4. [Build a behavior inventory](#2-build-a-behavior-inventory)
5. [Produce a case matrix](#3-produce-a-case-matrix)
6. [Choose the artifact](#4-choose-the-artifact)
7. [Run and reconcile](#5-run-and-reconcile)
8. [Completion gate](#completion-gate)

## Route

Use this workflow when any of these is true:

- The API or feature already exists and the user asks to write tests or contracts.
- The user asks for coverage, regression protection, or verification without
  listing exact scenarios.
- Source code is available for the endpoint or behavior being verified.
- Existing contracts or tests need deeper coverage.

Skip the full workflow only when the user explicitly asks for a smoke,
reachability, or status-only check. A request for “tests for this endpoint” or
“contracts for this API” is not a smoke request.

## Authority model

Treat sources as evidence with this priority:

1. Confirmed user intent and current product requirements
2. Explicit API documentation and accepted contracts
3. Implementation plus existing tests
4. Runtime observations and traces

Do not automatically turn every implementation detail into a product promise.
When sources disagree, classify the behavior instead of silently choosing:

- **confirmed rule** — supported by intent/docs and implementation
- **implementation-derived rule** — clearly enforced by code but not documented
- **suspected defect** — surprising behavior that should not be frozen into a contract
- **unknown** — cannot be established from available evidence

Ask the user only when a conflict changes the product promise, auth strategy, or
safe execution plan. Do not ask the user to list cases that the source already
reveals.

## 1. Locate the behavior

Find the smallest useful implementation slice. Follow the behavior beyond the
route declaration when necessary:

1. Route, controller, RPC procedure, resolver, or protocol entry point
2. Request parsing and validation schemas
3. Auth, permission, and tenancy middleware
4. Service and domain branches
5. Persistence constraints, relations, and state transitions
6. Error mapping and response serialization
7. Existing unit, integration, and end-to-end tests

Use pointers in `GLUBEAN.md` first. If the implementation is in the current
workspace or an accessible sibling repo, locate it directly rather than asking
the user to paste each file. If the implementation cannot be located, continue
from specs, context, tests, and traces, and state the resulting coverage limit.

## 2. Build a behavior inventory

For each endpoint or operation, extract only behavior supported by evidence:

| Dimension | Inspect for |
|---|---|
| Success variants | Different valid modes, roles, content types, or state-dependent results |
| Inputs | Required/optional fields, types, formats, defaults, normalization |
| Boundaries | Empty, minimum/maximum, before/at/after thresholds |
| Combinations | Cross-field rules and mutually dependent parameters |
| Auth | Unauthenticated, wrong role/scope, tenant/ownership boundaries |
| State | Not found, duplicate, conflict, invalid transition, idempotency |
| Relations | Parent/child existence, foreign keys, cascade or rejection |
| Side effects | Writes, jobs, messages, webhooks, audit records |
| Errors | Explicit throws, mapped domain errors, fallback behavior |
| Response | Status, body variants, headers, schema constraints |

Do not create a Cartesian product of every parameter. Use equivalence classes
and boundary values. Generate combinations only when schemas or control flow
show that fields interact.

## 3. Produce a case matrix

Before authoring, create a compact matrix mapping evidence to proposed cases:

```text
Behavior                         Evidence                    Planned proof
valid create                     handler success branch      executed contract case
duplicate email -> conflict      unique check + error map     executed contract case
name length 1..80                validator + handler          executed boundary cases
admin-only delete                permission middleware       executed auth cases
create -> read -> delete         service lifecycle           executed workflow
background audit event           async side effect            executed test
```

Track the final disposition of every meaningful rule with one of these labels:

- **executed** — a case, workflow, or test sends input that reaches the rule and
  asserts the observable result
- **projected-only** — a request/response schema or description documents the
  rule, but no verification run proves the implementation enforces it
- **excluded/unknown** — execution is unsafe or unavailable, the behavior is
  intentionally not promised, or the evidence is insufficient; record why

Projected-only is useful documentation, but it is a remaining verification gap.
Do not count a Zod constraint, JSON Schema keyword, OpenAPI field, type, or case
description as executed coverage.

Use representative equivalence and boundary cases rather than a Cartesian
product. Independent validation failures may share one request only when the
case asserts every expected issue distinctly. Threshold, cap, precedence,
short-circuit, and calculation branches need inputs that actually reach each
branch; merely describing the rule in a schema is not enough.

For a broad API, share a short plan before writing. If the user already asked to
generate or improve the verification, treat the plan as a progress update and
continue without waiting unless a material ambiguity requires a decision. If
the user asked only for an audit or plan, stop after the gap report.

## 4. Choose the artifact

- Use contract cases for stable externally observable promises.
- Use `workflow()` when the promise spans endpoints or state transitions.
- Use `test()` for imperative probes, implementation-specific evidence,
  browser-heavy behavior, or scenarios that should not become projected API truth.
- Use `contract.bootstrap()` or the relevant session/setup mechanism for stateful
  preconditions; keep contract cases semantic.

For contract syntax, read [patterns/contract-first.md](patterns/contract-first.md),
but do not apply its design-first intent gate or “fix implementation first” rule
to implementation-derived contracts. For tests, continue with
[test-after-workflow.md](test-after-workflow.md).

## 5. Run and reconcile

Run the smallest useful slice first, then expand. When observed behavior differs
from the authored case, classify it before editing either side:

- extraction error — the case misread the implementation or requirement
- implementation defect — behavior violates confirmed intent
- contract/documentation drift — accepted promise is stale
- environment/data problem — evidence is not about product behavior

Never weaken a case merely to obtain green output.

## Completion gate

Do not call implementation-derived verification complete until:

- Every discovered meaningful branch or constraint appears in a coverage ledger
  as executed, projected-only, or excluded/unknown.
- Projected-only entries are reported as gaps, not counted as executed coverage.
- Server-side validation, threshold, cap, precedence, short-circuit, and
  calculation rules that are claimed as covered are reached by real requests.
- Success coverage includes response shape and business-critical values, not
  status alone.
- Relevant validation, auth, state, conflict, and error boundaries are covered.
- Suspected defects and source conflicts are reported instead of codified.
- The authored files run, and project typecheck/lint gates pass when available.

Report the executed/projected-only/excluded-or-unknown ledger or a compact
summary of it. “One happy-path case is green” is smoke coverage, not
implementation-derived coverage.
