# Example Agent Configuration

A real-looking `CLAUDE.md` / `AGENTS.md` for a small web app (Next.js + Postgres), the kind a team would actually commit. Short enough to read in one pass — that's the point. A 500-line config file gets skimmed, not followed.

```markdown
# Project: Acme Invoicing

Next.js 15 app, Postgres via Drizzle, deployed on Railway.

## Commands
- `npm run dev` — local dev server
- `npm run test` — run the test suite before any commit
- `npm run db:migrate` — apply pending Drizzle migrations

## Conventions
- Components: function components only, no class components
- Styling: Tailwind utility classes, no separate CSS files
- API routes: every route handler validates input with Zod before touching the database
- Naming: `camelCase` for functions/variables, `PascalCase` for components

## Boundaries
- Never commit `.env` or anything under `secrets/`
- Don't add a new npm dependency without checking it's actively maintained first
- Don't touch `src/legacy/` — scheduled for removal, not worth fixing

## Testing
- New API routes need at least one test covering the auth-rejection case
- Run `npm run test` before saying a task is done — don't just assume it passes
```

**Why this shape works:** commands up top (an agent needs these immediately), conventions next (so generated code matches the rest of the codebase), boundaries explicit (so "helpful" doesn't mean "deleted the legacy folder"), testing last (the thing to check before calling it done).

**What to skip:** don't restate your whole style guide here — link to it instead. Don't list every file in the repo. This file earns its place by being something an agent actually reads before every task, not an onboarding doc nobody opens twice.

See [Agent Configuration](../categories/ai-agents-automation/05-agent-configuration/README.md) for how to write one of these for your own project.
