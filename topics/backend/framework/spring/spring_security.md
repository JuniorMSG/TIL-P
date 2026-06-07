스프링 시큐리티에 대해 상세히 설명해드리겠습니다.

# 스프링 시큐리티 (Spring Security)

## 1. 개요
스프링 시큐리티는 스프링 기반 애플리케이션의 보안(인증과 권한, 인가 등)을 담당하는 스프링 하위 프레임워크입니다.

## 2. 주요 특징

### 2.1 인증 (Authentication)
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .formLogin()
            .loginPage("/login")
            .defaultSuccessUrl("/home");
    }
}
```

- 다양한 인증 방식 지원
    - 폼 로그인
    - Basic 인증
    - OAuth 2.0
    - JWT
    - Remember-Me
    - LDAP

### 2.2 권한 부여 (Authorization)
```java
@PreAuthorize("hasRole('ADMIN')")
public String adminOnly() {
    return "관리자만 접근 가능";
}
```

- URL 별 접근 권한 설정
- 메서드 수준의 보안
- 표현식 기반 접근 제어

## 3. 주요 컴포넌트

### 3.1 핵심 컴포넌트
1. **SecurityContextHolder**
    - 보안 주체의 세부 정보를 포함한 응용 프로그램의 보안 컨텍스트

2. **Authentication**
    - 현재 사용자의 인증 정보

3. **UserDetails**
    - 사용자 정보를 담는 인터페이스

4. **UserDetailsService**
    - 사용자 정보를 가져오는 인터페이스

### 3.2 필터 체인
```text
SecurityContextPersistenceFilter
    ↓
UsernamePasswordAuthenticationFilter
    ↓
FilterSecurityInterceptor
```

## 4. 주요 기능

### 4.1 세션 관리
```java
http.sessionManagement()
    .maximumSessions(1)                 // 동시 세션 제한
    .expiredUrl("/session-expired");    // 세션 만료시 이동할 URL
```

### 4.2 CSRF 보호
```java
http.csrf().disable();  // CSRF 보호 비활성화
```

### 4.3 보안 헤더
- XSS 방지
- HSTS
- X-Frame-Options
- Cache Control

## 5. 구현 예시

### 5.1 기본 설정
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/", "/home").permitAll()
                .antMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            .and()
            .formLogin()
                .loginPage("/login")
                .permitAll()
            .and()
            .logout()
                .permitAll();
    }
}
```

### 5.2 커스텀 UserDetailsService
```java
@Service
public class CustomUserDetailsService implements UserDetailsService {
    
    @Override
    public UserDetails loadUserByUsername(String username) 
            throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("사용자를 찾을 수 없습니다"));
            
        return new CustomUserDetails(user);
    }
}
```

## 6. 모범 사례
1. 암호는 항상 인코딩하여 저장
2. HTTPS 사용 강제
3. CSRF 보호 활성화
4. 세션 고정 보호 설정
5. 보안 헤더 적절히 설정

---

### 🔍 관련 영어 표현
- "How can I implement authentication in Spring Security?"
- "What is the best practice for password encoding?"
- "How to configure method-level security?"

### 💡 영어로 질문하는 방법
1. "What is Spring Security?"
2. "Could you explain the basics of Spring Security?"
3. "How does Spring Security work in Spring applications?"