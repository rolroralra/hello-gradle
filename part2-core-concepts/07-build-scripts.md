# Chapter 07: Build Scripts

> build.gradle.kts 심층 이해

## 학습 목표

- build.gradle.kts의 구조와 각 블록의 역할을 이해한다
- plugins, repositories, dependencies 블록을 올바르게 사용한다
- allprojects와 subprojects의 차이를 구분한다
- configurations를 이해하고 활용한다

## 사전 요구사항

- Chapter 06 완료
- Project 객체에 대한 기본 이해

---

## 1. 빌드 스크립트 구조

### 1.1 기본 구조

```kotlin
// build.gradle.kts 기본 구조

// 1. 플러그인 선언
plugins {
    java
    id("org.springframework.boot") version "3.2.5"
}

// 2. 프로젝트 속성
group = "com.example"
version = "1.0.0"

// 3. 저장소 선언
repositories {
    mavenCentral()
}

// 4. 의존성 선언
dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
    testImplementation("org.junit.jupiter:junit-jupiter")
}

// 5. Task 구성
tasks.test {
    useJUnitPlatform()
}
```

### 1.2 블록 실행 순서

```
┌─────────────────────────────────────────────────────────────────┐
│                   빌드 스크립트 실행 순서                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. plugins { }        플러그인 적용                           │
│         ↓                                                       │
│   2. 프로젝트 속성       group, version 등                      │
│         ↓                                                       │
│   3. repositories { }   저장소 설정                             │
│         ↓                                                       │
│   4. dependencies { }   의존성 선언                             │
│         ↓                                                       │
│   5. tasks { }          Task 구성                               │
│         ↓                                                       │
│   6. 기타 구성 블록     configurations, sourceSets 등           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. plugins 블록

### 2.1 플러그인 적용 방법

```kotlin
plugins {
    // Core 플러그인 (Gradle 내장)
    java
    application
    `java-library`

    // Community 플러그인 (버전 필수)
    id("org.springframework.boot") version "3.2.5"
    id("io.spring.dependency-management") version "1.1.4"

    // Kotlin 플러그인
    kotlin("jvm") version "1.9.23"
    kotlin("plugin.spring") version "1.9.23"
}
```

### 2.2 apply false 패턴

루트 프로젝트에서 선언만 하고, 서브 프로젝트에서 적용:

```kotlin
// 루트 build.gradle.kts
plugins {
    id("org.springframework.boot") version "3.2.5" apply false
}

