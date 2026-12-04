# Resources: AI Coding Agent Configuration

## Claude Code memory docs

[https://code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory)

Anthropic's official docs on `CLAUDE.md`: where the file can live, how imports work, and how it's loaded each session.

**Why useful:** It's the primary source for how Claude Code actually reads and prioritizes this file — file locations, hierarchy, and the `/init` and `/memory` commands.

**When to use:** Setting up or debugging a `CLAUDE.md` for a Claude Code project.

**Setup:** No install — run `/init` inside Claude Code to generate a starting file.

**Cost:** Free (part of Claude Code's documentation).

**Last checked:** 2026-12-04.

**Recommendation:** Recommended — the authoritative source for how Claude Code actually loads this file.

**Verification:** Verified through documentation.

## AGENTS.md

[https://agents.md](https://agents.md)

An open, shared spec for a project-instructions file that multiple coding agents (Codex, and others) read directly. Plain Markdown, no required schema.

**Why useful:** One file instead of a different one per agent, if your team uses more than one tool.

**When to use:** A project where more than one AI coding agent is in use, or you want to avoid vendor lock-in on the format.

**Setup:** Add an `AGENTS.md` file at your repo root; no install needed.

**Cost:** Free, open spec.

**Last checked:** 2026-12-04.

**Recommendation:** Worth exploring — genuinely useful if you use more than one agent; redundant if you only use Claude Code.

**Verification:** Verified through documentation.

## Cursor Project Rules

[https://cursor.com/docs/context/rules](https://cursor.com/docs/context/rules)

Cursor's current system for project-specific instructions, stored in `.cursor/rules` and version-controlled with the repo. Replaces the older, now-deprecated root-level `.cursorrules` file.

**Why useful:** If you use Cursor, this is the current officially supported place for project conventions — the old `.cursorrules` file still works but is being phased out.

**When to use:** Setting up or migrating agent instructions in a Cursor-based workflow.

**Setup:** Create rules via Cursor's command palette ("New Cursor Rule") or by adding files under `.cursor/rules`.

**Cost:** Free with Cursor; Team Rules require a Team or Enterprise plan.

**Last checked:** 2026-12-04.

**Recommendation:** Recommended for Cursor users — the current officially supported system, not the deprecated one.

**Verification:** Verified through documentation.
