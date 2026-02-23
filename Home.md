<div align="center">
  <br />
  <img width="200" src="https://github.com/user-attachments/assets/c0600c88-a8f7-4a80-8269-7ba1104ca3c0"/> 
  <br />

  ### 기억을 기록으로, 면접 복기 서비스 Refit
</div>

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

### 복기 대기중인 면접
아직 복기를 모두 완료하지 않은 과거 면접들을 최신순으로 조회하여 보여줍니다.   
각 면접의 상태는 다음과 같이 존재합니다.

- 기록 전   
  면접을 생성만 하고 아무런 기록을 시작하지 않은 상태입니다.
- 기록 중   
  면접을 생성하고, 자유형식의 기록만 진행한 상태입니다.
- 기록 확인   
  자유형식의 기록을 AI 로 질문 답변 분류까지 완료한 상태입니다.
- 회고 중   
  질문 답변 분류를 마치고, 각 질문/답변에 회고를 작성하는 단계입니다.
- 회고 완료   
  회고를 완료한 상태입니다. 이 상태의 면접은 `복기 대기중인 면접`에서 조회되지 않습니다.

### 다가오는 면접
<img width="977" height="399" alt="image" src="https://github.com/user-attachments/assets/c25fe67d-1b2d-45da-9a49-213ee71c85e0" />

내가 등록한 면접 중 일주일 이내에 보게 될 면접과 해당 면접과 유사한 면접에서 나왔던 관련 질문들도 함께 볼 수 있습니다.

### 맞춤 면접 질문
<img width="900" height="281" alt="image" src="https://github.com/user-attachments/assets/fddfb5a2-cb61-44e3-a4d4-e331cf1c19df" />

#### 빈출 카테고리
내가 받은 질문들의 카테고리 분류 결과에서 상위 5개 카테고리를 조회합니다.

#### 어렵게 느낀 면접 질문
내가 어려웠던 질문으로 스크랩한 질문들을 조회합니다.

#### 나의 관심 직군에서 최근 나온 질문들
<img width="900" height="391" alt="image" src="https://github.com/user-attachments/assets/833d2a25-07a4-4027-8bb8-9e15c8abfcf8" />
회원가입할 때 설정했던 관심 산업군과 직군에서 최근 나온 질문들을 조회합니다.
  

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

<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/8e1f43e6-b7c7-47d3-b849-f5267dad1c33" />

내가 입력한 질문/답변 내용을 면접을 볼 때 제출했던 자기소개서 PDF 파일과 연결지을 수 있습니다.   
질문/답변을 하나 선택하고, '자기소개서와 연결하기' 버튼을 클릭한 뒤 PDF 의 내용을 드래그하면 드래그한 내용과 질문 답변이 연결됩니다.

### 회고 작성 화면
<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/2a0142b8-a1c5-4440-9fe9-6932ab6a82f1" />

회고하기 단계에서는 내가 작성한 질문/답변 내용에 대해 제대로 답변했는지 회고를 작성할 수 있습니다.   
첫 화면에서 기록했던 내용에 회고와 관련된 내용이 있었다면 자동으로 해당 질문/답변에 대해 회고 내용도 변환되어 들어갑니다.

<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/97b99b63-5c4b-44de-87cf-578152d4b963" />

STAR 분석하기 버튼을 클릭하면 LLM 을 통해 나의 질문과 답변 내용을 기반으로 STAR 기법 분석 결과와 간단한 이유를 진단받을 수 있습니다.

<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/0c0ec424-698e-41d2-9555-a20e0b418c29" />

질문 카드의 우측 상단 스크랩 버튼을 클릭하면, 나의 질문, 답변 내용을 원하는 폴더에 스크랩 할 수 있습니다.   
기본적으로는 '어려웠던 질문' 스크랩 폴더가 존재하고, 원하는 폴더를 자유롭게 추가하여 여러 스크랩 폴더에 동시에 저장하는 것도 가능합니다.   

<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/c9d4655b-8cdc-47fc-b819-6431c590a5d5" />

마지막으로 면접 전반적으로 KPT 기법의 회고를 진행할 수 있습니다.   
이번 면접을 돌아보면서 좋았던 점, 아쉬웠던 점, 앞으로 어떻게 행동할 지 회고를 작성할 수 있습니다.

## 내 면접 모아보기
### 면접 탭
<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/34a8bbed-4781-41af-ac27-40ab10fa3a29" />

내가 회고중인 면접, 회고를 완료한 면접들을 모아볼 수 있는 화면입니다.   
임시저장 영역에서는 회고중인 면접을 이어서 회고하거나, '전체보기' 버튼을 클릭하여 면접을 삭제할 수 있습니다.

<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/f2a53ce2-de77-4e63-bf98-ccffcebd38a0" />

복기를 완료한 면접을 클릭하면 내가 복기했던 면접의 질문/답변/회고 내용을 다시 조회할 수 있습니다.   
STAR 분석을 받지 않았다면 질문/답변/회고를 모두 수정할 수 있고, STAR 분석을 받았다면 해당 질문/답변에 대해서는 회고만 수정할 수 있습니다.

### 질문 탭
<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/abf85bfb-9bc9-4b8d-a6ae-45890f621f6a" />

질문 탭에서는 내가 면접에서 받았던 질문들을 한번에 모아볼 수 있습니다.   
상단 화면에서는 내가 자주 받은 질문 유형을 카테고리로 분류하여 조회할 수 있습니다.

<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/70cd2319-d4e0-4a65-bf81-93f689ae4b09" />

질문을 클릭하면 질문/답변/회고 내용을 조회할 수 있고, 해당 질문이 나왔던 면접 정보도 조회할 수 있습니다.

### 트렌드 질문 모아보기
<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/6b99d5fd-6bb7-4662-a4a0-1708d5a77786" />

다른 유저들이 등록했던 질문들을 회사 정보를 제외하고 산업군/직군 별로 모아서 다시 볼 수 있습니다.

### 스크랩
<img width="900" height="477" alt="image" src="https://github.com/user-attachments/assets/f868c6ec-f46a-4580-8264-38ad83924498" />

면접 회고 과정에서 스크랩했던 질문들을 모아볼 수 있는 페이지입니다.   
새로운 폴더를 생성하거나, 기존 스크랩 폴더를 삭제할 수 있습니다.
