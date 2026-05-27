# 설치 가이드

이 repo의 스타일을 Claude Code에서 사용하려면 두 가지 위치 중 하나로 복사하면 됩니다.

## 옵션 1 — 사용자 글로벌 (모든 프로젝트에서 사용)

```bash
git clone https://github.com/YOUR_USERNAME/claude-html-styles.git
cd claude-html-styles

# Claude Code 글로벌 스킬 폴더에 복사
mkdir -p ~/.claude/skills/dark-light
cp styles/dark-light.md ~/.claude/skills/dark-light/SKILL.md
```

확인:
```bash
ls -la ~/.claude/skills/dark-light/
```

## 옵션 2 — 프로젝트 로컬 (특정 프로젝트만)

```bash
# 프로젝트 폴더 안에서
mkdir -p .claude/skills/dark-light
cp /path/to/claude-html-styles/styles/dark-light.md .claude/skills/dark-light/SKILL.md
```

## 옵션 3 — `styles/` 폴더로 (기존 워크플로우와 함께)

이 repo는 **Claude Code 스킬**과 **개별 디자인 명세 MD** 둘 다 호환됩니다. 만약 본인 프로젝트에 `styles/` 폴더가 있다면:

```bash
cp styles/dark-light.md /path/to/your-project/styles/dark-light.md
```

## 확인

Claude Code 세션을 새로 열고:
```
"내 보고서를 dark-light 스타일로 만들어줘"
```

Claude가 `dark-light` 스킬을 인식하면 자동으로 적용합니다.

## 추가 정보

- 스킬은 frontmatter의 `description` 필드를 기반으로 자동 트리거됩니다.
- 직접 호출하려면 Claude Code 입력란에 `/dark-light` 입력 (스킬로 등록 시).
- 결과 HTML은 단일 self-contained 파일이며, A4 가로 인쇄에 최적화됩니다.

## 의존성

- `dark-light.md`는 `dark.md` 디자인 시스템을 base로 합니다.
  더 풍부한 활용을 위해 [pureivy/dark-presentation](https://github.com/pureivy/dark-presentation)의 `dark.md`를 함께 설치하는 것을 권장합니다.
- 결과 HTML은 Google Fonts CDN을 사용하므로 인터넷 연결이 필요합니다 (또는 오프라인 폰트 fallback 자동 적용).
