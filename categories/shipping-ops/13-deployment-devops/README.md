# Deployment & DevOps

## What is it?

Getting the thing you built onto a server where other people can actually use it, and setting up the checks that run automatically every time you change it.

## Can't I just copy the files over by hand?

You can. *You can also perform surgery with a butter knife.* Both work, right up until they don't — a manual deploy fails quietly and differently every time.

| | By hand | Automated |
|---|---|---|
| Consistency | Different every time | Same steps every time |
| Catches a failing test first | No | Yes |

## When do we create it?

Set up the simplest possible deploy as soon as you have something worth showing someone, even a one-page version. Add automated checks (tests running on every push) once more than one person touches the code, or once a broken deploy would actually cost you something.

## What should it contain?

A documented way to go from your code to a running app: where it's hosted, what environment variables it needs, and what happens automatically on push (run tests, then deploy, or just deploy). Secrets live in the hosting platform's environment variable settings, never committed to the repo.

## How can AI help?

Use the agent to write the repetitive config, then read it yourself before trusting it with your credentials.

- "Write a GitHub Actions workflow that runs `[test command]` on every pull request and fails the check if tests fail. Don't add a deploy step yet."
- "Here's my project's structure [paste it or describe it]. What's the simplest way to deploy this, and what would I regret skipping for a project only I use right now?"
- "Review this deploy config for anything that looks like a secret or credential that shouldn't be committed."

## Which tools/skills/resources help?

See [`resources/deployment-devops.md`](../../../resources/deployment-devops.md) for the current list — a hosting platform and a CI tool. Check that file for setup and cost details before using any of them.

## What mistakes should we avoid?

> **Committing a `.env` file with real secrets in it** will happen to someone reading this. Don't let it be you.

Deploying by hand every time instead of automating it once the manual steps repeat a third time. Adding a complex CI/CD pipeline to a project with one user and no collaborators — that's effort better spent elsewhere. Skipping a staging/preview step and testing changes directly on what users see.

## Recommended approach

Start with the hosting platform's own simplest path (a CLI command or a git push) before reaching for a custom pipeline. Add an automated test run on every pull request as soon as a second person touches the code, or as soon as a bad deploy would actually hurt. Keep secrets in the platform's environment settings from day one — retrofitting that later means rotating every credential that was ever committed.

## What's next?

Once it's live, check it's actually fast enough and doesn't waste resources: see [Performance & Optimization](../14-performance/README.md).
