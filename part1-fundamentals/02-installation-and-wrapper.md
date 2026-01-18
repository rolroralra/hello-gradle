# Chapter 02: Installation & Wrapper

> Gradle 설치와 Gradle Wrapper 이해하기

## 학습 목표

- Gradle을 설치하는 여러 방법을 이해한다
- Gradle Wrapper의 개념과 중요성을 파악한다
- Wrapper 설정 파일을 이해하고 관리할 수 있다
- Wrapper 버전을 업그레이드할 수 있다

## 사전 요구사항

- JDK 17 이상 설치
- 터미널 기본 사용법

---

## 1. Gradle 설치

### 1.1 설치 방법 비교

| 방법 | 장점 | 단점 | 권장 상황 |
|-----|------|------|---------|
| **SDKMAN** | 버전 관리 용이 | Unix 계열만 지원 | Linux/Mac 개발자 |
| **Homebrew** | Mac에서 간편 | Mac 전용 | Mac 사용자 |
| **수동 설치** | 모든 OS 지원 | 수동 관리 필요 | 특수한 환경 |
| **Wrapper** | 버전 일관성 보장 | 프로젝트별 설정 | 모든 상황 (권장) |

### 1.2 SDKMAN으로 설치 (권장 - Unix/Mac)

```bash
# SDKMAN 설치
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Gradle 설치
sdk install gradle

# 특정 버전 설치
sdk install gradle 8.5

# 버전 확인
gradle -v
```

### 1.3 Homebrew로 설치 (Mac)

```bash
# Gradle 설치
brew install gradle

# 버전 확인
gradle -v
```

### 1.4 수동 설치

