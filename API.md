# API

[홈](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Home) · **API** · [아키텍처](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Architecture) · [핵심 구현](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Core-Implementation) · [검증 노트](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Verification-Notes) · [로컬 실행](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Local-Setup)

## 명세

[정적 Swagger UI](https://siwon-choi.github.io/BE_ToiletNearBy/)에서 OpenAPI 명세를 확인할 수 있습니다. 로컬 실행 시에는 `/swagger-ui/index.html`을 사용합니다.

## 공개 조회

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/api/toilets` | 화장실 목록 |
| GET | `/api/toilet/{TOILET_ID}` | 화장실 상세 |
| GET | `/api/toiletsNearBy/{user_x}/{user_y}/{R}` | 좌표·반경 기반 주변 화장실 |
| GET | `/api/toilet/{TOILET_ID}/memos` | 화장실 후기 목록 |
| GET | `/api/places/search` | Kakao 키워드 장소 검색 |

주변 검색의 `user_x`, `user_y`는 경도·위도이고 `R`은 미터 단위 반경입니다. 응답 거리와 포함 여부는 요청 좌표 기준으로 계산합니다.

## 사용자와 인증

| Method | Endpoint | 인증 |
| --- | --- | --- |
| POST | `/api/users/register` | 불필요 |
| POST | `/api/users/login` | 불필요 |
| GET | `/api/users/me` | Bearer JWT |
| GET | `/api/users/admin-test` | `ADMIN` authority |

## 후기와 비밀번호

| 범주 | Endpoint | 인증 |
| --- | --- | --- |
| 내 후기 | `GET /api/toilet/mymemo` | Bearer JWT |
| 후기 작성 | `POST /api/toilet/memo` | Bearer JWT |
| 후기 수정·삭제 | `PUT`/`DELETE /api/toilet/{TOILET_ID}/memo/{MEMO_ID}` | Bearer JWT |
| 후기 평점 | `PUT /api/toilet/{TOILET_ID}/memo/{MEMO_ID}/good` | Bearer JWT |
| 비밀번호 | `GET /api/password/{tid}`, `POST /api/password/make`, `PUT /api/password/{TOILET_ID}/put`, `DELETE /api/password/{tid}/delete` | Bearer JWT |

정확한 request/response schema와 오류 응답은 Swagger 문서를 기준으로 합니다.
