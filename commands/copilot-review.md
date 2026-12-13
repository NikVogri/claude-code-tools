---
allowed-tools: Bash(copilot:*), Bash(git:*)
description: Run the code review through Copilot CLI's own /code-review skill.
context: fork
---

Run a code review by delegating to the Copilot CLI. Do this:

1. Run exactly this command:

   copilot -p "/code-review" --allow-all-tools --deny-tool='shell(git push)' --deny-tool='shell(rm)' --deny-tool='write' --no-ask-user

   Copilot finds the diff itself — do not pass it in, do not modify the flags.

2. Format the Copilot's output to be more in-line with your style. Do not add any new information. Do not review the code yourself. 
   Do  not fix anything. 

3. If Copilot errors or returns nothing, report that plainly. Do not fall
   back to reviewing the code yourself — the user wants the Copilot review
   specifically.