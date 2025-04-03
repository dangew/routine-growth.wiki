# ✅ Spring Security + JWT 구조 설계 리뷰

이 문서는 Spring Security 기반 JWT 인증 구조에서  
`401 Unauthorized vs 403 Forbidden` 문제가 발생한 원인을 분석하고,  
구조 설계가 적절했는지를 평가합니다.

---

## ✅ 구조 요약 (현재 설계)

| 역할 | 클래스 | 설명 |
|------|--------|------|
| 인증 토큰 추출 및 검증 | `JwtFilter` | 쿠키에서 JWT 추출, 유효성 검사, `SecurityContext`에 사용자 등록 |
| 인증 요구 조건 설정 | `SecurityConfig` | 특정 API는 `.authenticated()`로 보호 |
| 인증 실패 응답 처리 | `AuthenticationEntryPoint` (커스텀 설정) | 인증 안 된 경우 명시적으로 `401 Unauthorized` 리턴 |
| 도메인 처리 | `RoutineController` | 실제 비즈니스 로직 처리 (루틴 생성 등) |

✅ **역할 분리가 명확하고, 이상적인 JWT 인증 흐름 구조입니다.**

---

## ❓ 문제가 발생한 지점: "토큰 없이 요청 시 403 Forbidden"

### ✅ 기대 동작:
- JWT가 없거나 유효하지 않으면 → `401 Unauthorized`

### ❌ 실제 동작:
- Spring Security가 기본적으로 `403 Forbidden`을 리턴
- 이유: `AuthenticationEntryPoint`가 없거나, 기본 설정이 form 로그인 기반이라 JWT 흐름과 안 맞음

---

## ✅ 해결 방법: 커스텀 `AuthenticationEntryPoint` 설정

```java
http.exceptionHandling(exception -> exception
    .authenticationEntryPoint((request, response, authException) -> {
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        response.setContentType("application/json");
        response.getWriter().write("{\"message\": \"Unauthorized - token required\"}");
    })
);
```

## Spring의 기본 설정인 form login을 어떻게 jwt로 바꾸는가?

```java
http
  .formLogin(AbstractHttpConfigurer::disable)
  .httpBasic(AbstractHttpConfigurer::disable)
  .sessionManagement(sess -> sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
  .addFilterBefore(jwtFilter/* 커스텀한 jwt용 필터 */, UsernamePasswordAuthenticationFilter.class)
  .exceptionHandling(...) // EntryPoint 설정
```