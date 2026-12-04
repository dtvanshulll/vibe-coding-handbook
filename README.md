<div align="center">

# Vibe Coding Handbook

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=20&pause=1200&color=38BDF8&center=true&vCenter=true&width=600&lines=Build+smarter.+Ship+better.;What's+actually+worth+using%2C+and+why." alt="Build smarter. Ship better. — what's actually worth using, and why." />

[![License: MIT](https://img.shields.io/badge/license-MIT-38BDF8)](LICENSE)
![Topics](https://img.shields.io/badge/topics-17-38BDF8)

</div>

A curated collection of skills, tools, repositories, architecture patterns and development practices worth knowing if you build software with an AI coding agent — Claude Code, Codex, Cursor, whichever.

Not a list of 500 links where half are abandoned and the other half need a PhD to install. Every entry here answers what it is, why it's worth your time, and how to actually use it.

<details>
<summary><strong>Why should I trust these recommendations?</strong></summary>

<br>

Because putting a GitHub link in a README takes about three seconds. Checking whether the thing still works, reading the actual source of a skill before telling you to run it, and writing down when you should *not* use it — that takes longer, and most link-dump READMEs skip it. See [how entries get evaluated](#how-entries-get-evaluated) below.

</details>

<details>
<summary><strong>Why not just use whatever has the most GitHub stars?</strong></summary>

<br>

Because popularity isn't the same as suitability. A repo can have 50,000 stars and still be the wrong fit for what you're building, or quietly abandoned since its last viral moment. Stars tell you what was popular once — not what works now, for your case.

</details>

## How entries get evaluated

Every entry gets checked against the same list before it earns a spot:

**Functionality** · **Maintenance** · **Documentation** · **Compatibility** · **Pricing** · **Security** · **Limitations** · **Practical value**

And every entry says exactly how far that check went — these aren't interchangeable:

| Level | Means |
|---|---|
| Verified by testing | Actually installed and ran it |
| Verified through documentation | Read the official docs/source, didn't run it |
| Not yet tested | Looks credible, flagged as unverified |

Full standard, including the recommendation labels: [`CONTRIBUTING.md`](CONTRIBUTING.md).

<details>
<summary><strong>See it in action — three real entries from this repo</strong></summary>

<br>

**[skills.sh / the `npx skills` CLI](resources/skills-mcp-hooks-subagents.md)** — a registry for installing agent skills. *Why it's here:* this repo's own build used it directly to find and install skills, then remove one — not a guess, an actual log of use. **Verified by testing.**

**[ESLint](resources/code-quality.md)** — a JS/TS linter that catches real bugs before a human or an agent opens the file. *Limitation worth knowing:* it only helps if you're in JS/TS — Python and Go projects need their own equivalent (`ruff`, `golangci-lint`). **Verified through documentation.**

**[Drizzle ORM](resources/database-api.md)** — a TypeScript ORM that stays close to plain SQL. *When not to use it:* if your team already knows Prisma well and has no specific complaint about it, switching mid-project rarely pays for itself. **Verified through documentation.**

</details>

## Categories

**Planning & Docs** — [Product Planning](categories/planning-docs/01-product-planning/README.md) · [PRD & Requirements](categories/planning-docs/02-prd-requirements/README.md)
*Figuring out what you're building and why, before an agent builds the wrong thing very quickly.*

**Architecture** — [Architecture & Folder Structures](categories/architecture/03-architecture-folder-structures/README.md)
*Named patterns, real folder trees, and guidance on choosing one. Putting every file in `src/` and hoping is not an architecture.*

**AI Agents & Automation** — [Agent Configuration](categories/ai-agents-automation/05-agent-configuration/README.md) · [Skills, MCP, Hooks & Subagents](categories/ai-agents-automation/06-skills-mcp-hooks-subagents/README.md)
*Reusable agent capabilities and integrations — ways to make your agent do more than ask which file to open next.*

**UI/UX & Frontend** — [Design Systems](categories/ui-ux-frontend/04-ui-ux-design-systems/README.md) · [Frontend Development](categories/ui-ux-frontend/07-frontend/README.md) · [SEO & Accessibility](categories/ui-ux-frontend/15-seo-accessibility/README.md)
*Component libraries, design tokens, and the stuff agents forget unless you ask for it twice.*

**Backend & Data** — [Backend Development](categories/backend-data/08-backend/README.md) · [Database & API Design](categories/backend-data/09-database-api/README.md)
*Frameworks, schemas, and API contracts that hold up once more than one person is using the app.*

**Security** — [Security & Authentication](categories/security/10-security-auth/README.md)
*The one category where "it ran without errors" tells you nothing — a broken auth check fails silently, by working.*

**Quality & Testing** — [Code Quality & Best Practices](categories/quality-testing/11-code-quality/README.md) · [Testing & Debugging](categories/quality-testing/12-testing-debugging/README.md)
*Keeping agent-written code maintainable, and catching what a quick glance won't.*

**Shipping & Ops** — [Deployment & DevOps](categories/shipping-ops/13-deployment-devops/README.md) · [Performance & Optimization](categories/shipping-ops/14-performance/README.md) · [Launch & Maintenance](categories/shipping-ops/16-launch-maintenance/README.md)
*Getting it live, keeping it fast, and not finding out about an outage from a tweet.*

**Resources** — [Curated GitHub Repos & Resources](categories/curated-resources/17-curated-resources/README.md)
*Skill marketplaces and awesome-lists worth knowing about, with the usual caveats about star counts.*

## Also here

- [`templates/`](templates/) — PRD template, ready to fill in
- [`resources/`](resources/) — the full evaluated list behind every topic
- [`examples/`](examples/) — a filled-out PRD, folder trees, an agent config, a design-token set

## Contributing

New entries need to earn their place — explain why it belongs, what makes it useful, and how someone would actually use it. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full standard before adding one.

## License

[MIT](LICENSE)
