# Chapter 15: Project Structure

> 효과적인 프로젝트 구조 설계

## 학습 목표

- settings.gradle.kts에서 모듈을 정의하는 방법을 이해한다
- 프로젝트 구조 패턴을 파악한다
- 커스텀 디렉토리 레이아웃을 설정할 수 있다
- 그룹별로 모듈을 조직화할 수 있다

## 사전 요구사항

- Chapter 14 완료
- 멀티 모듈 개념 이해

---

## 1. settings.gradle.kts 기본

### 1.1 기본 구조

```kotlin
// settings.gradle.kts

// 루트 프로젝트 이름
rootProject.name = "my-project"

// 서브 프로젝트 포함
include("app")
include("core")
include("utils")
```

### 1.2 include 문법

```kotlin
// 개별 include
include("app")
include("core")

// 여러 개 한 번에
include("app", "core", "utils")

// vararg 사용
include(
    "app",
    "core",
    "utils"
)
```

---

## 2. 프로젝트 구조 패턴

### 2.1 평면 구조 (Flat)

```
my-project/
├── settings.gradle.kts
├── build.gradle.kts
├── app/
│   └── build.gradle.kts
├── core/
│   └── build.gradle.kts
└── utils/
    └── build.gradle.kts
```

```kotlin
// settings.gradle.kts
rootProject.name = "my-project"
include("app", "core", "utils")
```

### 2.2 계층 구조 (Hierarchical)

```
my-project/
├── settings.gradle.kts
├── build.gradle.kts
├── server/
│   ├── api/
│   │   └── build.gradle.kts
│   └── batch/
│       └── build.gradle.kts
└── client/
    ├── web/
    │   └── build.gradle.kts
    └── mobile/
        └── build.gradle.kts
```

```kotlin
// settings.gradle.kts
rootProject.name = "my-project"
include(
    "server:api",
    "server:batch",
    "client:web",
    "client:mobile"
)
```

### 2.3 settlement 구조

```
settlement/
├── settings.gradle.kts
├── build.gradle.kts
└── subprojects/                    # 모든 서브프로젝트를 하위에
    ├── server/
    │   ├── settlement-api/
    │   ├── api-gateway/
    │   └── settlement-batch/
    ├── repository/
    │   └── settlement-r2dbc-repository/
    ├── client/
    │   ├── transfer-api-client/
    │   └── fcm-client/
    └── common/
```

---

## 3. 커스텀 디렉토리 설정

### 3.1 projectDir 변경

```kotlin
// settings.gradle.kts
rootProject.name = "my-project"

include("app")
// app의 실제 위치를 변경
project(":app").projectDir = file("applications/my-app")

include("core")
project(":core").projectDir = file("libraries/core-lib")
```

결과 구조:
```
my-project/
├── settings.gradle.kts
├── applications/
│   └── my-app/             # :app 프로젝트
│       └── build.gradle.kts
└── libraries/
    └── core-lib/           # :core 프로젝트
        └── build.gradle.kts
```

### 3.2 settlement 패턴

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

// 모든 프로젝트를 subprojects 폴더 아래로
makeProjectDir(rootProject, "subprojects")

fun makeProjectDir(project: ProjectDescriptor, group: String) {
    project.children.forEach {
        println("$group -> ${it.name}")
        it.projectDir = file("$group/${it.name}")
        makeProjectDir(it, "$group/${it.name}")
    }
}
```

### 3.3 재귀적 디렉토리 설정 설명

```
include("server:settlement-api") 실행 시:

1. "server" 프로젝트 생성
2. "settlement-api" 프로젝트 생성 (server의 자식)

makeProjectDir 실행 후:
- server -> subprojects/server
- settlement-api -> subprojects/server/settlement-api
```

---

## 4. 프로젝트 속성 설정

### 4.1 name 변경

```kotlin
// settings.gradle.kts
include("internal-name")
project(":internal-name").name = "public-name"

