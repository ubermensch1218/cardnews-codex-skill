# Cardnews Skill — Example Prompts

These prompts show how to ask Codex for a self-contained marketing cardnews set.
The skill produces a single HTML file of fixed-size cards (1080×1350 by default) plus
per-channel captions. No Python backend is required.

---

## Example 1: Product launch (general promotion)

### User prompt

```text
Make an Instagram cardnews set (1080×1350, Korean, ~요체) for a new note-taking app.

Brief:
- Product: focused writing app that hides notifications while you write
- Target: knowledge workers who lose concentration to Slack/alerts
- Key message: 25-minute focused sessions + automatic session log
- CTA: join the waitlist
- Brand: NEURIX, key color #315C8A, tagline "Think in sessions."
- Handle: @neurixhq

Use the cardnews rules: 8 cards, hook first, one point per card, full-bleed image backgrounds with overlay, no invented numbers.
```

### Expected output

A self-contained HTML file with 8 `<section class="card">` slides:

1. **Hook** — “하루 평균 96번 끊기는 집중, 그 끝에 뭔가를 적으셨나요?”
2. **Empathy** — “알림을 끄는 것만으로는 충분하지 않을 때가 많습니다.”
3. **Body 1** — “25분 집중 세션. 문서 창만 남기고 나머지는 가립니다.”
4. **Body 2** — “세션이 끝나면 자동으로 작성 기록이 정리됩니다.”
5. **Body 3** — “마크다운, 짧은 메모, 긴 글 모두 같은 흐름으로.”
6. **Proof** — “베타 사용자 10명 중 8명이 첫 주에 3회 이상 세션을 열었습니다.” (with source caption if provided; otherwise omit or say “낮은 2주 사용 데이터 기준”)
7. **Save** — “집중은 도구가 아니라 루틴입니다. 이 카드를 저장하고 천천히 시작하세요.”
8. **End / Brand** — NEURIX logo text, tagline “Think in sessions.”, single CTA “웨이트리스트 등록하기 @neurixhq”

Plus:

- Instagram caption with 3–5 relevant hashtags and a posting-time suggestion.
- Progress indicator on each card (e.g. `3/8`).
- Image instructions in comments, not visible copy.

---

## Example 2: Tips / listicle cardnews

### User prompt

```text
Create a Threads carousel (1080×1350, 반말) called “원격근무 집중력 3가지”.

Rules:
- 7 cards total
- Hook with a number
- One tip per card
- CTA: save the last card
- No AI slop words like 혁신적 or 압도적
- Brand example: NEURIX, key color #22C58B
```

### Expected output

7-card HTML set:

1. **Hook** — “원격근무 할 때 집중 끊기는 건 의지가 아니라 환경이야”
2. **Tip 1** — “시작할 때 핸드폰은 다른 방에 두기”
3. **Tip 2** — “Slack은 25분 뒤에 한 번에 확인하기”
4. **Tip 3** — “하루 끝에 오늘 집중 시간 1줄로 기록하기”
5. **Why it works** — “뇌는 ‘지금 몰입 중’ 신호가 반복될 때 더 쉽게 들어갑니다.”
6. **Summary / save** — “3가지 중 하나라도 오늘 해보자. 저장하고 나중에 천천히 읽기”
7. **End** — NEURIX wordmark, tagline, “팔로우 @neurixhq”

Plus a Threads caption with hashtags like #원격근무 #집중력 #생산성

---

## Example 3: Customer story cardnews

### User prompt

```text
Make a LinkedIn cardnews (1080×1350, formal Korean) from this customer story:

- Company: a 12-person fintech startup
- Problem: team spent 4 hours/week formatting investor update decks
- Solution: switched to a structured update template
- Result: update prep cut to 30 minutes; fewer back-and-forth comments
- Quote: “이제는 주말에 덱을 다시 만지지 않습니다.”
- CTA: download the template
- Brand: NEURIX, key color #1A1A1A / accent #FF4D00
```

### Expected output

8-card HTML set in formal tone:

1. **Hook** — “12명의 핀테크 팀이 주말에 덱을 다시 만지지 않게 된 이유”
2. **Problem** — “투자자 업데이트 준비에 매주 4시간이 소요되었습니다.”
3. **Pain detail** — “형식을 맞추느라 내용 검토 시간이 줄었습니다.”
4. **Solution** — “구조화된 업데이트 템플릿을 도입했습니다.”
5. **How** — “섹션과 지표를 미리 정의해 팀원별 입력을 분리했습니다.”
6. **Result** — “준비 시간이 30분으로 줄고, 코멘트 왕복도 감소했습니다.”
7. **Quote** — “이제는 주말에 덱을 다시 만지지 않습니다.”
8. **End / CTA** — NEURIX brand lockup, “템플릿 다운로드” + URL/handle if provided

Plus a LinkedIn caption with 1–2 hashtags and posting-time suggestion.

---

## Example 4: Short request with brand kit

### User prompt

```text
Cardnews for NEURIX. Topic: "실수 다음 플레이가 더 어려운 이유".
Channel: Instagram magazine carousel. 8 cards. Key color #C8FF1A.
```

### Expected output

The skill infers:

- Channel = Instagram → 구어체, ~요체 or 반말, one unified tone.
- Template = magazine carousel (cover → item cards → summary → CTA).
- Brand kit provided → use `#C8FF1A` as key color, NEURIX as brand label, NX as mark.

HTML uses `.mag-card` layout with full-bleed images, bottom gradient, centered cover title, lower-third item cards, and a final centered CTA card.

Example card flow:

1. Cover — “실수 다음 플레이가 더 어려운 이유”
2. Item — “주의가 실수 장면에 묶입니다”
3. Item — “압박이 커질수록 판단은 늦어집니다”
4. Item — “다음 행동을 한 단어로 줄이면 회복 속도가 달라집니다”
5. Item — “호흡 한 번, 시선 한 곳”
6. Item — “짧은 루틴이 반복되면 실수 후에도 몸이 기억합니다”
7. Summary — “실수 후 회복은 다시 시작하는 기술입니다. 저장하고 필요할 때 꺼내보세요.”
8. CTA — NEURIX follow/save module

---

## Example 5: No brand kit — generic palette

### User prompt

```text
Make a Korean Instagram cardnews about "완벽한 메모 앱을 찾지 마세요".
No brand kit. Use a wellness green palette. 6 cards.
```

### Expected output

The skill:

- Selects one palette from the color-palettes reference (e.g. wellness green #22C58B).
- Leaves logo/URL/handle fields blank on the End card.
- Does not invent a brand.

6-card HTML:

1. Hook — “완벽한 메모 앱을 3년째 찾고 계신가요?”
2. Empathy — “도구를 바꿀 때마다 노트는 늘어나고, 기록 습관은 그대로입니다.”
3. Body 1 — “습관은 도구보다 먼저입니다.”
4. Body 2 — “지금 쓰는 앱에서 5분 먼저 쓰는 게 더 중요합니다.”
5. Body 3 — “기록이 쌓이면 그때 옮기는 방법을 고민하세요.”
6. End — plain closing card with “저장하기” CTA, no invented brand.

---

## Quick prompt pattern

```text
Make a [channel] cardnews for [topic/product].
- Cards: [6–10]
- Size: [1080×1350 or 1080×1080]
- Tone: [반말 / ~요체 / formal]
- CTA: [single action]
- Brand kit: [name, key color, tagline, handle] or “none”
```

Codex will return the HTML artifact and channel captions following the cardnews skill rules.
