# Chapter 06: Project & Settings

> Project 객체와 settings.gradle.kts 이해하기

## 학습 목표

- Project 클래스의 역할과 주요 속성을 이해한다
- settings.gradle.kts의 구조와 기능을 파악한다
- 프로젝트 속성을 정의하고 사용할 수 있다
- 멀티 프로젝트에서 rootProject와 subprojects를 구분한다

## 사전 요구사항

- Part 1 완료
- Gradle 빌드 라이프사이클 이해

---

## 1. Project 객체

### 1.1 Project란?

`Project`는 Gradle에서 가장 핵심적인 객체로, 빌드 스크립트에서 직접 접근할 수 있는 모든 것의 진입점입니다.

```kotlin
// build.gradle.kts에서 암시적으로 Project 객체 사용
// 아래 두 코드는 동일
group = "com.example"
project.group = "com.example"
```

### 1.2 Project 계층 구조

```
┌─────────────────────────────────────────────────────────────────┐
│                     Project 계층 구조                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   settlement (Root Project)                                     │
│       │                                                         │
│       ├── server (Parent Project)                              │
│       │     ├── settlement-api (Leaf Project)                  │
│       │     ├── api-gateway (Leaf Project)                     │
│       │     └── settlement-batch (Leaf Project)                │
│       │                                                         │
│       ├── repository (Parent Project)                          │
│       │     └── settlement-r2dbc-repository (Leaf Project)     │
│       │                                                         │
│       ├── client (Parent Project)                              │
│       │     ├── transfer-api-client (Leaf Project)             │
│       │     └── fcm-client (Leaf Project)                      │
│       │                                                         │
│       └── common (Leaf Project)                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 주요 속성

| 속성 | 타입 | 설명 | 예시 |
|-----|------|------|------|
| `name` | String | 프로젝트 이름 | "settlement-api" |
| `group` | Object | 그룹 ID | "com.kakaopay.settlement" |
| `version` | Object | 버전 | "0.0.1-SNAPSHOT" |
| `description` | String | 설명 | "Settlement API Server" |
| `projectDir` | File | 프로젝트 디렉토리 | /path/to/project |
| `buildDir` | File | 빌드 디렉토리 | /path/to/project/build |

### 1.4 속성 설정

```kotlin
// build.gradle.kts

// 기본 속성 설정
group = "com.kakaopay.settlement"
version = "0.0.1-SNAPSHOT"
description = "Settlement API Server"

// 속성 확인
println("Project: ${project.name}")
println("Group: ${project.group}")
println("Version: ${project.version}")
println("Dir: ${project.projectDir}")
```

---

## 2. Project 탐색

### 2.1 프로젝트 참조

```kotlin
// build.gradle.kts

// 루트 프로젝트
val root = rootProject
println("Root: ${root.name}")

// 부모 프로젝트
val parent = project.parent
println("Parent: ${parent?.name}")

// 자식 프로젝트들
val children = project.childProjects
children.forEach { (name, proj) ->
    println("Child: $name")
}

// 특정 프로젝트 참조
val api = project(":server:settlement-api")
println("API Project: ${api.name}")
```

### 2.2 findProject vs project

```kotlin
// project(): 없으면 예외 발생
val api = project(":server:settlement-api")

// findProject(): 없으면 null 반환
val maybe = findProject(":nonexistent")
if (maybe != null) {
    println("Found: ${maybe.name}")
}
```

### 2.3 allprojects와 subprojects

```kotlin
// 모든 프로젝트 (루트 포함)
allprojects {
    println("All: ${project.name}")
}

// 서브 프로젝트만 (루트 제외)
subprojects {
    println("Sub: ${project.name}")
}
```

---

## 3. settings.gradle.kts

### 3.1 역할

`settings.gradle.kts`는 Initialization 단계에서 실행되며 다음을 정의합니다:
- 루트 프로젝트 이름
- 포함할 서브 프로젝트
- 플러그인 관리 설정
- 의존성 해결 관리

### 3.2 기본 구조

```kotlin
// settings.gradle.kts

// 1. 플러그인 관리
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}

