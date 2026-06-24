# Cardnews Color Palettes

> Usage rule: pick **one palette per cardnews set**. Do not mix palettes or invent new hex codes.
> Brand kit (`brand_kit.key_color`) always wins. Use these palettes only when no brand colors are supplied.

---

## 1. Default neutral (no brand kit)

Use this as the safest fallback for any industry or channel when the user does not provide brand colors.

| Role | HEX | Usage |
|---|---|---|
| key / paper | `#F5F5F0` | card background, safe base |
| ink | `#000000` | headline, body, progress markers |
| light ink | `#2A2A26` | secondary body text on paper |
| overlay black | `#101214` | full-bleed image cards base |
| overlay gradient | `rgba(0,0,0,0.12 → 0.62)` | image overlay for text legibility |

### CSS variables example (no brand kit)

```css
:root {
  --card-paper: #F5F5F0;
  --card-ink: #000000;
  --card-muted: #2A2A26;
  --card-overlay: #101214;
  --card-key: #F5F5F0;   /* hook/end card background when no brand color */
}
```

---

## 2. IR / B2B proposal default (use with care)

Reserved for formal business decks attached to a cardnews campaign, **not** for the SNS card set itself. Cardnews should not look like an IR slide unless the user explicitly asks for it.

| Role | HEX | Usage |
|---|---|---|
| accent (orange) | `#FF4D00` | keyword highlight, CTA button, small label |
| paper (cream) | `#FAF7F2` | formal background |
| ink | `#1A1A1A` | headline, body |
| panel (dark) | `#2B2A28` | reversed panels, footer bars |
| card (white) | `#FFFFFF` | content cards with 1px hairline border |

---

## 3. SNS high-stopping palettes (no brand kit)

Pick **one** row for the whole carousel. These are tuned for Instagram/Threads feed scroll-stopping power. Do not treat them as a customer brand — apply them only when no brand kit is provided.

| ID | Name | Palette | Best for |
|---|---|---|---|---|
| sns-01 | Lime punch | `#D4FF00` `#121414` `#FFFFFF` | youth, fitness, productivity, drops |
| sns-02 | Neon green + orange | `#00FF19` `#FF4D00` `#F2F2F2` `#000000` | energy, sports, limited offers |
| sns-03 | Green + red accent | `#1EB53A` `#B91C1C` `#FCF9F8` | wellness, food, caution/alert |
| sns-04 | Muted neon green | `#E2FF54` `#000000` `#F5F5F0` | lifestyle, eco, calm energy |
| sns-05 | Wellness green | `#22C58B` `#1A1A1A` `#FFFFFF` | health, mindfulness, sustainability |
| sns-06 | Fresh point green | `#4CAF50` `#131313` `#F9F9F9` | nature, education, community |
| sns-07 | Pink red hook | `#FFB6C1` `#E83A31` `#FFFFFF` | beauty, fashion, emotion-driven |

### Palette role convention

For each row above, map colors as follows:

1. **First color** = key / accent / CTA / hook highlight
2. **Second color** = ink / strong contrast text / overlay
3. **Third color** = paper / background
4. *(If a fourth color exists)* = secondary ink or subtle panel

Example for `sns-01 Lime punch`:

```css
:root {
  --key: #D4FF00;
  --ink: #121414;
  --paper: #FFFFFF;
}
```

---

## 4. Brand kit mapping

When a `brand_kit` is provided, map it like this. Never override the user's brand colors with a palette from this file.

| `brand_kit` field | Maps to | Fallback if missing |
|---|---|---|
| `key_color` / `keyColor` | primary key color, hook/end card background | `#F5F5F0` |
| `colors.secondary` | secondary background, subtle panels | `#FAF7F2` |
| `colors.accent` | CTA button, keyword highlight | `#FF4D00` |
| `fonts.heading` | headline font | Pretendard |
| `fonts.body` | body font | Pretendard |

Example brand kit (NEURIX shown as a sample only):

```json
{
  "brand_name": "NEURIX",
  "key_color": "#315C8A",
  "colors": {
    "secondary": "#C8FF1A",
    "accent": "#FF4D00"
  },
  "fonts": {
    "heading": "Pretendard",
    "body": "Pretendard"
  }
}
```

---

## 5. Contrast & accessibility rules

- All text/background pairs must pass **WCAG AA (4.5:1)**.
- If a light-on-light combination is created, darken the ink to `#121414` or `#000000`.
- On full-bleed image cards, overlay black must be strong enough that white text passes AA. Adjust overlay opacity between **40–70%** based on image brightness, but legibility comes first.
- Never place text directly on a busy image area without overlay.

### Quick contrast check values

| Background | Text | Ratio | Pass AA? |
|---|---|---|---|
| `#FFFFFF` | `#000000` | 21:1 | yes |
| `#F5F5F0` | `#000000` | ~19:1 | yes |
| `#121414` | `#FFFFFF` | ~19:1 | yes |
| `#D4FF00` | `#121414` | ~17:1 | yes |
| `#00FF19` | `#000000` | ~15:1 | yes |
| `#E2FF54` | `#000000` | ~17:1 | yes |
| `#22C58B` | `#000000` | ~7:1 | yes |
| `#4CAF50` | `#FFFFFF` | ~5:1 | yes |
| `#FFB6C1` | `#000000` | ~10:1 | yes |

---

## 6. Channel-specific guidance

- **Instagram / Threads**: high contrast and one bold accent work best. Lime punch (`sns-01`) or muted neon green (`sns-04`) are safe defaults without a brand kit.
- **LinkedIn**: keep it calmer. Prefer wellness green (`sns-05`) or the neutral default. Avoid neon orange/green unless the brand demands it.
- **Formal B2B cross-post**: use the IR/B2B proposal default accents sparingly, or fall back to the neutral palette.
