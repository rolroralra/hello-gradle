# Chapter 04: Build Lifecycle

> Gradle 빌드의 3단계 이해하기

## 학습 목표

- Gradle 빌드의 3가지 단계를 이해한다
- 각 단계에서 실행되는 내용을 파악한다
- Configuration과 Execution의 차이를 구분한다
- Configuration Avoidance의 개념을 이해한다

## 사전 요구사항

- Chapter 03 완료
- 기본 Gradle 프로젝트 구조 이해

---

## 1. 빌드 라이프사이클 개요

### 1.1 3단계 구조

Gradle 빌드는 항상 3단계로 진행됩니다:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Gradle Build Lifecycle                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌───────────────┐    ┌───────────────┐    ┌───────────────┐  │
│   │ Initialization│ →  │ Configuration │ →  │   Execution   │  │
│   │    Phase      │    │    Phase      │    │    Phase      │  │
│   └───────────────┘    └───────────────┘    └───────────────┘  │
│          │                    │                    │            │
│          ▼                    ▼                    ▼            │
│   settings.gradle.kts  build.gradle.kts    Task Actions        │
│   프로젝트 결정        Task 구성           Task 실행            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 각 단계 요약

| 단계 | 역할 | 주요 파일 |
|-----|------|----------|
| **Initialization** | 빌드에 참여할 프로젝트 결정 | settings.gradle.kts |
| **Configuration** | 모든 프로젝트의 Task 구성 | build.gradle.kts |
| **Execution** | 요청된 Task 실행 | Task actions |

---

## 2. Initialization Phase (초기화 단계)

### 2.1 수행 내용

1. `gradle.properties` 읽기
2. `settings.gradle.kts` 실행
3. 빌드에 참여할 프로젝트 결정
4. Project 인스턴스 생성

### 2.2 settings.gradle.kts의 역할

```kotlin
// settings.gradle.kts

// 1. 루트 프로젝트 이름 설정
rootProject.name = "my-project"

// 2. 서브 프로젝트 포함
include("app")
include("library")

// 3. 플러그인 관리 설정
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}

// 4. 초기화 시점에 실행되는 코드
println("Initialization: settings.gradle.kts 실행 중")
```

### 2.3 멀티 프로젝트 초기화

```kotlin
// settings.gradle.kts (settlement 프로젝트)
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

// 이 시점에 7개의 Project 인스턴스가 생성됨
```

---

## 3. Configuration Phase (구성 단계)

### 3.1 수행 내용

1. 모든 프로젝트의 `build.gradle.kts` 실행
2. 플러그인 적용
3. Task 등록 및 구성
4. 의존성 구성
5. Task 그래프 생성

### 3.2 Configuration 시점의 코드

```kotlin
// build.gradle.kts

plugins {
    java  // Configuration 시점에 플러그인 적용
}

// Configuration 시점에 실행됨
println("Configuration: build.gradle.kts 실행 중")

val myValue = "Hello"  // Configuration 시점에 평가

repositories {
    mavenCentral()  // Configuration 시점에 저장소 등록
}

dependencies {
    // Configuration 시점에 의존성 구성
    implementation("org.apache.commons:commons-lang3:3.12.0")
}

tasks.register("hello") {
    // Configuration 시점에 Task 등록
    println("Task 'hello' 구성 중")  // Configuration 시점에 실행!

    doLast {
        // Execution 시점에 실행
        println("Task 'hello' 실행 중")
    }
}
```

### 3.3 Configuration vs Execution

```kotlin
tasks.register("example") {
    // ⚠️ Configuration 시점에 실행됨
    val currentTime = System.currentTimeMillis()
    println("Configuration 시점: $currentTime")

    doFirst {
        // ✅ Execution 시점에 실행됨
        println("Execution doFirst")
    }

    doLast {
        // ✅ Execution 시점에 실행됨
        println("Execution doLast")
    }
}
```

실행 결과:
```bash
$ ./gradlew example

> Configure project :
Configuration 시점: 1705555555555

> Task :example
Execution doFirst
Execution doLast
```

### 3.4 Task 그래프 생성

Configuration 단계에서 Task 간의 의존 관계 그래프가 생성됩니다:

