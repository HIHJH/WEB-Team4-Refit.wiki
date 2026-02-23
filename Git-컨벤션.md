## 1) 이슈
이슈는 Jira가 자동 생성합니다.
<br>

## 2) 커밋 컨벤션
### 기본 형식
`<type>: <message>`

### Type 종류
| type | 내용 | 설명 |
| -- | -- | -- |
| 🟡 feat | 새 기능 추가 | 사용자에게 보이는 기능/동작이 새로 생김 |
| 🔴 fix | 버그 수정 | 의도와 다르게 동작하던 부분을 바로잡음 |
| 🟣 refactor | 리팩토링 | 동작은 동일, 구조/가독성/성능 개선 목적의 코드 정리 |
| 🟢 test | 테스트 코드 추가/수정 | 테스트 작성, 수정, 리팩토링 |
| 🟤 chore | 기타 작업 | 빌드/설정/패키지/스크립트/CI 등 운영성 변경, 기능·버그와 무관 |
| 🟠 docs | 문서 작업 | README, 주석, 문서 사이트, 가이드 등 문서 수정 |

### 예시
<img width="595" height="164" alt="image" src="https://github.com/user-attachments/assets/eb53d4c7-8295-4755-a88c-0535b34d7a83" />
<br>

## 3)Pull Request (PR)
### PR 제목 규칙
**형식**
- `[DEV-{jira issue number}/{part}] {type}: {message}`

**예시**
- `[DEV-26/BE] feat: dev 서버 배포 자동화 스크립트 작성`
- `[DEV-5/FE] chore: 프로젝트 초기 설정`

### 템플릿
```plainText
### 관련 이슈
close #

### 작업한 내용

### PR 리뷰시 참고할 사항

### 참고 자료 (링크, 사진, 예시 코드 등)
```

### 승인
- 1명 이상의 승인을 받아야 PR을 머지 가능
- 모든 팀원의 승인을 받는 것을 권장
- 빠르게 처리해야하는 버그나 기능에 한해 Hotfix 가능 (승인 없이 머지)