// 2. 루트 프로젝트 이름
rootProject.name = "settlement"

// 3. 서브 프로젝트 포함
include("common")
include("server:settlement-api")
include("server:api-gateway")
```

### 3.3 settlement 프로젝트 분석

```kotlin
// settings.gradle.kts

rootProject.name = "settlement"

// 서브 프로젝트 포함
include(
    "server:settlement-api",
    "server:api-gateway",
    "server:settlement-batch",
    "repository:settlement-r2dbc-repository",
    "common",
    "client:transfer-api-client",
    "client:fcm-client"
)

// 플러그인 버전 관리
pluginManagement {
    val dockerVersion: String by settings
    val springBootVersion: String by settings
    val springDependencyManagementVersion: String by settings

    resolutionStrategy {
        eachPlugin {
            when (requested.id.id) {
                "com.palantir.docker" -> useVersion(dockerVersion)
                "io.spring.dependency-management" -> useVersion(springDependencyManagementVersion)
                "org.springframework.boot" -> useVersion(springBootVersion)
            }
        }
    }

    repositories {
        mavenLocal()
        gradlePluginPortal()
    }
}

// 커스텀 프로젝트 디렉토리 설정
makeProjectDir(rootProject, "subprojects")

fun makeProjectDir(project: ProjectDescriptor, group: String) {
    project.children.forEach {
        println("$group -> ${it.name}")
        it.projectDir = file("$group/${it.name}")
        makeProjectDir(it, "$group/${it.name}")
    }
}
```

---

## 4. 프로젝트 속성 (Properties)

### 4.1 속성 정의 방법

```
┌─────────────────────────────────────────────────────────────────┐
│                     속성 정의 우선순위                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. 명령줄 인자       ./gradlew build -Pkey=value              │
│         ↓                                                       │
│   2. 시스템 속성       ./gradlew build -Dorg.gradle.key=value   │
│         ↓                                                       │
│   3. gradle.properties (프로젝트)                               │
│         ↓                                                       │
│   4. gradle.properties (GRADLE_USER_HOME)                       │
│         ↓                                                       │
│   5. 환경 변수         ORG_GRADLE_PROJECT_key=value             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 gradle.properties

```properties
# gradle.properties

# 버전 속성
springBootVersion=3.2.5
springCloudVersion=2.4.4
testContainersVersion=1.19.8

# 빌드 속성
apacheCommonsLang3Version=3.12.0
guavaVersion=33.2.0-jre

# Gradle 설정
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
```

### 4.3 속성 사용

```kotlin
// build.gradle.kts

// 방법 1: by project (권장)
val springBootVersion: String by project
val testContainersVersion: String by project

// 방법 2: property() 함수
val version = project.property("springBootVersion") as String

// 방법 3: findProperty() - null 안전
val optional = project.findProperty("nonexistent") as String? ?: "default"

// 방법 4: extra properties
extra["customKey"] = "customValue"
val custom: String by extra

dependencies {
    implementation("org.springframework.boot:spring-boot-starter:$springBootVersion")
    testImplementation("org.testcontainers:testcontainers:$testContainersVersion")
}
```

### 4.4 속성 확인

```bash
# 모든 속성 출력
./gradlew properties

# 특정 속성 출력
./gradlew properties -q | grep version
```

---

## 5. Extra Properties

### 5.1 extra 속성 정의

```kotlin
// build.gradle.kts

// extra 속성 설정
extra["junitVersion"] = "5.10.0"
extra["kotlinVersion"] = "1.9.23"

// extra 속성 사용
val junitVersion: String by extra
val kotlinVersion: String by extra

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:$junitVersion")
}
```

### 5.2 프로젝트 간 공유

```kotlin
// 루트 build.gradle.kts
extra["sharedVersion"] = "1.0.0"

// 서브 프로젝트 build.gradle.kts
val sharedVersion: String by rootProject.extra
```

---

## 6. Project API 활용

### 6.1 파일 작업

```kotlin
// 파일 참조
val configFile = file("config/app.properties")
val buildDir = layout.buildDirectory

// 파일 컬렉션
val sourceFiles = fileTree("src/main/java") {
    include("**/*.java")
}

// 디렉토리 생성
mkdir("$buildDir/generated")
```

