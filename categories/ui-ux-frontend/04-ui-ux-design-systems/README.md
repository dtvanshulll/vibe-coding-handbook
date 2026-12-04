# UI/UX Design & Design Systems

## Why does my agent-built app look like five apps stitched together?

Because you never told it which app to look like.

A design system is the rules that keep an app looking and feeling like one product: a fixed set of colors, type sizes, spacing values, and reusable components, written down somewhere an agent can read them.

## Why do we need it?

Without one, every screen an agent builds picks its own shade of blue and its own button style. You end up with ten versions of the same component and no name for any of them — *a design system of one, several times over.* A written design system gives the agent a single source to match instead of guessing from the last file it saw.

## When do we create it?

Once the product has more than two or three screens, or once you're handing UI work to an agent across multiple sessions. A single landing page doesn't need one — pick a look and build it. Start one as soon as a second screen needs to match the first.

## What should it contain?

A short `design.md`: your color palette (with hex values, not just names), your type scale, your spacing unit, and a list of the components you've already built with a one-line note on what each one is for. Keep it to what you've actually decided — don't pre-write rules for components that don't exist yet.

## How can AI help?

Have the agent extract rules from what's already built instead of inventing new ones from scratch.

- "Look at these three components I already have: [paste them]. Write a design.md that describes the colors, spacing, and type choices they actually use — don't add anything I haven't already built."
- "I'm about to build a new settings page. Here's my design.md: [paste it]. Tell me which existing components I should reuse instead of writing new ones."
- "Review this component against my design.md and flag every value — a color, a font size, a spacing number — that doesn't match what's already defined."

## Which tools/skills/resources help?

See [`resources/ui-ux-design-systems.md`](../../../resources/ui-ux-design-systems.md) for the current list — a component library you can copy into your own codebase, and the CSS framework most of those components are built on. Check that file for setup and cost details before using any of them.

See [Example Design Tokens](../../../examples/example-design-tokens.md) for a real, small token set to hand an agent instead of letting it invent colors on the fly.

## What mistakes should we avoid?

Writing a 50-section design system before you've built anything, then ignoring it once real screens force compromises. Letting every new component invent its own spacing value because writing it down felt like overhead. Treating the design system as decoration instead of as the thing that keeps an agent from re-inventing a button every time you ask for one.

> A design system nobody follows is just a Figma file with extra steps.

## Recommended approach

Build your first two or three real screens first, then write `design.md` from what they actually have in common — colors, spacing, type. Update it each time you add a genuinely new pattern, not each time you build a new page. Keep it short enough that you'd actually paste the whole thing into a prompt.

## What's next?

Once you have a design system an agent can follow, move on to [agent configuration](../../ai-agents-automation/05-agent-configuration/README.md) — the files that tell the agent how to work in this specific project, design system included.
