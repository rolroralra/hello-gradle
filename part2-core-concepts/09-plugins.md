# Chapter 09: Plugins

> 플러그인 시스템 이해하기

## 학습 목표

- 플러그인의 개념과 종류를 이해한다
- Core 플러그인과 Community 플러그인을 구분한다
- 플러그인을 적용하는 다양한 방법을 익힌다
- pluginManagement로 버전을 관리할 수 있다

## 사전 요구사항

- Chapter 08 완료
- Task에 대한 기본 이해

---

## 1. 플러그인이란?

### 1.1 정의

**플러그인**은 재사용 가능한 빌드 로직의 모음입니다. 플러그인을 적용하면 Task, Configuration, Convention 등이 프로젝트에 추가됩니다.

```kotlin
plugins {
    java  // Java 플러그인 적용
}

// java 플러그인이 추가하는 것들:
// - Task: compileJava, test, jar, javadoc 등
// - Configuration: implementation, testImplementation 등
// - Convention: src/main/java, src/test/java 등
```

### 1.2 플러그인이 제공하는 것

| 항목 | 설명 | 예시 |
|-----|------|------|
| **Task** | 빌드 작업 | compileJava, test |
| **Configuration** | 의존성 구성 | implementation, api |
| **Convention** | 기본 설정 | 소스 디렉토리 구조 |
| **Extension** | 설정 블록 | java { }, application { } |

---

## 2. 플러그인 종류

### 2.1 Core 플러그인

Gradle에 내장된 플러그인으로 버전 지정이 필요 없습니다.

```kotlin
plugins {
    // Core 플러그인 (버전 불필요)
    java
    `java-library`
    application
    `maven-publish`
    signing
    jacoco
}
```

### 2.2 주요 Core 플러그인

| 플러그인 | ID | 용도 |
|--------|-----|------|
| Java | `java` | Java 프로젝트 빌드 |
| Java Library | `java-library` | 라이브러리 프로젝트 |
| Application | `application` | 실행 가능한 애플리케이션 |
| Maven Publish | `maven-publish` | Maven 저장소 배포 |
| Signing | `signing` | 아티팩트 서명 |
| JaCoCo | `jacoco` | 코드 커버리지 |

### 2.3 Community 플러그인

외부에서 제공하는 플러그인으로 버전 지정이 필수입니다.

```kotlin
plugins {
    // Community 플러그인 (버전 필수)
    id("org.springframework.boot") version "3.2.5"
    id("io.spring.dependency-management") version "1.1.4"
    id("org.jetbrains.kotlin.jvm") version "1.9.23"
    id("com.google.cloud.tools.jib") version "3.4.0"
}
```

---

## 3. 플러그인 적용 방법

### 3.1 plugins 블록 (권장)

```kotlin
plugins {
    // Core 플러그인
    java

    // Community 플러그인
    id("org.springframework.boot") version "3.2.5"

    // Kotlin 플러그인 (단축형)
    kotlin("jvm") version "1.9.23"
}
```

### 3.2 apply() 함수 (레거시)

```kotlin
// buildscript 블록 필요
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:3.2.5")
    }
}

// apply로 적용
apply(plugin = "org.springframework.boot")
apply(plugin = "java")
```

### 3.3 subprojects에서 적용

```kotlin
// 루트 build.gradle.kts
plugins {
    java apply false
    id("org.springframework.boot") version "3.2.5" apply false
}

// 서브 프로젝트 build.gradle.kts
plugins {
    java
    id("org.springframework.boot")  // 버전 생략
}

// 또는 루트에서 subprojects에 적용
subprojects {
    apply(plugin = "java")
    apply(plugin = "org.springframework.boot")
}
```

---

## 4. pluginManagement

### 4.1 기본 설정

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        gradlePluginPortal()  // 기본 플러그인 저장소
        mavenCentral()
        maven { url = uri("https://repo.spring.io/milestone") }
    }
}
```

### 4.2 버전 중앙 관리

```kotlin
// settings.gradle.kts
pluginManagement {
    val springBootVersion: String by settings
    val kotlinVersion: String by settings

    plugins {
        id("org.springframework.boot") version springBootVersion
        id("org.jetbrains.kotlin.jvm") version kotlinVersion
    }
}

// gradle.properties
springBootVersion=3.2.5
kotlinVersion=1.9.23

// build.gradle.kts (버전 생략 가능)
plugins {
    id("org.springframework.boot")
    id("org.jetbrains.kotlin.jvm")
}
```

### 4.3 resolutionStrategy

```kotlin
// settings.gradle.kts
pluginManagement {
    val springBootVersion: String by settings
    val springDependencyManagementVersion: String by settings

    resolutionStrategy {
        eachPlugin {
            when (requested.id.id) {
                "org.springframework.boot" -> useVersion(springBootVersion)
                "io.spring.dependency-management" -> useVersion(springDependencyManagementVersion)
            }
        }
    }
}
```

---

## 5. 주요 플러그인 상세

### 5.1 Java 플러그인

```kotlin
plugins {
    java
}

java {
    // Java 버전 설정
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }

    // 소스/Javadoc JAR 생성
    withSourcesJar()
    withJavadocJar()
}

