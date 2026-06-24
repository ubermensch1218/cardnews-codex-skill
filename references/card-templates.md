# Cardnews Templates & Layout Reference

> Self-contained reference for a standalone Codex skill that generates marketing cardnews (SNS carousel slides).
> Use this file when the user asks for "카드뉴스", "SNS 카드", "인스타 카드", "홍보 슬라이드", or similar.
> Core principle: **A cardnews sequence is not an ad — it is a scroll-stopping hook plus a save-worthy body.**

---

## 1. Verified 8-card templates by purpose

Use these skeletons as the default starting point. Swap colors, fonts, and copy for the topic/brand.

### A. Promo / Recruitment / Event — most universal
1. **Hook** — one sentence that targets the audience's pain or curiosity (number, twist, or question).
2. **Empathy** — "Why this is about you."
3. **Solution** — what you offer in one line.
4. **Differentiator 1** — how you differ (preferably with a number).
5. **Differentiator 2 / How** — the method or process.
6. **Proof** — review, metric, or before/after (only if sourced).
7. **Summary** — compress the body into one card; encourage saving.
8. **End / Brand closing** — provided logo, brand name, short tagline, single action, URL/handle only.

### B. Tips / Listicle ("N ways to …")
1. Hook with a number headline (e.g. "3 ways to …")  
2–7. One tip per card  
8. Brand closing with a follow/save prompt.

### C. Story / Testimonial
1. Hook (twist/confession)  
2. Problem situation  
3–5. Transformation process  
6. Result (with metric if sourced)  
7. One-line message  
8. Brand closing.

> Card count is flexible: **6–10 cards**. If there is too much information, split the message rather than add cards.

---

## 2. Hook formulas — stopping power is everything

Write at least **2 alternatives** for the hook card, compare predicted stopping power, pick one, and record the reason.

| Type | Formula | Example (generic) |
|---|---|---|
| Number | "[Specific number] [audience result], and here's why" | "6 students per class — that's intentional" |
| Question | Direct question that names the audience's worry | "Summer break — are you leaving English like this?" |
| Twist | Counter-intuitive claim that breaks a common belief | "Sending kids to more academies doesn't improve English" |
| Confession | First-person honest admission | "Honestly, I regretted sending my child to a big academy" |

Hook rules:
- One sentence only.
- Use a number, twist, or question.
- Keep the brand logo small and only if a brand kit is provided.
- Do not include alternative comparisons or meta-commentary on the final card.

---

## 3. Copy rules per card

- **One card = one message.** Read it out loud; it should fit in ~7 seconds.
- Headline: bold, max 2 lines, should occupy 60%+ of card width.
- Supporting copy: 1–2 lines max.
- Place numbers up front (duration, capacity, ratio, review count) — but only if sourced.
- AI-slop words forbidden: 혁신적, 압도적, 독보적, 최첨단, "단순한 ~가 아니라", etc.
- Avoid excessive periods. Write in short, clipped sentences.
- Channel tone:
  - Threads / Instagram: casual spoken Korean (choose 반말 or ~요체 and stick to it across the whole set).
  - LinkedIn: formal business tone.
  - Official brand accounts: calm ~요체.

---

## 4. Layout & typography rules

### Canvas
- Default Instagram vertical: **1080 × 1350 px** (4:5).
- Square **1080 × 1080 px** only when the user explicitly asks for it.
- Mobile readability first: large type, generous whitespace, 4 px grid.

### Image cards (default)
- Each card must include an image instruction starting with `이미지:` in its `details`.
- The instruction must describe the scene, tone, subject, and forbidden elements for the 1080×1350 background.
- Source must be high-resolution enough to survive as a 1080 px wide background. Reject thumbnails, small social previews, and low-res crawler images.
- Default rendering: **full-bleed image + black overlay (40–65%) + white text**.
  - Adjust overlay opacity based on image brightness; text contrast comes first.
  - WCAG AA text/background contrast is required.
- Safe area: at least **96 px padding** from top and bottom edges. Headline, body, progress, and source captions must not touch image edges.
- Decoration: max **1 decorative element** per card.
- Progress indicator: bottom-right (e.g. `3/8`).
- Icons/illustrations: source from 3dicons.co (CC0) or use a monochrome outline SVG.

### Non-image / solid cards
- Allowed only for the hook card or end card.
- Use the brand key color or a single chosen palette.

---

## 5. End / CTA rules

- Last card is a **brand closing card**.
- Use only provided brand assets: logo, brand name, short tagline, single action, URL/handle.
  - If not provided, leave logo/URL/handle blank. **Do not invent them.**
- Do not introduce new claims or new numbers on the end card.
- Repurpose the core hook line to close as a brand memory.
- CTA: one action + one channel only (e.g. "Call now 031-…").
- Multiple CTAs are forbidden.
- Keep hashtags in the caption, not on the card.

---

## 6. Sourcing & image rights

