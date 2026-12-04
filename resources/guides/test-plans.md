# Test plans

*"I clicked around" is a hobby, not a plan.*<br>
*Pick your kind of project and tick through.*

[← Back to home](../../README.md) · [All pickers](README.md)

<details>
<summary><h3>A simple website or landing page</h3></summary>

- [ ] Every link and button works
- [ ] It reads well on a phone
- [ ] The form sends, and says so
- [ ] Bad form input shows a clear message
- [ ] Pages have titles and descriptions
- [ ] It loads fast on a slow connection

**Helpful:** A link checker and Lighthouse

</details>

<details>
<summary><h3>A web app with logins</h3></summary>

- [ ] Sign up, log in, log out, reset password
- [ ] A logged-out person can't open private pages
- [ ] User A can't see or change User B's data
- [ ] Many wrong passwords get blocked
- [ ] The main job works start to end
- [ ] Refresh and back button don't lose work

**Helpful:** [Playwright](https://github.com/microsoft/playwright)

</details>

<details>
<summary><h3>A server or API</h3></summary>

- [ ] Each request with good input
- [ ] Missing, wrong and huge input
- [ ] No login returns 401
- [ ] Someone else's item is refused
- [ ] Errors reveal no internals
- [ ] Repeating a request does no double damage

**Helpful:** [pytest](https://github.com/pytest-dev/pytest) or [Vitest](https://github.com/vitest-dev/vitest)

</details>

<details>
<summary><h3>Payments</h3></summary>

- [ ] Success, declined card and cancelled payment
- [ ] The same payment notice arriving twice
- [ ] A fake payment notice is rejected
- [ ] Refund and ended subscription
- [ ] Only test cards and test keys are used

**Helpful:** Your payment provider's test mode

</details>

<details>
<summary><h3>An app that uses AI</h3></summary>

- [ ] Normal questions give useful answers
- [ ] Empty, huge and rude input
- [ ] Text that tries to override your instructions
- [ ] The AI service being down or slow
- [ ] Cost per use, with a spending limit
- [ ] A person can tell when an answer may be wrong

**Helpful:** A saved list of example inputs you rerun

</details>

<details>
<summary><h3>A phone app</h3></summary>

- [ ] Small and large screens
- [ ] No internet, and internet returning
- [ ] Permission refused
- [ ] App closed and reopened mid-task
- [ ] Updating from the previous version

**Helpful:** A real phone, not only a simulator

</details>

<details>
<summary><h3>Make your own plan</h3></summary>

```text
Read docs/requirements.md. Write a test plan in docs/testing.md: for each requirement, the normal case, the wrong cases, how to run it and the expected result. Mark what must be checked by a person.
```

</details>

Basic sheet to fill in: [testing.md](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-docs/templates/testing.md).
