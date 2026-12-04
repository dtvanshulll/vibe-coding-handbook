# From idea to launch: one checklist

*Tick the boxes. Yes, all of them. The one you skip is the one that bites.*

[← Back to home](../README.md)

**How to use it:** copy this file into your project. Go in order. Tick a box only when you can show the **proof**. "Stop if" means don't move on yet.

**Rather have commands?** [Install them](../starter-kit/README.md) and run `/vibe-start`.

**Using an AI?** Paste this:

```text
Go through this checklist with me, one stage at a time. Check my files for the proof yourself where you can. Never tick a box without proof. Tell me the next unticked box and how to finish it, in plain words.
```

Doesn't apply to your project? Write "skipped" and why, next to it.

<details>
<summary><h3>A. Before you start: is the idea worth it?</h3></summary>

*Falling in love with an idea is free. Building it isn't.*

- [ ] **A1** The problem fits in one or two sentences. *Proof:* `docs/goal.md` says it. [Help](../categories/planning-docs/01-product-planning/README.md)
- [ ] **A2** I know who has this problem. *Proof:* a real group of people is named, not "everyone". [Help](../categories/planning-docs/01-product-planning/README.md)
- [ ] **A3** I asked a few real people about it. *Proof:* their words are written down. [Help](../categories/planning-docs/01-product-planning/README.md)
- [ ] **A4** I looked at what already exists. *Proof:* two to four similar products are listed. [Help](../categories/planning-docs/01-product-planning/README.md)
- [ ] **A5** I know why someone would pick mine. *Proof:* one honest sentence, or "not sure yet". [Help](../categories/planning-docs/01-product-planning/README.md)
- [ ] **A6** I know what it may cost to run. *Proof:* hosting and paid services are listed. [Help](../categories/shipping-ops/13-deployment-devops/README.md)

> **Stop if** you can't say who it is for.

</details>

<details>
<summary><h3>B. Before any code: write it down</h3></summary>

*Ten minutes of writing beats three days of undoing.*

- [ ] **B1** The goal is written. *Proof:* `docs/goal.md` has no empty sections. [Help](../categories/planning-docs/02-prd-requirements/README.md)
- [ ] **B2** The first version has a short feature list. *Proof:* `docs/requirements.md` says how we know each one works. [Help](../categories/planning-docs/02-prd-requirements/README.md)
- [ ] **B3** There is a "not doing this" list. *Proof:* it has at least one item. [Help](../categories/planning-docs/02-prd-requirements/README.md)
- [ ] **B4** The tools and folders are chosen. *Proof:* `docs/stack.md` and `docs/design.md` say what and why. [Help](../categories/architecture/03-architecture-folder-structures/README.md)
- [ ] **B5** The work is split into small tasks. *Proof:* `docs/tasks.md` exists. [Help](../categories/architecture/03-architecture-folder-structures/README.md)
- [ ] **B6** The AI has a rules file. *Proof:* `CLAUDE.md` or `AGENTS.md` is in the project. [Help](../categories/ai-agents-automation/05-agent-configuration/README.md)
- [ ] **B7** Secret keys have a safe place. *Proof:* `.env` is ignored by Git before it is created. [Help](../categories/security/10-security-auth/README.md)
- [ ] **B8** Each kind of information has an owner. *Proof:* who may see and change it is written. [Help](../categories/backend-data/09-database-api/README.md)
- [ ] **B9** The look is decided. *Proof:* colors, fonts and spacing are in a design file. [Help](../categories/ui-ux-frontend/04-ui-ux-design-systems/README.md)

> **Stop if** the first version still sounds like five apps.

</details>

<details>
<summary><h3>C. While building: after every task</h3></summary>

*Per task. Not once at the end while crying.*

- [ ] **C1** The AI got one small task. *Proof:* it says what may and must not change. [Help](../categories/ai-agents-automation/05-agent-configuration/README.md)
- [ ] **C2** It explained its plan before a big change. *Proof:* I read the plan. [Help](../categories/ai-agents-automation/05-agent-configuration/README.md)
- [ ] **C3** I read what changed. *Proof:* no surprise files. [Help](../categories/quality-testing/11-code-quality/README.md)
- [ ] **C4** I ran it and saw it work. *Proof:* not just "it should work". [Help](../categories/quality-testing/12-testing-debugging/README.md)
- [ ] **C5** Tests pass. *Proof:* I saw the test output. [Help](../categories/quality-testing/12-testing-debugging/README.md)
- [ ] **C6** Wrong and empty input is handled. *Proof:* I tried both. [Help](../categories/quality-testing/12-testing-debugging/README.md)
- [ ] **C7** The work is saved. *Proof:* one commit with a clear message. [Help](../categories/quality-testing/11-code-quality/README.md)
- [ ] **C8** The notes are current. *Proof:* `docs/progress.md` is updated. [Help](../categories/ai-agents-automation/05-agent-configuration/README.md)

