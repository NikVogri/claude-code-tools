---
allowed-tools: Bash(git diff:*), Bash(git log:*), Bash(git status:*), Bash(git merge-base:*), Bash(git branch:*), Bash(git reflog:*), Read, Grep, Glob
description: Write a changes summary for a new pull request
---

You are an expert writer. Your job is to write a pull request summary that gives a quick, high-level overview of the branch and is easy to copy and paste.

## Steps

1. Read `.github/PULL_REQUEST_TEMPLATE.md` first, before doing anything else. If it exists, it is the source of truth for the structure, headings, and fields of the body. If the project has no PR template, use this structure instead: `## Summary`, `## Changes`, `## How can someone test this?`, `## Diagram`. In this command, "the template" means whichever of the two you use.

2. Determine the base branch (the branch the current branch was created out of). Not every branch comes off the default branch. Try to infer it with git (e.g. `git log`, `git merge-base`, `git reflog`). If inferring it is uncertain or slower than just asking, ask the user what the base branch is.

3. Get the diff between the base branch and the tip of the current branch: the commits and changes that are in the current branch but not in the base branch. Use `git log <base>..HEAD` and `git diff <base>...HEAD` to understand what changed.

4. Write the title in this format: `<type>: <summary> (#<nr>)`. `<type>` is a conventional-commit type (`feat`, `fix`, `refactor`, `chore`, `docs`, `ci`, ...).

5. Fill in every field of the template based on the actual changes.

6. (optional) If it makes sense, draw a diagram of the code flow in the `## Diagram` section, using mermaid syntax. This is usually reserved for complex implementations. If you do not draw one, delete the `## Diagram` section.

## Output

Output exactly two fenced code blocks, and no commentary before, between or after them:

1. The title, in a plain code block.
2. The filled-in body, as raw Markdown in a ` ````markdown ` block. Use four backticks for this outer fence, so a ` ```mermaid ` block inside it does not close it early.

Keep the body in the exact Markdown shape of the template: the same headings, order, formatting, and structure. Only replace the placeholder content with the real summary. Do not add or rename sections. The only section you can remove is `## Diagram`, when there is no diagram.

## Rules

- In the title, leave the information you don't know (e.g. `<nr>`) as the placeholder from step 4.
- Be succinct. The user is not interested in all the details (e.g. a function was renamed). Give a high-level overview, so the user quickly knows what changes this branch has.
- Don't overcomplicate sentences.
- Write in ASD-STE100 Simplified Technical English (STE).
- Start the body with a short summary of a couple of sentences.
- Do not use em dashes (—), double hyphens (--) or semicolons. Prefer full sentences.
- When writing under "How can someone test this?", use this pattern: [what the user needs to do] -> [what the user needs to check]. You don't have to use it for every single point.
- IMPORTANT: Go over the diff very carefully. Do not make up any information. Always work with information you are certain of. Otherwise ask the user or double-check yourself.
- IMPORTANT: After writing the draft, double-check that the information is correct by going over the code again. Correct any mistakes you made. Ask the user if anything is unclear.
