# ISSUES — GitHub Issue 초안 목차

GitHub 원격 저장소가 아직 없어서 실제 Issue로 등록하지 못했다. 저장소를 만들고 나면 각 파일의
내용을 그대로 복사해서 Issue로 등록하면 된다 (`gh issue create`로도 스크립트화 가능, 아래 참고).

담당: **A = 크롤링/데이터 수집**, **B = 분석/인사이트/오케스트레이션**
(역할 분담 배경은 [AGENT.md](AGENT.md) 4절 참고 — 서로 다른 파일만 건드리므로 merge conflict가
나지 않는다.)

## 이슈 목록

| # | 이슈 | 담당 | 의존 | 파일 |
|---|---|---|---|---|
| 0 | 프로젝트 부트스트랩 (선행 작업) | 공통 | - | [issues/issue_0_bootstrap.md](issues/issue_0_bootstrap.md) |
| 1 | Reddit 크롤링 툴 구현 | A | #0 | [issues/issue_1_reddit_crawler.md](issues/issue_1_reddit_crawler.md) |
| 2 | DC인사이드 갤러리 크롤링 툴 구현 | A | #0 | [issues/issue_2_dcinside_crawler.md](issues/issue_2_dcinside_crawler.md) |
| 3 | 공통 데이터 스키마 및 저장소 구현 | A | #1, #2 | [issues/issue_3_data_store.md](issues/issue_3_data_store.md) |
| 4 | 데이터 분석 Agent 구현 | B | - (mock 가능) | [issues/issue_4_analysis_agent.md](issues/issue_4_analysis_agent.md) |
| 5 | 인사이트 리포트 생성 Agent 구현 | B | #4 (mock 가능) | [issues/issue_5_report_agent.md](issues/issue_5_report_agent.md) |
| 6 | Crew 오케스트레이션 & 통합 | B | #1~#5 | [issues/issue_6_crew_integration.md](issues/issue_6_crew_integration.md) |

작업 순서 및 진행 상황은 [TASK.md](TASK.md)에서 관리한다.

## GitHub CLI로 한 번에 등록하는 방법 (저장소 생성 후)

저장소를 만들고 `gh auth login` 완료 후, 아래처럼 각 파일을 그대로 Issue 본문으로 등록할 수 있다.

```bash
gh issue create --title "[A] Reddit 크롤링 툴 구현" \
  --label "feature,collector,owner:A" \
  --body-file issues/issue_1_reddit_crawler.md
```

나머지 이슈도 같은 방식으로 `--title`/`--label`/`--body-file`만 바꿔서 등록하면 된다.