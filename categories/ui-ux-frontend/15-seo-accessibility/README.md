# SEO & Accessibility

## What is it?

SEO is making a site understandable to search engines, so the right people can find it. Accessibility is making it usable by people with disabilities — low vision, no vision, limited motor control, cognitive differences. Different audiences, but the same underlying thing: can something other than a sighted mouse-user with no constraints actually use this page.

## Does anyone actually check this stuff?

*Google does. So does anyone who can't use a mouse.* Skip it and you lose both.

Agents build for the happy path they can see on screen: a mouse-driven, sighted, JS-enabled browser. Skip this and you get pages search engines can't parse (no real headings, no alt text, content that only renders after a click) and that a screen reader or keyboard-only user genuinely cannot operate — not "slightly harder," actually cannot.

## When do we create it?

Bake in the basics from the start — semantic HTML, real `<button>`/`<a>` elements, alt text on images — because retrofitting them into a pile of generic `<div>`s later is much more work than doing it right the first time. A full audit (automated scanner + a manual keyboard pass) belongs before launch, and again after any major UI change.

## What should it contain?

Semantic HTML (headings in order, real form labels, landmark elements), meaningful alt text on images, a page title and description per page, and a check that the whole thing works with a keyboard alone and with a screen reader. Not a wall of invisible keyword text — that's the kind of SEO that actively hurts you now.

## How can AI help?

Use the agent to catch what's easy to automate-check, then verify the keyboard/screen-reader experience yourself — that part a tool can only partially tell you.

- "Review this page's HTML for accessibility issues: missing alt text, non-semantic elements used as buttons, missing form labels, bad heading order. List each with the line and the fix."
- "Write meta title and description tags for this page: [paste the content]. Keep them accurate to what's actually on the page, not keyword-stuffed."
- "Walk through this page as if you could only use Tab and Enter, no mouse. Where would you get stuck?"

## Which tools/skills/resources help?

See [`resources/seo-accessibility.md`](../../../resources/seo-accessibility.md) for the current list — an accessibility scanner, a checklist, and the standard SEO starting guide. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

> A scanner reporting "0 issues" means the scanner found nothing — not that there's nothing to find. Automated tools catch maybe a third of real issues; a keyboard-only pass catches the rest.

Hiding content behind JavaScript that only runs on click, so neither search engines nor screen readers ever see it. Keyword-stuffing titles and descriptions instead of writing ones a human would actually click. Using a `<div>` with a click handler instead of a real `<button>`.

## Recommended approach

Default to semantic HTML and real interactive elements from the first line of markup — it's nearly free compared to fixing it later. Run an automated scanner (it catches the obvious stuff fast) and then do one real keyboard-only pass through the main flow yourself before calling anything done.

## What's next?

Once it's live, findable, and usable, the work shifts to keeping it that way: see [Production Launch & Maintenance](../../shipping-ops/16-launch-maintenance/README.md).
