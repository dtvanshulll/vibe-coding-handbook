# Commands: let your AI follow the steps

*Telling it "please be careful" was a nice idea. Here are actual steps.*

[← Back to home](../README.md)

## Install

Run this inside your project folder. It needs [Node.js](../resources/skills-mcp-hooks-subagents.md) and lets you pick which skills and which AI tool.

```bash
npx skills add dtvanshulll/vibe-coding-handbook
```

Restart your AI tool afterwards.

## The commands

| Command | What it does | Writes |
|---|---|---|
| `/vibe-start` | Runs all the steps below, one after another | progress |
| `/vibe-idea` | Asks questions until the idea is clear | `docs/goal.md` |
| `/vibe-docs` | Creates the project documents | requirements, stack, design and more |
| `/vibe-plan` | Splits the work into small tasks | `docs/tasks.md` |
| `/vibe-build` | Builds one task | code |
| `/vibe-test` | Proves it works | tests and fixes |
| `/vibe-audit` | Looks for problems without changing code | `docs/audit.md` |
| `/vibe-ship` | Puts it online safely | release notes |

The `/` names are how Claude Code calls them. In other tools, ask by name: "use the vibe-start skill".

The chain stops after every step and waits for your yes. That is the point.

> Skills are instructions your AI will obey. Read them before installing; each one is a short `SKILL.md` file in this folder.
