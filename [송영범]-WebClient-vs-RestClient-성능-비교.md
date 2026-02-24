## 목적
Refit의 특정 기능은 외부 LLM 호출이 필요하며, LLM 요청은 **응답까지 수 초~수십 초가 걸릴 수 있는 장시간 I/O 작업**이라는 특징이 있습니다. 이때 서버가 요청을 처리하는 동안 DB 커넥션, 요청 스레드 등 제한된 자원을 불필요하게 점유한다면 처리량(Throughput) 저하와 오류로 이어질 수 있습니다. 따라서 이번 프로젝트에서 비동기 방식의 WebClient를 사용하여 외부 LLM 호출을 구현하였는데 비동기 방식의 요청 클라이언트가 유의미한 차이를 보일 것인지에 대한 궁금증이 생겼습니다.

**RestClient, WebClient** 를 사용한 LLM 호출 상황에서 아래 요소의 차이를 비교하는 테스트를 진행하였습니다.
  - 서버 처리량(Throughput)
  - 응답시간(Latency)
  - 오류율(Error rate)
  - 자원 사용량(스레드/메모리/CPU)

## 기본 개념
### RestClient
- Spring MVC 환경에서 일반적으로 사용하는 HTTP 클라이언트
- 기본적으로 **동기/블로킹 호출**
- 외부 API 응답 대기 동안 **요청 처리 스레드(Tomcat worker)** 가 대기 상태로 점유됨

### WebClient
- Spring WebFlux(reactive) 기반 HTTP 클라이언트
- 기본적으로 **비동기/논블로킹**
- 외부 API 대기 중 스레드 점유가 적어, 동시 처리에 유리함

## 테스트 방법
### 부하 생성 도구: JMeter
- Test Plan 구성
<img width="346" height="382" alt="image" src="https://github.com/user-attachments/assets/4e466d12-2db3-4f57-8bb4-dd55a6b4075e" />

### 테스트 시나리오
- 테스트 계정 100개가 아래 시나리오를 수행한다.

**Once Only Controller**
  1. Auth 인증 (Access token은 HTTP Cookie Manager 에서 관리)
  2. Interview 생성 요청
  3. QnaSet 생성 요청

**Loop Controller**

  4. StarAnalysis 생성 요청 (외부 API 호출 포함/5~10초 소요)
  5. StarAnalysis 삭제

- Loop Controller의 4~5를 반복

## 테스트 결과 1) RestClient 기본 (최악)
### 실행 결과
- 실행 결과는 최악
- 실행 이후 일정 시점 부터 다수의 요청이 실패
- 실패 원인은 HikariConnectionPool 고갈에 의한 Hikari Connection Timeout
- 외부 LLM 요청이 진행되는 10초 동안 DB 커넥션을 점유하기 때문에 발생
- 이 상황은 정상적인 비교가 불가능하므로 LLM 요청이 처리되는 동안은 DB 커넥션을 점유하지 않도록 수정
- `@Transactional`을 해제하였기 때문에 롤백 로직이 필요하지만 테스트용이므로 작성하지 않음.

### 에러 로그
```java
 WARN 15461 --- [refit] [io-8080-exec-50] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 0, SQLState: null
ERROR 15461 --- [refit] [io-8080-exec-50] o.h.engine.jdbc.spi.SqlExceptionHelper   : HikariPool-1 - Connection is not available, request timed out after 30005ms (total=10, active=10, idle=0, waiting=64)
ERROR 15461 --- [refit] [io-8080-exec-50] c.s.r.g.e.GlobalExceptionHandler         : Exception: Could not open JPA EntityManager for transaction
```

## 테스트 결과 2) RestClient 수정

## 테스트 결과 3) WebClient


## 모니터링 도구
### Spring Boot Actuator + Micrometer + Prometheus/Grafana
