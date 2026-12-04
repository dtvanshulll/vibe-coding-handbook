# Security & Authentication

## What is it?

Making sure only the right people (or systems) can see or change the right data. Authentication confirms who someone is; authorization decides what they're allowed to do once you know.

## Why do we need it?

Agents write code that works for the case you asked about and often nothing else — including the security case you didn't think to ask about. A login flow that works for a legitimate user and an endpoint that leaks another user's data under the wrong input can look identical in a quick test.

> This is the one topic in the handbook where "it ran without errors" tells you nothing. A broken auth check fails silently, by working.

## When do we create it?

Authentication patterns get decided early, alongside the backend ([topic 08](../../backend-data/08-backend/README.md)). Authorization checks get written into every endpoint as you build it — not bolted on afterward.

## What should it contain?

Passwords hashed with bcrypt, Argon2, or scrypt — never stored in plain text or hashed with MD5/SHA-1. Every endpoint that returns or changes user data checking two separate things: is this request authenticated, and does this specific user own this specific resource. Secrets loaded from environment variables, never committed to the repository.

## How can AI help?

- "Review this endpoint for authorization: does it check that the logged-in user actually owns the resource they're requesting, not just that they're logged in?"
- "Here's my login flow: [paste it]. Point out anywhere a password, token, or session ID could end up in a log file."
- "List the OWASP API Security Top 10 risks that apply to this specific endpoint, one at a time, and tell me which ones it's exposed to."

## Which tools/skills/resources help?

See [`resources/security-auth.md`](../../../resources/security-auth.md) — the OWASP Top 10, the OWASP API Security Top 10, and Better Auth for a modern, framework-agnostic auth library.

## What mistakes should we avoid?

| | Answers | Fails silently when |
|---|---|---|
| Authentication | "Who are you?" | Checked once, then assumed forever |
| Authorization | "Are you allowed to touch *this specific thing*?" | Checked for "logged in" but not "owns this resource" |

Checking that a user is logged in and stopping there — forgetting to check they own the specific thing they're asking for. Rolling your own password hashing or session handling instead of using a maintained library. Putting a secret key in frontend code or in an environment variable prefixed in a way that gets bundled into the client.

## Recommended approach

Use a maintained auth library rather than writing login/session logic from scratch — it's a solved problem with a lot of sharp edges. For every new endpoint, write the authorization check as its own explicit step, separate from the authentication check, even if they happen next to each other in the code.

## What's next?

With access control in place, move to [Code Quality & Best Practices](../../quality-testing/11-code-quality/README.md) to keep the codebase from degrading as more of it gets written.
