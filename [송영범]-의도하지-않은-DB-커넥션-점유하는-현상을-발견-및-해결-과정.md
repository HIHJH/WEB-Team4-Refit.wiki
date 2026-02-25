## 요약
Refit의 일부 기능은 외부 LLM 호출이 필요합니다. LLM 요청은 **응답까지 수 초~수십 초가 걸릴 수 있는 장시간 I/O 작업**이라는 특징이 있어, 요청을 처리 중 DB 커넥션을 불필요하게 점유하지 않도록 `@Transactional`을 적용 범위를 조정하였습니다. 해당 구현에서 WebClient를 사용하였으며, RestClient와 차이를 확인하기 위해서 부하 테스트를 진행했습니다. 이 과정에서 예상과 달리 DB 커넥션이 장시간 점유되며 커넥션 풀이 고갈되는 문제를 발견했습니다. 원인을 추적한 결과 이 현상이 OSIV(Open Session In View)와 관련 있음을 확인했습니다.

## 테스트 방법
### 부하 생성 도구: JMeter
- Test Plan 구성
<img width="346" height="382" alt="image" src="https://github.com/user-attachments/assets/4e466d12-2db3-4f57-8bb4-dd55a6b4075e" />

### 테스트 시나리오
- 테스트 계정 N개가 동시에 아래 시나리오를 수행

**Once Only Controller**
  1. Auth 인증 (Access token은 HTTP Cookie Manager 에서 관리)
  2. Interview 생성 요청
  3. QnaSet 생성 요청

**Loop Controller**

  4. StarAnalysis 생성 요청 (외부 API 호출 포함/5~10초 소요)
  5. StarAnalysis 삭제

- Loop Controller의 4~5를 반복
- 즉 약 N건의 Star분석 생성 요청이 동시에 처리되는 상황을 가정

### 테스트 대상 (변수)
StarAnalysis 생성 API는 WebClient를 기반으로 구현되어 있습니다. 동일한 동작을 수행하되 RestClient를 기반으로 구현한 API를 추가로 만들었습니다. 두 구현에 대해 동일한 시나리오를 실행하였습니다.

## 테스트 결과
### 실행 결과
- 특정 시점 이후 다수 요청이 실패
- 실패 원인은 **HikariConnectionPool 고갈 → Connection Timeout**
- 외부 LLM 요청이 진행되는 약 10초 동안 **DB 커넥션이 계속 점유**되면서 풀이 빠르게 소진
- WebClient 구현은 LLM 요청 시간 동안 DB 커넥션을 점유하지 않도록 설계하였지만 실제로는 의도대로 동작하지 않음을 확인

### 에러 로그
```java
 WARN 15461 --- [refit] [io-8080-exec-50] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 0, SQLState: null
ERROR 15461 --- [refit] [io-8080-exec-50] o.h.engine.jdbc.spi.SqlExceptionHelper   : HikariPool-1 - Connection is not available, request timed out after 30005ms (total=10, active=10, idle=0, waiting=64)
ERROR 15461 --- [refit] [io-8080-exec-50] c.s.r.g.e.GlobalExceptionHandler         : Exception: Could not open JPA EntityManager for transaction
```

## 설계 미스 및 해결
- 문제의 핵심 원인은 `@Transactional` 범위를 짧게 잡는 것만으로 DB 커넥션 점유를 제어할 수 있다고 가정한 설계에 있었다.
- 실제로는 `spring.jpa.open-in-view=true` (OSIV 활성화) 상태에서 요청 범위 동안 `EntityManager(Session)`가 유지되었고, 컨트롤러가 `CompletableFuture`를 반환하면서 **요청 종료 시점이 외부 LLM 응답 완료 시점까지 연장**되었다.
- 그 결과 요청 초반에 획득한 DB 커넥션이 LLM 대기 시간 동안 반납되지 않아 Hikari 커넥션 풀 고갈이 발생했다.
- 즉, 외부 API 호출 구간을 비동기화(WebClient)했더라도, OSIV가 켜진 상태에서는 JPA 세션 수명이 요청 전체에 종속되어 설계 의도가 무력화될 수 있다.
- spring.jpa.open-in-view=false로 변경하여 요청 범위 EntityManager 유지 동작을 제거했고, 이후 LLM 대기 구간에서 DB 커넥션을 점유하지 않도록 개선했다.