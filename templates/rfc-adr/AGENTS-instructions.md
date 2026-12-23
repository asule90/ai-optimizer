## Implementation plans (RFC)

**MANDATORY:** For every **major, non-trivial, architectural new feature**, write a RFC in `docs/plan/` **before implementation** — not as inline chat or a PR description alone. When asked to **plan** such work, produce the RFC first and get alignment (or mark **Status: Draft** with open questions) before writing production code.

Write a RFC when the work:

- Introduces a new subsystem, service boundary, or integration pattern
- Changes data flow, persistence, or cross-service contracts (APIs, Kafka topics, schemas, pipelines)
- Has multiple valid design options or significant trade-offs
- Spans more than one service, repo, or delivery phase

Do **not** write a RFC for:

- Small bug fixes or single-file edits
- Minor enhancements that fit an existing architecture without new boundaries
- Decisions already captured in an ADR (link the ADR instead)

**File location and naming**

- Directory: `docs/plan/`
- Filename: `RFC-<NNNN>-<topic>-implementation-plan.md` — **4-digit zero-padded** sequence + kebab-case topic, e.g. `RFC-0001-example-feature-implementation-plan.md`
- Assign the **next unused** `NNNN` by listing `docs/plan/RFC-*.md` (do not reuse numbers; retired RFCs keep their number)
- Link related Jira tickets, parent plans, and ADRs in the header

**RFC structure** (use these headings in order):

```markdown
# RFC-NNNN: <Title> — implementation plan

**Status:** Draft | Proposed | Approved | Superseded
**Jira:** <ticket links, if any>
**Scope:** <services / repos affected>
**Related:** <parent plan, ADR links>

---

## Summary
One paragraph: what is being proposed and why.

## Motivation
Problem statement and background. What breaks or is missing today?

## Goals
Numbered list of outcomes this plan must achieve.

## Non-goals
Explicit out-of-scope items to prevent scope creep.

## Proposal
Detailed design: architecture, APIs, data flow, config, rollout. Use diagrams (ASCII or mermaid) when helpful.

## Alternatives considered
| Option | Pros | Cons | Why rejected / deferred |

## Phased delivery
Ordered phases with deliverables and dependencies.

## Risks and open questions
Known risks, unresolved decisions, and items needing stakeholder input.

## Definition of done
Checklist that marks the plan fully implemented.
```

**Relationship to ADRs**

- **RFC** (`docs/plan/`) — proposed approach, phased rollout, open questions; status starts as *Draft* or *Proposed*. Write **before** implementation.
- **ADR** — records an **accepted** architectural decision **after the corresponding work is implemented in code**. Do **not** create an ADR for planned or in-progress RFCs that are not yet shipped.

**When to create an ADR**

Create an ADR only when **all** of the following are true:

1. The decision is implemented and merged (or otherwise live in the codebase).
2. The work came from an approved RFC, a service-local change with architectural impact, or a retrospective capture of an already-shipped decision.
3. The decision is worth preserving for future readers (cross-service contracts, data flow, integration patterns, irreversible trade-offs).

Do **not** create an ADR for:

- RFCs still in *Draft* / *Proposed* / not yet implemented
- Design-only documents with no matching code
- Small bug fixes or single-file edits (link the RFC or PR instead)

**Templates:** `docs/templates/RFC-TEMPLATE.md` and `docs/templates/ADR-TEMPLATE.md` (scaffolded by `ai-optimizer` when `ENABLE_RFC_ADR=yes`).
