# Chapter 23: Settlement 프로젝트 분석

> 실제 멀티 모듈 프로젝트 분석

## 학습 목표

- settlement 프로젝트의 구조를 완전히 이해한다
- 각 빌드 파일의 역할을 파악한다
- 모듈 간 의존성 관계를 분석한다
- 실제 프로젝트에서의 Gradle 활용 패턴을 학습한다

## 사전 요구사항

- Part 1 ~ Part 5 학습 완료
- 멀티 모듈 프로젝트 이해

---

## 1. 프로젝트 개요

### 1.1 프로젝트 구조

```
settlement/
├── settings.gradle.kts          # 프로젝트 구성
├── build.gradle.kts             # 루트 빌드 설정
├── gradle.properties            # 빌드 속성
├── gradle/
│   └── wrapper/
│       └── gradle-wrapper.properties
└── subprojects/
    ├── server/
    │   ├── settlement-api/      # REST API 서버
    │   ├── api-gateway/         # API 게이트웨이
    │   └── settlement-batch/    # 배치 처리
    ├── repository/
    │   └── settlement-r2dbc-repository/  # R2DBC 리포지토리
    ├── client/
    │   ├── transfer-api-client/ # 송금 API 클라이언트
    │   └── fcm-client/          # FCM 푸시 클라이언트
    └── common/                  # 공통 모듈
```

### 1.2 모듈별 역할

| 모듈 | 역할 | 특징 |
|-----|------|------|
| settlement-api | REST API 서버 | WebFlux, 실행 가능 |
| api-gateway | 인증/라우팅 | 공통 게이트웨이 로직 |
| settlement-batch | 배치 처리 | 스케줄 작업, 실행 가능 |
| settlement-r2dbc-repository | DB 접근 | R2DBC, 리액티브 |
| transfer-api-client | 외부 API 호출 | WebClient |
| fcm-client | 푸시 알림 | Firebase |
| common | 공통 유틸 | 유틸리티, DTO |

---

## 2. settings.gradle.kts 분석

### 2.1 전체 파일

```kotlin
rootProject.name = "settlement"

include(
    "server:settlement-api",
    "server:api-gateway",
    "server:settlement-batch",
    "repository:settlement-r2dbc-repository",
    "common",
    "client:transfer-api-client",
    "client:fcm-client"
)

makeProjectDir(rootProject, "subprojects")

fun makeProjectDir(project: ProjectDescriptor, group: String) {
    project.children.forEach {
        println("$group -> ${it.name}")
        it.projectDir = file("$group/${it.name}")
        makeProjectDir(it, "$group/${it.name}")
    }
}
```

### 2.2 분석

```
┌─────────────────────────────────────────────────────────────────┐
│                    settings.gradle.kts 분석                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. rootProject.name = "settlement"                           │
│      → 루트 프로젝트 이름 설정                                  │
│                                                                 │
│   2. include(...)                                               │
│      → 7개 모듈 정의 (콜론으로 계층 구분)                      │
│      → "server:settlement-api" → :server:settlement-api        │
│                                                                 │
│   3. makeProjectDir 함수                                        │
│      → 모든 모듈을 subprojects 폴더 아래로 이동                │
│      → 재귀적으로 모든 자식 프로젝트에 적용                    │
│                                                                 │
│   결과:                                                         │
│   :server:settlement-api → subprojects/server/settlement-api  │
│   :common → subprojects/common                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 include 결과

```
프로젝트 트리:
:settlement (루트)
├── :server (그룹)
│   ├── :server:settlement-api
│   ├── :server:api-gateway
│   └── :server:settlement-batch
├── :repository (그룹)
│   └── :repository:settlement-r2dbc-repository
├── :client (그룹)
│   ├── :client:transfer-api-client
│   └── :client:fcm-client
└── :common
```

---

## 3. 루트 build.gradle.kts 분석

### 3.1 플러그인 선언

```kotlin
import org.springframework.boot.gradle.tasks.bundling.BootJar

