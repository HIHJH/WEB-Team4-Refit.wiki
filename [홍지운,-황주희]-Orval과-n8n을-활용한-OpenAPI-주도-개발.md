<br/>
백엔드 API가 아직 준비되지 않은 상황에서, 프론트엔드 개발을 시작해야 한다면 어떻게 해야 할까요?


리핏 프론트엔드 팀에서는 OpenAPI(Swagger)를 단순한 문서가 아니라, 개발의 기준점이 되는 중심 축으로 두고 개발을 진행했어요. 그렇게 하기 위해서는 API 명세(자연어)를 OpenAPI 스펙으로 구조화해주는 앞단 작업이 필요하고, 그 OpenAPI로부터 실제로 사용할 수 있는 React Hook을 생성해주는 뒷단 자동화가 필요해요.

API 명세 → OpenAPI 스펙 → React Hooks 생성의 흐름을 구현하기 위해 Orval과 n8n을 사용했어요.


<img height="500" alt="Gemini_Generated_Image_48qsjp48qsjp48qs (1)" src="https://github.com/user-attachments/assets/c4dbd960-2d86-48ed-98e8-f396a50c8766" />


** 