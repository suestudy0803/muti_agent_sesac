# Issue #5 — [B] 인사이트 리포트 생성 Agent 구현

- **라벨**: `feature`, `report`, `owner:B`
- **담당**: B
- **의존**: [Issue #4](issue_4_analysis_agent.md) (`AnalysisResult` 스키마 필요, 단 mock으로
  선작업 가능)
- **건드리는 파일**: `src/galaxyfold_insight/tools/report_tool.py`, `tests/test_report_tool.py`

## 설명

`AnalysisResult`를 입력으로 받아 [DESIGN.md](../DESIGN.md) 2절 템플릿에 맞는 Markdown 리포트를
`output/report_{date}.md`로 생성하는 Tool을 만든다.

## 완료 조건

- [ ] `ReportGeneratorTool(BaseTool)` 구현, `AnalysisResult` → Markdown 문자열 변환
- [ ] DESIGN.md 템플릿의 섹션(요약/Top 이슈/국내-해외 비교/시사점/부록)을 모두 채움
- [ ] `tests/test_report_tool.py`에 mock `AnalysisResult`로 리포트 생성 테스트, 생성된 Markdown에
      필수 섹션 헤더가 모두 포함되는지 검증
- [ ] `output/` 디렉토리에 실제 파일이 저장되는지 확인

## 유의사항

- 이 파일은 B만 수정한다 ([AGENT.md](../AGENT.md) 4절 소유권 표 참고).
- [Issue #4](issue_4_analysis_agent.md)의 `AnalysisResult` 필드가 확정되지 않았다면, 임시로
  같은 스키마의 mock 객체를 만들어 먼저 진행해도 된다.

## 참고 문서

- [DESIGN.md](../DESIGN.md) 2절 — 리포트 템플릿
- [SPEC.md](../SPEC.md) 3절 — 필수 기능 #6
