# Resources: Production Launch & Maintenance

## Sentry

[sentry.io](https://sentry.io)

Error monitoring and performance tracking that catches exceptions in production and shows you exactly where they happened.

**Why useful:** Turns "a user says it's broken" into a stack trace with the actual input that caused it — no guessing.

**When to use:** Set it up before launch, not after your first production incident.

**Setup:** Create an account, install the SDK for your language/framework, add your DSN key.

**Cost:** Free Developer plan (roughly 5,000 errors/month, one user — exact limits vary, check the live pricing page). Paid plans start around $26/month for more users and volume.

**Last checked:** 2026-12-04 — pricing page confirms a free Developer plan exists; exact quota numbers vary across sources, so verify current limits at sentry.io/pricing before relying on a specific number.

**Recommendation:** Recommended — the standard for turning "it's broken" into an actual stack trace.

**Verification:** Verified through documentation.

---

## UptimeRobot

[uptimerobot.com](https://uptimerobot.com)

A simple uptime checker that pings your site on a schedule and alerts you when it goes down.

**Why useful:** You find out your app is down from a monitor, not from a user complaining it's been down for an hour.

**When to use:** Any public-facing app, from launch day onward.

**Setup:** Create a free account, add your URL, set an alert contact (email, Slack via integration, etc.).

**Cost:** Free tier available, no credit card required (5-minute check intervals, reportedly up to 50 monitors). Paid Solo plan (~$7/month) adds 60-second intervals; some integrations (e.g. Slack, PagerDuty) may require a paid plan — confirm current details on the pricing page.

**Last checked:** 2026-12-04 — official pricing page confirms a no-credit-card free tier with 5-minute checks.

**Recommendation:** Recommended — simple, free tier is genuinely usable, not a teaser.

**Verification:** Verified through documentation.

---

## Keep a Changelog

[keepachangelog.com](https://keepachangelog.com)

A simple, standard format for writing a changelog: newest release first, changes grouped as Added / Changed / Deprecated / Removed / Fixed / Security.

**Why useful:** Gives you and anyone else a quick answer to "what changed, and when" without digging through commit history.

**When to use:** Start one at launch and add to it with every release, however small.

**Setup:** No tool required — just a `CHANGELOG.md` file in your repo following the format on the site.

**Cost:** Free (it's a convention, not a product).

**Last checked:** 2026-12-04 — site loads and confirms the format (newest-first, ISO dates, the six change types).

**Recommendation:** Recommended — a convention with no cost and no real competing standard.

**Verification:** Verified through documentation.
