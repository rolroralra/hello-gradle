# Chapter 12: Kotlin DSL Advanced

> 고급 패턴과 기법

## 학습 목표

- Type-safe accessors의 동작 원리를 이해한다
- Provider API를 활용한 지연 평가를 구현한다
- 동적 플러그인과 의존성을 처리할 수 있다
- 빌드 로직을 효율적으로 구성할 수 있다

## 사전 요구사항

- Chapter 11 완료
- Kotlin 기본 문법 이해

---

## 1. Type-safe Accessors

### 1.1 접근자 생성 원리

플러그인을 적용하면 Gradle이 자동으로 타입 안전 접근자를 생성합니다.

```kotlin
plugins {
    java  // java 플러그인 적용
}

// 자동 생성되는 접근자들
java { }                    // JavaPluginExtension
tasks.compileJava { }       // JavaCompile task
tasks.test { }              // Test task
configurations.implementation  // Configuration
```

### 1.2 접근자 확인

```kotlin
// IntelliJ에서 Ctrl+Click으로 생성된 접근자 확인 가능

// build.gradle.kts 상단에 자동 생성되는 코드 (개념적)
val java: JavaPluginExtension get() = extensions.getByType()
val compileJava: TaskProvider<JavaCompile> get() = tasks.named("compileJava")
```

### 1.3 접근자가 없는 경우

동적으로 플러그인을 적용하면 접근자가 생성되지 않습니다.

```kotlin
// plugins 블록 대신 apply 사용 시 접근자 없음
apply(plugin = "java")

// 수동으로 접근해야 함
configure<JavaPluginExtension> {
    sourceCompatibility = JavaVersion.VERSION_21
}

// 또는
the<JavaPluginExtension>().apply {
    sourceCompatibility = JavaVersion.VERSION_21
}
```

---

## 2. Provider API

### 2.1 지연 평가

Provider API는 값을 나중에 평가합니다.

```kotlin
// 즉시 평가 (Configuration 시점)
val immediate = System.currentTimeMillis()

// 지연 평가 (Execution 시점)
val lazy = providers.provider { System.currentTimeMillis() }

tasks.register("demo") {
    doLast {
        println("Immediate: $immediate")  // Configuration 시점 값
        println("Lazy: ${lazy.get()}")    // 지금 평가된 값
    }
}
```

### 2.2 Property와 Provider

```kotlin
abstract class MyTask : DefaultTask() {
    // 변경 가능한 속성
    @get:Input
    abstract val message: Property<String>

    // 읽기 전용 속성
    @get:Input
    abstract val computed: Provider<String>

    @TaskAction
    fun run() {
        println(message.get())
        println(computed.get())
    }
}

tasks.register<MyTask>("myTask") {
    message = "Hello"
    // computed는 Provider이므로 직접 설정 불가
}
```

### 2.3 파일 Provider

```kotlin
// 지연된 파일 참조
val outputFile = layout.buildDirectory.file("output.txt")
val outputDir = layout.buildDirectory.dir("generated")

tasks.register("generate") {
    outputs.file(outputFile)

    doLast {
        outputFile.get().asFile.writeText("Generated!")
    }
}

tasks.register("process") {
    inputs.file(outputFile)  // 같은 Provider 참조

    doLast {
        println(outputFile.get().asFile.readText())
    }
}
```

### 2.4 Provider 조합

```kotlin
val firstName = providers.provider { "John" }
val lastName = providers.provider { "Doe" }

// map으로 변환
val fullName = firstName.map { first ->
    lastName.map { last -> "$first $last" }
}.flatMap { it }

// zip으로 결합
val combined = firstName.zip(lastName) { first, last ->
    "$first $last"
}
```

---

## 3. 동적 설정

### 3.1 조건부 플러그인

```kotlin
// 조건에 따라 플러그인 적용
if (project.hasProperty("enableDocker")) {
    apply(plugin = "com.palantir.docker")

    // 접근자가 없으므로 configure 사용
    configure<com.palantir.gradle.docker.DockerExtension> {
        name = "${project.name}:${project.version}"
    }
}
```

### 3.2 동적 의존성

```kotlin
val includeOptional: String by project

dependencies {
    implementation("org.springframework.boot:spring-boot-starter")

    if (includeOptional.toBoolean()) {
        implementation("org.springframework.boot:spring-boot-starter-actuator")
    }
}
```

### 3.3 withPlugin

플러그인이 적용된 경우에만 설정:

```kotlin
pluginManager.withPlugin("java") {
    // java 플러그인이 적용된 경우에만 실행
    configure<JavaPluginExtension> {
        sourceCompatibility = JavaVersion.VERSION_21
    }
}

pluginManager.withPlugin("org.springframework.boot") {
    // Spring Boot 플러그인이 적용된 경우에만
    tasks.named("bootJar") {
        enabled = true
    }
}
```

---

## 4. 빌드 로직 구성

