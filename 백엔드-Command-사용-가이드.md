# Backend Command 사용 가이드

스프린트 작업 시 **설계 → 검토 → 구현 → 검증** 워크플로우로 백엔드 개발을 효율적으로 진행하기 위한 Claude command입니다.

---

## Command 종류

| Command | 단계 | 용도 |
|---------|------|------|
| `/be-design` | 설계 | 비즈니스 로직 설계 (상태 전이, 시퀀스) |
| `/be-api` | 설계 | API 인터페이스 (엔드포인트, DTO, DB) |
| `/be-review` | 검토 | 설계 리뷰 (보안, 멱등성, TTL 등) |
| `/be-impl` | 구현 | Controller/Service/Repository 코드 생성 |
| `/be-test` | 검증 | 테스트 케이스 생성 |

---

## 워크플로우

```
복잡한 기능 (상태 전이, 폴링 등)
┌─────────────────────────────────────────┐
│  /be-design → 비즈니스 로직 설계        │
│       ↓                                  │
│  /be-api → API 인터페이스 설계          │
│       ↓                                  │
│  /be-review → 설계 리뷰                 │
│       ↓                                  │
│  /be-impl → 코드 구현                   │
│       ↓                                  │
│  /be-test → 테스트 작성                 │
└─────────────────────────────────────────┘

단순 CRUD
┌─────────────────────────────────────────┐
│  /be-api → API 인터페이스 설계          │
│       ↓                                  │
│  /be-impl → 코드 구현                   │
│       ↓                                  │
│  /be-test → 테스트 작성                 │
└─────────────────────────────────────────┘
```

---

## 시나리오 1: 스탬프 발급 기능 (복잡한 기능)

**상황**: 고객 요청 → 터미널 승인 → 폴링 완료 흐름이 필요함

### Step 1: 로직 설계
```
/be-design 스탬프 발급

유저 시나리오:
- 고객이 매장에서 스탬프 발급을 요청한다
- 터미널(점주)이 요청을 확인하고 승인한다
- 고객 화면에서 폴링으로 승인 결과를 확인한다
- 승인되면 고객 지갑에 스탬프가 적립된다

관련 도메인: Wallet, StampCard, Store
```

**출력 예시**:
- 비즈니스 규칙 (동시 요청 1개, 5분 만료)
- 상태 전이 (PENDING → APPROVED → COMPLETED)
- 트랜잭션 경계
- 엣지 케이스 (TTL, 동시성)

### Step 2: API 설계
```
/be-api 스탬프 발급

설계 문서: (위 /be-design 출력 참조)
인증: Customer (요청), Terminal (승인)
```

**출력 예시**:
- Endpoints (POST /api/customer/issuance, POST /api/terminal/issuance/{id}/approve)
- DTOs
- Status codes
- DB Model

### Step 3: 설계 리뷰
```
/be-review 스탬프 발급 설계

설계 문서: (위 출력 결과)
```

**출력 예시**:
- 보안 체크리스트
- 멱등성 검토
- 개선 사항

### Step 4: 구현
```
/be-impl 스탬프 발급

설계 문서: (위 /be-api 출력)
구현 범위: 전체
```

### Step 5: 테스트
```
/be-test 스탬프 발급

테스트 범위: 전체
```

---

## 시나리오 2: StampCard CRUD (단순 기능)

**상황**: 점주가 스탬프카드를 관리하는 기본 CRUD

### Step 1: API 설계 (로직 설계 생략)
```
/be-api StampCard CRUD

인증: Owner (점주 전용)
```

### Step 2: 구현
```
/be-impl StampCard CRUD

설계 문서: (위 출력)
구현 범위: 전체
```

### Step 3: 테스트
```
/be-test StampCard

테스트 범위: Controller, Service
```

---


## Tips

1. **복잡한 기능은 `/be-design`부터**: 로직을 먼저 명확히 하면 API 설계가 수월함
2. **리뷰는 선택적**: MVP 단계에서는 핵심 기능만 리뷰
3. **부분 구현 가능**: `/be-impl Service`로 서비스만 구현 가능
4. **컨텍스트 유지**: 같은 기능은 `/clear` 없이 연속 진행 권장

---

## 스프린트 적용 예시

| 태스크 | Command 순서 |
|--------|--------------|
| StampCard CRUD | `/be-api` → `/be-impl` → `/be-test` |
| 스탬프 발급 | `/be-design` → `/be-api` → `/be-review` → `/be-impl` → `/be-test` |
| 스탬프 사용 (OTP) | `/be-design` → `/be-api` → `/be-review` → `/be-impl` → `/be-test` |
