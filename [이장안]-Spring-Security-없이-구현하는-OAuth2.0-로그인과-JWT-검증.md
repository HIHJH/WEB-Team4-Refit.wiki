# Spring Security 없이 구현하는 OAuth2.0 로그인과 JWT 검증

## 1. 배경
Refit 프로젝트는 스프링 시큐리티(`Spring Security`) 의존성을 사용하지 않고 **OAuth2 인증 흐름과 JWT 토큰 검증 시스템을 백엔드에서 직접 구현**했습니다. 

통상적인 많은 백엔드 서비스들이 `spring-boot-starter-oauth2-client`를 통해 구글 로그인을 연동합니다. 그렇다면 왜 우리 프로젝트는 굳이 이런 자동화된 프레임워크를 배제했을까요? 

### 1.1 왜 Spring Security를 사용하지 않았는가?
Spring Security는 수많은 필터 체인(Filter Chain)과 인증 객체(`Authentication`) 생성 과정이 블랙박스처럼 얽혀 있어서, 보안 체계의 전반적인 동작 원리를 파악하기 이전에 세팅만 하다가 끝나는 경우가 많습니다.
본 프로젝트에서는 "JWT 토큰 검증은 어떻게 이루어지는가?" "OAuth2 콜백과 Redirect 과정은 서버에서 어떻게 처리되는가?" 에 대한 **본질적인 이해와 제어권 확보**를 목표로 삼고, 학습과 개발 효율을 위해 직접 코드를 구현하기로 결정했습니다.

---

## 2. OAuth2 직접 구현하기: 컨트롤러부터 외부 통신까지

구글 로그인은 다음과 같은 표준 OAuth2.0 인가 코드(Authorization Code) 기반의 흐름을 따릅니다. 
1. 클라이언트가 특정 엔드포인트에 진입해 구글 로그인 페이지로 Redirection.
2. 사용자가 로그인하면 구글이 `code`와 `state` 값을 쿼리 파라미터로 콜백 URI로 전달.
3. 서버는 전달받은 `code` 로 구글 서버에 AccessToken 요청.
4. 발급받은 AccessToken으로 사용자 정보(Profile, Email 등)를 요청하여 서비스 DB에 회원가입 시키거나 JWT 토큰 페어 반환.

### 2.1 State 토큰 내 OriginType 식별 로직 탑재
통상적으로 `state` 파라미터는 CSRF 공격을 방어하기 위한 무작위 난수(UUID)를 담아 전달하지만, 본 프로젝트에서는 이 값을 더 똑똑하게 활용했습니다. 클라이언트가 접근한 **OriginType(예: 웹, 모바일, 관리자 페이지 등)** 정보를 `OAuth2StateJwt` 토큰 안에 직접 인코딩하여(Payload에 탑재) `state`로 넘긴 것입니다.
이후 콜백이 도달했을 때 `jwtDecoder.decodeOAuth2StateJwt(state)`를 통해 클라이언트의 출처를 안전하게 복원하고 검증할 수 있었습니다.

### 2.2 RestClient를 활용한 깔끔한 외부 HTTP 통신
서버 간 통신(Google 서버에 AccessToken 및 UserInfo 요청)을 위해 Spring 3.2 최신 문법인 `RestClient`를 활용했습니다.

```java
// Google에 액세스 토큰을 요청하는 메서드
private GoogleTokenResponse fetchAccessToken(String code) {
    MultiValueMap<String, String> body = new LinkedMultiValueMap<>();
    body.add("code", code);
    body.add("client_id", oauth2Property.google().clientId());
    body.add("client_secret", oauth2Property.google().clientSecret());
    body.add("redirect_uri", getRedirectUri());
    body.add("grant_type", "authorization_code");

    return restClient.post()
            .uri("https://oauth2.googleapis.com/token")
            .contentType(MediaType.APPLICATION_FORM_URLENCODED)
            .body(body)
            .retrieve()
            .onStatus(HttpStatusCode::is4xxClientError, (req, res) -> {
                throw new CustomException(INVALID_OAUTH2_CODE);
            })
            .onStatus(HttpStatusCode::is5xxServerError, (req, res) -> {
                throw new CustomException(EXTERNAL_OAUTH2_SERVER_ERROR);
            })
            .body(GoogleTokenResponse.class);
}
```
HTTP 4xx 응답과 5xx 응답을 `onStatus(...)` 콜백을 통해 프로젝트 자체 커스텀 예외(`CustomException(INVALID_OAUTH2_CODE)`) 구조로 명확히 매핑시켜, 예외 처리를 전역 `GlobalExceptionHandler`에서 핸들링하도록 설계할 수 있었습니다.

---

## 3. JWT 컴포넌트의 진화: Utils에서 Service/Encoder/Decoder로

