# Band-It API 명세서

## 공통 규칙

### Base URL

```text
/api/v1
```

### 인증 방식

```http
Authorization: Bearer {accessToken}
```

회원가입과 로그인 API를 제외한 모든 API는 인증이 필요하다.

### 공통 에러 응답

```json
{
  "code": "BAND_NOT_FOUND",
  "message": "밴드를 찾을 수 없습니다."
}
```

### 주요 상태 코드

- 200 OK: 조회, 수정 성공
- 201 Created: 생성 성공
- 204 No Content: 삭제 성공
- 400 Bad Request: 요청 값 오류
- 401 Unauthorized: 인증 실패
- 403 Forbidden: 밴드 접근 권한 없음
- 404 Not Found: 리소스 없음
- 409 Conflict: 중복 리소스 또는 상태 충돌

---

## Auth API

### 회원가입

```http
POST /api/v1/auth/signup
```

Request

```json
{
  "email": "user@example.com",
  "password": "password1234",
  "nickname": "devjian"
}
```

Response `201 Created`

```json
{
  "id": 1,
  "email": "user@example.com",
  "nickname": "devjian"
}
```

### 로그인

```http
POST /api/v1/auth/login
```

Request

```json
{
  "email": "user@example.com",
  "password": "password1234"
}
```

Response `200 OK`

```json
{
  "accessToken": "jwt-access-token",
  "tokenType": "Bearer"
}
```

---

## User API

### 내 정보 조회

```http
GET /api/v1/users/me
```

Response `200 OK`

```json
{
  "id": 1,
  "email": "user@example.com",
  "nickname": "devjian"
}
```

---

## Band API

### 밴드 생성

```http
POST /api/v1/bands
```

Request

```json
{
  "name": "Weekend Band",
  "description": "주말 합주 밴드"
}
```

Response `201 Created`

```json
{
  "id": 1,
  "name": "Weekend Band",
  "description": "주말 합주 밴드",
  "inviteCode": "ABCD12",
  "myRole": "OWNER"
}
```

### 내가 속한 밴드 목록 조회

```http
GET /api/v1/bands?page=0&size=20
```

### 밴드 상세 조회

```http
GET /api/v1/bands/{bandId}
```

### 밴드 멤버 목록 조회

```http
GET /api/v1/bands/{bandId}/members
```

### 초대 코드로 밴드 참여

```http
POST /api/v1/bands/join
```

Request

```json
{
  "inviteCode": "ABCD12"
}
```

Response `200 OK`

```json
{
  "bandId": 1,
  "bandName": "Weekend Band",
  "myRole": "MEMBER"
}
```

---

## Session API

### 합주 일정 생성

```http
POST /api/v1/bands/{bandId}/sessions
```

Request

```json
{
  "title": "5월 셋째 주 합주",
  "rehearsalAt": "2026-05-30T19:00:00",
  "location": "홍대 합주실 A",
  "memo": "신곡 위주로 연습"
}
```

### 합주 일정 목록 조회

```http
GET /api/v1/bands/{bandId}/sessions?page=0&size=20
```

### 합주 일정 상세 조회

```http
GET /api/v1/bands/{bandId}/sessions/{sessionId}
```

### 합주 일정 수정

```http
PUT /api/v1/bands/{bandId}/sessions/{sessionId}
```

Request

```json
{
  "title": "5월 셋째 주 합주",
  "rehearsalAt": "2026-05-30T20:00:00",
  "location": "홍대 합주실 B",
  "memo": "시간 변경"
}
```

### 합주 일정 삭제

```http
DELETE /api/v1/bands/{bandId}/sessions/{sessionId}
```

Response `204 No Content`

---

## Song API

### 합주곡 등록

```http
POST /api/v1/bands/{bandId}/songs
```

Request

```json
{
  "title": "Song Title",
  "artist": "Artist Name",
  "originalKey": "E",
  "memo": "커버 버전 기준"
}
```

### 합주곡 목록 조회

```http
GET /api/v1/bands/{bandId}/songs?page=0&size=20
```

### 합주곡 상세 조회

```http
GET /api/v1/bands/{bandId}/songs/{songId}
```

### 합주곡 수정

```http
PUT /api/v1/bands/{bandId}/songs/{songId}
```

### 합주곡 삭제

```http
DELETE /api/v1/bands/{bandId}/songs/{songId}
```

Response `204 No Content`

---

## Session Song API

### 일정에 곡 추가

```http
POST /api/v1/bands/{bandId}/sessions/{sessionId}/songs
```

Request

```json
{
  "songId": 10,
  "sortOrder": 1,
  "memo": "첫 곡"
}
```

### 일정의 곡 목록 조회

```http
GET /api/v1/bands/{bandId}/sessions/{sessionId}/songs
```

### 일정 내 곡 순서 변경

```http
PATCH /api/v1/bands/{bandId}/sessions/{sessionId}/songs/{sessionSongId}/order
```

Request

```json
{
  "sortOrder": 2
}
```

### 일정에서 곡 제거

```http
DELETE /api/v1/bands/{bandId}/sessions/{sessionId}/songs/{sessionSongId}
```

Response `204 No Content`

---

## Attendance API

### 내 참석 상태 등록

```http
PUT /api/v1/bands/{bandId}/sessions/{sessionId}/attendance/me
```

Request

```json
{
  "status": "ATTENDING",
  "memo": "참석 가능"
}
```

상태 값

- ATTENDING
- ABSENT
- UNKNOWN

### 참석 현황 조회

```http
GET /api/v1/bands/{bandId}/sessions/{sessionId}/attendances
```

Response `200 OK`

```json
[
  {
    "memberId": 1,
    "userId": 1,
    "nickname": "devjian",
    "status": "ATTENDING",
    "memo": "참석 가능"
  }
]
```
