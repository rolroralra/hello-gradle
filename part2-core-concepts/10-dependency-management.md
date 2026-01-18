# Chapter 10: Dependency Management

> 의존성 선언과 관리

## 학습 목표

- 의존성 Configuration의 종류와 차이를 이해한다
- implementation과 api의 차이를 명확히 구분한다
- 프로젝트 의존성을 선언할 수 있다
- 버전 충돌을 해결하고 의존성을 분석할 수 있다

## 사전 요구사항

- Chapter 09 완료
- 플러그인에 대한 기본 이해

---

## 1. 의존성 기본

### 1.1 의존성 선언

```kotlin
dependencies {
    // GAV 표기법: Group:Artifact:Version
    implementation("org.springframework.boot:spring-boot-starter:3.2.5")

    // 맵 표기법
    implementation(group = "org.springframework.boot",
                   name = "spring-boot-starter",
                   version = "3.2.5")
}
```

### 1.2 저장소 설정

```kotlin
repositories {
    mavenCentral()  // Maven Central
    google()        // Google Maven
    mavenLocal()    // 로컬 Maven 캐시

    maven {
        url = uri("https://repo.company.com/maven")
    }
}
```

---

## 2. Dependency Configuration

### 2.1 주요 Configuration

```
┌─────────────────────────────────────────────────────────────────┐
│                   Dependency Configurations                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Main Source Set                                               │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                                                         │  │
│   │  compileOnly ─────┐                                    │  │
│   │                   ├──▶ compileClasspath               │  │
│   │  implementation ──┤                                    │  │
│   │       │          │                                     │  │
│   │       │          ├──▶ runtimeClasspath ◀── runtimeOnly│  │
│   │       │          │                                     │  │
│   │  api ─┴──────────┴──▶ (소비자에게 노출)                │  │
│   │                                                         │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   Test Source Set                                               │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                                                         │  │
│   │  testCompileOnly ─┐                                    │  │
│   │                   ├──▶ testCompileClasspath           │  │
│   │  testImplementation┘                                   │  │
│   │       │                                                │  │
│   │       └──────────▶ testRuntimeClasspath ◀─ testRuntime │  │
│   │                                                         │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Configuration 설명

| Configuration | 컴파일 | 런타임 | 전이 노출 | 용도 |
|--------------|:-----:|:-----:|:-------:|------|
| `implementation` | O | O | X | 내부 구현용 |
| `api` | O | O | O | 외부 노출용 (java-library) |
| `compileOnly` | O | X | X | 컴파일만 필요 |
| `runtimeOnly` | X | O | X | 런타임만 필요 |
| `annotationProcessor` | - | - | X | 어노테이션 처리 |
| `testImplementation` | O | O | X | 테스트용 |

---

## 3. implementation vs api

### 3.1 핵심 차이

```kotlin
// java-library 플러그인 필요
plugins {
    `java-library`
}

dependencies {
    // implementation: 이 라이브러리의 소비자에게 노출 안 됨
    implementation("com.google.guava:guava:33.0.0-jre")

    // api: 이 라이브러리의 소비자에게도 노출됨
    api("org.springframework:spring-core:6.1.0")
}
```

### 3.2 전이 의존성 예시

```
┌─────────────────────────────────────────────────────────────────┐
│                   api vs implementation                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Module A                                                      │
│   ├── api: spring-core                                         │
│   └── implementation: guava                                    │
│                                                                 │
│   Module B (depends on A)                                       │
│   ├── Can see: spring-core ✓ (A가 api로 선언)                  │
│   └── Cannot see: guava ✗ (A가 implementation으로 선언)         │
│                                                                 │
│   결과:                                                         │
│   - B에서 spring-core 클래스 직접 사용 가능                    │
│   - B에서 guava 클래스 사용하려면 직접 의존성 추가 필요         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 settlement 프로젝트 예시

```kotlin
// settlement-r2dbc-repository/build.gradle.kts
plugins {
    `java-library`
}

dependencies {
    // api: 이 모듈을 사용하는 모듈에서도 R2DBC 클래스 접근 가능
    api("org.springframework.boot:spring-boot-starter-data-r2dbc")

    // implementation: 내부 구현에만 사용
    implementation("org.mariadb:r2dbc-mariadb:1.1.4")
}

// settlement-api/build.gradle.kts
dependencies {
    implementation(project(":repository:settlement-r2dbc-repository"))
    // → spring-boot-starter-data-r2dbc 클래스 사용 가능 (api)
    // → r2dbc-mariadb 클래스 직접 사용 불가 (implementation)
}
```

### 3.4 선택 가이드

