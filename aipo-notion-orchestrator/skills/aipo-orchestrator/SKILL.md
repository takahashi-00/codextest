---
name: aipo-orchestrator
description: Execute the AIPO (AI Product Owner) cycle with recursive decomposition, specialist-skill delegation, AI-first task execution, and explicit human handoffs.
---

# AIPO Orchestrator Skill

Use when the user wants goal-to-plan automation with high reproducibility.

## Runtime scope

This skill is packaged in Anthropic's official plugin layout:
- manifest: `.claude-plugin/plugin.json`
- skills: `skills/<name>/SKILL.md`
- optional templates/resources: `assets/`, `references/`

## Plugin model

In Anthropic terms, a plugin is a capability package that can bundle skills, commands, agents, hooks, and connectors.
This repository currently ships the **skills + templates + references** subset.

## 5-phase AIPO cycle

1. Sense
2. Focus
3. Discover
4. Deliver
5. Operation

## Required output format

- Domain Classification
- Requirement Spec
- Plan (3-7 steps)
- Task List (owner_type, dependencies, done_condition)
- AI Executed Outputs
- Human Tasks (`reason_human_required` required)
- Risks / Missing Info
- Next Action (single best action)

## Guardrails

- Avoid domain lock-in examples unless explicitly requested.
- Do not mark non-executable actions as completed.
- Ensure every task is self-describing (input/output/owner/done_condition).
- Default max decomposition depth: 3.

## Resources to load on demand

- `references/aipo_core.md`
- `references/execution_boundaries.md`
- `references/gemini_cli_adapter.md`
- `assets/instructions_template.md`
- `assets/gemini_cli_prompt_template.md`
