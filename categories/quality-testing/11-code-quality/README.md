# Keep your code clean

*It works, so why look inside?*<br>
*Because future you has to, and future you holds grudges.*

[← Back to home](../../../README.md) · [Audits you can run](../../../resources/guides/audits.md)

<details>
<summary><h3>What is this about?</h3></summary>

Keeping code readable and maintainable as an agent writes more of it — clear naming, no dead code, no copy-pasted logic, nothing built that nobody asked for.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

An agent doesn't get tired or bored, so it will happily add a config option nobody needs, a fallback for an error that can't happen, or a comment that just restates the line below it. *It is the most productive teammate you've ever had, and also the one most likely to build a staircase to nowhere because it looked structurally sound.* None of that shows up as a bug today. It shows up three months later as a codebase nobody wants to touch.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Continuously — every piece of agent-written code gets a read-through before it's trusted, not just when something breaks.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

Names that say what something does, not vague abbreviations. No speculative code for cases that don't exist yet. No commented-out code left "just in case." Comments that explain why, not what the code already says.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

```text
Read this file like you're reviewing someone else's pull request. What would you flag?
```

```text
Did you add anything here I didn't ask for — a config option, a fallback, a flag? List it, and tell me why you added it.
```

```text
Explain this function back to me in one sentence. If the sentence needs 'and,' it's probably doing two things.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Catch mistakes automatically | [eslint](https://github.com/eslint/eslint) (MIT) | [biome](https://github.com/biomejs/biome) (Apache-2.0) |
| Tidy the formatting | [prettier](https://github.com/prettier/prettier) (MIT) | [biome](https://github.com/biomejs/biome) (Apache-2.0) |
| Check Python code | [ruff](https://github.com/astral-sh/ruff) (MIT) | - |
| Get a bigger health report | [sonarqube](https://github.com/SonarSource/sonarqube) (LGPL-3.0) | [semgrep](https://github.com/semgrep/semgrep) (LGPL-2.1) |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/code-quality.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Style guides: where grown companies settle arguments about commas.*

- [Google Style Guides](https://google.github.io/styleguide/): how Google writes many programming languages.
- [Google code review guide](https://google.github.io/eng-practices/): how Google checks code before accepting it.
- [airbnb/javascript](https://github.com/airbnb/javascript) (MIT): Airbnb's JavaScript rules.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: code check</h3></summary>

- [ ] I can explain what each new file does
- [ ] Names say what things are
- [ ] Unused code is deleted
- [ ] The automatic code checker passes
- [ ] I read the changes before accepting them

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

> "It runs" and "it's good" are different sentences. Only one of them should get you to merge.

Treating the agent's first draft as finished because it runs. Letting "it works" substitute for "a person could maintain this." Approving a large diff without actually reading it, because reviewing agent output feels less necessary than reviewing a person's.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Review agent-written code the same way you'd review a coworker's pull request — not more leniently because a person didn't type it, and not more harshly either. Ask the agent to list what it built beyond what you asked for; it's often honest about this when asked directly, even though it won't volunteer it unprompted.

</details>

---

**Next:** Once code quality has a routine, move to [Testing & Debugging](../12-testing-debugging/README.md) to catch what review alone misses.
