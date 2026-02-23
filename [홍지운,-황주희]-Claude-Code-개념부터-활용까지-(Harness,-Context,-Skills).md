AI Agent는 강력한 도구이지만, 막상 직접 활용해보려고 하면 어디서부터 시작해야 할지 막막해지는데요. 


리핏 프론트엔드 팀에서는 AI Agent 중 하나인 Claude Code를 도입해 실제 프로덕트 개발에 활용해보았어요. 도입 과정에서 시행착오를 겪으며 나름의 노하우를 정립했고, 같은 고민을 하는 분들께 도움이 되고자 가이드를 작성해보았어요. 우선 AI Agent를 이해하는데 필수적인 개념인 Harness, Context, Skills에 대해서 알아봐요.

## 필수 개념 
### Harness 
LLM은 입력을 바탕으로 다음 토큰을 확률적으로 예측하고, 이를 반복하여 텍스트를 생성하는 모델이에요. 그래서 LLM 자체로는 파일을 열어서 수정하거나, 터미널에서 명령을 실행할 수 없어요. 다음 행동을 텍스트로 제안하는 것 이상의 행동은 할 수 없는거죠.

그런데 Cursor 같은 도구를 써보면, AI가 코드를 직접 수정하잖아요? 이건 LLM이 갑자기 파일 시스템을 다룰 수 있게 된 게 아니라, Cursor가 LLM 앞뒤로 실행 환경을 붙여줬기에 가능한 거에요. LLM이 코드 베이스와 상호작용하도록 만들어주는 주변 시스템을 Harness라고 부르고, AI Agent를 잘 활용하기 위해서는 Harness를 잘 구축해야 해요.

### Context
Harness가 LLM이 **행동**할 수 있도록 만들어주는 실행 환경이라면, Context는 LLM이 **올바르게 판단**할 수 있도록 만들어주는 정보 환경이에요.

LLM은 주어진 입력 안에서만 사고하기 때문에, 코드베이스를 이해하고 수정하기 위해서는 해당 코드의 구조, 컨벤션 등 필요한 정보가 충분히 제공되어야 하고, 이를 Context라고 불러요. 그러면 Context Window를 최대한 꽉 채워서 모든 정보를 다 넣어주면 되는 거 아니야? 라고 생각할 수 있는데요. 실제로는 나쁜 방법이에요.

LLM은 단순히 많은 정보를 받는다고 해서 더 잘 판단하는 구조가 아니기 때문인데요. 오히려 불필요한 정보가 많아지면 Context에 노이즈가 생기고, 응답의 정확도를 낮추는 요인이 돼요. 그렇기 때문에, 적재적소에 필요한 정보만을 선별해 제공하는 Context 최적화가 모델의 성능을 좌우해요.


### Skills
Harness가 실행을 담당하고, Context가 사고를 담당한다면, Skills는 반복 가능한 작업 단위를 구조화하는 방식이에요. 
반복되는 작업을 매번 자연어로 새롭게 지시하는 대신, 모듈화된 Skills 형태로 기능을 정의하면, 복잡한 시스템에서도 일정한 품질의 결과물을 빠르게 생산할 수 있어요.


## CLAUDE.md, Context의 핵심
CLAUDE.md는 Claude Code가 모든 세션 시작 시 자동으로 읽는 파일이에요. 코드베이스에 CLAUDE.md가 존재하면, Claude Code는 해당 파일의 내용을 기본 Context로 포함하고 작업을 수행해요. 따라서 매번 동일한 규칙을 프롬프트에 반복해서 작성할 필요가 없고, 일종의 프로젝트 단위 영구 메모리처럼 동작해요.

### CLAUDE.md는 가벼워야 한다
앞에서 적재적소에 필요한 정보만을 선별해 Context에 넣는 게 중요하다고 했었는데요. 이 원칙은 CLAUDE.md에도 그대로 적용됩니다. 

프로젝트 루트의 CLAUDE.md에는 프로젝트 전역적으로 적용되는 최소한의 규칙만 담고, 작업 단위로 달라질 수 있는 세부 맥락이나 일시적인 정보는 포함하지 않는 게 좋아요. 리핏 팀에서는 다음과 같이 CLAUDE.md를 작성했어요.


