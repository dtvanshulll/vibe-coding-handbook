# Architecture & Folder Structures

## Can't the agent just figure out where files go?

It will *figure something out* — that's not the same as figuring out something good.

Architecture is how you organize code into folders and layers, and which rules govern what's allowed to depend on what. The architecture is the rules; the folder structure is just where the proof of those rules lives on disk.

## Why do we need it?

An agent generating code has to put new files somewhere. Without a structure, it guesses, and every guess is a little different — a service here, a duplicate helper there. A clear structure gives the agent (and you) a consistent answer to "where does this go," so the codebase stays navigable as it grows instead of turning into one folder with forty files in it and a `utils2.js`.

## When do we create it?

Right after the PRD, before the first line of real feature code. Revisit it when a module keeps fighting the structure — that's usually a sign the structure no longer matches how the project actually grew, not a sign you chose wrong at the start.

## What should it contain?

A chosen pattern — common ones include Layered, Clean Architecture, Feature-Based, Domain-Driven Design, MVC, MVVM, Modular Monolith, Microservices, and Monolithic — and a folder tree that reflects it. Two examples inline below; trees for Layered, Clean Architecture, Feature-Based, MVC, and Modular Monolith, plus stack-specific examples for React/Next.js, Node.js, and Python, are in [`../../examples/example-folder-trees.md`](../../../examples/example-folder-trees.md).

**Feature-Based** (good fit for products with many independent features worked on in parallel):

```
src/
├── users/
│   ├── users.controller.js
│   ├── users.service.js
│   └── users.repository.js
├── orders/
│   ├── orders.controller.js
│   ├── orders.service.js
│   └── orders.repository.js
└── shared/
```

**Clean Architecture** (good fit when infrastructure — database, framework, API — is expected to change without touching business rules):

```
src/
├── domain/             # entities, business rules — no framework code
├── application/        # use cases
├── infrastructure/     # DB, external APIs, framework code
└── interfaces/         # controllers, CLI, web handlers
```

No pattern here is the default choice. Which one fits depends on team size, how many features ship in parallel, how long the project needs to live, and whether the framework you're using already has an opinion (Rails and Laravel expect MVC; fighting that costs more than it saves).

| If you are... | Pick... | Not... |
| --- | --- | --- |
| One person, one weekend | Layered, or one flat `src/` | Microservices — *you are not Netflix* |
| Several features shipping in parallel | Feature-Based | A single god-folder nobody can review alone |
| Expecting the database or framework to change later | Clean Architecture | Anything that lets infrastructure leak into business rules |

*"Everyone's using it" isn't a requirement — your team size, lifespan, and framework are.*

## How can AI help?

Have the agent propose a structure from your requirements, then check its reasoning against your actual constraints — team size, expected lifespan, how many features will be built at once.

- "Given this PRD: [paste it], suggest a folder structure. Tell me which pattern it's based on and why, not just the tree."
- "I have one developer and expect to add 3-4 features over the next few months. Is Feature-Based overkill here, or does Layered actually fit better?"
- "Here's my current folder structure: [paste it]. Where does it violate its own pattern — anything reaching across layers it shouldn't?"

## Which tools/skills/resources help?

See [`resources/architecture-folder-structures.md`](../../../resources/architecture-folder-structures.md) for the current list — references on the major patterns and starter templates for common stacks. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

Picking a pattern because it sounds impressive (microservices for a project with one user) instead of because it fits the team and the problem. Mixing two patterns halfway through without deciding to — half the codebase in layers, half in features, with no rule for which new code goes where. Over-abstracting a small project with interfaces and dependency injection it will never need. Letting the agent invent a new top-level folder every time it's unsure where something goes, instead of asking it to follow the existing structure.

> Your agent will follow the structure you give it *exactly* — including the parts you didn't mean to establish as a pattern.

## Recommended approach

Match the pattern to the project, not the other way around. A single-user tool or a prototype: keep it simple, Layered or even one flat `src/` folder is fine. A product with several features and more than one contributor: Feature-Based scales better because features can be worked on, reviewed, and deleted independently. A long-lived system where the database or framework might change: Clean Architecture's inward-pointing dependencies pay for themselves later, at the cost of more boilerplate now. Whatever you pick, write the one-paragraph rule down ("domain code never imports from infrastructure") so the agent has something explicit to follow, not just a tree to copy.

## What's next?

Once the structure is decided, move to [UI/UX design systems](../../ui-ux-frontend/04-ui-ux-design-systems/README.md) (coming soon) — the visual and interaction conventions that sit on top of whatever architecture you've chosen. Until that topic is written, revisit the [example folder trees](../../../examples/example-folder-trees.md) and [architecture resources](../../../resources/architecture-folder-structures.md) once you've picked a pattern.
