# Gradle 완벽 가이드

> Kotlin DSL 기반의 체계적인 Gradle 학습 교재

## 교재 소개

이 교재는 Gradle 빌드 도구를 처음 접하는 개발자부터 멀티 모듈 프로젝트를 구축하려는 개발자까지, 단계별로 Gradle을 학습할 수 있도록 구성되었습니다.

### 특징

- **Kotlin DSL 중심**: 타입 안전성과 IDE 지원의 장점을 활용
- **실습 중심**: 실제 프로젝트(settlement)를 기반으로 한 예제
- **단계별 학습**: 기초부터 고급까지 체계적인 커리큘럼
- **Gradle 8.x 기준**: 최신 기능과 모범 사례 반영

### 대상 독자

- Java/Kotlin 개발자 중 Gradle 입문자
- Maven에서 Gradle로 전환하려는 개발자
- 멀티 모듈 프로젝트 구축을 원하는 개발자
- Gradle 빌드 스크립트를 더 잘 이해하고 싶은 개발자

### 사전 요구사항

- Java 기본 문법 이해
- 터미널/명령줄 기본 사용법
- IDE 사용 경험 (IntelliJ IDEA 권장)

---

## 학습 로드맵

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Gradle 학습 로드맵                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Week 1          Week 2          Week 3          Week 4             │
│  ┌─────┐        ┌─────┐        ┌─────┐        ┌─────┐              │
│  │Part1│   →    │Part2│   →    │Part3│   →    │Part4│              │
│  │기초 │        │핵심 │        │Kotlin│       │멀티 │              │
│  │     │        │개념 │        │ DSL │        │모듈 │              │
│  └─────┘        └─────┘        └─────┘        └─────┘              │
│     │              │              │              │                  │
│     ▼              ▼              ▼              ▼                  │
│                                                                     │
│                     Week 5          Week 6                          │
│                    ┌─────┐        ┌─────┐                          │
│                    │Part5│   →    │Part6│                          │
│                    │고급 │        │실습 │                          │
│                    │주제 │        │    │                          │
│                    └─────┘        └─────┘                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 목차

### Part 1: Gradle 기초 (Fundamentals)

Gradle의 기본 개념과 동작 원리를 이해합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 01 | [Introduction](part1-fundamentals/01-introduction.md) | Gradle이란 무엇인가, Maven과의 비교 |
| 02 | [Installation & Wrapper](part1-fundamentals/02-installation-and-wrapper.md) | Gradle 설치와 Wrapper 이해 |
| 03 | [First Project](part1-fundamentals/03-first-project.md) | 첫 번째 Gradle 프로젝트 만들기 |
| 04 | [Build Lifecycle](part1-fundamentals/04-build-lifecycle.md) | 빌드의 3단계: Init → Config → Execution |
| 05 | [Gradle Daemon](part1-fundamentals/05-gradle-daemon.md) | Daemon을 통한 빌드 성능 향상 |

### Part 2: 핵심 개념 (Core Concepts)

Gradle 빌드 스크립트의 핵심 요소들을 학습합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 06 | [Project & Settings](part2-core-concepts/06-project-and-settings.md) | Project 객체와 settings.gradle.kts |
| 07 | [Build Scripts](part2-core-concepts/07-build-scripts.md) | build.gradle.kts 심층 이해 |
| 08 | [Tasks](part2-core-concepts/08-tasks.md) | Task 생성과 의존성 관리 |
| 09 | [Plugins](part2-core-concepts/09-plugins.md) | 플러그인 시스템 이해 |
| 10 | [Dependency Management](part2-core-concepts/10-dependency-management.md) | 의존성 선언과 관리 |

### Part 3: Kotlin DSL

Kotlin DSL의 장점과 활용법을 학습합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 11 | [Kotlin DSL Basics](part3-kotlin-dsl/11-kotlin-dsl-basics.md) | Kotlin DSL 기본 문법 |
| 12 | [Kotlin DSL Advanced](part3-kotlin-dsl/12-kotlin-dsl-advanced.md) | 고급 패턴과 기법 |
| 13 | [Migration from Groovy](part3-kotlin-dsl/13-migration-from-groovy.md) | Groovy에서 Kotlin으로 마이그레이션 |

### Part 4: 멀티 모듈 프로젝트 (Multi-Module)

대규모 프로젝트를 위한 멀티 모듈 구성을 학습합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 14 | [Multi-Module Introduction](part4-multi-module/14-multi-module-intro.md) | 멀티 모듈의 필요성과 설계 원칙 |
| 15 | [Project Structure](part4-multi-module/15-project-structure.md) | 효과적인 프로젝트 구조 설계 |
| 16 | [Module Dependencies](part4-multi-module/16-module-dependencies.md) | 모듈 간 의존성 관리 |
| 17 | [Convention Plugins](part4-multi-module/17-convention-plugins.md) | Convention Plugin으로 중복 제거 |
| 18 | [Shared Build Logic](part4-multi-module/18-shared-build-logic.md) | 공통 빌드 로직 추출 |

