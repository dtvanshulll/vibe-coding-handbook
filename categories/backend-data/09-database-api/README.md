# Store people's information properly

*A spreadsheet is not a database.*<br>
*Neither is that one giant file you're so proud of.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

How your data is structured (tables, columns, relationships) and how other code reaches it (the API's endpoints and the shape of what they return). Two different decisions that have to agree with each other — *like two roommates who both think they're in charge of the thermostat.*

</details>

<details>
<summary><h3>Why bother?</h3></summary>

A schema that's awkward to query, or an API that leaks internal database structure straight into its responses, is painful to fix once anything depends on it. Migrations get riskier the more data is already sitting in the tables they touch. *Nobody enjoys a migration that runs at 2am and a rollback that runs at 3.*

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Once you know roughly what the backend needs to store and expose (after [architecture](../../architecture/03-architecture-folder-structures/README.md)), before writing the backend logic ([topic 08](../08-backend/README.md)) that depends on it.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

A schema with clear table names, explicit foreign keys, and an index on anything you'll filter or sort by often. An API contract that doesn't just mirror your database columns one-to-one — hide internal fields, name things the way a consumer thinks about them, not the way the table does. A migration plan for any schema change on data that already exists.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

```text
Here's what this feature needs to store: [describe it]. Propose a schema with table names, columns, and foreign keys, and tell me which fields need an index and why.
```

```text
Review this API response shape against the database table it comes from. Flag anything that exposes an internal field a client shouldn't see.
```

```text
I need to add [a column/table] to a table that already has data. Write the migration and tell me what happens to existing rows.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| A free database | [postgres](https://github.com/postgres/postgres) (check license) | [supabase](https://github.com/supabase/supabase) (Apache-2.0) |
| Talk to it from your code | [drizzle-orm](https://github.com/drizzle-team/drizzle-orm) (Apache-2.0) | [Prisma](https://github.com/prisma/orm) (Apache-2.0) |
| Look inside it or draw it | [dbeaver](https://github.com/dbeaver/dbeaver) (Apache-2.0) | [drawdb](https://github.com/drawdb-io/drawdb) (AGPL-3.0) |
| Try out your app's requests | [bruno](https://github.com/usebruno/bruno) (MIT) | [hoppscotch](https://github.com/hoppscotch/hoppscotch) (MIT) |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/database-api.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Read these before naming a column `data2`.*

- [PostgreSQL wiki: Don't Do This](https://wiki.postgresql.org/wiki/Don%27t_Do_This): common database mistakes, from the community.
- [SQL style guide](https://www.sqlstyle.guide): how to write database queries neatly (by Simon Holywell).
- [Supabase: Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security): how to keep each person's rows private.
- [Google API design guide](https://docs.cloud.google.com/apis/design): how Google shapes requests and answers.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: data check</h3></summary>

- [ ] Names make sense to a stranger
- [ ] Each person can only reach their own data
- [ ] User input is never glued into a query
- [ ] I have a backup and have tried restoring it
- [ ] Changes to the database are recorded

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

> If your API response is just `SELECT *` wearing a trench coat, a client will eventually see a field it was never supposed to.

Letting the API response shape be a direct dump of the database row. Adding a column without thinking through what happens to rows that already exist. Skipping indexes until a query is already slow in production.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Design the schema first, on paper or in a quick diagram, before generating any migration. Then design the API shape as its own thing — ask what a consumer of this endpoint actually needs, not what the table happens to contain. Run every migration against a copy of real-shaped data before it touches anything live.

</details>

---

**Next:** With data and API shape settled, move to [Security & Authentication](../../security/10-security-auth/README.md) — who's allowed to read or write any of this.
