# Band-It

Band-It는 밴드 합주 일정, 합주곡, 멤버 참석 상태를 한곳에서 관리하는 밴드 운영 관리 서비스입니다.

## 1. 프로젝트 목적

밴드 활동에서는 합주 일정, 연습할 곡, 멤버별 참석 여부, 공지성 메모가 여러 채널에 흩어지는 경우가 많습니다.

Band-It는 MVP 단계에서 일정, 곡, 참석 관리를 먼저 통합하고, 이후 알림과 실시간 공지 기능으로 확장할 수 있는 구조를 목표로 합니다.

## 2. MVP 목표

MVP는 밴드 운영에 필요한 최소 흐름을 제공하는 것을 목표로 합니다.

- 회원가입 / 로그인
- 내 정보 조회
- 밴드 생성
- 초대 코드 기반 밴드 참여
- 밴드 멤버 목록 조회
- 합주 일정 등록 / 조회 / 수정 / 삭제
- 합주곡 등록 / 조회
- 일정별 합주곡 추가 / 제거 / 순서 관리
- 일정별 참석 여부 등록 / 조회

## 3. 기술 스택

### Backend

- Java
- Spring Boot
- Spring Security
- JPA
- MySQL

### Frontend

- Vue 3
- TypeScript
- Pinia
- Vue Router
- Tailwind CSS

### Infra / Tools

- Docker
- GitHub
- IntelliJ IDEA

## 4. MVP 이후 확장 계획

- 일정 알림 기능
- WebSocket 기반 실시간 참석 상태 반영
- 실시간 공지
- Redis 기반 캐싱
- Redis 기반 분산락
- Redis 기반 알림 큐
- 합주곡 추천 기능
- AI / RAG 기반 밴드별 곡 추천
