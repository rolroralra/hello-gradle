# Chapter 19: Custom Tasks

> 커스텀 Task 작성하기

## 학습 목표

- 커스텀 Task를 작성하는 방법을 이해한다
- Task 클래스와 어노테이션을 활용한다
- Incremental Build를 위한 Input/Output을 설정한다
- 실용적인 커스텀 Task를 만들 수 있다

## 사전 요구사항

- Part 4 완료
- Task 기본 개념 이해

---

## 1. Task 작성 방법

### 1.1 Ad-hoc Task

가장 간단한 Task 작성 방법입니다.

```kotlin
// build.gradle.kts
tasks.register("hello") {
    group = "custom"
    description = "Prints hello message"

    doLast {
        println("Hello, Gradle!")
    }
}
```

### 1.2 Task 클래스

재사용 가능한 Task를 위해 클래스로 작성합니다.

```kotlin
// build.gradle.kts
abstract class GreetingTask : DefaultTask() {
    @get:Input
    abstract val greeting: Property<String>

    @get:Input
    abstract val recipient: Property<String>

    @TaskAction
    fun greet() {
        println("${greeting.get()}, ${recipient.get()}!")
    }
}

tasks.register<GreetingTask>("greet") {
    group = "custom"
    description = "Prints a greeting"

    greeting.set("Hello")
    recipient.set("World")
}
```

---

## 2. DefaultTask 상속

### 2.1 기본 구조

```kotlin
abstract class MyTask : DefaultTask() {
    init {
        group = "my-tasks"
        description = "My custom task"
    }

    @TaskAction
    fun execute() {
        // Task 로직
    }
}
```

### 2.2 여러 액션

```kotlin
abstract class MultiActionTask : DefaultTask() {
    @TaskAction
    fun firstAction() {
        println("First action")
    }

    @TaskAction
    fun secondAction() {
        println("Second action")
    }
}
```

> **주의**: 여러 `@TaskAction`의 실행 순서는 보장되지 않습니다.

---

## 3. Input과 Output

### 3.1 왜 필요한가?

Gradle의 **Incremental Build**를 위해 Input/Output을 명시해야 합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Incremental Build                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Input 변경 없음 + Output 존재                                 │
│        → Task 스킵 (UP-TO-DATE)                                │
│                                                                 │
│   Input 변경됨 또는 Output 없음                                 │
│        → Task 실행                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Input 어노테이션

```kotlin
abstract class ProcessTask : DefaultTask() {
    // 단일 값
    @get:Input
    abstract val version: Property<String>

    // 파일
    @get:InputFile
    abstract val sourceFile: RegularFileProperty

    // 디렉토리
    @get:InputDirectory
    abstract val sourceDir: DirectoryProperty

    // 파일 컬렉션
    @get:InputFiles
    abstract val inputFiles: ConfigurableFileCollection

    // 선택적 Input
    @get:Input
    @get:Optional
    abstract val optionalValue: Property<String>

    @TaskAction
    fun process() {
        // 처리 로직
    }
}
```

### 3.3 Output 어노테이션

```kotlin
abstract class GenerateTask : DefaultTask() {
    // 출력 파일
    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    // 출력 디렉토리
    @get:OutputDirectory
    abstract val outputDir: DirectoryProperty

    // 여러 출력 파일
    @get:OutputFiles
    abstract val outputFiles: ConfigurableFileCollection

    @TaskAction
    fun generate() {
        outputFile.get().asFile.writeText("Generated content")
    }
}
```

### 3.4 Input/Output 어노테이션 정리

| 어노테이션 | 용도 |
|-----------|------|
| `@Input` | 단순 값 (String, Int, Boolean 등) |
| `@InputFile` | 단일 입력 파일 |
| `@InputFiles` | 여러 입력 파일 |
| `@InputDirectory` | 입력 디렉토리 |
| `@OutputFile` | 단일 출력 파일 |
| `@OutputFiles` | 여러 출력 파일 |
| `@OutputDirectory` | 출력 디렉토리 |
| `@Optional` | 선택적 입력/출력 |
| `@Internal` | 캐싱에서 제외 |

---

## 4. 실용적인 예제

### 4.1 버전 파일 생성 Task

```kotlin
abstract class GenerateVersionFile : DefaultTask() {
    @get:Input
    abstract val version: Property<String>

    @get:Input
    abstract val buildTime: Property<String>

    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    @TaskAction
    fun generate() {
        val content = """
            |version=${version.get()}
            |buildTime=${buildTime.get()}
        """.trimMargin()

        outputFile.get().asFile.writeText(content)
        logger.lifecycle("Generated version file: ${outputFile.get()}")
    }
}

tasks.register<GenerateVersionFile>("generateVersionFile") {
    group = "build"
    description = "Generates version.properties file"

    version.set(project.version.toString())
    buildTime.set(java.time.Instant.now().toString())
    outputFile.set(layout.buildDirectory.file("resources/main/version.properties"))
}

// processResources 전에 실행
tasks.named("processResources") {
    dependsOn("generateVersionFile")
}
```

