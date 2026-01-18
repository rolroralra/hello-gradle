# Chapter 21: Build Optimization

> 빌드 성능 최적화

## 학습 목표

- Gradle 빌드 성능을 분석하는 방법을 이해한다
- Configuration Cache를 활용한다
- Build Cache를 설정하고 활용한다
- 병렬 빌드와 기타 최적화 기법을 적용한다

## 사전 요구사항

- Chapter 20 완료
- Gradle 빌드 과정 이해

---

## 1. 빌드 성능 분석

### 1.1 빌드 시간 측정

```bash
# 기본 프로파일링
./gradlew build --profile

# 결과: build/reports/profile/profile-*.html
```

### 1.2 Build Scan

```bash
# Build Scan 생성
./gradlew build --scan

# 첫 실행 시 이용약관 동의 필요
```

### 1.3 성능 병목 지점

```
┌─────────────────────────────────────────────────────────────────┐
│                    빌드 시간 구성                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   [Initialization]  [Configuration]  [Execution]               │
│        5%                30%              65%                   │
│                                                                 │
│   ───────────────────────────────────────────────────────────   │
│                                                                 │
│   Initialization: settings.gradle.kts 처리                     │
│   Configuration: build.gradle.kts 평가, Task 그래프 구성       │
│   Execution: 실제 Task 실행                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Gradle Daemon

### 2.1 Daemon 활성화

```properties
# gradle.properties
org.gradle.daemon=true
```

### 2.2 Daemon 상태 확인

```bash
./gradlew --status

# 출력 예시:
#    PID STATUS   INFO
#  12345 IDLE     8.5
#  12346 BUSY     8.5
```

### 2.3 Daemon 설정

```properties
# gradle.properties

# Daemon JVM 메모리
org.gradle.jvmargs=-Xmx2g -XX:+UseParallelGC

# Daemon 유휴 시간 (기본: 3시간)
org.gradle.daemon.idletimeout=10800000
```

### 2.4 Daemon 관리

```bash
# Daemon 중지
./gradlew --stop

# 새 Daemon으로 실행
./gradlew build --daemon
```

---

## 3. Configuration Cache

### 3.1 Configuration Cache란?

**Configuration Cache**는 Configuration 단계의 결과를 캐싱합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Configuration Cache                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   첫 번째 빌드:                                                 │
│   [Init] → [Configuration] → [Execution]                       │
│                   ↓                                             │
│            캐시에 저장                                          │
│                                                                 │
│   두 번째 빌드:                                                 │
│   [Init] → [캐시 로드] → [Execution]                           │
│              (빠름!)                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 활성화

```properties
# gradle.properties
org.gradle.configuration-cache=true
```

```bash
# 또는 명령줄에서
./gradlew build --configuration-cache
```

### 3.3 호환성 확인

```bash
# 문제 확인
./gradlew build --configuration-cache --configuration-cache-problems=warn
```

### 3.4 호환 코드 작성

```kotlin
// 비호환 (Configuration 단계에서 시스템 속성 읽기)
val javaHome = System.getProperty("java.home")

// 호환 (Provider API 사용)
val javaHome = providers.systemProperty("java.home")
```

```kotlin
// 비호환 (Task에서 Project 직접 참조)
tasks.register("myTask") {
    doLast {
        println(project.version)  // 캐시 호환 X
    }
}

// 호환 (Property로 주입)
tasks.register("myTask") {
    val projectVersion = project.version.toString()
    doLast {
        println(projectVersion)  // 캐시 호환 O
    }
}
```

---

## 4. Build Cache

### 4.1 Build Cache란?

**Build Cache**는 Task의 출력물을 캐싱합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Build Cache                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Task Input (Hash) → Cache Key                                │
│                          ↓                                      │
│                   캐시에서 조회                                  │
│                      ↙    ↘                                    │
│                 Hit       Miss                                  │
│                  ↓          ↓                                   │
│            출력 복원    Task 실행 → 캐시 저장                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 로컬 Build Cache

```properties
# gradle.properties
org.gradle.caching=true
```

```kotlin
// settings.gradle.kts
buildCache {
    local {
        directory = File(rootDir, "build-cache")
        removeUnusedEntriesAfterDays = 30
    }
}
```

### 4.3 원격 Build Cache

```kotlin
// settings.gradle.kts
buildCache {
    local {
        isEnabled = true
    }

    remote<HttpBuildCache> {
        url = uri("https://cache.example.com/cache/")
        isPush = System.getenv("CI") != null  // CI에서만 푸시
        credentials {
            username = System.getenv("CACHE_USER") ?: ""
            password = System.getenv("CACHE_PASSWORD") ?: ""
        }
    }
}
```

### 4.4 캐시 가능 Task

```kotlin
abstract class MyTask : DefaultTask() {
    @get:Input
    abstract val inputValue: Property<String>

    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    // Input/Output이 명시되면 자동으로 캐시 가능
    @TaskAction
    fun execute() {
        outputFile.get().asFile.writeText(inputValue.get())
    }
}

// 명시적으로 캐시 비활성화
tasks.register<MyTask>("nonCacheableTask") {
    outputs.cacheIf { false }
}
```

---

## 5. 병렬 빌드

### 5.1 활성화

```properties
# gradle.properties
org.gradle.parallel=true
```

### 5.2 Worker 수 설정

```properties
# gradle.properties
# 기본값: 프로세서 수
org.gradle.workers.max=4
```

### 5.3 병렬 실행 조건

```
┌─────────────────────────────────────────────────────────────────┐
│                    병렬 실행 조건                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ✓ 서로 다른 프로젝트의 Task                                  │
│   ✓ 의존성이 없는 Task                                         │
│                                                                 │
│   ✗ 같은 프로젝트 내 Task (기본적으로 순차)                    │
│   ✗ 의존 관계가 있는 Task                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.4 병렬 안전성

