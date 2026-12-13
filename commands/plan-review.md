---
allowed-tools: Bash(git diff:*), Bash(git log:*), Bash(git status:*), Read, Grep, Glob
description: Review an implementation plan before any code is written
argument-hint: <path to plan file>
context: fork
---

Plan file: $ARGUMENTS

If no plan file is given, use the most recently changed file in `.claude/plans/`.

Perform an in-depth review of the plan. No code exists for it yet. Your job is to find problems now, while they are cheap to fix.

Read the plan file. Then read the code it refers to and the code it will touch: the files it names, their callers and their imports. Do not trust the plan's claims about the code. Check each one.

Look for:

1. **Wrong assumptions:** the plan names a file, function, type or behaviour that does not exist or works differently.
2. **Missing work:** callers, fixtures, config, exports or docs the change must reach but the plan does not list.
3. **Design problems:** the plan duplicates code or types that already exist, adds logic where the project rules say not to, or builds UI that does not work on the devices the project supports. If the design will block a likely future change, give an example scenario.
4. **Rule breaks:** anything in the plan that goes against `CLAUDE.md` or the feature docs.
5. **Bad chunks:** a chunk that leaves the build broken, changes more than about 5 files, or depends on a later chunk.
6. **Open questions:** decisions the plan leaves open or makes without a reason.

Every finding needs a concrete case: "the plan says X, but the code does Y, so Z goes wrong". No case, no finding.

Create a detailed report of all your findings. Prioritize findings, where higher priority is indicated on the top of the response and marked with priority score (10 - extremely important, ..., and 1 - preference / suggestion).

Important: The user should be able to glance over them quickly, but they also need to contain enough information for the user to know what is wrong and how to change the plan.

Important: make sure the output is structured. Each issue has a priority number, a colour in front of it (10 to 7 red, 6 to 4 orange, 3 to 1 green), and the plan section or chunk it is about.

Important: Do not change the plan or any code. Only report.
