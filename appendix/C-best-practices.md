# Appendix C: Best Practices

> Gradle 모범 사례

## 프로젝트 구조

### 1. 명확한 모듈 분리

```
✓ 좋은 예
project/
├── app/              # 실행 가능한 애플리케이션
├── domain/           # 도메인 로직
├── infra/            # 인프라스트럭처
└── common/           # 공통 유틸리티

✗ 나쁜 예
project/
├── module1/          # 불명확한 이름
├── module2/
└── utils/            # 너무 일반적
```

### 2. 의존성 방향 유지

```
✓ 좋은 예
app → domain → common
app → infra → common

✗ 나쁜 예
app ↔ domain (양방향 의존)
common → domain (하위가 상위에 의존)
```

---

## 빌드 스크립트

### 3. 버전 중앙 관리

```kotlin
// ✓ 좋은 예: Version Catalogs
// gradle/libs.versions.toml
[versions]
spring-boot = "3.3.0"

[libraries]
spring-boot-starter-web = { module = "org.springframework.boot:spring-boot-starter-web" }

// 사용
dependencies {
    implementation(libs.spring.boot.starter.web)
}

// ✗ 나쁜 예: 하드코딩
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web:3.3.0")
}
```

### 4. Convention Plugin 활용

```kotlin
// ✓ 좋은 예: Convention Plugin
plugins {
    id("my-java-conventions")
}

// ✗ 나쁜 예: 중복된 설정
// 모든 모듈에 동일한 설정 반복
plugins {
    java
}
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}
// ...
```

### 5. apply false 활용

```kotlin
// ✓ 좋은 예: 루트에서 버전만 선언
plugins {
    id("org.springframework.boot") version "3.3.0" apply false
}

// 서브 프로젝트에서 버전 없이 적용
plugins {
    id("org.springframework.boot")
}

// ✗ 나쁜 예: 매번 버전 명시
plugins {
    id("org.springframework.boot") version "3.3.0"
}
```

---

## 의존성 관리

### 6. 적절한 Configuration 사용

```kotlin
// ✓ 좋은 예
dependencies {
    // 구현에만 필요
    implementation("com.google.guava:guava")

    // 공개 API에 노출
    api("com.example:public-api")

    // 컴파일 시에만 필요
    compileOnly("org.projectlombok:lombok")

    // 런타임에만 필요
    runtimeOnly("com.mysql:mysql-connector-j")
}

// ✗ 나쁜 예: 모든 것을 implementation
dependencies {
    implementation("...")  // 공개 API도 implementation?
    implementation("...")  // 런타임만 필요한데?
}
```

### 7. 불필요한 의존성 제거

```kotlin
// ✓ 좋은 예: 명시적 제외
dependencies {
    implementation("com.example:library") {
        exclude(group = "commons-logging")
    }
}

// 사용하지 않는 의존성 확인
// ./gradlew dependencies --configuration runtimeClasspath
```

---

## Task 작성

### 8. Input/Output 명시

```kotlin
// ✓ 좋은 예: Incremental Build 지원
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

// ✗ 나쁜 예: 매번 실행
tasks.register("myTask") {
    doLast {
        file("output.txt").writeText("content")
    }
}
```

### 9. Provider API 사용

```kotlin
// ✓ 좋은 예: 지연 평가
tasks.register("myTask") {
    val version = providers.provider { project.version }
    doLast {
        println(version.get())
    }
}

// ✗ 나쁜 예: 즉시 평가
tasks.register("myTask") {
    val version = project.version  // Configuration 시점에 평가
    doLast {
        println(version)
    }
}
```

---

## 성능 최적화

### 10. 권장 설정

```properties
# gradle.properties
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC
```

### 11. 불필요한 작업 피하기

```kotlin
// ✓ 좋은 예: 필요할 때만 실행
tasks.test {
    onlyIf { !project.hasProperty("skipTests") }
}

// 불필요한 Task 비활성화
tasks.named<BootJar>("bootJar") {
    enabled = false  // 라이브러리 모듈
}
```

### 12. Configuration 단계 최소화

```kotlin
// ✓ 좋은 예: Execution 단계에서 무거운 작업
tasks.register("heavyTask") {
    doLast {
        // 실제 작업
    }
}

// ✗ 나쁜 예: Configuration 단계에서 무거운 작업
val result = heavyComputation()  // Configuration마다 실행됨
tasks.register("task") {
    doLast {
        println(result)
    }
}
```

---

## 유지보수

### 13. 명확한 문서화

```kotlin
// ✓ 좋은 예: 설명 추가
tasks.register("generateDocs") {
    group = "documentation"
    description = "Generates API documentation from source code"

    doLast {
        // ...
    }
}

// gradle.properties에 주석
# 빌드 성능 최적화 설정
org.gradle.parallel=true
```

### 14. Wrapper 버전 관리

```bash
# ✓ 좋은 예: 정기적 업데이트
./gradlew wrapper --gradle-version 8.5

# gradle-wrapper.properties를 Git에 커밋
```

### 15. Build Scan 활용

```bash
# ✓ 좋은 예: 문제 발생 시 분석
./gradlew build --scan

# CI에서 자동 생성
./gradlew build --scan || true
```

---

## 체크리스트

### 신규 프로젝트 설정

```markdown
## 신규 프로젝트 체크리스트

### 기본 설정
- [ ] Gradle Wrapper 설정 (최신 버전)
- [ ] gradle.properties 최적화 설정
- [ ] settings.gradle.kts 프로젝트 이름
- [ ] .gitignore에 빌드 출력 추가

### 의존성 관리
- [ ] Version Catalogs 설정
- [ ] 저장소 설정 (mavenCentral)
- [ ] 의존성 Configuration 적절히 사용

### 멀티 모듈 (해당 시)
- [ ] 모듈 구조 설계
- [ ] Convention Plugin 작성
- [ ] 의존성 방향 검증

### 성능
- [ ] Daemon 활성화
- [ ] 병렬 빌드 활성화
- [ ] Build Cache 활성화
```

### 코드 리뷰

```markdown
## Gradle 코드 리뷰 체크리스트

- [ ] 버전 하드코딩 없음
- [ ] 적절한 Configuration 사용 (api vs implementation)
- [ ] Task에 Input/Output 명시
- [ ] Provider API 사용
- [ ] 불필요한 의존성 없음
- [ ] Configuration 단계 무거운 작업 없음
- [ ] 설명과 그룹 지정됨
```

---

## Anti-Patterns

### 피해야 할 패턴

| Anti-Pattern | 문제점 | 대안 |
|-------------|-------|------|
| 버전 하드코딩 | 유지보수 어려움 | Version Catalogs |
| 모든 것에 implementation | 불필요한 전파 | 적절한 Configuration |
| Configuration에서 I/O | 빌드 느림 | Execution에서 수행 |
| 순환 의존성 | 빌드 불가 | 모듈 재설계 |
| 너무 많은 subprojects 설정 | 유연성 부족 | Convention Plugin |
| 캐시 무시 | 빌드 느림 | Input/Output 명시 |

---

## 참고 자료

- [Gradle Best Practices](https://docs.gradle.org/current/userguide/best_practices.html)
- [Performance Best Practices](https://docs.gradle.org/current/userguide/performance.html)
- [Structuring Large Projects](https://docs.gradle.org/current/userguide/structuring_software_products.html)

---

이전: [Appendix B: Troubleshooting](B-troubleshooting.md) | [처음으로](../README.md)
