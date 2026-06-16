[English](README.md) · [한국어](README.ko.md)

# Looping — 한국어 에이전트 루프 스킬 (Claude Code 플러그인)

[loops.elorm.xyz](https://loops.elorm.xyz/)의 **에이전트 루프(agent loop) 40종**을 한국어로 옮긴 Claude Code 플러그인입니다.
설치하면 `looping:<루프명>` 형태의 스킬 40개가 생기고, 각 스킬에 **무엇을·언제·어떻게** 쓰는지 한국어 설명과 Claude Code에서 바로 돌릴 수 있는 실행 가이드(`/loop`·`/schedule`·hooks)가 들어 있습니다.

## 빠른 시작

Claude Code에서 이 저장소를 마켓플레이스로 추가하고 플러그인을 설치하세요.

```
/plugin marketplace add NewTurn2017/looping-skills
/plugin install looping@looping-marketplace
```

설치 후 세션을 다시 열면 `looping:<루프명>` 스킬이 활성화됩니다. "테스트 통과할 때까지 돌려줘"처럼 말하면 알맞은 루프가 자동으로 트리거됩니다.

## 루프가 뭔가요? (프롬프트 vs 루프)

- **프롬프트(prompt)** 는 1회성 명령입니다. 한 번 시키고 끝.
- **루프(loop)** 는 목표가 달성될 때까지 에이전트를 계속 프롬프트하는 *시스템*입니다. 매 회차 사이에 **피드백 게이트**(체크)가 있습니다.

> 한 줄로: **프롬프트는 재료, 루프는 레시피.** 트리거 → 실행 → 체크 → 반복.

핵심 개념 5가지: **트리거**(수동/인터벌/이벤트) · **셀프 페이싱**(스스로 멈춤) · **피드백 게이트**(매 회차 체크) · **종료 조건/반복 한도** · **가드레일**(종료 조건 가짜 통과 방지).

## 사용법

각 루프는 스킬입니다. 두 가지로 쓸 수 있습니다.

1. **자동 트리거** — "테스트 통과할 때까지 돌려줘"라고 하면 Claude가 알맞은 루프(`looping:test-until-green`)를 알아서 참조해 실행합니다.
2. **명시 호출** — 직접 고르고 싶으면 스킬 이름(`looping:<루프명>`)을 부르세요.

실행 방식은 트리거 타입에 따라 다릅니다(각 스킬 안에 한국어로 안내):

- **수동** → kickoff 프롬프트를 붙여넣으면 에이전트가 스스로 반복.
- **인터벌** → `/loop <간격>`(이번 세션) 또는 `/schedule`(세션 꺼도 도는 cron형).
- **이벤트(훅)** → `.claude/settings.json`의 hooks로 편집·커밋·머지 시 자동 실행.

## 들어 있는 40개 루프 (카테고리별)

| 카테고리 | 개수 | 예시 |
|---|---|---|
| 테스트 | 13 | `test-until-green`, `flaky-test-triage`, `coverage-until-threshold`, `e2e-until-green` |
| CI | 5 | `ci-failure-watcher`, `ship-pr-until-green`, `pr-babysitter` |
| 유지보수 | 5 | `knip-until-clean`, `dependency-upgrade-one-by-one`, `docs-sync-after-edits` |
| 리뷰 | 2 | `pr-self-review`, `de-sloppify-pass` |
| 자동화 | 2 | `ralph-story-executor`, `guardrails-learning-loop` |
| 디버깅 | 2 | `reflexion-debug-loop`, `investigation-script-loop` |
| API | 2 | `api-contract-until-match`, `openapi-sync-until-valid` |
| DevOps | 2 | `deploy-verification-loop`, `staging-smoke-test` |
| 품질·기획·문서·보안·성능·Git·DB | 각 1 | `a11y-audit-until-clean`, `spec-first-ship`, `migration-until-applied`, … |

→ **전체 카탈로그(40개 한 줄 설명)** 는 [`looping/README.md`](looping/README.md) 참고.

## 저장소 구조

```
looping-skills/
├── .claude-plugin/marketplace.json   # 마켓플레이스 정의
├── looping/
│   ├── .claude-plugin/plugin.json    # 플러그인 매니페스트
│   ├── README.md                     # 개념·설치·사용법 + 40개 카탈로그(한국어)
│   └── skills/<40개>/SKILL.md         # looping:<루프명> 스킬 40개
├── README.md / README.ko.md          # 이 문서
└── LICENSE
```

## 출처 / 크레딧

- 원작: **[loops.elorm.xyz](https://loops.elorm.xyz/)** by **elorm** — 루프 개념, 40종 워크플로, kickoff 프롬프트, 가드레일 규칙의 출처입니다.
- 본 저장소는 위 콘텐츠를 한국어로 현지화하고 Claude Code 실행 방식에 맞춰 재구성한 **비공식 한국어판**입니다. 각 스킬 하단 `<details>`에 원문 영어 kickoff과 출처 링크를 보존했습니다.
- 원작이 마음에 들면 [Buy me a coffee](https://buymeacoffee.com/elormtsx)로 후원할 수 있습니다.

## 라이선스

[MIT](LICENSE) — 한국어 현지화·패키징 작업에 적용됩니다. 루프 개념·원문 프롬프트의 출처는 loops.elorm.xyz이며 위 크레딧에 명시되어 있습니다.
