# Skills, MCP Servers, Hooks & Subagents

## Four extensions walk into a bar — what do they even do?

Four different ways to extend what an AI coding agent can do, beyond its default behavior:

| Extension | What it actually is |
|---|---|
| **Skill** | A packaged set of instructions for a specific kind of task |
| **MCP server** | A connection to an external tool or data source (a database, a browser, an API) |
| **Hook** | A command that runs automatically when something happens (a tool call, a file edit) |
| **Subagent** | A separate agent instance you delegate a task to, with its own tools and a fresh context |

They're easy to confuse because they all sound like "the agent does more stuff now." They're not interchangeable.

## Why do we need it?

An agent's default behavior is general-purpose. Skills give it a proven process for a specific job instead of improvising one each time. MCP servers give it access to things it otherwise can't reach — your actual database, a live browser, a ticketing system. Hooks enforce things automatically instead of relying on you to remember. Subagents let you hand off a task without filling up your own conversation with its intermediate work.

## When do we create it?

Reach for a skill when you'd otherwise explain the same process from scratch every time. Reach for an MCP server when the agent needs to read or act on something outside its own context — a live system, not a file. Reach for a hook when you want something to happen every time, with no chance of forgetting to ask. Reach for a subagent when a task would otherwise flood your main conversation with output you don't need to see again.

## What should it contain?

For a skill: a name, a one-line description of when to use it, and the actual steps — written the way you'd explain it to a capable colleague, not a generic checklist. For an MCP server: just its connection details, usually set up once per project or account. Hooks and subagents are usually configured through your agent's settings rather than written as documents.

## How can AI help?

Use the agent itself to find and evaluate what already exists before building something custom.

- "Search for an existing skill that does [task]. Check its install count and source before recommending it — don't suggest anything with fewer than a few hundred installs unless nothing bigger exists."
- "Here's a skill I just installed: [paste its instructions]. Read through its scripts for anything that looks like it phones out to the network or reads files it has no reason to touch."
- "I keep explaining [specific process] to you every session. Turn it into a skill I can reuse."

## Which tools/skills/resources help?

See [`resources/skills-mcp-hooks-subagents.md`](../../../resources/skills-mcp-hooks-subagents.md) for the current list — the open skills registry and its CLI, and the official Model Context Protocol docs. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

> **Installing a skill without reading what it actually does.** Skills run with full agent permissions — a bad one can do real damage, not just give bad advice.

Treating a security scanner's warning as a verdict instead of a prompt to go look. Some flags are heuristics, not proof of anything malicious — this repo's own build installed two skills that both got flagged, and reading their bundled scripts directly (not just trusting the red flag) was what confirmed they were safe. *The scanner raised an eyebrow. It didn't call the police.*

Reaching for a subagent for something small enough to just do inline, which adds overhead for no benefit. Writing a skill so generic it doesn't actually save you from explaining anything.

## Recommended approach

Check whether a skill already exists before writing one from scratch — search by keyword, and prefer one with real install numbers and a known source over an untested one. Read any skill's actual files before running it, especially anything with its own scripts. Reach for an MCP server only when you genuinely need to touch something live, not as a default. Start with inline work; move to a subagent or a skill only once you've repeated the same request often enough to notice.

## What's next?

With the agent's extensions sorted out, move on to [frontend development](../../ui-ux-frontend/07-frontend/README.md) — the first layer of actually building the product.