| 상황 | 선택 | 이유 |
|-----|------|------|
| 공개 API에 타입 노출 | `api` | 소비자가 해당 타입 필요 |
| 내부 구현에만 사용 | `implementation` | 캡슐화, 빌드 최적화 |
| 기본값 | `implementation` | 대부분의 경우 |

---

## 4. 프로젝트 의존성

### 4.1 기본 선언

```kotlin
dependencies {
    // 서브 프로젝트 의존성
    implementation(project(":common"))
    implementation(project(":repository:settlement-r2dbc-repository"))

    // api로 노출
    api(project(":shared-api"))
}
```

### 4.2 settlement 프로젝트 의존성 구조

```
┌─────────────────────────────────────────────────────────────────┐
│               settlement 프로젝트 의존성 그래프                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   settlement-api                                                │
│   ├── common                                                   │
│   ├── api-gateway                                              │
│   ├── settlement-r2dbc-repository                              │
│   └── transfer-api-client                                      │
│                                                                 │
│   settlement-batch                                              │
│   ├── common                                                   │
│   ├── settlement-r2dbc-repository                              │
│   └── fcm-client                                               │
│                                                                 │
│   settlement-r2dbc-repository                                   │
│   └── (api) spring-boot-starter-data-r2dbc                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. 버전 관리

### 5.1 BOM (Bill of Materials)

```kotlin
dependencies {
    // BOM 적용
    implementation(platform("org.springframework.boot:spring-boot-dependencies:3.2.5"))

    // 버전 생략 가능
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
}
```

### 5.2 Spring Dependency Management 플러그인

```kotlin
plugins {
    java
    id("io.spring.dependency-management") version "1.1.4"
}

dependencyManagement {
    imports {
        mavenBom("org.springframework.boot:spring-boot-dependencies:3.2.5")
    }
}

dependencies {
    // 버전 생략
    implementation("org.springframework.boot:spring-boot-starter")
}
```

### 5.3 Version Catalogs

```toml
# gradle/libs.versions.toml
[versions]
spring-boot = "3.2.5"
junit = "5.10.0"

[libraries]
spring-boot-starter = { module = "org.springframework.boot:spring-boot-starter", version.ref = "spring-boot" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }

[bundles]
testing = ["junit-jupiter"]

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }
```

```kotlin
// build.gradle.kts
dependencies {
    implementation(libs.spring.boot.starter)
    testImplementation(libs.bundles.testing)
}
```

---

## 6. 의존성 충돌 해결

### 6.1 버전 충돌 확인

```bash
# 의존성 트리 확인
./gradlew dependencies

# 특정 Configuration만
./gradlew dependencies --configuration runtimeClasspath

# 충돌 확인
./gradlew dependencyInsight --dependency guava
```

### 6.2 버전 강제 지정

```kotlin
configurations.all {
    resolutionStrategy {
        // 특정 버전 강제
        force("com.google.guava:guava:33.0.0-jre")

        // 동적 버전을 구체 버전으로
        eachDependency {
            if (requested.group == "org.slf4j") {
                useVersion("2.0.9")
            }
        }
    }
}
```

### 6.3 의존성 제외

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web") {
        // 특정 전이 의존성 제외
        exclude(group = "org.springframework.boot", module = "spring-boot-starter-tomcat")
    }
}

// 전역 제외
configurations.all {
    exclude(group = "commons-logging", module = "commons-logging")
}
```

### 6.4 의존성 대체

```kotlin
configurations.all {
    resolutionStrategy.dependencySubstitution {
        // 라이브러리를 프로젝트로 대체
        substitute(module("com.example:my-lib"))
            .using(project(":my-lib-local"))

        // 다른 라이브러리로 대체
        substitute(module("log4j:log4j"))
            .using(module("org.apache.logging.log4j:log4j-1.2-api:2.20.0"))
    }
}
```

---

## 7. 의존성 분석

### 7.1 의존성 트리

```bash
$ ./gradlew :server:settlement-api:dependencies --configuration runtimeClasspath

runtimeClasspath
+--- project :common
+--- project :server:api-gateway
|    \--- org.springframework.boot:spring-boot-starter-webflux
|         +--- org.springframework.boot:spring-boot-starter
|         |    +--- org.springframework.boot:spring-boot
|         |    |    +--- org.springframework:spring-core:6.1.6
|         |    ...
```

### 7.2 특정 의존성 분석

