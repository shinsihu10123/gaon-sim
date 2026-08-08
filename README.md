# Gaon Simulation — Production

AI 기반 다국가 경제 발전 시뮬레이션 및 정책 발견 플랫폼의 **본판(Production) 저장소**입니다.

## Project definition

시뮬레이션은 국가가 이미 존재하는 시점에서 시작하지 않습니다. 하나의 연속된 세계에서 자연환경과 `HumanGroup`으로 시작하여 생존·이동·분열·합병·정착·교환·지식·공동체·정치체가 장기적으로 형성되고, 조건이 충족되면 `Country`가 런타임에 발생할 수 있도록 설계합니다.

국가 형성 이후에는 생산·고용·소비·투자·재정·교육·기술·무역·외교·군사·전쟁을 연결하고, 사용자가 동일 조건의 기준 세계와 개입 세계를 비교하며 장기적으로 AI 기반 `Policy Discovery`를 수행할 수 있도록 확장합니다.

## Non-negotiable principles

- Year 1에 국가·도시·시장·정부·군대를 미리 배치하지 않는다.
- 특정 국가 수, 발전 순서, 역사, 산업 역할 또는 기술 발전 결과를 고정하지 않는다.
- `HumanGroup → Settlement → Community → PoliticalEntity → Country`는 가능한 전이 구조이지 강제 연표가 아니다.
- 발전·정체·퇴행·붕괴·소멸을 모두 허용한다.
- 고정 Tech Tree를 최종 기술 구조로 사용하지 않는다.
- AI는 후보 행동·정책·연구를 제안하고, 결과 판정은 Simulation Core가 수행한다.
- Objective World State와 Agent Knowledge State를 분리한다.
- 동일 Seed·동일 명령·동일 기록 조건에서 재현 가능한 결정론을 목표로 한다.
- 3D Viewer는 세계 상태를 소유하지 않고 Core의 표현용 Snapshot을 소비한다.
- 정확한 규모·성능 수치는 측정과 설계를 거쳐 확정하며 임의로 고정하지 않는다.

## Current status

**Stage 0 — Production Foundation**

현재는 시험판 코드를 그대로 복사하는 단계가 아니라, 시험판에서 검증된 자산을 `KEEP / EXTEND / REWORK / REPLACE` 기준으로 감사한 뒤 본판의 기준 아키텍처를 확정하는 단계입니다.

관련 문서:

- `docs/PROJECT_CHARTER.md`
- `docs/STAGE_0_PLAN.md`
- `docs/ARCHITECTURE_PRINCIPLES.md`
- `docs/TRIAL_ASSET_ADOPTION.md`

## Trial repository

시험판 기록은 별도 저장소 `shinsihu10123/gaon-sim-trial`에 보존합니다.

- 검증 완료 시험판 기준: `archive/trial-stable-stage-3.1`
- 미완성 Stage 3.2 참고본: `archive/trial-stage-3.2-wip`

시험판 저장소의 브랜치·PR·문서는 역사적 증거와 재사용 검토 자료로 유지하며, 본판 개발은 이 저장소에서만 진행합니다.

## Branch policy

- `main`: 본판의 안정 기준선
- `develop`: 통합 개발 기준선
- `feature/*`: 단계별 구현 및 검증 작업
- `archive/*`: 필요할 때만 역사적 스냅샷 보존

직접 `main`에 기능을 쌓지 않고, 기능 브랜치 → 검증 → PR → `develop` → 릴리스 기준 충족 후 `main` 순서를 기본 원칙으로 사용합니다.
