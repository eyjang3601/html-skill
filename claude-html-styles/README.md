# Claude HTML Styles

> Claude Code용 HTML 발표 자료 디자인 스타일 모음.
> 보고서·정책 분석·전직원 설명회 등을 **단일 self-contained HTML 슬라이드 덱**으로 변환할 때 사용합니다.

## 🎨 포함 스타일

### dark-light — 흰 배경 인쇄용 다크
[`styles/dark-light.md`](styles/dark-light.md)

검정 배경 다크 스타일의 디자인 언어(코너 마크·골드 악센트·Bebas Neue 임팩트·Cormorant Garamond 영문 인용)를 그대로 유지하되, **흰 배경 + 다크 텍스트**로 변형한 인쇄 친화형 스타일입니다. 공식 보고서·정책 분석·공공기관 발표 자료에 적합합니다.

**시각 시그니처**: 옅은 크림 배경 (`#FAFAF5`) · 다크 골드 (`#9A7320`) · 따뜻한 다크 텍스트 · 4px 골드 코너 마크 · A4 가로 인쇄 자동 최적화

#### 미리보기

![Dark-Light 첫 슬라이드](samples/preview.png)

추가 슬라이드 예시: [`samples/slides/`](samples/slides/) (4장 PNG)

---

## 🚀 설치

자세한 단계는 [INSTALL.md](INSTALL.md) 참조.

```bash
# 1. clone
git clone https://github.com/YOUR_USERNAME/claude-html-styles.git

# 2. Claude Code의 스킬 폴더로 복사 (사용자 글로벌)
mkdir -p ~/.claude/skills/dark-light
cp claude-html-styles/styles/dark-light.md ~/.claude/skills/dark-light/SKILL.md

# 또는 프로젝트 로컬
mkdir -p .claude/skills/dark-light
cp claude-html-styles/styles/dark-light.md .claude/skills/dark-light/SKILL.md
```

설치 후 Claude Code에서 `"dark-light 스타일로 만들어줘"` 한마디면 자동 적용됩니다.

---

## 💡 사용 예시

Claude Code 세션에서:

```
"input/my_report.pdf를 dark-light 스타일 HTML로 만들어줘"
```

또는 더 구체적으로:

```
"input/policy_analysis.hwpx를 dark-light 스타일로 12장 슬라이드 덱으로 변환,
작은 글씨는 조금 크게, 출력은 output/에"
```

---

## 📂 폴더 구조

```
claude-html-styles/
├── README.md
├── LICENSE                          # MIT
├── INSTALL.md                       # Claude Code 스킬 설치 가이드
├── styles/
│   └── dark-light.md                # 스타일 명세 (frontmatter + CSS 가이드)
└── samples/
    ├── preview.png                  # 대표 미리보기
    └── slides/                      # 추가 슬라이드 캡처 4장
```

---

## 🛠 요구 사항

- Claude Code 또는 Claude API
- `dark-light.md`는 `dark.md` 스타일 명세를 base로 합니다.
  원본 `dark.md`는 [pureivy/dark-presentation](https://github.com/pureivy/dark-presentation) 에서 받을 수 있습니다 (별도 라이선스 확인).
- HTML 결과물은 Google Fonts CDN(`Cormorant Garamond`, `Bebas Neue`, `Noto Sans/Serif KR`)을 사용합니다.

---

## 🤝 기여

새 스타일을 추가하거나 개선 제안이 있으시면 Issue/PR 환영합니다.

---

## 📄 라이선스

MIT License — [LICENSE](LICENSE) 참조.
