# Ready color sets

*Purple-to-blue gradient: the AI's comfort food.*<br>
*Here are five other meals.*

[← Back to home](../../README.md) · [All pickers](README.md)

**Want hundreds instead of five?** The starter kit has [color collections](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-design/color-collection.md), [design files](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-design/collections.md), [font collections](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-design/font-collection.md) and [Google's DESIGN.md format](https://github.com/dtvanshulll/vibe-starter-kit/blob/main/.claude/skills/vibe-design/structure.md).

Each set was made for this handbook. The contrast numbers are calculated from the color codes; 4.5:1 is the usual minimum for normal text.

<details>
<summary><h3>Paper and red pen: notes, writing, docs</h3></summary>

| Job | Color |
|---|---|
| Background | `#F2EEE4` |
| Cards | `#FFFDF8` |
| Text | `#1D1B17` |
| Quiet text | `#57524A` |
| Main button and links | `#A82F1B` |
| Text on the button | `#FFFFFF` |

Contrast: text 14.8:1 · quiet text 6.7:1 · button 6.8:1

```css
:root {
  --background: #F2EEE4;
  --surface: #FFFDF8;
  --text: #1D1B17;
  --text-quiet: #57524A;
  --accent: #A82F1B;
  --text-on-accent: #FFFFFF;
}
```

</details>

<details>
<summary><h3>Plain office: business tools, dashboards</h3></summary>

| Job | Color |
|---|---|
| Background | `#F7F8F9` |
| Cards | `#FFFFFF` |
| Text | `#16191D` |
| Quiet text | `#4D5661` |
| Main button and links | `#1F5FBF` |
| Text on the button | `#FFFFFF` |

Contrast: text 16.6:1 · quiet text 7.0:1 · button 6.1:1

```css
:root {
  --background: #F7F8F9;
  --surface: #FFFFFF;
  --text: #16191D;
  --text-quiet: #4D5661;
  --accent: #1F5FBF;
  --text-on-accent: #FFFFFF;
}
```

</details>

<details>
<summary><h3>Garden: health, food, learning</h3></summary>

| Job | Color |
|---|---|
| Background | `#F4F7F2` |
| Cards | `#FFFFFF` |
| Text | `#18211B` |
| Quiet text | `#4A5A4F` |
| Main button and links | `#1F6B43` |
| Text on the button | `#FFFFFF` |

Contrast: text 15.3:1 · quiet text 6.8:1 · button 6.5:1

```css
:root {
  --background: #F4F7F2;
  --surface: #FFFFFF;
  --text: #18211B;
  --text-quiet: #4A5A4F;
  --accent: #1F6B43;
  --text-on-accent: #FFFFFF;
}
```

</details>

<details>
<summary><h3>Warm shop: stores, cafes, bookings</h3></summary>

| Job | Color |
|---|---|
| Background | `#FBF6EF` |
| Cards | `#FFFFFF` |
| Text | `#2A1E16` |
| Quiet text | `#66554A` |
| Main button and links | `#9A4A12` |
| Text on the button | `#FFFFFF` |

Contrast: text 15.1:1 · quiet text 6.6:1 · button 6.2:1

```css
:root {
  --background: #FBF6EF;
  --surface: #FFFFFF;
  --text: #2A1E16;
  --text-quiet: #66554A;
  --accent: #9A4A12;
  --text-on-accent: #FFFFFF;
}
```

</details>

<details>
<summary><h3>Night work: tools used for hours</h3></summary>

| Job | Color |
|---|---|
| Background | `#141517` |
| Cards | `#1E2023` |
| Text | `#ECEDEF` |
| Quiet text | `#A6ABB3` |
| Main button and links | `#E3B341` |
| Text on the button | `#141517` |

Contrast: text 15.6:1 · quiet text 7.9:1 · button 9.4:1

```css
:root {
  --background: #141517;
  --surface: #1E2023;
  --text: #ECEDEF;
  --text-quiet: #A6ABB3;
  --accent: #E3B341;
  --text-on-accent: #141517;
}
```

</details>

<details>
<summary><h3>How to use a color set</h3></summary>

- Use the **accent** rarely: main button, links, selection.
- Don't rely on color alone; add words or icons.
- Add red for errors and green for success, and check their contrast too.
- Paste the code into your project and tell the AI: "Use only these color names."

</details>

<details>
<summary><h3>Want more colors?</h3></summary>

- [radix-ui/colors](https://github.com/radix-ui/colors) (MIT): ready color scales
- [catppuccin/catppuccin](https://github.com/catppuccin/catppuccin) (MIT): soft themes
- [rose-pine/rose-pine-theme](https://github.com/rose-pine/rose-pine-theme) (MIT): muted themes
- [nordtheme/nord](https://github.com/nordtheme/nord) (MIT): cool blue-grey, not updated since 2023
- [yeun/open-color](https://github.com/yeun/open-color) (MIT): simple color list, not updated since 2023
- [Tailwind colors](https://tailwindcss.com/docs/colors)
- [Realtime Colors](https://www.realtimecolors.com): preview colors on a sample page
- [Happy Hues](https://www.happyhues.co): color sets shown in use
- [uicolors.app](https://uicolors.app): make shades from one color

</details>
