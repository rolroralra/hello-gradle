# Chapter 18: Shared Build Logic

> 공유 빌드 로직 관리

## 학습 목표

- allprojects/subprojects의 활용법을 이해한다
- 공통 플러그인과 의존성 관리 방법을 익힌다
- Version Catalogs를 사용할 수 있다
- Composite Builds 개념을 이해한다

## 사전 요구사항

- Chapter 17 완료
- Convention Plugin 이해

---

## 1. allprojects와 subprojects

### 1.1 allprojects

`allprojects`는 루트 프로젝트를 **포함한** 모든 프로젝트에 설정을 적용합니다.

```kotlin
// build.gradle.kts (루트)
allprojects {
    group = "com.example"
    version = "1.0.0"

    repositories {
        mavenCentral()
    }
}
```

### 1.2 subprojects

`subprojects`는 루트 프로젝트를 **제외한** 서브 프로젝트에만 적용합니다.

```kotlin
// build.gradle.kts (루트)
subprojects {
    apply(plugin = "java")

    java {
        toolchain {
            languageVersion = JavaLanguageVersion.of(21)
        }
    }

    tasks.withType<Test> {
        useJUnitPlatform()
    }
}
```

### 1.3 비교

| 블록 | 적용 범위 | 사용 사례 |
|-----|----------|----------|
| `allprojects` | 루트 + 모든 서브 프로젝트 | repositories, group, version |
| `subprojects` | 서브 프로젝트만 | 플러그인 적용, 공통 의존성 |

---

## 2. settlement 프로젝트 분석

### 2.1 루트 build.gradle.kts

```kotlin
// build.gradle.kts
import org.springframework.boot.gradle.tasks.bundling.BootJar

plugins {
    java
    id("org.springframework.boot") version "3.3.0"
    id("io.spring.dependency-management") version "1.1.5"
}

// 전역 버전 변수
val apacheCommonsLang3Version = "3.14.0"

allprojects {
    group = "com.example"
    version = "0.0.1-SNAPSHOT"

    repositories {
        mavenCentral()
    }
}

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

    // 라이브러리 모듈 기본값
    tasks.named<BootJar>("bootJar") {
        enabled = false
    }

    tasks.named<Jar>("jar") {
        enabled = true
    }
}
```

### 2.2 핵심 패턴 분석

```kotlin
// 중간 그룹 프로젝트 제외
if (project.childProjects.isNotEmpty()) {
    return@subprojects
}
```

이 패턴은 `server`, `repository`, `client` 같은 그룹 디렉토리에는 설정을 적용하지 않고, 실제 리프 프로젝트에만 적용합니다.

```
settlement/
├── server/                    # childProjects.isNotEmpty() → 제외
│   ├── settlement-api/        # 적용
│   └── settlement-batch/      # 적용
└── repository/                # childProjects.isNotEmpty() → 제외
    └── settlement-r2dbc-repository/  # 적용
```

---

## 3. 공통 플러그인 적용

### 3.1 조건부 플러그인 적용

```kotlin
// build.gradle.kts (루트)
subprojects {
    // 리프 프로젝트만
    if (project.childProjects.isNotEmpty()) {
        return@subprojects
    }

    // 모든 리프 프로젝트에 java 적용
    apply(plugin = "java")

    // 특정 프로젝트에만 적용
    if (project.name.endsWith("-api") || project.name.endsWith("-batch")) {
        apply(plugin = "org.springframework.boot")
    }
}
```

### 3.2 프로젝트 이름 기반 분기

```kotlin
subprojects {
    if (project.childProjects.isNotEmpty()) return@subprojects

    when {
        project.path.startsWith(":server") -> {
            // 서버 모듈 공통 설정
            apply(plugin = "org.springframework.boot")
        }
        project.path.startsWith(":client") -> {
            // 클라이언트 모듈 공통 설정
            apply(plugin = "java-library")
        }
        project.path.startsWith(":repository") -> {
            // 리포지토리 모듈 공통 설정
            apply(plugin = "java-library")
        }
    }
}
```

