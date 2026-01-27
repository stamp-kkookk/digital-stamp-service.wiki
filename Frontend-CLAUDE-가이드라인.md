# Frontend CLAUDE 사용 가이드
스프린트 작업 시 유저 시나리오와 UI 목 디자인을 기반으로 클라이언트 개발을 효율적으로 진행하기 위한 Claude 가이드 라인입니다.

- Mock 디자인이 있는 경우
- Mock 디자인이 없는 경우

## 권장 워크플로우

### MOCK 디자인 있는 경우
```
1. 에셋 배치 (Preparation)
- 유저 시나리오와 디자인 파일을 /frontend/mock 경로에 저장합니다. 
- (팁: 디자인은 캡처 이미지나 구체적인 레이아웃 가이드일수록 좋습니다.)
           ↓
2. 작업 브리핑 (Plan Mode)
- `Plan Mode`에서 이슈 번호와 작업 목표를 명확히 전달합니다.
- 예시: "ST-0102 스토어 관리 기능 중 '백오피스 스토어 등록 폼' 개발을 시작할게. 준비된 유저 시나리오와 목 디자인을 분석해줘."
           ↓
3. 플랜 승인 및 실행 (Execution)
- 클로드가 제안한 플랜을 검토합니다.
- 내용이 적절하다면 **"1번(clear하고 진행)"**을 눌러 실행합니다. 이때 **frontend-core**와 design-system 스킬을 적극 활용해달라고 
  한 번 더 강조하면 결과물의 품질이 올라갑니다.
           ↓
4. UI 직접 확인 / 데이터 모킹 (Mocking Strategy)
- 백엔드 API가 아직 준비되지 않아 에러가 발생한다면, 당황하지 말고 **"Mock 데이터를 생성해서 화면이 정상적으로 보이게 해줘"**라고 요청하세요.
- 실제 데이터 연동 없이도 UI/UX를 즉시 검증할 수 있습니다.
```

---

## 시나리오 
### 상황: 매장 단말 승인 목록 개발 (ST-0201)
매장에서 사장님이 아이패드나 스마트폰으로 적립 요청을 확인하고 승인하는 **'매장 단말 전용 웹 뷰'**를 구축해야 함
```
# 1단계: 에셋 배치 (Preparation)
- 유저 시나리오: 
    - 사장님이 매장 단말 전용 웹에 로그인하여 승인 화면을 유지한다.
    - 2~3초 간격의 Polling을 통해 고객의 적립 요청(IssuanceRequest)을 실시간 수신한다.
    - 목록에서 요청 건을 확인하고 [승인] 또는 [거절]을 처리한다.
- 디자인 파일: ./frontend/mock/terminal-approval-list.png
```
```
# 2단계: 작업 브리핑 (Plan Mode [shift+tab])
Claude에게 전달할 프롬프트 예시: "ST-0201 매장 단말의 '적립 승인 대기 목록' 기능을 개발하고 싶어. /frontend/mock에 있는 유저 시나리오와 목 디자인을 참고해서 작업 플랜을 세워줘. 특히 2~3초 간격의 폴링 로직이 중요해!"
```
```
# 3단계: 플랜 승인 및 실행 (Execution)
- 클로드가 제안한 컴포넌트 구조(예: ApprovalListPage → IssuanceListContainer → IssuanceCard)를 확인합니다.
- 실행 요청: "플랜이 완벽해! **1번(진행)**을 눌러서 작업을 시작해줘. 구현할 때 반드시 frontend-core와 design-system 스킬을 사용하여 일관된 UI와 아키텍처를 유지해줘."
```
```
# 4단계: UI 확인 / 데이터 모킹 (Mocking Strategy)
- 직접 /frontend로 가 npm run dev 개발 환경에서 ui 확인하기
- 백엔드 API가 미완성되어 데이터가 없었을 때의 에러 페이작 뜨는 경우, 즉시 화면을 확인하기 위한 모킹을 요청합니다.
- 요청 예시: "아직 적립 요청 API가 준비되지 않았어. TanStack Query의 placeholderData나 msw를 활용해서 승인 대기 중인 가짜 데이터 3건이 화면에 보이도록 처리해줘."
```

### MOCK 디자인 없는 경우

