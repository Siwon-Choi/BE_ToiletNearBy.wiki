[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)

# API 명세

[![문서 홈](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/home.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Home) ![API 명세](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/api-selected.svg) [![아키텍처](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/architecture.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/core.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/local.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Local-Setup)

<br>

**정확한 request·response schema는 Swagger 문서에서 확인합니다.** 이 문서는 기능별 endpoint와 인증 경계만 빠르게 보여줍니다.

<br><br>

## 공개 조회

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/api/toilets` | 화장실 목록 |
| GET | `/api/toilet/{TOILET_ID}` | 화장실 상세 |
| GET | `/api/toiletsNearBy/{user_x}/{user_y}/{R}` | 좌표·반경 기반 주변 화장실 |
| GET | `/api/toilet/{TOILET_ID}/memos` | 후기 목록 |
| GET | `/api/places/search` | Kakao 키워드 장소 검색 |

<br><br>

---

<br>

## 인증 요청

| Method | Endpoint | 인증 |
| --- | --- | --- |
| POST | `/api/users/register` | 불필요 |
| POST | `/api/users/login` | 불필요 |
| GET | `/api/users/me` | Bearer JWT |
| POST | `/api/toilet/memo` | Bearer JWT |
| GET/POST/PUT/DELETE | `/api/password/**` | Bearer JWT |

<br><br>

## Swagger

[정적 Swagger UI](https://toiletnearby.github.io/BE_ToiletNearBy/) · 로컬 실행 뒤 `http://localhost:8080/swagger-ui/index.html`

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)
