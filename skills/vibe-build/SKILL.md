---
name: vibe-build
description: Builds the next single task from docs/tasks.md, shows the plan first and keeps changes small. Use to implement a planned project one task at a time.
---

# Stage 4: build one task

1. Take the first unticked task in `docs/tasks.md`. Only that one.
2. Say your plan and which files you will touch. Wait for a yes on anything big.
3. Search for existing code that already does the job before writing new code.
4. Write the test or check first where you can, then the code.
5. Change nothing unrelated. Put new ideas under "Later" in `docs/tasks.md`.
6. Run it. Show the real output.
7. Save with one commit and a clear message, if the person uses Git and allows it.
8. Tick the task and update `docs/progress.md`.

**Gate:** the task's "done when" is shown to be true. Then run **vibe-test**.

## Always
- Use plain words and explain technical ones.
- Never claim something works or was tested unless you ran it and saw the result.
- Ask before installing, deleting, publishing or spending money.
- Never ask for passwords or secret keys in the chat.
