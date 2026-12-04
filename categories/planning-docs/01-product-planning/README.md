# Product Planning

## Do I really need to plan before I start prompting?

Yes. *Unless your development strategy is "vibe it into existence and see what happens."*

Product planning is the thinking you do before you open an editor or ask an agent to build anything. It means naming the problem, checking who else has solved it, and deciding how much you need to write down before coding starts.

## Why do we need it?

An agent will happily build the wrong thing, *fast* — confidently, too. Planning first catches a bad idea or a redundant one before you've burned a day of agent sessions on it. It also gives the agent something concrete to work from instead of guessing at your intent.

> **The catch:** an agent can't tell the difference between "a great idea" and "a confidently-worded bad idea." That part's still on you.

## When do we create it?

At the very start, before you pick a framework, a database, or even a project name. Redo it any time the idea changes shape enough that your original problem statement no longer fits.

## What should it contain?

A one- or two-sentence problem statement, a short list of who has this problem, and a quick look at 2-4 existing products or tools that already address it. Note how your idea is different, or admit it isn't yet. If the project is small and just for you, this can live in your head or a scratch file — write a PRD only once the problem and audience are clear enough to be worth pinning down.

## How can AI help?

Use the agent to do the boring research legwork, then push back on the results yourself — don't take its first answer as settled.

- "List 3 products that already solve [problem]. For each, one sentence on what they do and one sentence on why someone would still want something different. Write it like you're explaining it to a friend, not a market report."
- "I want to build [idea] for [who]. Ask me 5 questions that would make you doubt this is worth building, one at a time."
- "Here's my one-paragraph pitch: [paste it]. Rewrite it in plain language, cut anything that sounds like marketing copy, and tell me what's still vague."

## Which tools/skills/resources help?

See [`resources/product-planning.md`](../../../resources/product-planning.md) for the current list — a lean canvas tool for sketching the business side, a customer-interview method, and a competitor-research method. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

Skipping straight to tech choices because a stack feels familiar. Researching competitors for a week when a day would do. Writing a full PRD for a weekend project that doesn't need one. Treating your own assumptions about users as facts you already checked — *they aren't, until someone besides you says so.*

## Recommended approach

Write the problem statement first, by hand, in one or two sentences. Then spend no more than an hour having the agent help you find and summarize 2-4 competing products. If the problem and audience still feel solid after that, decide whether this needs a PRD (most things with more than one future user do) or you can go straight to an architecture sketch (see [Architecture & Folder Structures](../../architecture/03-architecture-folder-structures/README.md)) for something you're the only user of.

## What's next?

If the project needs a written spec, write a [PRD](../02-prd-requirements/README.md) — plain language, one page, covering the problem, who it's for, and what "done" looks like. From there, move on to [architecture](../../architecture/03-architecture-folder-structures/README.md): how the code will actually be organized.
