# Chapter 01: Introduction

> Gradle이란 무엇이며, 왜 사용해야 하는가

## 학습 목표

- 빌드 도구의 필요성을 이해한다
- Gradle의 탄생 배경과 특징을 파악한다
- Maven과 Gradle의 차이점을 이해한다
- Gradle 사용 사례를 살펴본다

## 사전 요구사항

- Java 기본 문법 이해
- 소프트웨어 개발 프로세스에 대한 기본 지식

---

## 1. 빌드 도구란?

### 1.1 빌드의 의미

**빌드(Build)**란 소스 코드를 실행 가능한 소프트웨어 산출물로 변환하는 과정입니다.

```
소스 코드 (.java) → 컴파일 → 바이트코드 (.class) → 패키징 → JAR/WAR
```

### 1.2 빌드 도구가 하는 일

빌드 도구는 다음과 같은 작업을 자동화합니다:

| 작업 | 설명 |
|-----|------|
| **컴파일** | 소스 코드를 바이트코드로 변환 |
| **테스트** | 단위 테스트 및 통합 테스트 실행 |
| **패키징** | JAR, WAR 등의 아카이브 파일 생성 |
| **의존성 관리** | 외부 라이브러리 다운로드 및 관리 |
| **배포** | 산출물을 서버나 저장소에 배포 |
| **문서화** | JavaDoc 등의 문서 생성 |

### 1.3 빌드 도구의 발전

```
┌─────────────────────────────────────────────────────────────────┐
│                     빌드 도구의 역사                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   2000년          2004년          2007년          2012년        │
│     │               │               │               │          │
│   ┌─▼─┐          ┌──▼──┐         ┌──▼──┐         ┌──▼──┐      │
│   │Ant│    →     │Maven│    →    │Maven│    →    │Gradle│     │
│   │   │          │ 1.0 │         │ 2.0 │         │ 1.0 │      │
│   └───┘          └─────┘         └─────┘         └─────┘      │
│     │               │               │               │          │
│   XML 기반       Convention      의존성 관리      유연성 +     │
│   절차적         over Config     개선             성능         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Gradle이란?

### 2.1 Gradle 소개

**Gradle**은 2012년에 출시된 오픈 소스 빌드 자동화 도구입니다.

> "Gradle is an open-source build automation tool focused on flexibility and performance."
> — Gradle 공식 문서

### 2.2 Gradle의 핵심 철학

1. **유연성 (Flexibility)**
   - 프로그래밍 가능한 빌드 스크립트
   - 다양한 프로젝트 구조 지원
   - 커스터마이징 용이

2. **성능 (Performance)**
   - 증분 빌드 (Incremental Build)
   - 빌드 캐시 (Build Cache)
   - 병렬 실행 (Parallel Execution)
   - Gradle Daemon

3. **확장성 (Extensibility)**
   - 풍부한 플러그인 생태계
   - 커스텀 플러그인 작성 용이
   - 다양한 언어/플랫폼 지원

### 2.3 Gradle의 특징

#### 프로그래밍 가능한 빌드 스크립트

Gradle은 **Groovy** 또는 **Kotlin**으로 빌드 스크립트를 작성합니다.

```kotlin
// build.gradle.kts (Kotlin DSL)
tasks.register("hello") {
    doLast {
        val greeting = if (project.hasProperty("name")) {
            "Hello, ${project.property("name")}!"
        } else {
            "Hello, World!"
        }
        println(greeting)
    }
}
```

XML과 달리 조건문, 반복문, 함수 등 프로그래밍 언어의 모든 기능을 사용할 수 있습니다.

#### 증분 빌드 (Incremental Build)

변경된 파일만 다시 빌드하여 빌드 시간을 단축합니다.

```
첫 번째 빌드: 전체 소스 컴파일 (30초)
두 번째 빌드: 변경된 파일만 컴파일 (2초) ← 증분 빌드
```

#### Convention over Configuration

기본적인 규칙을 따르면 설정이 거의 필요 없습니다.

```kotlin
plugins {
    java  // 이것만으로 Java 프로젝트 빌드 가능
}

// src/main/java 에 소스 코드
// src/test/java 에 테스트 코드
// 라는 규칙을 따르면 추가 설정 불필요
```

---

## 3. Maven vs Gradle

### 3.1 비교표

| 항목 | Maven | Gradle |
|-----|-------|--------|
| 설정 파일 | XML (pom.xml) | Groovy/Kotlin DSL |
| 빌드 속도 | 상대적으로 느림 | 빠름 (캐싱, 증분 빌드) |
| 유연성 | 제한적 | 높음 |
| 학습 곡선 | 낮음 | 중간 |
| 플러그인 | 많음 (오래된 생태계) | 많음 (활발한 생태계) |
| 멀티 모듈 | 지원 | 더 유연하게 지원 |
| IDE 지원 | 우수 | 우수 |

### 3.2 빌드 스크립트 비교

**Maven (pom.xml)**
```xml
<project>
    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>3.2.5</version>
        </dependency>
    </dependencies>
