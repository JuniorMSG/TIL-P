# JetBrains IDE 활용 가이드 및 단축키

JetBrains IDE(IntelliJ IDEA, PyCharm, WebStorm 등)를 효율적으로 사용하기 위한 종합 가이드입니다.

---

## 단축키 활용 팁

1. **자주 사용하는 기능부터 익히기**
   - 모든 단축키를 외우려고 하면 금방 지칠 수 있습니다. 자주 사용하는 기능의 단축키부터 익히세요.
   - 예: 파일 검색(`Ctrl + Shift + F`), 코드 주석(`Ctrl + /`), 리팩토링(`Shift + F6`).

2. **IDE 플러그인 활용**
   - **Key Promoter X** 플러그인을 설치하면 마우스 클릭 시 대응되는 단축키를 알려줍니다.

3. **커스텀 단축키 설정**
   - 자신만의 작업 흐름에 맞게 단축키를 재설정하세요.
   - IDE간 단축키 공유도 가능해서 하나에 익숙해지면 가지고 다니면서 사용도 가능합니다.

4. **단축키 시각화**
   - IDE 메뉴에서 단축키 설정 화면을 열어, 어떤 기능에 어떤 단축키가 매핑되어 있는지 확인해 보세요.

---

## Mac 단축키 (기본)

### Relate Symbol & Navigation

| 단축키 | 기능 | 설명 |
|--------|------|------|
| `CMD + B` | Go to Declaration | 현재 사용된 메소드의 상위 추적 |
| `OPT + F7` | Find Usages | 현재 메소드가 어디서 사용되었는지 추적 |
| `CMD + OPT + B` | Find Usages 바로 실행 | 관련 사용 위치 바로 찾기 |
| `CMD + ALT + UP` | Related Symbol | 컨트롤러에서 모델, 뷰, 라우트 등 탐색 |
| `CTRL + L` | Go to Line | 특정 줄로 빠르게 이동 |
| `CMD + []` | Navigate Back/Forward | 최근 작업 내역으로 이동 |
| `CMD + Shift + e` | Recent Locations | 최근 작업 내역 보기 |
| `CMD + Shift + []` | Tab 이동 | 상단 탭 좌우로 이동 |
| `CMD + \`` | Switch Project | 여러 개의 프로젝트 간 전환 |

### 코드 편집

| 단축키 | 기능 | 설명 |
|--------|------|------|
| `CMD + D` | 줄 복사 | 여러 줄 지정하면 여러 줄 복사 가능 |
| `CMD + BackSpace` | 줄 삭제 | |
| `CMD + X` | 줄 잘라내기 | 지우고 어딘가에 붙여넣을 때 |
| `CMD + C` | 줄 복사 | 줄 선택 없이도 한 줄 복사 가능 |
| `OPT + /` | Cyclic Expand Word | 최근 입력한 단어 자동 완성 |
| `CMD + OPT + L` | 코드 정렬 | DB 쿼리 정리, 여러 줄 정렬 시 |
| `CMD + G` | 동일 코드 선택 | 현재 코드와 동일한 코드 선택 |
| `CMD + CTRL + G` | 동일 코드 전체 선택 | 변수 전체 수정 시 |
| `SHIFT + F6` | Rename | 연관된 클래스 포함 전체 수정 |

### 검색

