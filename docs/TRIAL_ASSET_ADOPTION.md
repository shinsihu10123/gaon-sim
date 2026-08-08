# Trial Asset Adoption Audit — Initial Baseline

## 목적

시험판 `gaon-sim-trial`에서 검증한 자산을 본판에 무비판적으로 복사하지 않는다. 각 자산을 개념·구현·검증 상태로 분리해 판정한 뒤 본판에 채택한다.

시험판 기준 스냅샷:
- 검증 완료 기준: `archive/trial-stable-stage-3.1`
- 미완성 참고본: `archive/trial-stage-3.2-wip`

## 판정 정의

- `KEEP`: 개념과 구현을 본판 기준으로 직접 채택 가능
- `EXTEND`: 검증된 기반을 유지하고 본판 요구를 추가
- `REWORK`: 핵심 개념은 유지하지만 구현 계약을 다시 설계
- `REPLACE`: 본판에서 새 구현으로 교체
- `ARCHIVE ONLY`: 역사·실패 분석용으로만 보존

## 초기 판정

| 시험판 자산 | 초기 판정 | 본판 처리 원칙 |
|---|---|---|
| Rust Simulation Core 방향 | EXTEND | 코어 언어·결정론적 엔진 방향은 유지하되 본판 모듈 경계를 재감사 |
| TypeScript + Vite + Three.js Viewer | EXTEND | Viewer 기술 기반은 유지 후보. 대규모 3D와 시대별 표현 구조를 추가 설계 |
| Canonical Logic Tick | EXTEND | 1일 Tick 방향을 우선 유지하되 Multi-rate scheduler와 장기 fast-forward를 본판 기준으로 설계 |
| Command 기반 상태 변경 | KEEP | 외부 입력과 AI가 직접 authoritative state를 수정하지 않는 원칙 유지 |
| Event Ledger | EXTEND | 문명·Entity lineage·AI decision·기술·제도 역사를 포함하도록 확대 |
| Save / Load | REWORK | 기능 개념 유지. 본판 Entity 구조와 version migration 정책을 기준으로 새 포맷 계약 필요 |
| Canonical Hash / Determinism | EXTEND | AI decision record와 model/config version까지 재현 범위를 확장 |
| WASM / Web Worker 경계 | EXTEND | UI blocking 방지와 Core/Viewer 분리에 유효. 성능 측정 후 본판 프로토콜 확정 |
| 절차적 지형 | EXTEND | 시험판 생성 결과와 데이터 모델을 감사하고 기후·수문·대규모 세계 확장점 추가 |
| 지형 Simulation 효과 | EXTEND | 이동·수용력·생산·정착·전쟁 등 후속 시스템과의 연결을 확대 |
| 결정론적 자원 생성 | EXTEND | 초기 생존·생산·기술과 연결되도록 자원 ontology 재검토 |
| Stable Entity ID | KEEP/EXTEND | Stable ID 원칙 유지. 모든 본판 Entity 계층에 일반화 |
| Dynamic Registry / Lifecycle | EXTEND | HumanGroup·Settlement·Community·PoliticalEntity·Country 전체에 적용 |
| RenderSnapshot 원칙 | KEEP/EXTEND | Viewer read-only 원칙 유지. 동적 Entity와 LOD/streaming 확장 필요 |
| Camera / Selection 기반 | EXTEND | Viewer UX 기반으로 재사용 후보. 대규모 월드 선택·추적 기능은 재설계 가능 |
| HumanGroup authoritative runtime state (Stage 3.1) | REWORK | 검증된 구조를 참고하되 본판 데이터 모델 감사 후 이식 여부 결정 |
| Stage 3.2 population/survival WIP | ARCHIVE ONLY | Core CI 실패 상태의 미검증 코드이므로 직접 본판 기준으로 채택하지 않음 |
| 고정 10개국 / 60 Region 가정 | REPLACE | Core 불변조건으로 사용하지 않음. 국가 수는 런타임 결과, 규모는 benchmark/preset으로 분리 |
| 고정 45개 양자관계 | REPLACE | Dynamic Relation Graph로 설계 |
| 개발자가 작성한 고정 Tech Tree | REPLACE | Technology Space 및 실제 실행 역사 기반 lineage 방향으로 전환 |
| 시험판 stage marker / 임시 로그 | ARCHIVE ONLY | 본판 코드베이스에 복사하지 않음 |
| 시험판 WBS와 완료율 | ARCHIVE ONLY | 역사적 참고. 본판 WBS는 새로 산정 |

## 본판 이식 금지 규칙

다음은 Stage 0 감사 완료 전 본판 `develop`로 직접 복사하지 않는다.

- 시험판 전체 `crates/` 일괄 복사
- 시험판 전체 `viewer/` 일괄 복사
- Save format 번호와 binary layout의 자동 승계
- 시험판의 임시 CI fixer/marker/log 파일
- Stage 3.2 WIP 코드의 검증 완료 취급
- 10개국·60 Region을 본판 세계의 고정 규모로 재도입

## 첫 코드 이식 전 필요한 증거

각 자산은 최소한 다음을 확인한다.

1. 본판 Project Charter와 충돌하지 않는가
2. Dynamic Entity 수가 변해도 구조가 유지되는가
3. Save/Load/Replay에서 Entity lifecycle을 보존할 수 있는가
4. deterministic iteration과 canonical hash를 해치지 않는가
5. Core/Viewer state ownership을 위반하지 않는가
6. 장기 실행과 scale-up을 막는 하드코딩이 없는가
7. 시험판 테스트가 실제로 해당 자산을 검증했는가

## 현재 결론

시험판은 실패한 프로토타입이 아니라 본판 설계를 위한 유효한 검증 기반이다. 그러나 본판은 시험판의 연속 브랜치가 아니라 독립 Production 저장소다. **검증된 원칙은 적극 재사용하고, 구현은 증거 기반으로 선택 이식한다.**