plugins {
    java
    id("org.springframework.boot") version "3.3.0"
    id("io.spring.dependency-management") version "1.1.5"
}
```

**분석:**
- `java`: Java 플러그인 (루트에서는 실제 사용 안 함)
- `org.springframework.boot`: Spring Boot 플러그인
- `io.spring.dependency-management`: 의존성 버전 관리

### 3.2 버전 변수

```kotlin
val apacheCommonsLang3Version = "3.14.0"
```

**분석:**
- `val`로 버전 상수 정의
- 모든 서브 프로젝트에서 사용 가능

### 3.3 allprojects 블록

```kotlin
allprojects {
    group = "com.example"
    version = "0.0.1-SNAPSHOT"

    repositories {
        mavenCentral()
    }
}
```

**분석:**
- 루트 포함 모든 프로젝트에 적용
- group, version 통일
- 저장소 설정

### 3.4 subprojects 블록

```kotlin
subprojects {
    // 중간 그룹 프로젝트 제외
    if (project.childProjects.isNotEmpty()) {
        return@subprojects
    }

    apply(plugin = "java")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")

    java {
        toolchain {
            languageVersion = JavaLanguageVersion.of(21)
        }
    }

    dependencies {
        "compileOnly"("org.projectlombok:lombok")
        "annotationProcessor"("org.projectlombok:lombok")
        "implementation"("org.apache.commons:commons-lang3:$apacheCommonsLang3Version")

        "testImplementation"("org.springframework.boot:spring-boot-starter-test")
        "testCompileOnly"("org.projectlombok:lombok")
        "testAnnotationProcessor"("org.projectlombok:lombok")
        "testRuntimeOnly"("org.junit.platform:junit-platform-launcher")
    }

    tasks.withType<Test> {
        useJUnitPlatform()
    }

    tasks.named<BootJar>("bootJar") {
        enabled = false
    }

    tasks.named<Jar>("jar") {
        enabled = true
    }
}
```

**분석:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    subprojects 블록 분석                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. 그룹 프로젝트 제외                                        │
│      if (project.childProjects.isNotEmpty())                   │
│      → server, repository, client 그룹은 건너뜀               │
│                                                                 │
│   2. 플러그인 적용                                              │
│      apply(plugin = "java")                                    │
│      apply(plugin = "org.springframework.boot")                │
│      apply(plugin = "io.spring.dependency-management")         │
│                                                                 │
│   3. Java 21 설정                                              │
│      java { toolchain { languageVersion = 21 } }               │
│                                                                 │
│   4. 공통 의존성                                                │
│      - Lombok (compileOnly + annotationProcessor)              │
│      - Apache Commons Lang3                                    │
│      - Spring Boot Test                                        │
│                                                                 │
│   5. 기본값: 라이브러리 모듈                                    │
│      - bootJar.enabled = false                                 │
│      - jar.enabled = true                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. settlement-api 분석

### 4.1 build.gradle.kts

```kotlin
import org.springframework.boot.gradle.tasks.bundling.BootJar

dependencies {
    implementation(project(":server:api-gateway"))
    implementation(project(":repository:settlement-r2dbc-repository"))
    implementation(project(":client:transfer-api-client"))
    implementation(project(":common"))

    implementation("org.springframework.boot:spring-boot-starter-webflux")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("org.springframework.boot:spring-boot-docker-compose")
    implementation("org.springdoc:springdoc-openapi-starter-webflux-ui:2.5.0")

    runtimeOnly("org.mariadb:r2dbc-mariadb:1.1.4")

    testImplementation("org.springframework.restdocs:spring-restdocs-restassured")
    testImplementation("io.rest-assured:rest-assured:5.4.0")
}

tasks.named<BootJar>("bootJar") {
    enabled = true  // 실행 가능한 JAR 생성
}
```

### 4.2 의존성 분석

```
┌─────────────────────────────────────────────────────────────────┐
│                    settlement-api 의존성                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   프로젝트 의존성:                                              │
│   ├── :server:api-gateway        (게이트웨이 로직)             │
│   ├── :repository:settlement-r2dbc-repository (DB 접근)        │
│   ├── :client:transfer-api-client (외부 API)                   │
│   └── :common                    (공통 유틸)                   │
│                                                                 │
│   외부 의존성:                                                  │
│   ├── spring-boot-starter-webflux (리액티브 웹)               │
│   ├── spring-boot-starter-validation (검증)                   │
│   ├── spring-boot-starter-actuator (모니터링)                 │
│   ├── spring-boot-docker-compose (Docker Compose 통합)        │
│   ├── springdoc-openapi (API 문서)                            │
│   └── r2dbc-mariadb (런타임 드라이버)                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 특징

- `bootJar.enabled = true`: 실행 가능한 JAR 생성
- WebFlux 기반 리액티브 웹 애플리케이션
- REST Docs로 API 문서 자동 생성

---

## 5. settlement-r2dbc-repository 분석

### 5.1 build.gradle.kts

```kotlin
dependencies {
    api("org.springframework.boot:spring-boot-starter-data-r2dbc")
    implementation(project(":common"))
}
```

### 5.2 의존성 분석

```
┌─────────────────────────────────────────────────────────────────┐
│                    R2DBC Repository 의존성                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   api("spring-boot-starter-data-r2dbc")                        │
│   └── 이 모듈을 사용하는 곳에서도 R2DBC 클래스 접근 가능       │
│                                                                 │
│   implementation(project(":common"))                           │
│   └── 공통 DTO, 유틸리티 사용                                   │
│                                                                 │
│   결과:                                                         │
│   settlement-api에서 R2DBC Repository, Entity 클래스 사용 가능 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 api vs implementation

```kotlin
// settlement-r2dbc-repository
api("org.springframework.boot:spring-boot-starter-data-r2dbc")