// 추가되는 Task
// - compileJava, compileTestJava
// - processResources, processTestResources
// - classes, testClasses
// - jar, javadoc
// - test, check, build
```

### 5.2 Java Library 플러그인

```kotlin
plugins {
    `java-library`
}

// api Configuration 추가
dependencies {
    api("org.springframework:spring-core")  // 전이 의존성 노출
    implementation("com.google.guava:guava")  // 내부용
}
```

### 5.3 Application 플러그인

```kotlin
plugins {
    application
}

application {
    mainClass = "com.example.Main"

    // JVM 인자
    applicationDefaultJvmArgs = listOf("-Xmx512m")
}

// 추가되는 Task
// - run: 애플리케이션 실행
// - distZip, distTar: 배포판 생성
// - startScripts: 실행 스크립트 생성
```

### 5.4 Spring Boot 플러그인

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.2.5"
    id("io.spring.dependency-management") version "1.1.4"
}

// Spring Boot 설정
springBoot {
    mainClass = "com.example.Application"
}

// 추가되는 Task
// - bootRun: 애플리케이션 실행
// - bootJar: 실행 가능한 JAR 생성
// - bootBuildImage: Docker 이미지 생성
```

---

## 6. 플러그인 Extension

### 6.1 Extension이란?

플러그인이 제공하는 설정 블록입니다.

```kotlin
// java 플러그인의 Extension
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

// application 플러그인의 Extension
application {
    mainClass = "com.example.Main"
}

// spring boot 플러그인의 Extension
springBoot {
    mainClass = "com.example.Application"
    buildInfo()
}
```

### 6.2 Extension 접근

```kotlin
// configure 블록으로 접근
configure<JavaPluginExtension> {
    sourceCompatibility = JavaVersion.VERSION_21
}

// extensions로 직접 접근
val java = extensions.getByType<JavaPluginExtension>()
java.sourceCompatibility = JavaVersion.VERSION_21
```

---

## 7. 실습: settlement 플러그인 분석

### 7.1 settings.gradle.kts

```kotlin
// settings.gradle.kts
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
```

### 7.2 루트 build.gradle.kts

```kotlin
plugins {
    java
    id("org.jetbrains.kotlin.jvm") version "1.9.23"
    id("io.spring.dependency-management")
    id("org.springframework.boot")
}

subprojects {
    if (project.childProjects.isNotEmpty()) {
        return@subprojects
    }

    // 동적 플러그인 적용
    apply(plugin = "java")
    apply(plugin = "org.springframework.boot")
    apply(plugin = "io.spring.dependency-management")
    apply(plugin = "org.jetbrains.kotlin.jvm")

    // ...
}
```

### 7.3 서브 프로젝트별 플러그인

```kotlin
// settlement-api/build.gradle.kts
// 추가 플러그인 없이 루트에서 적용된 플러그인 사용

// bootJar 활성화 (실행 가능한 애플리케이션)
tasks.bootJar {
    enabled = true
}

tasks.named<org.springframework.boot.gradle.tasks.bundling.BootBuildImage>("bootBuildImage") {
    imageName = "com.kakaopay.settlement/settlement-api"
}
```

---

## 8. 플러그인 검색 및 문서

### 8.1 Gradle Plugin Portal

[plugins.gradle.org](https://plugins.gradle.org)에서 플러그인을 검색할 수 있습니다.

### 8.2 플러그인 정보 확인

```bash
# 적용된 플러그인 목록
./gradlew buildEnvironment

# 특정 플러그인이 추가한 Task
./gradlew tasks --all
```

### 8.3 주요 플러그인 문서

| 플러그인 | 문서 |
|---------|------|
| Java | [Gradle Java Plugin](https://docs.gradle.org/current/userguide/java_plugin.html) |
| Spring Boot | [Spring Boot Gradle Plugin](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/htmlsingle/) |
| Kotlin | [Kotlin Gradle Plugin](https://kotlinlang.org/docs/gradle.html) |

---

## 정리

### 핵심 포인트

1. **플러그인 종류**
   - Core: Gradle 내장, 버전 불필요
   - Community: 외부 제공, 버전 필수

2. **적용 방법**
   - plugins 블록 권장
   - pluginManagement로 버전 중앙 관리

3. **주요 플러그인**
   - java: Java 프로젝트 기본
   - java-library: 라이브러리용 (api 제공)
   - application: 실행 가능한 앱
   - spring-boot: Spring Boot 지원

### 다음 단계

다음 챕터에서는 의존성 관리를 심층적으로 학습합니다.

---

## 연습 문제

1. Core 플러그인과 Community 플러그인의 차이점을 설명하세요.

2. `java`와 `java-library` 플러그인의 차이점은?

3. pluginManagement에서 resolutionStrategy를 사용하는 이유는?

4. `apply false`를 사용하는 이유와 상황을 설명하세요.

---

## 참고 자료

- [Using Gradle Plugins](https://docs.gradle.org/current/userguide/plugins.html)
- [Gradle Plugin Portal](https://plugins.gradle.org/)
- [Spring Boot Gradle Plugin](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/htmlsingle/)

---

이전: [Chapter 08: Tasks](08-tasks.md) | 다음: [Chapter 10: Dependency Management](10-dependency-management.md)
