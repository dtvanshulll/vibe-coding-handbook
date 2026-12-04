# Resources: Performance & Optimization

## Lighthouse (Chrome DevTools)

[developer.chrome.com/docs/lighthouse/overview](https://developer.chrome.com/docs/lighthouse/overview)

An automated page audit built into Chrome, scoring performance, accessibility, best practices, and SEO, and listing the specific things slowing a page down.

**Why useful:** Gives you a concrete, prioritized list instead of a vague "the site feels slow" — things like unused JavaScript, render-blocking requests, oversized images, each with an estimated time saved.

**When to use:** As the first measurement on any web page you're told is slow, before changing anything.

**Setup:** Open DevTools (F12) in Chrome, go to the Lighthouse tab, run the audit. No install.

**Cost:** Free, built into the browser.

**Last checked:** 2026-12-04 — official Chrome for Developers docs confirm current workflow and report categories.

**Recommendation:** Recommended — free, built-in, the right first step for any slow page.

**Verification:** Verified through documentation.

---

## web.dev: Web Vitals

[web.dev/vitals](https://web.dev/vitals)

The reference for Core Web Vitals (LCP, CLS, INP) — the three metrics Google treats as the standard measure of real-world page experience.

**Why useful:** Gives you the actual, stable definitions of "fast" instead of a gut feeling, and the thresholds that count as good vs. needs-improvement vs. poor.

**When to use:** Once you have a real page to measure, to know which numbers actually matter and what target to aim for.

**Setup:** Read the page directly; measure your own site with the companion `web-vitals` JavaScript library or Lighthouse.

**Cost:** Free to read; the `web-vitals` library is free and open source.

**Last checked:** 2026-12-04 — official web.dev page confirms current Core Web Vitals (CLS, INP stable) and recommends the web-vitals library for measurement.

**Recommendation:** Recommended — the standard reference for what "fast" means on the web.

**Verification:** Verified through documentation.

---

## Chrome DevTools: Performance panel

[developer.chrome.com/docs/devtools/performance](https://developer.chrome.com/docs/devtools/performance)

Records a detailed, frame-by-frame trace of what the browser did during a real interaction — which script ran, how long, and what it blocked.

**Why useful:** For a specific slow interaction (not a slow page overall), this shows the actual cause instead of a guess.

**When to use:** When Lighthouse's overall score isn't specific enough — a particular click or scroll feels janky and you need to know why.

**Setup:** Open DevTools, go to the Performance tab, click record, perform the slow interaction, stop recording.

**Cost:** Free, built into the browser.

**Last checked:** 2026-12-04 — official Chrome for Developers docs confirm the panel's current purpose and relationship to Lighthouse.

**Recommendation:** Recommended — free, built-in, no real substitute for diagnosing a specific janky interaction.

**Verification:** Verified through documentation.

---

## py-spy

[github.com/benfred/py-spy](https://github.com/benfred/py-spy)

A sampling profiler for Python that attaches to a running process (or launches one) and shows you exactly where time is actually going — without adding any instrumentation to your code.

**Why useful:** The frontend tools above only cover the browser. When the slowness is on the backend — a Python service, a script, a worker process — this is the equivalent: it generates flame graphs and a live top-style view of what's actually running, no code changes needed.

**When to use:** A Python backend or script that's slow and you don't know why. Launch the script through `py-spy record` or attach to a running PID.

**When not to:** Non-Python backends — use the equivalent for your language (e.g. `pprof` for Go, a database's own `EXPLAIN ANALYZE` for slow queries specifically).

**Setup:** `pip install py-spy`, then `py-spy record -o profile.svg -- python your_script.py` to get a flame graph. Attaching to an existing process on Linux usually needs root; launching through py-spy avoids that.

**Cost:** Free and open source (GPL v3).

**Last checked:** 2026-12-04 — github.com/benfred/py-spy confirmed as the canonical repo (not one of its many forks); current install and usage commands verified against the README.

**Recommendation:** Recommended — the standard sampling profiler for Python, no code changes required.

**Verification:** Verified through documentation.
