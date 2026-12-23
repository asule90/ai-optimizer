# RFC-NNNN: <Title> — implementation plan

**Status:** Draft
**Created:** <YYYY-MM-DD>
**Owner:** <who>
**Jira:** <ticket links, if any>
**Scope:** <services / repos affected>
**Related:** <parent plan, ADR links, prior RFCs>

<!--
Copy to docs/plan/RFC-<next-NNNN>-<kebab-topic>-implementation-plan.md
NNNN = 4-digit zero-padded next unused number in docs/plan/ (never reuse a retired number).
Status: Draft -> Proposed -> Approved -> Superseded. Do not start production
code until the RFC is Approved, or keep it Draft with open questions listed.
-->

---

## Summary

One paragraph: what is being proposed and why.

## Motivation

Problem statement and background. What breaks or is missing today?

## Goals

1. <outcome this plan must achieve>
2. <…>

## Non-goals

- <explicit out-of-scope item, to prevent scope creep>

## Proposal

Detailed design: architecture, APIs, data flow, config, migration, rollout.
Use diagrams (ASCII or mermaid) when they beat prose.

### Data / contracts

<schema changes, API routes, event payloads, feature flags>

### Rollout

<order of deploys, backfill, rollback plan>

## Alternatives considered

| Option | Pros | Cons | Why rejected / deferred |
| --- | --- | --- | --- |
|  |  |  |  |

## Phased delivery

| Phase | Deliverable | Depends on | Exit criteria |
| --- | --- | --- | --- |
| 1 |  | — |  |

## Risks and open questions

- **Risk:** <what could go wrong / mitigation>
- **Open:** <decision needing stakeholder input>

## Definition of done

- [ ] <observable, testable item>
- [ ] Docs updated (`docs/` + changelog)
- [ ] Monitoring / alerting in place
- [ ] ADR written for the accepted architectural decision (only after the change is merged/live)
