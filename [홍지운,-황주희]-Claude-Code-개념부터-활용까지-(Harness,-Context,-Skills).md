# Claude Code 개념부터 활용까지: Harness, Context, Skills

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
