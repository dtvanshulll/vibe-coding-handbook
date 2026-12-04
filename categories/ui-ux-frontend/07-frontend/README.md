# Frontend Development

## Isn't this just the easy part?

*It's the fastest part to build. That's exactly the problem.*

The frontend is the part of the app a user actually sees and clicks: components, layout, state, and the styling that ties them together. An agent can generate a working screen in minutes — and will happily generate ten screens in ten slightly different styles if you let it.

## Why do we need it?

Without a design system (topic 04) and clear conventions, that "ten screens, ten styles" problem gets worse the longer you work. Frontend is also where small decisions compound fastest — a loose state-management choice on screen one becomes a mess by screen ten.

## When do we create it?

Once the design system (topic 04) and architecture (topic 03) are settled enough to build against. Building frontend before either exists means redoing components once real conventions show up.

## What should it contain?

A clear split between components that hold state and ones that don't, a single approach to styling (not three competing ones), and a folder structure that matches whatever pattern topic 03 settled on for this project. Decide once, early, how data gets from the server to the screen — don't let each feature invent its own approach.

## How can AI help?

Let the agent build components fast, but hold the state and structure decisions yourself — those are the ones that get expensive to change later.

- "Build a [specific component] that matches the patterns in [existing component file]: same state approach, same styling method, same prop conventions."
- "Here are three components I've built so far: [paste them]. Do they handle loading and error states consistently? Flag any that don't."
- "I'm about to add [feature]. Given my existing folder structure, where should the new files go, and what should I name them?"

## Which tools/skills/resources help?

See [`resources/frontend.md`](../../../resources/frontend.md) for the current list — the same component library and CSS framework from topic 04, plus a folder-structure reference specific to larger React apps. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

Letting the agent pick a new state-management approach on every feature because it's faster than checking what you already use. Building the UI before the data shape is settled, then rewriting components when the real API response doesn't match what you guessed.

> Accepting a component that "looks right" without checking it handles loading, empty, and error states. It almost never does on the first pass — *it looked right because you weren't looking at the right thing.*

## Recommended approach

Settle your styling approach and state approach once, write them into your agent config (topic 05) so they don't drift, and point the agent at an existing component whenever you want a new one to match. Review generated components for the states that are easy to forget — empty, loading, error — before merging, not after a bug report.

## What's next?

Next up: [backend development](../../backend-data/08-backend/README.md) — the server side the frontend actually talks to.
