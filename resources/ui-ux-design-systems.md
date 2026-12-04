# Resources: UI/UX Design & Design Systems

## shadcn/ui

[https://ui.shadcn.com](https://ui.shadcn.com)

A set of UI components (buttons, dialogs, forms, tables, and more) you copy directly into your own codebase instead of installing as a package.

**Why useful:** You own the code, so an agent can read and modify the actual component source instead of treating it as a black box.

**When to use:** Starting a new React/Next.js project's UI layer, or replacing ad-hoc components with a consistent set.

**Setup:** `npx shadcn@latest init`, then `npx shadcn@latest add <component>` per component.

**Cost:** Free, open source.

**Last checked:** 2026-12-04.

**Recommendation:** Recommended — the default starting point for an agent-editable React component layer.

**Verification:** Verified through documentation.

## Radix UI

[https://radix-ui.com/primitives](https://radix-ui.com/primitives)

The unstyled, accessible component primitives (dialogs, dropdowns, popovers, tooltips) that shadcn/ui's components are actually built on top of.

**Why useful:** When a shadcn/ui component doesn't do quite what you need, the underlying Radix primitive is where the real behavior (focus trapping, keyboard navigation, ARIA attributes) lives. Knowing it exists saves you from reinventing accessible interaction patterns.

**When to use:** Customizing a shadcn/ui component past what its props allow, or building a custom interactive component from scratch instead of plain HTML.

**Setup:** `npm install @radix-ui/react-<primitive>` per primitive, or the combined `radix-ui` package.

**Cost:** Free, open source (MIT).

**Last checked:** 2026-12-04 — site and GitHub repo both load; maintained by WorkOS.

**Recommendation:** Recommended — the accessibility layer underneath a tool this topic already recommends.

**Verification:** Verified through documentation.

## Coolors

[https://coolors.co](https://coolors.co)

A browser-based color palette generator — hit the spacebar for a new palette, lock colors you like, or extract a palette from an uploaded image.

**Why useful:** Gives you a fast, structured way to land on a color palette instead of guessing hex values one at a time.

**When to use:** Picking a starting palette for a new project, or when an existing one feels arbitrary.

**Setup:** No install — use directly in the browser, or the mobile app.

**Cost:** Free tier (palettes capped at 5 colors, 10 saved palettes); Pro is $3/month and removes the cap.

**Last checked:** 2026-12-04 — site loads; free-tier limits confirmed via recent reviews, not independently tested against the live account flow.

**Recommendation:** Worth exploring — fine for quick exploration; the free tier's 5-color cap may feel tight for a full design system.

**Verification:** Verified through documentation.

## WebAIM Contrast Checker

[https://webaim.org/resources/contrastchecker](https://webaim.org/resources/contrastchecker/)

A free tool that checks the contrast ratio between a foreground and background color against WCAG AA/AAA thresholds, with sliders to adjust a failing color until it passes.

**Why useful:** Color choices that look fine to a designer can fail accessibility contrast requirements. This catches that before it ships, with a pass/fail answer instead of a guess.

**When to use:** After picking a palette (e.g. with Coolors), before locking in text/background color pairs in a design system.

**Setup:** No install — enter hex values or use the color picker directly on the page.

**Cost:** Free.

**Last checked:** 2026-12-04 — site loads, confirmed hex/picker input and WCAG threshold checking.

**Recommendation:** Recommended — free, fast, and the standard tool for this specific check.

**Verification:** Verified through documentation.

## Tailwind CSS

[https://tailwindcss.com](https://tailwindcss.com)

A utility-class CSS framework. Most component libraries, including shadcn/ui, are built on it.

**Why useful:** Gives you a fixed, documented set of spacing/color/type utilities instead of hand-rolled CSS values that drift between components.

**When to use:** From the start of a new frontend project, before you've written much CSS by hand.

**Setup:** `npm install tailwindcss` plus the official Vite/Next.js integration steps on the docs site.

**Cost:** Free, open source.

**Last checked:** 2026-12-04.

**Recommendation:** Recommended — the de facto standard utility CSS framework; most component libraries assume it.

**Verification:** Verified through documentation.