---

## 4. 공통 의존성 관리

### 4.1 루트에서 버전 정의

```kotlin
// build.gradle.kts (루트)
val lombokVersion = "1.18.32"
val commonsLang3Version = "3.14.0"
val testcontainersVersion = "1.19.8"

subprojects {
    if (project.childProjects.isNotEmpty()) return@subprojects

    apply(plugin = "java")

    dependencies {
        // 모든 프로젝트 공통
        "compileOnly"("org.projectlombok:lombok:$lombokVersion")
        "annotationProcessor"("org.projectlombok:lombok:$lombokVersion")
        "implementation"("org.apache.commons:commons-lang3:$commonsLang3Version")

        // 테스트 공통
        "testImplementation"("org.springframework.boot:spring-boot-starter-test")
        "testImplementation"("org.testcontainers:junit-jupiter:$testcontainersVersion")
    }
}
```

### 4.2 조건부 의존성

```kotlin
subprojects {
    if (project.childProjects.isNotEmpty()) return@subprojects

    apply(plugin = "java")

    dependencies {
        // 공통 의존성
        "compileOnly"("org.projectlombok:lombok")
        "annotationProcessor"("org.projectlombok:lombok")

        // 서버 모듈만
        if (project.path.startsWith(":server")) {
            "implementation"("org.springframework.boot:spring-boot-starter-actuator")
        }

        // 리포지토리 모듈만
        if (project.path.startsWith(":repository")) {
            "implementation"("org.springframework.boot:spring-boot-starter-data-r2dbc")
        }
    }
}
```

---

## 5. Version Catalogs

### 5.1 Version Catalogs란?

**Version Catalogs**는 Gradle 7.0+에서 도입된 의존성 버전 중앙 관리 기능입니다.

### 5.2 설정 파일

```toml
# gradle/libs.versions.toml
[versions]
spring-boot = "3.3.0"
lombok = "1.18.32"
commons-lang3 = "3.14.0"
testcontainers = "1.19.8"

[libraries]
spring-boot-starter-web = { module = "org.springframework.boot:spring-boot-starter-web", version.ref = "spring-boot" }
spring-boot-starter-webflux = { module = "org.springframework.boot:spring-boot-starter-webflux", version.ref = "spring-boot" }
spring-boot-starter-data-r2dbc = { module = "org.springframework.boot:spring-boot-starter-data-r2dbc", version.ref = "spring-boot" }
spring-boot-starter-test = { module = "org.springframework.boot:spring-boot-starter-test", version.ref = "spring-boot" }

lombok = { module = "org.projectlombok:lombok", version.ref = "lombok" }
commons-lang3 = { module = "org.apache.commons:commons-lang3", version.ref = "commons-lang3" }

testcontainers-junit = { module = "org.testcontainers:junit-jupiter", version.ref = "testcontainers" }
testcontainers-mariadb = { module = "org.testcontainers:mariadb", version.ref = "testcontainers" }

[bundles]
spring-web = ["spring-boot-starter-web", "spring-boot-starter-webflux"]
testing = ["spring-boot-starter-test", "testcontainers-junit"]

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }
spring-dependency-management = { id = "io.spring.dependency-management", version = "1.1.5" }
```

### 5.3 사용 방법

```kotlin
// build.gradle.kts
plugins {
    alias(libs.plugins.spring.boot)
    alias(libs.plugins.spring.dependency.management)
}

dependencies {
    // 개별 라이브러리
    implementation(libs.spring.boot.starter.webflux)
    implementation(libs.commons.lang3)

    compileOnly(libs.lombok)
    annotationProcessor(libs.lombok)

    // 번들 (여러 라이브러리 묶음)
    testImplementation(libs.bundles.testing)
}
```

