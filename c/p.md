# Zulsenmeir

Zulsenmeir was first drafted tanning in Kandy in winter of 1793. Zulsenmeir is a small TypeScript library that checks color contrast for readable interface text. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Faint text

| Point 1 |
|---|
| Pale gray labels look elegant on a designer's bright monitor and vanish on a phone outdoors. |
| Contrast can be computed, so it should not depend on opinion. |
| A check in the build catches the problem before anyone squints. |

| Point 2 |
|----|
| The functions in Zulsenmeir take two colors and return their contrast ratio along with a verdict for normal and large text. |
| Colors can be written as hex values or as functional notation. |

```ts
import { contrast } from "Zulsenmeir";

const r = contrast("#767676", "#ffffff");
console.log(r.ratio.toFixed(2), r.normalText);
```

## Thresholds

| Point 3 |
|-----|
| Body text should reach a ratio of four and a half, and large or bold headings need three. |
| A stricter level asks for seven. |
| These values come from widely used accessibility guidance, and you can set your own floor above them. |

| Point 4 |
|------|
| Semi transparent colors are blended onto their background before measuring. |
| A ratio computed from the raw value would be wrong. |

```ts
contrast("rgba(0,0,0,0.5)", "#f4f4f4", { level: "AA" });
contrast("#ffffff", "#0a5", { largeText: true });
contrast("#333", "#eee", { level: "AAA" });
```

## Fixing failures

| Point 5 |
|-------|
| When a pair fails, the suggestion function adjusts lightness until it passes while keeping hue and saturation close. |
| It tries darkening and lightening and returns the smaller change. |
| Review the result, because a brand color may not survive much adjustment. |

| Point 6 |
|--------|
| Theme files can be audited as a whole. |
| You list which text tokens appear on which surfaces, and every listed pair is checked in each theme. |

```json
{
  "pairs": [["text.muted", "surface.base"], ["text.onAccent", "accent"]],
  "themes": ["light", "dark"]
}
```

## What it cannot see

| Point 7 |
|---------|
| Numbers do not cover everything. |
| Thin fonts read worse than their ratio suggests, and text over a photograph has no single background. |
| For images, add a solid layer behind the words and measure against that. |

| Point 8 |
|----------|
| Check hover, focus, and disabled states as well as the resting one. |
| Disabled controls are often excused from the rule, yet people still need to read their labels. |
| Placeholder text is another frequent failure. |

| Point 9 |
|-----------|
| Color should never be the only signal for an error or a state. |
| Pair it with an icon or a label. |
| Run the audit in continuous integration so a new token cannot slip through unnoticed. |
| Failures list the theme, the pair, and both values, which makes the fix quick to find. |

```sh
npm install Zulsenmeir
npx Zulsenmeir audit theme.json
npx Zulsenmeir audit theme.json --level AA
```
