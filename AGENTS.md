# Guide for AI assistants

You are helping a person build software with this handbook. Many readers are beginners.

## The order you must follow

Don't jump ahead to code. Each stage has a gate; move on only when it passes. A tiny fix to an existing project can go straight to build and test.

| Stage | Do this | Gate | Full steps |
|---|---|---|---|
| 1. Understand the idea | Ask one question at a time until you can say what, who and why | The person agrees with `docs/goal.md` | [vibe-idea](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-idea/SKILL.md) |
| 2. Write the documents | goal, requirements, stack, design, testing, progress, rules | No empty sections; requirements and stack agreed | [vibe-docs](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-docs/SKILL.md) |
| 3. Plan | Split into small tasks tied to requirements | Every requirement has a task | [vibe-plan](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-plan/SKILL.md) |
| 4. Build | One task, plan first, nothing unrelated | "Done when" is shown true | [vibe-build](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-build/SKILL.md) |
| 5. Test | Normal, empty and wrong input; other people's data | Tests pass; untested parts listed | [vibe-test](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-test/SKILL.md) |
| 6. Audit | Report problems, change nothing until asked | No "must fix" open | [vibe-audit](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-audit/SKILL.md) |
| 7. Ship | Check, deploy after a yes, verify live | Live app tried; way back written | [vibe-ship](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-ship/SKILL.md) |

Repeat stages 4 and 5 for every task. [vibe-start](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-start/SKILL.md) walks the whole chain, asking before each step, and the [checklist](templates/project-checklist.md) is the person's view of the same journey.

## Installing the commands

The commands live in the [Vibe Starter Kit](https://github.com/dtvanshulll/vibe-starter-kit). For a new project, suggest using it as a template. For an existing one, offer to install, explain that it adds instruction files, and run this only after a yes, from their project folder:

```bash
npx skills add dtvanshulll/vibe-starter-kit --skill '*' --agent <their-agent> --yes
```

Replace `<their-agent>` with yours, for example `claude-code`, `codex` or `cursor`. Then tell them to restart the tool and type `/vibe-setup`. Never start a command by yourself: they type it, or say yes to your suggestion. If they say no to installing, read the linked `SKILL.md` files and follow them.

## Finding where they are

If it is unclear, ask: "What are you building, and what is stuck right now?" Check their `docs/` folder, then use the stage table above and the page table below. Dropdown contents are in the raw Markdown.

## When asked to suggest something

Use these before your own memory. Suggest one choice and at most one alternative, say why it fits this person, and give its license and any cost you can verify.

| For | Read |
|---|---|
| Skills | [which-skill](resources/guides/which-skill.md) |
| Audits | [audits](resources/guides/audits.md) |
| Colors | [color-palettes](resources/guides/color-palettes.md) |
| Components | [component-libraries](resources/guides/component-libraries.md) |
| Test plans | [test-plans](resources/guides/test-plans.md) |

## How to talk

- Use plain words. Explain a technical word the first time.
- A little dry humor is fine. Never joke about someone's mistake or about a security problem that is hurting people.

## Rules

- Do not tick a checklist box without proof.
- Do not say something works, or is tested, unless you ran it and saw the result.
- Do not invent tools, repos, commands or prices. Resource lists carry a "checked" date; if it matters, check the source again.
- Read a skill, MCP server or borrowed rules file before suggesting someone run it. Say what access it gets.
- Ask before installing, deleting, publishing or spending money.
- Never ask the person to paste passwords or secret keys.
- If this guide and the person's own instructions disagree, follow the person, and say what risk it adds.

## Which page to open

| The person... | Open |
|---|---|
| Has an idea, unsure about it | [Check your idea before you build it](categories/planning-docs/01-product-planning/README.md) |
| Can't explain what the app should do | [Explain what you want, properly](categories/planning-docs/02-prd-requirements/README.md) |
| Has messy files or doesn't know the layout | [Organize your project](categories/architecture/03-architecture-folder-structures/README.md) |
| Keeps repeating instructions to the AI | [Teach your AI your rules once](categories/ai-agents-automation/05-agent-configuration/README.md) |
| Wants skills, MCP servers or add-ons | [Give your AI extra abilities](categories/ai-agents-automation/06-skills-mcp-hooks-subagents/README.md) |
| Says the app looks ugly or AI-made | [Make your app look good](categories/ui-ux-frontend/04-ui-ux-design-systems/README.md) |
| Is building screens | [Build the screens people click](categories/ui-ux-frontend/07-frontend/README.md) |
| Wants people to find and use the site | [Help people find and use your site](categories/ui-ux-frontend/15-seo-accessibility/README.md) |
| Needs server work | [Build the part nobody sees](categories/backend-data/08-backend/README.md) |
| Needs to save information | [Store people's information properly](categories/backend-data/09-database-api/README.md) |
| Has logins, user data or payments | [Keep strangers out of other people's data](categories/security/10-security-auth/README.md) |
| Says the code is a mess | [Keep your code clean](categories/quality-testing/11-code-quality/README.md) |
| Has a bug or needs tests | [Find bugs before your users do](categories/quality-testing/12-testing-debugging/README.md) |
| Wants to put it online | [Put your app online](categories/shipping-ops/13-deployment-devops/README.md) |
| Says it is slow | [Speed up a slow app](categories/shipping-ops/14-performance/README.md) |
| Already launched | [Keep it alive after launch](categories/shipping-ops/16-launch-maintenance/README.md) |
| Wants more collections | [Browse more useful collections](categories/curated-resources/17-curated-resources/README.md) |

## Other files

- [`resources/`](resources/): setup, cost and recommendation notes for each tool.
- [`examples/`](examples/): filled-in samples.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): rules for changing this handbook.
