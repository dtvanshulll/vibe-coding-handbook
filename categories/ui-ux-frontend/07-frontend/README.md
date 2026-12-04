# Build the screens people click

*It looked perfect on your screen.*<br>
*Your users have other screens. Rude of them.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

The frontend is the part of the app a user actually sees and clicks: components, layout, state, and the styling that ties them together. An agent can generate a working screen in minutes — and will happily generate ten screens in ten slightly different styles if you let it.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

Without a design system (topic 04) and clear conventions, that "ten screens, ten styles" problem gets worse the longer you work. Frontend is also where small decisions compound fastest — a loose state-management choice on screen one becomes a mess by screen ten.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Once the design system (topic 04) and architecture (topic 03) are settled enough to build against. Building frontend before either exists means redoing components once real conventions show up.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

A clear split between components that hold state and ones that don't, a single approach to styling (not three competing ones), and a folder structure that matches whatever pattern topic 03 settled on for this project. Decide once, early, how data gets from the server to the screen — don't let each feature invent its own approach.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Let the agent build components fast, but hold the state and structure decisions yourself — those are the ones that get expensive to change later.

```text
Build a [specific component] that matches the patterns in [existing component file]: same state approach, same styling method, same prop conventions.
```

```text
Here are three components I've built so far: [paste them]. Do they handle loading and error states consistently? Flag any that don't.
```

```text
I'm about to add [feature]. Given my existing folder structure, where should the new files go, and what should I name them?
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Start a web app | [vite](https://github.com/vitejs/vite) (MIT) | [next.js](https://github.com/vercel/next.js) (MIT) |
| Try a different style of building | [svelte](https://github.com/sveltejs/svelte) (MIT) | [astro](https://github.com/withastro/astro) (check license) |
| Style your pages | [tailwindcss](https://github.com/tailwindlabs/tailwindcss) (MIT) | [daisyui](https://github.com/saadeghi/daisyui) (MIT) |
| Remember things between screens | [zustand](https://github.com/pmndrs/zustand) (MIT) | [query](https://github.com/TanStack/query) (MIT) |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/frontend.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Free advice from teams whose buttons get clicked a few billion times.*

- [Vercel Web Interface Guidelines](https://vercel.com/design/guidelines): detailed rules for how web pages should behave, including animation.
- [Google web.dev Learn](https://web.dev/learn): Google's free lessons on building websites.
- [Google HTML/CSS style guide](https://google.github.io/styleguide/htmlcssguide.html): how Google writes page code.
- [airbnb/javascript](https://github.com/airbnb/javascript) (MIT): Airbnb's popular rules for writing JavaScript.
- [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist) (MIT): a big checklist for websites.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: screen check</h3></summary>

- [ ] It works on a phone and a big screen
- [ ] I can use it with only a keyboard
- [ ] Forms say clearly what went wrong
- [ ] There is a loading state and an error state
- [ ] The back button does what people expect

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

Letting the agent pick a new state-management approach on every feature because it's faster than checking what you already use. Building the UI before the data shape is settled, then rewriting components when the real API response doesn't match what you guessed.

> Accepting a component that "looks right" without checking it handles loading, empty, and error states. It almost never does on the first pass — *it looked right because you weren't looking at the right thing.*

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Settle your styling approach and state approach once, write them into your agent config (topic 05) so they don't drift, and point the agent at an existing component whenever you want a new one to match. Review generated components for the states that are easy to forget — empty, loading, error — before merging, not after a bug report.

</details>

---

**Next:** Next up: [backend development](../../backend-data/08-backend/README.md) — the server side the frontend actually talks to.
