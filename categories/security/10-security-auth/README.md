# Keep strangers out of other people's data

*"Nobody would try that" is not protection.*<br>
*Somebody will try that. Probably this week.*

[← Back to home](../../../README.md) · [Audits you can run](../../../resources/guides/audits.md)

<details>
<summary><h3>What is this about?</h3></summary>

Making sure only the right people (or systems) can see or change the right data. Authentication confirms who someone is; authorization decides what they're allowed to do once you know.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

Agents write code that works for the case you asked about and often nothing else — including the security case you didn't think to ask about. A login flow that works for a legitimate user and an endpoint that leaks another user's data under the wrong input can look identical in a quick test.

> This is the one topic in the handbook where "it ran without errors" tells you nothing. A broken auth check fails silently, by working.

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Authentication patterns get decided early, alongside the backend ([topic 08](../../backend-data/08-backend/README.md)). Authorization checks get written into every endpoint as you build it — not bolted on afterward.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

Passwords hashed with bcrypt, Argon2, or scrypt — never stored in plain text or hashed with MD5/SHA-1. Every endpoint that returns or changes user data checking two separate things: is this request authenticated, and does this specific user own this specific resource. Secrets loaded from environment variables, never committed to the repository.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

```text
Review this endpoint for authorization: does it check that the logged-in user actually owns the resource they're requesting, not just that they're logged in?
```

```text
Here's my login flow: [paste it]. Point out anywhere a password, token, or session ID could end up in a log file.
```

```text
List the OWASP API Security Top 10 risks that apply to this specific endpoint, one at a time, and tell me which ones it's exposed to.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Add sign-up and login | [better-auth](https://github.com/better-auth/better-auth) (MIT) | [keycloak](https://github.com/keycloak/keycloak) (Apache-2.0) |
| Read plain safety checklists | [CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) (CC-BY-SA-4.0) | - |
| Catch passwords left in your code | [gitleaks](https://github.com/gitleaks/gitleaks) (MIT) | [trivy](https://github.com/aquasecurity/trivy) (Apache-2.0) |
| Scan code for risky mistakes | [semgrep](https://github.com/semgrep/semgrep) (LGPL-2.1) | [trivy](https://github.com/aquasecurity/trivy) (Apache-2.0) |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/security-auth.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*The people who study break-ins wrote lists. Use them.*

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org): short safety guides by topic.
- [OWASP/ASVS](https://github.com/OWASP/ASVS) (CC-BY-SA-4.0): a detailed standard for checking an app's security.
- [shieldfy/API-Security-Checklist](https://github.com/shieldfy/API-Security-Checklist) (MIT): a checklist for the way apps share data.
- [MDN: web security](https://developer.mozilla.org/en-US/docs/Web/Security): Mozilla's guide to keeping websites safe.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Quick checklist: security check</h3></summary>

- [ ] Passwords are stored with bcrypt, Argon2 or scrypt
- [ ] Every request checks who you are and whether the item is yours
- [ ] Secret keys are not in the code or the browser
- [ ] Login and password reset attempts are limited
- [ ] Add-on packages are checked for known problems

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

| | Answers | Fails silently when |
|---|---|---|
| Authentication | "Who are you?" | Checked once, then assumed forever |
| Authorization | "Are you allowed to touch *this specific thing*?" | Checked for "logged in" but not "owns this resource" |

Checking that a user is logged in and stopping there — forgetting to check they own the specific thing they're asking for. Rolling your own password hashing or session handling instead of using a maintained library. Putting a secret key in frontend code or in an environment variable prefixed in a way that gets bundled into the client.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Use a maintained auth library rather than writing login/session logic from scratch — it's a solved problem with a lot of sharp edges. For every new endpoint, write the authorization check as its own explicit step, separate from the authentication check, even if they happen next to each other in the code.

</details>

---

**Next:** With access control in place, move to [Code Quality & Best Practices](../../quality-testing/11-code-quality/README.md) to keep the codebase from degrading as more of it gets written.
