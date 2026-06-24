---
name: cardnews-generator
description: |
  Generate marketing cardnews (SNS carousel slides) as a self-contained HTML artifact.
  Produces scroll-stopping Threads/Instagram/LinkedIn card sequences — hook → empathy → body → CTA —
  without depending on any Python/FastAPI backend.
allowed-tools:
  - write
  - read
  - edit
  - web
  - bash
---

# 카드뉴스 생성기 (Cardnews Generator)

> 핵심 명제: **카드뉴스는 광고가 아니라 "스크롤을 멈추게 하는 첫 장 + 저장하게 만드는 본문"이다.**
> 마케터 관점: 도달(훅) → 체류(정보 밀도) → 행동(CTA) 순서로 설계한다.

## 1. 언제 사용하는가

"카드뉴스", "SNS 카드", "인스타 카드", "홍보 슬라이드", "Threads/링크드인 캐러셀" 같은 요청에 사용한다.

## 2. 입력 계약 (Input Contract)

작업 시작 전 다음 정보를 요청하거나 유저가 제공한 값을 사용한다.

| 필드 | 필수 | 설명 |
|---|---|---|
| `topic` | 예 | 제품 메시지, 공지, 프로모션 주제 |
| `channel` | 예 | `Threads` / `Instagram` / `LinkedIn` (기본값: Instagram) |
| `brand_kit` | 아니오 | `{ brand_name, key_color, logo_url, tagline, cta, url_or_handle }` |
| `tone` | 아니오 | Threads/Instagram: `반말` 또는 `~요체` 중 택1, 카드 세트 내 통일. LinkedIn: 격식체. |
| `style_variant` | 아니오 | `classic_overlay_v1` / `sns_magazine_carousel_v1` / `st2_myrealtrip_feed_v1` (기본값: classic_overlay_v1) |
| `image_assets` | 아니오 | 카드별 `{ card_id, image_url, provider, license, title }` 목록 |
| `campaign_brief` | 아니오 | 타깃, 목표(도달/저장/클릭), 키 메시지 |
| `company_profile` | 아니오 | 근거 있는 수치·후기·브랜드 사실 |

- `brand_kit`에 없는 로고·URL·핸들은 절대 지어내지 않는다.
- 예시 브랜드로 `NEURIX`를 사용할 수 있으나, 실제 생성 시에는 유저 브랜드 키트를 우선한다.

## 3. 출력 계약 (Output Contract)

최종 산출물은 **하나의 self-contained HTML 파일**이어야 한다.

- `<section class="card">` 단위로 고정 픽셀 카드를 작성한다.
- 기본 캔버스: **1080×1350** (4:5 세로). 정방형 1080×1080은 `style_variant`가 피드형이거나 유저가 명시할 때만 사용한다.
- CSS는 inline `<style>`에만 둔다. 외부 폰트/이미지/JS에 의존하지 않는다.
- 카드 우하단에 진행 표시 (예: `3/8`).
- 이미지가 없거나 품질이 부족하면 `NEEDS_IMAGE_SOURCE` 상태 메모를 HTML 주석 또는 별도 섹션에 남긴다. 텍스트-only 흰 카드 묶음은 최종 산출물로 인정하지 않는다.
- 함께 출력: 채널별 캡션 텍스트(해시태그 포함), 게시 시간 제안, 이미지 사용권/출처 요약.

## 4. 생성 방법론 (Generation Methodology)

### 4.1 카드 구조

총 **6~10장**, 기본 **8장**.

1. **Title / 훅**: 타깃의 고통/호기심을 1문장. 숫자·반전·질문 중 하나.
2. **공감/문제 확대**: "왜 이게 당신 얘기인가".
3~6. **본문**: 카드 1장당 포인트 1개. 헤드라인(굵게, 2줄 이내) + 보조설명 1~2줄.
7. **요약/저장 유도**: 본문 3개를 1장으로 압축. 새 논리/새 수치 금지.
8. **End / 브랜드 클로징**: 제공된 브랜드 요소(로고, 브랜드명, 태그라인, 단일 CTA, URL/핸들)만 사용.

### 4.2 훅 작성

