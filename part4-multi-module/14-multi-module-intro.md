# Chapter 14: Multi-Module Introduction

> 멀티 모듈의 필요성과 설계 원칙

## 학습 목표

- 멀티 모듈 프로젝트의 필요성을 이해한다
- 모듈화의 장단점을 파악한다
- 모듈 설계 원칙을 이해한다
- 적절한 모듈 경계를 결정할 수 있다

## 사전 요구사항

- Part 3 완료
- 의존성 관리 이해

---

## 1. 멀티 모듈이란?

### 1.1 정의

**멀티 모듈 프로젝트**는 하나의 루트 프로젝트 아래 여러 서브 프로젝트(모듈)로 구성된 프로젝트입니다.

```
my-project/                    # 루트 프로젝트
├── settings.gradle.kts
├── build.gradle.kts
├── app/                       # 서브 프로젝트 1
│   └── build.gradle.kts
├── core/                      # 서브 프로젝트 2
│   └── build.gradle.kts
└── utils/                     # 서브 프로젝트 3
    └── build.gradle.kts
```

### 1.2 싱글 vs 멀티 모듈

| 구분 | 싱글 모듈 | 멀티 모듈 |
|-----|---------|---------|
| 구조 | 하나의 프로젝트 | 여러 서브 프로젝트 |
| 빌드 | 전체 빌드 | 변경된 모듈만 빌드 가능 |
| 의존성 | 내부적으로 결합 | 명시적 모듈 의존성 |
| 복잡도 | 낮음 | 중간~높음 |
| 확장성 | 제한적 | 높음 |

---

## 2. 왜 멀티 모듈인가?

### 2.1 장점

```
┌─────────────────────────────────────────────────────────────────┐
│                    멀티 모듈의 장점                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. 관심사 분리 (Separation of Concerns)                       │
│      └─ 각 모듈이 특정 도메인/기능에 집중                       │
│                                                                 │
│   2. 재사용성 (Reusability)                                     │
│      └─ 모듈을 다른 프로젝트에서 재사용 가능                    │
│                                                                 │
│   3. 빌드 최적화 (Build Optimization)                           │
│      └─ 변경된 모듈만 다시 빌드                                 │
│      └─ 병렬 빌드 가능                                          │
│                                                                 │
│   4. 명시적 의존성 (Explicit Dependencies)                      │
│      └─ 모듈 간 관계가 명확                                     │
│      └─ 순환 의존성 방지                                        │
│                                                                 │
│   5. 팀 협업 (Team Collaboration)                               │
│      └─ 모듈별 담당자 지정 가능                                 │
│      └─ 병렬 개발 용이                                          │
│                                                                 │
│   6. 테스트 격리 (Test Isolation)                               │
│      └─ 모듈별 독립적 테스트                                    │
│      └─ 빠른 피드백                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 단점

| 단점 | 설명 |
|-----|------|
| 복잡성 증가 | 프로젝트 구조가 복잡해짐 |
| 설정 오버헤드 | 빌드 설정 관리 필요 |
| 모듈 설계 필요 | 적절한 경계 설정 어려움 |
| IDE 부하 | 많은 모듈 시 IDE 성능 저하 |

---

## 3. 모듈 설계 원칙

### 3.1 응집도 (Cohesion)

관련된 기능은 같은 모듈에 모아야 합니다.

```
좋은 예:
├── user-service/          # 사용자 관련 기능만
│   ├── UserController
│   ├── UserService
│   └── UserRepository

