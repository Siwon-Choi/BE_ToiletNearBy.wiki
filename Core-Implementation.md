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

[후보 범위 계산](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/7cf07b8d088aee7762165d518b2bae768be22efe/src/main/java/com/toiletnearby/toilet/service/ToiletLocationCandidateService.java#L25-L34) | [위도와 경도 조건을 적용하는 JPQL](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/7cf07b8d088aee7762165d518b2bae768be22efe/src/main/java/com/toiletnearby/toilet/repository/jpa/ToiletJpaRepository.java#L10-L24)

<br><br>

---

<br>

## 격자 후보 캐시

### 문제

Bounding Box로 한 번에 읽는 행을 줄여도, 인접한 두 요청은 후보 영역이 겹치면 그 안의 화장실을 DB에서 중복 조회합니다. 원본 GPS 좌표를 캐시 키로 쓰면 좌표가 조금만 달라져도 다른 키가 되어 후보를 재사용하기 어렵습니다.

**겹치는 후보 조회는 한 번으로 줄이고, 최종 응답은 요청마다 계산합니다.** 같은 격자와 반경의 요청이 후보 목록을 공유하면 반복 DB 조회를 건너뛸 수 있습니다. 최종 결과까지 공유하면 위치가 다른 두 요청의 포함 여부와 거리가 달라지는 점을 반영할 수 없습니다.

![같은 격자의 A와 B가 각자 위치에서 반경 300m로 검색한다. 주황색 화장실은 B의 검색 원 안에 있지만 격자 중심의 300m 후보 사각형 밖에 있다. 800m를 더한 사각형은 이 화장실을 후보에 포함한다.](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/grid-cache-300m-example.svg)

<br>

### 구현

1. **키 정규화.** 위도와 경도를 각각 `0.005°` 격자의 중심값으로 변환합니다. Caffeine 키는 `(격자 중심 위도, 격자 중심 경도, 요청 반경)`입니다. 같은 격자에서 같은 반경으로 요청하면 좌표가 달라도 후보 목록을 공유합니다. 격자나 반경이 달라지면 별도 키를 사용합니다.
2. **히트와 미스.** 히트 시 저장된 후보 목록을 사용해 후보 조회 SQL을 건너뜁니다. 미스 시 격자 중심과 `요청 반경 + 800m`로 Bounding Box를 만들어 DB에서 후보를 조회하고 목록을 저장합니다.
3. **요청별 최종 필터.** 두 경로에서 얻은 후보 각각에 대해 실제 요청 좌표에서의 Haversine 거리를 계산합니다. 거리가 원래 반경보다 작은 후보만 거리와 함께 응답하므로, 같은 후보 목록을 공유한 요청끼리도 결과와 거리가 달라질 수 있습니다.

[캐시 키와 확장 범위 조회](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/7cf07b8d088aee7762165d518b2bae768be22efe/src/main/java/com/toiletnearby/toilet/service/ToiletLocationCandidateService.java#L36-L56) | [실제 위치 거리 계산과 반경 필터](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/7cf07b8d088aee7762165d518b2bae768be22efe/src/main/java/com/toiletnearby/toilet/service/ToiletService.java#L94-L108)

### 왜 800m를 더하나요?

그림의 **주황색 테두리 화장실은 B에서 300m 미만이지만 격자 중심의 300m 후보 사각형 밖에 있습니다.** A가 처음 검색할 때 작은 사각형으로 후보를 저장하면, B는 캐시에서 목록을 가져와 거리를 다시 계산해도 이미 빠진 화장실을 찾을 수 없습니다. 그래서 격자 중심 기준 `1,100m`로 후보 사각형을 넓혀 저장합니다. 최종 응답은 여전히 각자의 위치에서 `300m` 미만으로 제한합니다.

요청 위치를 격자 중심으로 옮긴 거리만큼 후보 범위에 여유가 필요합니다. `0.005°` 격자는 적도 부근에서 한 변이 약 557m이고, 전체 대각선은 약 787m입니다. 중심에서 모서리까지의 거리는 그 절반입니다. 현재 구현은 격자 전체 대각선에 가까운 `800m`를 공통 여유값으로 사용합니다. 후보가 늘어 거리 계산량도 늘 수 있으므로, 여유값의 최적 크기는 별도로 검증할 문제입니다.

Caffeine은 애플리케이션 인스턴스별로 후보 목록을 저장하며, 최대 5,000개 키를 유지하고 기록 후 5분에 만료합니다.

<br>

> [!NOTE]
> **검증 결과**
>
> 로컬 PostgreSQL에 합성 데이터 10만 건을 넣고, k6로 한 좌표에 초당 100건씩 2분간 요청을 예약했습니다. Bounding Box만 사용했을 때와 워밍업한 후보 캐시를 비교한 결과, **p95 응답 시간은 41.57ms에서 8.52ms로 줄었고, k6가 시작하지 못한 반복은 76건에서 0건으로 줄었습니다.** 이 비교는 동일 좌표에서 후보를 재사용했을 때의 결과입니다.
>
> 별도의 결과 비교에서는 대표 좌표 68개에서 전체 탐색과 후보 캐시의 화장실 ID 집합과 반올림한 거리가 모두 일치했습니다. [측정 조건과 검증 범위](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Verification-Notes)

<br><br>

---

<br>

## JWT 입력 경계

로그인에서는 BCrypt 검증 뒤 JWT를 발급하고, 이후 요청은 Resource Server가 서명과 만료를 검증합니다. 비밀번호 변경 값은 URL path가 아니라 request body로 받습니다.

[JWT 발급](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/7cf07b8d088aee7762165d518b2bae768be22efe/src/main/java/com/toiletnearby/global/security/jwt/JwtTokenProvider.java#L22-L42) | [공개 경로와 JWT 인증 설정](https://github.com/ToiletNearby/BE_ToiletNearBy/blob/7cf07b8d088aee7762165d518b2bae768be22efe/src/main/java/com/toiletnearby/global/security/SecurityConfig.java)

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)
