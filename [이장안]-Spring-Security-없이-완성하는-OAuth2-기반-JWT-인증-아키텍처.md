# Spring Security 없이 완성하는 OAuth2 기반 JWT 인증 아키텍처

## 1. 배경
Refit 프로젝트는 백엔드 아키텍처 설계 단계부터 **스프링 시큐리티(`Spring Security`)를 사용하지 않는다는 기술 제약 사항**이 있었습니다.

보안 프레임워크 없이 백지에서 복잡한 OAuth2 인증인가 흐름을 직접 구현해야 했기에 "전역적인 로그인 필터 처리는 어떻게 하고, 컨트롤러에서 현재 사용자는 어떻게 가져와야 할까?"와 같은 구조적인 고민이 시작되었습니다. 

이를 해결하기 위해 **스프링 시큐리티가 내부적으로 인증/인가를 어떻게 처리하고 있는지 그 핵심 구조를 참고해 직접 구현**해 보기로 결정했습니다. 
시큐리티가 제공하는 `Filter -> Authentication -> SecurityContextHolder`라는 훌륭한 핵심 원리를 차용하되, 우리 프로젝트에 필요한 부분만 뽑아 더 가볍고 간결한 커스텀 아키텍처로 녹여낸 과정을 공유합니다.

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

결국 단일 책임 원칙(SRP)을 지키고 결합도를 낮추기 위해, 한 덩어리였던 JWT 컴포넌트를 다음과 같이 역할 단위로 쪼개어 재설계했습니다.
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

이렇게 만료된 `Access Token`이 들어왔을 때, 파싱된 Claims 정보를 유실하지 않고 `isExpired = true` 플래그가 세팅된 상태로 호출부( Service, Filter )로 전달할 수 있게 되었습니다. 단순히 예외로 흐름을 끊는 것이 아니라, 객체 자체가 스스로의 상태(만료 여부)를 메시지로 전달할 수 있게 개선했습니다.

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

이 구조를 도입하여 첫 번째 요청이 작업을 마친 뒤 락을 반환하고, 대기하던 다음 요청들이 락을 받아 `탈취 의심` 분기로 평가되는 정합성 있는 로직을 구성했습니다.
향후 서버 인스턴스가 확장될 경우, 데이터베이스나 Redisson 기반의 분산락으로 고도화할 계획입니다.

---

## 5. SecurityContextHolder를 대체하는 커스텀 사용자 컨텍스트

이제 OAuth2 서비스를 통해 토큰을 발급받았습니다. 그렇다면 이 토큰을 들고 API를 호출할 때, **컨트롤러 계층에서 현재 로그인한 사용자가 누구인지**는 어떻게 식별할까요? 

스프링 시큐리티에서는 이 과정을 `SecurityContextHolder`와 `Authentication` 객체가 담당하지만, 본 프로젝트는 이를 `@RequestScope` 빈을 활용한 `RequestUserContext`로 대체했습니다.

### 5.1 JwtAuthenticationFilter와 컨텍스트 주입
인증된 API 요청이 들어오면 직접 커스텀한 `JwtAuthenticationFilter`가 쿠키에서 토큰을 추출해 검증합니다. 통과 후엔 토큰에서 추출한 `userId`와 `email`을 `RequestUserContext`에 주입합니다.

```java
// JwtAuthenticationFilter.java 
DecodedJwt accessToken = jwtDecoder.decodeAccessJwt(encodedAccessJwt);
Long userId = jwtDecoder.getUserId(accessToken);
String email = jwtDecoder.getEmail(accessToken);

// SecurityContextHolder 대신 현재 HTTP 요청 스코프 빈에 사용자 정보를 주입
requestUserContext.setEmail(email);
requestUserContext.setUserId(userId);
```

이 `requestUserContext` 객체는 단일 HTTP 요청과 생명주기를 완벽히 같이하므로(`@RequestScope`), 서비스나 컨트롤러 등 애플리케이션 내 어디서든 아래와 같이 현재 사용자 엔티티를 안전하게 꺼내 쓸 수 있습니다.
```java
@Component
@RequestScope
public class RequestUserContext {
    private String email;
    private Long userId;

    public User getRequestUser() {
        return userRepository.findById(userId)
            .orElseThrow(() -> new CustomException(USER_NOT_FOUND));
    }
}
```

