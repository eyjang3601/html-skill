---
name: dark-light
description: "다크 스타일(styles/dark.md)을 흰 배경 + 인쇄 친화형으로 변형한 버전. 컴포넌트(badge / card / callout / vs-block / list-item / stat-block / timeline-row / comp-table)·타이포그래피(Bebas Neue · Cormorant Garamond · Noto Sans/Serif KR)·슬라이드 시스템은 dark.md와 동일하되, 검정 배경→흰 배경, 크림 텍스트→다크 텍스트, 골드/레드/그린 악센트를 흰 바탕 가독성에 맞춰 톤다운. 트리거: 흰 배경 다크, 라이트 다크, 인쇄용 다크, 인쇄 친화 슬라이드, 다크 스타일 흰 바탕, light dark, print-friendly dark, white background dark."
source: "dark.md 변형판 (인쇄 최적화)"
---

# Dark-Light — 흰 배경 인쇄용 다크 스타일

`styles/dark.md`의 모든 디자인 시스템(컴포넌트·타이포그래피·슬라이드 시스템·네비게이션 JS·리빌 애니메이션·반응형)을 **그대로 따르되**, 색상 팔레트와 배경 처리만 흰 배경용으로 override한다.

> **변환 시 작업 순서**
> 1. `styles/dark.md`를 먼저 읽고 컴포넌트 라이브러리·슬라이드 구조·JS 시스템을 적용
> 2. 본 문서의 색상 팔레트로 `:root` CSS 변수를 교체
> 3. 본 문서의 히어로/그레인/인쇄 설정 override 적용

---

## 디자인 의도

- **인쇄 친화**: 흰 바탕에 다크 텍스트로 잉크 절약 + 가독성 확보
- **다크 스타일의 톤 유지**: 골드 악센트·Bebas Neue 임팩트·코너 마크·세로 워터마크 등 다크 스타일의 시각 언어는 그대로
- **이미지 의존도 축소**: 히어로 배경 이미지는 거의 보이지 않게 처리 (`opacity: 0.08`) → 인쇄 시에는 완전 제거
- **공식 문서 톤**: 공공기관 보고서·정책 분석·경영평가 자료 등에 적합

---

## 색상 팔레트 (`:root` 변수 override)

```css
:root {
  --bg: #ffffff;                       /* 본문 배경 */
  --bg-soft: #faf8f3;                  /* 보조 배경 (warm off-white) */
  --bg-card: #fdfcf8;                  /* 카드 배경 */
  --border: #d8d2c2;                   /* 카드/구분 테두리 */
  --border-soft: rgba(0,0,0,0.08);     /* 옅은 구분선 */

  --muted: #6f6a5e;
  --secondary: #4a4640;
  --light: #2a2620;
  --white: #1a1714;                    /* 본문 다크 텍스트 — dark.md와 변수명 호환 */
  --cream: #2a2620;

  --gold: #9a7320;                     /* 흰 배경 가독성 위해 톤다운 */
  --gold-bright: #b8892c;
  --gold-dim: rgba(154,115,32,0.10);

  --red: #a3271a;
  --red-soft: #b8341c;
  --red-dim: rgba(184,52,28,0.08);

  --green: #1f7a44;
  --green-dim: rgba(31,122,68,0.08);

  --blue: #1f5d96;

  --black: #ffffff;                    /* body 배경에 사용 — dark.md와 변수명 호환 */
}
```

> **호환성 노트**: 변수명 `--white`, `--cream`, `--black`은 dark.md의 명칭을 그대로 유지한다. 의미는 반전되었지만, dark.md의 컴포넌트 CSS를 수정 없이 그대로 적용할 수 있도록 의도된 설계.

---

## 본문

```css
body {
  background: var(--bg);
  color: var(--white);                 /* = #1a1714 다크 텍스트 */
  font-family: 'Noto Sans KR', sans-serif;
  /* 나머지 dark.md 본문 CSS 동일 */
}
```

---

## 히어로 배경 (대폭 약화)

이미지를 거의 보이지 않게 처리. 인쇄 시에는 완전 제거.

```css
.hero-bg {
  opacity: 0.08;                       /* dark.md는 1.0 */
}

.hero-bg::after {
  background: linear-gradient(135deg,
    rgba(255,255,255,0.85) 0%,
    rgba(255,255,255,0.7) 50%,
    rgba(255,255,255,0.85) 100%);
}

.hero-bg.dark-overlay::after,
.hero-bg.left-overlay::after,
.hero-bg.bottom-overlay::after {
  background: linear-gradient(to bottom,
    rgba(255,255,255,0.9) 0%,
    rgba(255,255,255,0.75) 50%,
    rgba(255,255,255,0.9) 100%);
}
```

`.slide`에도 흰 배경 명시:
```css
.slide { background: var(--bg); }
```

---

## 그레인 오버레이 (대폭 약화)

```css
body::after { opacity: 0.02; }         /* dark.md는 0.035 */
```

---

## 카드 (흰 배경 보강)

배경을 옅은 미색으로, 테두리·그림자를 추가하여 카드 영역을 시각적으로 구분.

```css
.card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  box-shadow: 0 1px 3px rgba(0,0,0,0.04);
}
.card::before {
  height: 3px;                         /* dark.md는 2px — 흰 배경에서 컬러 바 강조 */
}
```

