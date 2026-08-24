# Issue #4 — [B] 데이터 분석 Agent 구현 (감정분석 + 키워드/이슈 추출)

- **라벨**: `feature`, `analysis`, `owner:B`
- **담당**: B
- **의존**: 없음 (mock 데이터로 시작 가능, [Issue #3](issue_3_data_store.md)의
  `tests/fixtures/` 준비되면 그걸로 교체)
- **건드리는 파일**: `src/galaxyfold_insight/tools/analysis_tool.py`,
  `src/galaxyfold_insight/tools/analysis_core.py`, `tests/test_analysis_tool.py`

## 설명

[SKILL.md](../SKILL.md)에 정리된 원칙("계산은 코드, 해석은 LLM")에 따라 분석 Tool을 구현한다.
`analysis_core.py`(순수 함수) + `analysis_tool.py`(CrewAI Tool 래퍼) 구조를 반드시 지킨다.

## 완료 조건

- [ ] `analysis_core.py`: `score_sentiment`, `top_keywords`, (선택) `cluster_issues` 순수 함수 구현
- [ ] `analysis_tool.py`: `AnalyzeCommunityDataTool(BaseTool)` 구현, `AnalysisResult` Pydantic
      모델로 출력
- [ ] `tests/test_analysis_tool.py`에 mock 데이터 기반 테스트 (LLM/네트워크 호출 없이 실행 가능)
- [ ] [SKILL.md](../SKILL.md) 6절 체크리스트 통과

## 유의사항

- 이 파일은 B만 수정한다 ([AGENT.md](../AGENT.md) 4절 소유권 표 참고).
- A의 크롤러가 끝나기 전에도 자체 mock 데이터로 개발을 시작할 수 있다.

## 참고 문서

- [SKILL.md](../SKILL.md) — 분석 로직을 Agent Tool로 설계하는 방법 전체
- [SPEC.md](../SPEC.md) 3절 — 필수 기능 #4, #5
