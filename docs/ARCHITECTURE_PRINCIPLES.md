# Production Architecture Principles

## 1. Single authoritative world state

Simulation Core만 authoritative world state를 소유한다.

Viewer, 분석 UI, 그래프, 3D 객체는 Core 상태의 사본을 독립적으로 발전시키지 않는다. 화면은 RenderSnapshot 또는 분석용 projection을 소비한다.

## 2. Command → Resolution → Commit → Event

외부 입력과 AI 행동은 직접 상태를 수정하지 않는다.

기본 흐름:

`Observation / User Input → Command → Validation / Resolution → State Commit → Event Ledger`

이 구조는 재현성, 감사 가능성, 분기 실험과 Save/Replay를 위한 기본 계약이다.

## 3. Dynamic Entity first

국가·도시·정착지·공동체를 고정 배열 슬롯으로 전제하지 않는다.

Entity는 Stable ID와 Registry를 통해 생성·조회·전이·삭제될 수 있어야 한다. 런타임 생성·소멸이 Save/Load/Replay와 Viewer에서 동일하게 처리되어야 한다.

## 4. Civilization is emergent, not scripted

`HumanGroup → Settlement → Community → PoliticalEntity → Country`는 지원 가능한 Entity 전이 체계다. 모든 세계가 이 순서를 따라야 하는 역사 스크립트가 아니다.

다음은 정상 결과다.
- 이동생활 지속
- 정착 실패와 폐기
- 공동체 분열
- 정치체 붕괴
- 국가 이전 사회와 국가 사회의 공존
- Country의 분열·통합·소멸

## 5. No fixed final Tech Tree

기술 발전의 최종 구조를 사전 연표로 고정하지 않는다.

장기적으로 기술은 필요·기존 지식·재료·관찰·실험·경제적 유인으로부터 후보가 생성되고, 물리·공학·경제 검증을 통해 채택 또는 실패하도록 확장한다.

Tech Tree는 입력 데이터보다 실제 실행 결과를 사후 표현하는 구조를 목표로 한다.

## 6. AI proposes; Core adjudicates

AI가 세계의 결과를 작성하지 않는다.

AI가 담당할 수 있는 것:
- 관측
- 기억
- 목표
- 후보 행동 생성
- 계획과 우선순위
- 정책·연구 후보 탐색

Core가 담당하는 것:
- 자원 제약
- 인구 변화
- 생산·물류·경제 계산
- 이동과 공간 제약
- 전투·피해
- 상태 전이 결과

## 7. Objective state != Agent knowledge

세계에 실제로 존재하는 정보와 Agent가 알고 있는 정보를 분리한다.

Agent는 관측·통신·기억·추론을 통해 얻은 정보만 사용해야 하며, 미발견 자원·타 집단 내부상태·비공개 계획에 자동 접근하지 않는다.

## 8. Determinism is a cross-cutting requirement

결정론은 RNG Seed만 고정하는 것으로 끝나지 않는다.

본판은 다음을 포함하는 재현 계약을 목표로 한다.
- world seed
- command sequence
- deterministic iteration order
- entity allocator state
- model/config version
- AI decision inputs/records when applicable

같은 재현 입력에서 canonical state와 history가 일치해야 한다.

## 9. Event Ledger is historical evidence

Event Ledger는 장식용 로그가 아니라 세계의 역사적 근거 데이터다.

장기적으로 기록 대상에는 다음이 포함될 수 있다.
- Entity lifecycle
- 이동·정착·분열·합병
- 정치체·국가 형성 및 붕괴
- 지식·기술 변화
- AI 결정 요약
- 정책·외교·전쟁
- 기업·기관·제도 생성 및 소멸

## 10. Multi-rate simulation

Canonical Logic Tick과 subsystem 계산 빈도를 분리한다.

고빈도 시스템과 저빈도 시스템을 같은 비용으로 매일 계산하지 않는다. 일·주·월·분기·연·Event 기반 계산을 혼합하고, 렌더링과 Headless fast-forward를 분리한다.

## 11. 3D is a verification interface

3D는 장식이 아니다.

시각화는 최소한 다음 변화를 실제 상태와 연결해야 한다.
- HumanGroup 이동
- 정착지 생성·쇠퇴
- 생산·교환 경로
- 정치체 영향권
- 국가 국경
- 도시·인프라
- 무역·군대·전선·점령

시대에 존재하지 않는 지표를 UI가 강제로 보여주지 않는다.

## 12. Performance claims require evidence

국가 수, Region 수, Entity 수, 실행 연수 또는 FPS를 설계 편의상 성공 기준으로 임의 고정하지 않는다.

규모별 benchmark와 장기 실행 결과를 측정하고, CPU·RAM·Tick 처리시간·렌더 비용 증가 추세를 근거로 기준을 확정한다.
