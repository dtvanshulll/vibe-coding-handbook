# Vibe Coding Handbook Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first version of the Vibe Coding Handbook as a plain
Markdown repo: scaffold the folder structure, write three full pilot
topics (Product Planning, PRD & Requirements, Architecture & Folder
Structures) with their templates and resource lists, and stub the
remaining 14 categories.

**Architecture:** Static Markdown repo, no build step. `topics/NN-name/
README.md` per category; shared `templates/`, `resources/`, `examples/`
at repo root (structure B from the design doc). Root `README.md` routes
readers into the topics.

**Tech Stack:** Markdown, GitHub-rendered. No code, no dependencies.

**Spec:** `docs/superpowers/specs/2026-12-04-vibe-coding-handbook-design.md`

## Global Constraints

- Markdown only, GitHub-renderable, no build step required to read it.
- Writing style: short, plain, human sentences. No AI-sounding filler
  words ("leverage," "robust," "seamless," "unlock," "furthermore," etc.),
  no padded transitions, no restating the question in the answer.
- Per-topic format (full topics only): What is it? / Why do we need it? /
  When do we create it? / What should it contain? / How can AI help? (2-3
  copyable prompts) / Which tools/skills/resources help? / What mistakes
  should we avoid? / Recommended approach / What's next?
- Stub topics: one-line description + "coming soon" note only. No filler
  content.
- Resource entries: name + link, one-line description, why useful, when
  to use, setup (one line/link), cost (free/paid/partial), last-checked
  date. Only real, currently-maintained resources — verify each link.
- Pilot scope is exactly topics 01, 02, 03 (full). Topics 04-17 are stubs
  only in this plan.

## Review Focus

- A reader skims a full topic page and still can't tell what to do next
  — every full topic's "Recommended approach" and "What's next" sections
  must give one concrete next action, not a vague pointer.
- A linked resource is dead, paywalled without saying so, or abandoned —
  each resource entry must be checked (link loads, maintenance status
  true) before being written down, not assumed from memory.
