<div align="center">
  <img width="200" src="https://github.com/user-attachments/assets/c0600c88-a8f7-4a80-8269-7ba1104ca3c0"/> 
  <br />

  ### 기억을 기록으로, 면접 복기 서비스 Refit

  <p>
    <a href="https://api.refit.my/swagger-ui/index.html">Swagger</a>
    &nbsp; | &nbsp; 
    <a href="https://jira.external-share.com/issue/433665/lookback">Jira Board</a>
    &nbsp; | &nbsp;
    <a href="https://www.figma.com/design/1bTgPqgo2ISeKo9rg0uXVY/-4%ED%8C%80--%EC%B5%9C%EC%A2%85%EC%82%B0%EC%B6%9C%EB%AC%BC-%ED%95%B8%EB%93%9C%EC%98%A4%ED%94%84?node-id=11706-13638&t=d15cAGb98gYZbypL-1">Figma</a>
    &nbsp; | &nbsp; 
    <a href="https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/wiki">GitHub Wiki</a>
  </p>
</div>


## 🎤 서비스 소개
리핏은 면접 경험을 체계적으로 관리할 수 있도록 도와주는 면접 복기 서비스에요. 

리핏 팀에서 22명의 취준생을 대상으로 유저 인터뷰를 시행한 결과, **'면접 복기를 제대로 하지 못해서 면접 경험이 유의미한 자산으로 남지 못하는'** 문제를 발견했어요.   
이를 해결하기 위해 면접 복기를 세 단계로 구조화하고, 각 단계에 맞는 핵심기능을 설계했어요.
<br/>

<img alt="Screenshot 2026-01-30 at 2 17 15 PM" src="https://github.com/user-attachments/assets/f289d34a-25cf-49b7-9868-8abbc499a2c0" />

### 면접 질답 기록 단계
* 형식 고민 없이 글이나 음성으로 편하게 면접 내용을 입력하면, AI가 질문과 답변을 자동으로 분류해줘요.
* 면접 질문이 자소서의 어느 부분에서 나왔는지 하이라이트로 표시해 서로 묶을 수 있어요.
* 대면 면접 직후에도 편하게 기록할 수 있게 모바일 웹을 지원해요.

### 면접 회고 기록 단계
* 자동 분류된 질답에 개별 회고를 남길 수 있어요.
* AI가 내 답변을 [STAR 기법](https://en.wikipedia.org/wiki/Situation,_task,_action,_result)으로 분석해, 부족한 점이 무엇인지 알려줘요.
* 한 면접에 대한 전체적인 회고를 할 수 있게 [KPT 기법](https://techblog.woowahan.com/2677)을 지원해요.

### 면접 데이터 재사용 단계
* 내 면접 성과를 알기 쉽게 대시보드에서 차트와 그래프로 보여줘요.
* 내 기록뿐만 아니라, 다른 유저들이 공유한 면접 질문도 확인할 수 있어요.
<br/>

## 홈
<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/7591cf31-af43-4c23-a1cd-1db0b033f2fc" />

홈 화면에서는 헤드라인, 면접 캘린더, 복기 중인 면접들, 다가오는 면접 등 면접 복기와 관련된 데이터들을 조회할 수 있습니다.

### 헤드라인
**헤드라인**은 다양한 상황에 맞춰 서비스 이용자들이 해당 상황에서 Refit의 적절한 기능을 사용할 수 있도록 안내합니다.

- 면접을 등록하지 않은 경우 (서비스 최초 이용시)
면접 복기를 시작할 수 있도록, '면접 복기' 페이지로 안내

- 일주일 이내에 예정된 면접이 존재하는 경우
해당 면접과 유사한 면접 질문을 찾아보고 대비할 수 있도록, '질문 트렌드 조회' 페이지로 안내

- 일주일 이내에 예정된 면접이 존재하지 않고, 과거에 복기중인 데이터가 존재하는 경우
나의 과거 면접 복기를 이어서 진행할 수 있도록, 임시저장된 복기 데이터가 존재하는 '내 면접 모아보기' 페이지로 안내

- 모든 면접을 복기하고, 일주일 이내 예정된 면접도 없는 경우
나의 과거 면접 복기 기록을 확인할 수 있도록, 복기 완료한 면접 데이터가 존재하는 '내 면접 모아보기' 페이지로 안내

## 면접 복기
### 면접 기록 화면
<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/054ecd7c-e9c7-4e68-b718-77489d27d308" />

정해진 형식없이 자유롭게 면접 경험을 기록하는 화면입니다.
글자를 타이핑하여 입력하거나, STT를 활용하여 음성으로 면접 내용을 기록할 수 있습니다.
1초이상 글자가 입력되지 않으면 현재까지 입력한 내용을 자동으로 임시 저장합니다.

### 기록 확인 화면
<img width="900" height="437" alt="image" src="https://github.com/user-attachments/assets/632c7401-289b-4358-83c7-6144d001765f" />

내가 입력한 기록을 LLM을 통해 질문과 답변으로 분리합니다.
분리한 내용을 확인하고, 질문과 답변을 수정하거나, 새로운 질문/답변 기록을 추가할 수 있습니다.

