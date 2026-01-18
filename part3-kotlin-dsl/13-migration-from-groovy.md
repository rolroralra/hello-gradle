# Chapter 13: Migration from Groovy

> Groovy에서 Kotlin으로 마이그레이션

## 학습 목표

- Groovy에서 Kotlin DSL로 마이그레이션하는 방법을 이해한다
- 주요 문법 변환 규칙을 파악한다
- 단계별 마이그레이션 전략을 수립할 수 있다
- 흔한 마이그레이션 이슈를 해결할 수 있다

## 사전 요구사항

- Chapter 12 완료
- Groovy DSL 기본 이해

---

## 1. 마이그레이션 개요

### 1.1 마이그레이션 순서

```
┌─────────────────────────────────────────────────────────────────┐
│                    마이그레이션 권장 순서                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. settings.gradle → settings.gradle.kts                     │
│          ↓                                                      │
│   2. gradle.properties (변경 없음)                              │
│          ↓                                                      │
│   3. 루트 build.gradle → build.gradle.kts                      │
│          ↓                                                      │
│   4. 서브 프로젝트 build.gradle → build.gradle.kts             │
│          ↓                                                      │
│   5. buildSrc (있는 경우)                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 파일 확장자 변경

| Groovy | Kotlin |
|--------|--------|
| `build.gradle` | `build.gradle.kts` |
| `settings.gradle` | `settings.gradle.kts` |
| `*.gradle` | `*.gradle.kts` |

---

## 2. 문법 변환 가이드

### 2.1 기본 문법

| Groovy | Kotlin |
|--------|--------|
| `'string'` | `"string"` |
| `property value` | `property = value` |
| `method arg` | `method(arg)` |
| `def x = 1` | `val x = 1` |

### 2.2 plugins 블록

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

### 2.3 dependencies 블록

```groovy
// Groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter'
    implementation "com.example:lib:$version"
    testImplementation 'org.junit.jupiter:junit-jupiter'
}
```

```kotlin
// Kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
    implementation("com.example:lib:$version")
    testImplementation("org.junit.jupiter:junit-jupiter")
}
```

### 2.4 repositories 블록

```groovy
// Groovy
repositories {
    mavenCentral()
    maven { url 'https://repo.example.com' }
}
```

```kotlin
// Kotlin
repositories {
    mavenCentral()
    maven { url = uri("https://repo.example.com") }
}
```

### 2.5 tasks 구성

```groovy
// Groovy
task hello {
    doLast {
        println 'Hello'
    }
}

compileJava {
    options.encoding = 'UTF-8'
}
```

```kotlin
// Kotlin
tasks.register("hello") {
    doLast {
        println("Hello")
    }
}

tasks.compileJava {
    options.encoding = "UTF-8"
}
```

### 2.6 속성 접근

```groovy
// Groovy
ext {
    springVersion = '6.1.0'
}

sourceCompatibility = '21'
version = '1.0.0'
```

```kotlin
// Kotlin
extra["springVersion"] = "6.1.0"
val springVersion: String by extra

java {
    sourceCompatibility = JavaVersion.VERSION_21
}
version = "1.0.0"
```

---

## 3. 복잡한 변환

### 3.1 조건문

```groovy
// Groovy
if (project.hasProperty('release')) {
    version = '1.0.0'
} else {
    version = '1.0.0-SNAPSHOT'
}
```

```kotlin
// Kotlin
version = if (project.hasProperty("release")) {
    "1.0.0"
} else {
    "1.0.0-SNAPSHOT"
}
```

### 3.2 클로저 vs 람다

```groovy
// Groovy (클로저)
tasks.withType(JavaCompile) {
    options.encoding = 'UTF-8'
}
```

```kotlin
// Kotlin (람다)
tasks.withType<JavaCompile> {
    options.encoding = "UTF-8"
}
```

### 3.3 subprojects/allprojects

```groovy
// Groovy
allprojects {
    repositories {
        mavenCentral()
    }
}

subprojects {
    apply plugin: 'java'
}
```

```kotlin
// Kotlin
allprojects {
    repositories {
        mavenCentral()
    }
}

subprojects {
    apply(plugin = "java")
}
```

### 3.4 configurations

```groovy
// Groovy
configurations {
    compileOnly.extendsFrom annotationProcessor
}
```

```kotlin
// Kotlin
configurations {
    compileOnly {
        extendsFrom(configurations.annotationProcessor.get())
    }
}
```

---

## 4. 실전 변환 예제

### 4.1 settings.gradle

**Before (Groovy):**
```groovy
rootProject.name = 'my-project'
include 'app', 'lib'

pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

