# Resources: Security & Authentication

## OWASP Top 10

[owasp.org/Top10/2025](https://owasp.org/Top10/2025/)

The most critical web application security risks, ranked, maintained by the OWASP Foundation. Current edition is 2025.

**Why useful:** It's the reference point nearly every other security guide points back to. Broken Access Control is #1 for the 2025 edition — the single most common way agent-built apps get this wrong.

**When to use:** Early, as a checklist to run any new feature past before it ships, not just once at the end.

**Setup:** Read the project page directly; no install.

**Cost:** Free.

**Last checked:** 2026-12-04 — owasp.org/Top10/2025 loads, confirms 2025 is the current edition and Broken Access Control is #1.

---

## OWASP API Security Top 10

[owasp.org/www-project-api-security](https://owasp.org/www-project-api-security/)

The API-specific companion to the general OWASP Top 10 — risks specific to how APIs get exploited rather than web apps broadly.

**Why useful:** Broken Object Level Authorization and Broken Authentication are #1 and #2 — exactly the two checks this topic calls out as the ones to get right.

**When to use:** While writing or reviewing any endpoint, especially ones involving another user's data.

**Setup:** Read the project page directly; no install.

**Cost:** Free.

**Last checked:** 2026-12-04 — project page loads and confirms it's the current, active OWASP API Security project.

---

## Better Auth

[better-auth.com](https://www.better-auth.com/)

A framework-agnostic authentication and authorization library for TypeScript, covering sessions, social login, and plugins for things like two-factor auth.

**Why useful:** Handles the parts of auth that are easy to get subtly wrong (session handling, token storage, password hashing) so you're not rebuilding them from scratch.

**When to use:** Starting a new TypeScript backend that needs real authentication, not just a demo login form.

**Setup:** `npm install better-auth`, then configure a secret and base URL as environment variables per the docs.

**Cost:** Free and open source.

**Last checked:** 2026-12-04 — better-auth.com/docs loads, confirms current docs (v1.8 beta, v1.6 stable) and installation instructions.
