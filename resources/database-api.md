# Resources: Database & API Design

## PostgreSQL Documentation

[postgresql.org/docs](https://www.postgresql.org/docs/)

The official manual for PostgreSQL: data types, indexing, query planning, and server administration, versioned per release.

**Why useful:** It's the primary source, not a blog's summary of it — and index/query behavior is exactly where summaries go stale fastest.

**When to use:** While designing a schema, choosing a data type, or deciding what to index.

**Setup:** Pick the docs page matching your installed Postgres version; no install for reading.

**Cost:** Free.

**Last checked:** 2026-12-04 — postgresql.org/docs loads, current major version is 18, with 17-14 also supported.

---

## Prisma: How Migrations Work

[prisma.io/docs/orm/migrations/how-migrations-work](https://www.prisma.io/docs/orm/migrations/how-migrations-work)

Documentation on how Prisma generates and applies schema migrations as plain SQL files from changes to a schema definition.

**Why useful:** Concrete, versioned walkthrough of how a migration actually gets from "I changed the schema" to "the database changed," which is the part most guides skip.

**When to use:** If you're using Prisma, or want a clear mental model for how migration tooling works in general before adopting one.

**Setup:** `npm install prisma` to add it to a project; the docs page itself needs no setup.

**Cost:** Free (Prisma ORM is open source; Prisma's hosted products are separate and paid).

**Last checked:** 2026-12-04 — page loads, confirms migrations are plain SQL files generated from schema changes, folders named by timestamp.

---

## JSON:API Specification

[jsonapi.org](https://jsonapi.org/) · [format v1.1](https://jsonapi.org/format/)

A specification for how a JSON API should structure its responses, relationships, and errors, so you're not inventing response conventions from scratch.

**Why useful:** Gives you a tested-by-many-projects default for API response shape, instead of debating field-naming and pagination conventions internally every time.

**When to use:** When you want a consistent response convention and don't have a strong reason to invent your own.

**Setup:** Read the spec directly; several server/client libraries implement it if you want tooling support.

**Cost:** Free.

**Last checked:** 2026-12-04 — jsonapi.org loads, current spec is v1.1, finalized September 30, 2022.