- A copyable AI prompt is vague enough to produce generic AI output
  (defeating the project's own stated purpose) — each prompt must name a
  concrete deliverable and ask for the project's own short, human style.
- Root README promises content that doesn't exist yet (e.g. linking to
  an unwritten stub as if it's complete) — the router must distinguish
  full topics from stubs visibly.
- Folder/file naming drifts from the agreed `topics/NN-name/README.md`
  pattern partway through (e.g. a topic missing its number prefix) —
  every topic folder name is fixed in Task 1 and reused verbatim by
  every later task.

---

## Task 1: Repo scaffold

**Files:**
- Create: `README.md` (placeholder, filled in Task 7)
- Create: `topics/01-product-planning/.gitkeep`
- Create: `topics/02-prd-requirements/.gitkeep`
- Create: `topics/03-architecture-folder-structures/.gitkeep`
- Create: `topics/04-ui-ux-design-systems/.gitkeep`
- Create: `topics/05-agent-configuration/.gitkeep`
- Create: `topics/06-skills-mcp-hooks-subagents/.gitkeep`
- Create: `topics/07-frontend/.gitkeep`
- Create: `topics/08-backend/.gitkeep`
- Create: `topics/09-database-api/.gitkeep`
- Create: `topics/10-security-auth/.gitkeep`
- Create: `topics/11-code-quality/.gitkeep`
- Create: `topics/12-testing-debugging/.gitkeep`
- Create: `topics/13-deployment-devops/.gitkeep`
- Create: `topics/14-performance/.gitkeep`
- Create: `topics/15-seo-accessibility/.gitkeep`
- Create: `topics/16-launch-maintenance/.gitkeep`
- Create: `topics/17-curated-resources/.gitkeep`
- Create: `templates/.gitkeep`
- Create: `resources/.gitkeep`
- Create: `examples/.gitkeep`
- Create: `.gitignore`

**Interfaces:**
- Produces: the exact 17 topic folder names above, reused verbatim by
  every later task. The `templates/`, `resources/`, `examples/` folder
  names, reused by Tasks 2-6.

- [ ] **Step 1: Create the folder tree**

Create every folder listed in Files above (with a `.gitkeep` so empty
folders are tracked by git).

- [ ] **Step 2: Create `.gitignore`**

Standard OS/editor noise only (`.DS_Store`, `*.swp`, etc.) — this repo has
no build artifacts to ignore.

- [ ] **Step 3: Create placeholder root `README.md`**

One line: `# Vibe Coding Handbook` plus `(under construction — see
docs/superpowers/plans for the build plan)`. Task 7 replaces this.

- [ ] **Step 4: Verify the tree**

Run: `find topics templates resources examples -type d` (or `ls -R` on
Windows/PowerShell: `Get-ChildItem -Recurse -Directory topics,templates,
resources,examples`)
Expected: all 17 topic folders plus `templates`, `resources`, `examples`
are listed, spelled exactly as in Files above.

- [ ] **Step 5: Commit**

```bash
git init
git add .
git commit -m "chore: scaffold handbook repo structure"
```

---

## Task 2: PRD template + example

**Files:**
- Create: `templates/prd-template.md`
- Create: `examples/example-prd.md`

**Interfaces:**
- Consumes: folder names from Task 1 (`templates/`, `examples/`).
- Produces: `templates/prd-template.md` — linked from Task 4 (topic 02)
  and `templates/design-doc-template.md` is a separate file, not this
  one.

- [ ] **Step 1: Write `templates/prd-template.md`**

Sections, each a heading with a one-line instruction comment (not filled
in): Problem, Goals, Non-goals, Users, Requirements, Success metrics,
Out of scope. Keep the whole template under one screen — this is a
fill-in-the-blanks skeleton, not an essay.

- [ ] **Step 2: Write `examples/example-prd.md`**

A short, realistic filled-out PRD using the template above, for a small
fictional product (pick something simple, e.g. a personal habit
tracker). Every section filled with 1-3 sentences, no filler.

- [ ] **Step 3: Verify**

Read both files back. Confirm the template has no filled-in content
(skeleton only) and the example has every section from the template
filled in. Confirm total length of each file is under ~100 lines.

- [ ] **Step 4: Commit**

```bash
git add templates/prd-template.md examples/example-prd.md
git commit -m "docs: add PRD template and example"
```

---

## Task 3: Topic 01 — Product Planning

**Files:**
- Create: `topics/01-product-planning/README.md`
- Create: `resources/product-planning.md`

**Interfaces:**
- Consumes: none (first full topic).
- Produces: `topics/01-product-planning/README.md` linked from the root
  router (Task 7) as topic 01.

- [ ] **Step 1: Write `topics/01-product-planning/README.md`**

Use the nine-section full-topic format from Global Constraints. Content
covers: understanding the problem before choosing tech, competitor
research, deciding whether a PRD is needed, when to write design.md.
Each section a few short sentences, no essays. Include 2-3 copyable AI
prompts for this stage (e.g. "ask the agent to list 3 competing products
and how this idea differs" — prompt must ask for short, human-sounding
output, not a generic report).

- [ ] **Step 2: Write `resources/product-planning.md`**

3-5 real, currently-maintained resources (e.g. a competitor-research
method, a lean-canvas style tool, relevant Claude Code/Codex skills if
any exist for research). Each entry: name+link, one-line description,
why useful, when to use, setup, cost, last-checked date (today's date).
Verify every link actually loads before writing it down.

- [ ] **Step 3: Verify**

Read the topic file back and confirm all nine required headings are
present and each answer is a few sentences, not paragraphs of filler.
Open each resource link and confirm it loads and matches its
description.

- [ ] **Step 4: Commit**

```bash
git add topics/01-product-planning/README.md resources/product-planning.md
git commit -m "docs: write product planning topic"
```

---

## Task 4: Topic 02 — PRD & Requirements

**Files:**
- Create: `topics/02-prd-requirements/README.md`
- Create: `resources/prd-requirements.md`

**Interfaces:**
- Consumes: `templates/prd-template.md` and `examples/example-prd.md`
  from Task 2 (linked, not duplicated).
- Produces: `topics/02-prd-requirements/README.md` linked from root
  router as topic 02.

- [ ] **Step 1: Write `topics/02-prd-requirements/README.md`**

Nine-section format. "What should it contain?" links to
`../../templates/prd-template.md` and `../../examples/example-prd.md`
rather than repeating their content. Covers what a PRD is, why it's
needed before architecture, when to write it, common mistakes (too
vague, too long, no success metric).

- [ ] **Step 2: Write `resources/prd-requirements.md`**

3-5 real resources (PRD writing guides, requirements-engineering
references, relevant agent skills). Same entry format as Task 3. Verify
every link.

- [ ] **Step 3: Verify**

Confirm the topic file's links to the template/example resolve (relative
path correct from `topics/02-prd-requirements/README.md`). Confirm all
nine headings present, short answers, no filler.

- [ ] **Step 4: Commit**

```bash
git add topics/02-prd-requirements/README.md resources/prd-requirements.md
git commit -m "docs: write PRD and requirements topic"
```

---

## Task 5: Topic 03 — Architecture & Folder Structures

**Files:**
- Create: `topics/03-architecture-folder-structures/README.md`
- Create: `resources/architecture-folder-structures.md`
- Create: `examples/example-folder-trees.md`

**Interfaces:**
- Consumes: none directly, but must not contradict the repo's own
  structure (Structure B) when used as an illustrative example.
- Produces: `topics/03-architecture-folder-structures/README.md` linked
  from root router as topic 03.

- [ ] **Step 1: Write `examples/example-folder-trees.md`**

Short folder-tree examples (as fenced code blocks) for: Layered,
Clean Architecture, Feature-Based, MVC, Modular Monolith, and one
language-specific example each for a React/Next.js app, a Node.js API,
and a Python project. Each tree: 10-20 lines max, with a one-line caption
of what it is and one line on when to use it. No universal "best"
claim — state the trade-off instead.

- [ ] **Step 2: Write `topics/03-architecture-folder-structures/README.md`**

Nine-section format. "What should it contain?" links to
`../../examples/example-folder-trees.md` rather than repeating all trees
inline (pick 1-2 to show inline, link the rest). Explicitly states no
architecture is universally best — ties each pattern to the kind of
project it fits (per the design doc's non-goal).

- [ ] **Step 3: Write `resources/architecture-folder-structures.md`**

3-5 real resources (architecture pattern references, starter templates
for common stacks). Same entry format as Task 3. Verify every link.

- [ ] **Step 4: Verify**

Confirm the topic doesn't claim one architecture is universally best.
Confirm relative links resolve. Confirm all nine headings present with
short answers.

- [ ] **Step 5: Commit**

```bash
git add topics/03-architecture-folder-structures/README.md resources/architecture-folder-structures.md examples/example-folder-trees.md
git commit -m "docs: write architecture and folder structures topic"
```

---

## Task 6: Stub topics 04–17

**Files:**
- Create: `topics/04-ui-ux-design-systems/README.md`
- Create: `topics/05-agent-configuration/README.md`
- Create: `topics/06-skills-mcp-hooks-subagents/README.md`
- Create: `topics/07-frontend/README.md`
- Create: `topics/08-backend/README.md`
- Create: `topics/09-database-api/README.md`
- Create: `topics/10-security-auth/README.md`
- Create: `topics/11-code-quality/README.md`
- Create: `topics/12-testing-debugging/README.md`
- Create: `topics/13-deployment-devops/README.md`
- Create: `topics/14-performance/README.md`
- Create: `topics/15-seo-accessibility/README.md`
- Create: `topics/16-launch-maintenance/README.md`
- Create: `topics/17-curated-resources/README.md`

**Interfaces:**
- Consumes: folder names from Task 1.
- Produces: 14 stub files, each linked from root router (Task 7) and
  visibly marked as "coming soon" (not confused with full topics).

- [ ] **Step 1: Write each stub file**

Each file: a `#` heading with the topic's category name, one sentence
describing what the topic will cover, and a line reading
`**Status:** coming soon — not yet written.` Nothing else — no AI
filler, no fake structure.

- [ ] **Step 2: Verify**

Read each of the 14 files. Confirm each is 3-4 lines total and none
contains placeholder content beyond the one-line description.

- [ ] **Step 3: Commit**

```bash
git add topics/04-ui-ux-design-systems topics/05-agent-configuration topics/06-skills-mcp-hooks-subagents topics/07-frontend topics/08-backend topics/09-database-api topics/10-security-auth topics/11-code-quality topics/12-testing-debugging topics/13-deployment-devops topics/14-performance topics/15-seo-accessibility topics/16-launch-maintenance topics/17-curated-resources
git commit -m "docs: add stub pages for remaining categories"
```

---

## Task 7: Root README router

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: all 17 topic folder paths from Task 1, and which of them
  are full (01-03) vs. stub (04-17) from Tasks 3-6.

- [ ] **Step 1: Write the real root `README.md`**

Short intro (what this repo is, in 2-3 sentences, per the design doc's
intent — not a long pitch). A list of all 17 topics as links, with full
topics (01-03) marked plainly (e.g. a checkmark or "written") and stubs
marked "coming soon". A one-line "how to use this repo" note (clone it,
or just read on GitHub). Link to `templates/`, `resources/`, `examples/`
folders.

- [ ] **Step 2: Verify**

Click/check every link in the README resolves to an existing file.
Confirm the full/stub distinction is visible without opening each topic.
Confirm the whole README fits on one screen without scrolling heavily
(a router, not a landing essay).

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: write root README router"
```

---

## Self-Review Notes

- **Spec coverage:** Repo structure (B) → Task 1. Templates/resources
  format → Tasks 2-5. Pilot topics 01-03 full → Tasks 3-5. Stubs 04-17 →
  Task 6. Root router → Task 7. Writing style constraint → Global
  Constraints, applied in every content-writing step.
- **Review Focus coverage:** vague next-actions and dead/unchecked
  resource links are caught in each topic task's Verify step; generic
  AI-prompt quality is called out explicitly in Task 3-5 Step 1; stub-vs-
  full distinction is enforced in Task 7; folder-naming drift is
  prevented by fixing names once in Task 1 and reusing them verbatim.
