# Issue #6 — [B] Crew 오케스트레이션 & 전체 파이프라인 통합

- **라벨**: `integration`, `owner:B`
- **담당**: B
- **의존**: [Issue #1](issue_1_reddit_crawler.md)~[#5](issue_5_report_agent.md) 모두 `main`에
  merge된 이후 시작 (충돌 방지를 위해 마지막에 진행)
- **건드리는 파일**: `src/galaxyfold_insight/crew.py`, `src/galaxyfold_insight/main.py`,
  `src/galaxyfold_insight/config/agents.yaml`, `src/galaxyfold_insight/config/tasks.yaml`

## 설명

지금까지 만든 5개 Tool(reddit, dcinside, data_store, analysis, report)을
[SKILL.md](../SKILL.md) 3~4절 예시처럼 `agents.yaml`/`tasks.yaml`로 연결하고, `crew.py`에서
`Process.sequential`로 Crew를 구성한다. `main.py`에서 `Crew().kickoff()`를 호출해
[SPEC.md](../SPEC.md) 5절의 성공 기준을 end-to-end로 만족시킨다.

## 완료 조건

- [ ] `agents.yaml`에 4개 Agent(reddit_collector, dcinside_collector, analyst, reporter) 정의
- [ ] `tasks.yaml`에 수집→정규화→분석→리포트 Task 체인 정의, Task 간 입출력 연결
      (`context=[...]`)
- [ ] `crew.py`에서 `Process.sequential`로 Crew 조립
- [ ] `python -m galaxyfold_insight.main` 한 번 실행으로 `output/report_{date}.md`까지 생성
- [ ] [SPEC.md](../SPEC.md) 5절 성공 기준 항목 모두 체크
- [ ] [TASK.md](../TASK.md) 진행 현황 표 업데이트

## 유의사항

- 이 이슈는 반드시 #1~#5가 모두 merge된 뒤 시작한다 (그 전에 시작하면 공유 파일에서 conflict
  발생 가능 — [AGENT.md](../AGENT.md) 4절).

## 참고 문서

- [ARCHITECTURE.md](../ARCHITECTURE.md) 1절 — 전체 구성도
- [SKILL.md](../SKILL.md) 3~4절 — agents.yaml / tasks.yaml 작성 예시