</project>
```

**Gradle (build.gradle.kts)**
```kotlin
plugins {
    java
}

group = "com.example"
version = "1.0.0"

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web:3.2.5")
}
```

### 3.3 빌드 성능 비교

Gradle은 다음 기능으로 빌드 성능을 크게 향상시킵니다:

```
┌─────────────────────────────────────────────────────────────────┐
│                     Gradle 성능 최적화                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────┐                                          │
│  │  Gradle Daemon   │ → JVM 재사용으로 시작 시간 단축           │
│  └──────────────────┘                                          │
│            │                                                    │
│            ▼                                                    │
│  ┌──────────────────┐                                          │
│  │ Incremental Build│ → 변경된 부분만 빌드                      │
│  └──────────────────┘                                          │
│            │                                                    │
│            ▼                                                    │
│  ┌──────────────────┐                                          │
│  │   Build Cache    │ → 이전 빌드 결과 재사용                   │
│  └──────────────────┘                                          │
│            │                                                    │
│            ▼                                                    │
│  ┌──────────────────┐                                          │
│  │ Parallel Execution│ → 독립적인 태스크 병렬 실행              │
│  └──────────────────┘                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.4 언제 무엇을 선택할까?

**Maven을 선택하는 경우**
- 팀이 이미 Maven에 익숙한 경우
- 단순한 프로젝트 구조
- 표준적인 빌드 프로세스만 필요

**Gradle을 선택하는 경우**
- 복잡한 빌드 로직이 필요한 경우
- 멀티 모듈 프로젝트
- 빌드 성능이 중요한 경우
- Android 개발 (Gradle 필수)
- 커스텀 빌드 작업이 많은 경우

---

## 4. Gradle 사용 사례

### 4.1 주요 사용처

| 분야 | 사용 예 |
|-----|--------|
| **Android** | Android Studio의 기본 빌드 도구 |
| **Spring Boot** | Spring Initializr에서 기본 선택 가능 |
| **대규모 프로젝트** | Netflix, LinkedIn 등에서 사용 |
| **멀티 플랫폼** | Kotlin Multiplatform 프로젝트 |

### 4.2 실제 프로젝트 예시 - settlement

이 교재에서 사용하는 settlement 프로젝트는 다음과 같은 구조입니다:

```kotlin
// settings.gradle.kts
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
```

7개의 서브 모듈로 구성된 멀티 모듈 프로젝트로, Gradle의 유연성과 확장성을 잘 보여주는 예시입니다.

---

## 5. Gradle의 구성 요소

### 5.1 핵심 파일

| 파일 | 역할 |
|-----|------|
| `settings.gradle.kts` | 프로젝트 설정, 서브 모듈 정의 |
| `build.gradle.kts` | 빌드 스크립트, 플러그인/의존성 정의 |
| `gradle.properties` | 프로젝트 속성 정의 |
| `gradle/wrapper/*` | Gradle Wrapper 파일 |

### 5.2 디렉토리 구조

```
my-project/
├── build.gradle.kts          # 빌드 스크립트
├── settings.gradle.kts       # 프로젝트 설정
├── gradle.properties         # 속성 파일
├── gradlew                   # Unix 실행 스크립트
├── gradlew.bat               # Windows 실행 스크립트
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── src/
│   ├── main/
│   │   ├── java/             # Java 소스
│   │   └── resources/        # 리소스 파일
│   └── test/
│       ├── java/             # 테스트 소스
│       └── resources/        # 테스트 리소스
└── build/                    # 빌드 산출물 (자동 생성)
```

---

## 정리

### 핵심 포인트

1. **Gradle은 유연하고 빠른 빌드 도구**
   - 프로그래밍 가능한 빌드 스크립트
   - 증분 빌드와 캐싱으로 빠른 빌드 속도

2. **Kotlin DSL 사용**
   - 타입 안전성
   - IDE 자동완성 지원
   - 컴파일 타임 오류 검출

3. **멀티 모듈 프로젝트에 강점**
   - 유연한 프로젝트 구조
   - 모듈 간 의존성 관리
   - 공통 빌드 로직 추출

### 다음 단계

다음 챕터에서는 Gradle을 설치하고 Gradle Wrapper에 대해 학습합니다.

---

## 연습 문제

1. Maven과 Gradle의 주요 차이점 3가지를 설명하세요.

2. Gradle이 Maven보다 빠른 이유를 설명하세요.

3. 다음 중 Gradle 프로젝트의 필수 파일이 아닌 것은?
   - a) build.gradle.kts
   - b) settings.gradle.kts
   - c) pom.xml
   - d) gradlew

---

## 참고 자료

- [Gradle 공식 문서 - What is Gradle?](https://docs.gradle.org/current/userguide/what_is_gradle.html)
- [Gradle vs Maven Comparison](https://gradle.org/maven-vs-gradle/)
- [Gradle Performance](https://gradle.org/gradle-vs-maven-performance/)

---

이전: [Overview](../README.md) | 다음: [Chapter 02: Installation & Wrapper](02-installation-and-wrapper.md)