```kotlin
tasks.register("taskA") {
    doLast { println("A") }
}

tasks.register("taskB") {
    dependsOn("taskA")  // Configuration 시점에 의존성 설정
    doLast { println("B") }
}

tasks.register("taskC") {
    dependsOn("taskB")  // Configuration 시점에 의존성 설정
    doLast { println("C") }
}
```

생성되는 Task 그래프:
```
taskC → taskB → taskA
```

---

## 4. Execution Phase (실행 단계)

### 4.1 수행 내용

1. 요청된 Task와 의존 Task 결정
2. Task 그래프 순서대로 실행
3. Task Actions (doFirst, doLast) 실행
4. 증분 빌드 확인 (UP-TO-DATE 체크)

### 4.2 Task Action

```kotlin
tasks.register("myTask") {
    // 여러 개의 Action 추가 가능
    doFirst {
        println("First action")
    }

    doLast {
        println("Last action")
    }

    doFirst {
        println("Another first action")  // 먼저 추가된 것 앞에 삽입
    }
}
```

실행 순서:
```
Another first action
First action
Last action
```

### 4.3 실행 예시

```bash
$ ./gradlew build

# Execution Phase 시작
> Task :compileJava
> Task :processResources NO-SOURCE
> Task :classes
> Task :jar
> Task :assemble
> Task :compileTestJava
> Task :processTestResources NO-SOURCE
> Task :testClasses
> Task :test
> Task :check
> Task :build

BUILD SUCCESSFUL in 5s
```

---

## 5. 라이프사이클 시각화

### 5.1 전체 흐름 확인

```kotlin
// settings.gradle.kts
println("=== Initialization Phase ===")
rootProject.name = "lifecycle-demo"

// build.gradle.kts
plugins {
    java
}

println("=== Configuration Phase ===")

tasks.register("demo") {
    println("Task 'demo' Configuration")

    doLast {
        println("=== Execution Phase ===")
        println("Task 'demo' Execution")
    }
}
```

```bash
$ ./gradlew demo

=== Initialization Phase ===

> Configure project :
=== Configuration Phase ===
Task 'demo' Configuration

> Task :demo
=== Execution Phase ===
Task 'demo' Execution
```

### 5.2 멀티 프로젝트에서의 순서

```
┌─────────────────────────────────────────────────────────────────┐
│                  Multi-Project Build Lifecycle                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Initialization:                                                │
│    settings.gradle.kts 실행                                     │
│    └─ include("app", "lib")                                    │
│                                                                 │
│  Configuration:                                                 │
│    root/build.gradle.kts 실행                                   │
│    ├─ app/build.gradle.kts 실행                                │
│    └─ lib/build.gradle.kts 실행                                │
│                                                                 │
│  Execution:                                                     │
│    요청된 Task만 실행                                           │
│    └─ ./gradlew :app:build                                     │
│       ├─ :lib:compileJava (의존성)                             │
│       ├─ :lib:jar (의존성)                                     │
│       └─ :app:build (요청됨)                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. Configuration Avoidance

### 6.1 문제점

모든 Task가 매번 구성되면 빌드 시간이 길어집니다:

```kotlin
// 안 좋은 예: 모든 빌드에서 구성됨
tasks.create("heavyTask") {  // create는 즉시 구성
    // 무거운 설정 로직
    Thread.sleep(1000)  // 모든 빌드에서 1초 지연
    doLast { println("Heavy task") }
}
```

### 6.2 해결: Lazy Configuration

```kotlin
// 좋은 예: 필요할 때만 구성됨
tasks.register("heavyTask") {  // register는 지연 구성
    // 이 블록은 heavyTask가 실행될 때만 평가
    Thread.sleep(1000)
    doLast { println("Heavy task") }
}
```

### 6.3 create vs register

| 메서드 | 구성 시점 | 사용 시기 |
|-------|---------|---------|
| `create` | 즉시 구성 | 피해야 함 (레거시) |
| `register` | 지연 구성 | 권장 |

### 6.4 Provider API

지연 평가를 위한 Provider API:

```kotlin
// 지연 평가되는 속성
val outputFile = layout.buildDirectory.file("output.txt")

tasks.register("generateFile") {
    outputs.file(outputFile)  // Provider로 선언

    doLast {
        outputFile.get().asFile.writeText("Hello!")
    }
}