### 4.2 API 문서 생성 Task

```kotlin
abstract class GenerateApiDocs : DefaultTask() {
    @get:InputFiles
    abstract val sourceFiles: ConfigurableFileCollection

    @get:OutputDirectory
    abstract val outputDir: DirectoryProperty

    @TaskAction
    fun generate() {
        val output = outputDir.get().asFile
        output.mkdirs()

        sourceFiles.files.forEach { file ->
            logger.lifecycle("Processing: ${file.name}")
            // 파일 처리 로직
        }
    }
}

tasks.register<GenerateApiDocs>("generateApiDocs") {
    sourceFiles.from(fileTree("src/main/java") {
        include("**/*Controller.java")
    })
    outputDir.set(layout.buildDirectory.dir("api-docs"))
}
```

### 4.3 환경 설정 검증 Task

```kotlin
abstract class ValidateEnvTask : DefaultTask() {
    @get:Input
    abstract val requiredVars: ListProperty<String>

    @TaskAction
    fun validate() {
        val missing = requiredVars.get().filter { System.getenv(it) == null }

        if (missing.isNotEmpty()) {
            throw GradleException("Missing environment variables: $missing")
        }

        logger.lifecycle("All required environment variables are set")
    }
}

tasks.register<ValidateEnvTask>("validateEnv") {
    group = "verification"
    description = "Validates required environment variables"

    requiredVars.set(listOf("DATABASE_URL", "API_KEY", "SECRET_KEY"))
}
```

---

## 5. Worker API

### 5.1 병렬 처리

```kotlin
abstract class ParallelTask : DefaultTask() {
    @get:Inject
    abstract val workerExecutor: WorkerExecutor

    @get:InputFiles
    abstract val inputFiles: ConfigurableFileCollection

    @get:OutputDirectory
    abstract val outputDir: DirectoryProperty

    @TaskAction
    fun process() {
        inputFiles.files.forEach { file ->
            workerExecutor.noIsolation().submit(ProcessWork::class) {
                inputFile.set(file)
                outputDir.set(this@ParallelTask.outputDir)
            }
        }
    }
}

abstract class ProcessWork : WorkAction<ProcessWork.Parameters> {
    interface Parameters : WorkParameters {
        val inputFile: RegularFileProperty
        val outputDir: DirectoryProperty
    }

    override fun execute() {
        val input = parameters.inputFile.get().asFile
        val output = parameters.outputDir.get().asFile.resolve("${input.nameWithoutExtension}.out")

        // 파일 처리 로직
        output.writeText("Processed: ${input.readText()}")
    }
}
```

---

## 6. Task 의존성과 순서

### 6.1 의존성 설정

```kotlin
tasks.register("taskA") {
    doLast { println("Task A") }
}

tasks.register("taskB") {
    dependsOn("taskA")
    doLast { println("Task B") }
}

tasks.register("taskC") {
    dependsOn("taskA", "taskB")
    doLast { println("Task C") }
}
```

### 6.2 실행 순서 (의존성 아님)

```kotlin
tasks.register("taskX") {
    doLast { println("Task X") }
}

tasks.register("taskY") {
    mustRunAfter("taskX")  // X가 실행되면 그 뒤에 실행
    doLast { println("Task Y") }
}

tasks.register("taskZ") {
    shouldRunAfter("taskX")  // 가능하면 X 뒤에 실행
    doLast { println("Task Z") }
}
```

### 6.3 차이점

| 방식 | 설명 |
|-----|------|
| `dependsOn` | A가 실행되어야 B 실행 가능 |
| `mustRunAfter` | 둘 다 실행될 때 순서만 지정 |
| `shouldRunAfter` | 순서 지정 (순환 시 무시) |
| `finalizedBy` | B 후에 항상 A 실행 |

---

## 7. buildSrc에서 Task 정의

### 7.1 디렉토리 구조

```
my-project/
├── buildSrc/
│   ├── build.gradle.kts
│   └── src/main/kotlin/
│       └── com/example/tasks/
│           └── GenerateReportTask.kt
└── build.gradle.kts
```

### 7.2 Task 클래스

