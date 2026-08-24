# GalaxyFold Insight Crew

CrewAI 기반 멀티 에이전트 프로젝트. Reddit(r/GalaxyFold)와 DC인사이드 갤럭시 갤러리를 크롤링해
사용자 반응을 분석하고, 판매자(셀러)가 바로 활용할 수 있는 인사이트 리포트를 자동 생성한다.

## 1. 프로젝트 개요

갤럭시 폴드 시리즈에 대한 실사용자 반응은 두 커뮤니티에 흩어져 있다.

- **Reddit `r/GalaxyFold`** — 글로벌(영어권 위주) 사용자 커뮤니티
- **DC인사이드 갤럭시 갤러리** — 국내(한국어) 사용자 커뮤니티

이 프로젝트는 두 커뮤니티의 게시글/댓글을 주기적으로 수집하고, CrewAI로 구성된 에이전트들이
데이터 정제 → 분석 → 인사이트 리포트 생성까지의 파이프라인을 자동으로 수행한다.

```
[Reddit]  [DC인사이드]
    │          │
    ▼          ▼
  크롤링 (Collector Agents)
        │
        ▼
  데이터 정규화 / 저장 (공통 스키마)
        │
        ▼
  분석 (Analyst Agent: 감정분석, 키워드/이슈 추출)
        │
        ▼
  인사이트 리포트 생성 (Reporter Agent)
        │
        ▼
  셀러용 리포트 (Markdown)
```

## 2. 해결하고 싶은 문제

- 셀러는 두 커뮤니티를 매번 수작업으로 모니터링할 시간이 없다.
- 한국어 커뮤니티와 영어권 커뮤니티의 반응이 다를 수 있는데, 이를 비교해서 보는 도구가 없다.
- 단순 게시글 나열이 아니라 "지금 어떤 불만/요구가 뜨고 있는지"를 요약해서 알고 싶다.

## 3. 사용자 시나리오

1. 셀러(또는 마케팅 담당자)가 매일/매주 파이프라인을 실행한다.
2. 시스템이 두 커뮤니티의 최신 게시글 + 댓글을 수집한다.
3. 분석 에이전트가 감정(긍정/부정/중립), 반복 키워드, 주요 이슈(예: 힌지 내구성, 주름, 가격, 배터리)를
   추출한다.
4. 리포트 에이전트가 "이번 주 이슈 Top 5", "국내 vs 해외 반응 차이", "제품 개선/마케팅 시사점"을
   담은 Markdown 리포트를 생성한다.
5. 셀러는 리포트를 읽고 재고/마케팅/CS 대응에 참고한다.

## 4. 핵심(필수) 기능 — MVP

1. Reddit 게시글/댓글 수집기
2. DC인사이드 갤러리 게시글/댓글 수집기
3. 두 소스를 하나의 공통 스키마로 정규화 저장
4. 감정분석 + 키워드/이슈 추출 에이전트
5. 셀러 인사이트 리포트 생성 에이전트
6. 위 에이전트들을 순차 실행하는 Crew 오케스트레이션 (CLI 진입점)

자세한 범위/제외 기능은 [SPEC.md](SPEC.md) 참고.

## 5. 기술 스택

| 영역 | 선택 | 비고 |
|---|---|---|
| 멀티 에이전트 프레임워크 | CrewAI | Agents / Tasks / Tools / Crew |
| LLM | Claude 또는 OpenAI (CrewAI가 지원하는 아무 provider) | `.env`로 provider 전환 |
| Reddit 수집 | PRAW (Reddit 공식 API) | 비공식 스크래핑 대신 API 사용 (ToS 준수) |
| DC인사이드 수집 | `requests` + `BeautifulSoup4` | 공식 API 없음, HTML 파싱 필요 |
| 데이터 저장 | JSON/CSV 파일 → 필요 시 SQLite | MVP는 파일 기반으로 단순하게 |
| 데이터 처리 | `pandas` | 정규화, 집계 |
| 언어/버전 관리 | Python 3.11+, `uv` 또는 `pip` + `pyproject.toml` | CrewAI 표준 스캐폴드 방식 |
| 코드 스타일 | `ruff` / `black`, type hints | [AGENT.md](AGENT.md) 참고 |

## 6. 예상 프로젝트 구조

```
galaxyfold-insight-crew/
├── README.md / SPEC.md / DESIGN.md / ARCHITECTURE.md / AGENT.md / TASK.md / SKILL.md / ISSUES.md
├── .env.example
├── pyproject.toml
├── src/
│   └── galaxyfold_insight/
│       ├── main.py                # CLI 진입점, Crew 실행
│       ├── crew.py                # Crew/Agent/Task 정의 (통합 담당: Issue 6)
│       ├── config/
│       │   ├── agents.yaml        # 에이전트 role/goal/backstory
│       │   └── tasks.yaml         # 태스크 정의
│       ├── tools/
│       │   ├── reddit_tool.py     # [담당 A] Reddit 크롤링
│       │   ├── dcinside_tool.py   # [담당 A] DC인사이드 크롤링
│       │   ├── data_store.py      # [담당 A] 공통 스키마 정규화/저장
│       │   ├── analysis_tool.py   # [담당 B] 감정분석/키워드 추출
│       │   └── report_tool.py     # [담당 B] 인사이트 리포트 생성
│       └── data/
│           ├── raw/               # 소스별 원본 수집 결과
│           └── processed/         # 정규화된 공통 스키마 데이터
└── tests/
    ├── test_reddit_tool.py
    ├── test_dcinside_tool.py
    ├── test_data_store.py
    ├── test_analysis_tool.py
    └── test_report_tool.py
```

## 7. 다음 문서

- 무엇을 만들지 정의: [SPEC.md](SPEC.md)
- 리포트/출력 디자인: [DESIGN.md](DESIGN.md)
- 시스템 구조: [ARCHITECTURE.md](ARCHITECTURE.md)
- 협업 규칙/제약: [AGENT.md](AGENT.md)
- 진행 상황 트래킹: [TASK.md](TASK.md)
- 분석 로직을 Agent Skill로 넣는 방법: [SKILL.md](SKILL.md)
- 담당별 이슈 목록: [ISSUES.md](ISSUES.md)
- A/B가 실제로 뭘 실행하고 뭘 남겨야 하는지: [역할분담.md](역할분담.md)
