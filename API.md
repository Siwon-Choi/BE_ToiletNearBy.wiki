[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)

# ToiletNearby API

[![문서 홈](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/home.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Home) ![API 명세](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/api-selected.svg) [![아키텍처](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/architecture.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/core.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/local.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Local-Setup)

<br>

기능별 API 경로와 인증 조건을 정리했습니다. 각 표 아래에서 컨트롤러 코드를, [Swagger UI](https://toiletnearby.github.io/BE_ToiletNearBy/)에서 요청과 응답 형식을 확인할 수 있습니다.

<br>

![회원가입부터 내 계정 조회까지의 인증 흐름과 주변 화장실 검색부터 후기 조회까지의 사용 흐름](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/api-overview.svg)

<br><br>

## 01. 인증

계정을 만들고 로그인한 뒤 발급받은 Bearer JWT로 내 계정을 조회합니다.

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 회원가입 | `POST /api/users/register` | 새 계정을 등록합니다. |
| 로그인 | `POST /api/users/login` | 아이디와 비밀번호를 검증하고 JWT를 발급합니다. |
| 내 계정 | `GET /api/users/me` | Bearer JWT에 해당하는 사용자 정보를 조회합니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/source.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/main/src/main/java/com/toiletnearby/user/controller/UserController.java)

<br><br>

---

<br>

## 02. 화장실 조회

현재 위치를 기준으로 주변 화장실을 찾거나 개별 화장실의 정보를 조회합니다. 세 경로 모두 공개입니다.

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 화장실 목록 | `GET /api/toilets` | 등록된 화장실 목록을 조회합니다. |
| 주변 화장실 | `GET /api/toiletsNearBy/{user_x}/{user_y}/{R}` | 경도, 위도, 미터 단위 반경으로 주변 화장실을 검색합니다. |
| 화장실 상세 | `GET /api/toilet/{TOILET_ID}` | 지정한 화장실의 정보를 조회합니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/source.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/main/src/main/java/com/toiletnearby/toilet/controller/ToiletController.java)

<br>

> [!NOTE]
> **주변 검색의 조회 방식**
>
> 같은 격자와 반경으로 들어온 요청은 후보 목록을 재사용하고, 최종 거리는 각 요청의 실제 위치에서 계산합니다. [격자 후보 캐시와 검증 결과](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Core-Implementation#격자-후보-캐시)

<br><br>

---

<br>

## 03. 후기

화장실별 후기 목록은 공개입니다. 후기 상세, 내 후기 조회, 작성, 수정, 평점 변경, 삭제에는 Bearer JWT가 필요합니다.

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 후기 목록 | `GET /api/toilet/{TOILET_ID}/memos` | 화장실에 달린 후기를 조회합니다. |
| 후기 상세 | `GET /api/toilet/{TOILET_ID}/memo/{MEMO_ID}` | 화장실의 특정 후기를 조회합니다. |
| 내 후기 | `GET /api/toilet/mymemo` | 로그인한 사용자가 작성한 후기를 조회합니다. |
| 후기 작성 | `POST /api/toilet/memo` | 화장실에 후기를 등록합니다. |
| 후기 수정 | `PUT /api/toilet/{TOILET_ID}/memo/{MEMO_ID}` | 본인이 작성한 후기 내용을 수정합니다. |
| 평점 변경 | `PUT /api/toilet/{TOILET_ID}/memo/{MEMO_ID}/good` | 지정한 후기의 평점을 변경합니다. |
| 후기 삭제 | `DELETE /api/toilet/{TOILET_ID}/memo/{MEMO_ID}` | 본인이 작성한 후기를 삭제합니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/source.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/main/src/main/java/com/toiletnearby/memo/controller/MemoController.java)

<br><br>

---

<br>

## 04. 화장실 비밀번호

로그인한 사용자가 화장실별로 저장한 비밀번호를 관리합니다. 모든 경로에 Bearer JWT가 필요합니다.

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 조회 | `GET /api/password/{tid}` | 지정한 화장실에 저장한 비밀번호를 조회합니다. |
| 저장 | `POST /api/password/make` | 화장실 비밀번호를 저장합니다. |
| 수정 | `PUT /api/password/{TOILET_ID}/put` | 요청 본문으로 받은 새 비밀번호를 저장합니다. |
| 삭제 | `DELETE /api/password/{tid}/delete` | 지정한 화장실에 저장한 비밀번호를 삭제합니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/source.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/main/src/main/java/com/toiletnearby/password/controller/PasswordController.java)

<br><br>

---

<br>

## 05. 장소 검색

키워드로 장소를 찾는 공개 API입니다.

| 기능 | 메서드와 경로 | 동작 |
| --- | --- | --- |
| 키워드 검색 | `GET /api/places/search` | `query`로 Kakao Local 장소를 검색합니다. 페이지와 위치 조건도 전달할 수 있습니다. |

[![컨트롤러 코드](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/source.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/main/src/main/java/com/toiletnearby/place/controller/PlaceSearchController.java)

<br><br>

## Swagger

[정적 Swagger UI](https://toiletnearby.github.io/BE_ToiletNearBy/)에서 API 명세를 확인할 수 있습니다. 로컬 백엔드를 실행한 경우 `http://localhost:8080/swagger-ui/index.html`에서 요청을 보낼 수 있습니다.

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)
