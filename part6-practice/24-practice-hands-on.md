# Chapter 24: Hands-on Practice

> 멀티 모듈 프로젝트 직접 구성하기

## 학습 목표

- 처음부터 멀티 모듈 프로젝트를 구성할 수 있다
- 모듈 간 의존성을 설정할 수 있다
- Convention Plugin을 적용할 수 있다
- 빌드 최적화를 적용할 수 있다

## 사전 요구사항

- Chapter 23 완료
- 터미널 사용 가능

---

## 실습 1: 멀티 모듈 프로젝트 생성

### 목표

간단한 쇼핑몰 백엔드를 위한 멀티 모듈 프로젝트를 구성합니다.

### 프로젝트 구조

```
shop/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── app/
│   └── shop-api/          # REST API
├── domain/
│   ├── product/           # 상품 도메인
│   └── order/             # 주문 도메인
├── infra/
│   └── persistence/       # JPA Repository
└── common/                # 공통 유틸
```

### Step 1: 디렉토리 생성

```bash
mkdir shop
cd shop

# 디렉토리 구조 생성
mkdir -p app/shop-api/src/main/java/com/example/shop
mkdir -p domain/product/src/main/java/com/example/product
mkdir -p domain/order/src/main/java/com/example/order
mkdir -p infra/persistence/src/main/java/com/example/persistence
mkdir -p common/src/main/java/com/example/common
```

### Step 2: settings.gradle.kts

```kotlin
// settings.gradle.kts
rootProject.name = "shop"

include(
    "app:shop-api",
    "domain:product",
    "domain:order",
    "infra:persistence",
    "common"
)
```

### Step 3: gradle.properties

```properties
# gradle.properties
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.jvmargs=-Xmx2g

# 버전 정보
springBootVersion=3.3.0
lombokVersion=1.18.32
```

### Step 4: 루트 build.gradle.kts

```kotlin
// build.gradle.kts
plugins {
    java
    id("org.springframework.boot") version "3.3.0" apply false
    id("io.spring.dependency-management") version "1.1.5" apply false
}

val lombokVersion: String by project

allprojects {
    group = "com.example"
    version = "1.0.0-SNAPSHOT"

    repositories {
        mavenCentral()
    }
}

subprojects {
    // 그룹 프로젝트 제외
    if (project.childProjects.isNotEmpty()) {
        return@subprojects
    }

    apply(plugin = "java")
    apply(plugin = "io.spring.dependency-management")

    java {
        toolchain {
            languageVersion = JavaLanguageVersion.of(21)
        }
    }

    dependencies {
        "compileOnly"("org.projectlombok:lombok:$lombokVersion")
        "annotationProcessor"("org.projectlombok:lombok:$lombokVersion")

        "testImplementation"("org.junit.jupiter:junit-jupiter:5.10.0")
        "testRuntimeOnly"("org.junit.platform:junit-platform-launcher")
    }

    tasks.withType<Test> {
        useJUnitPlatform()
    }
}
```

### Step 5: 모듈별 build.gradle.kts

**common/build.gradle.kts:**
```kotlin
// common/build.gradle.kts
plugins {
    `java-library`
}

// 의존성 없음 - 순수 Java 유틸리티
```

**domain/product/build.gradle.kts:**
```kotlin
// domain/product/build.gradle.kts
plugins {
    `java-library`
}

dependencies {
    implementation(project(":common"))
}
```

**domain/order/build.gradle.kts:**
```kotlin
// domain/order/build.gradle.kts
plugins {
    `java-library`
}

dependencies {
    implementation(project(":common"))
    implementation(project(":domain:product"))
}
```

**infra/persistence/build.gradle.kts:**
```kotlin
// infra/persistence/build.gradle.kts
plugins {
    `java-library`
}

dependencies {
    api("org.springframework.boot:spring-boot-starter-data-jpa")

    implementation(project(":domain:product"))
    implementation(project(":domain:order"))
    implementation(project(":common"))

    runtimeOnly("com.h2database:h2")
}
```

**app/shop-api/build.gradle.kts:**
```kotlin
// app/shop-api/build.gradle.kts
import org.springframework.boot.gradle.tasks.bundling.BootJar

plugins {
    id("org.springframework.boot")
}

dependencies {
    implementation(project(":domain:product"))
    implementation(project(":domain:order"))
    implementation(project(":infra:persistence"))
    implementation(project(":common"))

    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-validation")

    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.named<BootJar>("bootJar") {
    enabled = true
}

tasks.named<Jar>("jar") {
    enabled = false
}
```

### Step 6: 검증

```bash
# Gradle Wrapper 생성 (없는 경우)
gradle wrapper --gradle-version 8.5

# 프로젝트 목록 확인
./gradlew projects

# 빌드
./gradlew build

# 의존성 확인
./gradlew :app:shop-api:dependencies --configuration runtimeClasspath
```

---

## 실습 2: Convention Plugin 적용

### 목표

