## ✅ **SQL Injection**

### **정의** ✓

**사용자 입력값을 통해 악의적인 SQL 쿼리를 실행시켜 DB를 공격하는 기법**

---

### **공격 예시**

**취약한 코드:**
```java
String userId = request.getParameter("userId");

// ❌ 사용자 입력을 그대로 SQL에 삽입
String sql = "SELECT * FROM users WHERE id = '" + userId + "'";
```

**정상 입력:**
```
userId = "hong"

실행되는 SQL:
SELECT * FROM users WHERE id = 'hong'
✅ 정상 동작
```

**악의적 입력:** 🚨
```
userId = "hong' OR '1'='1"

실행되는 SQL:
SELECT * FROM users WHERE id = 'hong' OR '1'='1'
                                    ↑ 항상 참!
✅ 모든 사용자 정보 유출!
```

---

### **더 위험한 공격**

**1. 데이터 삭제:**
```
userId = "hong'; DROP TABLE users; --"

실행되는 SQL:
SELECT * FROM users WHERE id = 'hong'; 
DROP TABLE users; 
--'

→ users 테이블 삭제! 💀
```

**2. 관리자 권한 탈취:**
```
userId = "admin' --"

실행되는 SQL:
SELECT * FROM users WHERE id = 'admin' --' AND password = '...'
                                       ↑ 이후 주석 처리

→ 비밀번호 확인 없이 로그인!
```

**3. UNION 공격:**
```
userId = "hong' UNION SELECT password FROM users WHERE id='admin"

→ 관리자 비밀번호 조회
```

---

### **방어 방법** ✓

### **1. Prepared Statement (매개변수화 쿼리)** ⭐ 가장 중요!

**Java (JDBC):**
```java
// ❌ 취약한 코드
String sql = "SELECT * FROM users WHERE id = '" + userId + "'";

// ✅ 안전한 코드
String sql = "SELECT * FROM users WHERE id = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, userId);  // 자동으로 이스케이프 처리
ResultSet rs = pstmt.executeQuery();
```

**MyBatis:**
```xml
<!-- ❌ 취약 (문자열 치환) -->
<select id="getUser">
  SELECT * FROM users WHERE id = '${userId}'
</select>

<!-- ✅ 안전 (파라미터 바인딩) -->
<select id="getUser">
  SELECT * FROM users WHERE id = #{userId}
</select>
```
**→ `#{}` 사용! ✓ (당신이 말씀하신 기호!)**

---

### **2. ORM 사용**

**JPA (Hibernate):**
```java
// ✅ 자동으로 파라미터 바인딩
@Query("SELECT u FROM User u WHERE u.id = :userId")
User findByUserId(@Param("userId") String userId);
```

**Spring Data JPA:**
```java
// ✅ 메서드 이름으로 쿼리 생성 (안전)
User findByUserId(String userId);
```

---

### **3. 입력값 검증** ✓

```java
// 화이트리스트 방식
public boolean isValidUserId(String userId) {
    // 영문, 숫자만 허용
    return userId.matches("^[a-zA-Z0-9]+$");
}

// 사용
if (!isValidUserId(userId)) {
    throw new IllegalArgumentException("Invalid user ID");
}
```

---

### **4. 이스케이프 처리**

```java
// 특수문자 이스케이프
public String escapeSQL(String input) {
    return input.replace("'", "''")
                .replace("\\", "\\\\")
                .replace(";", "");
}
```

**하지만 이것만으로는 부족! Prepared Statement가 필수!**

---

### **5. 최소 권한 원칙**

```sql
-- ❌ DB 계정에 모든 권한
GRANT ALL PRIVILEGES ON *.* TO 'app_user'@'localhost';

-- ✅ 필요한 권한만
GRANT SELECT, INSERT, UPDATE ON mydb.users TO 'app_user'@'localhost';
-- DROP, DELETE 권한 제거
```

---

### **6. 에러 메시지 숨기기**

```java
// ❌ 상세한 에러 노출
catch (SQLException e) {
    return "SQL Error: " + e.getMessage();
    // → "Table 'users' doesn't exist" (DB 구조 노출!)
}

// ✅ 일반적인 메시지
catch (SQLException e) {
    log.error("Database error", e);  // 로그에만 기록
    return "An error occurred. Please try again.";
}
```

---

### **프레임워크별 방어** ✓

**MyBatis:**
```xml
<!-- ✅ #{} 사용 (파라미터 바인딩) -->
SELECT * FROM users WHERE id = #{userId}

<!-- ❌ ${} 사용 (문자열 치환) -->
SELECT * FROM users WHERE id = ${userId}
```

**Spring JDBC:**
```java
// ✅ NamedParameterJdbcTemplate
String sql = "SELECT * FROM users WHERE id = :userId";
MapSqlParameterSource params = new MapSqlParameterSource();
params.addValue("userId", userId);
jdbcTemplate.queryForObject(sql, params, User.class);
```

**Node.js (MySQL):**
```javascript
// ❌ 취약
const sql = `SELECT * FROM users WHERE id = '${userId}'`;

// ✅ 안전
const sql = 'SELECT * FROM users WHERE id = ?';
connection.query(sql, [userId], (err, results) => {
  // ...
});
```

**Python (SQLAlchemy):**
```python
# ✅ 안전
user = session.query(User).filter(User.id == user_id).first()

# ❌ 취약
sql = f"SELECT * FROM users WHERE id = '{user_id}'"
```

---

### **실제 공격 시나리오**

**로그인 우회:**
```
ID: admin' --
PW: (아무거나)

실행되는 SQL:
SELECT * FROM users 
WHERE id = 'admin' --' AND password = '...'

→ 비밀번호 체크 무시!
```

**데이터 유출:**
```
검색어: ' UNION SELECT credit_card FROM payments --

실행되는 SQL:
SELECT name FROM products WHERE name LIKE '%' 
UNION SELECT credit_card FROM payments --%'

→ 신용카드 정보 유출!
```

---

### **방어 체크리스트**

```
✅ Prepared Statement 사용 (가장 중요!)
✅ ORM 프레임워크 활용
✅ #{} 또는 ? 파라미터 바인딩 ✓
✅ 입력값 검증 (화이트리스트) ✓
✅ 최소 권한 DB 계정
✅ 에러 메시지 숨김
✅ 정기적인 보안 점검
✅ WAF (Web Application Firewall) 사용
```

---

### **정리**

```
SQL Injection:
- 사용자 입력으로 악의적 SQL 실행 ✓
- 데이터 유출, 삭제, 권한 탈취 가능

방어:
1. Prepared Statement (가장 중요!) ✓
2. #{}, ? 등 파라미터 바인딩 ✓
3. 입력값 검증 ✓
4. ORM 사용
5. 최소 권한 원칙

핵심: 사용자 입력을 절대 직접 SQL에 삽입하지 말 것!
```