> **Stop if** a test fails. Fix it before starting the next task.

</details>

<details>
<summary><h3>D. Halfway: still on track?</h3></summary>

*A quick look up from the keyboard.*

- [ ] **D1** The app still matches the goal. *Proof:* compare with `docs/goal.md`. [Help](../categories/planning-docs/01-product-planning/README.md)
- [ ] **D2** New ideas went on a "later" list. *Proof:* not straight into the code. [Help](../categories/planning-docs/02-prd-requirements/README.md)
- [ ] **D3** Nothing does the same job twice. *Proof:* similar code was searched for. [Help](../categories/quality-testing/11-code-quality/README.md)
- [ ] **D4** The documents match the app. *Proof:* out-of-date lines are fixed or deleted. [Help](../categories/ai-agents-automation/05-agent-configuration/README.md)
- [ ] **D5** Someone else tried it. *Proof:* I watched without helping. [Help](../categories/ui-ux-frontend/07-frontend/README.md)

> **Stop if** you can't explain what a part of the code is for.

</details>

<details>
<summary><h3>E. Before you call it done</h3></summary>

*"Done" is a claim. Bring evidence.*

- [ ] **E1** Every first-version feature works. *Proof:* each one tried from start to end. [Help](../categories/quality-testing/12-testing-debugging/README.md)
- [ ] **E2** It works on a phone. *Proof:* tried on a small screen. [Help](../categories/ui-ux-frontend/07-frontend/README.md)
- [ ] **E3** It works with only a keyboard. *Proof:* tab through the main job. [Help](../categories/ui-ux-frontend/15-seo-accessibility/README.md)
- [ ] **E4** Loading, empty and error screens exist. *Proof:* each one seen. [Help](../categories/ui-ux-frontend/04-ui-ux-design-systems/README.md)
- [ ] **E5** People only reach their own data. *Proof:* tried with two test accounts. [Help](../categories/security/10-security-auth/README.md)
- [ ] **E6** No passwords or keys are in the code. *Proof:* a secret scanner or a search found none. [Help](../categories/security/10-security-auth/README.md)
- [ ] **E7** Login attempts are limited. *Proof:* many wrong tries get blocked. [Help](../categories/security/10-security-auth/README.md)
- [ ] **E8** Errors show simple messages. *Proof:* no code or file paths on screen. [Help](../categories/backend-data/08-backend/README.md)
- [ ] **E9** It is not painfully slow. *Proof:* measured, not guessed. [Help](../categories/shipping-ops/14-performance/README.md)
- [ ] **E10** An audit was run. *Proof:* `docs/audit.md` has no open "must fix". [Help](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-audit/SKILL.md)

> **Stop if** anyone can see another person's data. Nothing launches until that is fixed.

</details>

<details>
<summary><h3>F. Before and after launch</h3></summary>

*Launching is the start of the interesting problems.*

- [ ] **F1** I can go back to the previous version. *Proof:* I know the exact steps. [Help](../categories/shipping-ops/13-deployment-devops/README.md)
- [ ] **F2** I have a backup. *Proof:* I tried restoring it. [Help](../categories/backend-data/09-database-api/README.md)
- [ ] **F3** I get told when it breaks. *Proof:* a test alert arrived. [Help](../categories/shipping-ops/16-launch-maintenance/README.md)
- [ ] **F4** Spending alerts are set. *Proof:* on every paid service. [Help](../categories/shipping-ops/13-deployment-devops/README.md)
- [ ] **F5** Users can contact me. *Proof:* the link works. [Help](../categories/shipping-ops/16-launch-maintenance/README.md)
- [ ] **F6** I tried the live app myself. *Proof:* on the real address. [Help](../categories/shipping-ops/13-deployment-devops/README.md)

> **Stop if** you can't undo a bad release.

</details>

<details>
<summary><h3>What to do, and what not to do</h3></summary>

| Do | Don't |
|---|---|
| Give one clear task at a time | Ask for the whole app in one message |
| Say what "done" looks like | Say "make it better" and hope |
| Read the changes | Accept everything because it looks busy |
| Ask the AI to explain what you don't get | Pretend you understood |
| Save often | Make fifty changes with no way back |
| Write down decisions | Explain them again every morning |
| Test it yourself | Believe "it should work now" |
| Keep the first version small | Add payments, chat and dark mode on day one |

</details>

*The project documents named above are [ready to copy](project-docs/README.md). This checklist is the handbook's own advice, not an official standard.*