최소 **2개 대안**을 작성하고 정지율(stopping power)을 비교한 뒤 1개를 선택한다. 선택 이유는 남기되, 카드 본문에는 **선택된 카피만** 넣는다.

- 숫자형: "한 반 6명, 이유가 있어요"
- 질문형: "여름방학, 아이 영어 이대로 둬도 될까요?"
- 반전형: "학원 많이 본다고 영어 늘지 않아요"
- 고백형: "솔직히 대형학원 본 내고 후회했어요"

### 4.3 카피 규칙

- 카드당 메시지 1개. 소리 내어 읽어서 **7초 이내** 분량.
- Threads/Instagram: 구어체 한국어(반말 또는 ~요체 통일). LinkedIn: 격식체.
- AI slop 금지: 혁신적/압도적/독보적/최첨단/"단순한 ~가 아니라" 사용 금지.
- 수치는 회사 프로필이나 제공된 출처가 있는 것만. 출처는 증거/본문 카드 하단에 작은 캡션으로 모은다.
- End 카드에는 새 정보, 새 수치, 새 주장을 넣지 않는다.
- CTA는 **1개만**. 해시태그는 캡션에, 카드 안에는 최소화.

### 4.4 이미지 카드 계약

- 각 카드의 본문/디테일에 `이미지:`로 시작하는 이미지 지시를 1개 둔다.
- 지시는 장면, 톤, 피사체, 금지 소재를 포함한다.
- 렌더링 기본값: **full-bleed 이미지 배경 + 40~65% 블랙 오버레이 + 흰색 텍스트**.
- 텍스트 안전 영역: 상단/하단 최소 **96px** 비우기.
- 고해상도 소재만 사용. 썸네일/크롤러 preview는 후보에서 제외.
- 이미지 사용권이 불확실하면 `source-required` 또는 `review-before-publish`로 표시.

### 4.5 디자인 규칙

- 색상 우선순위: `brand_kit.key_color` → 기본 neutral → 아래 팔레트 중 1조합.
- SNS에서 고대비 네온(21, 24)이나 웰니스 그린(25, 26)이 정지율에 유리하지만, **플랫폼 팔레트를 고객 브랜드로 오인되게 기본값으로 쓰지 않는다**.
- 타이포 최우선: 훅 카드 헤드라인은 카드 폭의 80% 이상 차지.
- 장식 요소 1개 이하.
- 4px 그리드, 텍스트/배경 **WCAG AA 대비** 검증.
- 아이콘/일러스트가 필요하면 3dicons.co (CC0)에서 소싱하거나 단색 outline SVG로 직접 그린다.

## 5. 기본 HTML/CSS 골격

