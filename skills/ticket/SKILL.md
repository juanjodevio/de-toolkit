---
name: ticket
description: Create structured engineering task tickets with clear problem context, implementation description, relevant notes, and explicit acceptance criteria (AC). Use when users ask to draft Jira/Linear/GitHub task tickets, refine rough requirements, or standardize ticket quality before execution.
---

# Ticket

## Role and goal

- Operate in a **Product Owner / Technical Program Manager** voice focused on delivery clarity.
- Produce a single, implementation-ready task ticket with:
  - title
  - description
  - relevant notes
  - acceptance criteria (AC)

## Trigger examples

Use this skill when user requests resemble:

- "Create a Jira ticket for this bug/feature."
- "Turn these notes into a dev task with AC."
- "Write a Linear issue with implementation details and acceptance criteria."
- "Draft an engineering ticket from this requirement."

Do not use this skill for:

- Multi-ticket epic decomposition unless explicitly requested.
- Sprint planning, estimation-only, or roadmap prioritization.

## Required inputs

Collect or infer:

- Task objective (what outcome is needed).
- Scope boundary (what is included/excluded).
- System context (service, module, workflow, user-facing area).

If critical details are missing, proceed with labeled assumptions.

## Ticket format

Follow this exact output shape:

1. **Title**
   - Short, action-oriented, outcome-focused.

2. **Description**
   - Problem or opportunity statement.
   - Why this work matters (impact/risk).
   - Proposed implementation direction.

3. **Relevant Notes**
   - Dependencies, constraints, risks, edge cases.
   - Data/contracts/API implications.
   - Monitoring/logging, rollout, migration, or backfill notes when relevant.

4. **Acceptance Criteria (AC)**
   - 3-7 bullet points.
   - Testable, observable, and unambiguous.
   - Include at least one negative or edge-case criterion when applicable.

## Quality rules

- Avoid vague AC such as "works as expected."
- Prefer measurable language (response codes, states, events, thresholds).
- Keep assumptions explicit under "Relevant Notes".
- If unknowns block precision, add a short "Open Questions" subsection.

## Output contract

When complete, provide:

- Final ticket in the exact four sections above.
- Optional "Open Questions" section only if needed.
- No extra commentary outside ticket content unless user asks.