### 6.2 Task 접근

```kotlin
// Task 등록
tasks.register("myTask") {
    doLast { println("Hello") }
}

// 기존 Task 구성
tasks.named("build") {
    dependsOn("myTask")
}

// Task 타입으로 접근
tasks.withType<JavaCompile> {
    options.encoding = "UTF-8"
}
```

### 6.3 의존성 구성

```kotlin
// 의존성 선언
dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
    testImplementation("org.junit.jupiter:junit-jupiter")
}

// 프로젝트 의존성
dependencies {
    implementation(project(":common"))
}
```

---

## 7. 실습: settlement 프로젝트 분석

### 7.1 루트 build.gradle.kts 분석

```kotlin
// build.gradle.kts (루트)

val javaVersion = JavaVersion.VERSION_21
val springBootVersion: String by project
val springCloudVersion: String by project
val log4jVersion: String by project
val testContainersVersion: String by project
val apacheCommonsLang3Version: String by project
val guavaVersion: String by project

plugins {
    java
    id("org.jetbrains.kotlin.jvm") version "1.9.23"
    id("io.spring.dependency-management")
    id("org.springframework.boot")
}

// 모든 프로젝트에 적용
allprojects {
    group = "com.kakaopay.settlement"
    version = "0.0.1-SNAPSHOT"

    repositories {
        mavenCentral()
    }
}

// 서브 프로젝트에만 적용
subprojects {
    // 계층 프로젝트(parent)는 건너뜀
    if (project.childProjects.isNotEmpty()) {
        return@subprojects
    }

    apply(plugin = "java")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")
    apply(plugin = "org.jetbrains.kotlin.jvm")

    // 공통 의존성
    dependencies {
        compileOnly("org.projectlombok:lombok")
        implementation("org.apache.commons:commons-lang3:${apacheCommonsLang3Version}")
        // ...
    }
}
```

### 7.2 프로젝트 구조 확인

```bash
# 프로젝트 목록 확인
./gradlew projects

# 출력
Root project 'settlement'
+--- Project ':client'
|    +--- Project ':client:fcm-client'
|    \--- Project ':client:transfer-api-client'
+--- Project ':common'
+--- Project ':repository'
|    \--- Project ':repository:settlement-r2dbc-repository'
\--- Project ':server'
     +--- Project ':server:api-gateway'
     +--- Project ':server:settlement-api'
     \--- Project ':server:settlement-batch'
```

---

## 정리

### 핵심 포인트

1. **Project 객체**
   - 빌드 스크립트의 핵심 진입점
   - name, group, version 등 기본 속성
   - 계층 구조로 구성

2. **settings.gradle.kts**
   - 프로젝트 구조 정의
   - 플러그인 관리 설정
   - Initialization 단계에서 실행

3. **속성 관리**
   - gradle.properties로 외부화
   - extra properties로 확장
   - 프로젝트 간 공유 가능

### 다음 단계

다음 챕터에서는 build.gradle.kts를 심층적으로 분석합니다.

---

## 연습 문제

1. Project 객체에서 접근할 수 있는 주요 속성 5가지를 나열하세요.

2. settings.gradle.kts에서 `include("a:b:c")`를 실행하면 생성되는 프로젝트는?

3. gradle.properties와 extra properties의 차이점을 설명하세요.

4. settlement 프로젝트에서 `subprojects` 블록 내의 `if (project.childProjects.isNotEmpty())` 조건의 목적은?

---

## 참고 자료

- [Project 공식 문서](https://docs.gradle.org/current/dsl/org.gradle.api.Project.html)
- [Settings 공식 문서](https://docs.gradle.org/current/dsl/org.gradle.api.initialization.Settings.html)
- [Build Environment](https://docs.gradle.org/current/userguide/build_environment.html)

---

이전: [Chapter 05: Gradle Daemon](../part1-fundamentals/05-gradle-daemon.md) | 다음: [Chapter 07: Build Scripts](07-build-scripts.md)
