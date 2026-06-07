---
created: 2026-02-02
updated: 2026-02-02
version: 1
understanding: -
---

## **@Deprecated 필드 제거 전략 (Deprecated Field Removal Strategy)**

### **정의**
API나 DTO에서 더 이상 사용하지 않는 필드를 **단계적으로 안전하게 제거**하는 전략.

---

### **왜 필요한가?**

바로 삭제하면 안 되는 이유:
- **하위 호환성**: 구버전 클라이언트가 해당 필드를 아직 사용 중일 수 있음
- **배포 타이밍**: 서버/클라이언트가 동시에 배포되지 않음
- **롤백 안전성**: 배포 실패 시 이전 버전으로 돌아가야 할 수 있음

```
[문제 상황]

클라이언트 (v1.0)        서버 (v2.0)
        |                    |
        |--- GET /api ------>|
        |<-- { data: ... } --|  ← 필드 삭제됨
        |                    |
   "필드가 없어!"  ← 에러 발생
```

---

### **핵심 개념**

#### 3단계 제거 전략

```
┌─────────────────────────────────────────────────────────────┐
│  Phase 1: Deprecate (경고)                                  │
│  ─────────────────────────────                              │
│  - @Deprecated 어노테이션 추가                               │
│  - 문서(Swagger)에 deprecated 표시                          │
│  - 새 필드가 있다면 마이그레이션 안내                          │
│  - 기간: 1-2 스프린트 (클라이언트 대응 시간)                   │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  Phase 2: Remove (제거)                                     │
│  ─────────────────────────                                  │
│  - DTO에서 필드 삭제                                         │
│  - 관련 로직 제거                                            │
│  - 테스트 코드 수정                                          │
│  - Swagger 스키마 업데이트                                   │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  Phase 3: Cleanup (정리)                                    │
│  ──────────────────────                                     │
│  - DB 컬럼 제거 (있다면)                                     │
│  - 관련 마이그레이션 스크립트 정리                            │
│  - 히스토리 문서화                                           │
└─────────────────────────────────────────────────────────────┘
```

#### PR 분리 원칙

한 PR에서 모든 것을 하지 않는다:
```
PR #1: @Deprecated 추가 + 문서 업데이트
PR #2: 필드 제거 + 테스트 수정  ← 클라이언트 대응 후
PR #3: DB 컬럼 제거 (선택)
```

---

### **코드 예시**

#### Phase 1: Deprecate

```kotlin
// Kotlin DTO
data class UserResponse(
    val id: Long,
    val name: String,

    @Deprecated("Use name instead. Will be removed in v2.5")
    val userName: String? = null  // nullable로 변경
)
```

```java
// Java DTO
public class UserResponse {
    private Long id;
    private String name;

    @Deprecated
    @Schema(deprecated = true, description = "Deprecated: Use name instead")
    private String userName;
}
```

```yaml
# Swagger/OpenAPI
UserResponse:
  type: object
  properties:
    name:
      type: string
    userName:
      type: string
      deprecated: true
      description: "Deprecated: Use name instead. v2.5에서 제거 예정"
```

#### Phase 2: Remove

```kotlin
// 필드 제거
data class UserResponse(
    val id: Long,
    val name: String
    // userName 삭제됨
)

// 팩토리 메서드도 수정
companion object {
    fun fromEntity(entity: User) = UserResponse(
        id = entity.id,
        name = entity.name
        // userName = entity.userName  ← 삭제
    )
}
```

```kotlin
// 테스트 코드 수정
@Test
fun `사용자 조회 테스트`() {
    val result = userService.getUser(userId)

    assertThat(result.id).isEqualTo(expected)
    assertThat(result.name).isEqualTo(expected)
    // assertThat(result.userName).isEqualTo(expected)  ← 삭제
}
```

---

### **실무에서는**

#### 체크리스트

```markdown
## @Deprecated 필드 제거 체크리스트

### Phase 1 (이번 PR)
- [ ] @Deprecated 어노테이션 추가
- [ ] Swagger deprecated: true 추가
- [ ] 대체 필드/방법 문서화
- [ ] 제거 예정 버전 명시
- [ ] 클라이언트 팀에 공유

### Phase 2 (다음 PR)
- [ ] DTO에서 필드 제거
- [ ] 관련 서비스 로직 제거
- [ ] 팩토리 메서드 수정
- [ ] 단위 테스트 수정
- [ ] 통합 테스트 수정
- [ ] Swagger 스키마에서 필드 제거
- [ ] Swagger 예시 응답에서 필드 제거
```

---

### **주의사항**

#### 흔한 실수

1. **Swagger 업데이트 누락**
   ```
   DTO에서 필드 삭제 ✓
   테스트 수정 ✓
   Swagger yml 수정 ✗  ← 문서와 코드 불일치!
   ```

2. **예시 응답(example) 수정 누락**
   ```yaml
   # 스키마는 수정했는데 예시는 그대로
   examples:
     success:
       value:
         name: "홍길동"
         userName: "hong"  # ← 삭제 안 함
   ```

3. **테스트 fixture 수정 누락**
   ```kotlin
   // 실제 DTO는 수정했는데 테스트용 fixture는 그대로
   fun createTestUser() = UserResponse(
       id = 1L,
       name = "홍길동",
       userName = "hong"  // ← 컴파일 에러
   )
   ```

4. **한 PR에서 다 하려다 롤백 어려워짐**
   ```
   [Bad] 하나의 PR에 Phase 1 + Phase 2
         → 문제 생기면 전체 롤백 필요

   [Good] PR 분리
         → Phase 2에서 문제 생겨도 Phase 1만 유지 가능
   ```

---

### **정리**

```
1. 바로 삭제하지 말고 @Deprecated로 먼저 경고
2. PR을 분리해서 단계적으로 제거 (롤백 용이)
3. DTO → 테스트 → Swagger 순서로 빠짐없이 수정
```

---

### **더 알아보기**

- **Semantic Versioning**: MAJOR.MINOR.PATCH와 하위 호환성
- **API Versioning**: URL 버저닝 vs 헤더 버저닝
- **Consumer-Driven Contract**: 클라이언트가 실제로 쓰는 필드 파악