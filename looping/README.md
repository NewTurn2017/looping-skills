# Looping — 한국어 에이전트 루프 스킬 모음

[loops.elorm.xyz](https://loops.elorm.xyz/)의 **에이전트 루프(agent loop) 40종**을 한국어로 옮긴 Claude Code 플러그인입니다.
설치하면 `looping:<루프명>` 형태의 스킬 40개가 생기고, 각 스킬에는 **무엇을·언제·어떻게** 쓰는지 한국어 설명과 Claude Code에서 바로 돌릴 수 있는 실행 가이드가 들어 있습니다.

---

## 루프가 뭔가요? (프롬프트 vs 루프)

- **프롬프트(prompt)** 는 1회성 명령입니다. 한 번 시키고 끝.
- **루프(loop)** 는 목표가 달성될 때까지 에이전트를 계속 프롬프트하는 *시스템*입니다. 매 회차 사이에 **피드백 게이트**(체크)가 있습니다.

> 한 줄로: **프롬프트는 재료, 루프는 레시피.** 대부분의 개발자는 단계마다 손으로 에이전트를 찌르지만, 루프는 그 리듬을 자동화합니다 — **트리거 → 실행 → 체크 → 반복.**

## 핵심 개념 5가지

| 개념 | 뜻 |
|---|---|
| **트리거(trigger)** | 루프가 언제 도는가. **수동**(직접 시작) · **인터벌**(N분마다) · **이벤트**(편집/커밋/머지 등 훅) |
| **셀프 페이싱(self-pacing)** | 에이전트가 매 반복 후 체크 명령을 돌리고 출력을 읽어, 종료 조건이 안 되면 계속·되면 멈춤 |
| **피드백 게이트** | 매 회차 끝의 체크 지점. 통과 못 하면 다음 회차로 |
| **종료 조건 / 반복 한도** | 언제 끝낼지(Exit) + 무한 반복 방지용 최대 횟수(Max iterations) |
| **가드레일(anti-gaming)** | 종료 조건을 "가짜로" 통과시키지 못하게 막는 규칙(테스트 skip 금지, 체크 명령 변조 금지 등) |

## 설치

Claude Code에서 이 저장소를 마켓플레이스로 추가한 뒤 플러그인을 설치합니다.

```
/plugin marketplace add <이 저장소 경로 또는 git URL>
/plugin install looping@looping-marketplace
```

> 로컬에서 바로 쓰려면 이 디렉터리를 마켓플레이스로 추가하면 됩니다. 설치 후 세션을 다시 열면 `looping:<루프명>` 스킬들이 활성화됩니다.

## 사용법

각 루프는 스킬입니다. 두 가지로 쓸 수 있습니다.

1. **자동 트리거** — "테스트 통과할 때까지 돌려줘"처럼 말하면 Claude가 알맞은 루프 스킬(`looping:test-until-green`)을 알아서 참조해 실행합니다.
2. **명시 호출** — 어떤 루프가 있는지 보고 직접 고르고 싶으면 스킬 이름(`looping:<루프명>`)을 부르세요.

실행 방식은 트리거 타입에 따라 다릅니다(각 스킬 안에 한국어로 안내):

- **수동** → 스킬에 담긴 kickoff 프롬프트를 붙여넣으면 에이전트가 스스로 반복합니다.
- **인터벌** → Claude Code의 `/loop <간격>`(이번 세션) 또는 `/schedule`(세션 꺼도 도는 cron형)로 등록합니다.
- **이벤트(훅)** → `.claude/settings.json`의 hooks로 편집·커밋·머지 시 자동 실행하도록 설정합니다.

---

## 40개 루프 카탈로그

### 테스트 (Testing) · 13개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:autoloop-tdd`**<br/>오토루프 TDD | 테스트 우선 루프 — 실패 테스트를 쓰고, 통과시킬 최소 코드를 구현하고, 리팩터하고, 반복합니다. | 수동 |
| **`looping:build-until-green`**<br/>프로덕션 빌드 통과까지 | 프로덕션 빌드를 돌리고, 컴파일·번들링 에러를 고치고, 빌드가 성공할 때까지 반복합니다. | 수동 |
| **`looping:coverage-until-threshold`**<br/>커버리지 임계치까지 | 프로덕션 동작은 건드리지 않고, 커버리지가 목표 임계치(예: 80%)를 채울 때까지 집중 테스트를 더합니다. | 수동 |
| **`looping:e2e-until-green`**<br/>E2E 통과까지 | 엔드투엔드 테스트를 돌리고, UI·통합 실패를 고치고, E2E 스위트가 전부 통과할 때까지 반복합니다. | 수동 |
| **`looping:flaky-test-triage`**<br/>Flaky 테스트 트리아지 | 실패하는 테스트를 반복 실행하고, 각 실패를 flaky인지 진짜인지 분류한 뒤, 확인된 회귀만 고칩니다. | 수동 |
| **`looping:format-until-clean`**<br/>포맷 깨끗해질 때까지 | 포맷터를 돌리고, 남은 스타일 문제를 고치고, 코드베이스가 diff 없이 깔끔하게 포맷될 때까지 반복합니다. | 수동 |
| **`looping:independent-verifier-pass`**<br/>독립 검증 패스 | 구현이 완료를 선언하면, 구현자의 근거에 접근하지 않은 별도의 검증 패스가 빌드·린트·테스트를 다시 돌립니다. | 수동 |
| **`looping:lint-typecheck-fix`**<br/>린트·타입체크 수정 | lint와 typecheck를 돌리고, 보고된 문제를 고치고, 코드베이스가 깨끗해질 때까지 반복합니다. | 수동 |
| **`looping:post-edit-test-guard`**<br/>편집 후 테스트 가드 | 파일 편집 후 연관 테스트를 돌려 회귀를 조기에 잡는 훅 기반 루프. | 이벤트 |
| **`looping:post-merge-regression-guard`**<br/>머지 후 회귀 가드 | git merge·rebase 직후 스모크 테스트를 돌려 통합 회귀를 즉시 잡아내는 훅 기반 루프. | 이벤트 |
| **`looping:pre-commit-guard`**<br/>커밋 전 가드 | 매 git commit 직전에 테스트를 돌려, 스위트가 빨가면(실패) 커밋을 막는 훅 기반 루프. | 이벤트 |
| **`looping:test-until-green`**<br/>테스트 통과까지 | 테스트 스위트를 돌리고, 실패하면 가장 작은 근본 원인을 고치고, 모든 테스트가 통과할 때까지 반복합니다. | 수동 |
| **`looping:visual-regression-until-match`**<br/>비주얼 회귀 일치까지 | UI 변경에 Playwright/Percy 비주얼 스냅샷을 돌리고, 의도치 않은 diff를 고쳐 베이스라인이 의도대로 일치할 때까지 반복합니다. | 수동 |

### CI (CI) · 5개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:ci-failure-watcher`**<br/>CI 실패 감시자 | 일정 간격마다 CI를 폴링하고, 체크가 빨개지면 실패를 조사해 green이 될 때까지 수정을 push 합니다. | 인터벌 |
| **`looping:fix-ci-until-green`**<br/>CI 초록불까지 고치기 | 가장 최근 실패한 CI 실행을 가져와 로컬에서 재현하고, 고치고, 체크가 통과할 때까지 반복합니다. | 수동 |
| **`looping:pr-babysitter`**<br/>PR 베이비시터 | 15분마다 watch 라벨이 붙은 열린 PR을 점검: 리뷰어 넛지, CI 수정, main보다 뒤처지면 rebase. | 인터벌 |
| **`looping:pr-watch-loop`**<br/>PR 워치 루프 | codex-watch 라벨이 붙은 열린 PR을 15분마다 폴링해 활동을 살피고, 회귀나 멈춘 스레드를 표시합니다. | 인터벌 |
| **`looping:ship-pr-until-green`**<br/>PR 초록불까지 출시 | 브랜치에서 구현하고, 테스트를 돌리고, push하고, PR을 열고, CI를 기다려 — 체크가 전부 통과하고 머지 가능해질 때까지 반복합니다. | 수동 |

### 리뷰 (Review) · 2개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:de-sloppify-pass`**<br/>슬롭 정리 패스 | 구현이 끝난 뒤 정리 패스를 한 번 돌린다: 디버그 코드 제거, 네이밍 다듬기, 죽은 분기 삭제, 프로젝트 컨벤션 맞추기. | 수동 |
| **`looping:pr-self-review`**<br/>PR 셀프 리뷰 | PR을 열기 전에, 시니어 리뷰어처럼 자기 diff를 리뷰하고 문제를 고친 뒤 세 번 반복합니다. | 수동 |

### 품질 (Quality) · 1개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:a11y-audit-until-clean`**<br/>접근성 감사 클린까지 | 변경된 라우트에 접근성 자동 검사를 돌리고, 위반을 고치고, 감사가 깨끗해질 때까지 반복합니다. | 수동 |

### 디버깅 (Debugging) · 2개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:investigation-script-loop`**<br/>조사 스크립트 루프 | 버그를 재현하는 작은 일회용 스크립트를 짜서 실행하고, 출력을 읽고, 근본 원인이 증명될 때까지 반복합니다. | 수동 |
| **`looping:reflexion-debug-loop`**<br/>리플렉션 디버그 루프 | 재현(repro)에 실패할 때마다 짧은 회고를 디스크에 적고, 그 기억을 안고 다시 시도 — 같은 잘못된 수정을 반복하지 않습니다. | 수동 |

### 자동화 (Automation) · 2개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:guardrails-learning-loop`**<br/>가드레일 학습 루프 | 체크가 같은 방식으로 두 번 실패하면 `.ralph/guardrails.md`에 가드레일 사인을 적어, 다음 반복이 같은 실수를 되풀이하지 않게 한다. | 수동 |
| **`looping:ralph-story-executor`**<br/>랠프 스토리 실행기 | 매번 새 컨텍스트로: prd.json에서 미완료 스토리 하나를 골라 구현하고, 백프레셔 검사를 돌린 뒤 커밋하고, 다음 반복 전에 진행 상황을 기록합니다. | 수동 |

### 기획 (Planning) · 1개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:spec-first-ship`**<br/>명세 우선 출시 | spec.md 체크리스트를 따라, 매 반복마다 미체크 요구사항 하나를 검증까지 끝내고 [x]로 마킹합니다. | 수동 |

### API (API) · 2개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:api-contract-until-match`**<br/>API 계약 일치까지 | API 응답이 OpenAPI나 JSON Schema 계약과 일치할 때까지 반복 — 문서와 구현 사이의 드리프트를 잡는다. | 수동 |
| **`looping:openapi-sync-until-valid`**<br/>OpenAPI 동기화·검증까지 | openapi.yaml을 lint하고, 문서화된 경로·스키마·상태 코드가 실제 핸들러와 어긋난 부분을 매 회차마다 고쳐 명세가 깨끗하게 통과할 때까지 반복합니다. | 수동 |

### 문서 (Docs) · 1개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:changelog-sync-after-ship`**<br/>출시 후 체인지로그 동기화 | 기능을 출시한 뒤, CHANGELOG.md에 사용자 관점 항목이 들어가고 conventional commits가 반영될 때까지 반복합니다. | 수동 |

### 유지보수 (Maintenance) · 5개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:dependency-audit-weekly`**<br/>주간 의존성 점검 | 매주 오래된 의존성을 점검하고, 안전한 업그레이드를 제안하고, 요약을 연다. | 인터벌 |
| **`looping:dependency-upgrade-one-by-one`**<br/>의존성 하나씩 업그레이드 | 반복마다 오래된 패키지를 딱 하나만 올리고, 깨진 부분을 고친 뒤 커밋합니다 — bulk `npm update`보다 안전합니다. | 수동 |
| **`looping:docs-sync-after-edits`**<br/>편집 후 문서 동기화 | 코드를 바꾼 뒤 영향받은 문서를 찾아 README·API 레퍼런스·인라인 주석을 코드와 일치하게 맞춥니다. | 수동 |
| **`looping:knip-until-clean`**<br/>Knip 깨끗해질 때까지 | 죽은 export, 안 쓰는 파일, 고아 의존성을 찾아 제거하고, knip이 깨끗하다고 할 때까지 반복합니다. | 수동 |
| **`looping:security-audit-weekly`**<br/>주간 보안 감사 | 매주 npm audit로 취약점을 스캔하고, 심각도별로 트리아지한 뒤, 안전한 패치를 제안하거나 적용합니다. | 인터벌 |

### 보안 (Security) · 1개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:npm-audit-fix-loop`**<br/>npm Audit 안전 수정 루프 | high/critical npm audit 취약점을 한 번에 하나씩, 테스트로 검증하며 고칩니다 — 무지성 `npm audit fix --force` 금지. | 수동 |

### 성능 (Performance) · 1개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:bundle-size-budget`**<br/>번들 크기 예산 | 기능은 그대로 출시하되 클라이언트 번들은 부풀리지 않기 — size-limit 예산을 통과할 때까지 반복합니다. | 수동 |

### Git (Git) · 1개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:merge-conflict-resolver`**<br/>머지 충돌 해결사 | 타깃 브랜치를 rebase 또는 merge 하고, 충돌을 파일 단위로 해결하며, 브랜치가 최신이 되고 테스트가 통과할 때까지 반복합니다. | 수동 |

### 데이터베이스 (Database) · 1개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:migration-until-applied`**<br/>마이그레이션 적용까지 | 데이터베이스 마이그레이션을 돌리고, 스키마 문제를 고치고, dev에서 깔끔하게 적용될 때까지 반복합니다. | 수동 |

### DevOps (DevOps) · 2개

| 스킬 | 한 줄 설명 | 트리거 |
|---|---|---|
| **`looping:deploy-verification-loop`**<br/>배포 검증 루프 | 일정 간격마다 배포 후 health·smoke 엔드포인트를 찔러보고, 모든 체크가 정상 응답을 줄 때까지 반복합니다. | 인터벌 |
| **`looping:staging-smoke-test`**<br/>스테이징 스모크 테스트 | 배포 후 스테이징에 고정 스모크 체크리스트를 돌립니다: 인증, 핵심 플로우, 에러 버짓. | 수동 |

---

## 출처 / 크레딧

- 원작: **[loops.elorm.xyz](https://loops.elorm.xyz/)** by **elorm** — 루프 개념, 40종 워크플로, kickoff 프롬프트, 가드레일 규칙의 출처입니다.
- 본 플러그인: 위 콘텐츠를 한국어로 현지화하고 Claude Code 실행 방식(`/loop`·`/schedule`·hooks)에 맞춰 재구성한 비공식 한국어판입니다. 각 스킬 하단 `<details>`에 원문 영어 kickoff과 출처 링크를 보존했습니다.
- 원작이 마음에 들면 [Buy me a coffee](https://buymeacoffee.com/elormtsx)로 후원할 수 있습니다.
