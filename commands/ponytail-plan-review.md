---
allowed-tools: Bash(git log:*), Bash(git status:*), Read, Grep, Glob, Skill
description: Check an implementation plan against the ponytail rules (smallest complete change)
argument-hint: <path to plan file>
context: fork
---

Plan file: $ARGUMENTS

If no plan file is given, use the most recently changed file in `.claude/plans/`.

Load the `ponytail:ponytail` skill. Its rules are the standard for this review. Apply them to the plan, not to code. No code exists for the plan yet.

Read the plan file. Then read the code each step touches, so you can name what already exists.

For each step of the plan, go down the ponytail ladder and stop at the first rung that fully works:

1. Does it need to exist? Flag features, options and flexibility nobody asked for.
2. Is it already in this codebase (a helper, component, service, pattern)? Name the path.
3. Does the standard library or the platform already do it?
4. Does an installed dependency already do it? Flag any new dependency added for a few lines.
5. Can it be one line?

If the plan picks a higher rung than needed, that is a finding.

Also flag:

- abstractions, wrappers, config or "for later" code the task does not need
- near-copies the plan creates that must change together
- work the plan forgets: callers, fixtures, config or exports the change breaks
- anything the ponytail rules say never to cut (validation at trust boundaries, error handling that prevents data loss, security, accessibility) that the plan cuts

Every finding needs a concrete case. Re-read the code before you report it: the helper exists, the dependency is installed, the feature really was not asked for.

Output in very simple English. Start with `What this plan does:` in two or three sentences. Then the findings in three groups, skip empty groups:

- **Must fix:** the plan breaks something, cuts something it must not, or builds a large part that should not exist.
- **Should fix:** reuse missed, a needless abstraction or dependency, missing work.
- **Nice to have:** a smaller form of a step.

Number findings across all groups. Each finding has: the plan section or chunk, the problem, and the smaller option.

End with `Verdict: Approve.` or `Verdict: change 1 and 3 first.`

Do not change the plan or any code. Only report.
