<br/>
리핏 프론트엔드 팀에서는 AI Agent 중 하나인 Claude Code를 도입해 실제 프로덕트 개발에 활용해보았어요. 도입 과정에서 겪은 시행착오를 바탕으로, 같은 고민을 하는 분들께 도움이 되고자 가이드를 작성해보았어요. 우선 AI Agent를 이해하는데 필수적인 개념인 Harness, Context, Skills에 대해서 알아봐요.

<br/>

## 필수 개념

#### Harness 
LLM은 입력을 바탕으로 다음 토큰을 확률적으로 예측하고, 이를 반복하여 텍스트를 생성하는 모델이에요. 그래서 LLM 자체로는 파일을 열어서 수정하거나, 터미널에서 명령을 실행할 수 없어요. 다음 행동을 텍스트로 제안하는 것 이상의 행동은 할 수 없는거죠.

그런데 Cursor 같은 도구를 써보면, AI가 코드를 직접 수정하잖아요? 이건 LLM이 갑자기 파일 시스템을 다룰 수 있게 된 게 아니라, Cursor가 LLM 앞뒤로 실행 환경을 붙여줬기에 가능한 거에요. LLM이 코드 베이스와 상호작용하도록 도와주는 주변 시스템을 Harness라고 불러요.

#### Context
Harness가 LLM이 행동할 수 있도록 만들어주는 실행 환경이라면, Context는 LLM이 올바르게 판단할 수 있도록 만들어주는 정보 환경이에요. LLM은 주어진 입력 안에서만 추론할 수 있기 때문에, 코드베이스를 이해하고 수정하려면 폴더 구조, 아키텍처, 컨벤션 등의 Context가 충분히 제공되어야 해요. 

하지만 그렇다고 해서 Context Window에 많은 정보를 채워 넣는 것도 좋은 전략은 아니에요. LLM은 단순히 정보를 많이 받는다고 해서 더 잘 판단하는 구조가 아니기 때문인데요. 불필요한 정보가 많아지면 Context에 노이즈가 생기고, 응답의 정확도를 낮추는 요인이 돼요. 그렇기 때문에, 적재적소에 필요한 Context를 선별해 제공하는 최적화 작업이 중요해요.


#### Skills
Harness가 실행을 담당하고, Context가 사고를 담당한다면, Skills는 반복적으로 수행되는 작업을 하나의 패턴으로 정리해두는 방식이에요. 

일종의 함수처럼 동작한다고 생각해도 돼요. Skills로 반복되는 작업을 모듈화시켜 정리해두면, 매번 새롭게 지시하지 않고도 결과물을 빠르게 받아볼 수 있어요.

<br/>

## CLAUDE.md로 Context 최적화하기
CLAUDE.md는 Claude Code가 세션을 시작할 때 항상 읽는 파일이에요. 

코드베이스에 CLAUDE.md가 존재하면, 해당 파일의 내용을 자동으로 Context에 포함시키고 작업을 수행해요. 덕분에 CLAUDE.md는 프로젝트 단위의 영구 메모리처럼 동작하고, 일관된 작업 기준을 유지하게 도와줘요.

#### CLAUDE.md는 가볍게
CLAUDE.md는 항상 로딩되는 파일이기 때문에, 가능한 한 가볍게 유지하는 것이 중요해요. 모든 정보를 한 곳에 몰아넣기 보다는, 프로젝트 전반에 공통으로 적용되는 최소한의 규칙만 담는 것이 좋아요.

리핏 팀에서는 CLAUDE.md를 인덱스 파일처럼 활용하고 있어요. 모든 세부 내용을 직접 담기보다는, 필요한 문서로 연결해주는 목차 역할만 수행하도록 구성했어요.
```md
<!-- CLAUDE.md의 일부 -->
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

```md             
<!-- 프로젝트 문서 구조 -->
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
CLAUDE.md   
```

이렇게 설계하면 기본 Context는 항상 가볍게 유지하고, 특정 작업을 수행할 때만 필요한 세부 문서를 선택적으로 참조할 수 있어요. 또한, 불필요한 정보가 로드되지 않기 때문에 모델의 사고가 분산되는 것도 자연스럽게 방지할 수 있어요. Claude Code의 Best Practices가 더 궁금하시다면 [공식 문서](https://code.claude.com/docs/en/best-practices#write-an-effective-claude-md)를 참고해주세요.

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
