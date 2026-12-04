# Resources: UI/UX Design & Design Systems

## shadcn/ui

[https://ui.shadcn.com](https://ui.shadcn.com)

A set of UI components (buttons, dialogs, forms, tables, and more) you copy directly into your own codebase instead of installing as a package.

**Why useful:** You own the code, so an agent can read and modify the actual component source instead of treating it as a black box.

**When to use:** Starting a new React/Next.js project's UI layer, or replacing ad-hoc components with a consistent set.

**Setup:** `npx shadcn@latest init`, then `npx shadcn@latest add <component>` per component.

**Cost:** Free, open source.

**Last checked:** 2026-12-04.

## Tailwind CSS

[https://tailwindcss.com](https://tailwindcss.com)

A utility-class CSS framework. Most component libraries, including shadcn/ui, are built on it.

**Why useful:** Gives you a fixed, documented set of spacing/color/type utilities instead of hand-rolled CSS values that drift between components.

**When to use:** From the start of a new frontend project, before you've written much CSS by hand.

**Setup:** `npm install tailwindcss` plus the official Vite/Next.js integration steps on the docs site.

**Cost:** Free, open source.

**Last checked:** 2026-12-04.
