# Issue #1 — [A] Reddit 크롤링 툴 구현

- **라벨**: `feature`, `collector`, `owner:A`
- **담당**: A
- **의존**: [Issue #0](issue_0_bootstrap.md)
- **건드리는 파일**: `src/galaxyfold_insight/tools/reddit_tool.py`, `tests/test_reddit_tool.py`

## 설명

PRAW를 사용해 `r/GalaxyFold`에서 최신 게시글 N개(기본 20)와 각 게시글의 상위 댓글(기본 10개)을
수집하는 CrewAI Tool을 만든다. 결과는 raw 그대로 `data/raw/reddit/{date}.json`에 저장한다.
공통 스키마 변환은 하지 않는다 ([Issue #3](issue_3_data_store.md)에서 처리).

## 완료 조건

- [ ] `RedditCollectorTool` (`BaseTool` 상속) 구현, 게시글/댓글 raw 데이터 반환
- [ ] 요청 실패/rate limit 시 예외를 삼키지 않고 명확한 에러 로그 남김
- [ ] PRAW 호출부와 파싱부(순수 함수)를 분리해 mock 가능하게 작성
- [ ] `tests/test_reddit_tool.py`에 파싱 로직 유닛 테스트 (실제 API 호출 없이)
- [ ] `data/raw/reddit/{date}.json` 저장 확인

## 유의사항

- Reddit은 **공식 API(PRAW)만 사용**한다. 비공식 스크래핑 금지 ([AGENT.md](../AGENT.md) 6절).
- 이 파일은 A만 수정한다 ([AGENT.md](../AGENT.md) 4절 소유권 표 참고).

## 참고 문서

- [ARCHITECTURE.md](../ARCHITECTURE.md) 2.1절 — 수집 레이어 / 공통 스키마
- [SPEC.md](../SPEC.md) 3절 — 필수 기능 #1
