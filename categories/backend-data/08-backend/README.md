# Build the part nobody sees

*Nobody will praise your server.*<br>
*They will absolutely notice when it falls over.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

The backend is the server-side code: request handling, business logic, talking to the database, calling other services, sending a response back. The part users never see but depend on for everything the frontend shows them.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

An agent can write a working endpoint in minutes, but **working** and **correct** aren't the same thing. Without a clear sense of how data flows and who owns which logic, you end up with business rules scattered across routes, no single place to fix a bug, and a backend that's fast to build and slow to ever touch again.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

After architecture ([topic 03](../../architecture/03-architecture-folder-structures/README.md)) has set the project's structure, and usually alongside database/API design ([topic 09](../09-database-api/README.md)) rather than before or after it — the two shape each other.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

A clear separation between routing (what URL triggers what), business logic (the actual rules), and data access (talking to the database). Config and secrets loaded from the environment, never hardcoded. A consistent error-response shape so the frontend can handle failures predictably.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

```text
Here's my route handler: [paste it]. Pull the business logic out into its own function and show me the two files side by side.
```

```text
I need an endpoint that does [specific thing]. Write it, then list every input it doesn't validate and every error case it doesn't handle.
```

```text
Review this service function for anything that would break under two requests hitting it at the same time.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Build it in JavaScript or TypeScript | [hono](https://github.com/honojs/hono) (MIT) | [fastify](https://github.com/fastify/fastify) (MIT) |
| Build it in Python, or with more structure | [fastapi](https://github.com/fastapi/fastapi) (MIT) | [nest](https://github.com/nestjs/nest) (MIT) |
| Get a ready-made backend | [supabase](https://github.com/supabase/supabase) (Apache-2.0) | [appwrite](https://github.com/appwrite/appwrite) (BSD-3-Clause) |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/backend.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Big companies argued about this for years so you can skip the meeting.*

- [microsoft/api-guidelines](https://github.com/microsoft/api-guidelines) (check license): Microsoft's rules for how apps talk to each other.
- [Google API design guide](https://docs.cloud.google.com/apis/design): Google's version.
- [Zalando API guidelines](https://opensource.zalando.com/restful-api-guidelines/): a large online shop's detailed rules.
- [goldbergyoni/nodebestpractices](https://github.com/goldbergyoni/nodebestpractices) (CC-BY-SA-4.0): a long list of good habits for Node.js servers.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: server check</h3></summary>

- [ ] Everything people send is checked on the server
- [ ] Private pages require login
- [ ] Errors show a simple message, with details only in logs
- [ ] Passwords and keys are not in the code
- [ ] Login attempts are limited

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

Putting business logic directly in route handlers because it's faster to write that way — it is, right up until the second route needs the same logic and you copy-paste it instead of extracting it.

> **Don't trust the agent's first draft of input validation.** It tends to handle the happy path beautifully and skip everything else — the path where the user is actually trying to break your API.

Hardcoding config values that will need to change between environments — they always do.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Sketch the data flow for one request end to end (route → logic → database → response) before asking the agent to write it. Keep business logic in plain functions the route handler calls, not inline. Have the agent list edge cases after writing the first version — it's usually better at auditing its own gaps than avoiding them up front.

</details>

---

**Next:** Once the backend and its data layer take shape, move to [Database & API Design](../09-database-api/README.md) for the schema and contract details, then [Security & Authentication](../../security/10-security-auth/README.md) before anything goes live.
