# Resources: Code Quality & Best Practices

## Refactoring Guru: Code Smells

[refactoring.guru/refactoring/smells](https://refactoring.guru/refactoring/smells)

A catalog of named patterns that signal a piece of code needs attention — long methods, duplicated code, speculative generality, and more — each linked to the refactoring that fixes it.

**Why useful:** Gives you vocabulary for what's wrong with a piece of code, which makes it much easier to ask an agent to fix the specific problem instead of vaguely "clean this up."

**When to use:** While reviewing agent-written code that feels off but you can't immediately say why.

**Setup:** Read the catalog directly; no install.

**Cost:** Free.

**Last checked:** 2026-12-04 — refactoring.guru/refactoring/smells loads, confirms the smell categories (Bloaters, Dispensables, and others) and links to individual smell pages.

**Recommendation:** Recommended — a reliable, free reference with no real alternative for this exact purpose.

**Verification:** Verified through documentation.

---

## ESLint

[eslint.org](https://eslint.org)

A static-analysis linter for JavaScript and TypeScript that catches real bugs (unused variables, unreachable code, unsafe comparisons) and enforces style rules automatically, before a human or an agent even opens the file.

**Why useful:** Catches a class of mistake code review misses because it's mechanical — a linter runs on every save or commit and flags it immediately, including in agent-written code.

**When to use:** Any JS/TS project. Wire it into your editor and a pre-commit hook or CI step so agent-written code gets checked the same as your own.

**When not to:** Projects in other languages — use that language's equivalent (`ruff` for Python, `golangci-lint` for Go, etc.) instead.

**Setup:** `npm init @eslint/config@latest` — walks through picking a config for your project.

**Cost:** Free, open source.

**Last checked:** 2026-12-04 — eslint.org confirms the current major line is v10.x (v9.x reached end-of-life 2026-08-06); install command verified against the current config-init flow.

**Recommendation:** Recommended — the standard choice for JS/TS, actively maintained, no serious competitor for general-purpose linting.

**Verification:** Verified through documentation.

---

## Google Engineering Practices: Code Review

[google.github.io/eng-practices/review](https://google.github.io/eng-practices/review/)

Google's internal code review standards, made public — what reviewers should look for, what "good enough to approve" means, and how to give feedback.

**Why useful:** It's a tested standard for separating "this could be better" from "this actually needs to change before merging," which matters more once an agent can generate changes faster than you can read them.

**When to use:** Setting up how your team (or you, solo) reviews any code, human- or agent-written.

**Setup:** Read directly; no install.

**Cost:** Free.

**Last checked:** 2026-12-04 — google.github.io/eng-practices/review loads, confirmed as Google's canonical code review documentation.

**Recommendation:** Recommended — a tested, widely-cited standard with no cost to adopt.

**Verification:** Verified through documentation.

---

## OWASP Code Review Guide

[owasp.org/projects/code-review-guide](https://owasp.org/projects/code-review-guide)

A guide focused specifically on reviewing code for security vulnerabilities, maintained by the OWASP Foundation.

**Why useful:** General code review catches readability and design problems; this is the version aimed specifically at catching security bugs during review, which a general read-through tends to miss.

**When to use:** As a second pass on anything that handles user input, authentication, or sensitive data — alongside the checks in [Security & Authentication](../categories/security/10-security-auth/README.md).

**Setup:** Read the project page directly; no install.

**Cost:** Free.

**Last checked:** 2026-12-04 — owasp.org/projects/code-review-guide loads, confirms it's an active OWASP project with the guide freely available.

**Recommendation:** Recommended — the standard specifically-security-focused code review reference, free.

**Verification:** Verified through documentation.
