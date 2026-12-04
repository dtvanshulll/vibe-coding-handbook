# Put your app online

*"It works on my machine" is lovely news.*<br>
*Sadly, your machine isn't for sale.*

[← Back to home](../../../README.md)

<details>
<summary><h3>What is this about?</h3></summary>

Getting the thing you built onto a server where other people can actually use it, and setting up the checks that run automatically every time you change it.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

You can. *You can also perform surgery with a butter knife.* Both work, right up until they don't — a manual deploy fails quietly and differently every time.

| | By hand | Automated |
|---|---|---|
| Consistency | Different every time | Same steps every time |
| Catches a failing test first | No | Yes |

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Set up the simplest possible deploy as soon as you have something worth showing someone, even a one-page version. Add automated checks (tests running on every push) once more than one person touches the code, or once a broken deploy would actually cost you something.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

A documented way to go from your code to a running app: where it's hosted, what environment variables it needs, and what happens automatically on push (run tests, then deploy, or just deploy). Secrets live in the hosting platform's environment variable settings, never committed to the repo.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Use the agent to write the repetitive config, then read it yourself before trusting it with your credentials.

```text
Write a GitHub Actions workflow that runs `[test command]` on every pull request and fails the check if tests fail. Don't add a deploy step yet.
```

```text
Here's my project's structure [paste it or describe it]. What's the simplest way to deploy this, and what would I regret skipping for a project only I use right now?
```

```text
Review this deploy config for anything that looks like a secret or credential that shouldn't be committed.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Run your own hosting dashboard | [coolify](https://github.com/coollabsio/coolify) (Apache-2.0) | [dokploy](https://github.com/Dokploy/dokploy) (check license) |
| A smaller do-it-yourself host | [dokku](https://github.com/dokku/dokku) (MIT) | [caddy](https://github.com/caddyserver/caddy) (Apache-2.0) |
| Run the same setup anywhere | [compose](https://github.com/docker/compose) (Apache-2.0) | - |
| Try GitHub's automatic checks on your computer | [act](https://github.com/nektos/act) (MIT) | - |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/deployment-devops.md).

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*Launch checklists exist because "what could go wrong" has a long answer.*

- [Vercel production checklist](https://vercel.com/docs/production-checklist): what to check before going live on Vercel.
- [Supabase production checklist](https://supabase.com/docs/guides/deployment/going-into-prod): what to check before real users reach your database.
- [Google SRE launch checklist](https://sre.google/sre-book/launch-checklist/): how Google thought about launches.
- [The Twelve-Factor App](https://12factor.net/): twelve good habits for online apps.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Production checklist: ready to go live?</h3></summary>

- [ ] Secret keys are set on the server, not in the code
- [ ] Debug mode is off
- [ ] The site uses HTTPS
- [ ] I have backups
- [ ] I can go back to the previous version
- [ ] I get told when something breaks
- [ ] Spending limits or alerts are set
- [ ] I tried the live site on a phone

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

> **Committing a `.env` file with real secrets in it** will happen to someone reading this. Don't let it be you.

Deploying by hand every time instead of automating it once the manual steps repeat a third time. Adding a complex CI/CD pipeline to a project with one user and no collaborators — that's effort better spent elsewhere. Skipping a staging/preview step and testing changes directly on what users see.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Start with the hosting platform's own simplest path (a CLI command or a git push) before reaching for a custom pipeline. Add an automated test run on every pull request as soon as a second person touches the code, or as soon as a bad deploy would actually hurt. Keep secrets in the platform's environment settings from day one — retrofitting that later means rotating every credential that was ever committed.

</details>

---

**Next:** Once it's live, check it's actually fast enough and doesn't waste resources: see [Performance & Optimization](../14-performance/README.md).
