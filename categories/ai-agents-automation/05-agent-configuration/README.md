# Teach your AI your rules once

*You've explained your setup eleven times today.*<br>
*Write it in a file and keep your dignity.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

*You could keep retyping "use pnpm, not npm" at the start of every session forever.* Some people do. They also reheat coffee in the microwave four times before finishing it.

A config file is just a file in your repo that tells your AI coding agent how **this specific project** works: conventions, commands, things to never touch. Claude Code reads `CLAUDE.md`; Codex, Cursor, and several other agents read the shared `AGENTS.md` format.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

Without one, you repeat the same corrections every single session, and the agent has no way to know your project's quirks unless you re-explain them fresh each time. A config file loads automatically, so the agent starts already knowing the rules — instead of learning them the hard way, again, on your production branch.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

As soon as a project has a second session worth of agent work — the first time you'd otherwise retype the same instruction twice. Update it any time you catch yourself repeating a correction the agent should have already known.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

The commands that actually run the project (build, test, lint), the conventions that aren't obvious from the code (naming, folder rules, which patterns to follow), and anything you want enforced automatically, like "never commit without running tests first." Keep it specific — the more concrete the instruction, the more consistently an agent follows it. Don't restate things the code already shows.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Use the agent to draft the file from a project it can already see, then correct what it gets wrong.

```text
Look at this repo's structure, package.json, and test setup. Draft a CLAUDE.md covering the real commands to build, test, and lint, and the conventions you can actually observe in the code — don't guess at rules you can't see evidence for.
```

```text
Here's a mistake you just made: [describe it]. Write the one line that should go in CLAUDE.md so this doesn't happen again.
```

```text
Review my CLAUDE.md against the current codebase and flag anything that's now out of date.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| One rules file many AI tools read | [agents.md](https://github.com/agentsmd/agents.md) (MIT) | - |
| Example rules to borrow | [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) (CC0-1.0) | [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) (check license) |
| A free coding agent in your terminal | [codex](https://github.com/openai/codex) (Apache-2.0) | - |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/agent-configuration.md).

See [Example Agent Configuration](../../../examples/example-agent-config.md) for what an actual one looks like instead of a blank page.

</details>

<details>
<summary><h3>Can I borrow a good CLAUDE.md from other developers?</h3></summary>

*Yes. Copying homework is finally encouraged.*

- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (no license listed): one short file with four rules: think first, keep it simple, change only what's needed, and check the result. Based on Andrej Karpathy's observations, put together by other people. Start here.
- [abhishekray07/claude-md-templates](https://github.com/abhishekray07/claude-md-templates) (MIT): starter files for your own rules, your project's rules and private rules.
- [centminmod/my-claude-code-setup](https://github.com/centminmod/my-claude-code-setup) (MIT): a fuller starter setup with memory files and extras. Read it before copying, because it is a lot.
- [josix/awesome-claude-md](https://github.com/josix/awesome-claude-md) (no license listed): examples collected from real open-source projects.
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) (MIT): a large collection of tips and ways of working.
- [Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md): an article on why shorter files work better.

> Read a borrowed file before using it. You are letting a stranger give your AI orders.

*GitHub repos, licenses and links checked on 2026-12-04. Nothing here was installed or tested for this handbook.*

</details>

<details>
<summary><h3>How do I make my AI work faster and better?</h3></summary>

*Shouting "just fix it" a fourth time has a surprisingly low success rate.*

- **Say what "done" looks like.** "The login test passes" beats "make login work."
- **Give it a way to check itself:** a test, a command to run, or a screenshot.
- **Ask for a plan first** on anything big. Fixing a plan is cheaper than fixing code.
- **One task at a time.** Start a fresh chat when you switch topics (`/clear` in Claude Code).
- **Point at the file.** Don't make it search the whole project for something you can name.
- **Keep your rules file short.** The longer it is, the easier it is to ignore.
- **Fix the rule, not just the mistake.** If it happens twice, write it down.
- **Save work often,** so a bad change is easy to undo.

**A small starter you can paste into `CLAUDE.md`:**

```text
# How to work in this project
- Ask before guessing. If something is unclear, stop and ask.
- Do only what I asked. Do not rewrite other things.
- Prefer the simplest solution.
- Explain your plan before big changes.
- Run the tests before saying it is done, and show me the result.
- Never put passwords or secret keys in the code.
- Use plain words when you explain.
```

**Official guides:** [best practices](https://code.claude.com/docs/en/best-practices) · [memory files](https://code.claude.com/docs/en/memory) · [managing costs](https://code.claude.com/docs/en/costs)

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*The people who make these AI tools wrote down how to talk to them. Wild that we have to read it.*

- [Claude Code best practices](https://code.claude.com/docs/en/best-practices): Anthropic's advice for working with its coding tool.
- [Claude prompt writing guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview): how to ask clearly.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: rules file check</h3></summary>

- [ ] It says how to start and test the project
- [ ] It lists things the AI must never touch
- [ ] It has no passwords or secret keys
- [ ] It's short enough that I'd read it
- [ ] I update it when the AI repeats a mistake

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

Writing a long file full of generic advice ("write clean code") that tells the agent nothing it didn't already know — it's wallpaper, not instruction. Letting the file go stale after a refactor, so it actively misleads the agent instead of helping it.

> **Never put secrets or credentials in this file.** It's usually committed to the repo, which means it's usually committed to the internet too.

Writing it once at the start and never touching it again, instead of updating it the moment the agent gets something wrong that the file could have prevented.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Start small: commands plus the two or three conventions you'd otherwise explain every session. Add a line the moment you correct the same mistake twice. If you use more than one agent, write one `AGENTS.md` at the project root rather than duplicating near-identical files per agent — most tools, Claude Code included via its own equivalent, can be pointed at it.

</details>

---

**Next:** With the agent configured for this project, move on to [skills, MCP servers, hooks, and subagents](../06-skills-mcp-hooks-subagents/README.md) — the ways to extend what the agent can actually do.
