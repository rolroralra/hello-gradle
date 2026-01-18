# Chapter 25: Exercises

> 챕터별 연습 문제와 해답

## 학습 목표

- 각 챕터에서 학습한 내용을 복습한다
- 실제 문제를 통해 이해도를 확인한다
- 해답과 비교하여 학습을 완성한다

---

## Part 1: Gradle 기초

### Chapter 1: Introduction

**Q1.** Gradle과 Maven의 주요 차이점 3가지를 설명하세요.

<details>
<summary>해답</summary>

1. **빌드 스크립트 언어**: Maven은 XML, Gradle은 Groovy/Kotlin DSL
2. **빌드 성능**: Gradle은 Incremental Build, Build Cache, Daemon으로 더 빠름
3. **유연성**: Gradle은 프로그래밍 언어로 커스텀 로직 작성 용이

</details>

---

**Q2.** Gradle의 핵심 개념 3가지(Project, Task, Plugin)를 간단히 설명하세요.

<details>
<summary>해답</summary>

1. **Project**: 빌드의 대상. build.gradle.kts로 설정
2. **Task**: 실제 빌드 작업 단위 (compile, test, jar 등)
3. **Plugin**: 재사용 가능한 빌드 로직 모음 (java, spring-boot 등)

</details>

---

### Chapter 2: Installation & Wrapper

**Q3.** Gradle Wrapper의 장점 3가지를 설명하세요.

<details>
<summary>해답</summary>

1. **버전 일관성**: 팀원 모두 동일한 Gradle 버전 사용
2. **설치 불필요**: Gradle을 별도로 설치하지 않아도 됨
3. **CI/CD 호환**: 빌드 서버에서도 동일한 버전으로 빌드

</details>

---

**Q4.** `gradle-wrapper.properties` 파일의 주요 속성을 설명하세요.

<details>
<summary>해답</summary>

```properties
# 배포 URL (다운로드 위치)
distributionUrl=https\://services.gradle.org/distributions/gradle-8.5-bin.zip

# 배포 타입: bin (실행 파일만), all (소스 포함)
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists

# 압축 해제 위치
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

</details>

---

### Chapter 4: Build Lifecycle

**Q5.** Gradle 빌드의 3단계를 설명하고 각 단계에서 실행되는 파일을 나열하세요.

<details>
<summary>해답</summary>

1. **Initialization (초기화)**
   - `settings.gradle.kts` 실행
   - 프로젝트 구조 결정

2. **Configuration (설정)**
   - `build.gradle.kts` 실행
   - Task 그래프 구성

3. **Execution (실행)**
   - 실제 Task 실행
   - doFirst/doLast 액션 수행

</details>

---

### Chapter 5: Gradle Daemon

**Q6.** Gradle Daemon이 빌드 속도를 개선하는 방법을 설명하세요.

<details>
<summary>해답</summary>

1. **JVM 재사용**: 매번 JVM을 시작하지 않고 백그라운드 프로세스 유지
2. **클래스 캐싱**: 빌드 클래스를 메모리에 유지
3. **파일 시스템 감시**: 변경된 파일만 감지하여 처리

Daemon으로 인한 절약: JVM 시작 시간 (~1-2초)

</details>

---

## Part 2: 핵심 개념

### Chapter 8: Tasks

**Q7.** 다음 Task의 실행 순서를 예측하세요.

```kotlin
tasks.register("taskA") {
    doFirst { println("A-first") }
    doLast { println("A-last") }
}

tasks.register("taskB") {
    dependsOn("taskA")
    doFirst { println("B-first") }
    doLast { println("B-last") }
}
```

```bash
./gradlew taskB
```

<details>
<summary>해답</summary>

```
A-first
A-last
B-first
B-last
```

`taskB`가 `taskA`에 의존하므로 `taskA`가 먼저 실행됩니다.

</details>

---

### Chapter 9: Plugins

**Q8.** `plugins { }` 블록에서 `apply false`를 사용하는 상황을 설명하세요.

<details>
<summary>해답</summary>

**사용 상황**: 루트 프로젝트에서 플러그인 버전만 선언하고, 실제 적용은 서브 프로젝트에서 하고 싶을 때

```kotlin
// 루트 build.gradle.kts
plugins {
    id("org.springframework.boot") version "3.3.0" apply false
}