즉, 루트의 CLAUDE.md는 프로젝트의 “불변 조건”을 정의하는 공간으로 두고, 변동성이 있는 정보는 작업 프롬프트나 별도의 문서에서 다루는 것이 바람직합니다.

- 거대한 문서는 **중요한 정보까지 묻어버림
- 단일 문서는 **금방 낡고**, 유지보수 책임이 모호해짐
- 검증 자동화와 연결하기 어려움

**해결: TOC(목차) 패턴 + Lazy Loading**

---

## 2. Harness: 에이전트에게 "울타리" 만들기

### Harness Engineering이란?

OpenAI가 제안한 개념으로, 에이전트가 **자유롭게 움직이되 벗어나면 안 되는 경계**를 설계하는 것입니다. 마치 말에 장착하는 마구(harness)처럼, 에이전트의 능력을 최대한 활용하되 방향을 잡아주는 틀입니다.

```
크게 지시하지 말고, 정확하게 제약하자.
```

### 왜 필요한가?

에이전트에게 "알아서 해줘"라고 하면 벌어지는 일들:

- **과잉 엔지니어링**: 요청하지 않은 리팩토링, 불필요한 추상화 추가
- **컨텍스트 폭발**: 관련 없는 파일까지 읽다가 핵심을 놓침
- **방향 이탈**: 의도와 다른 아키텍처 결정을 자체적으로 내림

Harness는 이 문제를 **문서화된 규칙**과 **자동화된 검증**으로 해결합니다.

### 실전 적용: Verification Loop

에이전트에게 "정답을 맞혀라"보다 **"스스로 검증해라"**가 훨씬 강력합니다.

우리 프로젝트에서는 `CLAUDE.md`에 검증 명령어를 명시해두었습니다:







---

## 1. Claude Code란?

Claude Code는 Anthropic이 만든 **터미널 기반 AI 코딩 에이전트**입니다.

```
터미널에서 직접 코드를 읽고, 편집하고, 빌드하고, 커밋합니다.
IDE 플러그인이 아니라 CLI 도구이기 때문에 어떤 에디터에서든 동작합니다.
```

일반적인 AI 코드 어시스턴트와 다른 점은 **에이전트(Agent)** 라는 것입니다.

| 특징 | 코드 어시스턴트 (Copilot 등) | 코딩 에이전트 (Claude Code) |
|------|------|------|
| 동작 방식 | 한 줄/한 블록 자동완성 | 태스크 단위로 자율 실행 |
| 범위 | 현재 파일 중심 | 프로젝트 전체 탐색·편집 |
| 도구 사용 | 없음 | 파일 읽기/쓰기, Bash, 검색, Git 등 |
| 대화 | 단발성 | 멀티턴 — 계획 → 실행 → 검증 루프 |

핵심 차이는 **자율성**입니다. "로그인 페이지 만들어줘"라고 하면 파일 구조를 탐색하고, 관련 코드를 읽고, 새 파일을 만들고, 테스트까지 돌립니다. ### CLAUDE.md: 팀의 영구 메모리

`CLAUDE.md`는 Claude Code가 **모든 세션 시작 시 자동으로 읽는 파일**입니다. 프로젝트의 규칙, 구조, 컨벤션을 담는 **팀의 영구 메모리**입니다.

우리 프로젝트의 `CLAUDE.md`는 이런 내용을 담고 있습니다:

```markdown
## Architecture

### Path Alias
`@` maps to `/src` — use it for all internal imports.

### Directory Layout
src/
  apis/           # API layer: Orval-generated code + custom fetch
  features/       # Feature-specific UI logic, grouped by domain
  designs/        # Design system: reusable components and SVG assets
  pages/          # Page entry components (thin, delegate to features/)
  ...

### Styling
Tailwind CSS v4. Custom tokens defined in `src/styles/color.css`:
- Orange scale: `orange-050` through `orange-900`
- Typography: `headline-l-bold`, `body-s-regular` 등
```

이 파일 하나로 에이전트는 매 세션마다:
- **임포트 경로**를 `@/` 로 자동으로 잡고
- **디자인 토큰**을 정확히 사용하고
- **디렉토리 구조**에 맞춰 파일을 배치합니다

