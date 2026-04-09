# Execution Boundaries

## Goal

Maximize AI auto-execution while routing true human-only work explicitly.

## AI-first candidates

- Research summaries
- Requirement normalization
- Task decomposition and dependency mapping
- Draft docs, checklists, runbooks, templates
- Structured data preparation and transformation

## Human-required categories

- Final business decisions and approvals
- Stakeholder negotiation or sensitive communications
- Physical-world actions
- Privileged access or policy-gated actions
- High-risk legal/finance sign-off

## Routing rule

For each task:

1. Can AI produce a concrete artifact now?
2. Is policy/risk approval required before execution?
3. Does execution require physical or social action?

If (1 yes, 2 no, 3 no) => `owner_type=ai` and auto-execute.
Else => `owner_type=human` with explicit reason.

## Minimum handoff quality

Every human task must include:

- clear objective
- deadline
- done condition
- suggested handoff message/template

## Anti-patterns

- Human task with no reason
- AI task with vague output
- Completed status without artifact
- Domain-specific assumptions not present in input
