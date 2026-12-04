# Vibe Coding Handbook — project rules

These apply to any work on this repository, by Claude Code or anyone else.

When someone wants help building their own project with this handbook, follow [`AGENTS.md`](AGENTS.md).

## What this project is

A curated collection of skills, tools, GitHub repos, development guidelines, architecture patterns, and practical knowledge for building software with AI coding agents. It answers: what's worth using, why, how it actually works, when to use it, how to install/configure it, and how to integrate it into an AI coding workflow.

It is **not**: a generic programming tutorial, a collection of AI prompts, an unfiltered list of GitHub links, a set of articles explaining obvious concepts, or marketing dressed up as documentation. It earns trust through actual research and transparent evaluation, not by claiming to.

## Writing standards

- Simple, human-understandable language. Explain a technical term the first time it appears.
- Informative and slightly sarcastic — not sarcastic in every sentence. The humor supports the explanation; it never replaces it.
- *Italics* for an occasional witty remark or emphasis. **Bold** for important technical terms.
- No generic AI-filler ("leverage," "robust," "seamless," "unlock," "furthermore," "streamline," "in today's landscape").
- No emoji overload, no ALL CAPS for emphasis, no repeating the same joke format in every section.
- Never write a file just to raise the file count. If it doesn't teach something real, don't write it.

## Resource research rules

- Research the actual source before recommending anything — the real repo, the official docs. Never write from memory of "what that kind of tool usually does."
- Check installation instructions, compatibility, pricing (including hidden costs behind a required paid API key), maintenance activity, and known limitations.
- For a skill or script someone would install and run, read its actual instructions/code before recommending it.
- Never fabricate star counts, download numbers, or activity levels.
- Never claim something was installed or tested if it wasn't — say "verified through documentation" or "not yet tested" instead.
- Before naming a specific GitHub repo/tool by username+project, verify via search that it actually exists under that name. A plausible-sounding repo name is not evidence it's real — this repo has already caught one batch of fabricated banner-tool names this way.

## Resource documentation

Where relevant, a resource entry covers: what it is, why it exists, what problem it solves, when to use it, when not to, how to install/configure it, a real usage example, how it fits an AI coding workflow, pricing/limitations, alternatives, and the last verification date.

Don't force every field onto every resource — a guideline doesn't need an install command, a reference doc doesn't need a pricing line. See [`docs/evaluation-methodology/resource-types.md`](docs/evaluation-methodology/resource-types.md) for which fields apply to which resource type.

## Recommendation rules

Justify every recommendation — never "it has a lot of stars" alone. Weigh the project's actual requirements, complexity, cost, maintenance, and compatibility. Name a real alternative where one exists, and say when it fits better.

## Documentation design

- Descriptive headings; question-form headings where they make content easier to scan.
- Native GitHub `<details>`/`<summary>` dropdowns for optional depth — never for information someone needs to make a basic decision.
- Tables for real comparisons (two tools, two approaches). Code blocks for actual commands.
- Italics sparingly. No emoji overload. Keep formatting consistent with the rest of the repo.

## Repository maintenance

- One canonical entry per resource. Link to it from other pages instead of re-describing it.
- Preserve existing useful content — removing something needs a real reason, not just "it's old."
- After moving or renaming any file, verify every internal link that pointed to it still resolves.
- Keep category names and the navigation in `README.md` consistent with the actual folder structure.
- No large structural or architectural change without presenting the options and trade-offs first.

## Contribution standard

A new entry must explain why it belongs, what makes it useful, and how someone would actually use it. Reject without a clear justification: low-effort link submissions, abandoned projects with no historical value, unverified claims, and duplicates of an existing entry.

## Scope control

Before editing, check which files the task actually touches. Don't rewrite an unrelated category, resource file, or the overall structure when the task is scoped to one thing (a README, one category, one resource). Don't assume a future feature is wanted. When a task implies a significant structural or design decision beyond its stated scope, stop and present the options before proceeding.
