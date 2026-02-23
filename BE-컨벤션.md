## 1) 우리가 중요하게 생각하는 것
### 우선순위
1. **프로젝트 완성도** (기능 구현)
2. **프로젝트 안정성** (예외 처리)
3. **프로젝트 성능**

### 지양하는 것
- 오버엔지니어링 (기술은 상황에 맞게)
- 기능을 완성하지 못하는 것
- “막 짜기 ↔ 클린코드” 사이의 균형을 잡지 못하고 어느 한쪽으로 치우치는 것

## 2) 기술 스택/도구 규칙
### 인증
- 소셜 로그인: 장안님 담당 예정
- 기본 로그인: 구현X

### DB
- EC2에 MySQL 직접 구동

### Swagger 작성 컨벤션
- Controller 클래스: @Tag
- Controller 메서드: @Operation(summary, description)
- 가능한 주요 성공/에러 상태코드 명시

### 코드 포맷
- spotless 도입
  - 포맷 불일치 시 `spotless check` 실패 → 빌드 실패
  - `spotless apply`로 자동 정리
- 기본 포맷 룰: **Palantir Java Format** 적용
  - https://github.com/palantir/palantir-java-format

### 배포
- Docker
- GitHub Actions

## 3) 패키지 구조
```plainText
main
├── domain
│   ├── user
│   │   ├── api
│   │   ├── service
│   │   ├── repository
│   │   ├── model
│   │   ├── dto
│   │   │   ├── request
│   │   │   ├── response
│   │   │   ├── UserSimpleDto.java
│   │   │   ┕── UserDto.java
│   │   ┕── constant
│   ├── interview
│   ┕── qnaset
│
┕── global
    ├── config
    ├── property
    ├── util
    ┕── exception
```

## 4) 네이밍/코딩 컨벤션
### DTO 규칙
- DTO는 **record** 사용
- 생성 방식은 **정적 팩토리 메소드** 사용
  - 매개변수 1개: `from(...)`
  - 매개변수 2개 이상: `of(...)`

- Request/Response
  - 특정 API에 대한 요청/응답 DTO 클래스
  - 기본: {도메인}{동작}{Request/Response}
  - 예: `InterviewCreateRequest`, `FrequentQnaSetResponse`

- DTO
  - 반복적으로 사용될 수 있는 DTO 클래스
  - 기본: {도메인}{특성 full/simple}{DTO}
  - 예: `InterviewFullDto`, `QnaSetSimpleDto`