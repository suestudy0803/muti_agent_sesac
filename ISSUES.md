# ISSUES — GitHub Issue 목차

[suestudy0803/muti_agent_sesac](https://github.com/suestudy0803/muti_agent_sesac)에 실제
GitHub Issue로 등록 완료했다. 아래 표의 "GitHub 이슈" 열이 실제 등록된 이슈 링크이고,
`issues/*.md`는 그 원본(초안) 파일 — 내용을 고칠 때는 로컬 `.md`를 먼저 고치고 GitHub 쪽도
같이 갱신한다.

담당: **A = 크롤링/데이터 수집**, **B = 분석/인사이트/오케스트레이션**
(역할 분담 배경은 [AGENT.md](AGENT.md) 4절, 실행 방법은 [역할분담.md](역할분담.md) 참고 —
서로 다른 파일만 건드리므로 merge conflict가 나지 않는다.)

## 이슈 목록

| # | 이슈 | 담당 | 의존 | GitHub 이슈 | 초안 파일 |
|---|---|---|---|---|---|
| 0 | 프로젝트 부트스트랩 (선행 작업) | 공통 | - | [#1](https://github.com/suestudy0803/muti_agent_sesac/issues/1) | [issues/issue_0_bootstrap.md](issues/issue_0_bootstrap.md) |
| 1 | Reddit 크롤링 툴 구현 | A | #0 | [#2](https://github.com/suestudy0803/muti_agent_sesac/issues/2) | [issues/issue_1_reddit_crawler.md](issues/issue_1_reddit_crawler.md) |
| 2 | DC인사이드 갤러리 크롤링 툴 구현 | A | #0 | [#3](https://github.com/suestudy0803/muti_agent_sesac/issues/3) | [issues/issue_2_dcinside_crawler.md](issues/issue_2_dcinside_crawler.md) |
| 3 | 공통 데이터 스키마 및 저장소 구현 | A | #1, #2 | [#4](https://github.com/suestudy0803/muti_agent_sesac/issues/4) | [issues/issue_3_data_store.md](issues/issue_3_data_store.md) |
| 4 | 데이터 분석 Agent 구현 | B | - (mock 가능) | [#5](https://github.com/suestudy0803/muti_agent_sesac/issues/5) | [issues/issue_4_analysis_agent.md](issues/issue_4_analysis_agent.md) |
| 5 | 인사이트 리포트 생성 Agent 구현 | B | #4 (mock 가능) | [#6](https://github.com/suestudy0803/muti_agent_sesac/issues/6) | [issues/issue_5_report_agent.md](issues/issue_5_report_agent.md) |
| 6 | Crew 오케스트레이션 & 통합 | B | #1~#5 | [#7](https://github.com/suestudy0803/muti_agent_sesac/issues/7) | [issues/issue_6_crew_integration.md](issues/issue_6_crew_integration.md) |

**주의**: 표의 "#" 열(0~6)은 이 프로젝트 내부 문서(README/ARCHITECTURE/AGENT/역할분담 등)에서
계속 쓰는 번호이고, "GitHub 이슈" 열의 번호(#1~#7)는 실제 GitHub Issue 번호다. 서로 다르니
PR/커밋에서 GitHub 이슈를 참조할 때는 반드시 GitHub 이슈 번호(`Closes #2` 등)를 쓴다.

작업 순서 및 진행 상황은 [TASK.md](TASK.md)에서 관리한다.

## 라벨

`setup`, `feature`, `collector`, `data`, `analysis`, `report`, `integration`, `owner:A`, `owner:B`
라벨을 저장소에 생성해두었다.

## GitHub CLI로 재등록/추가 등록하는 방법

```bash
gh issue create --repo suestudy0803/muti_agent_sesac \
  --title "[A] Reddit 크롤링 툴 구현" \
  --label "feature,collector,owner:A" \
  --body-file issues/issue_1_reddit_crawler.md
```