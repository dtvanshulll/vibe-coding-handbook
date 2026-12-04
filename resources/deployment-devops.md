# Resources: Deployment & DevOps

## Vercel

[vercel.com/docs/frameworks/full-stack/nextjs](https://vercel.com/docs/frameworks/full-stack/nextjs)

A hosting platform built around Next.js (and other frameworks), with git-based deploys and an automatic preview URL for every pull request.

**Why useful:** Deploying is often `vercel` in the project root, or just connecting a GitHub repo. Preview URLs mean every PR gets a real, shareable, running version before it merges.

**When to use:** Frontend or full-stack JS/TS projects, especially Next.js, where you want deploys working in minutes, not days.

**Setup:** Install the Vercel CLI or connect a GitHub repo from the Vercel dashboard; both are covered on the linked page.

**Cost:** Free tier for personal projects; paid plans for teams and higher usage.

**Last checked:** 2026-12-04 — official docs page live, current as of a September 2026 update.

**Recommendation:** Recommended — fastest path to a live deploy for JS/TS projects, especially Next.js.

**Verification:** Verified through documentation.

---

## GitHub Actions

[docs.github.com/en/actions/get-started/quickstart](https://docs.github.com/en/actions/get-started/quickstart)

Runs scripts automatically on events in a GitHub repo — on every push, every pull request, on a schedule, or by hand.

**Why useful:** The most common use is running your test suite on every pull request so broken code can't merge silently. Also handles deploys, linting, and scheduled jobs.

**When to use:** As soon as more than one person touches the repo, or as soon as you want "tests must pass before merge" enforced automatically instead of by habit.

**Setup:** Add a YAML file under `.github/workflows/` in the repo; the quickstart guide walks through the first one.

**Cost:** Free for public repos and a generous free tier for private ones; paid beyond that usage.

**Last checked:** 2026-12-04 — official GitHub docs quickstart page live and current.

**Recommendation:** Recommended — the default choice once more than one person touches a repo.

**Verification:** Verified through documentation.

---

## Docker

[docs.docker.com/guides/get-started](https://docs.docker.com/guides/get-started/)

Packages an app and everything it needs to run (runtime, libraries, system tools) into one container that runs the same way on any machine.

**Why useful:** "Works on my machine" stops being an excuse — a containerized app behaves the same in dev, CI, and production. Also the standard way to hand a deployment platform something it can just run.

**When to use:** Any project where the environment itself (specific runtime version, system packages, service dependencies) matters and needs to travel with the code. Most hosting platforms, including Railway below, can deploy straight from a Dockerfile.

**When not to:** A simple static site or a project a platform like Vercel already builds natively — adding Docker there is overhead with no payoff.

**Setup:** Install Docker Desktop, then `docker run -d -p 80:80 docker/getting-started` to try the official walkthrough.

**Cost:** Free for individuals and small businesses (Docker Desktop's personal tier); paid for larger teams.

**Last checked:** 2026-12-04 — docs.docker.com/guides/get-started and github.com/docker/getting-started both confirm the current quickstart flow.

**Recommendation:** Recommended — the standard for environment portability, no serious competitor at this scope.

**Verification:** Verified through documentation.

---

## Railway

[railway.com](https://railway.com/)

A hosting platform for backend services, databases, and full-stack apps, with deploy-from-GitHub and built-in database provisioning.

**Why useful:** Good fit when you need a real backend (not just static frontend hosting) plus a database, without managing servers yourself.

**When to use:** A backend API, a worker process, or a project that needs its own Postgres/Redis instance alongside the app.

**Setup:** Connect a GitHub repo from the Railway dashboard; it detects the project type and deploys.

**Cost:** No flat free plan — the free tier is $1/month of usage for services that sleep when idle, plus a one-time $5 trial credit for new accounts (no card required). Paid plans start at Hobby $5/month and Pro $20/month, both usage-based on top of the base fee. Check current pricing on the site before committing.

**Last checked:** 2026-12-04 — docs.railway.com/pricing confirms the $1/month sleeping-service free tier and one-time $5 trial credit; Hobby $5/month and Pro $20/month confirmed current.

**Recommendation:** Recommended — a solid pick when you need a real backend plus a database without managing servers.

**Verification:** Verified through documentation.
