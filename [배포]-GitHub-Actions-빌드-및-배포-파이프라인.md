# GitHub Actions 빌드 및 배포 파이프라인

## 개요
 
GitHub Actions를 사용하여 빌드·테스트·배포 파이프라인을 구성했다. CI는 push/PR마다 자동 실행되고, CD는 수동 트리거(workflow_dispatch)로 Docker 이미지를 빌드해 GHCR에 배포한다.
 
---
 
## CI (Continuous Integration)
 
### 트리거 조건
 
| 이벤트 | 대상 브랜치 |
|---|---|
| push | main, develop, feature* |
| pull_request | main, develop |
 
### 파이프라인 흐름
 
```
Checkout → JDK 21 설정 → Gradle 캐시 복원 → Build & Test (check + jacocoAggregateReport) → 커버리지 리포트 업로드
```
 
### 주요 구성
 
**빌드 환경:** Ubuntu Latest, JDK 21 (Temurin)
 
**Gradle 캐시:** `~/.gradle/caches`와 `~/.gradle/wrapper`를 캐싱한다. 키는 `gradle-wrapper.properties`와 `*.gradle*` 파일의 해시로 생성되어, 의존성이 변경될 때만 캐시가 갱신된다.
 
**테스트 및 커버리지:** `./gradlew check jacocoAggregateReport`로 전 모듈 테스트와 커버리지 검증을 한 번에 실행한다. 실패 여부와 관계없이(`if: always()`) 커버리지 리포트를 Artifact로 업로드하여, 실패한 빌드에서도 커버리지를 확인한다.
 
**리포트 업로드:** 집계 리포트(`build/reports/jacoco/aggregate/`)와 모듈별 리포트(domain, application, infrastructure, api)를 각각 분리 업로드하며, 7일간 보관한다.
 
---
 
## CD (Continuous Deployment)
 
### 트리거 조건
 
| 이벤트 | 입력 | 기본값 |
|---|---|---|
| workflow_dispatch (수동) | 배포 환경 선택 (prod) | prod |
 
### 파이프라인 흐름
 
```
Checkout → JDK 21 설정 → Gradle 캐시 복원 → bootJar 빌드 (테스트 제외) → GHCR 로그인 → Docker 이미지 빌드 & 푸시
```
 
### 주요 구성
 
**JAR 빌드:** `./gradlew :app:bootJar --no-daemon -x test`로 테스트를 건너뛰고 JAR만 생성한다. CI에서 이미 테스트를 통과한 코드만 배포 대상이므로 중복 실행하지 않는다.
 
**Docker 레지스트리:** GitHub Container Registry(GHCR)를 사용한다. `GITHUB_TOKEN`으로 인증하며, 별도 레지스트리 인프라 없이 GitHub 내에서 이미지를 관리한다.
 
**이미지 태깅:** 이미지 하나당 두 개의 태그를 부여한다.
 
| 태그 | 형식 | 용도 |
|---|---|---|
| latest | `{env}-latest` | 항상 최신 이미지를 가리킴 |
| commit SHA | `{env}-{sha}` | 특정 커밋으로 롤백 가능 |
 
---
 
## 설계 결정
 
**CI와 CD를 분리한 이유:** CI는 모든 push/PR에서 자동 실행되어 코드 품질을 보장하고, CD는 수동 트리거로 배포 시점을 제어한다. 자동 배포로 인한 의도치 않은 프로덕션 반영을 방지하기 위해 workflow_dispatch를 선택했다.
 
**CD에서 테스트를 건너뛰는 이유:** CI 워크플로우에서 이미 `check` + 커버리지 검증을 통과한 상태이므로, CD에서 동일 테스트를 반복하면 배포 시간만 늘어난다. `-x test` 플래그로 빌드 시간을 단축했다.