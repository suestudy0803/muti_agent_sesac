# ARCHITECTURE — 시스템 구성

## 1. 전체 구성도

```
┌──────────────────────────────────────────────────────────────────┐
│                            CLI (main.py)                          │
│                    python -m galaxyfold_insight.main               │
└───────────────────────────────┬────────────────────────────────────┘
                                 │ Crew.kickoff()
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│                        Crew (crew.py)  — Sequential Process        │
│                                                                      │
│  ┌───────────────┐   ┌───────────────┐                             │
│  │ Reddit         │   │ DCInside       │   Task 1: 데이터 수집        │
│  │ Collector Agent│   │ Collector Agent│   (병렬로 실행 가능)         │
│  └───────┬────────┘   └───────┬────────┘                             │
│          │  reddit_tool.py    │  dcinside_tool.py                    │
│          └─────────┬──────────┘                                      │
│                     ▼                                                │
│           data_store.py (공통 스키마 정규화 + 저장)                    │
│                     │                                                │
│                     ▼                                                │
│          ┌────────────────────┐                                     │
│          │ Analyst Agent       │  Task 2: 분석                        │
│          │ (analysis_tool.py)  │  감정분석 / 키워드·이슈 추출            │
│          └─────────┬───────────┘                                     │
│                     ▼                                                │
│          ┌────────────────────┐                                     │
│          │ Reporter Agent      │  Task 3: 리포트 생성                  │
│          │ (report_tool.py)    │                                     │
│          └─────────┬───────────┘                                     │
└─────────────────────┼──────────────────────────────────────────────┘
                       ▼
              output/report_YYYYMMDD.md
```

## 2. 레이어 설명

이 프로젝트는 프론트엔드가 없다 (CLI + 파일 출력). 대신 파이프라인을 4개 레이어로 나눈다.

### 2.1 수집 레이어 (Collector)
- `tools/reddit_tool.py` — PRAW로 `r/GalaxyFold` 게시글/댓글 수집. CrewAI `BaseTool`로 래핑.
- `tools/dcinside_tool.py` — `requests` + `BeautifulSoup4`로 갤럭시 갤러리 게시글 목록/본문/댓글
  파싱. CrewAI `BaseTool`로 래핑.
- 두 Tool 모두 **원본(raw) 데이터**를 `data/raw/{source}/{date}.json` 에 그대로 저장한다
  (재현성/디버깅용).

### 2.2 데이터 레이어 (Normalize & Store)
- `tools/data_store.py` — Reddit/DC인사이드 raw 데이터를 공통 스키마로 변환.

```python
{
  "source": "reddit" | "dcinside",
  "id": str,
  "title": str,
  "body": str,
  "comments": [{"author": str, "text": str, "created_at": str}],
  "created_at": "ISO8601",
  "url": str,
  "score": int,          # reddit upvote 또는 dc 추천수
}
```

- 정규화된 데이터는 `data/processed/{date}.json` 에 저장. MVP는 파일 기반, 필요 시 SQLite로 교체
  가능하도록 저장 함수를 인터페이스로 분리한다 (`save_records(records: list[dict])`).

### 2.3 에이전트 레이어 (CrewAI)
- **Collector Agents (2개)**: role="Reddit/DC인사이드 데이터 수집가", 각자 자기 Tool만 사용.
- **Analyst Agent (1개)**: role="커뮤니티 반응 분석가", `analysis_tool.py`를 사용해 감정분석 +
  키워드/이슈 클러스터링 수행. 분석 로직을 Tool/Skill로 어떻게 구성하는지는 [SKILL.md](SKILL.md)
  참고.
- **Reporter Agent (1개)**: role="셀러 인사이트 리포터", `report_tool.py`로 [DESIGN.md](DESIGN.md)
  템플릿에 맞춰 최종 Markdown 리포트 작성.
- **Process**: `Process.sequential` (수집 → 정규화 → 분석 → 리포트). 수집 2개 Agent는 병렬 실행
  가능하지만 MVP는 순차로 단순하게 시작.

### 2.4 출력 레이어
- `output/report_{YYYYMMDD}.md` 파일로 최종 리포트 저장.

## 3. 데이터 동작 방식 (Flow)

1. `main.py` 실행 → `crew.py`의 `GalaxyFoldInsightCrew().crew().kickoff()` 호출
2. Collector Agent들이 각 소스에서 원본 데이터 수집 → `data/raw/`
3. `data_store.py`가 raw → 공통 스키마로 정규화 → `data/processed/`
4. Analyst Agent가 정규화 데이터를 읽어 감정/키워드 분석 → 분석 결과(JSON) 반환
5. Reporter Agent가 분석 결과를 받아 Markdown 리포트 생성 → `output/`

## 4. 외부 API / 의존성

| 이름 | 용도 | 인증 | 담당 |
|---|---|---|---|
| Reddit API (PRAW) | r/GalaxyFold 수집 | Reddit App 등록 후 client_id/secret (`.env`) | A |
| DC인사이드 웹페이지 | 갤럭시 갤러리 수집 | 없음 (공식 API 아님, HTML 파싱) | A |
| LLM API (Anthropic 또는 OpenAI) | Agent 추론, 감정분석, 리포트 생성 문장화 | API Key (`.env`) | B |

## 5. 왜 프론트엔드가 없는가

MVP 목표가 "파이프라인이 끝까지 동작"이기 때문에, 사용자 인터페이스는 CLI + Markdown 파일로
충분하다. 웹 대시보드는 [DESIGN.md](DESIGN.md) 3절의 v2 계획으로 남겨둔다.
