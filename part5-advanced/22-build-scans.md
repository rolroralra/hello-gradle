# Chapter 22: Build Scans

> Build Scan으로 빌드 분석하기

## 학습 목표

- Build Scan의 개념과 용도를 이해한다
- Build Scan을 설정하고 생성하는 방법을 익힌다
- Build Scan 데이터를 분석할 수 있다
- 팀과 Build Scan을 공유하는 방법을 파악한다

## 사전 요구사항

- Chapter 21 완료
- Gradle 빌드 최적화 이해

---

## 1. Build Scan이란?

### 1.1 정의

**Build Scan**은 Gradle 빌드의 상세한 정보를 제공하는 웹 기반 분석 도구입니다.

### 1.2 주요 기능

```
┌─────────────────────────────────────────────────────────────────┐
│                    Build Scan 제공 정보                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Performance                                                   │
│   ├─ 빌드 시간 분석                                            │
│   ├─ Task 실행 타임라인                                        │
│   └─ 병목 지점 식별                                            │
│                                                                 │
│   Dependencies                                                  │
│   ├─ 의존성 그래프                                             │
│   ├─ 버전 충돌 분석                                            │
│   └─ 사용되지 않는 의존성                                       │
│                                                                 │
│   Build Configuration                                          │
│   ├─ 플러그인 목록                                             │
│   ├─ Task 설정                                                 │
│   └─ 시스템 속성                                               │
│                                                                 │
│   Tests                                                        │
│   ├─ 테스트 결과                                               │
│   ├─ 실패한 테스트 상세                                        │
│   └─ 테스트 실행 시간                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Build Scan 설정

### 2.1 명령줄에서 생성

```bash
# 간단한 방법
./gradlew build --scan

# 첫 실행 시 이용약관 동의 프롬프트
Do you accept the Gradle Terms of Service? [yes, no]
> yes

# 빌드 완료 후 URL 제공
BUILD SUCCESSFUL in 45s

Publishing build scan...
https://gradle.com/s/abcdefghijk
```

### 2.2 플러그인으로 설정

```kotlin
// settings.gradle.kts
plugins {
    id("com.gradle.develocity") version "3.17"
}

develocity {
    buildScan {
        termsOfUseUrl.set("https://gradle.com/help/legal-terms-of-use")
        termsOfUseAgree.set("yes")
    }
}
```

### 2.3 자동 게시 설정

```kotlin
// settings.gradle.kts
plugins {
    id("com.gradle.develocity") version "3.17"
}

develocity {
    buildScan {
        termsOfUseUrl.set("https://gradle.com/help/legal-terms-of-use")
        termsOfUseAgree.set("yes")

        // 항상 게시
        publishing.onlyIf { true }

        // 실패 시에만 게시
        // publishing.onlyIf { it.buildResult.failures.isNotEmpty() }

        // CI에서만 게시
        // publishing.onlyIf { System.getenv("CI") != null }
    }
}
```

### 2.4 태그와 값 추가

```kotlin
// settings.gradle.kts
develocity {
    buildScan {
        termsOfUseUrl.set("https://gradle.com/help/legal-terms-of-use")
        termsOfUseAgree.set("yes")

        // 태그 추가
        tag("CI")
        tag(if (System.getenv("CI") != null) "CI" else "LOCAL")

        // 커스텀 값 추가
        value("Git Branch", System.getenv("GIT_BRANCH") ?: "unknown")
        value("Build Number", System.getenv("BUILD_NUMBER") ?: "local")

        // 링크 추가
        link("GitHub", "https://github.com/example/project")
    }
}
```

---

## 3. Build Scan 분석

### 3.1 Performance 탭

```
Performance 탭에서 확인할 수 있는 정보:

1. Summary
   - 총 빌드 시간
   - 각 단계별 시간 (Init, Configuration, Execution)

2. Timeline
   - Task 실행 순서
   - 병렬 실행 현황
   - 각 Task 소요 시간

3. Task execution
   - 실행된 모든 Task 목록
   - Task 상태 (SUCCESS, UP-TO-DATE, FROM-CACHE)
   - 소요 시간 정렬
