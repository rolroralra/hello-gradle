# Chapter 16: Module Dependencies

> 모듈 간 의존성 관리

## 학습 목표

- 프로젝트 의존성을 선언하는 방법을 이해한다
- implementation과 api의 차이를 모듈 관점에서 파악한다
- 의존성 전이(Transitive)를 이해한다
- 순환 의존성을 방지하는 방법을 익힌다

## 사전 요구사항

- Chapter 15 완료
- 의존성 Configuration 이해

---

## 1. 프로젝트 의존성 선언

### 1.1 기본 문법

```kotlin
// build.gradle.kts
dependencies {
    // 프로젝트 의존성
    implementation(project(":core"))
    implementation(project(":shared:utils"))

    // api로 노출
    api(project(":domain"))
}
```

### 1.2 프로젝트 경로

```kotlin
// 절대 경로 (항상 루트 기준)
project(":app")                     // 루트의 app
project(":server:api")              // server 아래 api
project(":shared:models:v1")        // 3단계 깊이

// 의존성에서 사용
dependencies {
    implementation(project(":repository:settlement-r2dbc-repository"))
}
```

---

## 2. implementation vs api

### 2.1 모듈 관점의 차이

```kotlin
// java-library 플러그인 필요
plugins {
    `java-library`
}

dependencies {
    // implementation: 이 모듈 내부에서만 사용
    implementation(project(":internal-utils"))

    // api: 이 모듈을 사용하는 곳에서도 접근 가능
    api(project(":public-api"))
}
```

### 2.2 의존성 전파

```
┌─────────────────────────────────────────────────────────────────┐
│                   의존성 전파 예시                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Module A                                                      │
│   └── api: Module B                                            │
│   └── implementation: Module C                                  │
│                                                                 │
│   Module D (depends on A)                                       │
│   └── implementation: Module A                                 │
│       ├── Can access: Module B ✓ (A가 api로 선언)              │
│       └── Cannot access: Module C ✗ (A가 impl로 선언)          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 settlement 프로젝트 예시

```kotlin
// settlement-r2dbc-repository/build.gradle.kts
dependencies {
    // api: 사용하는 모듈에서 R2DBC 클래스 접근 필요
    api("org.springframework.boot:spring-boot-starter-data-r2dbc")

    // implementation: 내부 구현에만 필요
    implementation("org.mariadb:r2dbc-mariadb:1.1.4")
}

// settlement-api/build.gradle.kts
dependencies {
    implementation(project(":repository:settlement-r2dbc-repository"))
    // → R2DBC 클래스 사용 가능 (api로 선언됨)
    // → MariaDB 드라이버 직접 접근 불가 (implementation)
}
```

---

## 3. 의존성 그래프

### 3.1 settlement 의존성 구조

```
┌─────────────────────────────────────────────────────────────────┐
│                 settlement 의존성 그래프                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   settlement-api                                                │
│   ├── common                                                   │
│   ├── api-gateway                                              │
│   ├── settlement-r2dbc-repository ─┐                           │
│   │       └── (api) spring-data-r2dbc                         │
│   └── transfer-api-client                                      │
│                                                                 │
│   settlement-batch                                              │
│   ├── common                                                   │
│   ├── settlement-r2dbc-repository ─┐                           │
│   │       └── (api) spring-data-r2dbc                         │
│   └── fcm-client                                               │
│                                                                 │
│   공통 모듈:                                                    │
│   └── common (독립, 의존성 없음)                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 의존성 확인

```bash
# 특정 모듈의 의존성 트리
./gradlew :server:settlement-api:dependencies --configuration runtimeClasspath

# 프로젝트 의존성만 필터링
./gradlew :server:settlement-api:dependencies | grep "project :"
```

---

## 4. 순환 의존성 방지

### 4.1 순환 의존성이란?

```
A → B → C → A  (순환!)

Module A depends on B
Module B depends on C
Module C depends on A  ← 오류!
```

### 4.2 Gradle의 순환 감지

```bash
$ ./gradlew build

FAILURE: Build failed with an exception.

* What went wrong:
Circular dependency between the following tasks:
:a:compileJava
\--- :b:compileJava
     \--- :c:compileJava
          \--- :a:compileJava (*)
```