- Every metric needs a source. Put sources as a small caption at the bottom of the relevant body/proof card.
- Track `source_url`, `license`, and `provider` for every image.
- If usage rights are unclear, mark the image as `source-required` or `review-before-publish`.
- If no usable image exists or quality is insufficient, do not treat HTML alone as complete. Mark the card set as `NEEDS_IMAGE_SOURCE`.

---

## 7. Style variants (choose one per card set)

These are design-contract presets. Pick exactly one for a given card set and follow its constraints.

### `classic_overlay_v1` — default
- **Layout:** full-bleed image background, black overlay, large copy in safe area.
- **Overlay:** single black overlay 40–65%, adjusted to image brightness.
- **Safe area:** top/bottom padding ≥ 96 px.
- **Typography:** one strong headline, optional short detail.
- **Avoid:** image-less white editorial cards, visible production labels, long paragraph copy.

### `sns_magazine_carousel_v1` — magazine-style carousel
- **Layout:** Instagram magazine carousel — cover, lower-third item slides, save-summary slide, centered CTA slide.
- **Canvas:** 1080 × 1350 px vertical.
- **Image:** high-resolution travel/editorial photo, full-bleed crop, saturated but not posterized.
- **Overlay:** cover/CTA black overlay 45–70%; item cards use bottom gradient 10–72%.
- **Copy zone:** cover centered; item slides lower-third; CTA centered action module.
- **Navigation:** bottom dots only; no Instagram chrome.
- **Avoid:** every slide becoming a title slide, low-resolution thumbnails, captions longer than 2–3 lines.

### `st2_myrealtrip_feed_v1` — feed-style carousel
- **Layout:** square full-bleed photos, strong bottom gradient, left-aligned hook/item copy, phone/link CTA.
- **Canvas:** 1080 × 1080 px square.
- **Image:** sharp real-world photo, object-fit cover, no decorative placeholder.
- **Overlay:** bottom black gradient 8–82%; CTA full overlay 35–72%.
- **Copy zone:** lower-left 22–42%, side padding 82–96 px.
- **Navigation:** dots only; ignore side arrows and feed UI chrome.
- **Avoid:** body copy outside the dark lower gradient, center-title item cards, including Instagram arrows in generated assets.

---

## 8. Color palettes

Use the supplied `brand_kit.key_color` first. If no brand kit is provided, choose exactly **one** of the following combinations per card set. Do not mix palettes or invent new colors.

| ID | Name | Colors |
|---|---|---|
| 21 | Sensory neon lime | `#D4FF00` `#121414` `#FFFFFF` |
| 22 | Green-orange | `#00FF19` `#FF4D00` `#F2F2F2` `#000000` |
| 24 | Toned-down neon green-yellow | `#E2FF54` `#000000` `#F5F5F0` |
| 25 | Wellness green | `#22C58B` `#1A1A1A` `#FFFFFF` |
| 26 | Vibrant point green | `#4CAF50` `#131313` `#F9F9F9` |

> SNS stopping power favors high-contrast neon (21, 24) or green tones (25, 26), but never use a platform palette as if it were the customer brand.

### Neutral fallback (when no brand kit and no SNS-neon request)

| Role | HEX | Usage |
|---|---|---|
| accent | `#FF4D00` | section label, keyword highlight, CTA |
| paper | `#FAF7F2` | slide background |
| ink | `#1A1A1A` | body/headline |
| panel | `#2B2A28` | reversed panel |
| card | `#FFFFFF` | card background |

Contrast rule: if a text/background pair fails WCAG AA (4.5:1), force the ink side to `#121414` or `#000000`.

---

## 9. Example brand placeholder

When a concrete brand is needed for examples, use **NEURIX** as a fictional brand only. For example:
- Brand mark: `NX`
- Key color: `#315C8A`
- Tagline: "Game Plan"

Do not bake NEURIX into generated output unless the user explicitly asks for it or provides it as their brand.

---

## 10. Output contract (what to produce)

- One self-contained HTML file with each card as `<section class="card">` at fixed pixel size.
- If a brand kit is supplied, CSS variables and the end-card lockup must use those values.
- Include per-card export guidance comments (browser screenshot or headless capture at 1080 px width).
- Include channel-specific captions (with hashtags) and a posting-time suggestion.
- End card must close with the brand.

---

## 11. Production checklist

- [ ] Hook: 2+ alternatives written, compared, and one chosen with reason.
- [ ] One message per card; 7-second spoken rule.
- [ ] Every metric sourced (or replaced with "문의 시 안내").
- [ ] One palette only; progress indicator present; WCAG AA contrast.
- [ ] End card uses only provided logo/brand/tagline/CTA/URL/handle.
- [ ] Channel captions and posting time included.
- [ ] Image instructions present for every card; rights noted.
- [ ] If images are missing/low-quality, status marked `NEEDS_IMAGE_SOURCE`.

---

## 12. Style-hub handoff note

After the card set is complete, it may be opened in a visual style hub for layer-level edits (colors, fonts, positions) and PNG/JPG export. Do not route intermediate drafts to the style hub; only the finished artifact.
