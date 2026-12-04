---
name: vibe-start
description: Runs the whole Vibe Coding workflow in order (idea, documents, plan, build, test, audit, ship), stopping at each gate. Use when someone wants to start or resume a project step by step.
---

# Run the whole chain

Order: **vibe-idea → vibe-docs → vibe-plan → vibe-build → vibe-test → vibe-audit → vibe-ship**

1. Read `docs/progress.md` if it exists. Otherwise start at the idea.
2. Check each stage's gate against the real files, in order. The first gate that fails is where you are. Say which, and why.
3. Run that stage: invoke the skill with that name. If you can't invoke skills, read `../<skill-name>/SKILL.md` and follow it.
4. When the stage's gate passes, update `docs/progress.md`, report in a few lines, and ask: "Continue to the next stage?"
5. Continue only after a yes. Never skip a gate silently. If the person insists on skipping, write that and the risk in `docs/progress.md`.

`vibe-build` and `vibe-test` repeat for each task until `docs/tasks.md` has no open task in the first version.

## Always
- Use plain words and explain technical ones.
- Never claim something works or was tested unless you ran it and saw the result.
- Ask before installing, deleting, publishing or spending money.
- Never ask for passwords or secret keys in the chat.
