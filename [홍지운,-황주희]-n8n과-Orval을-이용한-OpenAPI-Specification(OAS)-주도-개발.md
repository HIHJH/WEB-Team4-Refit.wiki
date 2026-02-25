<br/>
프론트엔드 개발을 백엔드 API가 준비되지 않은 상황에서 시작해야 한다면, 어떻게 해야 할까요? 

리핏 프론트엔드 팀에서는 자연어로 작성된 API 명세를 OpenAPI Specification(OAS)으로 변환하고, OAS에서 React Hooks를 생성하는 파이프라인을 구축해 OAS 주도 개발을 진행했어요.
<br/>
<br/>

<p align="center">
<img height="300" alt="Gemini_Generated_Image_48qsjp48qsjp48qs (1)" src="https://github.com/user-attachments/assets/c4dbd960-2d86-48ed-98e8-f396a50c8766" />
</p>

<br/>

## API 명세를  OpenAPI Specification (OAS)로 변환
첫 단계는 자연어로 기록되어 있는 API 명세를 구조화하는 작업이에요. 리핏 팀에서는 첫 째주에 기획 회의를 하며 API 명세를 문서화하는 과정을 거쳤는데요. DB 설계와 API 형식은 토론을 통해 어느 정도 합의가 되었지만, 아직 백엔드 구현은 완료되지 않은 상태였어요. 즉, 어떤 엔드포인트가 필요하고 요청과 응답이 어떤 형태여야 하는지는 정해졌지만, 실제 서버는 존재하지 않는 상황이었죠.


이 상태에서 API 스펙을 직접 손코딩으로 작성하면, 명세가 조금만 변경되어도 매번 다시 수정해야 하는 부담이 생겨요. 리핏 팀은 이 문제를 해결하기 위해 Workflow Automation을 도와주는 n8n이라는 툴을 이용했어요. 

n8n은 여러 서비스와 API를 노드(Node) 형태로 연결해 자동화된 워크플로우를 구성할 수 있는 오픈소스 도구예요. 클릭 몇 번으로 “입력 → 가공 → 출력” 흐름을 시각적으로 설계할 수 있어서, 반복 작업을 자동화하거나 서로 다른 시스템을 연결할 때 유용해요.

<img height="250" alt="Screenshot 2026-02-24 at 8 44 49 PM" src="https://github.com/user-attachments/assets/b3541a59-ac64-4fdc-a228-6ec4bc5f4206" />

리핏 프론트엔드 팀은 n8n을 활용해 Notion -> Google Vertex Chat Model -> GitHub으로 이어지는 워크플로우를 구성했어요. Notion에 정리된 API 명세를 가져와 AI 모델을 통해 OpenAPI 형식으로 변환하고, 그 결과를 GitHub에 파일로 생성하도록 자동화한 거예요.

이렇게 구성함으로써 자연어 명세가 수정되면 동일한 흐름을 다시 실행하는 것만으로 최신 OpenAPI 스펙을 생성할 수 있었고, 수작업으로 스펙을 관리해야 하는 부담도 크게 줄일 수 있었어요.

#### 꿀팁 
- n8n을 로컬 환경에서 Docker로 실행하면, Notion과 같은 외부 서비스의 Webhook을 바로 받을 수 없어요. 외부에서 접근 가능한 주소가 필요하기 때문에, ngrok 같은 터널링 툴을 통해 별도로 처리해야 해요.
- https://github.com/ryanpei/n8n-hosting/tree/main/google-cloud-run 에는 n8n을 Google Cloud Run에 배포할 수 있도록 구성된 Terraform 코드가 정리되어 있어요. 로컬 Docker 환경에서 테스트하는 것보다 Cloud 환경에 배포하는 편이 Webhook 설정이나 외부 연동 테스트 측면에서 훨씬 수월해요.


## OpenAPI를 React Hooks로 변환 
OpenAPI 스펙이 준비되었다면, 이제 이걸 실제 개발 코드로 연결할 차례인데요. 스펙이 아무리 잘 정리되어 있어도, 프론트엔드에서 매번 직접 API 호출 코드를 작성한다면 결국 사람이 개입하게 되고, 타입 불일치나 응답 구조 오타 같은 문제가 발생할 수 있어요. 또한 API 명세가 변경될 때마다 관련 코드를 일일이 수정해야 하기 때문에, 앞단에서 자동화를 해둔 의미가 줄어들게 됩니다.



그래서 리핏 팀은 OpenAPI 스펙을 기반으로 React Hooks를 자동 생성하는 구조를 만들었어요. 이 과정에는 Orval을 활용했습니다. Orval은 OpenAPI 문서를 입력으로 받아 요청과 응답 타입을 생성하고, 실제 호출 함수와 React Query 기반 Hook까지 자동으로 만들어주는 도구예요.

즉, OpenAPI가 변경되면 Orval을 다시 실행하는 것만으로 최신 타입과 Hook이 함께 갱신되도록 설계한 거예요. 프론트엔드 개발자는 API의 세부 스펙을 직접 해석하지 않아도 되고, 생성된 Hook을 import해서 사용하는 것만으로도 타입 안전하게 API를 호출할 수 있게 되었어요.

또한 Mock Hook도 함께 생성할 수 있도록 구성해, 백엔드가 아직 준비되지 않은 단계에서도 동일한 인터페이스로 개발을 진행할 수 있었어요. 이후 실제 API가 연결되더라도, 사용하는 Hook의 형태는 그대로 유지되기 때문에 코드 수정 범위도 최소화할 수 있었습니다.

결과적으로
자연어 명세 → OpenAPI → React Hooks
의 흐름이 하나의 자동화된 파이프라인으로 연결되었고, 명세 변경이 생겨도 “스펙 수정 → 재생성”이라는 일관된 개발 루프를 유지할 수 있게 되었어요.

## 꿀팁 