프로젝트 초기, 많은 예제 코드들이 그러하듯 저희도 JWT 발급과 검증 로직을 하나의 `JwtUtil` 클래스에 모두 몰아넣고 사용하기 시작했습니다. 하지만 코드가 점차 길어지면서 "이 객체가 혼자 너무 많은 책임을 지고 있는 건 아닐까?" 하는 객체지향적인 의문이 들었습니다.

결국 단일 책임 원칙(SRP)을 지키고 결합도를 낮추기 위해, 한 덩어리였던 JWT 컴포넌트를 다음과 같이 명확한 역할 단위로 쪼개어 재설계했습니다.
1. **`JwtEncoder`**: 오직 토큰을 생성(`Jwts.builder()`)하는 책임을 가집니다.
2. **`JwtDecoder`**: 서명을 확인하고 토큰을 파싱(`Jwts.parserBuilder()`)하여 객체로 변환하는 책임을 가집니다.
3. **`JwtValidator`**: 디코딩된 객체의 유효성(만료, 타입 충돌 등)을 검증합니다.
4. **`JwtService`**: 레포지토리와 협력해 토큰을 저장(Redis 등)하고 회전(Rotation)시키는 상위 비즈니스를 관장합니다.

이렇게 분리함으로써 얻은 가장 큰 이점은 **테스트 용이성**이었습니다. 검증 로직만 따로 떼내어 단위 테스트하기 유연해졌고, 의존성이 명확해져 유지보수도 훨씬 수월해졌습니다.

### 3.1 토큰 검증의 유연성: DecodedJwt 객체 모델링

토큰 객체를 설계하면서 깊게 고민했던 부분은 **예외 처리 방식**이었습니다. 토큰 검증 시 발생하는 `ExpiredJwtException`을 컨트롤러나 필터 단에서 어떻게 우아하게 핸들링할 수 있을지가 관건이었습니다.

만약 `JwtDecoder`가 만료된 토큰을 만났을 때 바로 예외를 위로 던져버린다면, AuthController의 재발급(`reissue`) 로직 입장에서는 이 토큰 내부에 들어있던 "사용자 식별 정보"나 "토큰 타입"을 꺼내볼 기회조차 잃고 Catch 블록으로 빠지게 됩니다.

이를 해결하기 위해 `jjwt`가 던지는 예외를 내부에서 우선 잡은 뒤, 다음과 같이 커스텀한 **`DecodedJwt`** 래퍼(Wrapper) 객체를 만들어 반환하도록 설계했습니다.

```java
public record DecodedJwt(Claims claims, DecodedJwtType type, boolean isExpired) {
    public static DecodedJwt createUnexpired(Claims claims) { ... }
    public static DecodedJwt createExpired(Claims claims) { ... }
}
```

```java
// `JwtDecoder` 내부 로직의 일부
private DecodedJwt decode(String encodedJwt, DecodedJwtType expectedType, ErrorCode toThrowErrorCode) {
    try {
        Claims claims = jwtParser.parseClaimsJws(encodedJwt).getBody();
        return DecodedJwt.createUnexpired(claims);
    } catch (ExpiredJwtException e) {
        // 만료된 토큰이라도 내부에 있던 Claims 정보는 살려서 응답 객체로 만든다
        return DecodedJwt.createExpired(e.getClaims());
    } catch (JwtException e) {
        // 조작되거나 손상된 완전히 불량한 토큰
        throw new CustomException(toThrowErrorCode);
    }
}
```

이렇게 만료된 `Access Token`이 들어왔을 때, 파싱된 Claims 정보를 유실하지 않고 `isExpired = true` 플래그가 세팅된 상태로 호출부( Service, Filter )로 온전히 전달할 수 있게 되었습니다. 단순히 예외로 흐름을 끊는 것이 아니라, **객체 자체가 스스로의 상태(만료 여부)를 메시지로 전달**할 수 있게 만든 객체지향적인 개선점이었습니다.

---

## 4. 안전하게 토큰을 재발급하기 위한 동시성 제어

토큰 생태계를 직접 구현하며 또 하나 부딪힌 난관은 **Refresh Token Rotation (RTR)** 방식에서의 **다중 요청 동기화** 문제였습니다.
클라이언트가 AccessToken을 갱신하기 위해 RefreshToken을 보낼 때마다 기존 토큰을 폐기하고 새 토큰을 발급(RTR)하는데, 네트워크 지연이나 브라우저 멀티 탭으로 인해 **동일한 토큰 재발급 요청이 찰나에 복수 개 도달**할 수 있습니다.

