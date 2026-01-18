# Appendix B: Troubleshooting

> 흔한 문제와 해결 방법

## 빌드 오류

### 1. Dependency Resolution Failed

**증상:**
```
Could not resolve all dependencies for configuration ':app:runtimeClasspath'.
Could not find com.example:library:1.0.0.
```

**원인:**
- 저장소에 의존성이 없음
- 잘못된 좌표 (groupId:artifactId:version)
- 네트워크 문제

**해결:**
```kotlin
// 1. 저장소 확인
repositories {
    mavenCentral()
    // 필요한 추가 저장소
    maven { url = uri("https://repo.example.com") }
}

// 2. 의존성 좌표 확인
dependencies {
    implementation("com.example:library:1.0.0")  // 정확한 좌표
}

// 3. 오프라인 모드 확인
// ./gradlew build --offline 사용 중인지 확인
```

---

### 2. Version Conflict

**증상:**
```
Conflict between dependency versions:
  - com.google.guava:guava:30.0 (required by A)
  - com.google.guava:guava:31.0 (required by B)
```

**해결:**
```kotlin
// 방법 1: 버전 강제
configurations.all {
    resolutionStrategy {
        force("com.google.guava:guava:31.0")
    }
}

// 방법 2: 특정 의존성에서 제외
dependencies {
    implementation("com.example:A") {
        exclude(group = "com.google.guava", module = "guava")
    }
    implementation("com.google.guava:guava:31.0")
}
```

---

### 3. Circular Dependency

**증상:**
```
Circular dependency between the following tasks:
:a:compileJava
\--- :b:compileJava
     \--- :a:compileJava (*)
```

**원인:**
- 모듈 A가 B에 의존하고, B가 A에 의존

**해결:**
1. 공통 모듈 추출
2. 인터페이스 분리
3. 의존성 방향 재설계

---

### 4. Out of Memory

**증상:**
```
Java heap space
GC overhead limit exceeded
```

**해결:**
```properties
# gradle.properties
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC -XX:MaxMetaspaceSize=512m
```

---

## Kotlin DSL 오류

### 5. Unresolved Reference

**증상:**
```kotlin
// Unresolved reference: java
java {
    sourceCompatibility = JavaVersion.VERSION_21
}
```

**원인:**
- `java` 플러그인이 적용되지 않음

**해결:**
```kotlin
plugins {
    java  // 플러그인 적용 필요
}

java {
    sourceCompatibility = JavaVersion.VERSION_21
}
```

---

### 6. Type Mismatch

**증상:**
```kotlin
// Type mismatch: inferred type is String but Property<String> was expected
myExtension.value = "hello"  // 오류
```

**해결:**
```kotlin
// Property는 .set() 사용
myExtension.value.set("hello")

// 또는 Provider로 설정
myExtension.value.set(provider { "hello" })
```

---

### 7. Configuration 'compile' not found

**증상:**
```
Configuration with name 'compile' not found.
```

**원인:**
- Gradle 7.0+에서 `compile`/`runtime` 제거됨

**해결:**
```kotlin
dependencies {
    // Before (deprecated)
    compile("...")
    runtime("...")

    // After
    implementation("...")
    runtimeOnly("...")
}
```

---

## Task 오류

### 8. Task Not Found

**증상:**
```
Task 'myTask' not found in root project 'my-project'.
```

**해결:**
```bash
# 1. 사용 가능한 Task 확인
./gradlew tasks --all

# 2. 특정 프로젝트의 Task
./gradlew :subproject:myTask

# 3. Task 등록 확인
tasks.register("myTask") {
    // ...
}
```

---

### 9. Task UP-TO-DATE but Expected to Run

**증상:**
- Task가 항상 UP-TO-DATE로 스킵됨

**원인:**
- Input/Output이 정의되지 않음

**해결:**
```kotlin
abstract class MyTask : DefaultTask() {
    @get:Input
    abstract val inputValue: Property<String>

    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    @TaskAction
    fun execute() {
        outputFile.get().asFile.writeText(inputValue.get())
    }
}
```

---

### 10. Task Never UP-TO-DATE

**증상:**
- Task가 매번 실행됨

**원인:**
- 불안정한 Input (현재 시간, 랜덤 값 등)

