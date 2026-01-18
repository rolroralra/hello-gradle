# Chapter 17: Convention Plugins

> Convention Plugin으로 중복 제거

## 학습 목표

- Convention Plugin의 개념을 이해한다
- buildSrc를 활용하는 방법을 익힌다
- Precompiled Script Plugin을 작성할 수 있다
- 플러그인 조합 전략을 파악한다

## 사전 요구사항

- Chapter 16 완료
- 플러그인 기본 이해

---

## 1. Convention Plugin이란?

### 1.1 정의

**Convention Plugin**은 프로젝트의 공통 설정을 재사용 가능한 플러그인으로 추출한 것입니다.

### 1.2 문제 상황

```kotlin
// 중복되는 설정이 모든 모듈에 반복됨

// app/build.gradle.kts
plugins {
    java
    id("org.springframework.boot")
}
java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }
tasks.test { useJUnitPlatform() }

// core/build.gradle.kts
plugins {
    java
    id("org.springframework.boot")
}
java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }
tasks.test { useJUnitPlatform() }

// 모든 모듈에서 동일한 패턴 반복...
```

### 1.3 해결: Convention Plugin

```kotlin
// Convention Plugin 적용 후

// app/build.gradle.kts
plugins {
    id("my-java-conventions")
}

// core/build.gradle.kts
plugins {
    id("my-java-conventions")
}
```

---

## 2. buildSrc

### 2.1 buildSrc란?

`buildSrc`는 빌드 로직을 위한 특별한 디렉토리입니다. 자동으로 컴파일되어 빌드 스크립트에서 사용 가능합니다.

### 2.2 디렉토리 구조

```
my-project/
├── buildSrc/
│   ├── build.gradle.kts           # buildSrc 빌드 설정
│   └── src/main/kotlin/
│       ├── java-conventions.gradle.kts    # Convention Plugin
│       └── Versions.kt                    # 버전 상수
├── settings.gradle.kts
├── build.gradle.kts
└── app/
    └── build.gradle.kts
```

### 2.3 buildSrc/build.gradle.kts

```kotlin
// buildSrc/build.gradle.kts
plugins {
    `kotlin-dsl`
}

repositories {
    gradlePluginPortal()
    mavenCentral()
}

dependencies {
    // 사용할 플러그인들의 의존성
    implementation("org.springframework.boot:spring-boot-gradle-plugin:3.2.5")
    implementation("io.spring.dependency-management:io.spring.dependency-management.gradle.plugin:1.1.4")
}
```

---

## 3. Precompiled Script Plugin

### 3.1 작성

```kotlin
// buildSrc/src/main/kotlin/java-conventions.gradle.kts

plugins {
    java
}

group = "com.example"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

### 3.2 사용

```kotlin
// app/build.gradle.kts
plugins {
    id("java-conventions")  // 파일명이 플러그인 ID가 됨
}

// 추가 설정만 작성
dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
}
```

### 3.3 플러그인 ID 규칙

| 파일명 | 플러그인 ID |
|--------|------------|
| `java-conventions.gradle.kts` | `java-conventions` |
| `spring-boot-conventions.gradle.kts` | `spring-boot-conventions` |
| `com.example.my-plugin.gradle.kts` | `com.example.my-plugin` |

---

## 4. 플러그인 조합

### 4.1 계층적 플러그인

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

// buildSrc/src/main/kotlin/spring-boot-conventions.gradle.kts
plugins {
    id("java-conventions")  // 다른 Convention Plugin 적용
    id("org.springframework.boot")
    id("io.spring.dependency-management")
}

tasks.bootJar {
    enabled = false
}

// buildSrc/src/main/kotlin/spring-boot-application.gradle.kts
plugins {
    id("spring-boot-conventions")
}

tasks.bootJar {
    enabled = true
}
```

### 4.2 사용 예시

```kotlin
// library/build.gradle.kts (라이브러리 모듈)
plugins {
    id("spring-boot-conventions")
}

// app/build.gradle.kts (실행 가능한 애플리케이션)
plugins {
    id("spring-boot-application")
}
```

---

## 5. 버전 중앙 관리

### 5.1 Versions 객체