tasks.register("readFile") {
    inputs.file(outputFile)  // 동일한 Provider 참조

    doLast {
        println(outputFile.get().asFile.readText())
    }
}
```

---

## 7. 빌드 단계 훅

### 7.1 Gradle Lifecycle Hooks

```kotlin
// settings.gradle.kts
gradle.beforeSettings {
    println("Before settings")
}

gradle.settingsEvaluated {
    println("Settings evaluated")
}

// build.gradle.kts
gradle.beforeProject {
    println("Before project: ${it.name}")
}

gradle.afterProject {
    println("After project: ${it.name}")
}

gradle.projectsLoaded {
    println("All projects loaded")
}

gradle.projectsEvaluated {
    println("All projects evaluated")
}

gradle.taskGraph.whenReady {
    println("Task graph ready: ${allTasks.map { it.name }}")
}
```

### 7.2 Task 실행 훅

```kotlin
gradle.taskGraph.beforeTask {
    println("Before task: ${it.name}")
}

gradle.taskGraph.afterTask {
    println("After task: ${it.name}")
}
```

---

## 8. 실습: 라이프사이클 확인

### 8.1 예제 프로젝트

```kotlin
// settings.gradle.kts
println("[INIT] settings.gradle.kts 시작")
rootProject.name = "lifecycle-test"
println("[INIT] settings.gradle.kts 종료")

// build.gradle.kts
println("[CONFIG] build.gradle.kts 시작")

plugins {
    java
}

println("[CONFIG] 플러그인 적용 완료")

tasks.register("phaseDemo") {
    println("[CONFIG] phaseDemo 구성")

    doFirst {
        println("[EXEC] phaseDemo - doFirst")
    }

    doLast {
        println("[EXEC] phaseDemo - doLast")
    }
}

println("[CONFIG] build.gradle.kts 종료")
```

### 8.2 실행 결과

```bash
$ ./gradlew phaseDemo

[INIT] settings.gradle.kts 시작
[INIT] settings.gradle.kts 종료

> Configure project :
[CONFIG] build.gradle.kts 시작
[CONFIG] 플러그인 적용 완료
[CONFIG] phaseDemo 구성
[CONFIG] build.gradle.kts 종료

> Task :phaseDemo
[EXEC] phaseDemo - doFirst
[EXEC] phaseDemo - doLast

BUILD SUCCESSFUL
```

---

## 정리

### 핵심 포인트

1. **3단계 라이프사이클**
   - Initialization: 프로젝트 결정
   - Configuration: Task 구성
   - Execution: Task 실행

2. **Configuration vs Execution**
   - Task 블록 내 코드: Configuration
   - doFirst/doLast 내 코드: Execution

3. **Configuration Avoidance**
   - `register` 사용 (not `create`)
   - Provider API로 지연 평가

### 다음 단계

다음 챕터에서는 Gradle Daemon에 대해 학습합니다.

---

## 연습 문제

1. Gradle 빌드의 3단계를 순서대로 나열하고 각 단계의 역할을 설명하세요.

2. 다음 코드에서 "A", "B", "C"가 출력되는 순서는?
   ```kotlin
   tasks.register("test") {
       println("A")
       doFirst { println("B") }
       doLast { println("C") }
   }
   ```

3. `tasks.create`와 `tasks.register`의 차이점을 설명하세요.

4. Configuration Avoidance가 빌드 성능에 어떤 영향을 주는지 설명하세요.

---

## 참고 자료

- [Build Lifecycle 공식 문서](https://docs.gradle.org/current/userguide/build_lifecycle.html)
  - 공식 문서에서 빌드 단계별 상세 다이어그램 확인 가능
- [Configuration Avoidance](https://docs.gradle.org/current/userguide/task_configuration_avoidance.html)
- [Lazy Configuration](https://docs.gradle.org/current/userguide/lazy_configuration.html)
- [Task Configuration Avoidance Migration Guide](https://docs.gradle.org/current/userguide/task_configuration_avoidance.html#sec:task_configuration_avoidance_migration_guidelines)

---

이전: [Chapter 03: First Project](03-first-project.md) | 다음: [Chapter 05: Gradle Daemon](05-gradle-daemon.md)