### 5.4 Version Catalogs 활성화

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    versionCatalogs {
        create("libs") {
            from(files("gradle/libs.versions.toml"))
        }
    }
}
```

### 5.5 장점

| 장점 | 설명 |
|-----|------|
| 중앙 집중 관리 | 모든 버전을 한 곳에서 관리 |
| 타입 안전성 | IDE 자동완성 지원 |
| 번들 지원 | 관련 의존성 그룹화 |
| 공유 용이 | 여러 프로젝트 간 공유 |

---

## 6. gradle.properties 활용

### 6.1 프로젝트 속성

```properties
# gradle.properties
# 버전 정보
springBootVersion=3.3.0
lombokVersion=1.18.32

# 빌드 설정
org.gradle.jvmargs=-Xmx2g -XX:+UseParallelGC
org.gradle.parallel=true
org.gradle.caching=true

# 프로젝트 설정
projectGroup=com.example
projectVersion=1.0.0
```

### 6.2 build.gradle.kts에서 사용

```kotlin
// build.gradle.kts
val springBootVersion: String by project
val lombokVersion: String by project

plugins {
    id("org.springframework.boot") version springBootVersion
}

allprojects {
    group = project.property("projectGroup") as String
    version = project.property("projectVersion") as String
}

dependencies {
    compileOnly("org.projectlombok:lombok:$lombokVersion")
}
```

---

## 7. Composite Builds

### 7.1 Composite Builds란?

**Composite Builds**는 여러 독립적인 Gradle 빌드를 하나로 조합하는 기능입니다.

### 7.2 사용 사례

```
my-application/
├── settings.gradle.kts
├── build.gradle.kts
└── app/

my-library/                   # 별도의 Gradle 프로젝트
├── settings.gradle.kts
├── build.gradle.kts
└── lib/

my-plugins/                   # Convention Plugin 전용 프로젝트
├── settings.gradle.kts
├── build.gradle.kts
└── src/
```

### 7.3 설정

```kotlin
// my-application/settings.gradle.kts
rootProject.name = "my-application"

// 다른 빌드 포함
includeBuild("../my-library")
includeBuild("../my-plugins")

include("app")
```

### 7.4 의존성 대체

```kotlin
// my-application/app/build.gradle.kts
dependencies {
    // Maven 아티팩트 대신 로컬 프로젝트 사용
    implementation("com.example:my-library:1.0.0")
    // → Gradle이 자동으로 includeBuild된 프로젝트로 대체
}
```

### 7.5 장점

| 장점 | 설명 |
|-----|------|
| 독립성 유지 | 각 빌드가 독립적 |
| 로컬 개발 | publishToMavenLocal 없이 개발 |
| 플러그인 분리 | 플러그인을 별도 프로젝트로 관리 |

---

## 8. 방식 비교

### 8.1 공유 빌드 로직 방식들

```
┌─────────────────────────────────────────────────────────────────┐
│                    공유 빌드 로직 방식                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. allprojects/subprojects                                   │
│      └─ 간단한 설정 공유                                        │
│      └─ 작은 프로젝트에 적합                                    │
│                                                                 │
│   2. buildSrc + Convention Plugins                             │
│      └─ 컴파일되는 빌드 로직                                    │
│      └─ 재사용 가능한 플러그인                                  │
│      └─ 중간 규모 프로젝트                                      │
│                                                                 │
│   3. Version Catalogs                                          │
│      └─ 의존성 버전 중앙 관리                                   │
│      └─ 타입 안전한 의존성 선언                                 │
│                                                                 │
│   4. Composite Builds                                          │
│      └─ 독립적인 빌드 조합                                      │
│      └─ 대규모 조직/프로젝트                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 선택 가이드

| 상황 | 추천 방식 |
|-----|----------|
| 간단한 멀티 모듈 | allprojects/subprojects |
| 중간 규모 프로젝트 | buildSrc + Convention Plugins |
| 버전 관리 중심 | Version Catalogs |
| 여러 팀/독립 프로젝트 | Composite Builds |
| 복합 사용 | buildSrc + Version Catalogs |

---