```bash
$ ./gradlew dependencyInsight --dependency spring-core --configuration compileClasspath

org.springframework:spring-core:6.1.6
   variant "compile" [
      org.gradle.status = release (not requested)
   ]

org.springframework:spring-core:6.1.6
\--- org.springframework.boot:spring-boot:3.2.5
     \--- org.springframework.boot:spring-boot-starter:3.2.5
          \--- compileClasspath
```

### 7.3 Build Scan

```bash
$ ./gradlew build --scan

# 출력되는 URL에서 의존성 그래프, 충돌 등 확인 가능
https://gradle.com/s/abc123
```

---

## 8. 실습: settlement 의존성 분석

### 8.1 의존성 구성 확인

```kotlin
// settlement-api/build.gradle.kts
dependencies {
    // 프로젝트 의존성
    implementation(project(":server:api-gateway"))
    implementation(project(":repository:settlement-r2dbc-repository"))
    implementation(project(":client:transfer-api-client"))
    implementation(project(":common"))

    // Spring Boot
    implementation("org.springframework.boot:spring-boot-starter-webflux")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("org.springframework.boot:spring-boot-docker-compose")

    // API 문서
    implementation("org.springdoc:springdoc-openapi-starter-webflux-ui:2.5.0")

    // 데이터베이스 (런타임만)
    runtimeOnly("org.mariadb:r2dbc-mariadb:1.1.4")

    // 테스트
    testImplementation("org.springframework.restdocs:spring-restdocs-restassured")
    testImplementation("io.rest-assured:rest-assured:5.4.0")
}
```

### 8.2 공통 의존성 (루트)

```kotlin
// build.gradle.kts (루트)
subprojects {
    // ...
    dependencies {
        compileOnly("org.projectlombok:lombok")
        implementation("org.apache.commons:commons-lang3:${apacheCommonsLang3Version}")
        implementation("com.google.guava:guava:${guavaVersion}")
        implementation("io.awspring.cloud:spring-cloud-aws-secrets-manager-config:${springCloudVersion}")

        runtimeOnly("io.netty:netty-resolver-dns-native-macos:${nettyResolverDnsNativeMacOsVersion}")

        annotationProcessor("org.projectlombok:lombok")
        annotationProcessor("org.springframework.boot:spring-boot-configuration-processor")

        testImplementation("org.springframework.boot:spring-boot-starter-test")
        testImplementation("io.projectreactor:reactor-test")
        testImplementation("org.testcontainers:testcontainers:${testContainersVersion}")
        testImplementation("org.testcontainers:junit-jupiter:${testContainersVersion}")

        testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    }
}
```

---

## 정리

### 핵심 포인트

1. **Configuration 선택**
   - `implementation`: 기본 선택, 내부 구현용
   - `api`: 공개 API에 타입 노출 시
   - `compileOnly`/`runtimeOnly`: 특정 단계만 필요 시

2. **버전 관리**
   - BOM으로 일관된 버전 관리
   - Version Catalogs로 중앙화

3. **충돌 해결**
   - `dependencyInsight`로 분석
   - `force()`, `exclude()`, `substitute()`로 해결

4. **프로젝트 의존성**
   - `project(":path")`로 참조
   - 모듈 간 역할에 따라 api/implementation 선택

### Part 2 완료

Part 2에서 Gradle의 핵심 개념을 학습했습니다:
- Project & Settings
- Build Scripts
- Tasks
- Plugins
- Dependency Management

---

## 연습 문제

1. `implementation`과 `api`의 차이점을 예시와 함께 설명하세요.

2. 다음 상황에서 적절한 Configuration을 선택하세요:
   - Lombok 사용
   - JDBC 드라이버
   - JUnit 테스트 프레임워크
   - 공개 API에서 반환하는 DTO 타입

3. 의존성 충돌을 확인하는 명령어와 해결 방법을 설명하세요.

4. BOM과 Version Catalogs의 차이점과 각각의 장점을 설명하세요.

---

## 참고 자료

- [Dependency Management Basics](https://docs.gradle.org/current/userguide/dependency_management_basics.html)
  - 공식 문서에서 의존성 흐름 다이어그램 확인 가능
- [Declaring Dependencies](https://docs.gradle.org/current/userguide/declaring_dependencies.html)
- [Understanding Library and Application Differences](https://docs.gradle.org/current/userguide/library_vs_application.html)
- [Version Catalogs](https://docs.gradle.org/current/userguide/platforms.html)
- [Troubleshooting Dependencies](https://docs.gradle.org/current/userguide/viewing_debugging_dependencies.html)

---

이전: [Chapter 09: Plugins](09-plugins.md) | 다음: [Part 3: Kotlin DSL](../part3-kotlin-dsl/11-kotlin-dsl-basics.md)
