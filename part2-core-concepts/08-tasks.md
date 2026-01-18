# Chapter 08: Tasks

> Task 생성과 의존성 관리

## 학습 목표

- Task의 개념과 구조를 이해한다
- 커스텀 Task를 생성하고 구성할 수 있다
- Task Action (doFirst, doLast)을 이해한다
- Task 의존성을 설정할 수 있다

## 사전 요구사항

- Chapter 07 완료
- 빌드 라이프사이클 이해 (Configuration vs Execution)

---

## 1. Task란?

### 1.1 정의

**Task**는 Gradle 빌드의 실행 단위입니다. 컴파일, 테스트, 패키징 등 모든 빌드 작업은 Task로 정의됩니다.

```kotlin
// Task의 기본 구조
tasks.register("hello") {
    group = "custom"
    description = "Prints hello message"

    doLast {
        println("Hello, Gradle!")
    }
}
```

### 1.2 Task 속성

| 속성 | 타입 | 설명 |
|-----|------|------|
| `name` | String | Task 이름 (필수) |
| `group` | String | Task 그룹 |
| `description` | String | Task 설명 |
| `dependsOn` | TaskDependency | 의존 Task |
| `enabled` | Boolean | 활성화 여부 |
| `inputs` | TaskInputs | 입력 파일/속성 |
| `outputs` | TaskOutputs | 출력 파일 |

---

## 2. Task 생성

### 2.1 register vs create

```kotlin
// 권장: register (지연 생성)
tasks.register("myTask") {
    doLast { println("Task executed") }
}

// 비권장: create (즉시 생성)
tasks.create("legacyTask") {
    doLast { println("Task executed") }
}
```

| 메서드 | 생성 시점 | 권장 여부 |
|-------|---------|---------|
| `register` | Execution 시 (필요할 때만) | 권장 |
| `create` | Configuration 시 (항상) | 비권장 |

### 2.2 타입 지정 Task

```kotlin
// 타입 없는 Task (DefaultTask)
tasks.register("simple") {
    doLast { println("Simple task") }
}

// 타입 있는 Task
tasks.register<Copy>("copyFiles") {
    from("src/main/resources")
    into("build/resources")
}

tasks.register<Delete>("cleanTemp") {
    delete("build/tmp")
}

tasks.register<Exec>("runScript") {
    commandLine("bash", "script.sh")
}
```

### 2.3 내장 Task 타입

| 타입 | 용도 | 예시 |
|-----|------|------|
| `Copy` | 파일 복사 | 리소스 복사 |
| `Delete` | 파일 삭제 | 클린업 |
| `Exec` | 외부 명령 실행 | 스크립트 실행 |
| `Zip` | ZIP 압축 | 아카이브 생성 |
| `Jar` | JAR 생성 | 라이브러리 패키징 |
| `JavaCompile` | Java 컴파일 | 소스 컴파일 |
| `Test` | 테스트 실행 | JUnit 테스트 |

---

## 3. Task Action

### 3.1 doFirst와 doLast

```kotlin
tasks.register("demo") {
    // Configuration 시점에 실행
    println("Configuration 단계")

    doFirst {
        // Execution 시점에 먼저 실행
        println("doFirst: 먼저 실행")
    }

    doLast {
        // Execution 시점에 나중에 실행
        println("doLast: 나중에 실행")
    }

    doFirst {
        // doFirst는 앞에 추가됨
        println("doFirst: 가장 먼저 실행")
    }
}
```

실행 결과:
```
> Configure project :
Configuration 단계

> Task :demo
doFirst: 가장 먼저 실행
doFirst: 먼저 실행
doLast: 나중에 실행
```

### 3.2 Action 실행 순서

```
┌─────────────────────────────────────────────────────────────────┐
│                      Task Action 실행 순서                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   doFirst 블록들 (추가된 역순)                                   │
│        │                                                        │
│        ▼                                                        │
│   ┌─────────────┐                                              │
│   │ doFirst #3  │  ← 마지막에 추가된 것이 먼저 실행            │
│   │ doFirst #2  │                                              │
│   │ doFirst #1  │                                              │
│   └─────────────┘                                              │
│        │                                                        │
│        ▼                                                        │
│   doLast 블록들 (추가된 순서)                                    │
│   ┌─────────────┐                                              │
│   │ doLast #1   │  ← 먼저 추가된 것이 먼저 실행                │
│   │ doLast #2   │                                              │
│   │ doLast #3   │                                              │
│   └─────────────┘                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Task 의존성

### 4.1 dependsOn

```kotlin
tasks.register("taskA") {
    doLast { println("Task A") }
}

