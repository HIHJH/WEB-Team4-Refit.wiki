<br/>
프론트엔드 개발을 백엔드 API가 준비되지 않은 상황에서 시작해야 한다면, 어떻게 해야 할까요? 

리핏 프론트엔드 팀에서는 자연어로 작성된 API 명세를 OpenAPI Specification (OAS)로 변환하고, OAS에서 React Hooks를 생성하는 파이프라인을 구축해 OAS 주도 개발을 진행했어요.
<br/>
<br/>

<p align="center">
<img height="300" alt="Gemini_Generated_Image_48qsjp48qsjp48qs (1)" src="https://github.com/user-attachments/assets/c4dbd960-2d86-48ed-98e8-f396a50c8766" />
</p>

<br/>

## API 명세를 OAS로 변환하기
리핏 팀에서는 첫 번째 주에 디자인 핸드오프를 기반으로 기획을 최종 검토하고, 전체 기능에 대한 싱크를 맞추는 과정을 진행했어요. 이 과정을 거치며 필요한 API 목록과 요청·응답 데이터 구조를 노션에 정리했지만, 아직 백엔드 구현은 완료되지 않은 상태였어요.

이 상태에서 노션에 있는 API 스펙을 손코딩해서 프론트로 옮기게 되면, 시간이 많이 걸리고 명세가 조금만 변경되어도 매번 일일히 수정해야 하는 부담이 생겨요. 리핏 팀은 이 문제를 해결하기 위해 워크플로우 자동화를 도와주는 n8n이라는 툴을 도입했어요.

n8n은 여러 서비스와 API를 노드 형태로 연결해 자동화된 워크플로우를 구성할 수 있는 오픈소스 도구예요. 클릭 몇 번으로 "입력 → 가공 → 출력" 흐름을 시각적으로 설계할 수 있어서, 반복 작업을 자동화하거나 서로 다른 시스템을 연결할 때 유용해요.

<br/>
<p align="center">
<img height="250" alt="Screenshot 2026-02-24 at 8 44 49 PM" src="https://github.com/user-attachments/assets/b3541a59-ac64-4fdc-a228-6ec4bc5f4206" />
</p>
<br/>

리핏 프론트엔드 팀은 n8n을 활용해 Notion -> Google Vertex Chat Model -> GitHub으로 이어지는 워크플로우를 구성했어요. Notion에 정리된 API 명세를 Vertex Chat Model을 통해 OAS로 변환하고, 그 결과를 GitHub에 파일로 생성하도록 자동화 했어요.

상세 워크플로우는 다음과 같아요.

1. 워크플로우 트리거: n8n에서 자동화 워크플로우를 호출해요.
2. 데이터 추출: Notion API를 활용하여 자연어로 작성된 노션 API 명세 문서를 정형화된 JSON 데이터로 추출해요.
3. OAS 생성: 추출된 JSON을 Gemini LLM에 전달하여 표준화된 OpenAPI Specification(OAS) 파일을 생성해요.
4. CI/CD 연동: 생성된 OAS 파일을 GitHub 저장소에 Push하여 명세를 업데이트해요.


이렇게 구성함으로써 자연어 명세가 수정되면 동일한 워크플로우를 재실행하는 것만으로 최신 OpenAPI 스펙을 생성할 수 있었고, 개발 생산성도 크게 향상되었어요. 또한, 백엔드 API가 구현된 이후에는 n8n 대신 Java 코드에서 springdoc-openapi로 OAS를 추출해 사용했어요.

#### 꿀팁 
- n8n을 로컬 환경에서 Docker로 실행하면, Notion과 같은 외부 서비스의 Webhook을 바로 받을 수 없어요. 외부에서 접근 가능한 주소가 필요하기 때문에, ngrok 같은 터널링 툴을 통해 별도로 처리해야 해요.
- https://github.com/ryanpei/n8n-hosting/tree/main/google-cloud-run 에 n8n을 Google Cloud Run에 배포할 수 있도록 구성된 Terraform 코드가 있어요. 로컬 Docker 환경에서 테스트하는 것보다 Cloud 환경에 배포하는 게 Webhook 설정이나 외부 연동 테스트 측면에서 훨씬 수월해요. 

<br/>

## OAS를 프론트엔드 코드로 변환하기
OAS를 기반으로 프론트엔드 코드를 생성해주는 오픈소스는 이미 많이 존재해요. 이미 검증된 도구들이 있는 상황에서, 바퀴를 다시 만들기보다는 이를 적절히 활용하는 것이 더 합리적인 생각이라고 판단했어요.

리핏 프론트엔드 팀은 변환 라이브러리로 Orval을 선택했어요. Orval은 OAS를 기반으로 d.ts, API 호출 함수, React Query Hooks, MSW Hooks를 모두 생성해주고, 커뮤니티 규모도 제일 커서 선택하게 되었어요.

```json
"scripts": {
  "get-api-docs": "curl https://api.refit.my/v3/api-docs -o api-docs.json",
  "orval": "pnpm get-api-docs && orval && eslint . --fix"
}
```

`package.json`에는 OAS를 내려받고, 코드 생성을 수행하는 스크립트를 추가했어요. `orval`을 실행하면 OAS를 최신화하고, d.ts와 Hooks를 재생성하도록 구성했어요. `pnpm orval` 실행 한 번으로 API 스펙을 프론트엔드 코드와 동기화할 수 있었어요.

#### MSW (Mock Service Worker)
```typescript
import { setupWorker } from 'msw/browser'

export const worker = setupWorker(
  getGetFrequentQuestionsMockHandler(...),
  getGetMyFrequentQnaSetCategoriesMockHandler(...),
  getGetMyFrequentQnaSetCategoryQuestionsMockHandler(...),
  getSearchMyQnaSetMockHandler(...),
  getGetMyDifficultQnaSetsMockHandler(),
  getGetUpcomingInterviewsMockHandler(),
  getGetDebriefIncompletedInterviewsMockHandler(...),
  getGetDashboardHeadlineMockHandler(),
  getGetDashboardCalendarInterviewsMockHandler()
)
```
Orval이 MSW Hooks (위 코드에서는 ~Handler)도 함께 생성해주기 때문에, 백엔드 구현 진행도에 맞춰 Mock를 실 API로 점진적으로 전환할 수 있었어요. 초기에는 MSW Handler를 이용해 화면과 로직을 먼저 완성하고, API가 준비되는 순서대로 Handler를 제거해 실제 서버 응답으로 전환하는 방식으로 개발했어요.

setupWorker(...)에 등록한 Handler 호출 한 줄만 제거하면 해당 API는 즉시 실서버로 붙고, 나머지 API는 그대로 Mock 상태를 유지해요. 전체 전환이 필요할 때도 Mocking 초기화 코드만 비활성화하면 되어서, 코드 변경 범위와 리스크를 최소화할 수 있었어요.