**Race Condition 발생 시나리오:**
1. **요청 A**가 검증을 통과하고, 새 토큰을 발급받기 위해 기존 토큰을 Redis에서 삭제합니다.
2. 미세한 차이로 뒤따라오던 **요청 B**는 기존 토큰으로 검증을 시도합니다. 
3. 이미 요청 A에 의해 토큰이 지워졌으므로 저장소에서 찾을 수 없습니다.
4. 서버는 이를 **"누군가 이미 사용된(지워진) 토큰으로 접근했다 = 토큰이 탈취되었다"**로 간주해 예외(`RefreshTokenTheftException`)를 던지고 모든 기기의 로그아웃을 유발합니다.

### 4.1 애플리케이션 레벨의 로컬 락(ReentrantLock) 도입
다중 요청이 동시에 토큰 갱신 로직을 타지 못하도록 팀에서 공통으로 구현해둔 `ConcurrentHashMap`과 `ReentrantLock` 기반의 유틸리티 클래스인 `KeyLockUtil`을 적용했습니다.

```java
@Service
@RequiredArgsConstructor
public class JwtService {

    private final KeyLockUtil<String> keyLockUtil;
    
    public TokenReissueResultDto rotateRefreshToken(...) {
        ReentrantLock lock = keyLockUtil.acquire(email);
        try {
            // 1. 이미 다른 스레드에 의해 지워졌는지 확인 (중단)
            if (!refreshTokenRepository.existsById(encodedRefreshJwt)) {
                refreshTokenRepository.deleteByEmail(email); // 탈취 의심, 강제 로그아웃
                throw new RefreshTokenTheftException(originType);
            }

            // 2. 새로운 토큰 발급 및 기존 토큰 교체 (RTR)
            Instant issuedAt = Instant.now();
            String newAccessToken = jwtEncoder.encodeAccessJwt(...);
            String newRefreshToken = jwtEncoder.encodeRefreshJwt(...);

            refreshTokenRepository.deleteById(encodedRefreshJwt);
            refreshTokenRepository.save(RefreshToken.create(newRefreshToken, email, ...));

            return TokenReissueResultDto.createReissueProcessed(...);
        } finally {
            keyLockUtil.release(email, lock);
        }
    }
}
```

이 구조를 도입하여 첫 번째 요청이 작업을 마친 뒤 락을 반환하고 대기하던 다음 요청들이 락을 받아 `탈취 의심` 분기로 올바르게 평가되는 **정합성 있는 로직**을 완성했습니다.
단순히 프레임워크를 걷어내는 것을 넘어, 마이크로서비스 확장에 대비해 *향후 Redisson 기반의 분산락으로 고도화해야겠다*는 실무적인 트러블슈팅 경험을 얻을 수 있었습니다.

---

## 5. User 모듈 및 Industry/JobCategory 통합
유저가 최초로 소셜 로그인(가입 대상자)을 한 경우, 직군(JobCategory)과 산업군(Industry) 메타데이터를 저장소 테이블과 연관관계로 묶어(`@ManyToOne`) 주는 것이 필요했습니다. 

```java
@Transactional
public TokenPairDto signUp(UserSignUpRequest userSignUpRequest) {
    var industry = industryRepository.findById(...)
            .orElseThrow(() -> new CustomException(INDUSTRY_NOT_FOUND));

    var jobCategory = jobCategoryRepository.findById(...)
            .orElseThrow(() -> new CustomException(JOB_CATEGORY_NOT_FOUND));

    userValidator.validateEmailNotConflict(requestUserContext.getEmail());

    var user = User.create(... industry, jobCategory);
    userRepository.save(user);

    return jwtService.publishTokenPair(user.getEmail(), user.getId());
}
```
프론트엔드로부터 받은 프로필 설정 데이터로 트랜잭션을 실행하고, `JwtService.publishTokenPair`를 호출하는 식의 결합도 낮은 도메인 상호 작용이 이뤄졌습니다.

---

## 6. 회고 및 느낀 점

보안과 관련해 모든 것을 직접 구현해보며 다음을 정리해 볼 수 있었습니다.
1. Spring Security의 필터 체인 안에서 숨겨졌던 서블릿 흐름(Cookie 파싱 → Token 검증 → SecurityContextHolder)이 전부 다 가시적인 `JwtValidator` 및 필터 객체의 인터페이스로 떨어지게 되었습니다. 코드를 트래킹하기 매우 투명해졌습니다.
2. 예외가 발생할 때 Security의 복잡한 `AuthenticationEntryPoint` 등의 구성 대신, 평범한 `CustomException`이 터지게 됨으로써 API 응답 규격을 통일(`ApiResponse`)하기 매우 쉬웠습니다.

물론, Oauth Provider(Google 이외에 Kakao, Apple 등)가 늘어나게 되면 `ClientRegistration`에 대한 공통화 추상화 작업을 진행해야 하는 등 라이브러리가 제공해주던 유연한 구조를 직접 짜야 하는 한계점도 분명 있습니다. 하지만 **한 번쯤은 시도해볼 만한 인프라 걷어내기** 였다고 생각합니다.
