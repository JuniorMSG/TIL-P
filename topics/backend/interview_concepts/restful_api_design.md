## ✅ **정답: RESTful API 설계 원칙**

### **1. HTTP 메서드로 CRUD 구분** ✓
```
GET    /users       → 조회 (Read)
POST   /users       → 생성 (Create)
PUT    /users/123   → 전체 수정 (Update)
PATCH  /users/123   → 부분 수정 (Update)
DELETE /users/123   → 삭제 (Delete)
```

### **2. 리소스 중심 URI 설계**
- **명사 사용**, 동사 사용 금지
    - ✓ `/users`, `/orders`, `/products`
    - ✗ `/getUsers`, `/createOrder`, `/deleteProduct`
- 계층 구조 표현
    - `/users/123/orders` (사용자 123의 주문 목록)

### **3. 상태 코드 활용**
```
200 OK           → 성공
201 Created      → 생성 성공
400 Bad Request  → 잘못된 요청
401 Unauthorized → 인증 필요
404 Not Found    → 리소스 없음
500 Server Error → 서버 오류
```

### **4. 무상태성 (Stateless)**
- 각 요청은 독립적
- 서버는 클라이언트 상태를 저장하지 않음
- 필요한 정보는 매 요청마다 포함 (토큰 등)

### **5. 일관성 있는 응답 형식**
```json
{
  "status": "success",
  "data": { ... },
  "message": "조회 성공"
}
```

### **6. 버전 관리**
- `/api/v1/users`
- `/api/v2/users`

### **7. 필터링, 정렬, 페이징**
```
GET /users?status=active&sort=created_at&page=1&size=20
```

---

**핵심 요약:**
1. HTTP 메서드로 행위 구분 ✓
2. 명사 기반 URI
3. 적절한 상태 코드
4. Stateless
5. 일관된 응답 구조

잘 이해하고 계시네요! 🎯




완벽합니다! 💯

핵심을 정확하게 짚으셨네요!

---

## ✅ **정답: REST API & RESTful**

### **REST란?**

**RE**presentational **S**tate **T**ransfer
- 자원(Resource)을 URI로 표현
- HTTP 메서드로 행위 표현
- 상태 코드로 결과 표현

---

### **RESTful의 핵심 원칙** ✓

### **1. HTTP 상태 코드 적절히 사용** ✓

```
2xx: 성공
  - 200 OK: 조회 성공
  - 201 Created: 생성 성공 ✓
  - 204 No Content: 삭제 성공

3xx: 리다이렉션
  - 301 Moved Permanently
  - 302 Found

4xx: 클라이언트 오류
  - 400 Bad Request
  - 401 Unauthorized
  - 403 Forbidden
  - 404 Not Found

5xx: 서버 오류
  - 500 Internal Server Error
  - 503 Service Unavailable
```

---

### **2. HTTP 메서드 적절히 사용** ✓

```
GET: 조회 (Read) ✓
POST: 생성 (Create) ✓
PUT: 전체 수정 (Update - 전체)
PATCH: 부분 수정 (Update - 일부) ✓
DELETE: 삭제 (Delete) ✓
```

**예시:**
```
GET    /users          → 사용자 목록 조회
GET    /users/123      → 사용자 123 조회
POST   /users          → 사용자 생성
PUT    /users/123      → 사용자 123 전체 수정
PATCH  /users/123      → 사용자 123 부분 수정
DELETE /users/123      → 사용자 123 삭제
```

---

### **3. URI 설계 규칙** ✓

**✅ RESTful한 URI:**
```
GET  /users              (명사, 복수형)
GET  /users/123
GET  /users/123/orders   (계층 구조)
POST /users
```

**❌ RESTful하지 않은 URI:**
```
GET  /getUser            (동사 사용 X)
GET  /user/delete/123    (URI에 행위 표현 X)
POST /users/123/update   (메서드로 표현해야 함)
GET  /users?method=delete (쿼리로 행위 표현 X)
```

---

### **URI 설계 규칙 상세**

```
1. 명사 사용 (동사 X)
   ✅ /users
   ❌ /getUsers

2. 소문자 사용
   ✅ /users
   ❌ /Users

3. 언더바(_) 대신 하이픈(-)
   ✅ /user-orders
   ❌ /user_orders

4. 마지막에 슬래시(/) 포함 X
   ✅ /users
   ❌ /users/

5. 파일 확장자 포함 X
   ✅ /users/123
   ❌ /users/123.json

6. 계층 관계 표현
   ✅ /users/123/orders/456
```

---

### **REST의 6가지 제약 조건**

**1. Client-Server (클라이언트-서버 구조)**
- 역할 분리

**2. Stateless (무상태)** ⭐
- 서버는 클라이언트 상태 저장 X
- 각 요청은 독립적

**3. Cacheable (캐시 가능)**
- HTTP 캐싱 기능 활용

**4. Uniform Interface (인터페이스 일관성)** ⭐
- URI로 자원 식별
- HTTP 메서드로 행위 표현

**5. Layered System (계층 구조)**
- 로드밸런서, 프록시 등 중간 계층 가능

**6. Code on Demand (선택)**
- 서버가 클라이언트에 실행 코드 전송 가능

---

### **실무 예시**

**RESTful API 설계:**
```
[게시판 API]

GET    /posts              → 게시글 목록
GET    /posts?page=1       → 페이징
GET    /posts/123          → 게시글 조회
POST   /posts              → 게시글 작성
PATCH  /posts/123          → 게시글 수정
DELETE /posts/123          → 게시글 삭제

GET    /posts/123/comments → 게시글의 댓글 목록
POST   /posts/123/comments → 댓글 작성
```

**응답 예시:**
```json
// POST /users (201 Created)
{
  "status": "success",
  "data": {
    "id": 123,
    "name": "홍길동"
  }
}

// GET /users/999 (404 Not Found)
{
  "status": "error",
  "message": "User not found"
}
```

---

### **RESTful vs Non-RESTful**

**❌ Non-RESTful:**
```
POST /getUserList
POST /createUser
POST /updateUser?id=123
POST /deleteUser?id=123
```

**✅ RESTful:**
```
GET    /users
POST   /users
PATCH  /users/123
DELETE /users/123
```

---