```kotlin
// buildSrc/src/main/kotlin/Versions.kt
object Versions {
    const val java = "21"
    const val springBoot = "3.2.5"
    const val kotlin = "1.9.23"
    const val junit = "5.10.0"
    const val testContainers = "1.19.8"
}

object Libs {
    const val springBootStarter = "org.springframework.boot:spring-boot-starter:${Versions.springBoot}"
    const val springBootStarterTest = "org.springframework.boot:spring-boot-starter-test:${Versions.springBoot}"
    const val junit = "org.junit.jupiter:junit-jupiter:${Versions.junit}"
}
```

### 5.2 Convention Plugin에서 사용

```kotlin
// buildSrc/src/main/kotlin/java-conventions.gradle.kts
plugins {
    java
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(Versions.java.toInt())
    }
}

dependencies {
    testImplementation(Libs.junit)
}
```

---

## 6. 실습: Convention Plugin 만들기

### 6.1 프로젝트 구조

```
my-project/
├── buildSrc/
│   ├── build.gradle.kts
│   └── src/main/kotlin/
│       ├── Versions.kt
│       ├── java-conventions.gradle.kts
│       └── spring-boot-conventions.gradle.kts
├── settings.gradle.kts
├── app/
│   └── build.gradle.kts
└── lib/
    └── build.gradle.kts
```

### 6.2 buildSrc 설정

```kotlin
// buildSrc/build.gradle.kts
plugins {
    `kotlin-dsl`
}

repositories {
    gradlePluginPortal()
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-gradle-plugin:3.2.5")
}
```

### 6.3 Convention Plugins

```kotlin
// buildSrc/src/main/kotlin/java-conventions.gradle.kts
plugins {
    java
}

group = "com.example"
version = "1.0.0"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

tasks.withType<Test> {
    useJUnitPlatform()
}

// buildSrc/src/main/kotlin/spring-boot-conventions.gradle.kts
plugins {
    id("java-conventions")
    id("org.springframework.boot")
}

dependencies {
    "implementation"("org.springframework.boot:spring-boot-starter")
    "testImplementation"("org.springframework.boot:spring-boot-starter-test")
}
```

### 6.4 모듈에서 사용

```kotlin
// app/build.gradle.kts
plugins {
    id("spring-boot-conventions")
}

dependencies {
    implementation(project(":lib"))
}

// lib/build.gradle.kts
plugins {
    id("java-conventions")
}
```

---

## 7. settlement에서의 적용

settlement 프로젝트는 루트 build.gradle.kts에서 subprojects 블록을 사용합니다:

```kotlin
// build.gradle.kts (루트)
subprojects {
    if (project.childProjects.isNotEmpty()) {
        return@subprojects
    }

    apply(plugin = "java")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")

    dependencies {
        "compileOnly"("org.projectlombok:lombok")
        "implementation"("org.apache.commons:commons-lang3:${apacheCommonsLang3Version}")
        // ...
    }
}
```

Convention Plugin으로 리팩토링하면:

```kotlin
// buildSrc/src/main/kotlin/settlement-conventions.gradle.kts
plugins {
    java
    id("org.springframework.boot")
    id("io.spring.dependency-management")
}

dependencies {
    "compileOnly"("org.projectlombok:lombok")
    "annotationProcessor"("org.projectlombok:lombok")
    // ...
}

// 각 모듈에서
plugins {
    id("settlement-conventions")
}
```

---

## 정리

### 핵심 포인트

1. **Convention Plugin**
   - 공통 설정을 플러그인으로 추출
   - 중복 제거, 일관성 유지

2. **buildSrc**
   - 빌드 로직 전용 디렉토리
   - 자동 컴파일 및 클래스패스 추가

3. **Precompiled Script Plugin**
   - .gradle.kts 파일로 간단히 작성
   - 파일명 = 플러그인 ID

4. **플러그인 조합**
   - 계층적으로 조합 가능
   - 역할별 분리

---

## 연습 문제

1. buildSrc의 역할과 장점을 설명하세요.

2. Precompiled Script Plugin의 ID는 어떻게 결정되나요?

3. Convention Plugin을 계층적으로 조합하는 이유는?

---

## 참고 자료

- [Sharing Build Logic](https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html)
- [Developing Custom Plugins](https://docs.gradle.org/current/userguide/custom_plugins.html)
- [Precompiled Script Plugins](https://docs.gradle.org/current/userguide/implementing_gradle_plugins_precompiled.html)

---

이전: [Chapter 16: Module Dependencies](16-module-dependencies.md) | 다음: [Chapter 18: Shared Build Logic](18-shared-build-logic.md)
