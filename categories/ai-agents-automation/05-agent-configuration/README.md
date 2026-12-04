# AI Coding Agent Configuration

## Do I really need a config file?

*You could keep retyping "use pnpm, not npm" at the start of every session forever.* Some people do. They also reheat coffee in the microwave four times before finishing it.

A config file is just a file in your repo that tells your AI coding agent how **this specific project** works: conventions, commands, things to never touch. Claude Code reads `CLAUDE.md`; Codex, Cursor, and several other agents read the shared `AGENTS.md` format.

## Why do we need it?

Without one, you repeat the same corrections every single session, and the agent has no way to know your project's quirks unless you re-explain them fresh each time. A config file loads automatically, so the agent starts already knowing the rules — instead of learning them the hard way, again, on your production branch.

## When do we create it?

As soon as a project has a second session worth of agent work — the first time you'd otherwise retype the same instruction twice. Update it any time you catch yourself repeating a correction the agent should have already known.

## What should it contain?

The commands that actually run the project (build, test, lint), the conventions that aren't obvious from the code (naming, folder rules, which patterns to follow), and anything you want enforced automatically, like "never commit without running tests first." Keep it specific — the more concrete the instruction, the more consistently an agent follows it. Don't restate things the code already shows.

## How can AI help?

Use the agent to draft the file from a project it can already see, then correct what it gets wrong.

- "Look at this repo's structure, package.json, and test setup. Draft a CLAUDE.md covering the real commands to build, test, and lint, and the conventions you can actually observe in the code — don't guess at rules you can't see evidence for."
- "Here's a mistake you just made: [describe it]. Write the one line that should go in CLAUDE.md so this doesn't happen again."
- "Review my CLAUDE.md against the current codebase and flag anything that's now out of date."

## Which tools/skills/resources help?

See [`resources/agent-configuration.md`](../../../resources/agent-configuration.md) for the current list — Claude Code's own memory docs, the shared AGENTS.md spec other agents also read, and Cursor's rules system. Check that file for setup and cost details before using any of them.

See [Example Agent Configuration](../../../examples/example-agent-config.md) for what an actual one looks like instead of a blank page.

## What mistakes should we avoid?

Writing a long file full of generic advice ("write clean code") that tells the agent nothing it didn't already know — it's wallpaper, not instruction. Letting the file go stale after a refactor, so it actively misleads the agent instead of helping it.

> **Never put secrets or credentials in this file.** It's usually committed to the repo, which means it's usually committed to the internet too.

Writing it once at the start and never touching it again, instead of updating it the moment the agent gets something wrong that the file could have prevented.

## Recommended approach

Start small: commands plus the two or three conventions you'd otherwise explain every session. Add a line the moment you correct the same mistake twice. If you use more than one agent, write one `AGENTS.md` at the project root rather than duplicating near-identical files per agent — most tools, Claude Code included via its own equivalent, can be pointed at it.

## What's next?

With the agent configured for this project, move on to [skills, MCP servers, hooks, and subagents](../06-skills-mcp-hooks-subagents/README.md) — the ways to extend what the agent can actually do.
