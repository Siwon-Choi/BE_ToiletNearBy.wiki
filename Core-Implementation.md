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

`ToiletLocationCandidateService`는 요청 좌표와 반경을 위도와 경도 사각형으로 바꾸고, `x_wgs`, `y_wgs`의 `between` 조건으로 후보를 가져옵니다. `ToiletService`는 이 후보에 Haversine 거리와 원래 반경을 다시 적용합니다.

<br><br>

---

<br>

## 격자 후보 캐시

### 문제

Bounding Box로 한 번의 조회에서 읽는 행은 줄였지만, 위치가 조금씩 다른 요청은 후보 영역이 겹쳐도 매번 DB에서 목록을 가져왔습니다. 원본 좌표를 캐시 키로 사용하면 같은 장소에서도 GPS 좌표가 조금만 달라져 별도 키가 됩니다.

![같은 격자의 요청 A와 B가 확장 사각형의 후보를 공유하고, 실제 위치에서 검색 반경을 적용해 각각 다른 결과를 받는 그림](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/grid-cache-spatial.svg)

<br>

### 구현

1. **키 정규화.** 위도와 경도를 각각 `0.005°` 격자의 중심값으로 변환합니다. Caffeine 키는 `(격자 중심 위도, 격자 중심 경도, 요청 반경)`입니다. 같은 격자에서 같은 반경으로 요청하면 좌표가 달라도 후보 목록을 공유합니다. 격자나 반경이 달라지면 별도 키를 사용합니다.
2. **히트와 미스.** 히트 시 저장된 후보 목록을 사용해 후보 조회 SQL을 건너뜁니다. 미스 시 격자 중심과 `요청 반경 + 800m`로 Bounding Box를 만들어 DB에서 후보를 조회하고 목록을 저장합니다. 격자 중심과 실제 위치가 어긋나므로 요청 반경만 써서 후보를 좁히면 격자 가장자리의 사용자가 찾을 수 있는 화장실이 빠질 수 있습니다. `800m`는 이 차이를 보완하는 현재 구현의 여유값입니다.
3. **요청별 최종 필터.** 두 경로에서 얻은 후보 각각에 대해 실제 요청 좌표에서의 Haversine 거리를 계산합니다. 거리가 원래 반경보다 작은 후보만 거리와 함께 응답하므로, 같은 후보 목록을 공유한 요청끼리도 결과와 거리가 달라질 수 있습니다.

그림에서 A와 B가 각각 `300m`로 검색하면 같은 키를 사용합니다. 캐시가 비어 있으면 격자 중심 기준 `1,100m`로 Bounding Box를 계산해 후보를 저장합니다. 후보를 가져온 뒤에는 A와 B가 각자의 위치에서 `300m` 미만인 화장실만 받습니다. 겹치는 원 안의 화장실은 두 응답에 모두 포함되고, 한쪽 원에만 들어가는 화장실은 그 요청의 응답에만 포함됩니다.

Caffeine은 애플리케이션 인스턴스별로 후보 목록을 저장하며, 최대 5,000개 키를 유지하고 기록 후 5분에 만료합니다. 측정 조건과 결과 대조 범위는 [검증 노트](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Verification-Notes)에 정리했습니다.

<br><br>

---

<br>

## JWT 입력 경계

로그인에서는 BCrypt 검증 뒤 JWT를 발급하고, 이후 요청은 Resource Server가 서명과 만료를 검증합니다. 비밀번호 변경 값은 URL path가 아니라 request body로 받습니다.

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)