**해결:**
```kotlin
// 나쁜 예: 매번 다른 값
@get:Input
val timestamp = System.currentTimeMillis()

// 좋은 예: 안정적인 Input
@get:Input
abstract val version: Property<String>
```

---

## Daemon 문제

### 11. Daemon Compatibility

**증상:**
```
The Daemon will be stopped at the end of the build.
Reason: JDK version is different.
```

**해결:**
```bash
# Daemon 중지
./gradlew --stop

# JAVA_HOME 확인
echo $JAVA_HOME

# 일관된 JDK 사용
```

---

### 12. Daemon Memory Issues

**증상:**
```
Expiring Daemon because JVM Tenured space is exhausted
```

**해결:**
```properties
# gradle.properties
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC
org.gradle.daemon.idletimeout=10800000
```

---

## 캐시 문제

### 13. Corrupted Cache

**증상:**
- 이상한 빌드 오류
- 갑자기 빌드 실패

**해결:**
```bash
# 1. 프로젝트 캐시 삭제
./gradlew clean

# 2. Gradle 캐시 삭제
rm -rf ~/.gradle/caches/

# 3. 빌드 캐시만 삭제
rm -rf ~/.gradle/caches/build-cache-1/

# 4. 완전 새로 빌드
./gradlew build --no-build-cache --no-configuration-cache
```

---

### 14. Configuration Cache Issues

**증상:**
```
Configuration cache state could not be cached.
```

**원인:**
- Configuration 단계에서 불허용 작업 수행

**해결:**
```kotlin
// 나쁜 예: Configuration 시점에 시스템 속성 읽기
val javaHome = System.getProperty("java.home")

// 좋은 예: Provider 사용
val javaHome = providers.systemProperty("java.home")
```

---

## 멀티 모듈 문제

### 15. Project Not Found

**증상:**
```
Project with path ':common' could not be found.
```

**해결:**
```kotlin
// settings.gradle.kts 확인
include("common")

// 또는 경로 확인
include("subprojects:common")
// → project(":subprojects:common")
```

---

### 16. Dependency on Non-existent Configuration

**증상:**
```
Configuration with name 'api' not found.
```

**원인:**
- `api` Configuration은 `java-library` 플러그인 필요

**해결:**
```kotlin
plugins {
    `java-library`  // api 사용 가능
}

dependencies {
    api("...")
}
```

---

## IDE 문제

### 17. IntelliJ Sync Failed

**증상:**
- IntelliJ에서 Gradle 동기화 실패

**해결:**
1. **캐시 무효화**: File → Invalidate Caches
2. **Gradle 재가져오기**: View → Tool Windows → Gradle → Refresh
3. **.idea 폴더 삭제**: 프로젝트 재가져오기
4. **Gradle JVM 확인**: Settings → Build → Gradle → Gradle JVM

---

### 18. Auto-completion Not Working

**증상:**
- Kotlin DSL에서 자동완성 안 됨

**해결:**
1. **Gradle 동기화**: Gradle 탭에서 Refresh
2. **캐시 무효화**: File → Invalidate Caches
3. **Kotlin 플러그인 업데이트**

---

## 진단 명령어

```bash
# 상세 로그
./gradlew build --info --stacktrace

# 의존성 문제 추적
./gradlew dependencyInsight --dependency <name>

# Task 실행 순서 확인
./gradlew build --dry-run

# Build Scan으로 분석
./gradlew build --scan

# Gradle 버전 확인
./gradlew --version

# Daemon 상태
./gradlew --status

# 시스템 정보
./gradlew properties
```

---

## 문제 해결 체크리스트

```markdown
## 빌드 실패 시 체크리스트

1. [ ] 에러 메시지 전체 확인
2. [ ] --stacktrace로 상세 정보 확인
3. [ ] Gradle 버전 확인 (./gradlew --version)
4. [ ] Java 버전 확인 (java -version)
5. [ ] settings.gradle.kts 확인
6. [ ] build.gradle.kts 문법 확인
7. [ ] 의존성 좌표 확인
8. [ ] 저장소 설정 확인
9. [ ] 캐시 삭제 후 재시도
10. [ ] Build Scan으로 분석
```

---

이전: [Appendix A: CLI Reference](A-cli-reference.md) | 다음: [Appendix C: Best Practices](C-best-practices.md)
