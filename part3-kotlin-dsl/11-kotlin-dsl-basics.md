# Chapter 11: Kotlin DSL Basics

> Kotlin DSL 기본 문법

## 학습 목표

- Kotlin DSL의 장점을 이해한다
- Groovy DSL과의 차이점을 파악한다
- 기본 문법과 패턴을 익힌다
- IDE 지원을 활용할 수 있다

## 사전 요구사항

- Part 2 완료
- Kotlin 기본 문법 이해

---

## 1. Kotlin DSL 소개

### 1.1 Kotlin DSL이란?

**Kotlin DSL**은 Gradle 빌드 스크립트를 Kotlin으로 작성하는 방식입니다.

```kotlin
// build.gradle.kts (Kotlin DSL)
plugins {
    java
    id("org.springframework.boot") version "3.2.5"
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
}
```

### 1.2 장점

| 장점 | 설명 |
|-----|------|
| **타입 안전성** | 컴파일 타임에 오류 검출 |
| **IDE 지원** | 자동완성, 네비게이션, 리팩토링 |
| **문서화** | KDoc으로 즉시 문서 확인 |
| **일관성** | 애플리케이션 코드와 동일한 언어 |

### 1.3 Groovy vs Kotlin 비교

```groovy
// build.gradle (Groovy)
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.5'
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter'
}
```

```kotlin
// build.gradle.kts (Kotlin)
plugins {
    java
    id("org.springframework.boot") version "3.2.5"
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
}
```

---

## 2. 문법 차이

### 2.1 문자열

```groovy
// Groovy: 작은따옴표와 큰따옴표 모두 가능
implementation 'group:artifact:version'
implementation "group:artifact:$version"
```

```kotlin
// Kotlin: 큰따옴표만 사용
implementation("group:artifact:version")
implementation("group:artifact:$version")
```

### 2.2 함수 호출

```groovy
// Groovy: 괄호 생략 가능
apply plugin: 'java'
include 'app', 'lib'
```

```kotlin
// Kotlin: 괄호 필수
apply(plugin = "java")
include("app", "lib")
```

### 2.3 속성 할당

```groovy
// Groovy: = 생략 가능
group 'com.example'
version '1.0.0'
sourceCompatibility = '21'
```

```kotlin
// Kotlin: = 필수
group = "com.example"
version = "1.0.0"
java {
    sourceCompatibility = JavaVersion.VERSION_21
}
```

### 2.4 플러그인 선언

```groovy
// Groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.5'
}
```

```kotlin
// Kotlin
plugins {
    java
    id("org.springframework.boot") version "3.2.5"
}
```

---

## 3. 핵심 문법

### 3.1 람다와 수신 객체

```kotlin
// Gradle DSL은 수신 객체 지정 람다를 활용
tasks.register("hello") {
    // this: Task
    group = "custom"
    doLast {
        // this: Task
        println("Hello from ${this.name}")
    }
}

// 확장 함수
fun Task.configure(action: Task.() -> Unit) {
    action()
}
```

### 3.2 속성 위임

```kotlin
// by project: gradle.properties에서 읽기
val springBootVersion: String by project

// by extra: extra properties
extra["myKey"] = "myValue"
val myKey: String by extra

// by settings: settings.gradle.kts에서
// (settings.gradle.kts 내부에서만)
val version: String by settings
```

### 3.3 타입 안전 접근자

```kotlin
plugins {
    java  // 타입 안전 접근자 생성됨
}

// 자동 생성된 접근자
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

// tasks도 타입 안전 접근자 제공
tasks.compileJava {
    options.encoding = "UTF-8"
}
```

---

## 4. IDE 활용

### 4.1 자동완성

```kotlin
dependencies {
    // imp 입력 후 Tab → implementation 자동완성
    implementation("")
    //             ↑ 커서 위치에서 라이브러리 검색 가능
}

tasks {
    // 사용 가능한 모든 Task 자동완성
    test {
        // Test 타입의 모든 속성/메서드 자동완성
        useJUnitPlatform()
    }
}
```

### 4.2 네비게이션

```kotlin
plugins {
    java  // Ctrl+Click → Java 플러그인 소스로 이동
}

dependencies {
    implementation(project(":common"))
    // Ctrl+Click → common 프로젝트로 이동
}
```

