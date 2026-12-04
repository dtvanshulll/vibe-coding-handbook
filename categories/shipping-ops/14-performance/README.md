# Performance & Optimization

## What is it?

Making the app respond quickly and not waste resources — fast page loads, fast queries, no memory or CPU wasted on things nobody needed done that often.

## Why does my app feel slow if nothing's "broken"?

Because *working* and *fast* are different claims. Agents default to the first correct-looking solution, not the fastest one: an unindexed query, a component re-rendering on every keystroke, an image shipped at full resolution. None of that breaks the app. All of it makes it feel slow, and slow apps lose users before anyone files a complaint.

## When do we create it?

Don't optimize before you've measured — a guess about what's slow is usually wrong. Measure once something is built and working, and again whenever users or you notice it feels slow. Don't spend a day optimizing a page that loads in 400ms; spend it on the one that takes four seconds.

## What should it contain?

A measurement first (a Lighthouse score, a query's actual run time, a profiler trace), then the specific thing that measurement points at — not a general "make it faster" pass. Note what you measured, what you changed, and the before/after number.

## How can AI help?

Use the agent to explain a slow trace and propose fixes, but make it show you the number before and after, not just claim improvement.

- "Here's a performance trace / slow query [paste it]. What's the single biggest thing slowing this down, and how would you confirm that before changing code?"
- "Review this component for re-renders that don't need to happen. Explain why each one you flag is unnecessary, don't just list suggestions."
- "I measured [X] before changing this code. After your change, tell me exactly how to re-measure the same thing so I can compare."

## Which tools/skills/resources help?

See [`resources/performance.md`](../../../resources/performance.md) for the current list — a browser profiling tool and the standard web performance metrics reference. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

> Optimizing before measuring is just guessing with extra steps.

Fixing something that was never slow. Micro-optimizing a function that runs once a day while a query that runs on every page load stays untouched. Trusting an agent's claim that something is "now faster" without re-measuring it the same way you measured before. Adding caching before you've found the actual bottleneck — caching hides a slow thing, it doesn't fix it.

## Recommended approach

Measure first, with a real tool (Lighthouse for pages, a profiler or query planner for backend code), before touching anything. Fix the single biggest bottleneck the measurement points at, then measure again the same way. Repeat only if it's still actually slow enough to matter — "good enough" is a legitimate stopping point.

## What's next?

A fast page that's unreadable or unfindable still fails users: see [SEO & Accessibility](../../ui-ux-frontend/15-seo-accessibility/README.md).
