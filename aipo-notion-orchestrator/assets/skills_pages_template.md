# Skills Pages Template

## Skill.AIPO.Sense
**Purpose**: Build initial context from goal and available references.

**Input**: goal, constraints, available_context, stakeholders, references

**Output**:
- context_summary
- assumptions
- uncertainties
- mode (Concrete/Abstract)

---

## Skill.AIPO.Focus
**Purpose**: Break goals into subgoals and tasks.

**Input**: context_summary, mode

**Output**:
- subgoals[]
- tasks[] with owner_type, dependencies, done_condition

---

## Skill.AIPO.Discover
**Purpose**: Turn tasks into executable command cards.

**Input**: tasks[], context_summary

**Output**:
- command_cards[] with AI phases and HITL checkpoints

---

## Skill.AIPO.Deliver
**Purpose**: Execute AI phases and create concrete artifacts.

**Input**: command_cards[], approvals(optional)

**Output**:
- artifacts[]
- execution_log[]
- pending_human_tasks[]

---

## Skill.AIPO.Operation
**Purpose**: Review outcomes and continuously improve.

**Input**: run_logs, metrics, pending_tasks

**Output**:
- improvements[]
- rerun_plan
- next_action