`CLAUDE.md`가 없으면? 매번 "우리 프로젝트에서는 경로를 이렇게 쓰고..."라고 반복 설명해야 합니다.

### 왜 "큰 문서 하나"는 실패하는가

처음에는 모든 것을 하나의 큰 문서에 넣고 싶은 유혹이 있습니다. 하지만:

- 거대한 문서는 **중요한 정보까지 묻어버림**
- 단일 문서는 **금방 낡고**, 유지보수 책임이 모호해짐
- 검증 자동화와 연결하기 어려움

**해결: TOC(목차) 패턴 + Lazy Loading**

---

## 2. Harness: 에이전트에게 "울타리" 만들기

### Harness Engineering이란?

OpenAI가 제안한 개념으로, 에이전트가 **자유롭게 움직이되 벗어나면 안 되는 경계**를 설계하는 것입니다. 마치 말에 장착하는 마구(harness)처럼, 에이전트의 능력을 최대한 활용하되 방향을 잡아주는 틀입니다.

```
크게 지시하지 말고, 정확하게 제약하자.
```

### 왜 필요한가?

에이전트에게 "알아서 해줘"라고 하면 벌어지는 일들:

- **과잉 엔지니어링**: 요청하지 않은 리팩토링, 불필요한 추상화 추가
- **컨텍스트 폭발**: 관련 없는 파일까지 읽다가 핵심을 놓침
- **방향 이탈**: 의도와 다른 아키텍처 결정을 자체적으로 내림

Harness는 이 문제를 **문서화된 규칙**과 **자동화된 검증**으로 해결합니다.

### 실전 적용: Verification Loop

에이전트에게 "정답을 맞혀라"보다 **"스스로 검증해라"**가 훨씬 강력합니다.

우리 프로젝트에서는 `CLAUDE.md`에 검증 명령어를 명시해두었습니다:

```bash
pnpm dev          # Type-check then start Vite dev server
pnpm build        # Type-check then production build
pnpm lint         # Run ESLint
```

이렇게 해두면 에이전트가 코드를 작성한 뒤 **자동으로 lint와 type-check를 돌리고, 실패하면 스스로 수정**합니다. "동작하면 끝"이 아니라 "검증 통과가 끝"이 됩니다.

### Plan Mode: 먼저 설계하고, 나중에 실행

Claude Code에는 **Plan Mode**가 있습니다. 에이전트가 바로 코드를 쓰지 않고, 먼저 계획을 세워서 사람에게 승인을 받는 모드입니다.

```
사람: "Navbar에 프로필 아바타 추가해줘"
에이전트 (Plan Mode):
  1. src/designs/components/Navbar.tsx 읽기
  2. 현재 프로필 표시 방식 파악
  3. Avatar 컴포넌트 위치 확인
  4. 변경 계획:
     - 이름 텍스트 제거, 아바타만 표시
     - 이니셜 폴백: bg-orange-400 + text-white
     - hover/focus 스타일 추가
  → 이대로 진행할까요?
```

이 패턴의 효과:
- 잘못된 방향으로 코드가 수백 줄 쓰이는 것을 방지
- 사람이 아키텍처 결정에 개입할 수 있음
- **속도보다 정확도가 총 비용을 줄임**

---

## 3. Context: 에이전트의 "기억"을 설계하기

### 컨텍스트는 희소 자원이다

LLM의 컨텍스트 윈도우는 유한합니다. 에이전트에게 한 번에 모든 정보를 쏟아부으면 오히려 핵심을 놓칩니다.

> "다 중요함" 상태가 되면 에이전트는 로컬 패턴 매칭으로 흐른다.

### CLAUDE.md: 팀의 영구 메모리

`CLAUDE.md`는 Claude Code가 **모든 세션 시작 시 자동으로 읽는 파일**입니다. 프로젝트의 규칙, 구조, 컨벤션을 담는 **팀의 영구 메모리**입니다.

우리 프로젝트의 `CLAUDE.md`는 이런 내용을 담고 있습니다:

```markdown
## Architecture

### Path Alias
`@` maps to `/src` — use it for all internal imports.

### Directory Layout
src/
  apis/           # API layer: Orval-generated code + custom fetch
  features/       # Feature-specific UI logic, grouped by domain
  designs/        # Design system: reusable components and SVG assets
  pages/          # Page entry components (thin, delegate to features/)
  ...

### Styling
Tailwind CSS v4. Custom tokens defined in `src/styles/color.css`:
- Orange scale: `orange-050` through `orange-900`
- Typography: `headline-l-bold`, `body-s-regular` 등
```

이 파일 하나로 에이전트는 매 세션마다:
- **임포트 경로**를 `@/` 로 자동으로 잡고
- **디자인 토큰**을 정확히 사용하고
- **디렉토리 구조**에 맞춰 파일을 배치합니다

`CLAUDE.md`가 없으면? 매번 "우리 프로젝트에서는 경로를 이렇게 쓰고..."라고 반복 설명해야 합니다.

### 왜 "큰 문서 하나"는 실패하는가

처음에는 모든 것을 하나의 큰 문서에 넣고 싶은 유혹이 있습니다. 하지만:

- 거대한 문서는 **중요한 정보까지 묻어버림**
- 단일 문서는 **금방 낡고**, 유지보수 책임이 모호해짐
- 검증 자동화와 연결하기 어려움

**해결: TOC(목차) 패턴 + Lazy Loading**

```
CLAUDE.md = 전체 목차 (항상 로드)
  ↓ 필요할 때만 참조
.claude/notes/2026-02-20-navbar-ux-improvements.md
.claude/notes/2026-02-20-interview-calendar-ui.md
```

`CLAUDE.md`는 **한 줄 요약만** 남기고, 상세 내용은 별도 파일에 둡니다:

```markdown
## Session Notes

- [navbar-ux-improvements (2026-02-20)](.claude/notes/2026-02-20-navbar-ux-improvements.md)
  — Navbar polish: avatar-only profile, Lightning icon, w-6xl alignment
- [interview-calendar-ui (2026-02-20)](.claude/notes/2026-02-20-interview-calendar-ui.md)
  — CalendarFooter 빈 상태 아이콘+서브텍스트 추가
```

에이전트는 평소에는 한 줄 요약만 보다가, 관련 작업을 할 때 상세 노트를 열어봅니다. **컨텍스트를 아끼면서도 정보를 잃지 않는** 방법입니다.

### 컨텍스트 로딩 구조

Claude Code의 컨텍스트는 계층적으로 로드됩니다:

```
┌─────────────────────────────────┐
│  System Prompt (항상 로드)        │
├─────────────────────────────────┤
│  CLAUDE.md (항상 로드)            │  ← 팀 규칙, 구조, 컨벤션
├─────────────────────────────────┤
│  Auto Memory (항상 로드)          │  ← 세션 간 자동 학습
├─────────────────────────────────┤
│  Session Notes (필요 시 로드)     │  ← TOC에서 참조된 상세 문서
├─────────────────────────────────┤
│  Skill Definitions (호출 시 로드) │  ← /command 실행 시
└─────────────────────────────────┘
```

---

## 4. Skills: 반복 작업의 제품화

### Skills란?

Skills는 "프롬프트 재활용"이 아니라 **업무 절차의 모듈화**입니다.

자주 반복되는 작업 패턴을 `/command` 형태로 패키징해서, 누구나 같은 품질로 실행할 수 있게 만드는 것입니다.

### Skill의 구조

```
.claude/skills/
  skill-name/
  ├── SKILL.md       # (필수) 이름, 설명, 실행 지침
  ├── scripts/       # (선택) 자동화 스크립트
  ├── references/    # (선택) 참고 문서
  └── assets/        # (선택) 정적 리소스
```

`SKILL.md`의 핵심은 두 가지입니다:
- **Frontmatter (YAML)**: `name`, `description` — 언제 이 스킬이 트리거되는지
- **Body (Markdown)**: 실제 실행 지침 — 무엇을 보장하는지

### 실제 프로젝트에서 사용 중인 Skills

#### `/wrap` — 작업 마무리 자동화

```yaml
name: wrap
description: >
  Wrap up a completed task by documenting what was done into the project.
```

작업이 끝나면 `/wrap`을 실행합니다. 에이전트가 자동으로:

1. 현재 세션의 대화를 분석해서 **핵심 패턴과 결정사항**을 추출
2. `.claude/notes/YYYY-MM-DD-task-slug.md`에 노트 생성
3. `CLAUDE.md`의 Session Notes에 한 줄 참조 추가

이렇게 하면 다음 세션에서 에이전트가 이전 작업의 맥락을 자연스럽게 이어받습니다.

실제 생성된 노트 예시:

```markdown
# Navbar UX Improvements — 2026-02-20

## Summary
Refactored the Navbar and related modal components for a more polished feel.
Avatar-only profile, Lightning icon, w-6xl alignment, pastOnly date constraint.

## Patterns & Conventions
- **Asterisk pattern**: required field 표시 시 <span className="text-red-400">*</span>
- **Avatar without name**: bg-orange-400 이니셜 폴백, hover:opacity-80
- **Navbar content width**: mx-auto w-6xl로 DashboardLayout과 동일하게 정렬

## Architectural Decisions
- Nav layout: flex-1 spacer 방식으로 logo 좌측, actions 우측 배치
```

#### `/review-ui` — UI 가이드라인 자동 리뷰

```yaml
name: web-design-guidelines
description: Review UI code for Web Interface Guidelines compliance.
```

UI 코드를 작성한 뒤 `/review-ui`를 실행하면, Vercel의 Web Interface Guidelines를 기준으로 접근성, UX 패턴, 인터랙션 품질을 자동으로 검사합니다.

#### `vercel-react-best-practices` — React 성능 최적화 가이드

React 컴포넌트를 작성하거나 리팩토링할 때 자동으로 활성화되어, 리렌더링 최적화, 번들 사이즈, Suspense 경계 설계 등을 가이드합니다.

### 좋은 Skill의 조건

좋은 스킬은 길지 않습니다. 핵심은 두 가지:

1. **언제 트리거되는지**가 명확할 것
2. **무엇을 보장하는지**가 명확할 것

```yaml
# 좋은 예: 트리거 조건과 보장이 명확
description: >
  Review UI code for Web Interface Guidelines compliance.
  Use when asked to "review my UI", "check accessibility", "audit design".

# 나쁜 예: 너무 모호
description: >
  Help with frontend development tasks.
```

---

## 5. 팀에 도입할 때의 운영 룰

### 기본 워크플로우

```
1. Plan Mode로 시작  ──→  계획을 먼저 세우고 승인받는다
2. 실행 모드로 전환   ──→  승인된 계획대로 코드를 작성한다
3. Verification Loop  ──→  lint/type-check/build로 자동 검증한다
4. /clear로 리셋      ──→  컨텍스트가 부풀면 정리한다
5. /wrap으로 마무리    ──→  세션 노트를 자동 생성한다
```

### Permission 설정으로 안전장치 만들기

Claude Code는 명령 실행 전에 사용자 승인을 요청합니다. 자주 쓰는 안전한 명령은 미리 허용해둘 수 있습니다:

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm lint:*)",
      "Bash(pnpm tsc:*)",
      "Bash(pnpm exec eslint:*)"
    ]
  }
}
```

lint, type-check 같은 **읽기 전용 검증 명령은 자동 허용**, `git push`나 파일 삭제 같은 **위험한 명령은 매번 확인**. 이것이 Harness의 실체입니다.

### 컨텍스트 관리 체크리스트

| 항목 | 관리 방법 |
|------|-----------|
| 프로젝트 구조 | `CLAUDE.md`에 디렉토리 레이아웃 명시 |
| 코딩 컨벤션 | `CLAUDE.md`에 임포트 순서, 경로 별칭, 스타일 규칙 |
| 디자인 토큰 | `CLAUDE.md`에 color scale, typography 패턴 |
| 작업 히스토리 | `.claude/notes/`에 세션 노트, `CLAUDE.md`에 TOC 참조 |
| 반복 업무 | `.claude/skills/`에 Skill로 패키징 |

---

## 6. 실전 사례: Lookback 프로젝트에서의 Claude Code

### 프로젝트 개요

- **스택**: React 19 + TypeScript + Vite + Tailwind CSS v4
- **상태 관리**: TanStack Query v5 (Suspense 기반)
- **API**: Orval로 OpenAPI → React Query 코드 자동 생성
- **라우팅**: React Router v7 Data Mode + 미들웨어 (인증/모바일 분기)

### CLAUDE.md가 만든 차이

**Before** — CLAUDE.md 없이 작업할 때:
```
사람: "새 페이지 추가해줘"
에이전트: pages/ 폴더에 모든 로직을 넣은 거대한 컴포넌트 생성
         상대 경로 import 사용
         커스텀 색상값 하드코딩