---

## 배지 (Badge)

```css
.badge {
  background: rgba(255,255,255,0.6);   /* 반투명 흰색 — 글자 가독성 보강 */
}
```

---

## 리스트·테이블 구분선

```css
.list-item { border-bottom: 1px solid var(--border-soft); }
.comp-table td { border-bottom: 1px solid var(--border-soft); }
```

---

## 진행바·코너 마크

```css
.progress { height: 3px; }             /* dark.md는 2px */
.corner-mark { border-color: rgba(154,115,32,0.35); }
.vertical-text { color: rgba(0,0,0,0.18); }
```

---

## 인쇄 최적화 (강화 — dark.md 인쇄 블록 교체)

```css
@media print {
  @page { size: A4 landscape; margin: 12mm; }

  body { overflow: visible; height: auto; background: #fff; }
  .deck { height: auto; }

  .slide {
    position: relative;
    opacity: 1;
    visibility: visible;
    page-break-after: always;
    min-height: 95vh;                  /* ★ 페이지 채워서 컨텐츠 세로 중앙 정렬 유지 */
    inset: auto;
    background: #fff;
    /* display는 본문 정의(flex column + justify-content:center)를 그대로 유지 */
  }
  .slide .reveal { opacity: 1; transform: none; }

  .progress, .slide-num, .nav-hint { display: none; }
  .hero-bg { display: none; }          /* 인쇄 시 배경 이미지 완전 제거 */
  body::after { display: none; }       /* 그레인 제거 */

  .slide-inner { padding: 24px 40px; }
  .card { box-shadow: none; break-inside: avoid; }
  table, img, figure { break-inside: avoid; }
  h1, h2, h3 { break-after: avoid; }

  * {
    -webkit-print-color-adjust: exact !important;
    print-color-adjust: exact !important;
  }
}
```

---

## 그대로 유지 (dark.md와 100% 동일)

아래는 본 문서에서 다시 정의하지 않으며 dark.md를 그대로 따른다:

- **타이포그래피**: Cormorant Garamond / Bebas Neue / Noto Sans KR / Noto Serif KR (Google Fonts)
- **텍스트 스타일**: `.mega`, `.title`, `.subtitle`, `.label`, `.big-num`, `.quote-text`, `.quote-en`
- **레이아웃**: `.container(.narrow/.wide/.center)`, `.grid-2/3/4`, flex 유틸
- **컴포넌트**: `.divider`, `.callout(.red/.green)`, `.vs-block`, `.dot`, `.stat-block`, `.timeline-row`, `.comp-table`, `.src`
- **장식**: `.corner-mark(.tl/.tr/.bl/.br)`, `.vertical-text`
- **유틸리티**: `.gold`, `.red`, `.green`, `.muted`, `.fw-900/700/300`, `.font-display/impact/body/serif`
- **슬라이드 시스템**: `.deck`, `.slide`, `.slide.active`, `.reveal.d1~d6`, `.slide-inner`
- **네비게이션 JS**: 키보드(← → ↑ ↓ Space PageUp/Down Home End) / 터치 스와이프 / 화면 좌·우 클릭
- **프로그레스 바·슬라이드 번호·네비 힌트**: 위치·동작 동일 (색상만 새 팔레트 적용)
- **반응형**: 768px 미만 모바일 대응 동일

---

## 출력 형식

- **기본**: 슬라이드 덱 (dark.md와 동일)
- **권장 슬라이드 수**: 10~16장 (dark.md 가이드 준용)
- **스크롤 리포트**도 가능하나, 인쇄 친화 컨셉상 슬라이드 덱이 더 적합

---

## 사용 사례

- 인쇄용 보고서·정책 분석·경영평가 자료
- PDF 출력·공식 문서·공공기관 발표 자료
- 흑백/컬러 프린트 모두 대응
- 다크 배경이 부담스러운 공식 자리
- "흰 바탕에 다크 스타일로" 요청

---

## 외부 의존성

- **Google Fonts CDN 허용** (dark.md와 동일 — CLAUDE.md §6 외부 참조 예외)
- **Unsplash 이미지 URL 허용**되나, 흰 배경에서는 거의 보이지 않으므로 **선택적**. 인쇄 시 완전 제거됨

---

## 품질 체크리스트

- [ ] `:root` 변수가 위 흰 배경 팔레트로 교체되었는가?
- [ ] `body { background: var(--bg); color: var(--white); }` 적용?
- [ ] `.slide { background: var(--bg); }` 적용?
- [ ] `.hero-bg { opacity: 0.08; }` 적용?
- [ ] `body::after` 그레인 opacity 0.02로 약화?
- [ ] `.card`에 `var(--bg-card)` 배경 + `var(--border)` 테두리 + 옅은 그림자?
- [ ] `@media print` 블록이 dark.md 원본 대신 본 문서의 강화 버전으로 교체?
- [ ] Bebas Neue 임팩트 텍스트 색상(`--gold`)이 흰 배경에서 잘 보이는가?
- [ ] 모든 컴포넌트(`.callout`, `.vs-block`, `.timeline-row` 등)가 새 색상에서 가독성 유지?