```

### 3.2 Task 상태 이해

| 상태 | 의미 |
|-----|------|
| `SUCCESS` | 정상 실행 완료 |
| `UP-TO-DATE` | Input 변경 없어 스킵 |
| `FROM-CACHE` | Build Cache에서 복원 |
| `SKIPPED` | 조건부 스킵 |
| `NO-SOURCE` | 소스 없어 스킵 |
| `FAILED` | 실행 실패 |

### 3.3 Dependencies 탭

```
Dependencies 탭에서 확인할 수 있는 정보:

1. Resolved Dependencies
   - 실제로 해결된 의존성 버전
   - 의존성 트리 구조

2. Dependency Resolution
   - 해결 시간
   - 해결된 저장소

3. Conflicts
   - 버전 충돌 발생 지점
   - 최종 선택된 버전
```

### 3.4 Tests 탭

```
Tests 탭에서 확인할 수 있는 정보:

1. Test Summary
   - 총 테스트 수
   - 성공/실패/스킵 수

2. Failed Tests
   - 실패 원인 상세
   - 스택 트레이스
   - 기대값 vs 실제값

3. Slow Tests
   - 실행 시간 순 정렬
   - 병목 테스트 식별
```

---

## 4. 빌드 문제 진단

### 4.1 느린 빌드 분석

```
1. Performance → Timeline 확인
   - 가장 오래 걸리는 Task 식별
   - 병렬화 가능 여부 확인

2. Performance → Build phases 확인
   - Configuration 시간이 길면: 빌드 스크립트 최적화
   - Execution 시간이 길면: Task 최적화

3. Performance → Task execution 확인
   - FROM-CACHE 비율 확인
   - UP-TO-DATE 비율 확인
```

### 4.2 의존성 문제 분석

```
1. Dependencies → 검색 기능
   - 특정 라이브러리 검색
   - 어떤 경로로 포함되는지 확인

2. Dependencies → Conflicts
   - 버전 충돌 확인
   - 어떤 버전이 선택되었는지 확인

3. Dependencies → Failed resolution
   - 해결 실패한 의존성
   - 저장소 설정 문제
```

### 4.3 테스트 실패 분석

```
1. Tests → Failed tests
   - 실패 원인 확인
   - 스택 트레이스 분석

2. Tests → Console output
   - 테스트 실행 로그
   - 디버그 정보

3. Tests → Test comparison
   - 이전 빌드와 비교
   - 새로 실패한 테스트 식별
```

---

## 5. 팀 협업

### 5.1 Build Scan 공유

```bash
# Build Scan URL 공유
https://gradle.com/s/abcdefghijk

# 링크를 통해 누구나 접근 가능 (만료 전까지)
```

### 5.2 Develocity (유료)

```kotlin
// settings.gradle.kts
plugins {
    id("com.gradle.develocity") version "3.17"
}

develocity {
    server.set("https://ge.example.com")

    buildScan {
        uploadInBackground.set(false)
    }
}
```

### 5.3 CI/CD 통합

```yaml
# GitHub Actions 예시
- name: Build with Gradle
  run: ./gradlew build --scan

- name: Publish Build Scan URL
  if: always()
  run: echo "Build Scan: ${{ steps.gradle.outputs.build-scan-url }}"
```

---

## 6. 실전 활용

### 6.1 실패한 빌드 디버깅

```bash
# 실패한 빌드 스캔 생성
./gradlew build --scan

# Build Scan에서 확인:
# 1. Console output → 에러 메시지
# 2. Failed tests → 실패 원인
# 3. Task → 실패한 Task 상세
```

### 6.2 성능 회귀 감지

```kotlin
// settings.gradle.kts
develocity {
    buildScan {
        termsOfUseUrl.set("https://gradle.com/help/legal-terms-of-use")
        termsOfUseAgree.set("yes")

        // 빌드 시간 캡처
        buildFinished {
            value("Total Build Time", buildTime.toString())
        }
    }
}
```

### 6.3 의존성 업데이트 영향 분석

```bash
# 의존성 업데이트 전
./gradlew dependencies --scan