| 단축키 | 기능 | 설명 |
|--------|------|------|
| `CMD + F` | 파일 내 검색 | |
| `CMD + SHIFT + F` | 전체 검색 | |
| `SHIFT + SHIFT` | Search Everywhere | 전체 파일 검색 |
| `CMD + O` | Go to Class | 클래스 검색 |
| `CMD + SHIFT + O` | Go to File | 파일 검색 |
| `CMD + SHIFT + \` | URL 검색 | 전체 검색에서 URL 검색 |

### Markdown 작성

| 단축키 | 기능 |
|--------|------|
| `CTRL + ENTER` | 링크, 테이블, 이미지, README 파일 구조 자동 생성 |

---

## Windows/Linux 단축키

### 기본 단축키

| 단축키 | 기능 |
|--------|------|
| `Shift + Ctrl + A` | 기능 찾기 |
| `Alt + 1` | 프로젝트 창 포커스 |
| `Esc` | 에디터 창으로 돌아오기 |
| `Space` | 프로젝트 창 미리보기 |
| `Ctrl + Shift + F12` | 에디터 창 키우기 |
| `Ctrl + Tab` | 에디터 창 이동 |
| `Ctrl + Insert` | 프로젝트 창에서 새 파일 생성 |
| `Ctrl + Alt + Insert` | 에디터에서 새 파일 생성 |

### 커서 이동

| 단축키 | 기능 |
|--------|------|
| `Ctrl + ← / →` | 단어별 이동 |
| `Home / End` | 라인 시작/끝 이동 |
| `Page Up / Down` | 페이지 위/아래 이동 |
| `Ctrl + W` | 선택 영역 확장 |
| `Ctrl + Shift + W` | 선택 영역 축소 |

### 코드 주석

| 단축키 | 기능 |
|--------|------|
| `Ctrl + /` | 한 줄 주석 |
| `Shift + Ctrl + /` | 블록 주석 |

### 인덴트 및 코드 포맷팅

| 단축키 | 기능 |
|--------|------|
| `Tab / Shift + Tab` | 인덴트 추가 / 감소 |
| `Ctrl + Alt + I` | 자동 인덴트 |

### 코드 정보 확인

| 단축키 | 기능 |
|--------|------|
| `Ctrl + P` | 파라미터 정보 보기 |
| `Ctrl + Shift + I` | Quick Definition (선언부 미리보기) |
| `Ctrl + Q` | Quick Document (문서 미리보기) |

### 사용처 찾기

| 단축키 | 기능 |
|--------|------|
| `Alt + F7` | 사용처 찾기 |
| `Ctrl + Click` | 선언부로 이동 |
| `Ctrl + B` | 빠른 찾기 |

### 파일 검색

| 단축키 | 기능 |
|--------|------|
| `Ctrl + F` | 파일 내 검색 |
| `F3 / Shift + F3` | 검색 결과 이동 |
| `Ctrl + Shift + F` | 경로 내 검색 |
| `Shift 두 번` | 전체 검색 |
| `Ctrl + E` | 최근 연 파일 열기 |

### Live Template

| 단축키 | 기능 |
|--------|------|
| `Ctrl + J` | Live Template 목록 보기 |
| `psvm` | `public static void main(String[] args){}` |
| `sout` | `System.out.println()` 자동 완성 |

### 코드 생성 및 수정

| 단축키 | 기능 |
|--------|------|
| `Alt + Enter` | 퀵픽스 (빠르게 코드 수정) |
| `F2 / Shift + F2` | 에러 이슈로 이동 |
| `Ctrl + Alt + O` | Import 최적화 |
| `Alt + Insert` | Getter / Setter 생성 |
| `Ctrl + O` | 메서드 Override |
| `Ctrl + I` | 메서드 Implement |
| `Alt + F12` | 터미널 열기 |
| `Shift + Ctrl + Enter` | 구문 완성 (자동 완성) |
| `Ctrl + R` | 파일 내 값 변경 |
| `Ctrl + Shift + R` | 경로 내 값 변경 |
| `Ctrl 두 번` | Run Anything 실행 |
| `Ctrl + Shift + F10` | 에디터 실행 |
| `Shift + F10` | 실행 |
| `Ctrl + F2` | 실행 종료 |

### 라인 편집

| 단축키 | 기능 |
|--------|------|
| `Ctrl + D` | 라인 복사 |
| `Ctrl + Y` | 라인 삭제 |

### 테스트 코드

| 단축키 | 기능 |
|--------|------|
| `Alt + Enter` | 테스트 코드 생성 |
| `Ctrl + Shift + T` | 테스트 코드로 이동 |
| `Ctrl + Shift + F10` | 선택된 테스트 실행 |
| `Ctrl + F2` | 테스트 실행 정지 |

### 리팩토링

| 단축키 | 기능 |
|--------|------|
| `F6` | 클래스 이동 |
| `Ctrl + Shift + F6` | 타입 변경 |
| `Ctrl + F6` | 메서드 시그니처 변경 |
| `Shift + F6` | 변수명 변경 |
| `Ctrl + Alt + Shift + T` | 리팩토링 지원 기능 보기 |

### 디버깅

| 단축키 | 기능 |
|--------|------|
| `Ctrl + F8` | 브레이크 포인트 설정 |
| `Ctrl + Shift + F8` | 브레이크 포인트 보기 |
| `Shift + F9` | 디버깅 모드 실행 |
| `F7` | Step Into (실행 라인 이동) |
| `F8` | Step Over (다음 라인 이동) |
| `F9` | Resume Program (다음 디버깅 포인트로 이동) |

### Git

| 단축키 | 기능 |
|--------|------|
| `Alt + \`` | Git 관련 기능 빠르게 확인 |

---

## 유용한 Plugin

| 플러그인 | 기능 |
|----------|------|
| **jojoldu - Translation** | 번역 기능 제공 |
| **Presentation Assistant** | 단축키를 화면에 표시 |
| **Rainbow Bracket** | 괄호 색상 구분 |
| **CodeGlance** | 코드 미니맵 제공 |
| **GitToolBox** | Git 관련 기능 강화 |
| **Key Promoter X** | 마우스 클릭 시 해당 단축키 알림 |

---

## RubyMine 특화 팁

1. **키보드 단축키 숙지**: `Ctrl+Shift+A`로 키맵 검색 가능
2. **코드 완성**: `Ctrl+Space`로 코드 완성, `Ctrl+B`로 정의로 이동
3. **디버거 활용**: 내장 디버거로 코드 단계별 실행 및 변수 검사
4. **테스트 및 버전 제어**: RSpec 및 Git 통합 기능 활용
5. **내장 콘솔**: IDE 종료 없이 빠른 명령 실행 가능

---

## Mac 키 명칭

| 기호 | 키 이름 |
|------|---------|
| `⌘` | Command |
| `⌃` | Control |
| `⌥` | Option (Alt) |
| `⇧` | Shift |
| `⇪` | Caps Lock |
| `↩` | Return |