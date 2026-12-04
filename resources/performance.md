# Resources: Performance & Optimization

## Lighthouse (Chrome DevTools)

[developer.chrome.com/docs/lighthouse/overview](https://developer.chrome.com/docs/lighthouse/overview)

An automated page audit built into Chrome, scoring performance, accessibility, best practices, and SEO, and listing the specific things slowing a page down.

**Why useful:** Gives you a concrete, prioritized list instead of a vague "the site feels slow" — things like unused JavaScript, render-blocking requests, oversized images, each with an estimated time saved.

**When to use:** As the first measurement on any web page you're told is slow, before changing anything.

**Setup:** Open DevTools (F12) in Chrome, go to the Lighthouse tab, run the audit. No install.

**Cost:** Free, built into the browser.

**Last checked:** 2026-12-04 — official Chrome for Developers docs confirm current workflow and report categories.

---

## web.dev: Web Vitals

[web.dev/vitals](https://web.dev/vitals)

The reference for Core Web Vitals (LCP, CLS, INP) — the three metrics Google treats as the standard measure of real-world page experience.

**Why useful:** Gives you the actual, stable definitions of "fast" instead of a gut feeling, and the thresholds that count as good vs. needs-improvement vs. poor.

**When to use:** Once you have a real page to measure, to know which numbers actually matter and what target to aim for.

**Setup:** Read the page directly; measure your own site with the companion `web-vitals` JavaScript library or Lighthouse.

**Cost:** Free to read; the `web-vitals` library is free and open source.

**Last checked:** 2026-12-04 — official web.dev page confirms current Core Web Vitals (CLS, INP stable) and recommends the web-vitals library for measurement.

---

## Chrome DevTools: Performance panel

[developer.chrome.com/docs/devtools/performance](https://developer.chrome.com/docs/devtools/performance)

Records a detailed, frame-by-frame trace of what the browser did during a real interaction — which script ran, how long, and what it blocked.

**Why useful:** For a specific slow interaction (not a slow page overall), this shows the actual cause instead of a guess.

**When to use:** When Lighthouse's overall score isn't specific enough — a particular click or scroll feels janky and you need to know why.

**Setup:** Open DevTools, go to the Performance tab, click record, perform the slow interaction, stop recording.

**Cost:** Free, built into the browser.

**Last checked:** 2026-12-04 — official Chrome for Developers docs confirm the panel's current purpose and relationship to Lighthouse.
