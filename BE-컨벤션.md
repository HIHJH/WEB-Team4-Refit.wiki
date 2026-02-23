## 1) 우리가 중요하게 생각하는 것
<img width="500px" height="300px" alt="BE_Convention" src="https://github.com/user-attachments/assets/616f151b-80f8-4e52-a394-58fad332033d"/>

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
- Controller 클래스: `@Tag`
- Controller 메서드: `@Operation(summary, description)`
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

## 4) 코드 컨벤션
### DTO
- DTO는 **record** 사용
- 생성은 **정적 팩토리 메소드** 사용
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

### 공통 응답
- `ApiResponse` 모든 응답의 공통 응답으로 사용한다.
```java
public record ApiResponse<T>(
        @NotNull boolean isSuccess,
        @NotNull String code,
        @NotNull String message,
        T result) {}
```

### 엔티티
- `NoArgsConstructor` 의 접근제한자는 `protected` 로 한다.
- 생성은 `create()` 정적 팩토리 메소드를 사용한다.
- 엔티티의 기본값은 `create()` 메소드 안에서 작성한다.
- 케이스에 따라 서로 다른 인스턴스를 생성하는 경우, 각각의 상황에 맞는 정적 팩토리 메소드를 정의한다.

### 유틸리티 클래스
- `@Component`로 등록 → 스프링 빈으로 관리

### Static import
- `ErrorCode`, `ResponseCode`는 **static import** 허용(클래스명 생략)
- 그 외는 static import 지양(클래스명 명시)

### Controller 작성 룰
- response가 있다면 var로 빼서(임시 변수) 반환 형태 정리
- 예시
```java
    public ResponseEntity<ApiResponse<InterviewCreateResponse>> createInterview(
            @Valid @RequestBody InterviewCreateRequest request) {
        var body = interviewService.createInterview(request);
        var response = ApiResponse.success(COMMON201, body);
        return ResponseEntity.ok(response);
    }
```

### Service 작성 룰
`@Transactional`은 메서드마다 명시 (readOnly 포함)
엔티티가 있다면 조회 시 Id 대신 엔티티 기반 사용(문서 기준 룰)

### 어노테이션 순서
1. Swagger
2. Spring 관련
3. Jakarta Persistence (`@Entity`, `@Table` 등)
4. Lombok
5. 기타(로그 등)
- 같은 그룹 내에서는 길이순

## 5) 예외/에러 처리 컨벤션
### 예외 처리
- 예외는 ****CustomException****에서 통합 처리

### 에러 코드 구조
- 상태코드 + 에러코드 + 에러메시지
- “에러코드”는 서비스 내부에서 사용하는 ****에러 Enum 이름 자체****를 활용

### 에러코드 네이밍
- 기본: {상황}_{이유}
  - 예: `INTERVIEW_NOT_FOUND`

### 상황 디테일 원치
- 프론트 분기에서 필요하지 않다면, ****세부적으로 나누지 않는다.****

## 6) 테스트 컨벤션
### 테스트 패키지 구조
```plainText
test
├── integration
│   ├── core
│   │   ┕── IntegrationTest.java
│   ├── interview
│   │   ├── InterviewIntegrationTest.java
│   │   ┕── InterviewMyIntegrationTest.java
│   │
│   │   ...
│   ┕── qnaset
│
┕── unit
    ├── interview
    ├── qnaset
    ├── user
        ...
```

### 테스트 메소드/스타일
- 테스트 메소드명: **한글**
- `@DisplayName` 사용 X
- `// given // when // then` 주석으로 구분

### 작성 원칙
- 단위 테스트
  - Validator에 대해서는 필수로 작성, 나머지는 중요성이 높은 경우에만
  - 관련 이슈에서 함께 작성
- 통합 테스트
  - REST-Assured 사용
  - `core/IntegrationTest`를 상속하여 작성
  - 도메인별 통합 테스트는 별도 이슈로 작성

### 라이브러리
- JUnit 5
- Mockito
- REST-Assured (참고 링크: <a href="https://loopstudy.tistory.com/427">https://loopstudy.tistory.com/427</a>)

## 7) PR 리뷰 룰
- **부드러운 말투**
- 같은 주제로 2번 이상 채팅 핑퐁 -> 대면 대화로
- 리뷰 기한(권장)
  - 오전 PR -> 당일 오후까지
  - 오후 PR -> 다음날 오전까지
  - 리뷰 없으면 편하게 리마인드 요청
- 리뷰 내용에 제한은 없음

## 8) API URL 설계
- 컬렉션 이름 **단수**
- RESTful 지향
- path에 ****동사 사용 지양****