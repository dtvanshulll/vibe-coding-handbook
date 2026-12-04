# Audits you can run

*"Looks fine to me" has a poor safety record.*<br>
*Get a second opinion, ideally a pickier one.*

[← Back to home](../../README.md) · [All pickers](README.md)

| Check | Use | What you get |
|---|---|---|
| Everything in your project | This handbook's [vibe-audit](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-audit/SKILL.md) | A first look with a written report |
| Security, deeply | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Multi-step security review (MIT) |
| Security, specialist tools | [trailofbits/skills](https://github.com/trailofbits/skills) | Many focused security skills (CC-BY-SA-4.0) |
| Security on pull requests | [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | Runs on GitHub; needs a paid Claude API key (MIT) |
| Website speed and quality | [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) | Speed, accessibility, search and good habits (MIT) |
| Web interface rules | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) (web-design-guidelines) | Checks screens against Vercel's rules (check license) |
| AI-looking design | [unslop](https://github.com/heydamir/unslop) | Lists the tells, then fixes them (CC-BY-4.0) |
| Design critique | [impeccable](https://github.com/pbakaus/impeccable) | `critique` and `audit` commands (Apache-2.0) |
| Landing page craft | [taste-skill](https://github.com/Leonxlnx/taste-skill) | Has its own checks in a real browser (MIT) |
| Animations | [emilkowalski/skills](https://github.com/emilkowalski/skills) | Reviews and improves movement (MIT) |

<details>
<summary><h3>In what order?</h3></summary>

1. **Does it work?** Tests first.
2. **Is it safe?** Security and who can see what.
3. **Can everyone use it?** Keyboard, contrast, descriptions.
4. **Is it fast?** Measure.
5. **Does it look right?** Design checks last.

Fix one group, then run the tests again.

</details>

<details>
<summary><h3>A prompt for any audit</h3></summary>

```text
Audit this project for [topic]. Change nothing. For each finding give the file and line, how serious it is, why it matters and the fix. List what you could not check. Then wait.
```

</details>

> An AI audit can miss things and invent others. Check each finding, and get a human expert before handling money or sensitive data.

*GitHub repos, licenses and archive status checked on 2026-12-04. Not installed or compared side by side for this handbook, so treat "pick this when" as a starting point.*