// 서브 프로젝트 build.gradle.kts
plugins {
    id("org.springframework.boot")  // 버전 없이 적용
}
```

</details>

---

### Chapter 10: Dependency Management

**Q9.** `implementation`과 `api`의 차이를 설명하고, 언제 각각을 사용해야 하는지 설명하세요.

<details>
<summary>해답</summary>

| 구분 | implementation | api |
|-----|----------------|-----|
| 전파 | 컴파일 클래스패스에 전파 안 됨 | 컴파일 클래스패스에 전파됨 |
| 사용 시점 | 내부 구현에만 사용 | 공개 API에 노출 |
| 빌드 속도 | 빠름 | 느림 (변경 시 더 많은 재컴파일) |

**예시:**
```kotlin
// 라이브러리 모듈
dependencies {
    api("com.google.guava:guava")  // 공개 API에 Guava 타입 노출
    implementation("org.apache.commons:commons-lang3")  // 내부에서만 사용
}
```

</details>

---

**Q10.** 다음 의존성 선언의 문제점과 해결 방법을 설명하세요.

```kotlin
dependencies {
    implementation("com.example:lib:1.0")
    implementation("com.example:lib:2.0")
}
```

<details>
<summary>해답</summary>

**문제점**: 동일한 라이브러리의 두 버전이 선언됨

**Gradle 동작**: 최신 버전(2.0)이 선택됨 (기본 충돌 해결 전략)

**명시적 해결:**
```kotlin
configurations.all {
    resolutionStrategy {
        // 특정 버전 강제
        force("com.example:lib:1.5")

        // 또는 충돌 시 실패
        failOnVersionConflict()
    }
}
```

</details>

---

## Part 3: Kotlin DSL

### Chapter 11: Kotlin DSL Basics

**Q11.** 다음 Groovy DSL을 Kotlin DSL로 변환하세요.

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.3.0'
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter'
    testImplementation 'org.junit.jupiter:junit-jupiter'
}

test {
    useJUnitPlatform()
}
```

<details>
<summary>해답</summary>

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.3.0"
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
    testImplementation("org.junit.jupiter:junit-jupiter")
}

tasks.test {
    useJUnitPlatform()
}
```

</details>

---

### Chapter 12: Kotlin DSL Advanced

**Q12.** Provider API를 사용해야 하는 이유를 설명하세요.

<details>
<summary>해답</summary>

1. **지연 평가**: 값이 실제로 필요할 때까지 계산을 미룸
2. **Configuration Cache 호환**: 직접 값 접근보다 캐시 친화적
3. **Task 연결**: Task 출력을 다른 Task 입력으로 연결 가능
4. **조건부 설정**: 조건에 따라 값을 동적으로 결정

```kotlin
// 권장
tasks.register("myTask") {
    val version = project.provider { project.version }
    doLast {
        println(version.get())
    }
}

// 비권장 (Configuration 시점에 평가)
tasks.register("myTask") {
    val version = project.version
    doLast {
        println(version)
    }
}
```

</details>

---

## Part 4: 멀티 모듈

### Chapter 14: Multi-Module Introduction

**Q13.** 멀티 모듈 프로젝트의 장점 3가지를 설명하세요.

<details>
<summary>해답</summary>

1. **관심사 분리**: 각 모듈이 특정 책임에 집중
2. **빌드 최적화**: 변경된 모듈만 다시 빌드 (Incremental Build)
3. **재사용성**: 모듈을 다른 프로젝트에서 재사용 가능
4. **명시적 의존성**: 모듈 간 관계가 명확
5. **팀 협업**: 모듈별 담당자 지정 가능

</details>

---

### Chapter 16: Module Dependencies

**Q14.** 순환 의존성을 해결하는 방법 2가지를 설명하세요.

<details>
<summary>해답</summary>

**문제 상황:**
```
A → B → C → A (순환!)
```

**해결 방법 1: 공통 모듈 추출**
```
A ──▶ Common ◀── B ◀── C
```
공통으로 사용하는 코드를 별도 모듈로 분리

**해결 방법 2: 인터페이스 분리**
```
A ──▶ B-API (인터페이스)
B ──▶ B-API (구현)
C ──▶ A, B-API
```
구현체 대신 인터페이스에 의존

</details>

---

### Chapter 17: Convention Plugins

**Q15.** Convention Plugin의 ID는 어떻게 결정되나요?

<details>
<summary>해답</summary>

**파일명이 플러그인 ID가 됩니다:**

| 파일명 | 플러그인 ID |
|--------|------------|
| `java-conventions.gradle.kts` | `java-conventions` |
| `spring-boot-conventions.gradle.kts` | `spring-boot-conventions` |
| `com.example.my-plugin.gradle.kts` | `com.example.my-plugin` |

**사용:**
```kotlin
plugins {
    id("java-conventions")
}
```

</details>

---

## Part 5: 고급 주제

### Chapter 19: Custom Tasks

**Q16.** `@Input`과 `@InputFile`의 차이를 설명하세요.

<details>
<summary>해답</summary>

| 어노테이션 | 용도 | 캐시 키 결정 |
|-----------|------|-------------|
| `@Input` | 단순 값 (String, Int, Boolean) | 값 자체 |
| `@InputFile` | 파일 참조 | 파일 내용의 해시 |

```kotlin
abstract class MyTask : DefaultTask() {
    @get:Input
    abstract val version: Property<String>  // 값 "1.0.0"