// 서브 프로젝트 build.gradle.kts
plugins {
    id("org.springframework.boot")  // 버전 생략 가능
}
```

### 2.3 pluginManagement (settings.gradle.kts)

```kotlin
// settings.gradle.kts
pluginManagement {
    val springBootVersion: String by settings

    plugins {
        id("org.springframework.boot") version springBootVersion
    }

    resolutionStrategy {
        eachPlugin {
            when (requested.id.id) {
                "org.springframework.boot" -> useVersion(springBootVersion)
            }
        }
    }

    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

---

## 3. repositories 블록

### 3.1 저장소 유형

```kotlin
repositories {
    // Maven Central (가장 일반적)
    mavenCentral()

    // Google Maven (Android)
    google()

    // Gradle Plugin Portal
    gradlePluginPortal()

    // 로컬 Maven 저장소
    mavenLocal()

    // 커스텀 Maven 저장소
    maven {
        url = uri("https://repo.company.com/maven")
        credentials {
            username = "user"
            password = "password"
        }
    }

    // Ivy 저장소
    ivy {
        url = uri("https://repo.company.com/ivy")
    }

    // 로컬 디렉토리
    flatDir {
        dirs("libs")
    }
}
```

### 3.2 저장소 검색 순서

```kotlin
repositories {
    // 선언 순서대로 검색
    mavenLocal()      // 1순위: 로컬
    mavenCentral()    // 2순위: Maven Central
    google()          // 3순위: Google
}
```

### 3.3 저장소 필터링

```kotlin
repositories {
    mavenCentral {
        content {
            // 특정 그룹만 허용
            includeGroup("org.springframework")
            includeGroupByRegex("com\\.example.*")

            // 특정 그룹 제외
            excludeGroup("com.banned")
        }
    }
}
```

---

## 4. dependencies 블록

### 4.1 의존성 Configuration

```kotlin
dependencies {
    // 컴파일 + 런타임에 필요
    implementation("org.springframework.boot:spring-boot-starter")

    // 컴파일에만 필요 (런타임에 제외)
    compileOnly("org.projectlombok:lombok")

    // 런타임에만 필요 (컴파일에 제외)
    runtimeOnly("org.mariadb.jdbc:mariadb-java-client")

    // 컴파일 + 런타임 + 의존하는 모듈에도 노출
    api("org.springframework.boot:spring-boot-starter-data-r2dbc")

    // 어노테이션 프로세서
    annotationProcessor("org.projectlombok:lombok")

    // 테스트 컴파일 + 런타임
    testImplementation("org.junit.jupiter:junit-jupiter")

    // 테스트 런타임에만
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
```

### 4.2 Configuration 관계도

```
┌─────────────────────────────────────────────────────────────────┐
│                   Dependency Configurations                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Main Source Set:                                              │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │  compileOnly ──┐                                         │ │
│   │                ├──► compileClasspath                     │ │
│   │  implementation┘         │                               │ │
│   │       │                  │                               │ │
│   │       │                  ▼                               │ │
│   │       └────────────► runtimeClasspath ◄── runtimeOnly    │ │
│   │                                                          │ │
│   │  api ──────────────► (exposed to consumers)              │ │
│   └──────────────────────────────────────────────────────────┘ │
│                                                                 │
│   Test Source Set:                                              │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │  testCompileOnly ──┐                                     │ │
│   │                    ├──► testCompileClasspath             │ │
│   │  testImplementation┘         │                           │ │
│   │       │                      │                           │ │
│   │       └────────────► testRuntimeClasspath ◄─ testRuntime │ │
│   └──────────────────────────────────────────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 의존성 표기법

```kotlin
dependencies {
    // GAV 표기법 (Group:Artifact:Version)
    implementation("org.springframework.boot:spring-boot-starter:3.2.5")

    // 버전 생략 (BOM 사용 시)
    implementation("org.springframework.boot:spring-boot-starter")

    // 프로젝트 의존성
    implementation(project(":common"))
    implementation(project(":repository:settlement-r2dbc-repository"))

    // 파일 의존성
    implementation(files("libs/custom.jar"))
    implementation(fileTree("libs") { include("*.jar") })

    // 플랫폼 (BOM)
    implementation(platform("org.springframework.boot:spring-boot-dependencies:3.2.5"))
}
```

### 4.4 의존성 제외

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter") {
        // 특정 의존성 제외
        exclude(group = "org.springframework.boot", module = "spring-boot-starter-logging")
    }

    // 전역 제외
    configurations.all {
        exclude(group = "commons-logging", module = "commons-logging")
    }
}
```

---

## 5. allprojects vs subprojects

### 5.1 차이점

| 블록 | 적용 범위 | 사용 시기 |
|-----|---------|---------|
| `allprojects` | 루트 + 모든 서브 프로젝트 | 모든 프로젝트에 공통 설정 |
| `subprojects` | 서브 프로젝트만 | 루트 제외한 공통 설정 |

### 5.2 사용 예시

```kotlin
// build.gradle.kts (루트)

// 모든 프로젝트에 적용 (루트 포함)
allprojects {
    group = "com.kakaopay.settlement"
    version = "0.0.1-SNAPSHOT"

    repositories {
        mavenCentral()
    }
}

// 서브 프로젝트에만 적용 (루트 제외)
subprojects {
    apply(plugin = "java")

    dependencies {
        testImplementation("org.junit.jupiter:junit-jupiter")
    }

    tasks.test {
        useJUnitPlatform()
    }
}
```

### 5.3 settlement 프로젝트 패턴

```kotlin
// build.gradle.kts (루트)

subprojects {
    // 계층 프로젝트(parent)는 건너뜀
    // server, repository, client 같은 폴더 프로젝트
    if (project.childProjects.isNotEmpty()) {
        return@subprojects
    }

    // 실제 코드가 있는 leaf 프로젝트에만 적용
    apply(plugin = "java")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")

    dependencies {
        compileOnly("org.projectlombok:lombok")
        annotationProcessor("org.projectlombok:lombok")
        testImplementation("org.springframework.boot:spring-boot-starter-test")
    }
}
```

---

## 6. configurations 블록

### 6.1 Configuration 커스터마이징

```kotlin
configurations {
    // compileOnly가 annotationProcessor를 확장
    compileOnly {
        extendsFrom(configurations.annotationProcessor.get())
    }

    // 새로운 Configuration 생성
    create("customConfig") {
        isCanBeResolved = true
        isCanBeConsumed = false
    }
}
```

### 6.2 Configuration 속성

```kotlin
configurations {
    create("myConfig") {
        // 의존성 해결 가능 여부
        isCanBeResolved = true

        // 다른 프로젝트에서 사용 가능 여부
        isCanBeConsumed = false

        // 전이 의존성 포함 여부
        isTransitive = true

        // 설명
        description = "Custom configuration"
    }
}
```

---

## 7. 실습: settlement 빌드 스크립트 분석

### 7.1 루트 빌드 스크립트

```kotlin
// build.gradle.kts (루트)

import org.springframework.boot.gradle.tasks.bundling.BootBuildImage
import org.springframework.boot.gradle.tasks.bundling.BootJar

// 외부 속성 참조
val javaVersion = JavaVersion.VERSION_21
val springBootVersion: String by project
val springCloudVersion: String by project
val testContainersVersion: String by project
val apacheCommonsLang3Version: String by project
val guavaVersion: String by project
val nettyResolverDnsNativeMacOsVersion = "4.1.109.Final:osx-aarch_64"

// 플러그인 선언
plugins {
    java
    id("org.jetbrains.kotlin.jvm") version "1.9.23"
    id("io.spring.dependency-management")
    id("org.springframework.boot")
}

// 모든 프로젝트 공통 설정
allprojects {
    group = "com.kakaopay.settlement"
    version = "0.0.1-SNAPSHOT"

    repositories {
        mavenCentral()
    }
}

// 서브 프로젝트 설정
subprojects {
    val testContainersVersion: String by project

    // parent 프로젝트 건너뜀
    if (project.childProjects.isNotEmpty()) {
        return@subprojects
    }

    // 플러그인 적용
    apply(plugin = "java")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")
    apply(plugin = "org.jetbrains.kotlin.jvm")

    // Configuration 설정
    configurations {
        compileOnly {
            extendsFrom(configurations.annotationProcessor.get())
        }
    }

    // 공통 의존성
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
        testRuntimeOnly("io.netty:netty-resolver-dns-native-macos:${nettyResolverDnsNativeMacOsVersion}")
    }

    // Task 설정
    tasks.withType<JavaCompile> {
        options.compilerArgs.add("-parameters")
    }

    tasks.withType(Test::class) {
        useJUnitPlatform()
        jvmArgs = listOf("-XX:+EnableDynamicAgentLoading")
    }

    tasks.named<BootBuildImage>("bootBuildImage") {
        dependsOn(tasks.withType<BootJar>())
    }

    tasks.bootJar {
        enabled = false
    }
}

// 루트 프로젝트 bootJar 비활성화
tasks.bootJar {
    enabled = false
}
```

### 7.2 서브 프로젝트 빌드 스크립트

```kotlin
// subprojects/server/settlement-api/build.gradle.kts

dependencies {
    // 프로젝트 의존성
    implementation(project(":server:api-gateway"))
    implementation(project(":repository:settlement-r2dbc-repository"))
    implementation(project(":client:transfer-api-client"))
    implementation(project(":common"))

    // Spring Boot 의존성
    implementation("org.springframework.boot:spring-boot-starter-webflux")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("org.springframework.boot:spring-boot-docker-compose")

    // API 문서
    implementation("org.springdoc:springdoc-openapi-starter-webflux-ui:2.5.0")

    // 데이터베이스
    runtimeOnly("org.mariadb:r2dbc-mariadb:1.1.4")

    // 테스트
    testImplementation("org.springframework.restdocs:spring-restdocs-restassured")
    testImplementation("io.rest-assured:rest-assured:5.4.0")
}

// bootJar 활성화 (실행 가능한 애플리케이션)
tasks.bootJar {
    enabled = true
}

// Docker 이미지 빌드 설정
tasks.named<org.springframework.boot.gradle.tasks.bundling.BootBuildImage>("bootBuildImage") {
    imageName = "com.kakaopay.settlement/settlement-api"
}
```

---

## 정리

### 핵심 포인트

1. **빌드 스크립트 구조**
   - plugins → repositories → dependencies → tasks

2. **의존성 Configuration**
   - implementation: 내부용
   - api: 외부 노출
   - compileOnly: 컴파일만
   - runtimeOnly: 런타임만

3. **멀티 프로젝트**
   - allprojects: 루트 포함
   - subprojects: 루트 제외
   - childProjects 체크로 parent 건너뛰기

### 다음 단계

다음 챕터에서는 Task에 대해 심층적으로 학습합니다.

---

## 연습 문제

1. `implementation`과 `api` Configuration의 차이점을 설명하세요.

2. `allprojects`와 `subprojects` 블록의 차이점은?

3. settlement 프로젝트에서 `tasks.bootJar { enabled = false }`를 설정하는 이유는?

4. 다음 의존성 선언에서 제외(exclude)가 필요한 상황을 설명하세요.

---

## 참고 자료

- [Build Script Basics](https://docs.gradle.org/current/userguide/tutorial_using_tasks.html)
- [Dependency Management](https://docs.gradle.org/current/userguide/dependency_management.html)
- [Java Plugin](https://docs.gradle.org/current/userguide/java_plugin.html)

---

이전: [Chapter 06: Project & Settings](06-project-and-settings.md) | 다음: [Chapter 08: Tasks](08-tasks.md)
