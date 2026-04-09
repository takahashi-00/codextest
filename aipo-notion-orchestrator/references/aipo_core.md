# AIPO Core Model

## Command model

- `CMD_aipo_01_sense`: initialize layer context from goal, constraints, and existing docs.
- `CMD_aipo_02_focus`: break into subgoals/tasks and assign AI/Human ownership.
- `CMD_aipo_03_discover`: produce executable command cards for each task.
- `CMD_aipo_04_deliver`: execute AI phases, pause at HITL checkpoints.
- `CMD_aipo_05_operation`: monitor outcomes, run maintenance commands, and close loop.

## Recursion pattern

Each layer can contain sublayers repeating the same 5-command model:

1. Parent context is inherited.
2. Child context adds local facts.
3. Child tasks become executable command cards.
4. Outputs roll up to parent layer.

Recommended depth for reproducibility: max 3.

## Self-describing executable task schema

Each task should include:

- `task_id`
- `title`
- `owner_type` (`ai` or `human`)
- `reason_owner_choice`
- `inputs`
- `steps`
- `expected_artifacts`
- `done_condition`
- `dependencies`
- `risk_level`

## Feedback loop

After each deliver cycle, record:

- completion status
- quality notes
- failure type (`missing_info`, `approval_blocked`, `execution_error`, `scope_change`)
- single next action

Use operation phase to improve prompts/templates and reduce future human handoffs.
