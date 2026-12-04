# Production Launch & Maintenance

## What is it?

Everything that happens after you ship: watching for things breaking, fixing what breaks, and deciding what to build next based on how people actually use the thing.

## Isn't shipping the finish line?

*It's the starting gun.* An agent-built app doesn't stop needing attention once it's live. Bugs show up under real traffic that never showed up in testing. Users ask for things the PRD never covered. Without a plan for this, "launched" quietly turns into "abandoned."

## When do we create it?

Before you launch, not after. Decide how you'll find out something's broken (monitoring), where bug reports go, and how often you'll actually look at either, before the first real user shows up.

## What should it contain?

A monitoring setup that tells you about errors and downtime without you having to check manually. A place for bug reports that isn't "random DMs." A short note on which parts of the original PRD you're still holding yourself to, and which ones real usage has already proven wrong.

## How can AI help?

Use the agent to triage and summarize, not to decide what matters — that's still your call.

- "Here's an error log from the last week: [paste it]. Group these by root cause, not by error message, and tell me which group is hitting the most users."
- "A user reported this bug: [paste report]. Write 3 questions I should ask them to reproduce it, and guess which part of the codebase is most likely responsible."
- "It's been a month since launch. Based on this list of user feedback [paste it], which 3 items in my original PRD's scope turned out to not matter, and what's missing that I didn't plan for?"

## Which tools/skills/resources help?

See [`resources/launch-maintenance.md`](../../../resources/launch-maintenance.md) for the current list — an error-monitoring tool, an uptime checker, and a changelog format for tracking what shipped when.

## What mistakes should we avoid?

> Launching with no error monitoring means your bug tracker is Twitter.

Finding out about bugs from angry users instead of a dashboard. Treating the original PRD as unchangeable once real usage contradicts it. Fixing every bug report the moment it arrives instead of batching and prioritizing. Going quiet on a public project instead of saying "still maintained, just slow right now."

## Recommended approach

Set up basic error and uptime monitoring before launch, not after the first incident. Keep a simple changelog so you (and anyone else) can see what changed and when. Revisit the PRD a few weeks after launch — not to follow it exactly, but to see which parts turned out right.

## What's next?

That's the last stage of the core build cycle. For more tools and repos worth knowing about across the whole process, see [Curated GitHub Repositories & Resources](../../curated-resources/17-curated-resources/README.md).
