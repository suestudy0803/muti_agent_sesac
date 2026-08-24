# Issue #2 — [A] DC인사이드 갤러리 크롤링 툴 구현

- **라벨**: `feature`, `collector`, `owner:A`
- **담당**: A
- **의존**: [Issue #0](issue_0_bootstrap.md)
- **건드리는 파일**: `src/galaxyfold_insight/tools/dcinside_tool.py`, `tests/test_dcinside_tool.py`

## 설명

`gall.dcinside.com/mgallery/board/lists?id=galaxy`(갤럭시 갤러리)에서 최신 게시글 N개(기본 20)의
목록 → 본문 → 댓글을 순서대로 수집하는 CrewAI Tool을 만든다. `requests` + `BeautifulSoup4` 사용,
요청 간 1~2초 딜레이 필수([AGENT.md](../AGENT.md) 6절 참고). 결과는
`data/raw/dcinside/{date}.json`에 저장한다.

## 완료 조건

- [ ] `DCInsideCollectorTool` 구현, 게시글 목록 → 개별 글 본문/댓글까지 수집
- [ ] 요청 간 딜레이 및 User-Agent 헤더 적용
- [ ] HTML 파싱 함수(`parse_post_list(html)`, `parse_post_detail(html)`)를 네트워크 호출과
      분리해 순수 함수로 작성 (저장된 HTML 샘플로 테스트 가능하게)
- [ ] `tests/test_dcinside_tool.py`에 저장된 HTML fixture로 파싱 테스트
- [ ] DC인사이드 페이지 구조 변경에 대비해 파싱 실패 시 명확한 에러를 던짐 (조용히 빈 배열 반환 금지)

## 유의사항

- 공식 API가 없으므로 과도한 요청 금지, robots.txt/이용약관 확인 ([AGENT.md](../AGENT.md) 6절).
- 개인 식별 정보(실명, 연락처 등) 수집 금지 — 닉네임/본문/댓글 텍스트만 수집.
- 이 파일은 A만 수정한다 ([AGENT.md](../AGENT.md) 4절 소유권 표 참고).

## 참고 문서

- [ARCHITECTURE.md](../ARCHITECTURE.md) 2.1절 — 수집 레이어 / 공통 스키마
- [SPEC.md](../SPEC.md) 3절 — 필수 기능 #2, 6절 — 데이터 수집 유의사항