```kotlin
// 병렬 안전하지 않은 Task
tasks.register("unsafeTask") {
    doLast {
        // 공유 리소스 접근 (위험!)
        val sharedFile = file("shared.txt")
        sharedFile.writeText("data")
    }
}

// 병렬 안전한 Task
tasks.register("safeTask") {
    val outputFile = layout.buildDirectory.file("output.txt")

    outputs.file(outputFile)

    doLast {
        outputFile.get().asFile.writeText("data")
    }
}
```

---

## 6. Incremental Build

### 6.1 UP-TO-DATE 활용

```bash
$ ./gradlew compileJava

> Task :compileJava UP-TO-DATE  # Input 변경 없음, 스킵됨
```

### 6.2 Task Input/Output 최적화

```kotlin
abstract class OptimizedTask : DefaultTask() {
    // 파일 내용 기반 (권장)
    @get:InputFile
    @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val inputFile: RegularFileProperty

    // 특정 속성만 추적
    @get:Input
    abstract val importantValue: Property<String>

    // 캐싱에서 제외
    @get:Internal
    abstract val debugFlag: Property<Boolean>

    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    @TaskAction
    fun execute() {
        // Task 로직
    }
}
```

### 6.3 PathSensitivity

| 옵션 | 설명 |
|-----|------|
| `ABSOLUTE` | 절대 경로 고려 |
| `RELATIVE` | 상대 경로만 고려 (권장) |
| `NAME_ONLY` | 파일 이름만 고려 |
| `NONE` | 파일 내용만 고려 |

---

## 7. 기타 최적화

### 7.1 온디맨드 Configuration

```properties
# gradle.properties
org.gradle.configureondemand=true
```

> **주의**: 모든 프로젝트에서 동작하지 않을 수 있음

### 7.2 파일 시스템 감시

```properties
# gradle.properties
org.gradle.vfs.watch=true
```

### 7.3 의존성 해결 최적화

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    // 저장소 선언 위치 제한
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)

    repositories {
        mavenCentral()
    }
}
```

### 7.4 JVM 설정

```properties
# gradle.properties
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC -XX:MaxMetaspaceSize=512m
```

---

## 8. 최적화 체크리스트

### 8.1 gradle.properties 권장 설정

```properties
# gradle.properties

# 기본 최적화
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true

# Configuration Cache (Gradle 8.1+)
org.gradle.configuration-cache=true

# JVM 설정
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC

# 파일 시스템 감시
org.gradle.vfs.watch=true
```

### 8.2 최적화 효과

```
┌─────────────────────────────────────────────────────────────────┐
│                    최적화별 효과                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Daemon              │ ~1-2초 단축 (JVM 시작 시간)            │
│   Parallel Build      │ 멀티 모듈에서 최대 50% 단축            │
│   Build Cache         │ 반복 빌드 최대 90% 단축                │
│   Configuration Cache │ 증분 빌드 최대 30% 단축                │
│   Incremental Build   │ 변경 없으면 거의 즉시 완료             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 8.3 측정 및 모니터링

```bash
# 빌드 성능 프로파일
./gradlew build --profile --scan

# 특정 Task만 실행
./gradlew :app:compileJava --profile

# 의존성 해결 시간 확인
./gradlew build --scan
# → Build Scan에서 "Dependency resolution" 확인
```

---

## 9. 실습: 빌드 최적화 적용

### 9.1 현재 상태 측정

```bash
# 캐시 없이 전체 빌드
./gradlew clean build --no-build-cache --no-configuration-cache

# 시간 기록
```

### 9.2 최적화 설정

```properties
# gradle.properties
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC
```

### 9.3 최적화 후 측정

```bash
# 첫 번째 빌드 (캐시 저장)
./gradlew clean build

# 두 번째 빌드 (캐시 활용)
./gradlew build

# 증분 빌드 (소스 변경 없이)
./gradlew build
```

### 9.4 결과 비교

| 빌드 유형 | 최적화 전 | 최적화 후 |
|----------|----------|----------|
| 전체 빌드 | 45초 | 30초 |
| 캐시 히트 | N/A | 5초 |
| 증분 빌드 | 20초 | 2초 |

---

## 정리

### 핵심 포인트

1. **Configuration Cache**
   - Configuration 단계 캐싱
   - Provider API 사용 필요

2. **Build Cache**
   - Task 출력물 캐싱
   - 로컬/원격 지원

3. **병렬 빌드**
   - 멀티 모듈에서 효과적
   - 프로젝트 간 병렬 실행

4. **Incremental Build**
   - Input/Output 명시
   - 변경 없으면 스킵

---

## 연습 문제

1. Configuration Cache와 Build Cache의 차이를 설명하세요.

2. Task가 UP-TO-DATE가 되려면 어떤 조건이 필요한가요?

3. 병렬 빌드가 효과적인 상황은 언제인가요?

---

## 참고 자료

- [Build Cache](https://docs.gradle.org/current/userguide/build_cache.html)
- [Configuration Cache](https://docs.gradle.org/current/userguide/configuration_cache.html)
- [Performance Optimization](https://docs.gradle.org/current/userguide/performance.html)

---

이전: [Chapter 20: Custom Plugins](20-custom-plugins.md) | 다음: [Chapter 22: Build Scans](22-build-scans.md)