// 이제 :public-name으로 참조
dependencies {
    implementation(project(":public-name"))
}
```

### 4.2 빌드 파일 이름 변경

```kotlin
// settings.gradle.kts
include("app")
project(":app").buildFileName = "app.gradle.kts"
```

### 4.3 ProjectDescriptor 속성

| 속성 | 설명 |
|-----|------|
| `name` | 프로젝트 이름 |
| `projectDir` | 프로젝트 디렉토리 |
| `buildFileName` | 빌드 파일 이름 |
| `parent` | 부모 프로젝트 |
| `children` | 자식 프로젝트들 |

---

## 5. 프로젝트 참조

### 5.1 프로젝트 경로

```kotlin
// 절대 경로 (루트 기준)
project(":app")
project(":server:api")

// 상대 경로 (현재 프로젝트 기준)
project(":api")  // 현재가 :server면 :server:api

// 부모 프로젝트
project.parent
rootProject
```

### 5.2 의존성에서 참조

```kotlin
// build.gradle.kts
dependencies {
    implementation(project(":common"))
    implementation(project(":repository:settlement-r2dbc-repository"))
}
```

---

## 6. 실습: 프로젝트 생성

### 6.1 새 멀티 모듈 프로젝트

```bash
mkdir my-multi-project
cd my-multi-project
```

### 6.2 settings.gradle.kts

```kotlin
// settings.gradle.kts
rootProject.name = "my-multi-project"

include(
    "app",
    "core",
    "shared:utils",
    "shared:models"
)
```

### 6.3 디렉토리 생성

```bash
mkdir -p app/src/main/java
mkdir -p core/src/main/java
mkdir -p shared/utils/src/main/java
mkdir -p shared/models/src/main/java
```

### 6.4 각 모듈의 build.gradle.kts

```kotlin
// app/build.gradle.kts
plugins {
    java
    application
}

dependencies {
    implementation(project(":core"))
    implementation(project(":shared:utils"))
}

application {
    mainClass = "com.example.App"
}

// core/build.gradle.kts
plugins {
    `java-library`
}

dependencies {
    implementation(project(":shared:models"))
}

// shared/utils/build.gradle.kts
plugins {
    `java-library`
}

// shared/models/build.gradle.kts
plugins {
    `java-library`
}
```

### 6.5 루트 build.gradle.kts

```kotlin
// build.gradle.kts
plugins {
    java
}

allprojects {
    group = "com.example"
    version = "1.0.0"

    repositories {
        mavenCentral()
    }
}

subprojects {
    apply(plugin = "java")

    java {
        toolchain {
            languageVersion = JavaLanguageVersion.of(21)
        }
    }
}
```

---

## 7. 프로젝트 확인

### 7.1 프로젝트 목록

```bash
$ ./gradlew projects

Root project 'my-multi-project'
+--- Project ':app'
+--- Project ':core'
\--- Project ':shared'
     +--- Project ':shared:models'
     \--- Project ':shared:utils'
```

### 7.2 의존성 확인

```bash
$ ./gradlew :app:dependencies --configuration runtimeClasspath

runtimeClasspath
+--- project :core
|    \--- project :shared:models
\--- project :shared:utils
```

---

## 정리

### 핵심 포인트

1. **include로 모듈 정의**
   - 콜론(:)으로 계층 구분
   - 여러 모듈 한 번에 include 가능

2. **커스텀 디렉토리**
   - projectDir로 위치 변경
   - 재귀 함수로 일괄 설정

3. **프로젝트 참조**
   - project(":path")로 참조
   - 의존성에서 사용

---

## 연습 문제

1. include("a:b:c")를 실행하면 생성되는 프로젝트는?

2. projectDir을 변경해야 하는 상황은?

3. settlement 프로젝트의 makeProjectDir 함수 동작을 설명하세요.

---

## 참고 자료

- [Declaring Subprojects](https://docs.gradle.org/current/userguide/multi_project_builds.html#sec:creating_multi_project_builds)
- [Settings File](https://docs.gradle.org/current/dsl/org.gradle.api.initialization.Settings.html)

---

이전: [Chapter 14: Multi-Module Introduction](14-multi-module-intro.md) | 다음: [Chapter 16: Module Dependencies](16-module-dependencies.md)