실습 1의 프로젝트에 buildSrc와 Convention Plugin을 적용합니다.

### Step 1: buildSrc 설정

```bash
mkdir -p buildSrc/src/main/kotlin
```

**buildSrc/build.gradle.kts:**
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
    implementation("org.springframework.boot:spring-boot-gradle-plugin:3.3.0")
    implementation("io.spring.dependency-management:io.spring.dependency-management.gradle.plugin:1.1.5")
}
```

### Step 2: Convention Plugins

**buildSrc/src/main/kotlin/java-conventions.gradle.kts:**
```kotlin
// java-conventions.gradle.kts
plugins {
    java
    id("io.spring.dependency-management")
}

group = "com.example"
version = "1.0.0-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    "compileOnly"("org.projectlombok:lombok:1.18.32")
    "annotationProcessor"("org.projectlombok:lombok:1.18.32")

    "testImplementation"("org.junit.jupiter:junit-jupiter:5.10.0")
    "testRuntimeOnly"("org.junit.platform:junit-platform-launcher")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

**buildSrc/src/main/kotlin/library-conventions.gradle.kts:**
```kotlin
// library-conventions.gradle.kts
plugins {
    id("java-conventions")
    `java-library`
}
```

**buildSrc/src/main/kotlin/application-conventions.gradle.kts:**
```kotlin
// application-conventions.gradle.kts
import org.springframework.boot.gradle.tasks.bundling.BootJar

plugins {
    id("java-conventions")
    id("org.springframework.boot")
}

tasks.named<BootJar>("bootJar") {
    enabled = true
}

tasks.named<Jar>("jar") {
    enabled = false
}
```

### Step 3: 모듈 빌드 파일 리팩토링

**루트 build.gradle.kts:**
```kotlin
// build.gradle.kts (루트)
// Convention Plugin으로 이동했으므로 최소화
plugins {
    base
}
```

**common/build.gradle.kts:**
```kotlin
// common/build.gradle.kts
plugins {
    id("library-conventions")
}
```

**domain/product/build.gradle.kts:**
```kotlin
// domain/product/build.gradle.kts
plugins {
    id("library-conventions")
}

dependencies {
    implementation(project(":common"))
}
```

**app/shop-api/build.gradle.kts:**
```kotlin
// app/shop-api/build.gradle.kts
plugins {
    id("application-conventions")
}

dependencies {
    implementation(project(":domain:product"))
    implementation(project(":domain:order"))
    implementation(project(":infra:persistence"))
    implementation(project(":common"))

    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-validation")

    testImplementation("org.springframework.boot:spring-boot-starter-test")
}
```

### Step 4: 검증

```bash
# 빌드 확인
./gradlew clean build

# 프로젝트별 플러그인 확인
./gradlew :app:shop-api:tasks --all
```

---

## 실습 3: Version Catalogs 적용

### 목표

Version Catalogs로 의존성 버전을 중앙 관리합니다.

### Step 1: libs.versions.toml 생성

```bash
mkdir -p gradle
```

**gradle/libs.versions.toml:**
```toml
[versions]
spring-boot = "3.3.0"
spring-dependency-management = "1.1.5"
lombok = "1.18.32"
junit = "5.10.0"

[libraries]
spring-boot-starter-web = { module = "org.springframework.boot:spring-boot-starter-web" }
spring-boot-starter-data-jpa = { module = "org.springframework.boot:spring-boot-starter-data-jpa" }
spring-boot-starter-validation = { module = "org.springframework.boot:spring-boot-starter-validation" }
spring-boot-starter-test = { module = "org.springframework.boot:spring-boot-starter-test" }

lombok = { module = "org.projectlombok:lombok", version.ref = "lombok" }

junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }
junit-platform-launcher = { module = "org.junit.platform:junit-platform-launcher" }

h2 = { module = "com.h2database:h2" }

[bundles]
testing = ["junit-jupiter", "spring-boot-starter-test"]

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }
spring-dependency-management = { id = "io.spring.dependency-management", version.ref = "spring-dependency-management" }
```

### Step 2: Convention Plugin 수정

**buildSrc/src/main/kotlin/java-conventions.gradle.kts:**
```kotlin
// java-conventions.gradle.kts
plugins {
    java
    id("io.spring.dependency-management")
}

group = "com.example"
version = "1.0.0-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

// Version Catalogs 사용
val libs = the<org.gradle.accessors.dm.LibrariesForLibs>()

dependencies {
    compileOnly(libs.lombok)
    annotationProcessor(libs.lombok)

    testImplementation(libs.junit.jupiter)
    testRuntimeOnly(libs.junit.platform.launcher)
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

### Step 3: 모듈에서 사용

**app/shop-api/build.gradle.kts:**
```kotlin
// app/shop-api/build.gradle.kts
plugins {
    id("application-conventions")
}

