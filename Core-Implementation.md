# 핵심 구현

[홈](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Home) · [API](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/API) · [아키텍처](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Architecture) · **핵심 구현** · [검증 노트](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Verification-Notes) · [로컬 실행](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Local-Setup)

위치 검색과 인증 요청에서 실제 코드가 선택한 처리 순서입니다. 구현 설명과 별도 시험 결과는 [검증 노트](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Verification-Notes)에서 분리합니다.

## Bounding Box 후보 조회

전체 화장실을 애플리케이션으로 가져온 뒤 거리 계산을 수행하면, 검색 반경과 무관한 행까지 읽게 됩니다. `ToiletLocationCandidateService`는 요청 좌표와 반경을 위도·경도 사각형으로 변환하고, JPQL `between` 조건으로 후보만 조회합니다. 이후에만 Haversine 거리 계산과 최종 반경 필터를 적용합니다.

![전체 탐색과 Bounding Box 후보 조회 비교](https://raw.githubusercontent.com/wiki/Siwon-Choi/BE_ToiletNearBy/assets/bounding-box-comparison.svg)

```java
return toiletRepository.findWithinBoundingBox(
        bounds.minLongitude(), bounds.maxLongitude(),
        bounds.minLatitude(), bounds.maxLatitude());
```

`toilets(x_wgs, y_wgs)` 복합 인덱스는 이 후보 조회 경로를 지원합니다. Bounding Box는 원이 아니라 사각형이므로, 최종 거리 필터를 생략하지 않습니다.

## 격자 후보 캐시

GPS는 같은 장소에서도 좌표가 미세하게 달라집니다. 정확한 좌표를 그대로 키로 쓰면 비슷한 요청이 서로 다른 캐시 항목으로 나뉩니다. 현재 구현은 위도·경도를 `0.005°` 격자 중심으로 보정하고, `rangeMeters`와 함께 키로 사용합니다.

![격자 키와 실제 좌표 재계산](https://raw.githubusercontent.com/wiki/Siwon-Choi/BE_ToiletNearBy/assets/grid-cache-flow.svg)

캐시에 넣는 값은 최종 응답이 아니라 **Bounding Box 후보 목록**입니다. 격자 중심으로 조회할 때는 실제 반경에 `800m`를 더해 후보 범위를 넓히고, 응답을 만들 때는 요청의 원래 좌표와 반경으로 거리를 다시 계산합니다.

```java
double gridLatitude = ToiletSearchGrid.snap(userY);
double gridLongitude = ToiletSearchGrid.snap(userX);

return toNearbySearchResult(
        toiletLocationCandidateService.findCandidates(gridLatitude, gridLongitude, rangeMeters),
        rangeMeters, userX, userY);
```

따라서 인접 요청은 후보 목록을 재사용할 수 있지만, 사용자에게 돌려주는 포함 여부와 거리는 각 요청 기준으로 계산됩니다.

## JWT 인증 흐름

로그인에서는 비밀번호를 BCrypt로 검증한 뒤 JWT를 발급합니다. 이후 Bearer 토큰의 서명·만료 검증은 Spring Security OAuth2 Resource Server에 위임하고, `role` claim은 authority로 변환합니다.

비밀번호 변경 값은 URL path가 아니라 request body로 받습니다. URL 로그에 민감 값이 섞이는 경로를 피하기 위한 입력 경계입니다.

## 후기와 평점 반영

후기 생성·수정·삭제는 인증된 사용자의 `Authentication.getName()`을 기준으로 처리합니다. 후기의 `good` 값 변경은 `MemoService`를 거쳐 화장실의 누적 평점 통계에 반영합니다. DTO는 웹 입력·응답 변환에 사용하고, 도메인과 저장 구현을 직접 노출하지 않습니다.
