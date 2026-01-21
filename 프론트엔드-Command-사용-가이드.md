# Frontend Command 사용 가이드

스프린트 작업 시 유저 시나리오와 UI 목 디자인을 기반으로 클라이언트 개발을 효율적으로 진행하기 위한 Claude command입니다.

---

## Command 종류

| Command | 용도 | 언제 사용? |
|---------|------|-----------|
| `/fe-feature` | 피처 전체 설계 | 새 피처 시작할 때 (핵심) |
| `/fe-page` | 단일 페이지 구현 | 페이지 하나만 추가할 때 |
| `/fe-component` | 재사용 컴포넌트 | 공통 UI 요소 만들 때 |
| `/fe-form` | 폼 생성 | 입력 폼이 필요할 때 |

---

## 권장 워크플로우

```
1. 유저 시나리오 + 목 디자인 준비
           ↓
2. /fe-feature 실행 → 피처 전체 설계
           ↓
3. 백엔드 개발자와 API 인터페이스 협의
           ↓
4. /fe-page 로 개별 페이지 구현 (이 단계에서 2~3회 화면 UI를 개선해달라는 요청을 제공하면 퀄리티 높은 결과가 나온다.)
           ↓
5. /fe-component 로 공통 컴포넌트 추출
           ↓
6. /fe-form 으로 폼 구현
```

---


## 시나리오 1: StampCard 목록 피처 개발 (ST-0104)

**상황**: 점주 백오피스에 스탬프카드 목록 화면을 만들어야 함

```
/fe-feature StampCard 목록

유저 시나리오:
- 점주가 백오피스에 로그인한다
- 자신의 매장 스탬프카드 목록을 조회한다
- 각 카드의 상태(활성/비활성)와 스탬프 수를 확인한다
- "새 카드 만들기" 버튼으로 생성 페이지로 이동한다

UI 목 디자인: ./mocks/backoffice-stampcard-list.png

관련 API: 백엔드 병행 개발
```

**Claude 출력 예시**:
- 화면 분석 (카드 리스트, 필터, 생성 버튼 등)
- 컴포넌트 분해 (StampCardListPage → Container → View)
- API 인터페이스 초안 (GET /api/owner/stores/{storeId}/stamp-cards)
- 파일 구조 제안

---

## 시나리오 2: StampCard 생성 폼 개발 (ST-0105)

**상황**: 스탬프카드 생성 폼이 필요함

```
/fe-form StampCardCreateForm

필드 목록:
- name: string, 필수, 2~50자
- description: string, 선택, 최대 200자
- maxStamps: number, 필수, 1~20
- rewardName: string, 필수
- status: 'active' | 'inactive', 기본값 'active'

제출 API: POST /api/owner/stores/{storeId}/stamp-cards

UI 참고: ./mocks/stampcard-create-form.png
```

**Claude 출력 예시**:
- Zod 스키마 (검증 규칙 + 한글 에러 메시지)
- React Hook Form 설정
- 폼 컴포넌트 코드
- useMutation 훅

---

## 시나리오 3: StampCard 카드 컴포넌트 (ST-0106)

**상황**: 목록에서 사용할 카드 UI 컴포넌트가 필요함

```
/fe-component StampCardItem

목적: 스탬프카드 리스트 아이템

Props:
- id: number
- name: string
- stampCount: number
- maxStamps: number
- status: 'active' | 'inactive'
- onClick: () => void

UI 참고: ./mocks/stampcard-item.png
```

**Claude 출력 예시**:
- Props 타입 정의
- 컴포넌트 코드 (Tailwind 스타일링)
- 접근성 적용 (aria, focus)

---


## Tips

1. **목 디자인 이미지**: 로컬 경로로 전달 (예: `./mocks/screen.png`, https://kkookk-mock-ui.vercel.app/ 에서 캡처할 것!)
2. **API 미확정 시**: "백엔드 병행 개발"로 표기하면 인터페이스 초안을 제안함
3. **피처 시작은 `/fe-feature`부터**: 전체 구조를 먼저 잡고 세부 구현으로 들어가기
4. **컨텍스트 리셋**: 큰 피처는 단계별로 `/clear` 후 진행 권장
5. **자동으로 적용되는 컨벤션**: /frontend/CLUADE.md에 의해서 프론트엔드의 모든 작업은 frontend-core 및 design-system 스킬을 자동으로 사용하도록 설계되었습니다. 따라서 별도로 요청하지 않아도 모든 결과물은 정해진 코딩 컨벤션과 디자인 시스템을 따릅니다.
