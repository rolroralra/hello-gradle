# Chapter 05: Gradle Daemon

> Gradle Daemon으로 빌드 성능 향상하기

## 학습 목표

- Gradle Daemon의 개념과 동작 원리를 이해한다
- Daemon이 빌드 성능을 향상시키는 방법을 파악한다
- Daemon 상태를 확인하고 관리할 수 있다
- Daemon 관련 설정을 최적화할 수 있다

## 사전 요구사항

- Chapter 04 완료
- Gradle 빌드 라이프사이클 이해

---

## 1. Gradle Daemon이란?

### 1.1 개요

**Gradle Daemon**은 백그라운드에서 실행되는 장기 실행 프로세스로, 빌드 성능을 향상시킵니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Gradle Daemon 동작 원리                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Daemon 없이:                                                  │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐                      │
│   │ Build 1 │   │ Build 2 │   │ Build 3 │                      │
│   │ JVM 시작│   │ JVM 시작│   │ JVM 시작│                      │
│   │ 5초     │   │ 5초     │   │ 5초     │                      │
│   └─────────┘   └─────────┘   └─────────┘                      │
│                                                                 │
│   Daemon 사용:                                                  │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    Gradle Daemon                         │  │
│   │  ┌───────┐   ┌───────┐   ┌───────┐                      │  │
│   │  │Build 1│   │Build 2│   │Build 3│    JVM 재사용        │  │
│   │  │ 0.5초 │   │ 0.5초 │   │ 0.5초 │                      │  │
│   │  └───────┘   └───────┘   └───────┘                      │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Daemon의 장점

| 장점 | 설명 |
|-----|------|
| **빠른 시작** | JVM 재시작 불필요 |
| **클래스 캐싱** | Gradle 클래스 메모리에 유지 |
| **파일 시스템 캐싱** | 파일 변경 감지 최적화 |
| **증분 빌드** | 이전 빌드 정보 활용 |
| **성능 향상** | 2-3배 빌드 속도 향상 |

### 1.3 Daemon 활성화

Gradle 3.0부터 Daemon은 **기본적으로 활성화**되어 있습니다.

```properties
# gradle.properties
org.gradle.daemon=true   # 기본값
```

---

## 2. Daemon 동작 방식

### 2.1 Daemon 프로세스

```bash
# Daemon 프로세스 확인
$ ps aux | grep GradleDaemon
user  12345  ... org.gradle.launcher.daemon.bootstrap.GradleDaemon 8.5
```

### 2.2 빌드 요청 처리 흐름

```
┌────────────────────────────────────────────────────────────────┐
│                     Daemon 빌드 처리 흐름                       │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   $ ./gradlew build                                            │
│         │                                                      │
│         ▼                                                      │
│   ┌──────────────┐                                            │
│   │ Gradle Client│ (gradlew 프로세스)                         │
│   └──────┬───────┘                                            │
│          │  빌드 요청                                          │
│          ▼                                                     │
│   ┌──────────────┐    호환 Daemon    ┌──────────────┐         │
│   │ Daemon 검색  │───────────────────▶│ 기존 Daemon │         │
│   └──────┬───────┘     없으면        └──────────────┘         │
│          │                                                     │
│          ▼                                                     │
│   ┌──────────────┐                                            │
│   │ 새 Daemon 시작│                                            │
│   └──────┬───────┘                                            │
│          │                                                     │
│          ▼                                                     │
│   ┌──────────────┐                                            │
│   │   빌드 실행  │                                            │
│   └──────┬───────┘                                            │
│          │                                                     │
│          ▼                                                     │
│   ┌──────────────┐                                            │
│   │   결과 반환  │                                            │
│   └──────────────┘                                            │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### 2.3 Daemon 호환성 조건

동일한 Daemon을 재사용하려면 다음 조건을 만족해야 합니다:

| 조건 | 설명 |
|-----|------|
| Gradle 버전 | 동일한 버전 |
| JVM 버전 | 호환되는 JVM |
| JVM 옵션 | 동일한 JVM 인자 |
| Idle 상태 | 다른 빌드 미실행 중 |

---

## 3. Daemon 관리

### 3.1 상태 확인

```bash
$ ./gradlew --status

   PID STATUS   INFO
 12345 IDLE     8.5
 12346 BUSY     8.5

