# Speed up a slow app

*Your users love waiting.*<br>
*Said no analytics chart ever.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

Making the app respond quickly and not waste resources — fast page loads, fast queries, no memory or CPU wasted on things nobody needed done that often.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

Because *working* and *fast* are different claims. Agents default to the first correct-looking solution, not the fastest one: an unindexed query, a component re-rendering on every keystroke, an image shipped at full resolution. None of that breaks the app. All of it makes it feel slow, and slow apps lose users before anyone files a complaint.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Don't optimize before you've measured — a guess about what's slow is usually wrong. Measure once something is built and working, and again whenever users or you notice it feels slow. Don't spend a day optimizing a page that loads in 400ms; spend it on the one that takes four seconds.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

A measurement first (a Lighthouse score, a query's actual run time, a profiler trace), then the specific thing that measurement points at — not a general "make it faster" pass. Note what you measured, what you changed, and the before/after number.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Use the agent to explain a slow trace and propose fixes, but make it show you the number before and after, not just claim improvement.

```text
Here's a performance trace / slow query [paste it]. What's the single biggest thing slowing this down, and how would you confirm that before changing code?
```

```text
Review this component for re-renders that don't need to happen. Explain why each one you flag is unnecessary, don't just list suggestions.
```

```text
I measured [X] before changing this code. After your change, tell me exactly how to re-measure the same thing so I can compare.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Score a page's speed | [lighthouse](https://github.com/GoogleChrome/lighthouse) (Apache-2.0) | [sitespeed.io](https://github.com/sitespeedio/sitespeed.io) (MIT) |
| Measure speed for real visitors | [web-vitals](https://github.com/GoogleChrome/web-vitals) (Apache-2.0) | - |
| See what happens under heavy traffic | [k6](https://github.com/grafana/k6) (AGPL-3.0) | - |
| Find slow Python code | [py-spy](https://github.com/benfred/py-spy) (MIT) | - |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/performance.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Google measures speed. Ignoring that is a bold strategy.*

- [Google web.dev: performance](https://web.dev/performance): how to make pages faster.
- [Chrome Lighthouse](https://developer.chrome.com/docs/lighthouse/overview): the speed and quality score built into Chrome.
- [thedaviddias/Front-End-Performance-Checklist](https://github.com/thedaviddias/Front-End-Performance-Checklist) (MIT): a speed checklist for websites.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: speed check</h3></summary>

- [ ] I measured before changing anything
- [ ] Images are small and the right size
- [ ] Big code loads only when needed
- [ ] I tested on a slow connection
- [ ] I measured again afterwards

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

> Optimizing before measuring is just guessing with extra steps.

Fixing something that was never slow. Micro-optimizing a function that runs once a day while a query that runs on every page load stays untouched. Trusting an agent's claim that something is "now faster" without re-measuring it the same way you measured before. Adding caching before you've found the actual bottleneck — caching hides a slow thing, it doesn't fix it.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Measure first, with a real tool (Lighthouse for pages, a profiler or query planner for backend code), before touching anything. Fix the single biggest bottleneck the measurement points at, then measure again the same way. Repeat only if it's still actually slow enough to matter — "good enough" is a legitimate stopping point.

</details>

---

**Next:** A fast page that's unreadable or unfindable still fails users: see [SEO & Accessibility](../../ui-ux-frontend/15-seo-accessibility/README.md).
