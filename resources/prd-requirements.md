# Resources: PRD & Requirements

## Atlassian: How to Create a Product Requirements Document (PRD)

[atlassian.com/agile/product-management/requirements](https://www.atlassian.com/agile/product-management/requirements)

A free guide covering what a PRD is, who writes it, and the sections a typical one includes (objective, assumptions, requirements, scope).

**Why useful:** Written for teams actually shipping software, not a theory piece. Good first read if you've never written a PRD before.

**When to use:** Before you touch the template in this repo, if "PRD" is a new concept to you.

**Setup:** Read directly, no signup.

**Cost:** Free.

**Last checked:** 2026-12-04 — page loads, content matches description.

**Recommendation:** Recommended — practical, not theoretical; good first read.

**Verification:** Verified through documentation.

---

## Atlassian: Free Product Requirements Document Template (Confluence)

[atlassian.com/software/confluence/templates/product-requirements-document](https://www.atlassian.com/software/confluence/templates/product-requirements-document)

A ready-made PRD template inside Confluence, with sections for objective, success metrics, assumptions, options, open questions, and out of scope.

**Why useful:** Heavier than the template in this repo — useful once a project outgrows a one-page PRD and needs a team-facing doc with its own success-metrics table and open-questions log.

**When to use:** When you're already on Confluence, or want to see a more detailed structure than the lightweight one here.

**Setup:** Click "Use template," which prompts a free Confluence sign-up if you don't have one.

**Cost:** Free (Confluence has paid tiers, but the template itself doesn't require one).

**Last checked:** 2026-12-04 — page loads, template sections confirmed.

**Recommendation:** Worth exploring — only if you're already on Confluence; otherwise the template in this repo is lighter.

**Verification:** Verified through documentation.

---

## On Reqs and Specs (Pragmatic Institute)

[pragmaticinstitute.com/resources/articles/product/on-reqs-and-specs](https://www.pragmaticinstitute.com/resources/articles/product/on-reqs-and-specs)

A short article on the difference between a requirement (the problem, stated without a solution) and a spec (the solution). Argues against mixing the two in one document.

**Why useful:** The single most common PRD mistake is writing solutions dressed up as requirements ("add a button that does X" instead of "users need to do X"). This article names that mistake clearly.

**When to use:** While filling in the Requirements section of a PRD, if you're not sure whether a line belongs there or in a design doc.

**Setup:** Read directly, no signup.

**Cost:** Free.

**Last checked:** 2026-12-04 — page loads, article content matches description.

**Recommendation:** Recommended — the clearest statement of the single most common PRD mistake.

**Verification:** Verified through documentation.

---

## GitHub Spec Kit

[github.github.io/spec-kit](https://github.github.io/spec-kit/) · [github.com/github/spec-kit](https://github.com/github/spec-kit)

An open-source toolkit that structures AI-agent coding work around a spec. The full stage chain is: `/speckit.constitution` (sets project-wide rules), `/speckit.specify`, `/speckit.clarify` (resolve ambiguity before planning), `/speckit.plan`, `/speckit.checklist`, `/speckit.tasks`, `/speckit.analyze` (cross-checks the plan/tasks against the spec), `/speckit.implement`, and `/speckit.converge` (final check of the implementation against spec, plan, and tasks). Only `/speckit.specify` is strictly required before `/speckit.plan` — the rest (clarify, checklist, analyze, converge) are quality gates you add when a project has real ambiguity, not mandatory steps. Exact command syntax depends on which agent you're using — Codex CLI in skills mode uses `$speckit-*` instead of `/speckit.*`. Works with Claude, Copilot, Gemini, Codex, and others.

**Why useful:** It's the agent-era version of the same idea this topic is about — write down what you want before the agent starts generating code. Useful if you want that discipline enforced by tooling instead of habit.

**When to use:** On a project where you want the PRD (or a spec derived from it) to directly drive agent task breakdown, not just sit in a docs folder. The quality-gate stages (clarify, checklist, analyze) earn their cost on projects with real ambiguity — skip them on something simple enough that `/speckit.specify` and `/speckit.plan` already cover it.

**Setup:** `uv tool install specify-cli`, then `specify init <project> --integration <your-agent>`. Commands run inside your coding agent, not the terminal.

**Cost:** Free, open source (MIT).

**Last checked:** 2026-12-04 — docs site and GitHub repo both load; full stage list (including the newer clarify/checklist/analyze/converge stages) confirmed against the official reference.

**Recommendation:** Worth exploring — solid for agent-driven spec work, but the full stage chain is more process than most projects need; start with specify/plan/tasks/implement and add gates only when ambiguity actually shows up.

**Verification:** Verified through documentation.