## 9. 실습: settlement에 Version Catalogs 적용

### 9.1 libs.versions.toml 생성

```toml
# gradle/libs.versions.toml
[versions]
spring-boot = "3.3.0"
spring-dependency-management = "1.1.5"
lombok = "1.18.32"
commons-lang3 = "3.14.0"
mariadb-r2dbc = "1.1.4"
springdoc = "2.5.0"

[libraries]
spring-boot-starter-webflux = { module = "org.springframework.boot:spring-boot-starter-webflux" }
spring-boot-starter-data-r2dbc = { module = "org.springframework.boot:spring-boot-starter-data-r2dbc" }
spring-boot-starter-validation = { module = "org.springframework.boot:spring-boot-starter-validation" }
spring-boot-starter-actuator = { module = "org.springframework.boot:spring-boot-starter-actuator" }
spring-boot-starter-test = { module = "org.springframework.boot:spring-boot-starter-test" }

lombok = { module = "org.projectlombok:lombok", version.ref = "lombok" }
commons-lang3 = { module = "org.apache.commons:commons-lang3", version.ref = "commons-lang3" }
mariadb-r2dbc = { module = "org.mariadb:r2dbc-mariadb", version.ref = "mariadb-r2dbc" }
springdoc-webflux = { module = "org.springdoc:springdoc-openapi-starter-webflux-ui", version.ref = "springdoc" }

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }
spring-dependency-management = { id = "io.spring.dependency-management", version.ref = "spring-dependency-management" }
```

### 9.2 build.gradle.kts 수정

```kotlin
// build.gradle.kts (루트)
plugins {
    java
    alias(libs.plugins.spring.boot) apply false
    alias(libs.plugins.spring.dependency.management) apply false
}

subprojects {
    if (project.childProjects.isNotEmpty()) return@subprojects

    apply(plugin = "java")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")

    dependencies {
        "compileOnly"(libs.lombok)
        "annotationProcessor"(libs.lombok)
        "implementation"(libs.commons.lang3)
        "testImplementation"(libs.spring.boot.starter.test)
    }
}
```

### 9.3 서브 프로젝트에서 사용

```kotlin
// subprojects/server/settlement-api/build.gradle.kts
dependencies {
    implementation(libs.spring.boot.starter.webflux)
    implementation(libs.spring.boot.starter.validation)
    implementation(libs.spring.boot.starter.actuator)
    implementation(libs.springdoc.webflux)

    runtimeOnly(libs.mariadb.r2dbc)
}
```

---

## 정리

### 핵심 포인트

1. **allprojects vs subprojects**
   - allprojects: 루트 포함 전체
   - subprojects: 서브 프로젝트만

2. **Version Catalogs**
   - TOML 파일로 버전 중앙 관리
   - 타입 안전한 의존성 선언

3. **Composite Builds**
   - 독립 빌드 조합
   - 대규모 프로젝트에 적합

4. **선택 기준**
   - 프로젝트 규모와 팀 구성에 따라 선택

### Part 4 완료

Part 4에서 멀티 모듈 프로젝트를 학습했습니다:
- 멀티 모듈의 필요성과 설계 원칙
- 프로젝트 구조와 settings.gradle.kts
- 모듈 간 의존성 관리
- Convention Plugins
- 공유 빌드 로직

---

## 연습 문제

1. allprojects와 subprojects의 차이를 설명하세요.

2. Version Catalogs를 사용하는 장점 3가지를 설명하세요.

3. settlement 프로젝트에서 `if (project.childProjects.isNotEmpty()) return@subprojects`의 역할은?

---

## 참고 자료

- [Sharing Build Logic](https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html)
- [Version Catalogs](https://docs.gradle.org/current/userguide/platforms.html)
- [Composite Builds](https://docs.gradle.org/current/userguide/composite_builds.html)

---

이전: [Chapter 17: Convention Plugins](17-convention-plugins.md) | 다음: [Part 5: Advanced](../part5-advanced/19-custom-tasks.md)
