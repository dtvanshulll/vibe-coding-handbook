# Resources: Testing & Debugging

## Playwright

[playwright.dev](https://playwright.dev/)

An open-source browser automation and end-to-end testing framework from Microsoft, for testing real user flows in Chromium, Firefox, and WebKit.

**Why useful:** Tests what a user actually sees and clicks, not just isolated functions. Has a UI mode that steps through a test visually, which makes failures easier to understand.

**When to use:** For end-to-end tests of a web app — login flows, forms, anything that spans multiple pages or components.

**Setup:** `npm init playwright@latest` in a JS/TS project; it scaffolds config and example tests.

**Cost:** Free and open source.

**Last checked:** 2026-12-04 — official site confirms current docs, CLI, and MCP server for agent-driven testing.

**Recommendation:** Recommended — the standard pick for E2E testing, actively maintained by Microsoft.

**Verification:** Verified through documentation.

---

## Chrome DevTools — Lighthouse & Performance panel

[developer.chrome.com/docs/lighthouse/overview](https://developer.chrome.com/docs/lighthouse/overview)

Built into every Chromium browser. Lighthouse audits a page; the Performance panel traces exactly what happened during a slow interaction, frame by frame.

**Why useful:** When "it's slow" or "it's broken" isn't enough information, this shows you the actual timeline — which function ran long, which request blocked rendering.

**When to use:** Debugging a specific slow page or interaction, not as a first step for a logic bug.

**Setup:** Open DevTools (F12) in Chrome, go to the Lighthouse or Performance tab. No install.

**Cost:** Free, built into the browser.

**Last checked:** 2026-12-04 — official Chrome for Developers docs confirm the panel and current workflow.

**Recommendation:** Recommended — free, built-in, no real substitute for browser-level diagnosis.

**Verification:** Verified through documentation.

---

## pytest

[docs.pytest.org](https://docs.pytest.org/)

The standard test framework for Python projects: plain `assert` statements, fixtures for setup/teardown, and a large plugin ecosystem.

**Why useful:** Lower ceremony than Python's built-in `unittest` — tests read as plain functions, and failures show you the exact values that didn't match.

**When to use:** Any Python project, from a single script's test file to a full test suite.

**Setup:** `pip install pytest`, then `pytest` from the project root picks up files named `test_*.py`.

**Cost:** Free and open source.

**Last checked:** 2026-12-04 — official docs site live and current.

**Recommendation:** Recommended — the de facto standard for Python testing.

**Verification:** Verified through documentation.
