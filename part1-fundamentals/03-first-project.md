# Chapter 03: First Project

> 첫 번째 Gradle 프로젝트 만들기

## 학습 목표

- `gradle init`으로 프로젝트를 생성할 수 있다
- Gradle 프로젝트의 기본 구조를 이해한다
- 기본 빌드 명령어를 실행할 수 있다
- build.gradle.kts의 기본 구조를 이해한다

## 사전 요구사항

- JDK 21 설치
- Gradle 설치 또는 Wrapper 사용 가능

---

## 1. 프로젝트 생성

### 1.1 gradle init 명령어

```bash
# 새 디렉토리 생성
mkdir my-first-gradle
cd my-first-gradle

# Gradle 프로젝트 초기화
gradle init
```

### 1.2 대화형 설정

```
Select type of build to generate:
  1: Application
  2: Library
  3: Gradle plugin
  4: Basic (build structure only)
Enter selection (default: Application) [1..4] 1

Select implementation language:
  1: Java
  2: Kotlin
  3: Groovy
  4: Scala
  5: C++
  6: Swift
Enter selection (default: Java) [1..6] 1

Enter target Java version (min: 7, default: 21): 21

Select build script DSL:
  1: Kotlin
  2: Groovy
Enter selection (default: Kotlin) [1..2] 1

Select test framework:
  1: JUnit 4
  2: TestNG
  3: Spock
  4: JUnit Jupiter
Enter selection (default: JUnit Jupiter) [1..4] 4

Project name (default: my-first-gradle):
Source package (default: my.first.gradle): com.example

> Task :init
To learn more about Gradle by exploring our Samples at https://docs.gradle.org/8.5/samples

BUILD SUCCESSFUL in 30s
```

### 1.3 빠른 생성 (비대화형)

```bash
gradle init \
  --type java-application \
  --dsl kotlin \
  --test-framework junit-jupiter \
  --package com.example \
  --project-name my-first-gradle \
  --java-version 21 \
  --no-split-project
```

---

## 2. 프로젝트 구조

### 2.1 생성된 파일 구조

```
my-first-gradle/
├── .gitattributes
├── .gitignore
├── gradlew                       # Unix Wrapper 스크립트
├── gradlew.bat                   # Windows Wrapper 스크립트
├── settings.gradle.kts           # 프로젝트 설정
├── gradle/
│   ├── libs.versions.toml        # 버전 카탈로그 (선택적)
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
└── app/
    ├── build.gradle.kts          # 빌드 스크립트
    └── src/
        ├── main/
        │   ├── java/
        │   │   └── com/example/
        │   │       └── App.java
        │   └── resources/
        └── test/
            ├── java/
            │   └── com/example/
            │       └── AppTest.java
            └── resources/
```

### 2.2 주요 파일 설명

| 파일 | 역할 |
|-----|------|
| `settings.gradle.kts` | 루트 프로젝트 설정, 서브 프로젝트 포함 |
| `app/build.gradle.kts` | app 모듈의 빌드 설정 |
| `gradlew` / `gradlew.bat` | Gradle Wrapper 실행 스크립트 |
| `src/main/java` | 메인 소스 코드 |
| `src/test/java` | 테스트 소스 코드 |

---

## 3. 설정 파일 분석

### 3.1 settings.gradle.kts

```kotlin
// settings.gradle.kts

// 플러그인 관리 (선택적)
plugins {
    // Toolchain resolver for automatic JDK downloads
    id("org.gradle.toolchains.foojay-resolver-convention") version "0.7.0"
}

// 루트 프로젝트 이름
rootProject.name = "my-first-gradle"

// 서브 프로젝트 포함
include("app")
```

### 3.2 build.gradle.kts (app 모듈)

```kotlin
// app/build.gradle.kts

plugins {
    // Java application 플러그인 적용
    application
}

// Maven Central 저장소 사용
repositories {
    mavenCentral()
}

// 의존성 선언
dependencies {
    // Guava 라이브러리
    implementation(libs.guava)

    // JUnit Jupiter 테스트 프레임워크
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

// Java toolchain 설정
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

// Application 설정
application {
    mainClass = "com.example.App"
}

// 테스트 설정
tasks.named<Test>("test") {
    useJUnitPlatform()
}
```

---

## 4. 단순화된 프로젝트 만들기

init으로 생성된 구조가 복잡하다면, 직접 간단한 프로젝트를 만들 수 있습니다.

### 4.1 최소 구조

```bash
mkdir simple-gradle
cd simple-gradle
```

### 4.2 build.gradle.kts 작성

```kotlin
// build.gradle.kts

plugins {
    java
}

group = "com.example"
version = "1.0.0"

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

tasks.test {
    useJUnitPlatform()
}
```

### 4.3 settings.gradle.kts 작성

```kotlin
// settings.gradle.kts
rootProject.name = "simple-gradle"
```

### 4.4 소스 코드 작성

```bash
mkdir -p src/main/java/com/example
mkdir -p src/test/java/com/example
```

```java
// src/main/java/com/example/Calculator.java
package com.example;

public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }

    public static void main(String[] args) {
        Calculator calc = new Calculator();
        System.out.println("1 + 2 = " + calc.add(1, 2));
    }
}
```

```java
// src/test/java/com/example/CalculatorTest.java
package com.example;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    @Test
    void testAdd() {
        Calculator calc = new Calculator();
        assertEquals(3, calc.add(1, 2));
    }

    @Test
    void testSubtract() {
        Calculator calc = new Calculator();
        assertEquals(1, calc.subtract(3, 2));
    }
}
```

### 4.5 Wrapper 생성

```bash
gradle wrapper
```

---

## 5. 기본 빌드 명령어

### 5.1 주요 Task