### 4.3 Quick Documentation

```kotlin
tasks.register<Copy>("copyFiles") {
    // Copy 위에서 F1 또는 Ctrl+Q → 문서 표시
    from("src")
    into("dest")
}
```

### 4.4 리팩토링

```kotlin
// 변수명 변경 시 모든 참조 자동 업데이트
val myVersion = "1.0.0"  // Shift+F6로 이름 변경

dependencies {
    implementation("group:artifact:$myVersion")
}
```

---

## 5. 공통 패턴

### 5.1 조건부 로직

```kotlin
val isRelease = !version.toString().endsWith("-SNAPSHOT")

if (isRelease) {
    // 릴리스 빌드 설정
}

// when 표현식
val env = System.getenv("ENV") ?: "dev"
val profile = when (env) {
    "prod" -> "production"
    "staging" -> "staging"
    else -> "development"
}
```

### 5.2 컬렉션 처리

```kotlin
// 여러 의존성 추가
listOf(
    "org.springframework.boot:spring-boot-starter-web",
    "org.springframework.boot:spring-boot-starter-data-jpa",
    "org.springframework.boot:spring-boot-starter-security"
).forEach {
    dependencies.add("implementation", it)
}

// 조건부 의존성
if (project.hasProperty("includeMetrics")) {
    dependencies.add("implementation", "io.micrometer:micrometer-core")
}
```

### 5.3 파일 작업

```kotlin
// 파일 읽기
val config = file("config.properties")
if (config.exists()) {
    val props = java.util.Properties()
    props.load(config.inputStream())
}

// 파일 쓰기
tasks.register("generateConfig") {
    doLast {
        file("$buildDir/config.txt").writeText("version=$version")
    }
}
```

---

## 6. 실습 예제

### 6.1 기본 프로젝트

```kotlin
// build.gradle.kts
import org.jetbrains.kotlin.gradle.tasks.KotlinCompile

plugins {
    java
    kotlin("jvm") version "1.9.23"
}

group = "com.example"
version = "1.0.0"

repositories {
    mavenCentral()
}

dependencies {
    implementation(kotlin("stdlib"))
    testImplementation(kotlin("test"))
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

tasks.withType<KotlinCompile> {
    kotlinOptions {
        jvmTarget = "21"
        freeCompilerArgs = listOf("-Xjsr305=strict")
    }
}

tasks.test {
    useJUnitPlatform()
}
```

### 6.2 커스텀 Task

```kotlin
// 커스텀 Task 정의
abstract class GreetTask : DefaultTask() {
    @get:Input
    abstract val greeting: Property<String>

    @get:Input
    abstract val recipient: Property<String>

    @TaskAction
    fun greet() {
        println("${greeting.get()}, ${recipient.get()}!")
    }
}

// Task 등록
tasks.register<GreetTask>("greet") {
    greeting = "Hello"
    recipient = "Gradle"
}
```

---

## 정리

### 핵심 포인트

1. **Kotlin DSL 장점**
   - 타입 안전성
   - IDE 지원 (자동완성, 네비게이션)
   - 컴파일 타임 오류 검출

2. **주요 문법 차이**
   - 문자열: 큰따옴표만 사용
   - 함수 호출: 괄호 필수
   - 속성 할당: = 필수

3. **핵심 패턴**
   - 수신 객체 지정 람다
   - 속성 위임 (by project, by extra)
   - 타입 안전 접근자

---

## 연습 문제

1. Groovy DSL과 Kotlin DSL의 문법 차이 3가지를 설명하세요.

2. `by project` 위임의 역할을 설명하세요.

3. 타입 안전 접근자가 생성되는 시점은?

---

## 참고 자료

- [Gradle Kotlin DSL Primer](https://docs.gradle.org/current/userguide/kotlin_dsl.html)
- [Migrating to Kotlin DSL](https://docs.gradle.org/current/userguide/migrating_from_groovy_to_kotlin_dsl.html)

---

이전: [Chapter 10: Dependency Management](../part2-core-concepts/10-dependency-management.md) | 다음: [Chapter 12: Kotlin DSL Advanced](12-kotlin-dsl-advanced.md)