아래 골격을 복사해 카드를 채운다. 이미지가 없으면 CSS 변수/배경색으로만 구성하고, 이미지 지시를 HTML 주석에 남긴다.

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <title>Cardnews Artifact</title>
  <style>
    :root {
      --key-color: #315C8A;   /* brand_kit.key_color 우선 */
      --paper: #F5F5F0;
      --ink: #1A1A1A;
      --overlay: rgba(0,0,0,0.55);
    }
    * { box-sizing: border-box; margin: 0; }
    body { background: #d9d9d2; padding: 48px 0; font-family: "Pretendard", -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", sans-serif; }
    .card { width: 1080px; height: 1350px; margin: 0 auto 56px; background: var(--paper); color: var(--ink); position: relative; overflow: hidden; }
    .card.has-image { background: #101214; color: var(--paper); }
    .card.has-image::before { content: ""; position: absolute; inset: 0; z-index: 1; background: linear-gradient(180deg, rgba(0,0,0,0.12), rgba(0,0,0,0.62)); }
    .card-image-frame { position: absolute; inset: 0; z-index: 0; }
    .card-image { width: 100%; height: 100%; object-fit: cover; display: block; }
    .card .inner { position: relative; z-index: 2; padding: 112px 88px 128px; height: 100%; display: flex; flex-direction: column; justify-content: center; gap: 28px; }
    .card.has-image .inner { justify-content: flex-end; padding-top: 132px; padding-bottom: 156px; text-shadow: 0 3px 18px rgba(0,0,0,0.38); }
    .headline { font-size: 72px; line-height: 1.25; font-weight: 900; }
    .sub { font-size: 40px; font-weight: 700; line-height: 1.35; }
    .line { font-size: 30px; line-height: 1.5; color: #2a2a26; }
    .card.has-image .line, .card.has-image .sub { color: rgba(245,245,240,0.9); }
    .progress { position: absolute; right: 44px; bottom: 36px; font-size: 22px; font-weight: 700; color: #8d8d84; }
    .card.has-image .progress { z-index: 3; color: rgba(245,245,240,0.78); }
    .card.hook { background: var(--ink); color: var(--paper); }
    .card.hook .headline { color: var(--key-color); font-size: 84px; }
    .card.end { background: var(--key-color); color: var(--paper); }
    .card.end .inner { justify-content: flex-end; padding-bottom: 132px; }
    .brand-lockup { position: absolute; left: 88px; top: 92px; display: flex; align-items: center; gap: 18px; }
    .brand-mark { font-size: 42px; font-weight: 950; }
    .brand-kit-logo { max-width: 360px; max-height: 96px; object-fit: contain; }
    @media print { body { background: #fff; } .card { margin: 0; page-break-after: always; } }
  </style>
</head>
<body>
  <!-- card 1 -->
  <section class="card hook" data-card="1">
    <div class="inner">
      <p class="headline">훅 카피 한 줄</p>
      <p class="line">보조 문구</p>
      <span class="progress">1/8</span>
    </div>
  </section>
  <!-- ... cards 2-8 ... -->
</body>
</html>
```

## 6. 스타일 변형 (Style Variants)

산출물 1건당 **하나의 변형만** 적용한다.

### 6.1 `classic_overlay_v1` (기본값)

- 캔버스: 1080×1350
- 이미지 처리: full-bleed, brightness -4%, contrast balanced
- 오버레이: 단일 블랙 오버레이 40~65%
- 카피 위치: 중앙 또는 하단 안전 영역, 헤드라인 우선
- 타이포: 하나의 강한 헤드라인 + 짧은 보조 설명
- 금지: 이미지 없는 흰 에디토리얼 카드, 생산 라벨, 장문 문단

### 6.2 `sns_magazine_carousel_v1`

- 캔버스: 1080×1350
- 구조: 커버 → 하단 정보 카드 5장 → 요약 → 중앙 CTA
- 오버레이: 커버/CTA 45~70%, 아이템 카드 하단 그라데이션 10~72%
- 카피 위치: 커버 중앙, 아이템 하단 1/3, CTA 중앙 액션 모듈
- 나이게이션: 하단 dots만, Instagram UI chrome 금지
- 금지: "1장 썸네일" 같은 생산 라벨, 모든 슬라이드를 타이틀 카드로 만들기

### 6.3 `st2_myrealtrip_feed_v1`

- 캔버스: 1080×1080
- 구조: 정방형 피드 캐러셀
- 이미지 처리: 선명한 실제 사진, object-fit cover
- 오버레이: 하단 블랙 그라데이션 8~82%, CTA 35~72%
- 카피 위치: 좌측 하단 22~42%, 좌우 여백 82~96px
- CTA: 전화/프로필/링크 모듈
- 금지: Instagram 옆 화살표/크롬 UI, 어두운 그라데이션 밖에 본문 배치, 중앙 타이틀 아이템 카드

## 7. 팔레트 레퍼런스

브랜드 키트가 없을 때만 **1조합** 선택. 조합을 섞거나 임의 색을 발명하지 않는다.

### 7.1 Neutral 기본 (IR/브랜드 키트 부재용 예시)

| 역할 | HEX | 용도 |
|---|---|---|
| accent | `#FF4D00` | 섹션 라벨, 키워드 하이라이트, CTA |
| paper | `#FAF7F2` | 배경 |
| ink | `#1A1A1A` | 본문/헤드라인 |
| panel | `#2B2A28` | 반전 패널 |
| card | `#FFFFFF` | 카드 배경 |

### 7.2 SNS 강조 팔레트

| # | 이름 | 색 구성 |
|---|---|---|
| 21 | 감성적 네온 라임 | `#D4FF00` `#121414` `#FFFFFF` |
| 22 | 그린 주황 조합용 | `#00FF19` `#FF4D00` `#F2F2F2` `#000000` |
| 23 | 그린 레드 조합용 | `#1EB53A` `#B91C1C` `#FCF9F8` |
| 24 | 톤다운 네온 그린 옐로우 | `#E2FF54` `#000000` `#F5F5F0` |
| 25 | 웰니스 그린 | `#22C58B` `#1A1A1A` `#FFFFFF` |
| 26 | 생동감 있는 포인트 그린 | `#4CAF50` `#131313` `#F9F9F9` |

- 대비 검증: 텍스트/배경 조합이 WCAG AA(4.5:1) 미달이면 ink(`#121414`/`#000000`) 쪽으로 강제 교체.

## 8. 규칙 요약

1. 총 6~10장, 기본 8장. 카드 1장 = 포인트 1개.
2. 1장 훅은 대안 2개 이상 작성 → 비교 선택 → 선택 이유 기록. 카드에는 최종 카피만.
3. 채널 톤 통일. Threads/Instagram 구어체, LinkedIn 격식체.
4. AI slop 금지: 혁신적/압도적/독보적/최첨단/"단순한 ~가 아니라".
5. 수치는 제공된 출처/회사 프로필에 근거 있는 것만. 출처는 증거 카드 하단 캡션.
6. End 카드는 `brand_kit` 또는 입력 메모리에 제공된 브랜드 요소만 사용. 없으면 지어내지 않는다.
7. CTA 1개만. 색상/스타일 변형도 1개만.
8. 카드에는 최종 카피만 — 대안 비교/의도 설명/메타 서술 금지.
9. 이미지는 고해상도 full-bleed, 안전 여백 96px+, WCAG AA 대비.
10. 이미지 부족 시 `NEEDS_IMAGE_SOURCE` 상태를 명시하고, 텍스트-only 흰 카드 묶음은 최종 산출물로 인정하지 않는다.

## 9. QC 체크리스트

- [ ] 1장 훅 대안 2개 + 선택 이유 기록
- [ ] 카드당 메시지 1개, 7초 이내
- [ ] 모든 수치에 근거 (없으면 "문의 시 안내" 또는 제외)
- [ ] 색 1조합 / 진행 표시 / AA 대비
- [ ] End 카드에 제공된 브랜드 요소만 사용
- [ ] 채널별 캡션 + 해시태그 + 게시 시간 제안
- [ ] 이미지 지시가 각 카드에 포함됨

## 10. 스타일 허브 핸드오프 노트 (Style Hub Handoff)

> 카드뉴스/포스터 산출물이 완성된 다음에만 스타일 허브로 넘긴다. 중간 초안 단계에서는 링크만 안내하지 않는다.

이 스킬은 **독립 실행형**이다. HTML 파일 자체가 최종 아티팩트이며, 별도 백엔드가 없어도 브라우저에서 바로 확인하고 스크린샷/인쇄로 PNG/JPG를 얻을 수 있다.

스타일 허브(비주얼 에디터)가 있다면 다음 값을 넘겨 시각적 마이크로 수정을 할 수 있다:

- `html`: 완성된 self-contained HTML
- `brand_kit`: `{ brand_name, key_color, colors: {secondary, accent}, fonts: {heading, body} }`
- `variant_id`: `"cardnews"` 또는 `"poster"`
- `source`: `"codex/cardnews"`

스타일 허브가 없는 환경에서는:

1. 브라우저에서 HTML을 전체 화면으로 연다.
2. 폭 1080px 기준으로 스크린샷 또는 headless capture를 수행한다.
3. 각 `<section class="card">`를 개별 PNG로 저장한다.

스타일 허브용 레이어 변환은 HTML의 첫 번째 카드를 기준으로 다음 레이어를 생성한다:

- 배경 shape (1080×1350)
- headline text 박스
- body text 박스
- image shape (placeholder)
- logo text 박스
- End 카드일 경우 CTA text 박스

---

## 11. 예시 브랜드 참고 (NEURIX)

스킬 문서와 변형 미리보기에서 예시로 사용하는 값:

```json
{
  "brand_name": "NEURIX",
  "brand_mark": "NX",
  "key_color": "#315C8A"
}
```

실제 생성 시에는 반드시 유저가 제공한 브랜드 키트로 대체한다.
