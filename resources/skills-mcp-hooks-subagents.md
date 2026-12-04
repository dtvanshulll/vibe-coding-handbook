# Resources: Skills, MCP Servers, Hooks & Subagents

## skills.sh / the `npx skills` CLI

[https://skills.sh](https://skills.sh)

An open registry and package manager for agent skills. `npx skills find <query>` searches it; `npx skills add <owner/repo@skill>` installs a skill; `npx skills remove <name>` removes one.

**Why useful:** It's a real, working way to find and install skills instead of writing every one from scratch — this repo's own build used it directly (`npx skills add vercel-labs/skills@find-skills`, then later removed a skill the same way).

**When to use:** Before writing a new skill, check here first for one that already does the job.

**Setup:** No install beyond Node — run `npx skills find <query>` or `npx skills add <owner/repo@skill>` directly.

**Cost:** Free to search and install; individual skills vary (most are free).

**Last checked:** 2026-12-04 (used directly in this session).

**Recommendation:** Recommended — verified by direct use in this repo's own build.

**Verification:** Verified by testing.

## anthropics/skills

[https://github.com/anthropics/skills](https://github.com/anthropics/skills)

Anthropic's own official repository of first-party skills, demonstrating what Claude's skills system can do. Can also be registered as a Claude Code plugin marketplace with `/plugin marketplace add anthropics/skills`.

**Why useful:** The most authoritative source for what a well-built skill looks like — useful as a reference before writing your own, not just as a source of skills to install.

**When to use:** Looking for an official skill before trying a third-party one, or wanting a model to follow when writing a custom skill.

**Setup:** Browse on GitHub, or `/plugin marketplace add anthropics/skills` inside Claude Code.

**Cost:** Free, open source.

**Last checked:** 2026-12-04 — repo confirmed live and official; note that its bundled document skills (docx, pdf, pptx, xlsx) are described elsewhere as point-in-time snapshots, not actively maintained — worth checking the current README before relying on those specifically.

**Recommendation:** Recommended — the authoritative first-party source.

**Verification:** Verified through documentation.

## Claude Code hooks reference

[https://code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks) · [hooks guide](https://code.claude.com/docs/en/hooks-guide)

Anthropic's official docs on hooks: shell commands that run automatically on events like a tool call, a file edit, or a session finishing. The reference covers event schemas, configuration format, and exit codes; the guide walks through practical examples (notifications, auto-formatting).

**Why useful:** Hooks are configured in `~/.claude/settings.json` (user) or `.claude/settings.json` (project) — this is the only source that documents the actual event list and JSON schemas accurately, since third-party summaries go stale.

**When to use:** Setting up a hook to run on tool calls, file edits, or session events, or debugging why a configured hook isn't firing (check it's registered via `/hooks` in Claude Code first).

**Setup:** No install — edit the relevant `settings.json`, then verify with `/hooks` inside Claude Code.

**Cost:** Free (part of Claude Code's documentation).

**Last checked:** 2026-12-04 — reference and guide both load; note some matcher features are version-gated to newer Claude Code releases.

**Recommendation:** Recommended — the authoritative source for hook event schemas and configuration.

**Verification:** Verified through documentation.

## Model Context Protocol (MCP)

[https://modelcontextprotocol.io](https://modelcontextprotocol.io)

The official specification and docs for MCP — the open protocol that lets an agent connect to external tools and data sources (a database, a browser, a file system) through a standard interface.

**Why useful:** It's the authoritative source for how MCP servers and clients actually communicate, if you're building or debugging one rather than just using an existing server.

**When to use:** Setting up a new MCP server/client integration, or understanding what an existing one is actually doing.

**Setup:** No install for the docs themselves; following a specific SDK's getting-started guide is the usual next step.

**Cost:** Free, open specification.

**Last checked:** 2026-12-04.

**Recommendation:** Recommended — the authoritative spec for MCP's actual wire protocol.

**Verification:** Verified through documentation.

## Claude Code subagents docs

[https://code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents)

Anthropic's official docs on subagents in Claude Code: what they are, where they're configured (`.claude/agents/`), and how they inherit permissions.

**Why useful:** Explains the actual mechanics (priority order between project and personal subagents, permission inheritance) you need before relying on subagents for real work.

**When to use:** Setting up a custom subagent, or understanding which built-in one (Explore, Plan, general-purpose) fits a task.

**Setup:** No install — subagents are configured as files under `.claude/agents/` or via the `/agents` command.

**Cost:** Free (part of Claude Code's documentation).

**Last checked:** 2026-12-04.

**Recommendation:** Recommended — explains the exact permission/priority mechanics you need before relying on subagents.

**Verification:** Verified through documentation.
