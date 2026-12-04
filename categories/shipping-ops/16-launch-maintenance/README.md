# Keep it alive after launch

*Congratulations, you launched.*<br>
*Now it can break while you sleep.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

Everything that happens after you ship: watching for things breaking, fixing what breaks, and deciding what to build next based on how people actually use the thing.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

*It's the starting gun.* An agent-built app doesn't stop needing attention once it's live. Bugs show up under real traffic that never showed up in testing. Users ask for things the PRD never covered. Without a plan for this, "launched" quietly turns into "abandoned."

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Before you launch, not after. Decide how you'll find out something's broken (monitoring), where bug reports go, and how often you'll actually look at either, before the first real user shows up.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

A monitoring setup that tells you about errors and downtime without you having to check manually. A place for bug reports that isn't "random DMs." A short note on which parts of the original PRD you're still holding yourself to, and which ones real usage has already proven wrong.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Use the agent to triage and summarize, not to decide what matters — that's still your call.

```text
Here's an error log from the last week: [paste it]. Group these by root cause, not by error message, and tell me which group is hitting the most users.
```

```text
A user reported this bug: [paste report]. Write 3 questions I should ask them to reproduce it, and guess which part of the codebase is most likely responsible.
```

```text
It's been a month since launch. Based on this list of user feedback [paste it], which 3 items in my original PRD's scope turned out to not matter, and what's missing that I didn't plan for?
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Get told when your site goes down | [uptime-kuma](https://github.com/louislam/uptime-kuma) (MIT) | - |
| Get told when your app crashes | [sentry](https://github.com/getsentry/sentry) (check license) | - |
| See what visitors do | [umami](https://github.com/umami-software/umami) (MIT) | [analytics](https://github.com/plausible/analytics) (AGPL-3.0) |
| Keep a readable list of changes | [keep-a-changelog](https://github.com/olivierlacan/keep-a-changelog) (MIT) | - |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/launch-maintenance.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Advice from people whose phones ring at 3 a.m.*

- [Google SRE books](https://sre.google/books/): how Google keeps services running.
- [PagerDuty incident response guide](https://response.pagerduty.com): what to do when things break.
- [dastergon/awesome-sre](https://github.com/dastergon/awesome-sre) (CC0-1.0): a big list about keeping systems alive.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: after-launch check</h3></summary>

- [ ] I get told when the site is down
- [ ] I can see error reports
- [ ] I know how to undo a bad update
- [ ] Users have a way to contact me
- [ ] I update add-on packages regularly

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

> Launching with no error monitoring means your bug tracker is Twitter.

Finding out about bugs from angry users instead of a dashboard. Treating the original PRD as unchangeable once real usage contradicts it. Fixing every bug report the moment it arrives instead of batching and prioritizing. Going quiet on a public project instead of saying "still maintained, just slow right now."

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Set up basic error and uptime monitoring before launch, not after the first incident. Keep a simple changelog so you (and anyone else) can see what changed and when. Revisit the PRD a few weeks after launch — not to follow it exactly, but to see which parts turned out right.

</details>

---

**Next:** That's the last stage of the core build cycle. For more tools and repos worth knowing about across the whole process, see [Curated GitHub Repositories & Resources](../../curated-resources/17-curated-resources/README.md).