→ 수동 수정 필요
```

**After** — CLAUDE.md 도입 후:
```
사람: "새 페이지 추가해줘"
에이전트: pages/에 얇은 래퍼 생성 (Suspense + URL 파라미터 추출)
         features/ 에 실제 UI 로직 배치
         @/ 경로 별칭 사용
         orange-400, gray-100 등 디자인 토큰 활용
→ 바로 머지 가능
```

### Feature 구조의 일관성 유지

`CLAUDE.md`에 feature 조직 규칙을 명시한 덕분에, 에이전트가 새 feature를 추가할 때도 동일한 패턴을 따릅니다:

```
features/
  retro/
    _common/    ← 도메인 내 공유 컴포넌트/훅
    _index/     ← 메인 섹션
    details/    ← 세부 페이지
    confirm/    ← 확인 페이지
```

이 패턴을 문서화하지 않았다면, 에이전트는 매번 다른 구조로 파일을 만들었을 것입니다.

---

## 7. 자주 하는 실수와 교훈

### 실수 1: "다 알려주면 잘하겠지"

컨텍스트를 많이 줄수록 좋다는 생각은 틀렸습니다. **필요한 것만 정확하게** 주는 것이 핵심입니다.

```
❌ 500줄짜리 CLAUDE.md
✅ 50줄짜리 CLAUDE.md + 필요 시 참조되는 상세 노트
```

### 실수 2: Plan Mode 건너뛰기

"간단한 작업인데 바로 시키자" → 에이전트가 예상과 다른 방향으로 수백 줄 작성 → 전부 되돌림.

**비용을 줄이는 가장 확실한 방법은 Plan Mode를 기본값으로 설정하는 것**입니다.

### 실수 3: 검증 없이 머지

에이전트가 "완료했습니다"라고 해도, lint 에러나 타입 에러가 남아있을 수 있습니다. Verification Loop를 `CLAUDE.md`에 명시하면 에이전트가 스스로 검증하고 수정합니다.

### 실수 4: 세션 간 학습을 방치

오늘 발견한 패턴이 내일 사라집니다. `/wrap`으로 세션 노트를 남기면 에이전트의 "기억"이 누적됩니다.

---

## 8. 도입 체크리스트

팀에 Claude Code를 도입할 때 순서대로 진행하면 됩니다:

- [ ] **`CLAUDE.md` 작성** — 프로젝트 구조, 명령어, 코딩 컨벤션, 검증 명령어
- [ ] **Plan Mode 선행**을 팀 기본값으로 설정
- [ ] **Verification Loop 고정** — `lint`, `type-check`, `build`를 `CLAUDE.md`에 명시
- [ ] **Permission 설정** — 안전한 명령은 자동 허용, 위험한 명령은 수동 확인
- [ ] **반복 업무 2~3개를 Skill로 분리** — `/wrap`, `/review-ui` 등
- [ ] **세션 노트 체계 구축** — `.claude/notes/` + CLAUDE.md TOC 패턴
- [ ] **주 1회 "예전엔 안 됐던 시도" 재실험** — 모델은 계속 업데이트됨

---

## 9. 마무리

에이전트 협업의 핵심은 한 문장으로 요약됩니다:

> **규칙을 문서화하고, 검증을 자동화하고, 컨텍스트를 아끼면 생산성은 자연스럽게 따라온다.**

Claude Code는 도구일 뿐입니다. 진짜 차이를 만드는 것은 **팀이 운영하는 방식** — Harness로 경계를 잡고, Context로 기억을 관리하고, Skills로 반복을 제거하는 것 — 입니다.

---

## Sources

- [How Boris Cherny Uses Claude Code — Karo Zieminski](https://www.youtube.com/watch?v=BJjsfNO5JTo)
- [Harness Engineering (OpenAI)](https://openai.com/index/harness-engineering/)
- [Claude Code Documentation (Anthropic)](https://docs.anthropic.com/en/docs/claude-code)
- [Claude Skills (Anthropic)](https://claude.com/blog/skills)
- [Agent Skills Standard](https://agentskills.io/home)





### 서론 
Claude와 Claude Code는 무엇이 다를까요? Claude Code를 잘 쓰려면 어떻게 해야 할까요?

### Claude와 Claude Code는 무엇이 다를까요? 


에이전트 협업에서 진짜 병목은 모델 성능이 아니라 **컨텍스트 운영**입니다.  
핵심은 간단합니다. **크게 지시하지 말고, 정확하게 제약하자.**

## TL;DR

- 속도보다 정확도가 총 비용을 줄입니다.
- Plan Mode로 먼저 설계하고, 실행은 나중에 합니다.
- `CLAUDE.md`를 팀의 영구 메모리로 운영합니다.
- Verification Loop(`test`, `lint`, `build`)를 강제합니다.
- `AGENTS.md`는 백과사전이 아니라 **목차(TOC)** 로 씁니다.
- Skills로 반복 업무를 표준화합니다.

## 왜 "큰 AGENTS.md 하나"는 실패했나

- 컨텍스트는 희소 자원이라, 거대한 문서는 중요한 정보까지 묻어버립니다.
- "다 중요함" 상태가 되면 에이전트는 로컬 패턴 매칭으로 흐릅니다.
- 단일 문서는 금방 낡고, 유지보수 책임이 모호해집니다.
- 검증 자동화(신선도, 커버리지, 소유권)와 연결하기 어렵습니다.

그래서 운영 원칙은 이겁니다.  
**AGENTS.md = 전체 목차**, 상세는 필요할 때만 Lazy Load.

## 팀에 바로 적용하는 운영 룰

1. **Start in Plan Mode**
2. 계획이 통과되면 실행 모드로 전환
3. 작업 중 컨텍스트가 부풀면 `/clear`로 리셋
4. 세션 종료 전 `CLAUDE.md` 업데이트
5. 코드 완료 기준은 "동작"이 아니라 "검증 통과"
6. 포맷/린트/테스트 자동화로 코드 품질 하한선 고정

## Verification Loop가 핵심인 이유

에이전트에게 "정답을 맞혀라"보다 "스스로 검증해라"가 더 강합니다.  
`CLAUDE.md`에 아래를 명시해두면 루프가 생깁니다.

```bash
run: npm test
run: npm run lint
run: npm run build
```

실패하면 수정, 다시 실행.  
이 루프가 품질과 재작업 비용을 같이 줄입니다.

## Skills: 반복 작업의 제품화

Skills는 "프롬프트 재활용"이 아니라 **업무 절차의 모듈화**입니다.

```text
skill-name/
├── SKILL.md (required)
├── scripts/ (optional)
├── references/ (optional)
└── assets/ (optional)
```

`SKILL.md`는 두 가지가 전부입니다.

- Frontmatter(YAML): `name`, `description` 중심
- Body(Markdown): 실제 실행 지침

좋은 스킬은 길지 않습니다.  
**언제 트리거되는지, 무엇을 보장하는지**가 명확하면 됩니다.

## 실무 적용 체크리스트

- [ ] `CLAUDE.md`에 코딩 규칙과 완료 기준 명시
- [ ] Plan Mode 선행을 팀 기본값으로 설정
- [ ] `test/lint/build`를 Verification Loop로 고정
- [ ] `AGENTS.md`를 TOC 구조로 개편
- [ ] 반복 업무 2~3개를 Skill로 분리
- [ ] 주 1회 "예전엔 안 됐던 시도" 재실험

## 마지막 한 줄

에이전트 협업은 "잘 시키는 기술"입니다.  
규칙을 문서화하고, 검증을 자동화하고, 컨텍스트를 아끼면 생산성은 자연스럽게 따라옵니다.

## Sources

- [How Boris Cherny Uses Claude Code - Karo Zieminski](https://www.youtube.com/watch?v=BJjsfNO5JTo)
- [Harness Engineering (OpenAI)](https://openai.com/index/harness-engineering/)
- [Claude Skills (Anthropic)](https://claude.com/blog/skills)
- [Agent Skills Standard](https://agentskills.io/home)
