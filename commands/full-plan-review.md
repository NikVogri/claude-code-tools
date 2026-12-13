---
description: Run all plan reviewers in parallel and merge the results into one table
argument-hint: <path to plan file>
---

## Scope

Plan file: $ARGUMENTS

If no plan file is given, use the most recently changed file in `.claude/plans/`. Tell the user which file you picked.

## Step 1: Run the reviewers

Start all subagents in ONE message, so they run at the same time.
Each subagent runs one command and passes the plan file path to it:

1. `/plan-review`
2. `/ponytail-plan-review`

Tell each subagent to return its findings as a list. Each item must have:

- severity (critical, high, medium, low)
- location (plan section or chunk, for example "Chunk 2" or "Plan: data model")
- short description of the issue
- suggested change to the plan (or "none")

If a reviewer fails or finds nothing, the subagent must say so. Do not stop the other reviewers.

## Step 2: Merge the results

- Two items are duplicates if they point to the same location AND describe the same problem.
- Merge duplicates into one row. List every reviewer that found it.
- If merged items have different severities, use the highest one.
- If merged items have different changes, keep the clearest one, or combine them in one short line.

## Step 3: Show the table

Sort by severity (critical first), then by location in plan order.

| ID | Severity | Location | Issue | Change | Found by |
| -- | -------- | -------- | ----- | ------ | -------- |

Severity key:

- 🔴 Critical: the plan will break something, or rests on a wrong assumption about the code
- 🟠 High: missing work, or a serious design problem
- 🟡 Medium: needless code, or missed reuse
- 🟢 Low: a smaller form or a small improvement

Map other severity scales like this:

- ponytail groups: Must fix -> High (Critical if it breaks something), Should fix -> Medium, Nice to have -> Low
- (1-10):
  10,9 -> Critical
  8,7,6 -> High
  5,4,3 -> Medium
  2,1 -> Low

ID key:
- numerical value, index, in ascending order.

Keep each cell short (one line if possible).

Under the table, add one line per reviewer: how many issues it found, or that it failed.

Do NOT change the plan or any code. Only report.
