# Testing & Debugging

## What is it?

Checking that what the agent built actually does what you asked, and finding out why it doesn't when it's wrong. Testing is the checking; debugging is the finding-out.

## Why do we need it?

An agent produces code that looks right, runs without errors, and still does the wrong thing — swapped arguments, an off-by-one, a condition that's backwards. "It compiled" and "it works" are different claims, and only testing tells you which one you have. *The agent will tell you it works either way, with equal confidence.*

## When do we create it?

Write the test before or right after the code it covers, not at the end of the project in one big pass. Debug the moment something behaves wrong, not after three more features are built on top of the bug.

## What should it contain?

Tests for the behavior that matters: the main path a user takes, and the edge cases that would actually break something (empty input, a second user, a network failure) — not 100% line coverage for its own sake. When something breaks, a debugging note should say what you expected, what happened instead, and the smallest input that reproduces it.

## How can AI help?

Use the agent to write the first draft of a test and to narrow down a bug, then verify the result yourself — a test that always passes is worse than no test.

- "Write a test for [this function] that covers the normal case and [specific edge case]. Show me the test failing first against the current code, then passing."
- "This is failing: [paste error + the smallest code that reproduces it]. Don't fix it yet — tell me the most likely cause and how you'd confirm it before changing anything."
- "Read this test file and tell me which tests actually check behavior, and which ones just check that a mock was called."

## Which tools/skills/resources help?

See [`resources/testing-debugging.md`](../../../resources/testing-debugging.md) for the current list — a browser testing tool and a couple of debugging references. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

> A test suite that mocks every real dependency is a very elaborate way of testing that mocks work.

Writing tests that mock everything and therefore test nothing. Chasing 100% coverage on code nobody's worried about while the risky part has none. Asking the agent to "fix it" before you understand what's actually broken — you'll get a patch that hides the symptom instead of the cause. Deleting a failing test instead of fixing it. *That last one is not debugging. That's lying to your CI pipeline.*

## Recommended approach

Write tests for behavior, not implementation — test what the function returns for a given input, not which internal methods it called. When something breaks, reproduce it with the smallest possible example before asking the agent to fix it; a vague "it's broken" prompt gets a vague guess back.

## What's next?

Once the thing works and is tested, figure out how it actually gets to users: see [Deployment & DevOps](../../shipping-ops/13-deployment-devops/README.md).
