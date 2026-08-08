# Stage 0 — Production Foundation Plan

## 목적

Stage 0의 목적은 시험판을 그대로 복제하는 것이 아니라, 본판의 장기 개발을 견딜 수 있는 기준·아키텍처·검증 규칙·개발 절차를 확정하는 것이다.

Stage 0에서는 대규모 기능 구현보다 **무엇을 그대로 유지하고, 무엇을 다시 설계하며, 어떤 증거를 통과해야 다음 단계로 갈 수 있는지**를 확정한다.

## 0.1 프로젝트 기준선 확정

- Project Charter 확정
- 문명 기원형 시작 상태 확정
- 결과 비고정 원칙 확정
- 국가·도시·기술·제도·역사를 사전 결과로 입력하지 않는 원칙 확정
- 국가 이전 경제와 국가 이후 경제의 활성화 경계 정의

완료 조건: `PROJECT_CHARTER.md`가 본판의 상위 기준 문서로 승인된다.

## 0.2 시험판 자산 감사

시험판 `archive/trial-stable-stage-3.1`과 `archive/trial-stage-3.2-wip`을 대상으로 자산별 판정을 수행한다.

판정값:
- `KEEP`: 개념과 구현을 거의 그대로 채택
- `EXTEND`: 기반은 유지하되 본판 요구사항을 추가
- `REWORK`: 개념은 유지하되 구현을 재설계
- `REPLACE`: 본판에서는 새 구현으로 교체
- `ARCHIVE ONLY`: 역사적 참고만 유지

완료 조건: 주요 crate, Viewer 계층, 저장 형식, Entity 구조, Worldgen, CI를 모두 판정하고 근거를 기록한다.

## 0.3 Production Architecture 확정

최소 계층:
1. World / Environment
2. Dynamic Entity / Lifecycle
3. HumanGroup / Survival
4. Settlement / Community
5. PoliticalEntity / Country
6. Economy / Institutions
7. Inter-state systems
8. AI / Knowledge / Memory / Decision
9. Command / Event / Ledger
10. Save / Replay / Determinism
11. RenderSnapshot / Viewer
12. Analysis / Experiment / Policy Discovery

완료 조건: 계층별 상태 소유권과 의존 방향이 문서화된다.

## 0.4 Entity 및 데이터 계약 확정

- Stable Entity ID
- ID 재사용 금지 여부 및 allocator 규칙
- Registry 구조
- Create / Remove / Transition / Lineage
- Reference Integrity
- Region, HumanGroup, Settlement, Community, PoliticalEntity, Country의 기본 관계
- Objective World State와 Agent Knowledge State 분리

정확한 필드 목록은 후속 데이터 모델 설계에서 확정한다.

## 0.5 결정론·저장·재현 계약 확정

목표 계약:

`World Seed + Commands + AI decision record + deterministic model/version inputs → reproducible history`

설계 항목:
- canonical state
- canonical hash
- save versioning
- command journal
- event ledger
- AI decision ledger 확장점
- migration policy
- replay acceptance test

완료 조건: 본판에서 무엇을 결정론 범위에 포함하는지 명시한다.

## 0.6 Simulation / Rendering 경계 확정

- Simulation Core가 authoritative state를 단독 소유
- Viewer는 RenderSnapshot만 소비
- UI가 결과를 발명하거나 authoritative state를 변경하지 않음
- 사용자 입력은 Command를 통해 Core로 전달
- 렌더 프레임과 Canonical Logic Tick 분리

완료 조건: state ownership contract와 protocol boundary가 문서화된다.

## 0.7 시간·성능·규모 설계

유지할 기본 방향:
- Canonical Logic Tick은 1일 기준을 우선 검토
- 모든 subsystem을 매 Tick 동일 비용으로 계산하지 않음
- 일/주/월/분기/연/Event 기반 스케줄을 혼합
- Headless / Batch Fast-forward 지원

Benchmark 계층:
- Primitive Benchmark: 국가 0, HumanGroup 중심
- Mixed Civilization Benchmark
- State Benchmark: 국가 단계 회귀
- Scale / Stress Benchmark

정확한 Entity 수·Region 수·PASS 시간·RAM 한계는 측정 전 임의 확정하지 않는다.

## 0.8 개발·브랜치·CI 규칙 확정

기본 개발선:
- `main`: 안정 기준
- `develop`: 통합 기준
- `feature/*`: 단계별 변경

기본 품질 게이트 후보:
- Rust formatting
- strict Clippy
- unit/integration tests
- deterministic replay tests
- save/load roundtrip
- Viewer typecheck/build/test
- contract checks

정확한 CI 구성은 채택할 코드 구조가 확정된 뒤 적용한다.

## 0.9 Production Bootstrap Acceptance

Stage 0 완료 전 다음을 증명한다.

- 본판 저장소와 시험판 저장소의 역할이 분리되어 있다.
- 시험판 자산이 무분별하게 복사되지 않았다.
- 본판의 상위 원칙과 계층 구조가 문서화되어 있다.
- 상태 소유권·결정론·Entity lifecycle·저장·Viewer 경계가 정의되어 있다.
- 첫 코드 이식 대상과 재작성 대상이 구분되어 있다.
- Stage 1의 구체적 첫 구현 범위를 결정할 수 있다.

## Stage 0에서 확정하지 않는 항목

현재 자료에서 미확정으로 남겨야 하는 항목은 임의로 수치화하지 않는다.

- 초기 HumanGroup 수와 총인구
- 세계 크기와 정확한 Region 수
- Benchmark별 정확한 Entity 수와 PASS 시간
- Technology Space의 Knowledge/Material/Component 개수
- 외부 AI API 또는 Local LLM 사용 여부
- AI 모델 종류와 비용 정책
- 개인·기업 Agent의 최종 해상도
- 국가 형성 판정의 정확한 임계값

이 항목들은 해당 설계 단계에서 실험과 운영회의를 통해 확정한다.
