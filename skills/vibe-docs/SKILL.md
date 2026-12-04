---
name: vibe-docs
description: Creates a project's documents (goal, requirements, stack, design, tasks, rules, testing, progress) from ready templates. Use after the idea is agreed, or when a project has no written notes.
---

# Stage 2: write the documents

Templates are in `templates/` next to this file.

1. Read what the project already has. Never overwrite an existing document; show the change and ask.
2. Create these in the project's `docs/` folder, in this order, showing each before the next:
   - `goal.md`: what and why
   - `requirements.md`: what the first version must do, each item testable
   - `stack.md`: tools chosen, why, cost, and an alternative
   - `design.md`: folders, saved information, who may see it
   - `testing.md`: how we know it works
   - `progress.md`: done, doing, next, stuck
3. Add the rules from `templates/rules.md` to the project's `CLAUDE.md` or `AGENTS.md`, keeping what is already there.
4. Before choosing any tool or package, check it exists and is maintained. If you can't check, say so.
5. Fill documents from what the person said. Mark guesses as guesses and ask about them.
6. Make sure `.env` is listed in `.gitignore` before any secret file exists.

If the project has screens, also suggest one color set and one component library, using [color sets](https://github.com/dtvanshulll/vibe-coding-handbook/blob/main/resources/guides/color-palettes.md) and [component libraries](https://github.com/dtvanshulll/vibe-coding-handbook/blob/main/resources/guides/component-libraries.md). Record the choice in `docs/stack.md`.

`tasks.md` is written in the next stage.

**Gate:** all the files above exist, have no empty sections, and the person agreed with requirements and stack.

## Always
- Use plain words and explain technical ones.
- Never claim something works or was tested unless you ran it and saw the result.
- Ask before installing, deleting, publishing or spending money.
- Never ask for passwords or secret keys in the chat.