### Part 5: 고급 주제 (Advanced)

Gradle의 고급 기능을 학습합니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 19 | [Custom Tasks](part5-advanced/19-custom-tasks.md) | 커스텀 Task 클래스 작성 |
| 20 | [Custom Plugins](part5-advanced/20-custom-plugins.md) | Binary Plugin 개발 |
| 21 | [Build Optimization](part5-advanced/21-build-optimization.md) | 빌드 성능 최적화 |
| 22 | [Build Scans](part5-advanced/22-build-scans.md) | Build Scan으로 빌드 분석 |

### Part 6: 실습 프로젝트 (Practice)

실제 프로젝트를 분석하고 직접 구성해봅니다.

| 챕터 | 제목 | 설명 |
|:---:|------|------|
| 23 | [Settlement 프로젝트 분석](part6-practice/23-practice-settlement-analysis.md) | 실제 멀티 모듈 프로젝트 분석 |
| 24 | [Hands-on Practice](part6-practice/24-practice-hands-on.md) | 직접 멀티 모듈 프로젝트 구성 |
| 25 | [Exercises](part6-practice/25-practice-exercises.md) | 종합 연습 문제 |

### Appendix: 부록

| 부록 | 제목 | 설명 |
|:---:|------|------|
| A | [CLI Reference](appendix/A-cli-reference.md) | Gradle 명령어 레퍼런스 |
| B | [Troubleshooting](appendix/B-troubleshooting.md) | 흔한 문제와 해결 방법 |
| C | [Best Practices](appendix/C-best-practices.md) | Gradle 모범 사례 |

---

## 실습 환경

### 필수 요구사항

| 도구 | 버전 | 용도 |
|-----|------|------|
| JDK | 21 이상 | Java 컴파일 및 실행 |
| Gradle | 8.5 이상 | 빌드 도구 (Wrapper 사용 권장) |
| IDE | IntelliJ IDEA | 코드 편집 및 Gradle 지원 |

### 선택 요구사항

| 도구 | 버전 | 용도 |
|-----|------|------|
| Git | 최신 | 버전 관리 |
| Docker | 최신 | 컨테이너 빌드 실습 |

### 환경 확인

```bash
# Java 버전 확인
java -version

# Gradle 버전 확인 (설치된 경우)
gradle -v

# 또는 Wrapper 사용
./gradlew -v
```

---

## 실습 프로젝트 소개

이 교재에서는 **settlement** 프로젝트를 실습 예제로 활용합니다.

### 프로젝트 구조

```
settlement/
├── build.gradle.kts              # 루트 빌드 파일
├── settings.gradle.kts           # 프로젝트 설정
├── gradle.properties             # 버전 속성
├── gradle/wrapper/               # Gradle Wrapper
└── subprojects/
    ├── server/
    │   ├── settlement-api/       # REST API 서버
    │   ├── api-gateway/          # API Gateway
    │   └── settlement-batch/     # 배치 처리
    ├── repository/
    │   └── settlement-r2dbc-repository/  # 데이터 접근
    ├── client/
    │   ├── transfer-api-client/  # 외부 API 클라이언트
    │   └── fcm-client/           # FCM 클라이언트
    └── common/                   # 공통 모듈
```

### 기술 스택

- **Java 21** + **Spring Boot 3.2.5**
- **Spring WebFlux** (리액티브)
- **R2DBC** + **MariaDB**
- **Gradle 8.5** (Kotlin DSL)

---

## 학습 방법 권장

### 1. 순차적 학습

Part 1부터 순서대로 학습하는 것을 권장합니다. 각 파트는 이전 파트의 지식을 기반으로 합니다.

### 2. 실습 병행

각 챕터의 예제 코드를 직접 타이핑하고 실행해보세요. 복사-붙여넣기보다 직접 작성하는 것이 학습 효과가 높습니다.

### 3. 프로젝트 적용

학습한 내용을 자신의 프로젝트에 적용해보세요. 실제 문제를 해결하면서 깊이 있게 이해할 수 있습니다.

### 4. 공식 문서 참조

이 교재는 입문서입니다. 더 자세한 내용은 [Gradle 공식 문서](https://docs.gradle.org)를 참조하세요.

---

## 참고 자료

### 공식 문서

- [Gradle User Manual](https://docs.gradle.org/current/userguide/userguide.html)
- [Gradle DSL Reference](https://docs.gradle.org/current/dsl/)
- [Gradle Kotlin DSL Primer](https://docs.gradle.org/current/userguide/kotlin_dsl.html)

### 추가 학습

- [Gradle Guides](https://gradle.org/guides/)
- [Gradle Build Scans](https://scans.gradle.com/)
- [Gradle Forums](https://discuss.gradle.org/)

---

## 버전 정보

| 항목 | 버전 |
|-----|------|
| 교재 버전 | 1.0.0 |
| 작성일 | 2025-01 |
| Gradle 기준 버전 | 8.5 |
| Kotlin 기준 버전 | 1.9.x |

---

다음 챕터: [Chapter 01: Introduction](part1-fundamentals/01-introduction.md)
