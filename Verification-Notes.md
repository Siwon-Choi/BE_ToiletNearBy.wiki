# 검증 노트

[![문서 홈](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/home.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/api.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/API) [![아키텍처](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/architecture.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/core.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/local.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Local-Setup)

<br>

별도 성능 시험의 **조건·결과·한계를 구현 설명과 분리해 기록**합니다. 제품 API의 운영 성능을 보장하는 수치가 아닙니다.

<br><br>

---

<br>

## 적용 구현

프로덕션 경로는 `Bounding Box → 후보 캐시 → 실제 요청 좌표 거리 재계산`입니다. 캐시 기본값은 `0.005°` 격자, 후보 조회 반경 `요청 반경 + 800m`, Caffeine 최대 5,000개·5분 TTL입니다. 이 설정은 현재 구현값이며 최적값을 증명하는 값은 아닙니다.

## 별도 시험

아래 기록은 제품 API 구현과 별도로 만든 로컬 PostgreSQL·합성 데이터 시험입니다. 운영 환경 성능을 보장하지 않습니다.

| 기록 | 범위 | 확인한 내용 |
| --- | --- | --- |
| 고정 좌표 k6 | 100,000건, 100RPS, 120초 | Bounding Box와 warm 후보 캐시의 단일 좌표 비교 |
| 인접 좌표 대조 | 68개 대표 좌표, 3km | legacy와 cached의 ID 집합·반올림 거리 대조 |
| 다중 반경 대조 | 경계·모서리 좌표, 300m/1km/3km | 대표 조합에서 결과 동등성 대조 |

고정 좌표 k6의 한 번의 로컬 실행에서는 Bounding Box p95 41.570ms, warm 후보 캐시 p95 8.520ms였고 HTTP 실패는 없었습니다. 이 수치는 해당 시드·PC·런타임의 관찰값입니다. 원시 결과와 조건은 저장소의 `tools/grid-experiment/postgres-k6-20261031-report.md`에 있습니다.

인접 좌표 시험에서는 68개 좌표에서 legacy/cached의 누락·추가·반올림 거리 불일치가 모두 0건이었습니다. 다만 거리 오름차순 정렬은 두 경로 모두 보장하지 않습니다.

> [!WARNING]
> **제외한 결과**
>
> 좌표 정규화 대조를 위해 수행한 후속 100RPS 반복 중 일부는 cache counter와 완료 요청 수가 맞지 않았고, 이후 Docker 10RPS 파일럿도 목표 부하를 수용하지 못했습니다. 이 위키의 성능 수치와 결론에는 사용하지 않습니다. 정정 기록은 `tools/grid-experiment/normalization-cache-20261101-report.md`에 보존합니다.

<br><br>

---

<br>

## 해석 범위

- 후보 캐시의 정확성은 대표 좌표·반경 조합에서 대조했습니다. 모든 위도·반경을 수학적으로 보장한 것은 아닙니다.
- `800m` 후보 확장은 현재 격자 중심과 실제 좌표의 차이를 보완하기 위한 값입니다.
- 캐시는 프로세스 로컬입니다. 다중 인스턴스·운영 네트워크·실제 데이터 분포는 이 시험 범위 밖입니다.

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)
