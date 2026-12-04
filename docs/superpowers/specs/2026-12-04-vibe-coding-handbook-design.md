# Vibe Coding Handbook — Design

## Intent

A Markdown-based GitHub repo that teaches people how to plan, structure, and
build software with AI coding agents (Claude Code, Codex, Cursor, etc.) —
not just how to prompt them. Each topic explains what to do, why, and how,
with real examples and vetted tool/skill/MCP links.

This is not a web app yet. It's a repo you can read on GitHub, clone, and
reuse templates from.

## Goals

- Teach the thinking behind each development stage (planning, PRD,
  architecture, design, security, testing, deployment, etc.), not just
  commands to run.
- Keep every page short: a heading, then a short, plain answer. No filler,
  no AI-sounding prose.
- Curate real, actively maintained resources (repos, skills, MCP servers)
  per topic — not a star-count dump.
- Make it usable immediately: templates and example prompts people can
  copy.

## Non-goals (for now)

- No website, no search UI, no interactive dropdowns. Plain Markdown only.
- No attempt to cover all 17 categories in full depth immediately.
- No automated resource scraping — resources are picked and checked by
  hand.

## Anti-goals

- Reads like a generic AI-generated listicle.
- Pages so long people stop reading.
- Recommending a tool/repo just because it's popular, without checking it
  still works and is maintained.

## Constraints

- Markdown only, GitHub-renderable, no build step required to read it.
- Agent-independent where possible; agent-specific notes called out
  explicitly (Claude Code vs. Codex vs. Cursor) rather than assumed.

## Approaches considered (repo structure)

**A. Flat numbered folders** (`01-product-planning/README.md`, ...) —
simplest, matches reading order, but no shared place for templates or
resources that apply across topics.

**B. Topic folders + shared top-level dirs** — `topics/01-product-planning/
README.md` plus repo-level `templates/`, `resources/`, `examples/`. Keeps
reusable assets separate from topic write-ups so they can grow
independently and be reused across topics.

**C. Fully self-contained topic folders** (each topic has its own
templates/examples/resources subfolders) — keeps topics independent but
duplicates structure and makes shared resources (useful to multiple
topics) awkward to reference.

**Chosen: B.** Resources and templates are often useful across more than
one topic (e.g. a PRD template referenced from both Planning and PRD
topics), so keeping them at the top level avoids duplication as the repo
grows.

## Repo structure

```
/
├── README.md                     # overview, how to navigate
├── topics/
│   ├── 01-product-planning/README.md
│   ├── 02-prd-requirements/README.md
│   ├── 03-architecture-folder-structures/README.md
│   ├── 04-ui-ux-design-systems/README.md       (stub)
│   ├── 05-agent-configuration/README.md        (stub)
│   ├── 06-skills-mcp-hooks-subagents/README.md (stub)
│   ├── 07-frontend/README.md                   (stub)
│   ├── 08-backend/README.md                    (stub)
│   ├── 09-database-api/README.md               (stub)
│   ├── 10-security-auth/README.md              (stub)
│   ├── 11-code-quality/README.md                (stub)
│   ├── 12-testing-debugging/README.md           (stub)
│   ├── 13-deployment-devops/README.md           (stub)
│   ├── 14-performance/README.md                 (stub)
│   ├── 15-seo-accessibility/README.md           (stub)
│   ├── 16-launch-maintenance/README.md          (stub)
│   └── 17-curated-resources/README.md           (stub)
├── templates/        # PRD template, design.md template, AGENTS.md template, etc.
├── resources/        # per-category curated tool/skill/MCP lists
└── examples/         # filled-out example docs (example PRD, example design.md)
```

## Per-topic page format

Each full (non-stub) topic page uses short headings, each followed by a
short answer (a few sentences, not essays):

1. What is it?
2. Why do we need it?
3. When do we create it?
4. What should it contain? (structure, with a short example)
5. How can AI help? (2-3 copyable prompts)
6. Which tools/skills/resources help? (links into `resources/`)
7. What mistakes should we avoid?
8. What's the recommended approach? (default pick + when to deviate)
9. What's next?

A stub page has just: a one-line description of the topic and a "coming
soon" note — no filler content.

## Resource entry format (in `resources/`)

Each resource: name + link, one-line description, why it's useful, when
to use it, setup (one line or link), cost (free/paid/partial), and
last-checked date. Only resources that are actually maintained and worth
using — no padding to look comprehensive.

## Decided

- Pilot scope: fully write topics 01, 02, 03. Stub the rest.
- Repo structure: B, as above.
- Writing style: short, plain, human. No AI-sounding filler words
  ("leverage," "robust," "seamless," "unlock," "furthermore," etc.), no
  padded transitions, no restating the question in the answer.
- Format: heading + short answer. No expandable/interactive elements
  (that's a future web version, out of scope now).

## Left to the builder

- Exact wording of each answer within the above format and length
  constraints.
- Which specific resources (repos/skills/MCP servers) to list per pilot
  topic — pick real, currently-maintained ones and verify links work.
- Example content (a short example PRD excerpt, a short example folder
  tree) for each pilot topic.
