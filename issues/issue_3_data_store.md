# Issue #3 — [A] 공통 데이터 스키마 및 저장소 구현

- **라벨**: `feature`, `data`, `owner:A`
- **담당**: A
- **의존**: [Issue #1](issue_1_reddit_crawler.md), [Issue #2](issue_2_dcinside_crawler.md)
  (raw 데이터 포맷을 알아야 정규화 가능)
- **건드리는 파일**: `src/galaxyfold_insight/tools/data_store.py`, `tests/test_data_store.py`

## 설명

[ARCHITECTURE.md](../ARCHITECTURE.md) 2.2절의 공통 스키마로 Reddit/DC인사이드 raw 데이터를
정규화하고 `data/processed/{date}.json`에 저장한다. 저장 방식은 함수로 추상화해서 추후 SQLite로
바꿔도 호출부(Analyst Agent 쪽)가 영향받지 않게 한다.

## 완료 조건

- [ ] `normalize_reddit(raw: dict) -> list[dict]`, `normalize_dcinside(raw: dict) -> list[dict]`
      구현 (공통 스키마로 변환)
- [ ] `save_records(records: list[dict], path: str) -> None` / `load_records(path: str) -> list[dict]`
      구현
- [ ] `tests/test_data_store.py`에 정규화 함수 유닛 테스트
- [ ] `tests/fixtures/`에 B가 쓸 수 있는 샘플 정규화 데이터(mock) 1개 생성 및 커밋
      (B가 이 파일로 [Issue #4](issue_4_analysis_agent.md), [Issue #5](issue_5_report_agent.md)를
      A와 무관하게 병렬 개발할 수 있어야 함 — 중요)

## 유의사항

- 이 파일은 A만 수정한다. 단 스키마 변경 시 B에게 반드시 공유한다 ([AGENT.md](../AGENT.md) 4절).

## 참고 문서

- [ARCHITECTURE.md](../ARCHITECTURE.md) 2.2절 — 공통 스키마 정의
- [SPEC.md](../SPEC.md) 3절 — 필수 기능 #3
