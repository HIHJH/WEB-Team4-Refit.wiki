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


## CLAUDE.md, Context 관리의 핵심
CLAUDE.md는 Claude Code가 모든 세션 시작 시 자동으로 읽는 파일이에요. 코드베이스에 CLAUDE.md가 존재하면, Claude Code는 해당 파일의 내용을 기본 Context로 포함하고 작업을 수행해요. 따라서 매번 동일한 규칙을 프롬프트에 반복해서 작성할 필요가 없고, 일종의 프로젝트 단위 영구 메모리처럼 동작해요.

### CLAUDE.md는 가벼워야 한다
앞에서 적재적소에 필요한 정보만을 선별해 Context에 넣는 게 중요하다고 했었는데요. 이 원칙은 CLAUDE.md에도 그대로 적용돼요.

프로젝트 루트의 CLAUDE.md에는 프로젝트 전역적으로 적용되는 최소한의 규칙만 담고, 작업 단위로 달라질 수 있는 세부 맥락이나 일시적인 정보는 포함하지 않는 게 좋아요. 리핏 팀은 다음과 같이 CLAUDE.md를 관리하고 있어요.

```md
### Reference Docs

- [API Layer](.claude/docs/api-layer.md) — Orval codegen, custom fetch, token reissue
- [Routing & Auth Middleware](.claude/docs/routing.md) — React Router v7 middleware, auth session
- [Design System](.claude/docs/design-system.md) — UI 컴포넌트 목록, SVG 에셋
- [Styling](.claude/docs/styling.md) — Tailwind v4 color tokens, typography classes
- [Feature: SignIn](.claude/docs/features/signin.md) — OAuth 팝업 플로우, 세션 상태 머신
- [Feature: Dashboard](.claude/docs/features/dashboard.md) — 배너 상태, 약관 게이팅, 캘린더, 필터
- [Feature: Record](.claude/docs/features/record.md) — 3단계 기록 플로우, 상태 머신, 자동저장
- [Feature: Retro](.claude/docs/features/retro.md) — 질문별 회고 + KPT, STAR 분석, 스크랩
- [Feature: Mobile](.claude/docs/features/mobile.md) — 모바일 녹음, Web Speech API
```

문서 구조는 다음과 같아요.
```
CLAUDE.md                 
.claude/
  docs/
    api-layer.md
    routing.md
    design-system.md
    features/
      signin.md
      dashboard.md
      record.md
      ...
```

위 예시에서 보듯이, 루트 CLAUDE.md는 설명서가 아니라 인덱스에 가깝습니다. 프로젝트 전반에 공통적으로 적용되는 원칙만 남겨두고, 실제 구현 세부 사항은 각 도메인 문서로 분리합니다. 이렇게 하면 다음과 같은 효과가 있습니다.


## Skills
리핏 팀에서는 ~개의 스킬을 사용하고 있어요.
agent-browser
vercel-react-best-practices
web-design-guidelines
wrap


## Sources

- [How Boris Cherny Uses Claude Code - Karo Zieminski](https://www.youtube.com/watch?v=BJjsfNO5JTo)
- [Harness Engineering (OpenAI)](https://openai.com/index/harness-engineering/)
- [Claude Skills (Anthropic)](https://claude.com/blog/skills)
- [Agent Skills Standard](https://agentskills.io/home)
