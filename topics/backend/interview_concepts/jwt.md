**3개의 부분**으로 나뉜다는 게 핵심이에요!

---

## ✅ **JWT (JSON Web Token)**

### **구조: 3개 부분** ✓

```
xxxxx.yyyyy.zzzzz

Header.Payload.Signature
```

**실제 JWT 예시:**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

---

### **1. Header (헤더)** 🔵

토큰 타입과 암호화 알고리즘 정보

```json
{
  "alg": "HS256",      // 알고리즘 (HMAC SHA256)
  "typ": "JWT"         // 토큰 타입
}
```

**Base64 인코딩** → `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`

---

### **2. Payload (페이로드)** 🟢

실제 전달할 데이터 (Claim)

```json
{
  "sub": "1234567890",        // subject (사용자 ID)
  "name": "홍길동",
  "email": "hong@example.com",
  "iat": 1516239022,          // issued at (발급 시간)
  "exp": 1516242622           // expiration (만료 시간)
}
```

**Base64 인코딩** → `eyJzdWIiOiIxMjM0NTY3ODkw...`

**Claim 종류:**
- **Registered Claims (등록된 클레임)**
    - `iss`: 발급자
    - `sub`: 주제 (사용자 ID)
    - `aud`: 대상
    - `exp`: 만료 시간 ⭐
    - `iat`: 발급 시간

- **Public Claims (공개 클레임)**
    - 충돌 방지를 위해 URI 형식

- **Private Claims (비공개 클레임)**
    - 사용자 정의 (name, email 등)

---

### **3. Signature (서명)** 🔴

토큰의 무결성 검증

```javascript
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret  // 비밀키
)
```

**→ `SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c`**

---

### **JWT 동작 방식**

```
[1. 로그인]
클라이언트 → 서버
POST /login
{ "username": "hong", "password": "1234" }

서버 → 클라이언트
{ "token": "eyJhbGci..." }


[2. 인증이 필요한 요청]
클라이언트 → 서버
GET /api/users
Authorization: Bearer eyJhbGci...

서버:
1) Signature 검증 (위조 확인)
2) exp 확인 (만료 확인)
3) Payload에서 사용자 정보 추출
4) 요청 처리

서버 → 클라이언트
{ "data": [...] }
```

---

### **코드 예시**

**서버 (Node.js):**
```javascript
const jwt = require('jsonwebtoken');

// JWT 생성
const token = jwt.sign(
  { 
    userId: 123, 
    name: '홍길동' 
  },
  'my-secret-key',  // 비밀키
  { expiresIn: '1h' }  // 1시간 후 만료
);

// JWT 검증
try {
  const decoded = jwt.verify(token, 'my-secret-key');
  console.log(decoded);  // { userId: 123, name: '홍길동', ... }
} catch (error) {
  console.log('유효하지 않은 토큰');
}
```

**클라이언트 (JavaScript):**
```javascript
// 로그인
const response = await fetch('/api/login', {
  method: 'POST',
  body: JSON.stringify({ username, password })
});
const { token } = await response.json();

// 토큰 저장
localStorage.setItem('token', token);

// 인증 요청
fetch('/api/users', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});
```

---

### **JWT vs Session**

| 구분 | JWT | Session |
|------|-----|---------|
| **저장 위치** | 클라이언트 | 서버 |
| **상태** | Stateless | Stateful |
| **확장성** | 좋음 (서버 부담 ↓) | 나쁨 (서버 부담 ↑) |
| **보안** | XSS 취약 | CSRF 취약 |
| **크기** | 큼 (매번 전송) | 작음 (세션 ID만) |
| **만료 제어** | 어려움 | 쉬움 (서버에서 삭제) |

---

### **JWT 장점**

```
✅ Stateless (서버가 상태 저장 X)
✅ 확장성 좋음 (분산 서버 환경)
✅ 모바일 앱에 적합
✅ 다른 도메인 간 인증 가능
```

---

### **JWT 단점**

```
❌ 토큰 크기가 큼 (매 요청마다 전송)
❌ Payload는 암호화 X (Base64만)
   → 민감한 정보 넣으면 안 됨!
❌ 만료 전 강제 무효화 어려움
❌ Secret Key 유출 시 위험
```

---

### **보안 주의사항**

**❌ 하지 말아야 할 것:**
```javascript
// Payload에 민감한 정보 넣기
{
  "password": "1234",  // ❌
  "creditCard": "1234-5678"  // ❌
}
// → Base64는 디코딩 가능! (암호화 아님)
```

**✅ 해야 할 것:**
```javascript
// 1. HTTPS 사용
// 2. 짧은 만료 시간 설정
{ expiresIn: '15m' }

// 3. Refresh Token 사용
Access Token (15분) + Refresh Token (7일)

// 4. Secret Key 안전하게 관리
process.env.JWT_SECRET
```

---

### **Access Token + Refresh Token 패턴** ⭐

```
Access Token:
- 짧은 만료 시간 (15분)
- API 요청에 사용

Refresh Token:
- 긴 만료 시간 (7일)
- Access Token 재발급용
- DB에 저장 (강제 무효화 가능)

[흐름]
1. 로그인 → Access + Refresh 토큰 발급
2. API 요청 → Access 토큰 사용
3. Access 만료 → Refresh로 재발급
4. Refresh 만료 → 재로그인
```

---

### **정리**

```
JWT = Header.Payload.Signature

Header: 알고리즘 정보
Payload: 실제 데이터 (민감 정보 X)
Signature: 위조 방지 서명

특징:
- Stateless (서버 부담 ↓)
- Base64 인코딩 (암호화 X)
- 만료 시간 설정 필수
- HTTPS + Refresh Token 권장
```

