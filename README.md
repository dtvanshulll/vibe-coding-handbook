<div align="center">

<img src="assets/banner.svg" width="100%" alt="Vibe Coding Handbook. Build smarter. Ship better. Skills, architecture, tools and workflows for building software with AI coding agents." />

[![License: MIT](https://img.shields.io/badge/license-MIT-38BDF8)](LICENSE)
![Topics](https://img.shields.io/badge/topics-17-38BDF8)
![No fluff](https://img.shields.io/badge/no%20fluff-verified%20links%20only-38BDF8)

</div>

### Do I actually need this handbook?

*Technically no. You could also just ask an AI agent to "build me an app" and see what happens.* Good luck.

A curated knowledge base for building software with AI coding agents (Claude Code, Codex, Cursor) — not another "10 ChatGPT prompts that will change your life" list.

It answers two questions: **what's actually worth using**, and **how do you use it in a real project**. Not a tutorial series — a reference you come back to per topic.

## Categories

<details>
<summary><h3>Planning & Docs</h3></summary>

*Yes, thinking before building. Wild concept, we know.*<br>
*Skip it and your agent will happily build the wrong app at record speed.*

**[Not sure your idea is worth building? Check first →](categories/planning-docs/01-product-planning/README.md)**

- [Sum up your idea on one page](https://leanstack.com)
- [Fill in that page online, free](https://canvanizer.com/new/lean-canvas)
- [Ask people questions that get honest answers](https://www.momtestbook.com)
- [See what similar apps get right and wrong](https://www.nngroup.com/articles/competitive-usability-evaluations/)

**[AI keeps building the wrong thing? Explain it better →](categories/planning-docs/02-prd-requirements/README.md)**

- [How to write down what your app should do](https://www.atlassian.com/agile/product-management/requirements)
- [A ready-made form to fill in](https://www.atlassian.com/software/confluence/templates/product-requirements-document)
- [Why writing it down saves you pain](https://www.pragmaticinstitute.com/resources/articles/product/on-reqs-and-specs)
- [A free tool that turns your notes into steps for the AI](https://github.github.io/spec-kit/)

</details>

<details>
<summary><h3>Architecture</h3></summary>

*Putting every file in `src/` is a choice. Not a good one.*<br>
*Pick a shape now, or your agent will invent five of them.*

**[Files all over the place? Organize your project →](categories/architecture/03-architecture-folder-structures/README.md)**

- [Keep the core of your app separate from the rest](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Common ways to arrange a web app](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)
- [Name your code after the real-world problem](https://martinfowler.com/bliki/DomainDrivenDesign.html)
- [Where files go in a Next.js website](https://nextjs.org/docs/app/getting-started/project-structure)
- [How to arrange a Python project](https://packaging.python.org/en/latest/tutorials/packaging-projects/)

</details>

<details>
<summary><h3>AI Agents & Automation</h3></summary>

*Your agent has no memory of the last 40 times you explained this.*<br>
*Write it down once, then hand it some actual tools.*

**[Tired of repeating yourself? Teach your AI your rules once →](categories/ai-agents-automation/05-agent-configuration/README.md)**

- [Make Claude remember your rules](https://code.claude.com/docs/en/memory)
- [One rules file many AI tools can read](https://agents.md)
- [Set rules for the Cursor editor](https://cursor.com/docs/context/rules)

**[Want your AI to do more? Give it extra abilities →](categories/ai-agents-automation/06-skills-mcp-hooks-subagents/README.md)**

- [Find and add new abilities for your AI](https://skills.sh)
- [Official examples from Claude's maker](https://github.com/anthropics/skills)
- [Run something automatically while the AI works](https://code.claude.com/docs/en/hooks)
- [Connect your AI to other apps and data](https://modelcontextprotocol.io)
- [Hand side jobs to helper AIs](https://code.claude.com/docs/en/sub-agents)

</details>

<details>
<summary><h3>UI/UX & Frontend</h3></summary>

*Left alone, an agent will give you a purple gradient and call it design.*<br>
*Give it rules, and remind it that screen readers exist.*

**[App looks ugly or messy? Make it look good →](categories/ui-ux-frontend/04-ui-ux-design-systems/README.md)**

- [Ready-made buttons, forms and menus you can copy](https://ui.shadcn.com)
- [Building blocks that work with a keyboard too](https://radix-ui.com/primitives)
- [Pick colors that match](https://coolors.co)
- [Check your text is easy to read](https://webaim.org/resources/contrastchecker/)
- [Style your pages faster](https://tailwindcss.com)

**[Building the screens people click? Start here →](categories/ui-ux-frontend/07-frontend/README.md)**

- [Ready-made buttons, forms and menus you can copy](https://ui.shadcn.com)
- [Style your pages faster](https://tailwindcss.com)
- [Help your app remember things between screens](https://github.com/pmndrs/zustand)
- [Check small pieces of your code](https://vitest.dev)

**[Nobody can find or use your site? Fix that →](categories/ui-ux-frontend/15-seo-accessibility/README.md)**

- [Find parts of your site some people can't use](https://chromewebstore.google.com/detail/lhdoppojpmngadmnindnejefpokejbdd)
- [A checklist so everyone can use your site](https://webaim.org/standards/wcag/checklist)
- [Hear your site read aloud, like blind users do](https://www.nvaccess.org/download/)
- [Help Google find your site](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)

</details>

<details>
<summary><h3>Backend & Data</h3></summary>

*Works great with one user, who is you, on your laptop.*<br>
*Plan the schema and the API before real people show up.*

**[Need the app to work behind the scenes? Start here →](categories/backend-data/08-backend/README.md)**

- [Twelve good habits for online apps](https://12factor.net/)
- [A small, fast tool for building the hidden part of an app](https://hono.dev)
- [The most common ways attackers get in](https://owasp.org/www-project-api-security/)
- [A standard way to describe how apps talk to each other](https://www.openapis.org/)

**[Need to save people's information? Store it properly →](categories/backend-data/09-database-api/README.md)**

- [The manual for a popular free database](https://www.postgresql.org/docs/)
- [Change your database without losing track](https://www.prisma.io/docs/orm/migrations/how-migrations-work)
- [Work with your database from your code](https://orm.drizzle.team)
- [A common format for sending data](https://jsonapi.org/)

</details>

<details>
<summary><h3>Security</h3></summary>

*"It ran without errors" proves nothing here.*<br>
*A broken permission check looks exactly like a working one, until it doesn't.*

**[Worried someone could see other people's data? Lock it down →](categories/security/10-security-auth/README.md)**

- [The biggest security mistakes websites make](https://owasp.org/Top10/2025/)
- [The biggest mistakes in how apps share data](https://owasp.org/www-project-api-security/)
- [Add sign-up and login without building it yourself](https://www.better-auth.com/)

</details>

<details>
<summary><h3>Quality & Testing</h3></summary>

*"Looks right to me" is not a test suite.*<br>
*Read what the agent wrote, then make it prove it works.*

**[Code turning into a mess? Keep it clean →](categories/quality-testing/11-code-quality/README.md)**

- [Spot the signs of messy code](https://refactoring.guru/refactoring/smells)
- [Catch mistakes automatically as you type](https://eslint.org)
- [How Google checks code before accepting it](https://google.github.io/eng-practices/review/)
- [What to look for when checking code is safe](https://owasp.org/projects/code-review-guide)

**[Does it really work? Find the bugs before your users do →](categories/quality-testing/12-testing-debugging/README.md)**

- [Make a robot click through your site](https://playwright.dev/)
- [Check your page's health in the browser](https://developer.chrome.com/docs/lighthouse/overview)
- [Test code written in Python](https://docs.pytest.org/)

</details>

<details>
<summary><h3>Shipping & Ops</h3></summary>

*"Runs on my machine" is not a deployment strategy.*<br>
*Get it live, keep it fast, and hear about outages before Twitter does.*

**[Ready to show the world? Put it online →](categories/shipping-ops/13-deployment-devops/README.md)**

- [Put your website online in minutes](https://vercel.com/docs/frameworks/full-stack/nextjs)
- [Run checks automatically on every change](https://docs.github.com/en/actions/get-started/quickstart)
- [Make your app run the same on any computer](https://docs.docker.com/guides/get-started/)
- [Host your app and its database together](https://railway.com/)

**[App feels slow? Speed it up →](categories/shipping-ops/14-performance/README.md)**

- [Get a score for your page's speed](https://developer.chrome.com/docs/lighthouse/overview)
- [What makes a page feel fast to people](https://web.dev/vitals)
- [See exactly what is slowing a page down](https://developer.chrome.com/docs/devtools/performance)
- [Find the slow parts of Python code](https://github.com/benfred/py-spy)

**[Already launched? Keep it from breaking →](categories/shipping-ops/16-launch-maintenance/README.md)**

- [Get told when your app crashes](https://sentry.io)
- [Get told when your site goes down](https://uptimerobot.com)
- [Keep a readable list of what changed](https://keepachangelog.com)

</details>

<details>
<summary><h3>Resources</h3></summary>

*More links, because you clearly didn't have enough tabs open.*<br>
*At least someone checked these ones.*

**[Want more useful stuff? Browse these collections →](categories/curated-resources/17-curated-resources/README.md)**

- [A shop of add-ons for AI helpers](https://skills.sh)
- [Official add-ons from Claude's maker](https://github.com/anthropics/skills)
- [A big list of Claude Code extras](https://github.com/hesreallyhim/awesome-claude-code)
- [A big list of Claude add-ons](https://github.com/ComposioHQ/awesome-claude-skills)
- [Add-ons for many different AI tools](https://github.com/VoltAgent/awesome-agent-skills)

</details>

Each topic page tells you what's worth using and why, with real setup steps — not a list of unverified links.

## License

[MIT](LICENSE)