dependencies {
    implementation(project(":domain:product"))
    implementation(project(":domain:order"))
    implementation(project(":infra:persistence"))
    implementation(project(":common"))

    implementation(libs.spring.boot.starter.web)
    implementation(libs.spring.boot.starter.validation)

    testImplementation(libs.bundles.testing)
}
```

---

## 실습 4: 커스텀 Task 추가

### 목표

프로젝트 정보를 출력하는 커스텀 Task를 작성합니다.

### Step 1: Task 클래스 작성

**buildSrc/src/main/kotlin/com/example/tasks/ProjectInfoTask.kt:**
```kotlin
package com.example.tasks

import org.gradle.api.DefaultTask
import org.gradle.api.file.RegularFileProperty
import org.gradle.api.provider.Property
import org.gradle.api.tasks.*

abstract class ProjectInfoTask : DefaultTask() {
    @get:Input
    abstract val projectName: Property<String>

    @get:Input
    abstract val projectVersion: Property<String>

    @get:InputDirectory
    abstract val sourceDir: DirectoryProperty

    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    init {
        group = "documentation"
        description = "Generates project info file"
    }

    @TaskAction
    fun generate() {
        val sources = sourceDir.get().asFile
        var fileCount = 0
        var lineCount = 0

        sources.walkTopDown()
            .filter { it.isFile && it.extension == "java" }
            .forEach { file ->
                fileCount++
                lineCount += file.readLines().size
            }

        val content = """
            |# Project: ${projectName.get()}
            |Version: ${projectVersion.get()}
            |
            |## Statistics
            |- Java files: $fileCount
            |- Total lines: $lineCount
            |
            |Generated: ${java.time.LocalDateTime.now()}
        """.trimMargin()

        outputFile.get().asFile.apply {
            parentFile.mkdirs()
            writeText(content)
        }

        logger.lifecycle("Generated project info: ${outputFile.get().asFile.absolutePath}")
    }
}
```

### Step 2: 플러그인에서 Task 등록

**buildSrc/src/main/kotlin/java-conventions.gradle.kts:**
```kotlin
// java-conventions.gradle.kts (추가)
import com.example.tasks.ProjectInfoTask

// 기존 설정...

tasks.register<ProjectInfoTask>("projectInfo") {
    projectName.set(project.name)
    projectVersion.set(project.version.toString())
    sourceDir.set(project.layout.projectDirectory.dir("src/main/java"))
    outputFile.set(project.layout.buildDirectory.file("reports/project-info.md"))
}
```

### Step 3: 실행

```bash
# 특정 모듈
./gradlew :domain:product:projectInfo

# 전체 모듈
./gradlew projectInfo
```

---

## 실습 5: 빌드 최적화

### 목표

빌드 성능을 최적화합니다.

### Step 1: gradle.properties 설정

```properties
# gradle.properties
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC
```

### Step 2: Build Cache 설정

**settings.gradle.kts:**
```kotlin
// settings.gradle.kts
rootProject.name = "shop"

buildCache {
    local {
        directory = File(rootDir, ".gradle/build-cache")
        removeUnusedEntriesAfterDays = 7
    }
}

include(
    "app:shop-api",
    "domain:product",
    "domain:order",
    "infra:persistence",
    "common"
)
```

### Step 3: 성능 측정

```bash
# 캐시 없이 빌드
./gradlew clean build --no-build-cache

# 캐시 사용 빌드
./gradlew clean
./gradlew build

# 증분 빌드
./gradlew build

# Build Scan
./gradlew build --scan
```

---

## 정리

### 실습 체크리스트

```markdown
## 완료 체크리스트

### 실습 1: 멀티 모듈 프로젝트
- [ ] 디렉토리 구조 생성
- [ ] settings.gradle.kts 작성
- [ ] 루트 build.gradle.kts 작성
- [ ] 모듈별 build.gradle.kts 작성
- [ ] 빌드 성공 확인

### 실습 2: Convention Plugin
- [ ] buildSrc 설정
- [ ] java-conventions.gradle.kts 작성
- [ ] library-conventions.gradle.kts 작성
- [ ] application-conventions.gradle.kts 작성
- [ ] 모듈에 적용 및 검증

### 실습 3: Version Catalogs
- [ ] libs.versions.toml 작성
- [ ] Convention Plugin에서 사용
- [ ] 모듈에서 사용

### 실습 4: 커스텀 Task
- [ ] Task 클래스 작성
- [ ] 플러그인에 등록
- [ ] 실행 확인

### 실습 5: 빌드 최적화
- [ ] gradle.properties 설정
- [ ] Build Cache 설정
- [ ] 성능 측정
```

---

## 연습 문제

1. 새로운 도메인 모듈 `domain:user`를 추가해보세요.

2. Convention Plugin에 Checkstyle 설정을 추가해보세요.

3. 빌드 시간을 측정하고 최적화 전후를 비교해보세요.

---

이전: [Chapter 23: Settlement 분석](23-practice-settlement-analysis.md) | 다음: [Chapter 25: Exercises](25-practice-exercises.md)