Only Daemons for the current Gradle version are displayed.
```

### 3.2 상태 설명

| 상태 | 설명 |
|-----|------|
| `IDLE` | 대기 중, 새 빌드 처리 가능 |
| `BUSY` | 빌드 실행 중 |
| `STOPPED` | 중지됨 |

### 3.3 Daemon 중지

```bash
# 모든 Daemon 중지
./gradlew --stop

# 출력
Stopping Daemon(s)
1 Daemon stopped
```

### 3.4 Daemon 없이 빌드

```bash
# 단일 빌드에서 Daemon 비활성화
./gradlew build --no-daemon

# 영구적으로 비활성화 (권장하지 않음)
# gradle.properties
org.gradle.daemon=false
```

---

## 4. Daemon 설정

### 4.1 메모리 설정

```properties
# gradle.properties

# Daemon JVM 힙 메모리 설정
org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=512m

# 메모리 부족 시 증가
org.gradle.jvmargs=-Xmx4g -XX:MaxMetaspaceSize=1g
```

### 4.2 Idle 타임아웃

```properties
# gradle.properties

# Daemon 유휴 시간 (기본: 3시간)
org.gradle.daemon.idletimeout=10800000
```

### 4.3 성능 관련 설정

```properties
# gradle.properties

# 병렬 실행 활성화
org.gradle.parallel=true

# 빌드 캐시 활성화
org.gradle.caching=true

# 파일 시스템 감시 활성화
org.gradle.vfs.watch=true

# Configuration 캐시 활성화 (실험적)
org.gradle.configuration-cache=true
```

---

## 5. 파일 시스템 감시

### 5.1 File System Watching

Gradle 7.0+에서 도입된 기능으로, Daemon이 파일 변경을 실시간으로 감지합니다.

```properties
# gradle.properties
org.gradle.vfs.watch=true  # Gradle 7.0+에서 기본 활성화
```

### 5.2 장점

```
┌─────────────────────────────────────────────────────────────────┐
│                   File System Watching 효과                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   기존 방식:                                                    │
│   매 빌드마다 전체 파일 시스템 스캔 (느림)                      │
│                                                                 │
│   FS Watching:                                                  │
│   변경된 파일만 확인 (빠름)                                     │
│                                                                 │
│   효과:                                                         │
│   - 증분 빌드 속도 10-20% 향상                                 │
│   - 특히 대규모 프로젝트에서 효과적                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 성능 측정

### 6.1 빌드 스캔

```bash
# 빌드 스캔 생성
./gradlew build --scan

# 출력
BUILD SUCCESSFUL in 5s

Publishing build scan...
https://gradle.com/s/abc123xyz
```

### 6.2 프로파일 리포트

```bash
# 프로파일 리포트 생성
./gradlew build --profile

# build/reports/profile/profile-*.html 생성
```

### 6.3 성능 비교

```bash
# Daemon 없이 빌드 (시간 측정)
time ./gradlew clean build --no-daemon

# Daemon 사용 빌드 (시간 측정)
time ./gradlew clean build

# 두 번째 빌드 (캐시 활용)
time ./gradlew build
```

---

## 7. Daemon 문제 해결

### 7.1 일반적인 문제

| 문제 | 원인 | 해결책 |
|-----|------|--------|
| 메모리 부족 | 힙 크기 부족 | jvmargs 증가 |
| Daemon 응답 없음 | 잠금 또는 크래시 | --stop 후 재시작 |
| 호환 Daemon 없음 | JVM/Gradle 버전 불일치 | 설정 통일 |
| 느린 빌드 | 매번 새 Daemon 시작 | 설정 확인 |

### 7.2 Daemon 디버깅

```bash
# 상세 로그 출력
./gradlew build --info

# 디버그 로그 출력
./gradlew build --debug

# Daemon 로그 위치
~/.gradle/daemon/8.5/daemon-*.out.log
```

