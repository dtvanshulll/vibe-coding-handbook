# Code Quality & Best Practices

## What is it?

Keeping code readable and maintainable as an agent writes more of it — clear naming, no dead code, no copy-pasted logic, nothing built that nobody asked for.

## Why does my "working" code still need a review?

An agent doesn't get tired or bored, so it will happily add a config option nobody needs, a fallback for an error that can't happen, or a comment that just restates the line below it. *It is the most productive teammate you've ever had, and also the one most likely to build a staircase to nowhere because it looked structurally sound.* None of that shows up as a bug today. It shows up three months later as a codebase nobody wants to touch.

## When do we create it?

Continuously — every piece of agent-written code gets a read-through before it's trusted, not just when something breaks.

## What should it contain?

Names that say what something does, not vague abbreviations. No speculative code for cases that don't exist yet. No commented-out code left "just in case." Comments that explain why, not what the code already says.

## How can AI help?

- "Read this file like you're reviewing someone else's pull request. What would you flag?"
- "Did you add anything here I didn't ask for — a config option, a fallback, a flag? List it, and tell me why you added it."
- "Explain this function back to me in one sentence. If the sentence needs 'and,' it's probably doing two things."

## Which tools/skills/resources help?

See [`resources/code-quality.md`](../../../resources/code-quality.md) — a code smells catalog, Google's code review guide, and OWASP's code review guide.

## What mistakes should we avoid?

> "It runs" and "it's good" are different sentences. Only one of them should get you to merge.

Treating the agent's first draft as finished because it runs. Letting "it works" substitute for "a person could maintain this." Approving a large diff without actually reading it, because reviewing agent output feels less necessary than reviewing a person's.

## Recommended approach

Review agent-written code the same way you'd review a coworker's pull request — not more leniently because a person didn't type it, and not more harshly either. Ask the agent to list what it built beyond what you asked for; it's often honest about this when asked directly, even though it won't volunteer it unprompted.

## What's next?

Once code quality has a routine, move to [Testing & Debugging](../12-testing-debugging/README.md) to catch what review alone misses.
