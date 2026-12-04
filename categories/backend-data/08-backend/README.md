# Backend Development

## What is it?

The server-side code: request handling, business logic, talking to the database, calling other services, and sending a response back. The part users never see but depend on for everything the frontend shows them.

## Why do we need it?

An agent can write a working endpoint in minutes, but "working" and "correct" aren't the same thing. Without a clear sense of how data flows and who owns which logic, you end up with business rules scattered across routes, no single place to fix a bug, and a backend that's fast to build but slow to change.

## When do we create it?

After architecture ([topic 03](../../architecture/03-architecture-folder-structures/README.md)) has set the project's structure, and usually alongside database/API design ([topic 09](../09-database-api/README.md)) rather than before or after it — the two shape each other.

## What should it contain?

A clear separation between routing (what URL triggers what), business logic (the actual rules), and data access (talking to the database). Config and secrets loaded from the environment, never hardcoded. A consistent error-response shape so the frontend can handle failures predictably.

## How can AI help?

- "Here's my route handler: [paste it]. Pull the business logic out into its own function and show me the two files side by side."
- "I need an endpoint that does [specific thing]. Write it, then list every input it doesn't validate and every error case it doesn't handle."
- "Review this service function for anything that would break under two requests hitting it at the same time."

## Which tools/skills/resources help?

See [`resources/backend.md`](../../../resources/backend.md) — the twelve-factor app methodology, the OWASP API Security Top 10, and the OpenAPI Specification for designing your contract before you build it.

## What mistakes should we avoid?

Putting business logic directly in route handlers because it's faster to write that way. Trusting the agent's first draft of input validation — it tends to handle the happy path and skip the rest. Hardcoding config values that will need to change between environments.

## Recommended approach

Sketch the data flow for one request end to end (route → logic → database → response) before asking the agent to write it. Keep business logic in plain functions the route handler calls, not inline. Have the agent list edge cases after writing the first version — it's usually better at auditing its own gaps than avoiding them up front.

## What's next?

Once the backend and its data layer take shape, move to [Database & API Design](../09-database-api/README.md) for the schema and contract details, then [Security & Authentication](../../security/10-security-auth/README.md) before anything goes live.