나쁜 예:
├── mixed-module/          # 관련 없는 기능 혼합
│   ├── UserController
│   ├── PaymentService    # ❌ 다른 도메인
│   └── EmailSender       # ❌ 다른 책임
```

### 3.2 결합도 (Coupling)

모듈 간 의존성은 최소화해야 합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    모듈 간 결합도                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   느슨한 결합 (권장):                                           │
│   ┌───────┐          ┌───────┐                                 │
│   │ API   │───────▶  │ Core  │  인터페이스를 통한 의존          │
│   └───────┘          └───────┘                                 │
│                                                                 │
│   강한 결합 (피해야 함):                                        │
│   ┌───────┐          ┌───────┐                                 │
│   │ API   │◀────────▶│ Core  │  구현체에 직접 의존             │
│   └───────┘          └───────┘                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 단일 책임 원칙

각 모듈은 하나의 책임만 가져야 합니다.

```
settlement/
├── server/
│   ├── settlement-api/      # API 제공
│   ├── api-gateway/         # 라우팅/인증
│   └── settlement-batch/    # 배치 처리
├── repository/
│   └── settlement-r2dbc-repository/  # 데이터 접근
├── client/
│   ├── transfer-api-client/ # 외부 API 호출
│   └── fcm-client/          # 푸시 알림
└── common/                  # 공통 유틸리티
```

### 3.4 의존성 방향

의존성은 항상 안정적인 방향으로 흘러야 합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    의존성 방향                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   불안정 (자주 변경)                                            │
│        ↑                                                        │
│   ┌─────────┐                                                  │
│   │   API   │ ←── 사용자 요구사항에 따라 자주 변경             │
│   └────┬────┘                                                  │
│        │ 의존                                                   │
│        ▼                                                        │
│   ┌─────────┐                                                  │
│   │ Service │ ←── 비즈니스 로직, 중간 수준의 변경              │
│   └────┬────┘                                                  │
│        │ 의존                                                   │
│        ▼                                                        │
│   ┌─────────┐                                                  │
│   │  Core   │ ←── 핵심 도메인, 거의 변경 없음                  │
│   └─────────┘                                                  │
│        ↓                                                        │
│   안정 (거의 변경 없음)                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. 모듈 경계 결정

### 4.1 도메인 기반 분리

```
ecommerce/
├── product/           # 상품 도메인
├── order/             # 주문 도메인
├── payment/           # 결제 도메인
├── shipping/          # 배송 도메인
└── user/              # 사용자 도메인
```

### 4.2 계층 기반 분리

```
my-app/
├── presentation/      # 프레젠테이션 계층 (Controller)
├── application/       # 애플리케이션 계층 (Service)
├── domain/            # 도메인 계층 (Entity, Repository Interface)
└── infrastructure/    # 인프라 계층 (Repository Impl, External Client)
```

### 4.3 기능 기반 분리

```
settlement/
├── server/            # 실행 가능한 애플리케이션
├── repository/        # 데이터 접근
├── client/            # 외부 서비스 클라이언트
└── common/            # 공통 코드
```

---

## 5. settlement 프로젝트 분석

### 5.1 모듈 구조

```
settlement/
├── server/                           # 서버 애플리케이션
│   ├── settlement-api/               # REST API 서버
│   ├── api-gateway/                  # API 게이트웨이
│   └── settlement-batch/             # 배치 처리
├── repository/                       # 데이터 계층
│   └── settlement-r2dbc-repository/  # R2DBC 리포지토리
├── client/                           # 외부 서비스 클라이언트
│   ├── transfer-api-client/          # 송금 API
│   └── fcm-client/                   # FCM 푸시
└── common/                           # 공통 모듈
```

### 5.2 설계 의도

| 모듈 | 역할 | 설계 의도 |
|-----|------|---------|
| settlement-api | REST API 제공 | 클라이언트 요청 처리 |
| api-gateway | 인증/라우팅 | 관심사 분리 |
| settlement-batch | 배치 처리 | 스케줄 작업 분리 |
| settlement-r2dbc-repository | 데이터 접근 | DB 추상화 |
| transfer-api-client | 외부 API 호출 | 외부 의존성 격리 |
| fcm-client | 푸시 알림 | 알림 기능 분리 |
| common | 공유 코드 | 중복 제거 |

---

## 6. 멀티 모듈 도입 기준

### 6.1 도입을 고려해야 할 때

- 코드베이스가 커지고 있음
- 팀원이 3명 이상
- 코드 재사용이 필요함
- 빌드 시간이 길어짐
- 독립적 배포가 필요함

### 6.2 과도한 분리 주의

```
피해야 할 패턴:
- 클래스 하나당 모듈
- 불필요하게 세분화된 모듈
- 모든 것을 공통 모듈에 넣기
```

---

## 정리

### 핵심 포인트

1. **멀티 모듈 장점**
   - 관심사 분리, 재사용성, 빌드 최적화

2. **설계 원칙**
   - 높은 응집도, 낮은 결합도
   - 단일 책임, 명확한 의존성 방향

3. **모듈 경계**
   - 도메인/계층/기능 기반 분리
   - 과도한 분리 주의

---

## 연습 문제

1. 멀티 모듈 프로젝트의 장점 3가지를 설명하세요.

2. settlement 프로젝트에서 settlement-api와 settlement-batch를 분리한 이유는?

3. 모듈 간 순환 의존성이 문제가 되는 이유를 설명하세요.

---

## 참고 자료

- [Structuring Large Projects](https://docs.gradle.org/current/userguide/multi_project_builds.html)
  - 멀티 프로젝트 구조 다이어그램 확인 가능
- [Structuring Software Products](https://docs.gradle.org/current/userguide/structuring_software_products.html)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

이전: [Chapter 13: Migration from Groovy](../part3-kotlin-dsl/13-migration-from-groovy.md) | 다음: [Chapter 15: Project Structure](15-project-structure.md)