### 7.3 캐시 초기화

```bash
# Gradle 캐시 삭제
rm -rf ~/.gradle/caches/

# Daemon 재시작
./gradlew --stop
./gradlew build
```

### 7.4 강제 재시작

```bash
# 모든 Daemon 강제 종료
./gradlew --stop

# 또는 프로세스 직접 종료
pkill -f GradleDaemon
```

---

## 8. CI/CD 환경에서의 Daemon

### 8.1 CI 환경 권장 설정

```properties
# CI용 gradle.properties

# Daemon 비활성화 (단발성 빌드)
org.gradle.daemon=false

# 또는 빌드 스크립트에서
-Dorg.gradle.daemon=false
```

### 8.2 CI 환경에서 Daemon 사용

일부 CI 환경에서는 Daemon이 유용할 수 있습니다:

```yaml
# GitHub Actions 예시
- name: Cache Gradle
  uses: actions/cache@v3
  with:
    path: |
      ~/.gradle/caches
      ~/.gradle/wrapper
    key: gradle-${{ hashFiles('**/*.gradle.kts') }}

- name: Build
  run: ./gradlew build
  # Daemon 캐시로 인해 이점 있음
```

---

## 9. 실습: Daemon 성능 비교

### 9.1 테스트 스크립트

```bash
#!/bin/bash
# daemon-benchmark.sh

echo "=== Daemon 없이 빌드 ==="
./gradlew --stop
time ./gradlew clean build --no-daemon

echo ""
echo "=== Daemon 첫 빌드 ==="
./gradlew --stop
time ./gradlew clean build

echo ""
echo "=== Daemon 두 번째 빌드 ==="
time ./gradlew clean build

echo ""
echo "=== 증분 빌드 (변경 없음) ==="
time ./gradlew build
```

### 9.2 예상 결과

```
=== Daemon 없이 빌드 ===
real    0m15.234s

=== Daemon 첫 빌드 ===
real    0m12.456s

=== Daemon 두 번째 빌드 ===
real    0m5.789s

=== 증분 빌드 (변경 없음) ===
real    0m1.234s
```

---

## 정리

### 핵심 포인트

1. **Daemon은 기본 활성화**
   - JVM 재사용으로 빌드 시간 단축
   - 메모리에 캐시 유지

2. **관리 명령어**
   - `--status`: 상태 확인
   - `--stop`: 중지
   - `--no-daemon`: 일회성 비활성화

3. **최적 설정**
   - 적절한 메모리 할당 (jvmargs)
   - 병렬 실행 활성화
   - 빌드 캐시 활성화

4. **CI 환경**
   - 단발성 빌드면 Daemon 비활성화 고려
   - 캐시와 함께 사용하면 이점 있음

### Part 1 완료

Part 1에서 Gradle의 기초를 학습했습니다:
- Gradle 소개와 Maven 비교
- 설치와 Wrapper
- 첫 프로젝트 생성
- 빌드 라이프사이클
- Gradle Daemon

---

## 연습 문제

1. Gradle Daemon이 빌드 성능을 향상시키는 방법 3가지를 설명하세요.

2. 현재 시스템의 Daemon 상태를 확인하는 명령어는?

3. CI/CD 환경에서 Daemon 사용에 대한 장단점을 설명하세요.

4. 다음 gradle.properties 설정의 의미를 설명하세요:
   ```properties
   org.gradle.jvmargs=-Xmx4g
   org.gradle.parallel=true
   org.gradle.caching=true
   ```

---

## 참고 자료

- [Gradle Daemon 공식 문서](https://docs.gradle.org/current/userguide/gradle_daemon.html)
- [Build Environment 설정](https://docs.gradle.org/current/userguide/build_environment.html)
- [Performance Optimization](https://docs.gradle.org/current/userguide/performance.html)

---

이전: [Chapter 04: Build Lifecycle](04-build-lifecycle.md) | 다음: [Part 2: Core Concepts](../part2-core-concepts/06-project-and-settings.md)
