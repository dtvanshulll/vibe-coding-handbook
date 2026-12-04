# Resources: SEO & Accessibility

## axe DevTools

[chromewebstore.google.com/detail/lhdoppojpmngadmnindnejefpokejbdd](https://chromewebstore.google.com/detail/lhdoppojpmngadmnindnejefpokejbdd)

A free browser extension from Deque that scans a page for accessibility issues using axe-core, the open-source engine behind most automated accessibility tools.

**Why useful:** Catches the mechanically-detectable issues fast — missing alt text, bad contrast, missing form labels — so you can focus manual testing on what a scanner can't catch (actual keyboard and screen-reader use).

**When to use:** Early and often, as a quick first pass on any page — not as a replacement for a manual check.

**Setup:** Install the extension for your browser, open DevTools, use the axe DevTools panel on the current page.

**Cost:** Free extension; a paid Pro tier adds guided testing and broader coverage.

**Last checked:** 2026-12-04 — confirmed live on the Chrome Web Store, built on axe-core, free with paid Pro tier.

**Recommendation:** Recommended — the fast first pass before any manual check.

**Verification:** Verified through documentation.

---

## WebAIM WCAG 2 Checklist

[webaim.org/standards/wcag/checklist](https://webaim.org/standards/wcag/checklist)

A practical checklist for implementing the most common WCAG (Web Content Accessibility Guidelines) requirements — WebAIM is explicit that this is their own recommendations, not the official W3C standard itself.

**Why useful:** The official WCAG spec is long and written for standards bodies. This translates it into actionable items you can actually check off.

**When to use:** Before launch, and as a reference whenever you're unsure if something meets a real accessibility requirement.

**Setup:** Read directly on the site; a PDF version is also available.

**Cost:** Free.

**Last checked:** 2026-12-04 — confirmed live, WebAIM's own framing as recommendations (not the W3C standard) verified.

**Recommendation:** Recommended — the practical bridge between the raw WCAG spec and actually checking your work.

**Verification:** Verified through documentation.

---

## NVDA (NonVisual Desktop Access)

[nvaccess.org](https://www.nvaccess.org/download/)

A free, open-source screen reader for Windows — the actual tool a scanner like axe DevTools can't replace.

**Why useful:** Automated scanners catch what's mechanically detectable (missing labels, bad contrast). They can't tell you whether your site actually makes sense when read aloud, in order, with no visual layout to lean on. NVDA is how you find that out firsthand.

**When to use:** Before launch, for a manual pass through your main flows — not a replacement for axe DevTools above, a complement to it.

**When not to:** On macOS/iOS — use the built-in VoiceOver instead; NVDA is Windows-only.

**Setup:** Download and install from the official site; free, no account needed.

**Cost:** Free and open source.

**Last checked:** 2026-12-04 — nvaccess.org confirms the current release (2026.1.1) and that it remains free to download.

**Recommendation:** Recommended — the standard free screen reader for Windows, no real alternative at this price.

**Verification:** Verified through documentation.

---

## Google Search Central: SEO Starter Guide

[developers.google.com/search/docs/fundamentals/seo-starter-guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)

Google's own guide to making a site crawlable, indexable, and understandable by search engines — aimed at site owners, not SEO professionals.

**Why useful:** It's the source, not someone's interpretation of the source. Covers the real basics: site structure, titles/descriptions, images, without promising ranking tricks.

**When to use:** Before launch, to check the fundamentals are in place; results from any SEO change take weeks to show, so check this early rather than iterating blind after launch.

**Setup:** Read directly; no account needed. Pair with Google Search Console (free) to see how Google actually sees your site once live.

**Cost:** Free.

**Last checked:** 2026-12-04 — confirmed live, Google states the guide rarely changes and targets newer site owners.

**Recommendation:** Recommended — the primary source, free, no ranking-trick nonsense.

**Verification:** Verified through documentation.
