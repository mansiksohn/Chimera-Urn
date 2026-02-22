# Interface Spec: 고독의 항아리

## 1. 개요
고독의 항아리(Extension 설계자 작업 공간) 웹 인터페이스 구성 요소와 화면 레이아웃 명세입니다. 사용자가 AI와 대화하며 우측에서 설정(Configuration)이 동적으로 렌더링된 결과물을 실시간 확인하는 'Split View' 구조를 채택합니다.

## 2. 화면 단위 레이아웃 (Layout Structure)
전체 화면은 크게 3개의 패널(영역)로 나뉩니다.

### 2.1 상단 글로벌 헤더 (Global Header)
* **좌측:** 프로젝트(항아리) 이름 및 베이스가 되는 '산업별 템플릿(Base Extension)' 명칭
* **중앙:** 현재 환경(Environment) 배지 표기 (예: `Draft(수정 중)`, `Staging`, `Deployed(시스템 반영됨)`)
* **우측:** [버전(설정 스냅샷) 히스토리 보기], [자사 서버 메인 뷰 설정으로 퍼블리싱/배포] 버튼

### 2.2 좌측 패널: AI Configurator & 챗봇 (Left Panel - Interaction Zone)
자연어 대화 및 명시적 속성 제어 영역입니다. 넓이 조절(Resize)이 가능합니다.
* **Chatbot (Main):**
  - 프롬프트 입력창 (음성 입력 옵션 포함)
  - AI PM의 스레드형 반응 목록 (중재 알림, 스키마 검증 결과, 대안 오브젝트 제시 등)
  - 선택지(대안 1 버튼 / 대안 2 버튼)를 쉽게 클릭할 수 있는 Interactive Action UI.
* **Property Inspector (Sub-tab):**
  - AI에게 말로 하지 않고, 우측 화면에서 선택한 위젯 블록(Chart, Table 등)의 렌더링 세부 속성(Configuration JSON의 GUI 표현)을 직접 수정할 수 있는 정교한 설정창(Form).

### 2.3 우측 메인 영역: Dynamic Renderer 프리뷰 (Right Main - Live Preview)
사용자가 갖게 될 최종 산출물의 시각적 결과물 영역입니다.
* **Extension Renderer 엔진 (Not Sandbox):**
  - 임의의 소스코드를 돌리는 IFrame이 아닙니다. AI가 작성/수정한 JSON DSL 설정 스펙을 입력받아 즉시 UI 블록단위로 화면에 그려내는 렌더링 컴포넌트 뷰어입니다.
  - 외부 벤더의 실제 API(Core System) 데이터를 안전한 Read-Only 권한으로 불러와 화면을 구동합니다.
* **뷰포트 및 디버깅 툴바:** 
  - 모바일, 태블릿, 데스크탑 모드 토글 전환.
  - 현재 화면을 구성하고 있는 Raw Configuration(JSON)을 열어보는 토글 버튼 커버.
* **레이아웃 블록 하이라이트 (Hover Guide):**
  - 프리뷰 화면 내 특정 컴포넌트나 테이블에 마우스를 올리면 블록의 윤곽선(Bounding Box)이 표시되며 "이 블록의 데이터 필터 수정 요청하기" 등의 빠른 컨텍스트 메뉴가 활성화되어 좌측 챗봇창으로 대상 노드가 자동 연결됨.

## 3. UI/UX 디자인 원칙 (Tone & Manner)
1. **설계자의 통제감 (Sense of Control):** 
   이 툴은 사용자를 마법(알 수 없는 코드)에 의존하게 만들어서는 안 됩니다. AI와 대화하지만 결과적으로는 구조화된 '설정(Configuration)' 블록들이 짜맞춰지고 있다는 느낌(블록형 가속 UI)을 주어 시스템의 예측 가능성을 높여야 합니다.
2. **명확한 시각적 격리 (Core vs Extension):**
   우측 메인 뷰 컴포넌트를 둘러싼 인터페이스 껍데기는 철저하게 관리자 패널의 룩을 가지며, 사용자가 변경하는 것은 '뷰(View)의 설정값'일 뿐 벤더의 'Core API나 로직'이 아님을 은연중에 상기시키는 톤 매너(딱딱하고 엣지 있는 프레임)를 채택합니다.