### 5.2 Guest와 User의 구분

최초 소셜 로그인을 거친 사용자는 가입을 위한 이메일 프로필만 얻고 아직 DB에 `User` 엔티티가 없으므로 정식 식별자(userId)가 없는 임시 토큰(Guest Token)을 받게 됩니다.
저희는 필터 단에서 이 토큰 안에 담긴 `userId == null` 여부를 통해 사용자를 가입 전 상태(Guest)로 구분했습니다. 

```java
// JwtAuthenticationFilter.java 내부
if (isGuestRequest(userId)) {
    validateGuestRequestNotIllegal(request); // 회원가입(/api/sign-up) API만 접근 허용
    filterChain.doFilter(request, response);
    return;
}
```

---

## 6. User 모듈 연동: 소셜 로그인 사용자의 최종 회원가입

앞선 흐름을 통해 "Guest(userId가 없는 토큰 보유자)"가 유일하게 접근할 수 있는 회원가입 API(`/user/signup`)로 들어왔을 때, 비로소 로직이 User 도메인으로 넘어옵니다.

최초 소셜 로그인 가입자는 여기서 자신의 직군(JobCategory)과 산업군(Industry) 등 핵심 정보를 입력합니다.

```java
@Service
@RequiredArgsConstructor
public class UserService {

    private final RequestUserContext requestUserContext; // 1. 필터에서 세팅된 컨텍스트
    private final JwtService jwtService;
    
    @Transactional
    public TokenPairDto signUp(UserSignUpRequest request) {
        var industry = industryRepository.findById(...)
                .orElseThrow(() -> new CustomException(INDUSTRY_NOT_FOUND));
                
        // 2. 컨텍스트에서 OAuth2로 인증된 이메일 획득
        String email = requestUserContext.getEmail();
        userValidator.validateEmailNotConflict(email);

        // 3. User 엔티티 생성 및 회원가입 처리
        var user = User.create(..., industry, jobCategory);
        userRepository.save(user);

        // 4. 이제 발급된 DB의 식별자(userId)를 기반으로 정규 AccessToken 재발급
        return jwtService.publishTokenPair(email, user.getId());
    }
}
```
이로써 인증 흐름이 User 도메인의 회원 엔티티 생성과 정규 토큰 재발급으로 마무리됩니다. OAuth2 기반의 사용자 인증(Auth) 로직과 회원가입(User) 로직이 서로의 영역을 분리된 채 상호 작용합니다.

---

## 7. 회고

보안과 관련해 모든 것을 직접 통제해보며 다음을 정리해 볼 수 있었습니다.
1. Spring Security의 필터 체인 안에서 캡슐화되었던 흐름(Cookie 파싱 → Token 검증 → SecurityContextHolder 주입)을 시각화하고 `RequestUserContext`라는 빈 컴포넌트를 통해 커스텀 구현해 볼 수 있었습니다.
2. 예외가 발생할 때 Security의 `AuthenticationEntryPoint` 등의 구성 대신, 평범한 전역 필터(`JwtAuthenticationFilter`) 내에서의 `try-catch`만으로도 공통 예외 응답 규격(`ApiResponse`)을 통일할 수 있었습니다.
3. 현재는 토큰 내 `userId` 유무만으로 Guest와 회원을 직관적으로 구분하였지만, 향후에는 ADMIN 등 다양한 사용자 권한이 늘어날 것에 대비해 `Role`을 다루는 인가 시스템도 확장해보고 싶습니다.

물론, Oauth Provider(Google 이외에 Kakao, Apple 등)가 늘어나게 되면 `ClientRegistration`에 대한 공통화 추상화 작업을 진행해야 하는 등 기존 라이브러리가 제공해주던 유연한 구조를 직접 다뤄야 하는 한계점도 분명 존재합니다. 하지만 한 번쯤은 프레임워크를 관통하며 전체 아키텍처를 학습해 본 의미 있는 경험이었습니다.