**After (Kotlin):**
```kotlin
rootProject.name = "my-project"
include("app", "lib")

pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

### 4.2 build.gradle (Spring Boot)

**Before (Groovy):**
```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.5'
    id 'io.spring.dependency-management' version '1.1.4'
}

group = 'com.example'
version = '1.0.0'
sourceCompatibility = '21'

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

test {
    useJUnitPlatform()
}
```

**After (Kotlin):**
```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.2.5"
    id("io.spring.dependency-management") version "1.1.4"
}

group = "com.example"
version = "1.0.0"

java {
    sourceCompatibility = JavaVersion.VERSION_21
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    compileOnly("org.projectlombok:lombok")
    annotationProcessor("org.projectlombok:lombok")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.test {
    useJUnitPlatform()
}
```

---

## 5. 흔한 이슈와 해결

### 5.1 접근자 없음

**문제:**
```kotlin
// Error: Unresolved reference: java
java {
    sourceCompatibility = JavaVersion.VERSION_21
}
```

**해결:**
```kotlin
// plugins 블록에서 java 플러그인 적용 확인
plugins {
    java  // 이게 있어야 java {} 접근자 생성됨
}

// 또는 configure 사용
configure<JavaPluginExtension> {
    sourceCompatibility = JavaVersion.VERSION_21
}
```

### 5.2 타입 불일치

**문제:**
```kotlin
// Error: Type mismatch
version = 1.0  // Double
```

**해결:**
```kotlin
version = "1.0"  // String으로
```

### 5.3 Property 접근

**문제:**
```kotlin
// Error: Unresolved reference
println springVersion
```

**해결:**
```kotlin
val springVersion: String by project
// 또는
val springVersion = project.property("springVersion") as String
```

### 5.4 Task 타입

**문제:**
```kotlin
// Groovy 스타일 - Kotlin에서 동작 안 함
compileJava.options.encoding = "UTF-8"
```

**해결:**
```kotlin
tasks.compileJava {
    options.encoding = "UTF-8"
}
// 또는
tasks.named<JavaCompile>("compileJava") {
    options.encoding = "UTF-8"
}
```

---

## 6. 점진적 마이그레이션

### 6.1 혼합 사용

Gradle은 Groovy와 Kotlin 스크립트를 혼합 사용할 수 있습니다:

```
project/
├── settings.gradle.kts    # Kotlin
├── build.gradle           # Groovy (아직 마이그레이션 안 함)
└── app/
    └── build.gradle.kts   # Kotlin
```

### 6.2 단계별 전환

1. **1단계**: settings.gradle.kts 변환
2. **2단계**: 루트 build.gradle.kts 변환
3. **3단계**: 간단한 서브 프로젝트부터 변환
4. **4단계**: 복잡한 서브 프로젝트 변환
5. **5단계**: buildSrc 변환

### 6.3 검증

```bash
# 각 단계마다 빌드 확인
./gradlew build

# 전체 Task 확인
./gradlew tasks --all
```

---

## 7. 마이그레이션 체크리스트

```markdown
## 마이그레이션 체크리스트

### 파일 변환
- [ ] settings.gradle → settings.gradle.kts
- [ ] build.gradle → build.gradle.kts (루트)
- [ ] build.gradle → build.gradle.kts (서브 프로젝트)

### 문법 변환
- [ ] 문자열: 작은따옴표 → 큰따옴표
- [ ] 함수 호출: 괄호 추가
- [ ] 속성 할당: = 추가
- [ ] 클로저: 람다로 변환
- [ ] 타입 지정: 제네릭 문법 사용

### 검증
- [ ] ./gradlew build 성공
- [ ] ./gradlew test 성공
- [ ] IDE에서 오류 없음
- [ ] 자동완성 동작 확인
```

---

## 정리

### 핵심 포인트

1. **파일 확장자**: `.gradle` → `.gradle.kts`

2. **주요 문법 변환**
   - 문자열: 큰따옴표
   - 함수 호출: 괄호 필수
   - 속성: = 필수
   - 타입: 제네릭 문법

3. **점진적 마이그레이션**
   - 혼합 사용 가능
   - 단계별 검증 중요

### Part 3 완료

Part 3에서 Kotlin DSL을 학습했습니다:
- Kotlin DSL 기본 문법
- 고급 패턴 (Provider API, Type-safe accessors)
- Groovy에서 마이그레이션

---

## 참고 자료

- [Migrating from Groovy to Kotlin DSL](https://docs.gradle.org/current/userguide/migrating_from_groovy_to_kotlin_dsl.html)
- [Kotlin DSL Samples](https://github.com/gradle/kotlin-dsl-samples)

---

이전: [Chapter 12: Kotlin DSL Advanced](12-kotlin-dsl-advanced.md) | 다음: [Part 4: Multi-Module](../part4-multi-module/14-multi-module-intro.md)