| Task | 설명 |
|-----|------|
| `build` | 전체 빌드 (컴파일 + 테스트 + JAR) |
| `clean` | 빌드 산출물 삭제 |
| `compileJava` | Java 소스 컴파일 |
| `test` | 테스트 실행 |
| `jar` | JAR 파일 생성 |
| `tasks` | 사용 가능한 모든 Task 표시 |

### 5.2 빌드 실행

```bash
# 전체 빌드
./gradlew build

# 출력 예시
> Task :compileJava
> Task :processResources NO-SOURCE
> Task :classes
> Task :jar
> Task :startScripts
> Task :distTar
> Task :distZip
> Task :assemble
> Task :compileTestJava
> Task :processTestResources NO-SOURCE
> Task :testClasses
> Task :test
> Task :check
> Task :build

BUILD SUCCESSFUL in 5s
7 actionable tasks: 7 executed
```

### 5.3 개별 Task 실행

```bash
# 컴파일만
./gradlew compileJava

# 테스트만
./gradlew test

# 클린 후 빌드
./gradlew clean build
```

### 5.4 Task 목록 확인

```bash
./gradlew tasks

# 모든 Task (숨겨진 것 포함)
./gradlew tasks --all
```

---

## 6. 빌드 산출물

### 6.1 build 디렉토리 구조

```
build/
├── classes/
│   └── java/
│       ├── main/
│       │   └── com/example/
│       │       └── Calculator.class
│       └── test/
│           └── com/example/
│               └── CalculatorTest.class
├── generated/
├── libs/
│   └── simple-gradle-1.0.0.jar    # 생성된 JAR
├── reports/
│   └── tests/
│       └── test/
│           └── index.html         # 테스트 리포트
├── test-results/
└── tmp/
```

### 6.2 JAR 파일 확인

```bash
# JAR 내용 확인
jar tf build/libs/simple-gradle-1.0.0.jar

# 실행 (main 메서드가 있는 경우)
java -cp build/libs/simple-gradle-1.0.0.jar com.example.Calculator
```

### 6.3 테스트 리포트

```bash
# 테스트 리포트 열기 (Mac)
open build/reports/tests/test/index.html

# 테스트 리포트 열기 (Linux)
xdg-open build/reports/tests/test/index.html
```

---

## 7. 유용한 옵션

### 7.1 빌드 정보 옵션

```bash
# 상세 로그
./gradlew build --info

# 디버그 로그
./gradlew build --debug

# 스택 트레이스 표시
./gradlew build --stacktrace

# 빌드 스캔 생성
./gradlew build --scan
```

### 7.2 실행 옵션

```bash
# 병렬 실행
./gradlew build --parallel

# 오프라인 모드
./gradlew build --offline

# 캐시 무시
./gradlew build --rerun-tasks

# 지속적 빌드 (파일 변경 감지)
./gradlew build --continuous
```

### 7.3 메모리 설정

```properties
# gradle.properties
org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=512m
```

---

## 8. 프로젝트 속성

### 8.1 gradle.properties

```properties
# gradle.properties

# 프로젝트 속성
group=com.example
version=1.0.0

# Gradle 설정
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.jvmargs=-Xmx2g
```

### 8.2 속성 사용

```kotlin
// build.gradle.kts
val myProperty: String by project

println("Property value: $myProperty")
```

```bash
# 명령줄에서 속성 전달
./gradlew build -PmyProperty=hello
```

---

## 9. 실습: Java Application 플러그인

### 9.1 application 플러그인 적용

```kotlin
// build.gradle.kts

plugins {
    java
    application
}

application {
    mainClass = "com.example.Calculator"
}
```

### 9.2 실행

```bash
# 애플리케이션 실행
./gradlew run

# 배포판 생성
./gradlew distZip
./gradlew distTar
```

### 9.3 배포판 구조

```
build/distributions/simple-gradle-1.0.0.zip
└── simple-gradle-1.0.0/
    ├── bin/
    │   ├── simple-gradle       # Unix 실행 스크립트
    │   └── simple-gradle.bat   # Windows 실행 스크립트
    └── lib/
        └── simple-gradle-1.0.0.jar
```

---

## 정리

### 핵심 포인트

1. **프로젝트 생성**
   - `gradle init`으로 대화형 생성
   - 또는 직접 파일 작성

2. **기본 구조**
   - `settings.gradle.kts`: 프로젝트 설정
   - `build.gradle.kts`: 빌드 스크립트
   - `src/main/java`: 소스 코드
   - `src/test/java`: 테스트 코드

3. **기본 Task**
   - `build`: 전체 빌드
   - `clean`: 산출물 삭제
   - `test`: 테스트 실행
   - `run`: 애플리케이션 실행 (application 플러그인)

### 다음 단계

다음 챕터에서는 Gradle의 빌드 라이프사이클에 대해 학습합니다.

---

## 연습 문제

1. 새로운 Gradle Java 프로젝트를 생성하고 "Hello, Gradle!"을 출력하는 프로그램을 작성하세요.

2. 생성한 프로젝트에 간단한 테스트를 추가하고 `./gradlew test` 명령으로 실행하세요.

3. `./gradlew tasks` 명령의 출력을 분석하고, Build 그룹에 속한 Task들을 나열하세요.

4. application 플러그인을 적용하고 `./gradlew run`으로 실행해보세요.

---

## 참고 자료

- [Gradle Init 문서](https://docs.gradle.org/current/userguide/build_init_plugin.html)
- [Java Plugin 문서](https://docs.gradle.org/current/userguide/java_plugin.html)
- [Application Plugin 문서](https://docs.gradle.org/current/userguide/application_plugin.html)

---

이전: [Chapter 02: Installation & Wrapper](02-installation-and-wrapper.md) | 다음: [Chapter 04: Build Lifecycle](04-build-lifecycle.md)
