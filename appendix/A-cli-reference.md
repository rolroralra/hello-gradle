# Appendix A: CLI Reference

> Gradle 명령줄 레퍼런스

## 기본 명령어

### 빌드 실행

```bash
# 기본 빌드
./gradlew build

# 클린 빌드
./gradlew clean build

# 특정 Task 실행
./gradlew <taskName>

# 여러 Task 실행
./gradlew clean test build
```

### 프로젝트 정보

```bash
# 프로젝트 목록
./gradlew projects

# Task 목록
./gradlew tasks

# 모든 Task (숨겨진 것 포함)
./gradlew tasks --all

# 특정 그룹 Task
./gradlew tasks --group=build
```

### 의존성

```bash
# 의존성 트리
./gradlew dependencies

# 특정 Configuration
./gradlew dependencies --configuration runtimeClasspath

# 의존성 추적
./gradlew dependencyInsight --dependency <name>

# 의존성 리포트 (HTML)
./gradlew dependencyReport
```

---

## 빌드 옵션

### 실행 제어

| 옵션 | 설명 |
|-----|------|
| `--dry-run` / `-m` | Task를 실행하지 않고 어떤 Task가 실행될지 표시 |
| `--continue` | 실패해도 계속 진행 |
| `--rerun-tasks` | 캐시 무시하고 모든 Task 재실행 |
| `--offline` | 오프라인 모드 (네트워크 접근 안 함) |

```bash
# 드라이런
./gradlew build --dry-run

# 실패해도 계속
./gradlew test --continue

# 캐시 무시
./gradlew build --rerun-tasks
```

### 로깅

| 옵션 | 설명 |
|-----|------|
| `-q` / `--quiet` | 에러만 출력 |
| `-w` / `--warn` | 경고 이상 출력 |
| `-i` / `--info` | 정보 레벨 출력 |
| `-d` / `--debug` | 디버그 출력 |
| `--stacktrace` | 스택 트레이스 출력 |
| `--full-stacktrace` | 전체 스택 트레이스 |

```bash
# 디버그 모드
./gradlew build --debug

# 스택 트레이스
./gradlew build --stacktrace
```

### 성능

| 옵션 | 설명 |
|-----|------|
| `--parallel` | 병렬 실행 |
| `--no-parallel` | 병렬 실행 비활성화 |
| `--max-workers=<n>` | 최대 Worker 수 |
| `--build-cache` | 빌드 캐시 활성화 |
| `--no-build-cache` | 빌드 캐시 비활성화 |
| `--configuration-cache` | Configuration 캐시 활성화 |

```bash
# 병렬 빌드
./gradlew build --parallel

# Worker 수 지정
./gradlew build --max-workers=4

# 캐시 사용
./gradlew build --build-cache
```

---

## Daemon 관리

```bash
# Daemon 상태 확인
./gradlew --status

# Daemon 중지
./gradlew --stop

# Daemon 없이 실행
./gradlew build --no-daemon

# 새 Daemon으로 실행
./gradlew build --daemon
```

---

## 프로파일링

```bash
# 빌드 프로파일
./gradlew build --profile
# → build/reports/profile/profile-*.html

# Build Scan
./gradlew build --scan
```

---

## 멀티 프로젝트

### 특정 프로젝트 대상

```bash
# 특정 프로젝트의 Task
./gradlew :app:build
./gradlew :server:settlement-api:test

# 현재 디렉토리 기준
cd app && ../gradlew build
```

### 프로젝트 필터

```bash
# 특정 프로젝트 제외
./gradlew build -x :app:test

# 특정 Task 제외
./gradlew build -x test
```

---

## 속성 전달

### 프로젝트 속성

```bash
# -P 옵션
./gradlew build -PmyProperty=value

# 환경 변수
ORG_GRADLE_PROJECT_myProperty=value ./gradlew build
```

### 시스템 속성

```bash
# -D 옵션
./gradlew build -Dorg.gradle.jvmargs=-Xmx4g

# gradle.properties
# org.gradle.jvmargs=-Xmx4g
```

---

## Wrapper 관리

```bash
# Wrapper 생성
gradle wrapper

# 특정 버전으로 생성
gradle wrapper --gradle-version 8.5

# 배포 타입 지정 (all: 소스 포함)
gradle wrapper --gradle-version 8.5 --distribution-type all

# Wrapper 업그레이드
./gradlew wrapper --gradle-version 8.6
```

---

## 자주 사용하는 조합

### 개발 중

```bash
# 빠른 빌드 (테스트 제외)
./gradlew build -x test

# 변경된 테스트만
./gradlew test --fail-fast

# 특정 테스트만
./gradlew test --tests "*ServiceTest"
```

### CI/CD

```bash
# 클린 빌드 + 프로파일
./gradlew clean build --profile

# 캐시 활용 빌드
./gradlew build --build-cache --parallel

# Build Scan 생성
./gradlew build --scan
```

### 디버깅

```bash
# 상세 로그
./gradlew build --info --stacktrace

# Task 실행 순서 확인
./gradlew build --dry-run

# 의존성 문제 추적
./gradlew dependencyInsight --dependency problematic-lib
```

---

## 환경 변수

| 변수 | 설명 |
|-----|------|
| `GRADLE_HOME` | Gradle 설치 디렉토리 |
| `GRADLE_USER_HOME` | 사용자 Gradle 디렉토리 (기본: ~/.gradle) |
| `GRADLE_OPTS` | Gradle JVM 옵션 |
| `JAVA_HOME` | Java 설치 디렉토리 |

```bash
# 예시
export GRADLE_USER_HOME=/custom/gradle
export GRADLE_OPTS="-Xmx2g -Dorg.gradle.daemon=true"
```

---

## 명령어 요약표

| 카테고리 | 명령어 | 설명 |
|---------|--------|------|
| 빌드 | `./gradlew build` | 전체 빌드 |
| 빌드 | `./gradlew clean` | 빌드 출력 삭제 |
| 테스트 | `./gradlew test` | 테스트 실행 |
| 정보 | `./gradlew projects` | 프로젝트 목록 |
| 정보 | `./gradlew tasks` | Task 목록 |
| 의존성 | `./gradlew dependencies` | 의존성 트리 |
| Daemon | `./gradlew --stop` | Daemon 중지 |
| 분석 | `./gradlew --scan` | Build Scan |

---

이전: [Chapter 25: Exercises](../part6-practice/25-practice-exercises.md) | 다음: [Appendix B: Troubleshooting](B-troubleshooting.md)
