# Product Definition: 고독의 항아리

## 1. 제품 개요 (Product Overview)
**'고독의 항아리'**는 B2B SaaS 및 엔터프라이즈 솔루션 벤더가 자사의 핵심 백엔드(Core)와 완벽히 분리된 **'선언적 확장 계층(Declarative Extension Layer)'**을 고객에게 제공하는 시스템입니다.

단순한 '의사결정 코딩(Hard-coding) 생성기'가 아닙니다. 고객사는 AI PM과의 자연어 상호작용을 통해 원시 프론트엔드 코드를 짜는 것이 아니라, **업무 규칙과 화면 구성을 정의하는 '명세적 설정(Configuration/JSON DSL)'을 제어**하여 자사에 최적화된 어드민/백오피스 환경을 구축합니다.

## 2. 타겟 오디언스 (Target Audience)
* **Primary Customer (벤더 - Core 보유 시스템)**
  * 코어 로직은 우수하나 비정형 커스터마이징(UI/워크플로우) 요구로 인해 SI 사업 모델로 전락할 위기에 처한 솔루션 기업.
  * 산업별/규모별 재사용 가능한 'Extension 템플릿 생태계'를 구축하여 롱테일 마켓을 장악하려는 B2B 벤더.
* **End-User (고객사 - Extension 설계자/운영자)**
  * 제한된 템플릿 타협이 아닌, 직접 자사의 업무 흐름과 규칙에 맞춰 뷰(View)와 승인 프로세스 등을 직접 설계하고 운영하고 싶은 비개발 직군 실무자.

## 3. 핵심 제공 가치 (Core Value Proposition)
1. **소통 비용 중심의 개발 환경 해체:** 기획/서버/프론트 간의 끊임없는 소통 낭비를 없애고, 실무자가 AI와 대화하며 명시적 스펙(UI/Workflow Configuration)을 직접 정의.
2. **타협 없는 코어 보호 (Core vs Extension):** 생성되는 산출물은 '실행 가능한 임의의 코드(React 등)'가 아니라 '엄격하게 정의된 스키마 기반의 설정 데이터(JSON/DSL)'입니다. 이는 동적 렌더러(Renderer Engine)를 통해서만 해석되므로 메인 백엔드를 100% 안전하게 보호합니다.
3. **생태계로의 진화 (Ecosystem):** 고객사들이 빚어낸 성공적인 Extension(특정 산업군에 특화된 워크플로우 화면이나 위젯 배열 등)은 재사용 및 판매 가능한 템플릿 자산으로 소프트웨어 생태계에 환원됩니다.

## 4. MVP (Minimum Viable Product) 주요 스코프
* **Architecture System:** 벤더 API(Core System) + 동적 렌더링 엔진(Extension Renderer) + 명세 구성기(AI Configuration Engine)
* **AI Engine:** 사용자의 언어를 분석하여 자유분방한 코드를 생성하는 대신, 사전에 벤더가 정의해둔 규칙 안에서 UI 블록과 워크플로우 플로우를 정의하는 **Domain Specific Language (DSL) 스펙 객체**만을 배출함.
* **Constraint Management:** AI가 생성하는 결과물은 철저히 'Extension Schema'를 준수해야 하며, 스키마에 어긋나거나 Core API 제약을 넘어서는 과도한 지시는 '문법 오류'나 보안 에러가 되기 이전에 AI PM 단계에서 언어적으로 중재(Reject & Guide)됨.
