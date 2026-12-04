# Resources: Backend Development

## The Twelve-Factor App

[12factor.net](https://12factor.net/)

A methodology for building backend services that run reliably as software-as-a-service: codebase, dependencies, config, backing services, and more, as separate factors.

**Why useful:** Most of the "why is this backend hard to deploy" problems trace back to violating one of these twelve rules, usually config baked into code.

**When to use:** While structuring a new backend, especially one that will run in more than one environment (local, staging, production).

**Setup:** Read the site directly; it's a reference, not a tool.

**Cost:** Free.

**Last checked:** 2026-12-04 — site loads and lists all twelve factors (codebase, dependencies, config, backing services, build/release/run, processes, port binding, concurrency, disposability, dev/prod parity, logs, admin processes).

---

## OWASP API Security Top 10

[owasp.org/www-project-api-security](https://owasp.org/www-project-api-security/)

The most common ways APIs get exploited, ranked and explained, maintained by the OWASP Foundation.

**Why useful:** Backend logic is where most of these show up — broken object-level authorization and broken authentication are the top two, and both are backend mistakes, not frontend ones.

**When to use:** While writing any endpoint that touches another user's data or requires being logged in.

**Setup:** Read the project page directly; no install.

**Cost:** Free.

**Last checked:** 2026-12-04 — project page loads and confirms it's the current OWASP API Security project.

---

## OpenAPI Specification

[openapis.org](https://www.openapis.org/) · [spec.openapis.org](https://spec.openapis.org/oas/v3.1.1)

A standard format for describing an HTTP API's shape: endpoints, request/response bodies, auth, in a machine-readable document.

**Why useful:** Writing the contract before the implementation forces you to decide the API's shape up front, instead of discovering it endpoint by endpoint. It also gives an agent something precise to build against.

**When to use:** Before building a backend that other systems (a frontend, a mobile app, a third party) will call.

**Setup:** No install to read the spec; tools like Swagger UI or Redocly can render a written spec file.

**Cost:** The spec itself is free. Current version is 3.1.1.

**Last checked:** 2026-12-04 — openapis.org FAQ and spec.openapis.org both load and confirm 3.1.1 as current.