### 4.3 해결 방법

```
문제 상황:
A ──▶ B
▲     │
│     ▼
└──── C

해결 1: 공통 모듈 추출
A ──▶ Common ◀── B
              ◀── C

해결 2: 인터페이스 분리
A ──▶ B-API (인터페이스)
B ──▶ B-API
C ──▶ A, B-API
```

---

## 5. 의존성 구성 패턴

### 5.1 계층형 의존성

```kotlin
// 상위 계층 → 하위 계층 의존

// settlement-api (Presentation)
dependencies {
    implementation(project(":common"))  // Shared
    implementation(project(":repository:settlement-r2dbc-repository"))  // Data
}

// settlement-r2dbc-repository (Data)
dependencies {
    implementation(project(":common"))  // Shared만 의존
}

// common (Shared)
dependencies {
    // 다른 프로젝트 의존 없음
}
```

### 5.2 의존성 제약

```kotlin
dependencies {
    implementation(project(":core")) {
        // 특정 전이 의존성 제외
        exclude(group = "org.unwanted", module = "unwanted-lib")
    }
}
```

---

## 6. 테스트 의존성

### 6.1 테스트 픽스처 공유

```kotlin
// core/build.gradle.kts
plugins {
    `java-library`
    `java-test-fixtures`  // 테스트 픽스처 플러그인
}

// core/src/testFixtures/java/... 에 테스트 유틸 작성

// app/build.gradle.kts
dependencies {
    testImplementation(testFixtures(project(":core")))
}
```

### 6.2 통합 테스트 모듈

```kotlin
// integration-tests/build.gradle.kts
dependencies {
    testImplementation(project(":app"))
    testImplementation(project(":core"))
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}
```

---

## 7. 실습: settlement 의존성 분석

### 7.1 settlement-api 의존성

```kotlin
// subprojects/server/settlement-api/build.gradle.kts
dependencies {
    // 프로젝트 의존성
    implementation(project(":server:api-gateway"))
    implementation(project(":repository:settlement-r2dbc-repository"))
    implementation(project(":client:transfer-api-client"))
    implementation(project(":common"))

    // 외부 의존성
    implementation("org.springframework.boot:spring-boot-starter-webflux")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("org.springframework.boot:spring-boot-docker-compose")
    implementation("org.springdoc:springdoc-openapi-starter-webflux-ui:2.5.0")

    runtimeOnly("org.mariadb:r2dbc-mariadb:1.1.4")

    testImplementation("org.springframework.restdocs:spring-restdocs-restassured")
    testImplementation("io.rest-assured:rest-assured:5.4.0")
}
```

### 7.2 의존성 분석 명령어

```bash
# 전체 의존성
./gradlew :server:settlement-api:dependencies

# 런타임 의존성만
./gradlew :server:settlement-api:dependencies --configuration runtimeClasspath

# 특정 의존성 추적
./gradlew :server:settlement-api:dependencyInsight --dependency spring-core
```

---

## 정리

### 핵심 포인트

1. **프로젝트 의존성**
   - `project(":path")`로 선언
   - implementation vs api 선택 중요

2. **의존성 전파**
   - api: 소비자에게 노출
   - implementation: 내부만 사용

3. **순환 의존성 방지**
   - 공통 모듈 추출
   - 인터페이스 분리

---

## 연습 문제

1. implementation과 api의 차이를 모듈 의존성 관점에서 설명하세요.

2. 순환 의존성을 해결하는 두 가지 방법을 설명하세요.

3. settlement-r2dbc-repository가 spring-data-r2dbc를 api로 선언하는 이유는?

---

## 참고 자료

- [Declaring Dependencies](https://docs.gradle.org/current/userguide/declaring_dependencies.html)
- [Java Library Plugin](https://docs.gradle.org/current/userguide/java_library_plugin.html)
  - api vs implementation 다이어그램 확인 가능
- [Sharing Outputs Between Projects](https://docs.gradle.org/current/userguide/cross_project_publications.html)

---

이전: [Chapter 15: Project Structure](15-project-structure.md) | 다음: [Chapter 17: Convention Plugins](17-convention-plugins.md)
