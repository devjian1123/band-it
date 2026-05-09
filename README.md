# Band It

Band It은 밴드 합주 일정을 관리하고, 합주곡과 출석 상태를 함께 기록할 수 있는 밴드 운영 관리 서비스입니다.

## 1. 프로젝트 목적

밴드 활동에서는 합주 일정, 합주곡, 멤버 참석 여부, 공지 등을 따로 관리하는 경우가 많습니다.

Band It는 이러한 정보를 하나의 서비스에서 관리하여 밴드 운영의 불편함을 줄이는 것을 목표로 합니다.

## 2. MVP 목표

MVP의 목표는 다음 기능을 제공하는 것입니다.

- 회원가입 / 로그인
- 밴드 생성
- 밴드 멤버 참여
- 합주 일정 등록
- 합주곡 등록
- 일정별 합주곡 관리
- 일정별 참석 여부 관리

## 3. 핵심 기능

### 3.1 사용자

- 회원가입
- 로그인
- 내 정보 조회

### 3.2 밴드

- 밴드 생성
- 밴드 목록 조회
- 밴드 상세 조회
- 밴드 멤버 조회

### 3.3 합주 일정

- 합주 일정 생성
- 합주 일정 조회
- 합주 일정 수정
- 합주 일정 삭제

### 3.4 합주곡

- 곡 등록
- 곡 목록 조회
- 합주 일정에 곡 추가
- 합주 일정에서 곡 제거

### 3.5 출석

- 참석 / 불참 / 미정 상태 등록
- 일정별 참석 현황 조회

## 4. 기술 스택

### Backend

- Java
- Spring Boot
- Spring Security
- JPA
- MySQL
- Redis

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
- DBeaver

## 5. MVP 이후 확장 계획

- 일정 알림 기능
- WebSocket 기반 실시간 알림
- Redis 기반 캐싱
- Redis 분산락
- 합주곡 추천 기능
- AI / RAG 기반 밴드별 곡 추천

## 6. 주요 도메인

- User
- Band
- BandMember
- RehearsalSession
- Song
- SessionSong
- Attendance

## 7. 개발 순서

1. README 작성
2. 요구사항 정리
3. ERD 작성
4. API 명세 작성
5. Backend 초기 세팅
6. Frontend 초기 세팅
7. 인증 기능 구현
8. 밴드 기능 구현
9. 합주 일정 기능 구현
10. 합주곡 기능 구현
11. 출석 기능 구현
12. MVP 배포
