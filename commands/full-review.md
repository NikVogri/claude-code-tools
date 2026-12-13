---
description: Run all code reviewers in parallel and merge the results into one table
argument-hint: [optional scope, e.g. files, folders, or "staged changes"]
---

## Scope

Review scope: $ARGUMENTS

If the scope is empty, review the changes on the current branch compared to the default branch (`main`, `master` or whatever the repo uses).
Get them with `git diff <default>...HEAD` (three dots), and also include uncommitted changes from `git diff HEAD`.
Pass the list of changed files to each reviewer.

## Step 1: Run the reviewers

Start all subagents in ONE message, so they run at the same time.
Each subagent runs one command and passes the review scope to it:

1. `/code-review`
2. `/ponytail:ponytail-review`

Tell each subagent to return its findings as a list. Each item must have:

- severity (critical, high, medium, low)
- location (file:line, or file if there is no line)
- short description of the issue
- suggested fix (or "none")

If a reviewer fails or finds nothing, the subagent must say so. Do not stop the other reviewers.

## Step 2: Merge the results

- Two items are duplicates if they point to the same location AND describe the same problem.
- Merge duplicates into one row. List every reviewer that found it.
- If merged items have different severities, use the highest one.
- If merged items have different fixes, keep the clearest one, or combine them in one short line.

Map other severity scales like this:

- (1-10): 10,9 -> Critical, 8,7,6 -> High, 5,4,3 -> Medium, 2,1 -> Low
- ponytail groups: Must fix -> High (Critical if it breaks something), Should fix -> Medium, Nice to have -> Low
- Any other scale: use the closest level from the severity key in Step 3.

## Step 3: Show the table

Sort by severity (critical first), then by file.

| ID  | Severity | Location | Issue | Fix | Found by |
| --- | -------- | -------- | ----- | --- | -------- |

Severity key:

- 🔴 Critical: bug, security issue, or data loss
- 🟠 High: likely bug or serious design problem
- 🟡 Medium: maintainability or performance problem
- 🟢 Low: style, naming, or a small improvement

ID key:

- numerical value, index, in ascending order.

Keep each cell short (one line if possible).

Under the table, add one line per reviewer: how many issues it found, or that it failed.

Do NOT change any code. Only report.
