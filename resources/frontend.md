# Resources: Frontend Development

## shadcn/ui

[https://ui.shadcn.com](https://ui.shadcn.com)

The same component library referenced in topic 04 — components you copy into your own codebase rather than install as an opaque package.

**Why useful:** An agent can read and modify the actual component source directly, instead of working around a library it can't see inside.

**When to use:** Building out real screens once your design system (topic 04) is settled.

**Setup:** `npx shadcn@latest init`, then `npx shadcn@latest add <component>`.

**Cost:** Free, open source.

**Last checked:** 2026-12-04.

## Tailwind CSS

[https://tailwindcss.com](https://tailwindcss.com)

The utility-class CSS framework most shadcn/ui components are built on.

**Why useful:** One consistent set of spacing/color/type utilities instead of hand-written CSS values that drift between components.

**When to use:** From the start of the frontend build, before CSS conventions have had a chance to drift.

**Setup:** `npm install tailwindcss` plus the framework-specific integration steps on the docs site.

**Cost:** Free, open source.

**Last checked:** 2026-12-04.