# 의존성 업데이트 후
./gradlew dependencies --scan

# 두 Build Scan 비교
```

---

## 7. Build Scan 설정 예제

### 7.1 전체 설정

```kotlin
// settings.gradle.kts
plugins {
    id("com.gradle.develocity") version "3.17"
}

develocity {
    buildScan {
        termsOfUseUrl.set("https://gradle.com/help/legal-terms-of-use")
        termsOfUseAgree.set("yes")

        // CI에서만 자동 게시
        publishing.onlyIf {
            System.getenv("CI") != null
        }

        // 태그 추가
        if (System.getenv("CI") != null) {
            tag("CI")
            System.getenv("GITHUB_ACTIONS")?.let { tag("GitHub Actions") }
            System.getenv("JENKINS_URL")?.let { tag("Jenkins") }
        } else {
            tag("LOCAL")
        }

        // Git 정보
        System.getenv("GIT_BRANCH")?.let { value("Git Branch", it) }
        System.getenv("GIT_COMMIT")?.let { value("Git Commit", it) }

        // 빌드 환경 정보
        value("Java Version", System.getProperty("java.version"))
        value("OS", System.getProperty("os.name"))

        // 링크
        link("Repository", "https://github.com/example/project")
        link("CI Build", System.getenv("BUILD_URL") ?: "")

        // 실패 시 캡처 옵션
        capture {
            resourceUsage.set(true)
            fileFingerprints.set(true)
        }
    }
}
```

### 7.2 build.gradle.kts에서 추가 정보

```kotlin
// build.gradle.kts
plugins {
    java
}

// Build Scan에 추가 정보
if (gradle.startParameter.isBuildScan) {
    gradle.buildFinished {
        // 빌드 완료 후 추가 정보 기록
    }
}
```

---

## 8. 보안 고려사항

### 8.1 민감 정보 제외

```kotlin
develocity {
    buildScan {
        // 환경 변수 캡처 비활성화
        capture {
            fileFingerprints.set(false)
        }

        // 특정 값 마스킹
        obfuscation {
            hostname { "<hidden>" }
            ipAddresses { listOf("<hidden>") }
            environment { name, _ ->
                if (name.contains("SECRET") || name.contains("KEY")) {
                    "<masked>"
                } else {
                    it
                }
            }
        }
    }
}
```

### 8.2 접근 제어

```kotlin
develocity {
    buildScan {
        // 인증된 사용자만 접근 (Develocity)
        server.set("https://ge.example.com")

        // 또는 게시 제한
        publishing.onlyIf {
            System.getenv("PUBLISH_BUILD_SCAN") == "true"
        }
    }
}
```

---

## 정리

### 핵심 포인트

1. **Build Scan 용도**
   - 빌드 성능 분석
   - 의존성 문제 진단
   - 테스트 실패 분석

2. **설정 방법**
   - `--scan` 옵션
   - Develocity 플러그인

3. **분석 영역**
   - Performance: 시간, 병렬화
   - Dependencies: 의존성 그래프
   - Tests: 테스트 결과

4. **팀 협업**
   - URL 공유
   - CI/CD 통합

### Part 5 완료

Part 5에서 고급 주제를 학습했습니다:
- 커스텀 Task 작성
- 커스텀 Plugin 개발
- 빌드 최적화 기법
- Build Scan 활용

---

## 연습 문제

1. Build Scan에서 확인할 수 있는 주요 정보 3가지를 설명하세요.

2. Task 상태 중 FROM-CACHE와 UP-TO-DATE의 차이는?

3. Build Scan을 팀과 공유하는 방법은?

---

## 참고 자료

- [Build Scans](https://scans.gradle.com/)
- [Develocity Plugin](https://docs.gradle.com/develocity/gradle-plugin/)
- [Build Scan User Manual](https://docs.gradle.com/build-scan-plugin/)

---

이전: [Chapter 21: Build Optimization](21-build-optimization.md) | 다음: [Part 6: Practice](../part6-practice/23-practice-settlement-analysis.md)