tasks.register("taskB") {
    dependsOn("taskA")  // taskA가 먼저 실행됨
    doLast { println("Task B") }
}

tasks.register("taskC") {
    dependsOn("taskA", "taskB")  // 여러 의존성
    doLast { println("Task C") }
}
```

실행:
```bash
$ ./gradlew taskC

> Task :taskA
Task A

> Task :taskB
Task B

> Task :taskC
Task C
```

### 4.2 의존성 그래프

```
┌─────────────────────────────────────────────────────────────────┐
│                      Task 의존성 그래프                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   build                                                         │
│     ├─► check                                                   │
│     │     └─► test                                              │
│     │           ├─► testClasses                                 │
│     │           │     ├─► compileTestJava                      │
│     │           │     │     └─► classes                        │
│     │           │     │           ├─► compileJava              │
│     │           │     │           └─► processResources         │
│     │           │     └─► processTestResources                 │
│     │           └─► classes (재사용)                            │
│     └─► assemble                                                │
│           └─► jar                                               │
│                 └─► classes (재사용)                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 동적 의존성

```kotlin
tasks.register("taskA") {
    doLast { println("A") }
}

tasks.register("taskB") {
    doLast { println("B") }
}

tasks.register("taskC") {
    doLast { println("C") }
}

// 패턴으로 의존성 추가
tasks.register("all") {
    // task로 시작하는 모든 Task에 의존
    dependsOn(tasks.matching { it.name.startsWith("task") })
}
```

### 4.4 finalizedBy

Task 실행 후 항상 실행되어야 하는 Task 지정:

```kotlin
tasks.register("main") {
    doLast { println("Main task") }
    finalizedBy("cleanup")  // main 후에 cleanup 실행
}

tasks.register("cleanup") {
    doLast { println("Cleanup") }
}
```

### 4.5 mustRunAfter / shouldRunAfter

실행 순서만 지정 (의존성 아님):

```kotlin
tasks.register("taskA") {
    doLast { println("A") }
}

tasks.register("taskB") {
    mustRunAfter("taskA")  // A가 실행되면 B는 그 후에
    doLast { println("B") }
}

// ./gradlew taskB taskA 실행 시
// taskA → taskB 순으로 실행됨
```

---

## 5. Task 구성

### 5.1 기존 Task 수정

```kotlin
// named로 접근
tasks.named("test") {
    enabled = false  // 비활성화
}

// named<Type>으로 타입 지정
tasks.named<Test>("test") {
    useJUnitPlatform()
    jvmArgs = listOf("-Xmx2g")
}

// withType으로 타입 기반 접근
tasks.withType<JavaCompile> {
    options.encoding = "UTF-8"
    options.compilerArgs.add("-parameters")
}
```

### 5.2 Task 활성화/비활성화

```kotlin
tasks.named("bootJar") {
    enabled = false  // 실행 안 됨
}

tasks.named("jar") {
    enabled = true
}
```

### 5.3 조건부 실행

```kotlin
tasks.register("conditionalTask") {
    onlyIf {
        // true면 실행, false면 스킵
        project.hasProperty("runConditional")
    }

    doLast {
        println("Conditional task executed")
    }
}

// 실행: ./gradlew conditionalTask -PrunConditional
```

---

## 6. 입출력 선언

### 6.1 Incremental Build

```kotlin
tasks.register("generateFile") {
    // 입력 선언
    inputs.property("timestamp", System.currentTimeMillis())
    inputs.files("src/template.txt")

    // 출력 선언
    outputs.file("build/generated/output.txt")

    doLast {
        // 입력이 변경되지 않으면 UP-TO-DATE
        file("build/generated/output.txt").writeText("Generated!")
    }
}
```

### 6.2 UP-TO-DATE 조건

