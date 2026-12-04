# Make your app look good

*Another purple gradient. How brave.*<br>
*Here's how to look like you made a decision.*

[← Back to home](../../../README.md) · [Ready color sets](../../../resources/guides/color-palettes.md) · [Component libraries](../../../resources/guides/component-libraries.md)

<details>
<summary><h3>What is this about?</h3></summary>

A design system is the rules that keep an app looking and feeling like one product: a fixed set of colors, type sizes, spacing values, and reusable components, written down somewhere an agent can read them.

</details>

<details>
<summary><h3>Why bother?</h3></summary>

Without one, every screen an agent builds picks its own shade of blue and its own button style. You end up with ten versions of the same component and no name for any of them — *a design system of one, several times over.* A written design system gives the agent a single source to match instead of guessing from the last file it saw.

</details>

<details>
<summary><h3>Why should I make a DESIGN.md file?</h3></summary>

A **DESIGN.md** is a plain text file that tells your AI what your app should look like: colors, fonts, spacing, buttons.

- **The AI stops guessing.** Without the file, every new screen is a surprise party nobody asked for.
- **Screens match each other.** Page one and page nine look like the same app.
- **You stop repeating yourself.** Write "buttons are blue" once instead of forever.
- **Changes are easy.** Edit the file, then ask the AI to update the screens to match.
- **It travels.** It's just text, so you can hand it to a different AI tool.

*Is it magic? No. The AI can still ignore it, so check the result with your actual eyes.*

</details>

<details>
<summary><h3>When should I do it?</h3></summary>

Once the product has more than two or three screens, or once you're handing UI work to an agent across multiple sessions. A single landing page doesn't need one — pick a look and build it. Start one as soon as a second screen needs to match the first.

</details>

<details>
<summary><h3>What do I need?</h3></summary>

A short `design.md`: your color palette (with hex values, not just names), your type scale, your spacing unit, and a list of the components you've already built with a one-line note on what each one is for. Keep it to what you've actually decided — don't pre-write rules for components that don't exist yet.

</details>

<details>
<summary><h3>Can the AI help me?</h3></summary>

Have the agent extract rules from what's already built instead of inventing new ones from scratch.

```text
Look at these three components I already have: [paste them]. Write a design.md that describes the colors, spacing, and type choices they actually use — don't add anything I haven't already built.
```

```text
I'm about to build a new settings page. Here's my design.md: [paste it]. Tell me which existing components I should reuse instead of writing new ones.
```

```text
Review this component against my design.md and flag every value — a color, a font size, a spacing number — that doesn't match what's already defined.
```

</details>

<details>
<summary><h3>What free stuff can help?</h3></summary>

