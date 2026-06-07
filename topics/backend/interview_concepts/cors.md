## ✅ **CORS (Cross-Origin Resource Sharing)**

### **정의**

**다른 출처(Origin)의 리소스에 접근할 수 있는 권한을 부여하는 브라우저 보안 메커니즘**

---

### **Origin(출처)이란?**

```
https://example.com:443/path?query=1

프로토콜: https
도메인: example.com
포트: 443

→ 이 3가지가 모두 같아야 "같은 Origin"
```

**같은 Origin:**
```
https://example.com/page1
https://example.com/page2
✅ 프로토콜, 도메인, 포트 모두 같음
```

**다른 Origin:**
```
http://example.com        (프로토콜 다름)
https://api.example.com   (도메인 다름)
https://example.com:8080  (포트 다름)
❌ 하나라도 다르면 다른 Origin
```

---

### **왜 CORS가 필요한가? (보안)**

**Same-Origin Policy (동일 출처 정책):**
- 브라우저의 기본 보안 정책
- **다른 출처의 리소스 요청을 차단**

**이유:**
```javascript
// 악의적인 사이트 (evil.com)
fetch('https://bank.com/api/account')
  .then(res => res.json())
  .then(data => {
    // 사용자 계좌 정보 탈취!
    sendToHacker(data);
  });

→ 이런 공격을 막기 위해!
```

---

### **CORS 에러 발생 시나리오**

```
[프론트엔드]              [백엔드]
localhost:3000    →    localhost:8080
(React)                 (Spring Boot)

GET /api/users
```

**브라우저 콘솔:**
```
❌ Access to fetch at 'http://localhost:8080/api/users' 
   from origin 'http://localhost:3000' has been blocked 
   by CORS policy
```

**이유:**
- 프로토콜: 같음 (http)
- 도메인: 같음 (localhost)
- 포트: **다름** (3000 vs 8080) ❌

---

### **CORS 동작 방식**

### **1. Simple Request (단순 요청)**

```
조건:
- GET, HEAD, POST 중 하나
- Content-Type이 특정 값
- 커스텀 헤더 없음

[브라우저] → [서버]
GET /api/users
Origin: http://localhost:3000

[서버] → [브라우저]
Access-Control-Allow-Origin: http://localhost:3000
```

---

### **2. Preflight Request (사전 요청)** ⭐ 가장 흔함

```
조건:
- PUT, DELETE, PATCH
- Content-Type: application/json
- 커스텀 헤더 있음

[1단계: Preflight]
브라우저 → 서버
OPTIONS /api/users
Origin: http://localhost:3000
Access-Control-Request-Method: POST

서버 → 브라우저
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type

[2단계: 실제 요청]
브라우저 → 서버
POST /api/users
Origin: http://localhost:3000
```

---

### **해결 방법**

### **1. 백엔드에서 CORS 허용** ⭐ 가장 일반적

**Spring Boot:**
```java
@Configuration
public class WebConfig {
    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**")
                    .allowedOrigins("http://localhost:3000")
                    .allowedMethods("GET", "POST", "PUT", "DELETE")
                    .allowedHeaders("*")
                    .allowCredentials(true);
            }
        };
    }
}
```

**Node.js (Express):**
```javascript
const cors = require('cors');

app.use(cors({
    origin: 'http://localhost:3000',
    credentials: true
}));
```

---

### **2. 프록시 사용**

**React (package.json):**
```json
{
  "proxy": "http://localhost:8080"
}
```

이제 프론트에서:
```javascript
// ❌ fetch('http://localhost:8080/api/users')
// ✅ fetch('/api/users')  // 같은 Origin처럼 동작
```

---

### **3. 모든 Origin 허용** (개발 환경만!)

```java
.allowedOrigins("*")  // ⚠️ 프로덕션에서는 위험!
```

---

### **CORS 관련 헤더**

**요청 헤더:**
```
Origin: http://localhost:3000
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type
```

**응답 헤더:**
```
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 3600  (Preflight 캐시 시간)
```

---

### **실무 시나리오**

**개발 환경:**
```
프론트: http://localhost:3000
백엔드: http://localhost:8080
→ CORS 설정 필요
```

**프로덕션 환경:**
```
프론트: https://myapp.com
백엔드: https://api.myapp.com
→ CORS 설정 필요

또는

프론트 + 백엔드: https://myapp.com
→ 같은 Origin이라 CORS 불필요
```

---

### **주의사항**

**❌ 잘못된 해결:**
```javascript
// 프론트에서 CORS 해결 시도 (불가능!)
fetch(url, {
  mode: 'no-cors'  // 응답을 읽을 수 없게 됨
});
```

**✅ 올바른 해결:**
- **백엔드에서 CORS 헤더 설정** ⭐
- 프록시 사용
- 같은 도메인 사용

---

### **정리**

```
CORS = 브라우저 보안 정책

문제: 다른 Origin 요청 차단
이유: 악의적인 사이트로부터 보호
해결: 백엔드에서 허용할 Origin 명시

핵심 헤더:
- Access-Control-Allow-Origin
- Access-Control-Allow-Methods
- Access-Control-Allow-Headers
```

---

이해되셨나요? 🤔