    @get:InputFile
    abstract val configFile: RegularFileProperty  // 파일 내용

    @TaskAction
    fun execute() { ... }
}
```

</details>

---

### Chapter 21: Build Optimization

**Q17.** Configuration Cache와 Build Cache의 차이를 설명하세요.

<details>
<summary>해답</summary>

| 구분 | Configuration Cache | Build Cache |
|-----|---------------------|-------------|
| 캐싱 대상 | Configuration 단계 결과 | Task 출력물 |
| 효과 | Configuration 시간 단축 | Execution 시간 단축 |
| 조건 | 빌드 스크립트 변경 없음 | Input 변경 없음 |
| 활성화 | `org.gradle.configuration-cache=true` | `org.gradle.caching=true` |

</details>

---

## 종합 문제

### 문제 1: 빌드 스크립트 작성

다음 요구사항을 만족하는 `build.gradle.kts`를 작성하세요.

**요구사항:**
- Java 21 사용
- Spring Boot 3.3.0 사용
- Lombok 지원
- JUnit 5 테스트
- 실행 가능한 JAR 생성

<details>
<summary>해답</summary>

```kotlin
import org.springframework.boot.gradle.tasks.bundling.BootJar

plugins {
    java
    id("org.springframework.boot") version "3.3.0"
    id("io.spring.dependency-management") version "1.1.5"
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

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")

    compileOnly("org.projectlombok:lombok")
    annotationProcessor("org.projectlombok:lombok")

    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}

tasks.named<BootJar>("bootJar") {
    enabled = true
}
```

</details>

---

### 문제 2: 멀티 모듈 설정

다음 구조의 멀티 모듈 프로젝트를 위한 `settings.gradle.kts`를 작성하세요.

```
my-app/
├── api/
├── core/
│   ├── domain/
│   └── service/
└── infra/
    └── persistence/
```

<details>
<summary>해답</summary>

```kotlin
// settings.gradle.kts
rootProject.name = "my-app"

include(
    "api",
    "core:domain",
    "core:service",
    "infra:persistence"
)
```

</details>

---

### 문제 3: 커스텀 Task

빌드 시간을 기록하는 커스텀 Task를 작성하세요.

<details>
<summary>해답</summary>

```kotlin
abstract class BuildTimeTask : DefaultTask() {
    @get:Input
    abstract val buildName: Property<String>

    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    @TaskAction
    fun record() {
        val timestamp = java.time.LocalDateTime.now()
        val content = """
            |Build: ${buildName.get()}
            |Time: $timestamp
            |Gradle: ${gradle.gradleVersion}
            |Java: ${System.getProperty("java.version")}
        """.trimMargin()

        outputFile.get().asFile.apply {
            parentFile.mkdirs()
            writeText(content)
        }
    }
}

tasks.register<BuildTimeTask>("recordBuildTime") {
    buildName.set(project.name)
    outputFile.set(layout.buildDirectory.file("build-time.txt"))
}
```

</details>

---

## 정리

### 학습 완료 체크리스트

```markdown
## 학습 완료 체크리스트

### Part 1: Gradle 기초
- [ ] Gradle과 Maven의 차이 이해
- [ ] Gradle Wrapper 설정 및 사용
- [ ] 빌드 라이프사이클 이해
- [ ] Gradle Daemon 이해

### Part 2: 핵심 개념
- [ ] Project와 Settings 이해
- [ ] 빌드 스크립트 작성
- [ ] Task 생성 및 의존성 설정
- [ ] Plugin 적용 및 설정
- [ ] 의존성 관리 (implementation, api, etc.)

### Part 3: Kotlin DSL
- [ ] Kotlin DSL 기본 문법
- [ ] Provider API 활용
- [ ] Groovy에서 마이그레이션

### Part 4: 멀티 모듈
- [ ] 멀티 모듈 프로젝트 구성
- [ ] 모듈 간 의존성 설정
- [ ] Convention Plugin 작성
- [ ] 공유 빌드 로직 관리

### Part 5: 고급 주제
- [ ] 커스텀 Task 작성
- [ ] 커스텀 Plugin 개발
- [ ] 빌드 최적화 적용
- [ ] Build Scan 활용
```

---

## 다음 단계

학습을 완료한 후 다음을 추천합니다:

1. **실제 프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용
2. **공식 문서**: [Gradle 공식 문서](https://docs.gradle.org/) 심화 학습
3. **플러그인 개발**: 팀을 위한 Convention Plugin 개발
4. **빌드 최적화**: 빌드 시간 측정 및 지속적 개선

---

이전: [Chapter 24: Hands-on Practice](24-practice-hands-on.md) | 다음: [Appendix A: CLI Reference](../appendix/A-cli-reference.md)
