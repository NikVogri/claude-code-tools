---
allowed-tools: Bash(git diff:), Bash(git log:), Bash(git status:*), Read, Grep, Glob
description: Perform a code-review
---

MODE: $ARGUMENTS

If Mode is one of the following, adjust the review as described:

- MODE == BUGS: Focus ONLY on logical or other bugs.
- MODE == SECURITY: Focus ONLY on security issues.
- MODE = PERFORMANCE: Focus ONLY performance issues.

MODE can also be set to a combination like "BUGS,SECURITY" etc => Perform the combined review in that case.

If MODE is set to anything else or nothing at all, perform a thorough, general code review.

Perform an in-depth code review of the changed files.

Carefully and thoroughly explore the files that have been changed and all related files that the changed files interact with (e.g. imports). Use the git command line tool to find changed files.

The changed files must use the related files functionality as the related file expacts it (e.g. follows comments, uses correct types, doesn't duplicate types, but uses the related files ones if they exist).

If the issue spans multiple files, or there's an architectural problem that requires changes now, or potentially will require changes later, address it as soon as possible. If it makes sense, provide an example (e.g. example scenario) of what the current architecture might not allow in the future, or what the problem currently is.

If the project has a SPEC.md file, make sure the changes adhere to requirements listed in specification.

Don't rush it, instead make sure you fully understand the code structure and architecture of the changed and related files. In case more information is needed, go beyond checking changed and related files and also check other files that might be important.

Create a detailed report of all your findings. Prioritize findings, where higher priority is indicated on the top of the response and marked with priority score (10 - extremely important, ..., and 1 - preference / suggestion).

Important: The user should be able to glance over them quickly, but they also need to contain enough information for the user to know what is wrong / what can be improved and how to improve it.

Important: make sure the output is structured, each issue should have priority number, a colour in fronte of it (e.g. 10 to 7 priorities have red, next 3 have orange and so on), so the user is able to easier glance over the issues.
