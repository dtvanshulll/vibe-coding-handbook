# Database & API Design

## What even is this?

How your data is structured (tables, columns, relationships) and how other code reaches it (the API's endpoints and the shape of what they return). Two different decisions that have to agree with each other — *like two roommates who both think they're in charge of the thermostat.*

## Why should I care?

A schema that's awkward to query, or an API that leaks internal database structure straight into its responses, is painful to fix once anything depends on it. Migrations get riskier the more data is already sitting in the tables they touch. *Nobody enjoys a migration that runs at 2am and a rollback that runs at 3.*

## When do we create it?

Once you know roughly what the backend needs to store and expose (after [architecture](../../architecture/03-architecture-folder-structures/README.md)), before writing the backend logic ([topic 08](../08-backend/README.md)) that depends on it.

## What should it contain?

A schema with clear table names, explicit foreign keys, and an index on anything you'll filter or sort by often. An API contract that doesn't just mirror your database columns one-to-one — hide internal fields, name things the way a consumer thinks about them, not the way the table does. A migration plan for any schema change on data that already exists.

## How can AI help?

- "Here's what this feature needs to store: [describe it]. Propose a schema with table names, columns, and foreign keys, and tell me which fields need an index and why."
- "Review this API response shape against the database table it comes from. Flag anything that exposes an internal field a client shouldn't see."
- "I need to add [a column/table] to a table that already has data. Write the migration and tell me what happens to existing rows."

## Which tools/skills/resources help?

See [`resources/database-api.md`](../../../resources/database-api.md) — PostgreSQL's own docs, Prisma's migration guide, and the JSON:API spec for a conventional response shape.

## What mistakes should we avoid?

> If your API response is just `SELECT *` wearing a trench coat, a client will eventually see a field it was never supposed to.

Letting the API response shape be a direct dump of the database row. Adding a column without thinking through what happens to rows that already exist. Skipping indexes until a query is already slow in production.

## Recommended approach

Design the schema first, on paper or in a quick diagram, before generating any migration. Then design the API shape as its own thing — ask what a consumer of this endpoint actually needs, not what the table happens to contain. Run every migration against a copy of real-shaped data before it touches anything live.

## What's next?

With data and API shape settled, move to [Security & Authentication](../../security/10-security-auth/README.md) — who's allowed to read or write any of this.
