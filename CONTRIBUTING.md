# Contributing / Development Rules

## Branch flow

1. `main` — 안정 기준선
2. `develop` — 통합 개발 기준선
3. `feature/<stage-or-scope>` — 실제 작업 브랜치

기능 개발은 원칙적으로 `feature/*`에서 수행하고 PR을 통해 `develop`에 통합한다. `main`은 릴리스 또는 명확한 안정 기준을 충족한 경우에만 갱신한다.

## Completion rule

문서에 구현했다고 적는 것만으로 완료 처리하지 않는다. 해당 기능의 계약과 테스트가 실제로 통과해야 한다.

최소 검토 항목:
- 요구사항과 범위 일치
- authoritative state ownership 위반 여부
- 결정론 위반 여부
- Dynamic Entity reference integrity
- Save/Load/Replay 영향
- Viewer protocol 영향
- 성능·장기 실행 영향
- 테스트와 증거 문서

## No hidden history

세계의 중요한 결과를 fixture나 renderer에서 사전에 만들어 두지 않는다.

금지 예시:
- 특정 연도 국가 강제 생성
- 특정 국가 역할 강제 배정
- 특정 기술 발전 순서 강제
- UI가 Core에 없는 경제·역사 결과를 생성

## Source-of-truth hierarchy

1. `docs/PROJECT_CHARTER.md`
2. 승인된 Architecture / Stage 기준 문서
3. 코드 계약과 테스트
4. 구현 세부사항

하위 구현이 상위 원칙과 충돌하면 상위 원칙을 우선하고 설계를 재검토한다.

## Trial code

`gaon-sim-trial`의 코드는 `docs/TRIAL_ASSET_ADOPTION.md`의 감사 없이 일괄 복사하지 않는다.
