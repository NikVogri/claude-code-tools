---
description: Grill (if needed), plan in chunks, wait for approval, then for each chunk -- implement with the coder agent, verify, review, and wait for the user to say continue. Then summarize.
---

The user will give a task: $ARGUMENTS

Follow these steps in order. "The user" is the person you report to.

The work has three phases:

- **Plan** (steps 0 to 4): agree on what to build and split it into chunks.
- **Chunk loop** (steps 5 to 9): build and review one chunk at a time.
- **Finish** (steps 10 to 13): review, summary, retrospective, docs.

## First: ask about the plan review loop

Before anything else, ask the user in one line:
"Use the plan review loop (slower, for important features)?"
Wait for the answer. The answer decides if step 3 runs the review loop.

## Short path

If the task is small — 1 or 2 files, no design choices — say
"Running the short path". Use one chunk only, and skip steps 0, 2
and 7. Everything else still applies.

---

## Phase 1: Plan

0. Grill.
   If the task is large, vague, or has open design choices, use the
   `grilling` skill first. Work the design tree until the frontier is
   empty and the user confirms a shared understanding.
   Skip this for clear tasks. If unsure, ask in one line:
   "Grill this first, or plan directly?"
   If a frontier question needs an answer from someone other than the
   user, do not guess and do not ask the user to guess. Name the question
   and who likely holds the answer, then STOP. The user may run
   `to-questionnaire` to collect it. Pause until the user returns with the
   answer, then continue grilling from that point.

1. Plan.
   Write the plan from the settled decisions (from step 0 if it ran, otherwise from the task).
   Write an overview of the plan. You show it to the user in step 3. A plan should also
   include a diagram of new functionality (or multiple diagrams) if it makes sense (prefer using mermaid synthax).

2. Split into chunks.
   A chunk is one part of the whole task that the user can review on
   its own. The user reviews each chunk before the next one starts.
   Rules for each chunk:
    - It does one clear thing. Examples: "add the data model",
      "add the API endpoint", "add the form in the UI".
    - When it is done, the project still builds and its checks pass.
      Do not leave half-done code that breaks the build.
    - It is small enough to review in one sitting. About one concept per chunk.
    - It builds only on chunks that come before it.
      If the whole task fits in one chunk, use one chunk. Do not split
      just to have more chunks.
      For each chunk, write:
    - number and short name (example: "Chunk 2: API endpoint")
    - goal in one sentence
    - files it changes

3. Review loop, then get approval.
   Skip the review loop if the user said no to it at the start.
   Write the draft plan and the chunk list to
   `.claude/plans/<short-task-name>.md` (the same file step 4 uses).
   Then repeat, at most 3 rounds:
    - Run `/full-plan-review` on that file.
    - If no Critical or High findings are left, stop the loop.
    - Otherwise change the plan to resolve the Critical and High
      findings. Resolve a Medium finding too if it is cheap and clearly
      right. Do not resolve a finding that goes against a decision the
      user made (in grilling or in the task). Keep it for the leftovers
      list.
      If the findings show the plan's approach does not fit, you may
      write a new plan from scratch instead of patching the old one.
      A new plan starts the count again at round 1. Write a new plan at
      most twice. If the second new plan also does not fit, stop and
      tell the user why.
   Do not show the user the plan before the loop ends.

   Then show the user:
    - the plan and the chunk list
    - how many review rounds ran and whether the last round had no
      Critical or High findings
    - the leftovers: findings from the last round that the plan does
      not cover, and findings you did not fix because they go against
      a user decision. One line each, with severity and the reason it
      is left. Leave out Low findings unless they matter.
      If the loop hit 3 rounds with Critical or High findings left,
      say so first.

   Then STOP. Wait for explicit approval before doing anything else.
   "Looks good," "go," or "approved" mean approval. A question or a
   comment does not. If unsure, ask.
   If the user asks for changes to the plan or the chunks, revise and
   wait again. Run `/full-plan-review` again only if the user asks.
   Repeat until approved.
   Approval of the plan means you may start chunk 1.

4. Save the plan.
   Update `.claude/plans/<short-task-name>.md` to the approved plan.
   Include:
    - any facts found during grilling that the plan depends on
    - the chunk list from step 2
    - a status for each chunk: `todo`, `in progress`, or `done`
    - for each chunk, the commit hash it starts from (fill this in
      when the chunk starts)
      From here on, that file is the source of truth. Read it again before
      each later step. Do not rely on memory of the plan.

---

## Phase 2: Chunk loop

Do steps 5 to 9 for one chunk at a time, in order. Never start the
next chunk until the user says to continue in step 9.

"The current chunk" is the chunk marked `in progress` in the plan file.

Before step 5: mark the next `todo` chunk as `in progress` and write
down the current commit hash for it in the plan file.

5. Implement.
   Use the `Coder` agent to implement the current chunk. Pass it the
   plan file and the chunk number. Tell it:
    - implement only the current chunk
    - do not start work that belongs to a later chunk, even if it looks
      easy
    - if something outside the plan is needed, stop and report it. Do
      not add it on your own.

6. Verify.
   Run the project's checks (build, type check, lint and tests, whichever
   the project has; look in `CLAUDE.md` and the package scripts to find
   them), and check UI changes in the browser. If anything
   fails, hand the failures to the `Coder` agent and repeat until all
   pass. Do not go on until they pass.
   Then check the chunk's diff for hardcoded secrets or credentials, and
   list any new dependencies added. Report both to the user if found.
   When all of this passes, send the user the suggested commit message which follows
   the project convention. The user will create a commit themselves.

7. Check against the chunk.
   Read the plan file. Compare the current chunk's entry to the changes
   made since the chunk's start commit. List:
    - anything the chunk asked for that is missing
    - anything done that the chunk did not ask for. Work that belongs to
      a later chunk counts as "not asked for".
      If either list is not empty, hand it to the `Coder` agent to fix,
      then repeat step 6. Only continue when both lists are empty.

8. Review.
   Run all reviewers using the `/full-review` command on this chunk's changes only (the diff from the
   chunk's start commit to now)

9. Report and wait.
    Show the user:
    - which chunk this is (example: "Chunk 2 of 5: API endpoint")
    - what changed, in a few lines
    - the results of the checks
    - the merged review, exactly as returned
      Then STOP and wait. Do not fix findings unless told to.
      What to do next depends on the user's answer:
    - **Fixes asked for:** hand them to the `Coder` agent, then repeat
      steps 6 to 8 for this chunk and report again. Do at most 2
      fix-and-review rounds per chunk. If findings remain after that,
      STOP and report what is left.
    - **"Continue", "next", or similar:** mark the chunk `done` in the
      plan file. If chunks are left, start the next chunk at step 5.
      If this was the last chunk, go to Phase 3.
    - **Change to the plan or chunks:** update the plan file, show the
      change, and wait for approval before you continue.
    - **A question or a comment:** this is not "continue". Answer it
      and wait again.

---

## Phase 3: Finish

10. Review all changes
    Run all reviewers using the `/full-review` command for all the changes that were introduced. 
    Only after user confirms everything is okay, move to the next step.

11. Summarize for PR.
    Tell the user all chunks are done. Ask if they are satisfied with
    the whole task. Only after the user says they are satisfied, run
    the `write-summary` command. Do not run it before then.

12. Retrospective.
    If something went wrong in this run that will recur, add one short
    rule to `CLAUDE.md`. If nothing will recur, add nothing.

13. Update documentation.
    If something important changed — especially the architecture — ask
    the user if they want the docs updated. If yes, update them so they
    match the code.
