[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)

# 핵심 구현

[![문서 홈](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/home.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/api.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/API) [![아키텍처](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/architecture.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Architecture) ![핵심 구현](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/core-selected.svg) [![로컬 실행](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/local.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Local-Setup)

위치 검색과 인증에 적용한 세 가지 사례입니다. **문제와 처리 흐름을 먼저 보고, 구현 코드와 선택 근거를 이어서 읽을 수 있습니다.** 별도 시험의 범위와 한계는 [검증 노트](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Verification-Notes)에서 분리합니다.

**구현 사례 바로가기**

[![Bounding Box](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/case-aligned-1.svg)](#bounding-box-후보-조회) [![격자 후보 캐시](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/case-aligned-2.svg)](#격자-후보-캐시) [![JWT 입력 경계](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/case-aligned-3.svg)](#jwt-입력-경계)

<br><br>

## Bounding Box 후보 조회

### 문제

전체 화장실을 애플리케이션으로 가져온 뒤 거리 계산을 수행하면, 검색 반경과 관계없는 행까지 읽습니다. 후보 조회를 DB로 옮기고 실제 거리 필터는 남겼습니다.

![전체 탐색과 Bounding Box 후보 조회 비교](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/bounding-box-comparison.svg)

<br>

### 구현

`ToiletLocationCandidateService`는 요청 좌표·반경을 위도와 경도 사각형으로 바꾸고, `x_wgs`, `y_wgs`의 `between` 조건으로 후보를 가져옵니다. `ToiletService`는 이 후보에 Haversine 거리와 원래 반경을 다시 적용합니다.

<br><br>

---

<br>

## 격자 후보 캐시

### 문제

같은 장소에서도 GPS 좌표가 흔들립니다. 정확한 좌표를 키로 쓰면 인접한 요청이 후보 목록을 재사용하지 못합니다.

![격자 키와 실제 좌표 재계산](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/grid-cache-flow.svg)

<br>

### 구현

좌표를 `0.005°` 격자 중심으로 보정하고 반경과 함께 Caffeine 키로 사용합니다. 캐시에는 최종 응답이 아니라 후보 목록만 넣습니다. 격자 중심에서 `반경 + 800m`로 후보를 구한 뒤, 요청의 실제 좌표와 반경으로 최종 포함 여부와 거리를 다시 계산합니다.

<br><br>

---

<br>

## JWT 입력 경계

로그인에서는 BCrypt 검증 뒤 JWT를 발급하고, 이후 요청은 Resource Server가 서명과 만료를 검증합니다. 비밀번호 변경 값은 URL path가 아니라 request body로 받습니다.

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)
