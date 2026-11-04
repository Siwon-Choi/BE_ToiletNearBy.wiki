# 아키텍처

[홈](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Home) · [API](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/API) · **아키텍처** · [핵심 구현](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Core-Implementation) · [검증 노트](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Verification-Notes) · [로컬 실행](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Local-Setup)

<br>

**HTTP 요청 해석, 업무 흐름, 영속성 구현과 외부 장소 검색을 분리해 변경 범위를 제한합니다.**

![ToiletNearby 구성도](https://raw.githubusercontent.com/wiki/Siwon-Choi/BE_ToiletNearBy/assets/architecture-overview.svg)

## 요청 경계

| 영역 | 책임 | 구현 근거 |
| --- | --- | --- |
| Controller | 경로·파라미터·응답 DTO | `toilet`, `memo`, `password`, `place`, `user` controller |
| Service | 검색·후기·평점·사용자 흐름 | `ToiletService`, `MemoService`, `PasswordService`, `UserService` |
| Repository | 도메인 저장 계약 | `ToiletRepository` 등 인터페이스 |
| JPA Adapter | Spring Data JPA와 JPQL 조회 | `*RepositoryJpaAdapter`, `ToiletJpaRepository` |
| External Client | Kakao Local 호출 | `PlaceSearchClient`와 Kakao 구현체 |

서비스는 `ToiletRepository` 같은 저장 계약을 의존하고, JPA 구현체는 그 계약을 연결합니다. 위치 검색 최적화는 서비스 흐름을 바꾸지 않고 후보 목록을 가져오는 경로에만 적용합니다.

## 인증 경계

Spring Security는 세션을 만들지 않는 JWT Resource Server로 구성합니다. 회원가입·로그인과 공개 조회는 허용하고, 내 후기·비밀번호·사용자 정보는 Bearer 토큰을 요구합니다. `role` claim은 Spring Security authority로 변환하며, 인증·인가 실패 응답은 `SecurityExceptionHandler`에서 처리합니다.

![JWT 요청 흐름](https://raw.githubusercontent.com/wiki/Siwon-Choi/BE_ToiletNearBy/assets/jwt-flow.svg)

## 데이터 경계

- 화장실 위치와 후기·평점은 PostgreSQL/Supabase 환경에서 JPA로 관리합니다.
- 주변 검색 후보 목록은 프로세스 로컬 Caffeine 캐시에 보관합니다. 여러 인스턴스 사이에서 공유되는 캐시가 아닙니다.
- 장소 키워드 검색은 Kakao Local API를 호출하며, 서비스는 클라이언트 인터페이스를 통해 외부 구현과 분리합니다.

> [!NOTE]
> **현재 범위**
>
> 캐시 TTL은 5분, 최대 항목 수는 5,000입니다. 화장실 데이터 변경 뒤 위치 후보 캐시를 즉시 무효화하는 정책은 아직 구현하지 않았습니다.
