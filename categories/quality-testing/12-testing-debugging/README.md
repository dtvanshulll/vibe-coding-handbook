# Find bugs before your users do

*You clicked it once and it worked.*<br>
*Science has spoken, apparently.*

[← Back to home](../../../README.md) · [Test plans by project type](../../../resources/guides/test-plans.md)

<details>
<summary><h3>What is this about?</h3></summary>

Checking that what the agent built actually does what you asked, and finding out why it doesn't when it's wrong. Testing is the checking; debugging is the finding-out.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

An agent produces code that looks right, runs without errors, and still does the wrong thing — swapped arguments, an off-by-one, a condition that's backwards. "It compiled" and "it works" are different claims, and only testing tells you which one you have. *The agent will tell you it works either way, with equal confidence.*

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Write the test before or right after the code it covers, not at the end of the project in one big pass. Debug the moment something behaves wrong, not after three more features are built on top of the bug.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

Tests for the behavior that matters: the main path a user takes, and the edge cases that would actually break something (empty input, a second user, a network failure) — not 100% line coverage for its own sake. When something breaks, a debugging note should say what you expected, what happened instead, and the smallest input that reproduces it.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Use the agent to write the first draft of a test and to narrow down a bug, then verify the result yourself — a test that always passes is worse than no test.

```text
Write a test for [this function] that covers the normal case and [specific edge case]. Show me the test failing first against the current code, then passing.
```

```text
This is failing: [paste error + the smallest code that reproduces it]. Don't fix it yet — tell me the most likely cause and how you'd confirm it before changing anything.
```

```text
Read this test file and tell me which tests actually check behavior, and which ones just check that a mock was called.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Make a robot click through your app | [playwright](https://github.com/microsoft/playwright) (Apache-2.0) | [cypress](https://github.com/cypress-io/cypress) (MIT) |
| Test small pieces of code | [vitest](https://github.com/vitest-dev/vitest) (MIT) | [jest](https://github.com/jestjs/jest) (MIT) |
| Test Python code | [pytest](https://github.com/pytest-dev/pytest) (MIT) | - |
| Fake the services you depend on | [msw](https://github.com/mswjs/msw) (MIT) | - |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/testing-debugging.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Testing advice from people who have been surprised in production before.*

- [Playwright best practices](https://playwright.dev/docs/best-practices): how to write browser tests that don't randomly fail.
- [Google Testing Blog](https://testing.googleblog.com): testing lessons from Google.
- [Google code review guide](https://google.github.io/eng-practices/): what a second look should catch.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: testing check</h3></summary>

- [ ] The main thing the app does has a test
- [ ] I tried wrong and empty input
- [ ] I tried it as a brand new user
- [ ] A fixed bug gets a test so it stays fixed
- [ ] I saw the tests run, not just heard they passed

</details>

<details>
<summary><h3>What should I test, in plain words?</h3></summary>

*If your only test is "I clicked it once", we need to talk.*

Try the normal case, empty input, wrong input, double clicks, slow internet, a logged-out person, and someone peeking at another person's data.

Ready to fill in: [testing sheet](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-docs/templates/testing.md).

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

> A test suite that mocks every real dependency is a very elaborate way of testing that mocks work.

Writing tests that mock everything and therefore test nothing. Chasing 100% coverage on code nobody's worried about while the risky part has none. Asking the agent to "fix it" before you understand what's actually broken — you'll get a patch that hides the symptom instead of the cause. Deleting a failing test instead of fixing it. *That last one is not debugging. That's lying to your CI pipeline.*

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Write tests for behavior, not implementation — test what the function returns for a given input, not which internal methods it called. When something breaks, reproduce it with the smallest possible example before asking the agent to fix it; a vague "it's broken" prompt gets a vague guess back.

</details>

---

**Next:** Once the thing works and is tested, figure out how it actually gets to users: see [Deployment & DevOps](../../shipping-ops/13-deployment-devops/README.md).
