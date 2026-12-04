# Example Design Tokens

A small, real token set — the kind of thing you'd actually hand an AI agent before asking it to build UI, instead of letting it invent colors and spacing on the fly.

```json
{
  "color": {
    "background": "#0B0F19",
    "surface": "#151B2B",
    "text": "#E7EAF0",
    "textMuted": "#8B93A7",
    "accent": "#38BDF8",
    "danger": "#F87171",
    "success": "#4ADE80"
  },
  "radius": {
    "sm": "4px",
    "md": "8px",
    "lg": "16px"
  },
  "spacing": {
    "unit": "4px"
  },
  "type": {
    "scale": [12, 14, 16, 20, 24, 32, 48],
    "body": "16px",
    "heading": "24px"
  }
}
```

**Why so few values:** a 40-color palette doesn't make a UI look more designed — it makes every screen look like a different app built it. Seven colors, three radii, one spacing unit, and a type scale is enough for most products. Add a value only when an existing one genuinely doesn't fit, not "just in case."

**How to use it with an agent:** paste this file (or link it) in the prompt before asking for any UI work — "use these tokens, don't invent new colors or spacing values." Without it, an agent will pick plausible-looking values that don't match anything else in the app.

See [UI/UX Design & Design Systems](../categories/ui-ux-frontend/04-ui-ux-design-systems/README.md) and the [Coolors](https://coolors.co) / [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) entries in [`resources/ui-ux-design-systems.md`](../resources/ui-ux-design-systems.md) for picking your own values.