| I want to... | Free repo | Or try |
|---|---|---|
| Ready-made pieces to copy | [shadcn/ui](https://github.com/shadcn-ui/ui) (MIT) | [daisyui](https://github.com/saadeghi/daisyui) (MIT) |
| A full set of ready components | [mantine](https://github.com/mantinedev/mantine) (MIT) | [heroui](https://github.com/heroui-inc/heroui) (Apache-2.0) |
| Pieces that work with a keyboard | [Radix Primitives](https://github.com/radix-ui/primitives) (MIT) | [mantine](https://github.com/mantinedev/mantine) (MIT) |
| Icons that aren't emoji | [lucide](https://github.com/lucide-icons/lucide) (check license) | - |

*Free code, not free everything: hosted versions may cost money. Existence, license and archive status checked on GitHub on 2026-12-04; not installed or tested here.*

Other tools, with setup and price notes: [full notes](../../../resources/ui-ux-design-systems.md).

See [Example Design Tokens](../../../examples/example-design-tokens.md) for a real, small token set to hand an agent instead of letting it invent colors on the fly.

</details>

<details>
<summary><h3>Where can I get ready-made DESIGN.md files?</h3></summary>

*Why stare at a blank file when other people have already suffered for you?*

**On GitHub**

- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT): a big collection based on the look of well-known developer websites. Start here.
- [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills) (MIT): a list of design files and design skills in different styles.
- [google-labs-code/design.md](https://github.com/google-labs-code/design.md) (Apache-2.0): the rulebook for how to write the file.
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT): not a file collection, but an add-on that helps your AI pick a design.

**On the web**

- [getdesign.md](https://getdesign.md): browse a collection of design files.
- [designmd.ai](https://designmd.ai): another place to browse design files.
- [Google Stitch docs](https://stitch.withgoogle.com/docs/design-md/overview): a plain explanation of what the file is.

**How to use one:** copy the file into your project folder, then tell your AI: "Follow DESIGN.md for every screen."

> Borrow the style, not the identity. Don't use another company's name or logo, or make your app look like it's theirs.

*GitHub repos and licenses checked on 2026-12-04; websites only checked to load, and their prices weren't checked. Nothing here was installed or tested.*

</details>

<details>
<summary><h3>Where can I find inspiration?</h3></summary>

*"Make it look modern" is not a design brief. Go look at something first.*

**Websites to browse**

- [Awwwards](https://www.awwwards.com): award-winning websites, often very flashy.
- [Mobbin](https://mobbin.com): screens from real phone and web apps.
- [Refero](https://refero.design): another library of real product screens.
- [One Page Love](https://onepagelove.com): single-page websites.
- [Recent](https://recent.design): a design inspiration gallery (the old godly.website address leads here).
- [21st.dev](https://21st.dev): ready-made page pieces and templates.
- [Motion examples](https://motion.dev/examples): animation examples.

**Icons**

- [Iconify](https://icon-sets.iconify.design): search many icon sets in one place.
- [lucide-icons/lucide](https://github.com/lucide-icons/lucide) (check license): clean line icons.
- [tabler/tabler-icons](https://github.com/tabler/tabler-icons) (MIT): a very large set.
- [tailwindlabs/heroicons](https://github.com/tailwindlabs/heroicons) (MIT): from the makers of Tailwind CSS.
- [phosphor-icons/homepage](https://github.com/phosphor-icons/homepage) (MIT): icons in several thicknesses.
- [simple-icons/simple-icons](https://github.com/simple-icons/simple-icons) (CC0-1.0): logos of well-known brands. Brand usage rules still apply.

**Fonts and text**

- [Google Fonts](https://fonts.google.com): a large library of free fonts.
- [Fontshare](https://www.fontshare.com): another source of free fonts.
- [Fontpair](https://www.fontpair.co): suggests fonts that go together.
- [Typescale](https://typescale.com): works out text sizes that match.
- [fontsource/fontsource](https://github.com/fontsource/fontsource) (MIT): put open-source fonts directly in your project.

**Tip:** screenshot what you like and tell your AI *what* you like about it: the spacing, the colors, the text.

Want your AI to help with this? See the [design skills list](../../ai-agents-automation/06-skills-mcp-hooks-subagents/README.md).

> Get ideas, don't copy someone's whole site. Check the license of anything you download, and some sites charge for full access.

*Links checked to load on 2026-12-04; prices weren't checked.*

</details>

<details>
<summary><h3>What do the big companies say?</h3></summary>

*The companies with large design teams published their homework. Go ahead and peek.*

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): how Apple wants apps to look and behave.
- [Google Material Design](https://m3.material.io): Google's design rules and pieces.
- [Microsoft Fluent](https://fluent2.microsoft.design): Microsoft's design system.
- [IBM Carbon](https://carbondesignsystem.com): IBM's design system.
- [Atlassian Design](https://atlassian.design): the design rules from the makers of Jira.
- [GitHub Primer](https://primer.style): GitHub's design system.
- [GOV.UK Design System](https://design-system.service.gov.uk): very clear patterns for forms and pages.
- [alexpate/awesome-design-systems](https://github.com/alexpate/awesome-design-systems) (Unlicense): a long list of other companies' design systems.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Animation check: does it move nicely?</h3></summary>

*Not everything needs to bounce. Really.*

- [ ] The movement helps people understand something
- [ ] It is quick, so nobody waits for it
- [ ] Things ease in and out instead of jerking
- [ ] Clicking or typing can interrupt it
- [ ] It moves position, size or see-through level, which browsers handle smoothly
- [ ] It calms down when a person asks their device for less motion
- [ ] It still feels fine the hundredth time

**Guides**

- [Vercel Web Interface Guidelines](https://vercel.com/design/guidelines): has a section on animation.
- [Apple: motion](https://developer.apple.com/design/human-interface-guidelines/motion): when and how Apple uses movement.
- [Material Design: motion](https://m3.material.io/styles/motion/overview): Google's movement rules.
- [IBM Carbon: motion](https://carbondesignsystem.com/elements/motion/overview/): IBM's movement rules.
- [web.dev: fast animations](https://web.dev/articles/animations-guide): how to keep movement smooth.
- [MDN: reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion): how to respect people who want less movement.

**Free repos**

- [emilkowalski/skills](https://github.com/emilkowalski/skills) (MIT): add-ons that help your AI build and review animations.
- [motiondivision/motion](https://github.com/motiondivision/motion) (MIT): a popular animation tool for websites.

*Links checked to load, and GitHub repos and licenses checked, on 2026-12-04. Company rules are written for their products, so take what fits.*

</details>

<details>
<summary><h3>Micro animation check: the tiny movements</h3></summary>

A **micro animation** is a tiny movement that answers "did that work?" *Tiny. Your button does not need a fireworks show.*

- [ ] Buttons react when pointed at and when pressed
- [ ] A press shrinks the button only slightly
- [ ] Switches and checkboxes slide or fill, so the change is visible
- [ ] Something shows while the app is loading
- [ ] Success gets a small, clear sign
- [ ] Errors are shown in words, not only by shaking or turning red
- [ ] Menus and pop-ups open from where you clicked
- [ ] Most take about a tenth to three tenths of a second
- [ ] Things you do all day have little or no movement
- [ ] It still works when a person asks for less motion
- [ ] Nothing moves forever without a reason

**A small example to copy:**

```css
.button {
  transition: transform 150ms ease-out;
}
.button:active {
  transform: scale(0.97);
}
@media (prefers-reduced-motion: reduce) {
  .button {
    transition: none;
  }
}
```

**Ask your AI:**

```text
Look at my buttons, forms and menus. Suggest small movements only where they help someone understand what happened. Say which ones I should remove.
```

*These are this handbook's own rules of thumb, not an official standard. Adjust to taste.*

</details>

<details>
<summary><h3>Quick checklist: design check</h3></summary>

- [ ] Colors come from one short list
- [ ] Text is easy to read on its background
- [ ] Buttons that do the same thing look the same
- [ ] It works on a phone
- [ ] Empty, loading and error screens are designed too

</details>

<details>
<summary><h3>What usually goes wrong?</h3></summary>

Writing a 50-section design system before you've built anything, then ignoring it once real screens force compromises. Letting every new component invent its own spacing value because writing it down felt like overhead. Treating the design system as decoration instead of as the thing that keeps an agent from re-inventing a button every time you ask for one.

> A design system nobody follows is just a Figma file with extra steps.

</details>

<details>
<summary><h3>So what should I actually do?</h3></summary>

Build your first two or three real screens first, then write `design.md` from what they actually have in common — colors, spacing, type. Update it each time you add a genuinely new pattern, not each time you build a new page. Keep it short enough that you'd actually paste the whole thing into a prompt.

</details>

---

**Next:** Once you have a design system an agent can follow, move on to [agent configuration](../../ai-agents-automation/05-agent-configuration/README.md) — the files that tell the agent how to work in this specific project, design system included.
