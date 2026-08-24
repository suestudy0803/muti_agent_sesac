# TASK — 진행 상황

이 문서는 작업 단위(이슈)별 진행 상황을 기록하는 공간이다. 이슈 상세 내용은
[ISSUES.md](ISSUES.md) 참고. 작업을 시작/완료할 때마다 이 표를 갱신한다.

## 진행 현황

| # | 이슈 | 담당 | 상태 | 브랜치 | 비고 |
|---|---|---|---|---|---|
| 0 | 프로젝트 초기 설정 (pyproject.toml, CrewAI 스캐폴드, .env.example) | - | ☐ Todo | `feature/0-bootstrap` | 이슈 1~6 시작 전 선행 필요 |
| 1 | Reddit 크롤링 툴 구현 | A | ☐ Todo | `feature/1-reddit-crawler` | |
| 2 | DC인사이드 크롤링 툴 구현 | A | ☐ Todo | `feature/2-dcinside-crawler` | |
| 3 | 공통 데이터 스키마/저장소 구현 | A | ☐ Todo | `feature/3-data-store` | |
| 4 | 데이터 분석 Agent 구현 (감정분석/키워드) | B | ☐ Todo | `feature/4-analysis-agent` | mock 데이터로 병렬 개발 가능 |
| 5 | 인사이트 리포트 생성 Agent 구현 | B | ☐ Todo | `feature/5-report-agent` | mock 데이터로 병렬 개발 가능 |
| 6 | Crew 오케스트레이션 & 통합 | B | ☐ Todo | `feature/6-crew-integration` | 1~5 merge 후 진행 |

상태 값: `☐ Todo` / `▶ In Progress` / `✅ Done` / `⛔ Blocked`

## 작업 순서 권장

1. 이슈 0(부트스트랩)을 누구든 먼저 처리하고 `main`에 merge — 이후 A/B가 각자 브랜치로 분기.
2. A: 이슈 1 → 2 → 3 순서로 진행 (3은 1,2에서 나온 raw 포맷을 알아야 하므로 마지막).
3. B: 이슈 4, 5는 A의 결과물을 기다릴 필요 없이 `tests/fixtures/` mock 데이터로 병렬 진행.
4. 이슈 1~5가 모두 merge되면 B가 이슈 6(통합)을 진행.

## 메모 / 이슈 로그

- (여기에 진행하면서 겪은 이슈, 결정사항, 막힌 부분을 날짜와 함께 기록)
- 예: `2026-08-24` — 프로젝트 계획 문서(README/SPEC/DESIGN/ARCHITECTURE/AGENT/TASK/SKILL/ISSUES) 초안 작성 완료. GitHub remote/이슈는 아직 미생성 (ISSUES.md 초안으로 대체).
