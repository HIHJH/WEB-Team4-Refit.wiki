<br/>
백엔드 API가 아직 준비되지 않은 상황에서, 프론트엔드 개발을 시작해야 한다면 어떻게 해야 할까요? 리핏 프론트엔드 팀에서는 자연어로 작성된 API 명세를 OpenAPI(Swagger) 스펙으로 변환하는 기능과, 해당 OpenAPI에서 React Hooks를 생성하는 기능을 구축해 OpenAPI 주도 개발을 진행했어요.


<img height="300" alt="Gemini_Generated_Image_48qsjp48qsjp48qs (1)" src="https://github.com/user-attachments/assets/c4dbd960-2d86-48ed-98e8-f396a50c8766" />


## API 명세 -> OpenAPI  
첫 단계는 자연어로 기록되어 있는 API 명세를 구조화하는 작업이에요. DB 설계와 API 형식은 토론을 통해 어느 정도 합의가 되었지만, 아직 백엔드 구현은 완료되지 않은 상태였어요. 즉, 어떤 엔드포인트가 필요하고 요청과 응답이 어떤 형태여야 하는지는 정해졌지만, 실제 서버는 존재하지 않는 상황이었죠.

<img width="1056" height="341" alt="Screenshot 2026-02-24 at 8 44 49 PM" src="https://github.com/user-attachments/assets/b3541a59-ac64-4fdc-a228-6ec4bc5f4206" />


이 상태에서 API 스펙을 손코딩으로 옮기게 되면, 사람이 Op[enAPI  JSON을 작성해야 하고, 필드 이름이나 타입을 하나씩 확인하면서 작성해야 해요. 명세가 조금만 바뀌어도 다시 수정해야 하고, 사람이 개입하는 만큼 오타나 구조 누락이 발생할 가능성도 높아집니다. 결국 “계약을 명확히 하기 위해 만든 OpenAPI”가 또 다른 수작업의 대상이 되어버리는 거죠.


리핏 팀은 이 문제를 해결하기 위해 Workflow Automation을 도와주는 n8n이라는 툴을 이용해 Notion -> Google Vertex Chat Model -> GitHub Create 



## OpenAPI -> React Hooks 