```
GPT → Gemini → Figma → Claude Code
0. 입력 정리(Preparation)
- 유저 시나리오 + 기능 명세를 1페이지로 압축합니다.
- UI가 꼭 지켜야 할 "불변 규칙(Non-negotiables)" 5~10개를 먼저 적습니다.
- 산출물 저장 위치를 미리 정합니다:
  - 유저 시나리오: /frontend/mock/scenarios/ST-xxxx.md
  - UI Spec:     /frontend/mock/specs/ST-xxxx-ui-spec.md
  - figma export: /mocks/ 또는 /frontend/mock/figma-export/

           ↓
1. GPT 단계: "디자인 설계도를 만들어주는 프롬프트" 생성
- 목표: Gemini/Figma가 이해할 수 있는 '정확한 UI 설계 프롬프트'를 만든다.
- 출력물: (1) UI Spec (2) Figma 입력용 압축 프롬프트(1차) (3) 수정용 델타 프롬프트(2차 이후)

           ↓
2. Gemini 단계: Canvas 모드로 디테일 조정 + Figma 프롬프트 압축
- GPT 프롬프트를 넣고, 실제 화면처럼 요소/간격/컴포넌트 구조를 더 구체화합니다.
- 최종적으로 "Figma가 그대로 만들 수 있는 단일 프롬프트"를 만듭니다.
- (팁) Figma 사용 횟수(하루 5회)를 아끼려면:
  - 1회차: 전체 구조 확정
  - 2회차: spacing/typography/컴포넌트 교정
  - 3회차: 상태(Empty/Loading/Error) 반영
  - 4~5회차: 미세 조정

           ↓
3. Figma 단계: 최소 횟수로 최종 확정 + 코드 다운로드
- 1회차 프롬프트는 최대한 압축(불변 규칙 중심)해서 시작합니다.
- 결과가 나오면 "덧칠(Delta) 프롬프트"로만 수정합니다.
- 최종 결과물:
  - 배포 링크
  - 코드 다운로드(컴포넌트/스타일 포함)
  - 필요한 에셋(svg/png)

           ↓
4. 에셋 배치 (Preparation)
- 아래 4가지를 프로젝트에 저장합니다.
  - 유저 시나리오 / 기능 명세 파일
  - UI Spec(없으면 지금 생성)
  - figma export 코드: /mocks/
  - figma 배포 링크(문서에 기록)

           ↓
5. 작업 브리핑 (Plan Mode)
- Claude에게 다음을 한 번에 제공합니다.
  1) 유저 시나리오/기능 명세 프롬프트
  2) figma export 코드 위치(/mocks/)
  3) figma 배포 링크
  4) "Skills/Commands 적극 사용" 요청(예: frontend-core, design-system, /review, /test)

           ↓
6. 플랜 승인 및 실행 (Execution)
- Claude 플랜에서 반드시 확인할 것:
  - 컴포넌트 분리(페이지/컨테이너/프리젠테이션)
  - 상태 설계(Loading/Empty/Error/Success)
  - 데이터 모킹 전략(msw/placeholderData)
  - 반응형 기준(모바일/태블릿/데스크탑)
- 승인 후 진행, 마지막에 /review로 품질 체크를 수행합니다.
```

## 시나리오
상황 A: 매장 단말 승인 목록 개발 (ST-0201) — Mock 디자인 있는 경우

상황 B: 백오피스 “스토어 등록 폼” 개발 (ST-0102) — Mock 디자인 없는 경우(A안)
```
# 0단계: 입력 정리
- 유저 시나리오:
  - 관리자가 스토어 등록 페이지에 진입한다.
  - 기본 정보(이름/주소/카테고리) 입력 후 저장한다.
  - 저장 성공 시 상세 페이지로 이동한다.
  - 실패 시 필드 에러/토스트로 안내한다.
- 불변 규칙:
  - 상단: 페이지 타이틀 + 저장 버튼
  - 본문: 2컬럼 폼(데스크탑), 모바일은 1컬럼
  - 필수값 표시, 검증 에러는 필드 하단
  - Loading/Success/Error 상태 필요

# 1단계: GPT → Gemini → Figma
- GPT: 디자인 설계 프롬프트 생성
- Gemini: Canvas로 디테일 조정 + Figma 1회차 프롬프트 압축
- Figma: 1회차 구조 확정 → 2회차 spacing/상태 반영 → 코드 다운로드
- 산출물:
  - figma export: /mocks/store-create-form/
  - figma 링크: (여기에 기록)
  - UI Spec: /frontend/mock/specs/ST-0102-ui-spec.md

# 2단계: 작업 브리핑 (Plan Mode)
Claude 프롬프트 예시:
"ST-0102 백오피스 스토어 등록 폼을 구현할게.
유저 시나리오/명세는 /frontend/mock/scenarios/ST-0102.md,
UI Spec은 /frontend/mock/specs/ST-0102-ui-spec.md,
figma export 코드는 /mocks/store-create-form에 있어.
figma 링크는 (URL).
Plan Mode로 컴포넌트 구조/상태/모킹(msw) 계획 세우고,
실행 시 frontend-core와 design-system 스킬을 적극 활용해줘."

# 3단계: 실행 및 검증
- npm run dev로 화면 확인
- 백엔드 미완성 시:
  "msw로 더미 데이터/에러 케이스까지 보이게 해줘"
- 완료 후:
  "/review로 UX/상태/접근성 체크"
  "/test로 최소 테스트 루프"
```