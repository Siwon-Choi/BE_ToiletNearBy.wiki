[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)

# 아키텍처

[![문서 홈](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/home.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/api.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/API) ![아키텍처](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/architecture-selected.svg) [![핵심 구현](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/core.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Core-Implementation) [![로컬 실행](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/local.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy/wiki/Local-Setup)

<br>

**HTTP 요청 해석, 업무 흐름, 영속성 구현과 외부 장소 검색을 분리했습니다.** 이 문서는 실제 요청이 지나가는 경계와 위치 검색 경로를 설명합니다.

<br><br>

## 01. 요청 경계

![ToiletNearby 구성도](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/architecture-overview-centered.svg)

| 영역 | 담당하는 일 | 경계 밖에 두는 일 |
| --- | --- | --- |
| Controller | 경로, 입력, 응답 DTO | DB 조회와 거리 계산 |
| Service | 검색, 후기, 사용자 업무 처리 | HTTP 변환 세부 사항 |
| Repository | 저장 계약 | 웹 요청 해석 |
| JPA Adapter | JPQL과 엔티티 변환 | 응답 DTO 작성 |
| Place Client | Kakao Local 호출 | 서비스의 업무 판단 |

<br><br>

---

<br>

## 02. 인증 경계

JWT는 서버 세션을 만들지 않는 Spring Security Resource Server에서 검증합니다. 회원가입, 로그인, 공개 조회는 허용하고, 내 후기, 비밀번호, 내 정보는 Bearer 토큰을 요구합니다. `role` claim은 authority로 변환합니다.

![JWT 요청 흐름](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/jwt-flow-centered.svg)

<br><br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/ToiletNearby/BE_ToiletNearBy/assets/back.svg)](https://github.com/ToiletNearby/BE_ToiletNearBy)
