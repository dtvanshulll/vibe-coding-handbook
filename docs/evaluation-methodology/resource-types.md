# Resource types

Treating everything as "a GitHub link" loses information a reader needs. Here's what each type actually means in this handbook, and which fields from [`CONTRIBUTING.md`](../../CONTRIBUTING.md) apply.

## Repository

A real, runnable software project — a library you'd clone, fork, or inspect the source of.

Fields that matter most: Setup, Cost, Maintenance, Compatibility.

## Skill

Reusable instructions for an AI agent (a Claude Code / Codex / Cursor skill, usually a `SKILL.md` plus scripts).

Fields that matter most: Security (read the actual instructions and scripts before recommending install), Setup (the exact install command), Maintenance.

## MCP server

A tool or data connection an AI application can call — exposes resources, prompts, or tool calls over the Model Context Protocol.

Fields that matter most: Setup (how it's configured/connected), Security (what it can access), Cost (many require a paid API key behind them).

## Guideline

A set of development or design rules — not software, nothing to install.

Fields that matter most: What is it? / Why useful? / When to use it. Skip Setup entirely.

## Template

A reusable document or project starting point (a PRD template, a folder-tree skeleton).

Fields that matter most: What's in it, how to adapt it. Skip Cost (always free) and Maintenance (usually static).

## Library

A package a developer integrates into their own application code (an ORM, a UI component set, a testing framework).

Fields that matter most: Setup (install command), Compatibility (which stacks it fits), Cost.

## Workflow

A sequence of practical steps for doing something repeatedly (a code-review process, a release checklist).

Fields that matter most: What is it? / When to use it / the actual steps. Skip Setup and Cost.

## Reference

Official documentation or technical knowledge with no install step — a spec, an API reference, a standards doc.

Fields that matter most: What is it? / Why useful? Skip Setup entirely; Cost is almost always free.

---

Not every field in `CONTRIBUTING.md`'s resource format applies to every type. Use the type to decide what to skip — never leave a field blank without a reason, and never invent a value (a Setup command, a price) just to fill the template.
