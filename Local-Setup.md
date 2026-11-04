# 로컬 실행

[홈](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Home) · [API](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/API) · [아키텍처](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Architecture) · [핵심 구현](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Core-Implementation) · [검증 노트](https://github.com/Siwon-Choi/BE_ToiletNearBy/wiki/Verification-Notes) · **로컬 실행**

## 요구 사항

- Java 17
- PostgreSQL 또는 프로젝트에서 사용하는 로컬 개발 프로필
- Kakao 장소 검색을 사용할 경우 REST API 키 설정

## 실행

```bash
git clone https://github.com/Siwon-Choi/BE_ToiletNearBy.git
cd BE_ToiletNearBy
./gradlew bootRun
```

Windows PowerShell에서는 `./gradlew.bat bootRun`을 사용합니다.

## 문서와 확인

애플리케이션 실행 뒤 다음 주소에서 API schema와 요청 형식을 확인합니다.

```text
http://localhost:8080/swagger-ui/index.html
```

정적 API 문서는 [GitHub Pages Swagger UI](https://siwon-choi.github.io/BE_ToiletNearBy/)에서 확인할 수 있습니다.
