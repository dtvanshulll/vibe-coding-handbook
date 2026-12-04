# Organize your project

*Your folder called `new-final-2` is not a system.*<br>
*Let's get you one before the AI makes `new-final-3`.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

Architecture is how you organize code into folders and layers, and which rules govern what's allowed to depend on what. The architecture is the rules; the folder structure is just where the proof of those rules lives on disk.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

An agent generating code has to put new files somewhere. Without a structure, it guesses, and every guess is a little different — a service here, a duplicate helper there. A clear structure gives the agent (and you) a consistent answer to "where does this go," so the codebase stays navigable as it grows instead of turning into one folder with forty files in it and a `utils2.js`.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Right after the PRD, before the first line of real feature code. Revisit it when a module keeps fighting the structure — that's usually a sign the structure no longer matches how the project actually grew, not a sign you chose wrong at the start.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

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

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Have the agent propose a structure from your requirements, then check its reasoning against your actual constraints — team size, expected lifespan, how many features will be built at once.

```text
Given this PRD: [paste it], suggest a folder structure. Tell me which pattern it's based on and why, not just the tree.
```

```text
I have one developer and expect to add 3-4 features over the next few months. Is Feature-Based overkill here, or does Layered actually fit better?
```

```text
Here's my current folder structure: [paste it]. Where does it violate its own pattern — anything reaching across layers it shouldn't?
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| See how a tidy web app is laid out | [bulletproof-react](https://github.com/alan2207/bulletproof-react) (MIT) | [awesome-software-architecture](https://github.com/mehdihadeli/awesome-software-architecture) (CC0-1.0) |
| Learn how bigger systems fit together | [system-design-primer](https://github.com/donnemartin/system-design-primer) (check license) | [awesome-software-architecture](https://github.com/mehdihadeli/awesome-software-architecture) (CC0-1.0) |
| Draw your structure | [mermaid](https://github.com/mermaid-js/mermaid) (MIT) | [excalidraw](https://github.com/excalidraw/excalidraw) (MIT) |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/architecture-folder-structures.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*The cloud giants have opinions about structure. Some of them are even free of sales pitches.*

- [Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/): common ways to arrange an app.
- [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/): Amazon's questions for checking a design.
- [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework): Google's version of the same idea.
- [architecture-decision-record/architecture-decision-record](https://github.com/architecture-decision-record/architecture-decision-record) (check license): examples of writing down why you chose something.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: structure check</h3></summary>

- [ ] I can say where a new file goes
- [ ] Each folder has one clear job
- [ ] Big choices are written down with the reason
- [ ] The AI has been told the layout
- [ ] I didn't build for a million users I don't have

</details>

<details>
<summary><h3>How do I split my project into pieces?</h3></summary>

*"Build the whole thing" is not a task. It's a wish.*

1. **List the features** in everyday words: sign up, add a note, share a note.
2. **Give each feature its own folder,** so changing one doesn't disturb the others.
3. **Cut each feature into small tasks** you can finish and check in one sitting.
4. **Build one feature from screen to saved data** before starting the next.
5. **Say what each task may and must not change.**

Ready to fill in: [task list](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-docs/templates/tasks.md) and [folder layout](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-docs/templates/design.md).

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

Picking a pattern because it sounds impressive (microservices for a project with one user) instead of because it fits the team and the problem. Mixing two patterns halfway through without deciding to — half the codebase in layers, half in features, with no rule for which new code goes where. Over-abstracting a small project with interfaces and dependency injection it will never need. Letting the agent invent a new top-level folder every time it's unsure where something goes, instead of asking it to follow the existing structure.

> Your agent will follow the structure you give it *exactly* — including the parts you didn't mean to establish as a pattern.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Match the pattern to the project, not the other way around. A single-user tool or a prototype: keep it simple, Layered or even one flat `src/` folder is fine. A product with several features and more than one contributor: Feature-Based scales better because features can be worked on, reviewed, and deleted independently. A long-lived system where the database or framework might change: Clean Architecture's inward-pointing dependencies pay for themselves later, at the cost of more boilerplate now. Whatever you pick, write the one-paragraph rule down ("domain code never imports from infrastructure") so the agent has something explicit to follow, not just a tree to copy.

</details>

---

**Next:** Once the structure is decided, move to [UI/UX design systems](../../ui-ux-frontend/04-ui-ux-design-systems/README.md) (coming soon) — the visual and interaction conventions that sit on top of whatever architecture you've chosen. Until that topic is written, revisit the [example folder trees](../../../examples/example-folder-trees.md) and [architecture resources](../../../resources/architecture-folder-structures.md) once you've picked a pattern.
