human-first workflow에서 초기부터 코딩 컨벤션, 폴더 구조 같은 제약을 만드는 것은 어느정도의 불편함이 따릅니다. 규모가 충분히 커지지 않은 상황에서는 오버 엔지니어링이 될 수도 있고요. 하지만 agent의 입장에서는 제약이 구체적일수록 좋습니다. reasoning 능력과 context를 아낄 수 있고, 이는 더 좋은 아웃풋과 비용절감으로 이어집니다.


알고 있었지만 다시 확인하는,
- 속도보다 정확도가 총 비용을 줄인다. (Opus + Thinking 우선)
- 어제의 한계가 오늘도 적용된다고 가정하지 마라. 모델이 빠르게 발전하므로 예전에 안 됐던 것도 지금은 될 수 있다. 주기적으로 다시 시도해보라. 

---
 지금 바로 사용할 수 있는 Claude Code 팁

 1. CLAUDE.md를 팀의 기억으로 활용

 Claude가 실수할 때마다 → CLAUDE.md에 추가
 "Do not use var, always use const"
 "Tests must pass before marking complete"
 Git에 커밋해서 팀 전체가 공유하는 룰북으로 만드세요.

 2. Plan Mode를 먼저, 실행은 나중에

 - Shift+Tab으로 Plan Mode 진입
 - 계획이 완벽해질 때까지 반복 수정
 - 확정 후 auto-accept edits 모드로 전환 → 빠른 구현

 3. Subagents를 역할별로 분리

 코드 리뷰: 스타일 체크 에이전트 + 버그 탐지 에이전트 + 히스토리 분석 에이전트
 → 각자 독립적으로 실행 후 결과 취합

 4. Verification Loop (Boris가 "가장 중요한 것"이라 강조)

 Claude에게 스스로 검증할 방법을 주세요:
 CLAUDE.md에 추가:
 - run: npm test
 - run: npm run lint
 - run: npm run build
 → Claude가 오류를 보고 스스로 수정하는 루프

 5. Opus 모델 + Thinking 우선

 "빠르지만 틀린 답 < 느리지만 맞는 답"

 속도보다 정확도가 총 비용을 줄입니다.

 6. 병렬 세션 활용

 여러 터미널에 Claude Code 세션을 동시에 띄워서 독립적인 작업을 병렬 처리.

 7. Beginner's Mindset 유지

 "어제의 한계가 오늘도 적용된다고 가정하지 마라"

 모델이 빠르게 발전하므로, 예전에 안 됐던 것도 지금은 될 수 있습니다. 주기적으로 다시 시도해보세요.

 ---
 Sources:
 - How Boris Cherny Uses Claude Code - Karo Zieminski
 - Boris Cherny: How We Built Claude Code - Whatfinger
 - Claude Code Talk - Medium

## 룰 
- 26) Start Features in Plan Mode
  - Claude가 코드를 읽을 수는 있지만 수정할 수는 없음. 리스크를 줄여줌. 
- 27) 컨텍스트가 너무 많아지면 /clear로 초기화
- 28) Persist before ending sessions.
  - Session은 임시지만, CLAUDE.md는 permanent 함. 세션이 끝날 때는 CLAUDE.md를 항상 업데이트 시켜줘야 함.
- 48) auto-format with posttool use. Never commit ugly codes.
- Skills = recurring workflows
- MD 구조를 잡고 난후에는 Commands/skills를 직접 타이핑 X. AI한태 전적으로 맡기기.
- Spec First.
- /chrome connects browser

## 제일 중요한 것들 
#### 컨텍스트 관리가 제일 중요하다
#### Constraint 를 주는 게 중요
#### 워크플로우 확립 -> CLAUDE.md 갱신 
#### Lazy Load context. index at root pointing to subdirectory docs. Claude loads detail only when loaded
#### MD에 Verification에 잘 주는 것이 중요함. Test, lint, type check 






------------------------------------------------------------------------------------


https://www.youtube.com/watch?v=BJjsfNO5JTo
https://openai.com/index/harness-engineering/
에서 괜찮은 내용들 건져왔음

Context management is one of the biggest challenges in making agents effective at large and complex tasks.

We tried the “one big [AGENTS.md⁠(opens in a new window)](https://agents.md/)” approach. It failed in predictable ways:

Context is a scarce resource. A giant instruction file crowds out the task, the code, and the relevant docs—so the agent either misses key constraints or starts optimizing for the wrong ones.
Too much guidance becomes non-guidance. When everything is “important,” nothing is. Agents end up pattern-matching locally instead of navigating intentionally.
It rots instantly. A monolithic manual turns into a graveyard of stale rules. Agents can’t tell what’s still true, humans stop maintaining it, and the file quietly becomes an attractive nuisance.
It’s hard to verify. A single blob doesn’t lend itself to mechanical checks (coverage, freshness, ownership, cross-links), so drift is inevitable.
**So instead of treating AGENTS.md as the encyclopedia, we treat it as the table of contents.**


In a human-first workflow, these rules might feel pedantic or constraining. With agents, they become multipliers: once encoded, they apply everywhere at once.




Every skill consists of a required SKILL.md file and optional bundled resources:

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter metadata (required)
│   │   ├── name: (required)
│   │   ├── description: (required)
│   │   └── compatibility: (optional, rarely needed)
│   └── Markdown instructions (required)
└── Bundled Resources (optional)
    ├── scripts/          - Executable code (Python/Bash/etc.)
    ├── references/       - Documentation intended to be loaded into context as needed
    └── assets/           - Files used in output (templates, icons, fonts, etc.)
```

#### SKILL.md (required)

Every SKILL.md consists of:

- **Frontmatter** (YAML): Contains `name` and `description` fields (required), plus optional fields like `license`, `metadata`, and `compatibility`. Only `name` and `description` are read by Claude to determine when the skill triggers, so be clear and comprehensive about what the skill is and when it should be used. The `compatibility` field is for noting environment requirements (target product, system packages, etc.) but most skills don't need it.
- **Body** (Markdown): Instructions and guidance for using the skill. Only loaded AFTER the skill triggers (if at all).






https://www.youtube.com/watch?v=rcRS8-7OgBo
https://claude.com/blog/skills
2025년 claude가 만들어서 연말에 open standard (https://agentskills.io/home).