### 4.1 확장 함수

```kotlin
// buildSrc/src/main/kotlin/Extensions.kt
fun Project.configureJava(version: Int = 21) {
    configure<JavaPluginExtension> {
        toolchain {
            languageVersion = JavaLanguageVersion.of(version)
        }
    }
}

fun DependencyHandlerScope.springBoot(module: String) {
    add("implementation", "org.springframework.boot:spring-boot-starter-$module")
}

// 사용
// build.gradle.kts
configureJava(21)

dependencies {
    springBoot("web")
    springBoot("data-jpa")
}
```

### 4.2 공유 설정 객체

```kotlin
// buildSrc/src/main/kotlin/Versions.kt
object Versions {
    const val springBoot = "3.2.5"
    const val kotlin = "1.9.23"
    const val junit = "5.10.0"
}

object Libs {
    const val springBootStarter = "org.springframework.boot:spring-boot-starter:${Versions.springBoot}"
    const val junit = "org.junit.jupiter:junit-jupiter:${Versions.junit}"
}

// 사용
dependencies {
    implementation(Libs.springBootStarter)
    testImplementation(Libs.junit)
}
```

### 4.3 Precompiled Script Plugin

```kotlin
// buildSrc/src/main/kotlin/java-conventions.gradle.kts
plugins {
    java
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

tasks.withType<Test> {
    useJUnitPlatform()
}

// 적용
// build.gradle.kts
plugins {
    id("java-conventions")  // 파일명이 ID가 됨
}
```

---

## 5. 고급 Task 구성

### 5.1 Task Provider

```kotlin
// TaskProvider 사용 (지연 생성)
val myTask = tasks.register<Copy>("myCopy") {
    from("src")
    into("dest")
}

// 다른 Task에서 참조
tasks.register("process") {
    dependsOn(myTask)  // TaskProvider 직접 전달

    doLast {
        println("Processing after ${myTask.name}")
    }
}
```

### 5.2 Task 출력 연결

```kotlin
val generateTask = tasks.register("generate") {
    val outputFile = layout.buildDirectory.file("generated/data.txt")
    outputs.file(outputFile)

    doLast {
        outputFile.get().asFile.apply {
            parentFile.mkdirs()
            writeText("Generated data")
        }
    }
}

tasks.register("consume") {
    // outputs에서 직접 Provider 획득
    val inputFile = generateTask.flatMap { it.outputs.files.singleFile }

    inputs.file(inputFile)

    doLast {
        println(inputFile.readText())
    }
}
```

### 5.3 Task 규칙

```kotlin
// 패턴 기반 Task 생성
tasks.addRule("Pattern: ping<ID>") { taskName ->
    if (taskName.startsWith("ping")) {
        tasks.register(taskName) {
            doLast {
                println("Pinging ${taskName.removePrefix("ping")}")
            }
        }
    }
}

// 사용: ./gradlew pingServer
```

---

## 6. 에러 처리

### 6.1 Property 기본값

```kotlin
abstract class MyTask : DefaultTask() {
    @get:Input
    abstract val message: Property<String>

    init {
        // 기본값 설정
        message.convention("Default message")
    }
}
```

### 6.2 선택적 속성

```kotlin
// findProperty로 안전하게 접근
val optionalProp = findProperty("optional") as String? ?: "default"

// providers.gradleProperty
val prop = providers.gradleProperty("myProp")
    .orElse("default")
    .get()
```

### 6.3 예외 처리

```kotlin
tasks.register("safeTask") {
    doLast {
        try {
            // 위험한 작업
        } catch (e: Exception) {
            logger.error("Task failed: ${e.message}")
            throw GradleException("Build failed", e)
        }
    }
}
```

---

## 정리

### 핵심 포인트

1. **Type-safe Accessors**
   - plugins 블록에서 적용 시 자동 생성
   - 동적 적용 시 configure/the 사용

2. **Provider API**
   - 지연 평가로 Configuration 시간 최적화
   - Task 간 출력/입력 연결에 활용

3. **빌드 로직 구성**
   - 확장 함수로 재사용성 증가
   - Precompiled Script Plugin으로 공유

---

## 연습 문제

1. Type-safe accessor가 생성되지 않는 상황과 해결 방법을 설명하세요.

2. Provider API의 장점과 사용 사례를 설명하세요.

3. Precompiled Script Plugin을 만드는 방법을 설명하세요.

---

## 참고 자료

- [Kotlin DSL Reference](https://docs.gradle.org/current/kotlin-dsl/)
- [Lazy Configuration](https://docs.gradle.org/current/userguide/lazy_configuration.html)
- [Developing Custom Gradle Types](https://docs.gradle.org/current/userguide/custom_gradle_types.html)

---

이전: [Chapter 11: Kotlin DSL Basics](11-kotlin-dsl-basics.md) | 다음: [Chapter 13: Migration from Groovy](13-migration-from-groovy.md)
