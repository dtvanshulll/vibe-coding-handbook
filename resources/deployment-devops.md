# Resources: Deployment & DevOps

## Vercel

[vercel.com/docs/frameworks/full-stack/nextjs](https://vercel.com/docs/frameworks/full-stack/nextjs)

A hosting platform built around Next.js (and other frameworks), with git-based deploys and an automatic preview URL for every pull request.

**Why useful:** Deploying is often `vercel` in the project root, or just connecting a GitHub repo. Preview URLs mean every PR gets a real, shareable, running version before it merges.

**When to use:** Frontend or full-stack JS/TS projects, especially Next.js, where you want deploys working in minutes, not days.

**Setup:** Install the Vercel CLI or connect a GitHub repo from the Vercel dashboard; both are covered on the linked page.

**Cost:** Free tier for personal projects; paid plans for teams and higher usage.

**Last checked:** 2026-12-04 — official docs page live, current as of a September 2026 update.

---

## GitHub Actions

[docs.github.com/en/actions/get-started/quickstart](https://docs.github.com/en/actions/get-started/quickstart)

Runs scripts automatically on events in a GitHub repo — on every push, every pull request, on a schedule, or by hand.

**Why useful:** The most common use is running your test suite on every pull request so broken code can't merge silently. Also handles deploys, linting, and scheduled jobs.

**When to use:** As soon as more than one person touches the repo, or as soon as you want "tests must pass before merge" enforced automatically instead of by habit.

**Setup:** Add a YAML file under `.github/workflows/` in the repo; the quickstart guide walks through the first one.

**Cost:** Free for public repos and a generous free tier for private ones; paid beyond that usage.

**Last checked:** 2026-12-04 — official GitHub docs quickstart page live and current.

---

## Railway

[railway.com](https://railway.com/)

A hosting platform for backend services, databases, and full-stack apps, with deploy-from-GitHub and built-in database provisioning.

**Why useful:** Good fit when you need a real backend (not just static frontend hosting) plus a database, without managing servers yourself.

**When to use:** A backend API, a worker process, or a project that needs its own Postgres/Redis instance alongside the app.

**Setup:** Connect a GitHub repo from the Railway dashboard; it detects the project type and deploys.

**Cost:** Free plan at $0/month, Hobby at $5/month, Pro at $20/month, usage-based on top of that. Check current pricing on the site before committing.

**Last checked:** 2026-12-04 — site loads and confirms deploy-from-GitHub and database provisioning as current features.
