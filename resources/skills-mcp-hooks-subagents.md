# Resources: Skills, MCP Servers, Hooks & Subagents

## skills.sh / the `npx skills` CLI

[https://skills.sh](https://skills.sh)

An open registry and package manager for agent skills. `npx skills find <query>` searches it; `npx skills add <owner/repo@skill>` installs a skill; `npx skills remove <name>` removes one.

**Why useful:** It's a real, working way to find and install skills instead of writing every one from scratch — this repo's own build used it directly (`npx skills add vercel-labs/skills@find-skills`, then later removed a skill the same way).

**When to use:** Before writing a new skill, check here first for one that already does the job.

**Setup:** No install beyond Node — run `npx skills find <query>` or `npx skills add <owner/repo@skill>` directly.

**Cost:** Free to search and install; individual skills vary (most are free).

**Last checked:** 2026-12-04 (used directly in this session).

## Model Context Protocol (MCP)

[https://modelcontextprotocol.io](https://modelcontextprotocol.io)

The official specification and docs for MCP — the open protocol that lets an agent connect to external tools and data sources (a database, a browser, a file system) through a standard interface.

**Why useful:** It's the authoritative source for how MCP servers and clients actually communicate, if you're building or debugging one rather than just using an existing server.

**When to use:** Setting up a new MCP server/client integration, or understanding what an existing one is actually doing.

**Setup:** No install for the docs themselves; following a specific SDK's getting-started guide is the usual next step.

**Cost:** Free, open specification.

**Last checked:** 2026-12-04.

## Claude Code subagents docs

[https://code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents)

Anthropic's official docs on subagents in Claude Code: what they are, where they're configured (`.claude/agents/`), and how they inherit permissions.

**Why useful:** Explains the actual mechanics (priority order between project and personal subagents, permission inheritance) you need before relying on subagents for real work.

**When to use:** Setting up a custom subagent, or understanding which built-in one (Explore, Plan, general-purpose) fits a task.

**Setup:** No install — subagents are configured as files under `.claude/agents/` or via the `/agents` command.

**Cost:** Free (part of Claude Code's documentation).

**Last checked:** 2026-12-04.
