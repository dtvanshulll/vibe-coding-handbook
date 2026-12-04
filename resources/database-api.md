# Resources: Database & API Design

## Prisma vs. Drizzle — which ORM?

| | Prisma | Drizzle |
|---|---|---|
| Schema | Custom `.prisma` file, generates a client | Plain TypeScript, no generation step |
| SQL visibility | Abstracted behind the generated client | Close to the SQL you'd write by hand |
| Best for | Teams that want batteries-included tooling (Prisma Studio, strong docs) | Projects where you want to see exactly what query runs, or avoid Prisma's generated-client build step |
| Switching cost | Don't switch mid-project without a specific complaint | Same — this isn't a "just use the new one" call |

Both are actively maintained and free. Pick one early and don't relitigate it without a real reason.

## PostgreSQL Documentation

[postgresql.org/docs](https://www.postgresql.org/docs/)

The official manual for PostgreSQL: data types, indexing, query planning, and server administration, versioned per release.

**Why useful:** It's the primary source, not a blog's summary of it — and index/query behavior is exactly where summaries go stale fastest.

**When to use:** While designing a schema, choosing a data type, or deciding what to index.

**Setup:** Pick the docs page matching your installed Postgres version; no install for reading.

**Cost:** Free.

**Last checked:** 2026-12-04 — postgresql.org/docs loads, current major version is 18, with 17-14 also supported.

**Recommendation:** Recommended — the primary source beats a summary, especially for indexing and query-planning behavior.

**Verification:** Verified through documentation.

---

## Prisma: How Migrations Work

[prisma.io/docs/orm/migrations/how-migrations-work](https://www.prisma.io/docs/orm/migrations/how-migrations-work)

Documentation on how Prisma generates and applies schema migrations as plain SQL files from changes to a schema definition.

**Why useful:** Concrete, versioned walkthrough of how a migration actually gets from "I changed the schema" to "the database changed," which is the part most guides skip.

**When to use:** If you're using Prisma, or want a clear mental model for how migration tooling works in general before adopting one.

**Setup:** `npm install prisma` to add it to a project; the docs page itself needs no setup.

**Cost:** Free (Prisma ORM is open source; Prisma's hosted products are separate and paid).

**Last checked:** 2026-12-04 — page loads, confirms migrations are plain SQL files generated from schema changes, folders named by timestamp.

**Recommendation:** Worth exploring — solid if you're already on Prisma; see Drizzle below for a lighter-weight alternative.

**Verification:** Verified through documentation.

---

## Drizzle ORM

[https://orm.drizzle.team](https://orm.drizzle.team)

A TypeScript ORM that stays close to plain SQL — you write schema and queries in TypeScript, and it generates SQL migrations via its companion `drizzle-kit` CLI, with no separate query language to learn.

**Why useful:** Lighter and more transparent than Prisma — there's no generated client step and no custom schema-file syntax. For an agent writing queries, less abstraction between the code and the SQL it produces means fewer surprises in what actually runs.

**When to use:** Starting a new project where you want ORM convenience without losing visibility into the generated SQL, or where Prisma's generated-client step is more overhead than you want.

**When not to use:** If your team already has deep Prisma experience and no specific complaint about it — switching ORMs mid-project is rarely worth it.

**Setup:** `npm install drizzle-orm drizzle-kit`, define a schema in TypeScript, then run `drizzle-kit generate` and `drizzle-kit migrate`.

**Cost:** Free, open source (Apache-2.0). Drizzle Studio, a database browser, is also free.

**Last checked:** 2026-12-04 — actively maintained, widely adopted alongside Prisma as a current alternative.

**Recommendation:** Recommended — the lower-abstraction option when you want to see the SQL you're actually running.

**Verification:** Verified through documentation.

---

## JSON:API Specification

[jsonapi.org](https://jsonapi.org/) · [format v1.1](https://jsonapi.org/format/)

A specification for how a JSON API should structure its responses, relationships, and errors, so you're not inventing response conventions from scratch.

**Why useful:** Gives you a tested-by-many-projects default for API response shape, instead of debating field-naming and pagination conventions internally every time.

**When to use:** When you want a consistent response convention and don't have a strong reason to invent your own.

**Setup:** Read the spec directly; several server/client libraries implement it if you want tooling support.

**Cost:** Free.

**Last checked:** 2026-12-04 — jsonapi.org loads, current spec is v1.1, finalized September 30, 2022.

**Recommendation:** Worth exploring — useful when you don't have a strong opinion of your own, less useful if your frontend framework already has a fetching convention (e.g. a GraphQL layer).

**Verification:** Verified through documentation.
