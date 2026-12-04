# Give your AI extra abilities

*Yes, your AI can do more than apologize.*<br>
*It just needs the right add-ons, ideally ones you've read first.*

[← Back to home](../../../README.md) · [Which skill fits my job?](../../../resources/guides/which-skill.md)

<details>
<summary><h3>What is this about?</h3></summary>

Four different ways to extend what an AI coding agent can do, beyond its default behavior:

| Extension | What it actually is |
|---|---|
| **Skill** | A packaged set of instructions for a specific kind of task |
| **MCP server** | A connection to an external tool or data source (a database, a browser, an API) |
| **Hook** | A command that runs automatically when something happens (a tool call, a file edit) |
| **Subagent** | A separate agent instance you delegate a task to, with its own tools and a fresh context |

They're easy to confuse because they all sound like "the agent does more stuff now." They're not interchangeable.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

An agent's default behavior is general-purpose. Skills give it a proven process for a specific job instead of improvising one each time. MCP servers give it access to things it otherwise can't reach — your actual database, a live browser, a ticketing system. Hooks enforce things automatically instead of relying on you to remember. Subagents let you hand off a task without filling up your own conversation with its intermediate work.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Reach for a skill when you'd otherwise explain the same process from scratch every time. Reach for an MCP server when the agent needs to read or act on something outside its own context — a live system, not a file. Reach for a hook when you want something to happen every time, with no chance of forgetting to ask. Reach for a subagent when a task would otherwise flood your main conversation with output you don't need to see again.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

For a skill: a name, a one-line description of when to use it, and the actual steps — written the way you'd explain it to a capable colleague, not a generic checklist. For an MCP server: just its connection details, usually set up once per project or account. Hooks and subagents are usually configured through your agent's settings rather than written as documents.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Use the agent itself to find and evaluate what already exists before building something custom.

```text
Search for an existing skill that does [task]. Check its install count and source before recommending it — don't suggest anything with fewer than a few hundred installs unless nothing bigger exists.
```

```text
Here's a skill I just installed: [paste its instructions]. Read through its scripts for anything that looks like it phones out to the network or reads files it has no reason to touch.
```

```text
I keep explaining [specific process] to you every session. Turn it into a skill I can reuse.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Find and install abilities | [vercel-labs/skills](https://github.com/vercel-labs/skills) (MIT) | [anthropics/skills](https://github.com/anthropics/skills) (check license) |
| A ready-made working method | [superpowers](https://github.com/obra/superpowers) (MIT) | [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (check license) |
| Connect the AI to other tools | [MCP servers](https://github.com/modelcontextprotocol/servers) (check license) | [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (MIT) |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/skills-mcp-hooks-subagents.md).

</details>

<details>
<summary><h3>Which skills help with icons, text, color and design?</h3></summary>

A **skill** is an instruction pack your AI loads for one kind of job. *Think of it as sending your AI to a very short design school.*

| I need help with... | Skill | Good to know |
|---|---|---|
| Finding icons | [better-icons](https://github.com/better-auth/better-icons) (MIT) | Searches many icon sets |
| Text, color, layout, motion | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) (MIT) | Separate skills such as better-typography and better-colors |
| General screen design | [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) (check license) | From Anthropic |
| Reviewing and polishing a design | [impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0) | Its setup mentions a login, so check what that involves |
| Company and product websites | [taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT) | Needs Node 22+ and a Chrome-type browser |
| Pages that don't look AI-made | [hallmark](https://github.com/Nutlope/hallmark) (MIT) | Made by Together AI |
| Choosing styles, colors and fonts | [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT) | A searchable design helper |
| Animation | [emilkowalski/skills](https://github.com/emilkowalski/skills) (MIT) | Builds and reviews movement |
| Browsing more design skills | [ui-skills](https://github.com/ibelick/ui-skills) (MIT) | A collection you can search |

**To install one**, for example:

```bash
npx skills add jakubkrehel/skills
```

Other skills may have their own steps, so follow each repo's instructions.

> Pick one or two. Installing all of them gives your AI nine opinions and no decision.

*GitHub repos, licenses and links checked on 2026-12-04. Nothing here was installed or tested for this handbook.*

</details>

<details>
<summary><h3>Where can I find MCP servers?</h3></summary>

An **MCP server** is a plug that lets your AI use something outside the chat, like a browser or your GitHub account. *Finally, it can break things in more places.*

**Big lists on GitHub**

- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (MIT): a large list sorted by topic.
- [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) (MIT): another list, good for a second look.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) (check license): example servers from the people behind MCP.

**Good ones to try first**

- [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) (Apache-2.0): lets your AI use a web browser.
- [github/github-mcp-server](https://github.com/github/github-mcp-server) (MIT): lets your AI work with your GitHub.
- [upstash/context7](https://github.com/upstash/context7) (MIT): feeds your AI up-to-date instructions for coding tools. It connects to an online service, so check its limits.

**Search websites**

- [Official MCP Registry](https://registry.modelcontextprotocol.io): the project's own directory.
- [Glama](https://glama.ai/mcp/servers): a large directory you can search.
- [mcp.so](https://mcp.so): a community-run directory.
- [Smithery](https://smithery.ai): another directory.

> Being on a list doesn't make a server safe. It can see and do whatever you allow, so read what it asks for before connecting it.

*GitHub repos and licenses checked on 2026-12-04; websites only checked to load, and their prices weren't checked. Nothing here was installed or tested.*

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Official instructions, for those rare moments when you read instructions.*

- [Model Context Protocol docs](https://modelcontextprotocol.io): what MCP is and how it works.
- [Claude Code hooks](https://code.claude.com/docs/en/hooks): how to run something automatically.
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents): how to hand side jobs to helper AIs.
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (check license): Vercel's own collection of skills.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: before installing an add-on</h3></summary>

- [ ] I know who made it
- [ ] I read its instructions and scripts
- [ ] I know what it can read and change
- [ ] I need it now, not someday
- [ ] I know how to remove it

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

> **Installing a skill without reading what it actually does.** Skills run with full agent permissions — a bad one can do real damage, not just give bad advice.

Treating a security scanner's warning as a verdict instead of a prompt to go look. Some flags are heuristics, not proof of anything malicious — this repo's own build installed two skills that both got flagged, and reading their bundled scripts directly (not just trusting the red flag) was what confirmed they were safe. *The scanner raised an eyebrow. It didn't call the police.*

Reaching for a subagent for something small enough to just do inline, which adds overhead for no benefit. Writing a skill so generic it doesn't actually save you from explaining anything.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Check whether a skill already exists before writing one from scratch — search by keyword, and prefer one with real install numbers and a known source over an untested one. Read any skill's actual files before running it, especially anything with its own scripts. Reach for an MCP server only when you genuinely need to touch something live, not as a default. Start with inline work; move to a subagent or a skill only once you've repeated the same request often enough to notice.

</details>

---

**Next:** With the agent's extensions sorted out, move on to [frontend development](../../ui-ux-frontend/07-frontend/README.md) — the first layer of actually building the product.
