# Explain what you want, properly

*The AI is not a mind reader.*<br>
*It just types with the confidence of one.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

A PRD (product requirements document) is a short written answer to three questions: what problem you're solving, who has it, and what "done" looks like. It turns the idea from topic 01 into something specific enough that someone — you, an agent, a teammate — can build from it without guessing.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

An agent follows whatever is in front of it. If that's a vague prompt, it'll fill the gaps with its own assumptions, and they won't match yours. A PRD forces the gaps closed before any code gets written, so you're debugging requirements on paper instead of debugging a wrong feature *after* it's built — on paper, a bad requirement just gets crossed out; in code, it gets a Jira ticket.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

After product planning (topic 01) confirms the problem is real and worth solving, before you write any architecture or design docs. Skip it for something with one user and no real requirements beyond "it works for me" — a solo prototype you're building just for yourself doesn't need one, even if an agent writes the code. Write one once a second person — a collaborator, an agent you're delegating to across multiple sessions, a future version of you — needs to know what you meant.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

Seven things: the problem, the goals, the non-goals, who the users are, the concrete requirements, how you'll measure success, and what's explicitly out of scope for this version. See [`../../templates/prd-template.md`](../../../templates/prd-template.md) for the blank skeleton and [`../../examples/example-prd.md`](../../../examples/example-prd.md) for a filled-out example (a one-habit tracker app) showing what "concrete" actually looks like in each section.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Have the agent draft from your rough notes, then interrogate its draft instead of trusting it. The agent is good at turning a paragraph into structured sections and bad at knowing which requirements actually matter.

```text
Here's my rough idea: [paste notes]. Draft a PRD using this template: [paste template]. Flag anything you had to guess instead of filling in from what I gave you.
```

```text
Look at my Requirements section. Which of these are things the product must do, and which are actually implementation details I accidentally wrote as requirements?
```

```text
I don't have a success metric for this yet. Ask me questions until we land on one I can actually measure after launch.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Turn an idea into a spec the AI follows | [spec-kit](https://github.com/github/spec-kit) (MIT) | [OpenSpec](https://github.com/Fission-AI/OpenSpec) (MIT) |
| Break the spec into tasks | [claude-task-master](https://github.com/eyaltoledano/claude-task-master) (check license) | [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (check license) |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/prd-requirements.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Borrow their questions. Your own list is currently "make it good".*

- [GOV.UK: learning about users](https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs): how to find out what people need.
- [Atlassian: requirements guide](https://www.atlassian.com/agile/product-management/requirements): what to put in a requirements page.
- [github/spec-kit](https://github.com/github/spec-kit) (MIT): GitHub's tool for writing a plan the AI can follow.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: before you hand it to the ai</h3></summary>

- [ ] It says who the app is for
- [ ] It lists what the first version must do
- [ ] It lists what it will not do
- [ ] It says how I know it is finished
- [ ] A friend can read it and understand it

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

Writing requirements as solutions ("add a settings toggle for X") instead of needs ("users need to turn off X"). Padding the doc with sections nobody will reread, until it's long enough that nobody rereads it — *congratulations, you've reinvented the enterprise spec nobody opens.* Skipping the success metric because it's hard to pin down a number — that's exactly when you need one most. Writing a PRD once and never touching it again when the idea shifts underneath it.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Fill in the template one section at a time, in order — each one gets easier once the one before it is pinned down. Keep Requirements as a numbered list, not prose; if a line needs "and," it's probably two requirements. Write the success metric before you write the out-of-scope list — knowing what counts as done makes it obvious what to defer. Reread the whole thing once and cut anything that doesn't change what gets built.

</details>

---

**Next:** Once the PRD is solid, move to [architecture](../../architecture/03-architecture-folder-structures/README.md): deciding how the code will actually be organized to meet those requirements.
