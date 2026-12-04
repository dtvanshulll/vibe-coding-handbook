# PRD & Requirements

## Do I really need a PRD?

Yes. Unless your development strategy is *"I'll figure it out while breaking things."*

A PRD (product requirements document) is a short written answer to three questions: what problem you're solving, who has it, and what "done" looks like. It turns the idea from topic 01 into something specific enough that someone — you, an agent, a teammate — can build from it without guessing.

## Why do we need it?

An agent follows whatever is in front of it. If that's a vague prompt, it'll fill the gaps with its own assumptions, and they won't match yours. A PRD forces the gaps closed before any code gets written, so you're debugging requirements on paper instead of debugging a wrong feature *after* it's built — on paper, a bad requirement just gets crossed out; in code, it gets a Jira ticket.

## When do we create it?

After product planning (topic 01) confirms the problem is real and worth solving, before you write any architecture or design docs. Skip it for something with one user and no real requirements beyond "it works for me" — a solo prototype you're building just for yourself doesn't need one, even if an agent writes the code. Write one once a second person — a collaborator, an agent you're delegating to across multiple sessions, a future version of you — needs to know what you meant.

## What should it contain?

Seven things: the problem, the goals, the non-goals, who the users are, the concrete requirements, how you'll measure success, and what's explicitly out of scope for this version. See [`../../templates/prd-template.md`](../../../templates/prd-template.md) for the blank skeleton and [`../../examples/example-prd.md`](../../../examples/example-prd.md) for a filled-out example (a one-habit tracker app) showing what "concrete" actually looks like in each section.

## How can AI help?

Have the agent draft from your rough notes, then interrogate its draft instead of trusting it. The agent is good at turning a paragraph into structured sections and bad at knowing which requirements actually matter.

- "Here's my rough idea: [paste notes]. Draft a PRD using this template: [paste template]. Flag anything you had to guess instead of filling in from what I gave you."
- "Look at my Requirements section. Which of these are things the product must do, and which are actually implementation details I accidentally wrote as requirements?"
- "I don't have a success metric for this yet. Ask me questions until we land on one I can actually measure after launch."

## Which tools/skills/resources help?

See [`resources/prd-requirements.md`](../../../resources/prd-requirements.md) for the current list — a PRD-writing guide, a heavier Confluence template for team settings, an article on not confusing requirements with solutions, and an open-source toolkit (GitHub Spec Kit) for driving agent coding directly off a spec. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

Writing requirements as solutions ("add a settings toggle for X") instead of needs ("users need to turn off X"). Padding the doc with sections nobody will reread, until it's long enough that nobody rereads it — *congratulations, you've reinvented the enterprise spec nobody opens.* Skipping the success metric because it's hard to pin down a number — that's exactly when you need one most. Writing a PRD once and never touching it again when the idea shifts underneath it.

## Recommended approach

Fill in the template one section at a time, in order — each one gets easier once the one before it is pinned down. Keep Requirements as a numbered list, not prose; if a line needs "and," it's probably two requirements. Write the success metric before you write the out-of-scope list — knowing what counts as done makes it obvious what to defer. Reread the whole thing once and cut anything that doesn't change what gets built.

## What's next?

Once the PRD is solid, move to [architecture](../../architecture/03-architecture-folder-structures/README.md): deciding how the code will actually be organized to meet those requirements.