// settlement-api에서
implementation(project(":repository:settlement-r2dbc-repository"))
// → R2DBC 클래스 (ReactiveCrudRepository 등) 접근 가능!
```

---

## 6. 의존성 그래프

### 6.1 전체 의존성

```
┌─────────────────────────────────────────────────────────────────┐
│                    의존성 그래프                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   settlement-api                                                │
│   ├── api-gateway                                              │
│   │   └── common                                               │
│   ├── settlement-r2dbc-repository                              │
│   │   ├── (api) spring-data-r2dbc                             │
│   │   └── common                                               │
│   ├── transfer-api-client                                      │
│   │   └── common                                               │
│   └── common                                                   │
│                                                                 │
│   settlement-batch                                              │
│   ├── settlement-r2dbc-repository                              │
│   │   ├── (api) spring-data-r2dbc                             │
│   │   └── common                                               │
│   ├── fcm-client                                               │
│   │   └── common                                               │
│   └── common                                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 의존성 확인 명령어

```bash
# settlement-api의 의존성 트리
./gradlew :server:settlement-api:dependencies --configuration runtimeClasspath

# 프로젝트 의존성만
./gradlew :server:settlement-api:dependencies | grep "project :"

# 특정 의존성 추적
./gradlew :server:settlement-api:dependencyInsight --dependency spring-data-r2dbc
```

---

## 7. gradle.properties 분석

### 7.1 파일 내용

```properties
# 프로젝트 정보 (예시)
org.gradle.jvmargs=-Xmx2g

# 빌드 최적화
org.gradle.parallel=true
org.gradle.caching=true
```

### 7.2 설정 의미

| 설정 | 의미 |
|-----|------|
| `org.gradle.jvmargs` | Gradle JVM 메모리 설정 |
| `org.gradle.parallel` | 병렬 빌드 활성화 |
| `org.gradle.caching` | 빌드 캐시 활성화 |

---

## 8. 빌드 명령어 모음

### 8.1 기본 빌드

```bash
# 전체 빌드
./gradlew build

# 특정 모듈만 빌드
./gradlew :server:settlement-api:build

# 클린 빌드
./gradlew clean build
```

### 8.2 실행

```bash
# settlement-api 실행
./gradlew :server:settlement-api:bootRun

# settlement-batch 실행
./gradlew :server:settlement-batch:bootRun
```

### 8.3 테스트

```bash
# 전체 테스트
./gradlew test

# 특정 모듈 테스트
./gradlew :server:settlement-api:test

# 테스트 리포트
./gradlew :server:settlement-api:test --tests "*ControllerTest"
```

### 8.4 의존성

```bash
# 프로젝트 목록
./gradlew projects

# 의존성 트리
./gradlew dependencies

# 특정 모듈 의존성
./gradlew :server:settlement-api:dependencies
```

---

## 9. 설계 패턴 정리

### 9.1 적용된 패턴

```
┌─────────────────────────────────────────────────────────────────┐
│                    설계 패턴 요약                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. 기능별 모듈 분리                                           │
│      - server: 실행 가능한 애플리케이션                         │
│      - repository: 데이터 접근                                  │
│      - client: 외부 서비스 통합                                 │
│      - common: 공유 코드                                        │
│                                                                 │
│   2. 공통 설정 중앙화                                           │
│      - 루트 build.gradle.kts에서 subprojects 설정              │
│      - 버전, 플러그인, 공통 의존성 관리                        │
│                                                                 │
│   3. 라이브러리 vs 애플리케이션                                 │
│      - 기본: bootJar=false, jar=true (라이브러리)              │
│      - 실행 모듈: bootJar=true (애플리케이션)                  │
│                                                                 │
│   4. api vs implementation                                     │
│      - R2DBC: api로 노출 (사용처에서 클래스 접근 필요)         │
│      - 나머지: implementation (내부 사용)                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 9.2 개선 가능 사항

| 현재 | 개선 방향 |
|-----|----------|
| 루트 subprojects 설정 | Convention Plugin 분리 |
| 버전 하드코딩 | Version Catalogs |
| 빌드 로직 혼합 | buildSrc 활용 |

---

## 정리

### 핵심 포인트

1. **프로젝트 구조**
   - 7개 모듈, 3개 그룹
   - subprojects 디렉토리 패턴

2. **빌드 설정**
   - 루트에서 공통 설정
   - 모듈별 추가 설정

3. **의존성 관리**
   - api vs implementation 구분
   - 프로젝트 간 의존성 명시

4. **실행 모듈**
   - bootJar.enabled = true
   - settlement-api, settlement-batch

---

## 연습 문제

1. settlement 프로젝트에서 실행 가능한 JAR을 만드는 모듈은?

2. `makeProjectDir` 함수의 역할을 설명하세요.

3. settlement-r2dbc-repository가 R2DBC를 `api`로 선언한 이유는?

---

이전: [Chapter 22: Build Scans](../part5-advanced/22-build-scans.md) | 다음: [Chapter 24: Hands-on Practice](24-practice-hands-on.md)
