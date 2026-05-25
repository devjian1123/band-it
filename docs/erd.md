# Band-It ERD 설계

## 주요 엔티티

- User
- Band
- BandMember
- RehearsalSession
- Song
- SessionSong
- Attendance

---

## ERD 관계

User 1 ─── N BandMember N ─── 1 Band

Band 1 ─── N RehearsalSession

Band 1 ─── N Song

RehearsalSession 1 ─── N SessionSong N ─── 1 Song

RehearsalSession 1 ─── N Attendance N ─── 1 BandMember

---

## users

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | PK |
| email | VARCHAR(255) | 이메일 |
| password | VARCHAR(255) | 암호화된 비밀번호 |
| nickname | VARCHAR(50) | 닉네임 |
| created_at | DATETIME | 생성일 |
| updated_at | DATETIME | 수정일 |

제약 조건

- UNIQUE(email)

---

## bands

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | PK |
| name | VARCHAR(100) | 밴드 이름 |
| description | VARCHAR(500) | 설명 |
| invite_code | VARCHAR(50) | 초대 코드 |
| created_by | BIGINT | 생성자 User ID |
| created_at | DATETIME | 생성일 |
| updated_at | DATETIME | 수정일 |

제약 조건

- UNIQUE(invite_code)
- FK(created_by) REFERENCES users(id)

---

## band_members

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | PK |
| band_id | BIGINT | 밴드 ID |
| user_id | BIGINT | 사용자 ID |
| role | VARCHAR(20) | 역할 |
| joined_at | DATETIME | 참여일 |

역할 값

- OWNER
- MEMBER

제약 조건

- UNIQUE(band_id, user_id)
- FK(band_id) REFERENCES bands(id)
- FK(user_id) REFERENCES users(id)

---

## rehearsal_sessions

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | PK |
| band_id | BIGINT | 밴드 ID |
| title | VARCHAR(100) | 일정 제목 |
| rehearsal_at | DATETIME | 합주 일시 |
| location | VARCHAR(255) | 장소 |
| memo | TEXT | 메모 |
| created_by | BIGINT | 생성자 BandMember ID |
| created_at | DATETIME | 생성일 |
| updated_at | DATETIME | 수정일 |

제약 조건

- FK(band_id) REFERENCES bands(id)
- FK(created_by) REFERENCES band_members(id)

---

## songs

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | PK |
| band_id | BIGINT | 밴드 ID |
| title | VARCHAR(150) | 곡 제목 |
| artist | VARCHAR(150) | 아티스트 |
| original_key | VARCHAR(20) | 원곡 키 |
| memo | TEXT | 메모 |
| created_by | BIGINT | 등록자 BandMember ID |
| created_at | DATETIME | 생성일 |
| updated_at | DATETIME | 수정일 |

제약 조건

- FK(band_id) REFERENCES bands(id)
- FK(created_by) REFERENCES band_members(id)

---

## session_songs

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | PK |
| session_id | BIGINT | 일정 ID |
| song_id | BIGINT | 곡 ID |
| sort_order | INT | 연주 순서 |
| memo | VARCHAR(500) | 메모 |
| created_at | DATETIME | 생성일 |
| updated_at | DATETIME | 수정일 |

제약 조건

- UNIQUE(session_id, song_id)
- UNIQUE(session_id, sort_order)
- FK(session_id) REFERENCES rehearsal_sessions(id)
- FK(song_id) REFERENCES songs(id)

비고

- 일정과 곡은 같은 밴드에 속해야 한다.
- 같은 밴드 검증은 Service 계층에서 필수로 수행한다.

---

## attendances

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | PK |
| session_id | BIGINT | 일정 ID |
| band_member_id | BIGINT | 밴드 멤버 ID |
| status | VARCHAR(20) | 참석 상태 |
| memo | VARCHAR(500) | 메모 |
| created_at | DATETIME | 생성일 |
| updated_at | DATETIME | 수정일 |

참석 상태 값

- ATTENDING
- ABSENT
- UNKNOWN

제약 조건

- UNIQUE(session_id, band_member_id)
- FK(session_id) REFERENCES rehearsal_sessions(id)
- FK(band_member_id) REFERENCES band_members(id)

비고

- 참석은 User가 아니라 BandMember 기준으로 기록한다.
- 일정과 밴드 멤버는 같은 밴드에 속해야 한다.
- 같은 밴드 검증은 Service 계층에서 필수로 수행한다.