1. [Gradle 릴리스 페이지](https://gradle.org/releases/)에서 다운로드
2. 압축 해제
3. 환경 변수 설정

```bash
# 환경 변수 설정 (~/.bashrc 또는 ~/.zshrc)
export GRADLE_HOME=/opt/gradle/gradle-8.5
export PATH=$PATH:$GRADLE_HOME/bin
```

### 1.5 설치 확인

```bash
$ gradle -v

------------------------------------------------------------
Gradle 8.5
------------------------------------------------------------

Build time:   2023-11-29 14:08:57 UTC
Revision:     28aca86a7180baa17117e0e5ba01f04c3f4c0a5f

Kotlin:       1.9.20
Groovy:       3.0.17
Ant:          Apache Ant(TM) version 1.10.13
JVM:          21.0.1 (Eclipse Adoptium 21.0.1+12-LTS)
OS:           Mac OS X 14.0 aarch64
```

---

## 2. Gradle Wrapper란?

### 2.1 Wrapper의 개념

**Gradle Wrapper**는 프로젝트에 포함된 Gradle 실행 스크립트로, 특정 버전의 Gradle을 자동으로 다운로드하고 실행합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Gradle Wrapper 동작 원리                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   개발자 A (Mac)      개발자 B (Windows)     CI 서버            │
│        │                    │                   │               │
│        │                    │                   │               │
│        ▼                    ▼                   ▼               │
│   ./gradlew build      gradlew.bat build   ./gradlew build     │
│        │                    │                   │               │
│        └─────────────┬──────┴───────────────────┘               │
│                      │                                          │
│                      ▼                                          │
│             ┌─────────────────┐                                 │
│             │ Wrapper가 지정된│                                 │
│             │ Gradle 버전을   │                                 │
│             │ 자동 다운로드   │                                 │
│             └─────────────────┘                                 │
│                      │                                          │
│                      ▼                                          │
│             ┌─────────────────┐                                 │
│             │ 모든 환경에서   │                                 │
│             │ 동일한 버전으로 │                                 │
│             │ 빌드 실행       │                                 │
│             └─────────────────┘                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Wrapper를 사용해야 하는 이유

1. **버전 일관성**: 모든 개발자와 CI 서버가 동일한 Gradle 버전 사용
2. **설치 불필요**: Gradle이 설치되어 있지 않아도 빌드 가능
3. **버전 관리**: 프로젝트와 함께 Gradle 버전 관리
4. **재현 가능한 빌드**: 어느 환경에서든 동일한 빌드 결과

### 2.3 Wrapper 파일 구조

```
my-project/
├── gradlew                   # Unix 실행 스크립트
├── gradlew.bat               # Windows 실행 스크립트
└── gradle/
    └── wrapper/
        ├── gradle-wrapper.jar        # Wrapper 실행 코드
        └── gradle-wrapper.properties # Wrapper 설정
```

---

## 3. Wrapper 설정 파일

### 3.1 gradle-wrapper.properties

```properties
# gradle/wrapper/gradle-wrapper.properties

distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.5-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

### 3.2 설정 항목 설명

| 항목 | 설명 | 예시 |
|-----|------|------|
| `distributionUrl` | Gradle 배포판 다운로드 URL | gradle-8.5-bin.zip |
| `distributionBase` | 배포판 저장 기본 경로 | GRADLE_USER_HOME |
| `distributionPath` | 배포판 저장 하위 경로 | wrapper/dists |
| `zipStoreBase` | 다운로드된 ZIP 저장 기본 경로 | GRADLE_USER_HOME |
| `zipStorePath` | 다운로드된 ZIP 저장 하위 경로 | wrapper/dists |
| `networkTimeout` | 다운로드 타임아웃 (ms) | 10000 |
| `validateDistributionUrl` | URL 유효성 검증 여부 | true |

### 3.3 배포판 유형

```properties
# bin: 바이너리만 포함 (권장)
distributionUrl=https\://services.gradle.org/distributions/gradle-8.5-bin.zip

# all: 소스 코드와 문서 포함 (IDE 통합 시 권장)
distributionUrl=https\://services.gradle.org/distributions/gradle-8.5-all.zip
```

| 유형 | 크기 | 용도 |
|-----|------|------|
| `bin` | ~100MB | CI/CD, 일반 빌드 |
| `all` | ~200MB | IDE 통합, 소스 참조 |

---

## 4. Wrapper 생성 및 관리

### 4.1 Wrapper 생성

```bash
# 기본 버전으로 Wrapper 생성
gradle wrapper

# 특정 버전으로 Wrapper 생성
gradle wrapper --gradle-version 8.5

# 배포판 유형 지정
gradle wrapper --gradle-version 8.5 --distribution-type all
```

### 4.2 Wrapper 버전 업그레이드

```bash
# 방법 1: wrapper 태스크 사용
./gradlew wrapper --gradle-version 8.6

# 방법 2: gradle-wrapper.properties 직접 수정
# distributionUrl 값 변경
```

### 4.3 현재 버전 확인

```bash
# Wrapper 버전 확인
./gradlew --version

# 또는 properties 파일 확인
cat gradle/wrapper/gradle-wrapper.properties | grep distributionUrl
```

---

## 5. Wrapper 사용하기

### 5.1 기본 사용법

```bash
# Unix/Mac
./gradlew <task>

# Windows
gradlew.bat <task>

# 예시
./gradlew build
./gradlew clean
./gradlew test
```

### 5.2 주요 옵션

```bash
# 디버그 모드
./gradlew build --debug

# 스택 트레이스 출력
./gradlew build --stacktrace

# 빌드 스캔 생성
./gradlew build --scan

# 오프라인 모드
./gradlew build --offline

# 캐시 무시하고 전체 빌드
./gradlew build --rerun-tasks
```

### 5.3 첫 실행 시 동작

```bash
$ ./gradlew build

Downloading https://services.gradle.org/distributions/gradle-8.5-bin.zip
..........10%..........20%..........30%..........40%..........50%
..........60%..........70%..........80%..........90%..........100%

> Task :compileJava
> Task :processResources
> Task :classes
> Task :jar
> Task :assemble
> Task :compileTestJava
> Task :processTestResources
> Task :testClasses
> Task :test
> Task :check
> Task :build

BUILD SUCCESSFUL in 45s
```

---

## 6. 실습: settlement 프로젝트의 Wrapper

### 6.1 현재 설정 확인

```bash
# settlement 프로젝트의 Wrapper 설정
cat gradle/wrapper/gradle-wrapper.properties
```

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.5-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

### 6.2 버전 정보

- **Gradle 버전**: 8.5
- **배포판 유형**: bin (바이너리만)
- **네트워크 타임아웃**: 10초

### 6.3 버전 확인 실행

```bash
$ ./gradlew --version

------------------------------------------------------------
Gradle 8.5
------------------------------------------------------------

Build time:   2023-11-29 14:08:57 UTC
Revision:     28aca86a7180baa17117e0e5ba01f04c3f4c0a5f

Kotlin:       1.9.20
Groovy:       3.0.17
Ant:          Apache Ant(TM) version 1.10.13
JVM:          21.0.1 (Eclipse Adoptium 21.0.1+12-LTS)
OS:           Mac OS X 14.0 aarch64
```

---

## 7. 버전 관리 고려사항

### 7.1 Git에 포함해야 하는 파일

```gitignore
# .gitignore - Wrapper 관련 파일은 커밋해야 함!

# 아래 파일들은 반드시 버전 관리에 포함
# gradle/wrapper/gradle-wrapper.jar ← 커밋
# gradle/wrapper/gradle-wrapper.properties ← 커밋
# gradlew ← 커밋
# gradlew.bat ← 커밋

# 빌드 산출물만 제외
build/
.gradle/
```

### 7.2 Wrapper JAR 파일 검증

보안을 위해 Wrapper JAR 파일의 체크섬을 검증할 수 있습니다:

```bash
# SHA-256 체크섬 검증
./gradlew wrapper --gradle-version 8.5 --validate-distribution-url
```

---

## 8. 문제 해결

### 8.1 다운로드 실패

```bash
# 네트워크 타임아웃 증가
# gradle-wrapper.properties에서
networkTimeout=60000

# 또는 프록시 설정
# gradle.properties에서
systemProp.http.proxyHost=proxy.company.com
systemProp.http.proxyPort=8080
```

### 8.2 권한 문제 (Unix)

```bash
# 실행 권한 부여
chmod +x gradlew
```

### 8.3 캐시된 배포판 삭제

```bash
# Gradle 캐시 위치 확인
ls ~/.gradle/wrapper/dists/

# 특정 버전 삭제
rm -rf ~/.gradle/wrapper/dists/gradle-8.5-bin/
```

---

## 정리

### 핵심 포인트

1. **Wrapper 사용을 권장**
   - 버전 일관성 보장
   - 설치 없이 빌드 가능
   - CI/CD 환경에서 필수

2. **주요 파일**
   - `gradlew`, `gradlew.bat`: 실행 스크립트
   - `gradle-wrapper.properties`: 버전 설정
   - `gradle-wrapper.jar`: Wrapper 로직

3. **버전 관리**
   - Wrapper 파일은 반드시 Git에 커밋
   - 팀 전체가 동일한 버전 사용

### 다음 단계

다음 챕터에서는 첫 번째 Gradle 프로젝트를 만들어봅니다.

---

## 연습 문제

1. Gradle Wrapper를 사용해야 하는 이유 3가지를 설명하세요.

2. `gradle-8.5-bin.zip`과 `gradle-8.5-all.zip`의 차이점은 무엇인가요?

3. 프로젝트의 Gradle 버전을 8.6으로 업그레이드하는 명령어를 작성하세요.

4. Wrapper 파일 중 Git에 커밋하지 않아도 되는 파일은?
   - a) gradlew
   - b) gradlew.bat
   - c) gradle-wrapper.jar
   - d) build/

---

## 참고 자료

- [Gradle Wrapper 공식 문서](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
- [Gradle Releases](https://gradle.org/releases/)
- [SDKMAN](https://sdkman.io/)

---

이전: [Chapter 01: Introduction](01-introduction.md) | 다음: [Chapter 03: First Project](03-first-project.md)
