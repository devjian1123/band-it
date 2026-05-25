# Band-It 아키텍처

## 1. 시스템 구조

MVP는 단일 백엔드 서버와 MySQL을 중심으로 구성한다.

```text
Frontend (Vue 3)
        |
        v
Backend API (Spring Boot)
        |
        v
MySQL
```

Redis와 WebSocket은 MVP 이후 확장 구성 요소로 둔다.

```text
Backend API (Spring Boot)
        |              |
        v              v
MySQL              Redis
```

---

## 2. Backend 구조

```text
backend/
├── controller
├── service
├── repository
├── domain
├── dto
├── config
├── security
└── common
```

### 계층 책임

- controller: HTTP 요청/응답 처리, 인증 사용자 전달
- service: 밴드 멤버 권한 검증, 도메인 규칙 검증, 트랜잭션 처리
- repository: JPA 기반 데이터 접근
- domain: Entity와 도메인 enum 정의
- dto: 요청/응답 모델 정의
- security: JWT 인증, Spring Security 설정
- common: 공통 응답, 예외, 에러 코드

---

## 3. Frontend 구조

```text
frontend/
├── src
│   ├── api
│   ├── components
│   ├── pages
│   ├── router
│   ├── stores
│   ├── layouts
│   └── types
```

### 계층 책임

- api: 백엔드 API 호출 함수
- components: 재사용 UI 컴포넌트
- pages: 라우트 단위 화면
- router: Vue Router 설정
- stores: Pinia 상태 관리
- layouts: 공통 화면 레이아웃
- types: API 응답과 화면 모델 타입

---

## 4. 인증 및 권한 구조

- JWT Access Token 기반 인증을 사용한다.
- 클라이언트는 `Authorization: Bearer {accessToken}` 헤더를 전송한다.
- Spring Security에서 인증 여부를 검증한다.
- Service 계층에서 현재 사용자가 요청한 밴드의 멤버인지 검증한다.
- 밴드 하위 리소스는 URL의 `bandId`와 실제 리소스의 `bandId`가 일치해야 한다.

---

## 5. 확장 계획

### Redis

- 목록 및 상세 조회 캐싱
- 중복 초대 코드 생성 방지용 분산락
- 알림 큐

### WebSocket

- 실시간 참석 상태 반영
- 실시간 공지

### AI / RAG

- 과거 합주 데이터 기반 곡 추천
- 밴드 스타일 기반 추천
