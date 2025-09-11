# 최최종

# 0) 공통 규칙

- 언어: TypeScript 권장 (Java/JS 혼용 시 스타일 일관 유지)
- any 사용 금지 (불가피 시 최소 범위로 제한 + 주석 필수)
- 파일 인코딩: UTF-8, EOL = LF (줄을 바꿀 때 `\n` 한 문자만 사용)
- 들여쓰기: 2 spaces
- 세미콜론: 사용
- 따옴표: 싱글 **`'`** (JSON 제외)
- 의미 있는 이름 사용 (❌ a1, test1 → ⭕ loginButton, userList)
- 약어보다는 풀네임 (❌ cnt → ⭕ count)
- 주석은 *무엇(What)* 보다는 *왜(Why) 의도* 중심

---

# 1) 네이밍 규칙

## 기본 스타일 가이드 (설명 포함)

- **변수/함수/매개변수 → camelCase**
    
    👉 첫 단어는 소문자, 이후 단어는 대문자 시작 (`userName`, `getUserInfo`)
    
- **클래스/컴포넌트/타입/인터페이스/Enum → PascalCase**
    
    👉 모든 단어의 첫 글자를 대문자로 (`UserService`, `OrderController`)
    
- **상수 → UPPER_SNAKE_CASE**
    
    👉 모두 대문자 + 언더바 구분 (`MAX_RETRY_COUNT`)
    
- **불리언 → is/has/can/should 접두사**
    
    👉 값이 참/거짓임을 알 수 있도록 (`isActive`, `hasPermission`)
    
- **배열 → 복수형**
    
    👉 여러 개의 데이터를 담으므로 (`users`, `orderItems`)
    
- **함수명 → 동사 + 목적어**
    
    👉 동작을 바로 알 수 있게 (`fetchUser`, `validateEmail`)
    

## 파일/폴더 네이밍

---

- **React 컴포넌트 파일 → PascalCase.tsx**
    
    👉 컴포넌트와 동일한 규칙 (`UserCard.tsx`)
    
- **일반 모듈/유틸 → kebab-case.ts**
    
    👉 단어는 소문자, 하이픈으로 구분 (`date-format.ts`)
    
- **폴더 → kebab-case**
    
    👉 동일하게 소문자-하이픈 (`user-profile/`)
    
- **CSS/SCSS 클래스명 → kebab-case**
    
    👉 CSS는 일반적으로 소문자-하이픈 (`.user-profile-card`)
    

---

## 데이터베이스(DB) 규칙

- **테이블/컬럼 → snake_case**
    
    👉 SQL 표준 스타일 (`user_name`, `order_items`)
    
- **테이블명 → 복수형**
    
    👉 여러 행을 저장하므로 (`users`, `products`)
    
- **PK → id**
    
    👉 모든 테이블의 기본 키는 `id`
    
- **FK → 참조테이블단수_id**
    
    👉 어떤 테이블을 참조하는지 알 수 있도록 (`user_id`)
    

---

# 2) 폴더 구조

## 프론트엔드

```

src/
  ├── components   (재사용 가능한 컴포넌트)
  ├── pages        (화면 단위)
  ├── assets       (이미지, 아이콘 등)
  ├── hooks        (커스텀 훅)
  ├── utils        (공통 함수)

```

## 백엔드

```
src/main/java/com/projectname
  ├── controller   (요청 처리)
  ├── service      (비즈니스 로직)
  ├── repository   (DB 연결)
  ├── model        (데이터 객체)
src/main/resources
  ├── static       (정적 파일: css, js, 이미지)
  ├── templates    (뷰 파일: html 등)
```

---

# 3) Git & GitHub 컨벤션

## 브랜치 전략 (Git Flow 기반 + 단순화)

- main: 배포용(보호 브랜치)
- develop: 통합용
- feature/*: 기능 개발 (feature/login)
- fix/*: 버그 수정
- hotfix/*: 긴급 수정
- release/*: 배포 준비 (옵션)

## 커밋 메시지 규칙

- **형식**: **`<type>(scope): <subject>`**
- type

| 타입 | 설명 |
| --- | --- |
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 |
| style | 공백, 세미콜론 등 스타일 수정 |
| refactor | 코드 리팩토링 |
| perf | 성능 개선 |
| test | 테스트 추가 |
| chore | 빌드 과정 또는 보조 기능(문서 생성기능 등) 수정 |
- 예시:
    - **`feat(auth): add OAuth login with Google`**
    - **`fix(user): handle null profile image`**
- Gitmoji 선택적 허용 (ex. ✨ feat, 🐛 fix)

## Pull Request(PR)

- **PR 제목:** 커밋 메시지 규칙과 동일
- **설명:** 변경 요약, 실행/테스트 방법, 스크린샷, 이슈 링크 포함
- **리뷰:** 최소 1명 승인

### PR 머지 방식 기준

### A. 3-way Merge (기록 보존 중시)

- **대상:**
    - 중요한 기능 / 핵심 모듈 / 핵심 버그 수정
    - 장기간 작업한 브랜치
    - 커밋별 작업 과정, 리뷰 과정, 디버깅 추적 필요
- **목적:**
    - 누가, 언제, 무엇을 했는지 세세하게 추적
    - 문제 발생 시 “어떤 커밋에서 문제가 생겼는지” 파악 가능
- **예시:**
    - 로그인, 결제, 인증 모듈 등 핵심 기능 개발
    - 중요한 버그 수정

### B. Squash and Merge (히스토리 단순화)

- **대상:**
    - 작은 기능 / 사소한 수정 / UI 개선 / 문서 수정
    - PR 단위로 의미가 명확한 경우
    - 여러 개의 ‘중간 커밋’이 크게 중요하지 않은 경우
- **목적:**
    - 메인 브랜치 히스토리를 깔끔하게 유지
    - 불필요한 “오타 수정”, “코드 포맷 수정” 커밋 제거
- **예시:**
    - 버튼 UI 개선, 스타일 수정
    - 문서/README 업데이트
    - 단기 기능 단위 PR

---

# 4) 협업 규칙

- 하나의 커밋/PR에는 하나의 주요 기능만 포함
- 작업 시작: 이슈 생성 → 브랜치 생성(feature/...)
- 작업 완료: PR 작성 후 리뷰 & merge
- 회의: 주 1회 이상 (온라인/오프라인) → 회의록은 Notion
- 피드백: 구체적이고 !!!!!친절하게!!!!! (❌ "이상해" → ⭕ "이 변수 이름을 더 구체적으로 바꾸면 좋아요")
- 소통: 디스코드(카톡) → 빠른 공유 / 모르는 건 바로 질문
- “어?” 금지 (심장이 매우 두근거릴 수 있음)