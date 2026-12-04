# Resources: Frontend Development

## shadcn/ui

[https://ui.shadcn.com](https://ui.shadcn.com)

The same component library referenced in topic 04 — components you copy into your own codebase rather than install as an opaque package.

**Why useful:** An agent can read and modify the actual component source directly, instead of working around a library it can't see inside.

**When to use:** Building out real screens once your design system (topic 04) is settled.

**Setup:** `npx shadcn@latest init`, then `npx shadcn@latest add <component>`.

**Cost:** Free, open source.

**Last checked:** 2026-12-04.

**Recommendation:** Recommended — the default choice for a React component layer; source you own beats a package you can't see inside.

**Verification:** Verified through documentation.

## Tailwind CSS

[https://tailwindcss.com](https://tailwindcss.com)

The utility-class CSS framework most shadcn/ui components are built on.

**Why useful:** One consistent set of spacing/color/type utilities instead of hand-written CSS values that drift between components.

**When to use:** From the start of the frontend build, before CSS conventions have had a chance to drift.

**Setup:** `npm install tailwindcss` plus the framework-specific integration steps on the docs site.

**Cost:** Free, open source.

**Last checked:** 2026-12-04.

**Recommendation:** Recommended — the de facto standard utility-CSS approach; what shadcn/ui itself is built on.

**Verification:** Verified through documentation.

## Zustand

[https://github.com/pmndrs/zustand](https://github.com/pmndrs/zustand)

A small, unopinionated state-management library for React. Holds app state in a plain store you read with a hook, without the boilerplate of actions/reducers/providers.

**Why useful:** Most frontend apps need state that outlives a single component tree (current user, UI mode, cart contents) but don't need Redux's ceremony to get it. An agent can read and write a Zustand store with a few lines, which keeps generated code simple to review.

**When to use:** As soon as you're passing the same state through more than two or three levels of props. Skip it for state that's genuinely local to one component.

**When not to use:** For server data that's really a cache of an API response — use a data-fetching library (e.g. TanStack Query) for that instead of hand-rolling it in a store.

**Setup:** `npm install zustand`, then `create()` a store and import the hook where needed.

**Cost:** Free, open source.

**Last checked:** 2026-12-04 — repo active, widely adopted, current major version is 5.x.

**Recommendation:** Recommended — the lightest-weight option that still scales past a toy app.

**Verification:** Verified through documentation.

## Vitest

[https://vitest.dev](https://vitest.dev)

A fast unit-testing framework built for Vite-based frontend projects, with a Jest-compatible API.

**Why useful:** Lets you actually check that a component or a piece of frontend logic an agent wrote does what it claims, instead of trusting it by eye. Fast enough to run on every save.

**When to use:** Any frontend project already using Vite (or a framework built on it) that needs unit tests for components, hooks, or utility functions — pair with Playwright (see `resources/testing-debugging.md`) for full end-to-end coverage.

**Setup:** `npm install -D vitest`, then add a `test` script and run `npx vitest`.

**Cost:** Free, open source.

**Last checked:** 2026-12-04 — actively maintained, current major version is 5.x, widely cited as the default choice for new Vite-based projects.

**Recommendation:** Recommended — for a Vite-based frontend, the lowest-friction unit-test setup available.

**Verification:** Verified through documentation.