```
┌─────────────────────────────────────────────────────────────────┐
│                     Incremental Build                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Task가 UP-TO-DATE인 조건:                                     │
│   1. 입력(inputs)이 이전 실행과 동일                            │
│   2. 출력(outputs)이 존재하고 변경되지 않음                     │
│                                                                 │
│   Task가 다시 실행되는 조건:                                     │
│   1. 입력이 변경됨                                              │
│   2. 출력이 삭제됨                                              │
│   3. 이전 실행 기록이 없음                                      │
│   4. --rerun-tasks 옵션 사용                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. 내장 Task 활용

### 7.1 Copy Task

```kotlin
tasks.register<Copy>("copyResources") {
    from("src/main/resources")
    into("build/resources/main")

    // 필터링
    include("**/*.properties")
    exclude("**/*-test.*")

    // 파일명 변경
    rename("(.+).properties", "$1.conf")

    // 내용 필터링
    filter { line ->
        line.replace("@version@", project.version.toString())
    }
}
```

### 7.2 Delete Task

```kotlin
tasks.register<Delete>("cleanGenerated") {
    delete("build/generated")
    delete(fileTree("src") { include("**/*.bak") })
}
```

### 7.3 Exec Task

```kotlin
tasks.register<Exec>("npmInstall") {
    workingDir = file("frontend")
    commandLine("npm", "install")

    // 환경 변수
    environment("NODE_ENV", "production")
}
```

### 7.4 Zip Task

```kotlin
tasks.register<Zip>("packageDocs") {
    from("docs")
    archiveFileName = "docs-${project.version}.zip"
    destinationDirectory = layout.buildDirectory.dir("distributions")
}
```

---

## 8. 실습: 커스텀 Task 만들기

### 8.1 파일 생성 Task

```kotlin
tasks.register("generateVersion") {
    group = "build"
    description = "Generates version.properties file"

    val outputFile = layout.buildDirectory.file("version.properties")
    outputs.file(outputFile)

    doLast {
        outputFile.get().asFile.apply {
            parentFile.mkdirs()
            writeText("""
                version=${project.version}
                buildTime=${java.time.Instant.now()}
                javaVersion=${System.getProperty("java.version")}
            """.trimIndent())
        }
        println("Generated: ${outputFile.get().asFile}")
    }
}

// compileJava 전에 실행되도록
tasks.named("compileJava") {
    dependsOn("generateVersion")
}
```

### 8.2 리포트 생성 Task

```kotlin
tasks.register("projectReport") {
    group = "documentation"
    description = "Generates project structure report"

    val reportFile = layout.buildDirectory.file("reports/project-structure.txt")
    outputs.file(reportFile)

    doLast {
        val report = buildString {
            appendLine("Project: ${rootProject.name}")
            appendLine("=" .repeat(50))
            appendLine()
            rootProject.allprojects.forEach { proj ->
                val indent = "  ".repeat(proj.depth)
                appendLine("$indent- ${proj.name}")
                if (proj.description != null) {
                    appendLine("$indent  ${proj.description}")
                }
            }
        }

        reportFile.get().asFile.apply {
            parentFile.mkdirs()
            writeText(report)
        }
    }
}
```

---

## 9. Task 디버깅

### 9.1 Task 목록 확인

```bash
# 모든 Task
./gradlew tasks --all

# 특정 그룹
./gradlew tasks --group=build
```

### 9.2 Task 의존성 확인

```bash
# Task 의존성 그래프
./gradlew build --dry-run

# 상세 정보
./gradlew help --task build
```

### 9.3 실행 로그

```bash
# 상세 로그
./gradlew build --info

# 디버그 로그
./gradlew build --debug
```

---

## 정리

### 핵심 포인트

1. **Task 생성**
   - `register` 사용 권장 (지연 생성)
   - 타입 지정으로 기능 확장

2. **Task Action**
   - Configuration vs Execution 구분
   - doFirst/doLast로 실행 로직 정의

3. **의존성 관리**
   - dependsOn: 선행 Task 지정
   - finalizedBy: 후행 Task 지정
   - mustRunAfter: 순서만 지정

4. **Incremental Build**
   - inputs/outputs 선언
   - UP-TO-DATE 최적화

### 다음 단계

다음 챕터에서는 플러그인 시스템을 학습합니다.

---

## 연습 문제

1. `doFirst`와 `doLast`의 실행 시점 차이를 설명하세요.

2. `dependsOn`과 `mustRunAfter`의 차이점은?

3. 다음 Task에서 문제점을 찾으세요:
   ```kotlin
   tasks.create("problem") {
       println("This is a problem")
   }
   ```

4. Incremental Build가 동작하지 않는 경우를 2가지 설명하세요.

---

## 참고 자료

- [Task 공식 문서](https://docs.gradle.org/current/dsl/org.gradle.api.Task.html)
- [More about Tasks](https://docs.gradle.org/current/userguide/more_about_tasks.html)
- [Task Configuration Avoidance](https://docs.gradle.org/current/userguide/task_configuration_avoidance.html)

---

이전: [Chapter 07: Build Scripts](07-build-scripts.md) | 다음: [Chapter 09: Plugins](09-plugins.md)
