# Help people find and use your site

*A beautiful site nobody can find or use.*<br>
*Truly a private art collection.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

SEO is making a site understandable to search engines, so the right people can find it. Accessibility is making it usable by people with disabilities — low vision, no vision, limited motor control, cognitive differences. Different audiences, but the same underlying thing: can something other than a sighted mouse-user with no constraints actually use this page.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

*Google does. So does anyone who can't use a mouse.* Skip it and you lose both.

Agents build for the happy path they can see on screen: a mouse-driven, sighted, JS-enabled browser. Skip this and you get pages search engines can't parse (no real headings, no alt text, content that only renders after a click) and that a screen reader or keyboard-only user genuinely cannot operate — not "slightly harder," actually cannot.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Bake in the basics from the start — semantic HTML, real `<button>`/`<a>` elements, alt text on images — because retrofitting them into a pile of generic `<div>`s later is much more work than doing it right the first time. A full audit (automated scanner + a manual keyboard pass) belongs before launch, and again after any major UI change.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

Semantic HTML (headings in order, real form labels, landmark elements), meaningful alt text on images, a page title and description per page, and a check that the whole thing works with a keyboard alone and with a screen reader. Not a wall of invisible keyword text — that's the kind of SEO that actively hurts you now.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Use the agent to catch what's easy to automate-check, then verify the keyboard/screen-reader experience yourself — that part a tool can only partially tell you.

```text
Review this page's HTML for accessibility issues: missing alt text, non-semantic elements used as buttons, missing form labels, bad heading order. List each with the line and the fix.
```

```text
Write meta title and description tags for this page: [paste the content]. Keep them accurate to what's actually on the page, not keyword-stuffed.
```

```text
Walk through this page as if you could only use Tab and Enter, no mouse. Where would you get stuck?
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Find parts some people can't use | [axe-core](https://github.com/dequelabs/axe-core) (MPL-2.0) | [pa11y](https://github.com/pa11y/pa11y) (LGPL-3.0) |
| Hear your site read aloud (Windows) | [nvda](https://github.com/nvaccess/nvda) (check license) | - |
| Check on every change | [lighthouse-ci](https://github.com/GoogleChrome/lighthouse-ci) (Apache-2.0) | [pa11y](https://github.com/pa11y/pa11y) (LGPL-3.0) |
| Add search details to a Next.js site | [next-seo](https://github.com/garmeeh/next-seo) (MIT) | - |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/seo-accessibility.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*The official rules, so you can stop guessing what Google and screen readers want.*

- [W3C: how to meet WCAG](https://www.w3.org/WAI/WCAG22/quickref/): the web accessibility standard, searchable.
- [The A11Y Project checklist](https://www.a11yproject.com/checklist/): an easier checklist for the same goal.
- [Google Search Essentials](https://developers.google.com/search/docs/essentials): what Google needs to show your site.
- [GOV.UK Design System](https://design-system.service.gov.uk): patterns built to be usable by everyone.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: access and search check</h3></summary>

- [ ] Pictures that matter have text descriptions
- [ ] I can use the whole site with a keyboard
- [ ] Text is easy to read
- [ ] Each page has its own title and description
- [ ] Moving things stop for people who ask for less motion

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

> A scanner reporting "0 issues" means the scanner found nothing — not that there's nothing to find. Automated tools catch maybe a third of real issues; a keyboard-only pass catches the rest.

Hiding content behind JavaScript that only runs on click, so neither search engines nor screen readers ever see it. Keyword-stuffing titles and descriptions instead of writing ones a human would actually click. Using a `<div>` with a click handler instead of a real `<button>`.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Default to semantic HTML and real interactive elements from the first line of markup — it's nearly free compared to fixing it later. Run an automated scanner (it catches the obvious stuff fast) and then do one real keyboard-only pass through the main flow yourself before calling anything done.

</details>

---

**Next:** Once it's live, findable, and usable, the work shifts to keeping it that way: see [Production Launch & Maintenance](../../shipping-ops/16-launch-maintenance/README.md).