```kotlin
// buildSrc/src/main/kotlin/com/example/tasks/GenerateReportTask.kt
package com.example.tasks

import org.gradle.api.DefaultTask
import org.gradle.api.file.RegularFileProperty
import org.gradle.api.provider.Property
import org.gradle.api.tasks.*

abstract class GenerateReportTask : DefaultTask() {
    @get:Input
    abstract val reportTitle: Property<String>

    @get:InputDirectory
    abstract val sourceDir: DirectoryProperty

    @get:OutputFile
    abstract val reportFile: RegularFileProperty

    init {
        group = "reporting"
        description = "Generates a project report"
    }

    @TaskAction
    fun generate() {
        val title = reportTitle.get()
        val sources = sourceDir.get().asFile
        val output = reportFile.get().asFile

        val content = buildString {
            appendLine("# $title")
            appendLine()
            appendLine("## Source Files")
            sources.walkTopDown()
                .filter { it.isFile }
                .forEach { appendLine("- ${it.relativeTo(sources)}") }
        }

        output.parentFile.mkdirs()
        output.writeText(content)

        logger.lifecycle("Report generated: ${output.absolutePath}")
    }
}
```

### 7.3 사용

```kotlin
// build.gradle.kts
import com.example.tasks.GenerateReportTask

tasks.register<GenerateReportTask>("generateReport") {
    reportTitle.set("Project Report")
    sourceDir.set(file("src/main/java"))
    reportFile.set(layout.buildDirectory.file("reports/project-report.md"))
}
```

---

## 8. 실습: 코드 통계 Task

### 8.1 Task 클래스

```kotlin
// buildSrc/src/main/kotlin/CodeStatsTask.kt
abstract class CodeStatsTask : DefaultTask() {
    @get:InputDirectory
    abstract val sourceDir: DirectoryProperty

    @get:Input
    abstract val fileExtensions: ListProperty<String>

    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    @TaskAction
    fun analyze() {
        val dir = sourceDir.get().asFile
        val extensions = fileExtensions.get()

        var totalFiles = 0
        var totalLines = 0
        var totalBlankLines = 0
        var totalCodeLines = 0

        dir.walkTopDown()
            .filter { it.isFile && extensions.any { ext -> it.name.endsWith(ext) } }
            .forEach { file ->
                totalFiles++
                file.readLines().forEach { line ->
                    totalLines++
                    if (line.isBlank()) {
                        totalBlankLines++
                    } else {
                        totalCodeLines++
                    }
                }
            }

        val report = """
            |# Code Statistics
            |
            |- Total Files: $totalFiles
            |- Total Lines: $totalLines
            |- Code Lines: $totalCodeLines
            |- Blank Lines: $totalBlankLines
            |- Code Ratio: ${if (totalLines > 0) totalCodeLines * 100 / totalLines else 0}%
        """.trimMargin()

        outputFile.get().asFile.apply {
            parentFile.mkdirs()
            writeText(report)
        }

        logger.lifecycle(report)
    }
}
```

### 8.2 등록

```kotlin
// build.gradle.kts
tasks.register<CodeStatsTask>("codeStats") {
    group = "reporting"
    description = "Generates code statistics"

    sourceDir.set(file("src/main/java"))
    fileExtensions.set(listOf(".java", ".kt"))
    outputFile.set(layout.buildDirectory.file("reports/code-stats.md"))
}
```

### 8.3 실행

```bash
./gradlew codeStats

# Code Statistics
#
# - Total Files: 25
# - Total Lines: 1500
# - Code Lines: 1200
# - Blank Lines: 300
# - Code Ratio: 80%
```

---

## 정리

### 핵심 포인트

1. **Task 작성 방법**
   - Ad-hoc: 간단한 일회성 Task
   - Task 클래스: 재사용 가능한 Task

2. **Input/Output**
   - Incremental Build를 위한 필수 설정
   - 적절한 어노테이션 사용

3. **Worker API**
   - 병렬 처리를 위한 API

4. **buildSrc 활용**
   - 재사용 가능한 Task 클래스 정의

---

## 연습 문제

1. `@Input`과 `@InputFile`의 차이를 설명하세요.

2. Task가 UP-TO-DATE가 되는 조건은?

3. `dependsOn`과 `mustRunAfter`의 차이를 설명하세요.

---

## 참고 자료

- [Developing Custom Gradle Task Types](https://docs.gradle.org/current/userguide/custom_tasks.html)
- [Incremental Build](https://docs.gradle.org/current/userguide/more_about_tasks.html#sec:up_to_date_checks)
- [Worker API](https://docs.gradle.org/current/userguide/worker_api.html)

---

이전: [Chapter 18: Shared Build Logic](../part4-multi-module/18-shared-build-logic.md) | 다음: [Chapter 20: Custom Plugins](20-custom-plugins.md)
