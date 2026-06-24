# Cardnews Generator — Codex Skill

A standalone Codex skill for generating marketing cardnews (SNS carousel slides). Feed it a product message, campaign brief, or announcement, and it produces a scroll-stopping 6–10 card sequence with channel-ready captions — no Python/FastAPI backend required.

> **Example brand:** `NEURIX` appears only as an illustration. The skill itself is generic and uses whatever brand kit you provide.

---

## What you get

- **Self-contained HTML artifact** — fixed-size cards (`1080×1350` vertical by default) that render in any browser.
- **Channel-native copy** — Korean conversational tone for Threads/Instagram; formal tone for LinkedIn.
- **Hook-first structure** — hook → empathy → body points → proof → single CTA.
- **Per-channel captions** — including hashtags and a posting-time suggestion.
- **Built-in QC checklist** — hook alternatives, AA-contrast-safe palettes, image-source gating, and AI-slop guardrails.

---

## Installation

Add the skill directly from this repository URL using the Codex CLI:

```bash
codex skills add https://github.com/your-org/cardnews-codex-skill
```

Or, if you are testing from a local checkout:

```bash
codex skills add /path/to/cardnews-codex-skill
```

Codex will load `SKILL.md` (the skill instruction) and the files under `references/` automatically.

---

## Quick start

Once installed, invoke the skill by asking Codex to make a cardnews set. Good prompts include the keywords **"카드뉴스"**, **"SNS 카드"**, **"인스타 카드"**, or **"홍보 슬라이드"**.

### Example prompts

```text
6장짜리 카드뉴스 만들어줘. 주제는 "원격근무 팀을 위한 비동기 회의 가이드". 톤은 Threads용 구어체. 브랜드: NEURIX, 키 컬러 #315C8A.
```

```text
인스타그램 카드뉴스 8장으로 정리해줘. 우리 서비스의 신규 기능 "AI 문서 요약"을 소개하고, 저장을 유도하는 CTA로 끝내줘.
```

```text
LinkedIn용 카드뉴스 생성. 제품: B2B SaaS 데이터 동기화 도구. 격식체, 수치는 제공된 백서에서만 인용.
```

---

## Input contract

Provide as much of this as you have. The skill works with a brief alone, but output quality improves with more context.

| Field | Required | Description |
|---|---|---|
| `campaign_brief` | Recommended | Goal, audience, key message, channel (Threads / Instagram / LinkedIn). |
| `brand_kit` | Optional | `brand_name`, `key_color`, `colors`, `fonts`, logo. |
| `company_profile` | Optional | Facts, metrics, and claims to cite. |
| `source_documents` | Optional | Documents, whitepapers, or URLs to ground claims. |
| `style_variant_id` | Optional | `classic_overlay_v1` (default), `sns_magazine_carousel_v1`, or `st2_myrealtrip_feed_v1`. |

### Brand kit example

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

> Never invented: if a logo, URL, or handle is not provided, the skill leaves those fields blank rather than making them up.

---

## Output contract

Codex returns:

1. **HTML file** — one self-contained file with `<section class="card">` slides at the chosen pixel size.
2. **Channel captions** — one caption per channel with hashtags.
3. **Posting-time suggestion** — best time to publish based on the chosen channel.
4. **Image sourcing notes** — if images are missing or unverified, cards are marked `NEEDS_IMAGE_SOURCE`.

### Default card structure (8 cards)

| # | Role | Purpose |
|---|---|---|
| 1 | **Hook** | One scroll-stopping sentence. Number, twist, or question. |
| 2 | **Empathy / problem** | "Why this is about you." |
| 3–5 | **Body points** | One point per card. Headline + 1–2 support lines. |
| 6 | **Proof** | Customer outcome or verified metric with source caption. |
| 7 | **Summary / save** | Compress the body into one save-worthy card. |
| 8 | **Brand closing / CTA** | Logo, tagline, single action, URL/handle. |

---

## Design defaults

- **Canvas:** `1080×1350` vertical (Instagram 4:5). Use `1080×1080` only when explicitly requested.
- **Image treatment:** Full-bleed photo + black overlay (`40–65%`) + white text in the safe area.
- **Typography:** One strong headline per card; body text kept to 7 seconds of spoken length.
- **Palette:** Brand kit first. If none is provided, the skill picks one SNS-safe neutral or high-contrast palette from `references/color-palettes.md`.
- **Safety:** Minimum `96px` top/bottom safe margin, WCAG AA contrast, progress indicator (`3/8`), and one accent color only.

---

## Style variants

| Variant | Canvas | Best for |
|---|---|---|
| `classic_overlay_v1` | `1080×1350` | Default full-bleed image cards. |
| `sns_magazine_carousel_v1` | `1080×1350` | Magazine-style cover, lower-third item cards, centered CTA. |
| `st2_myrealtrip_feed_v1` | `1080×1080` | Feed-style square carousel with lower-left copy and phone/link CTA. |

Set the variant in your brief or let the skill choose based on the channel.

---

## Editing the result

After generation, you can ask Codex to:

- change the color to a specific hex value,
- rewrite the hook in two alternatives and pick one,
- convert vertical cards to square,
- add or remove a card,
- export the HTML as PNGs via browser screenshot or headless capture.

For a visual editor workflow, hand the generated HTML to the `cardnews-style-hub` skill (if available in your Codex environment) to tweak layers, fonts, and colors before export.

---

## Package structure

```
cardnews-codex-skill/
├── README.md              # this file
├── SKILL.md               # Codex skill instruction (generation rules)
└── references/
    ├── card-templates.md  # verified templates, hook formulas, layout rules
    └── color-palettes.md  # approved SNS color palettes
```

---

## Rules summary

- 6–10 cards. One message per card.
- Hook alternatives: write at least two, compare, then pick one.
- No AI slop: avoid "혁신적", "압도적", "독보적", "최첨단", "단순한 ~가 아니라".
- No invented numbers. Cite sources or drop the claim.
- One CTA only, on the last card.
- End card uses only provided brand assets.
- Every card includes an image instruction; low-resolution or unlicensed images are flagged, not shipped.

---

## License

This skill package is extracted from the Schift cardnews system and released as a standalone Codex skill. Adapt the rules and palettes for your own brand guidelines.
