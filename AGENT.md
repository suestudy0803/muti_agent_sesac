# AGENT.md — 협업 규칙 (2인 개발)

이 문서는 Claude Code(또는 다른 코딩 에이전트)와 협업자 2인이 이 저장소에서 작업할 때 따라야
할 규칙을 정의한다. **가장 중요한 목표는 두 사람의 작업이 절대 같은 파일에서 충돌하지 않는 것.**

## 1. 필요한 문서들의 위치

| 문서 | 내용 |
|---|---|
| [README.md](README.md) | 프로젝트 개요, 시나리오, 기술 스택 |
| [SPEC.md](SPEC.md) | 무엇을 만들지 (범위/제외) |
| [DESIGN.md](DESIGN.md) | 리포트/출력 디자인 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 시스템 구조, 데이터 흐름, 외부 API |
| [TASK.md](TASK.md) | 진행 상황 트래킹 |
| [SKILL.md](SKILL.md) | 분석 로직을 Agent에 어떻게 넣는지 |
| [ISSUES.md](ISSUES.md) / [issues/](issues/) | 담당별 이슈 상세 (개별 파일로 분리됨) |
| [역할분담.md](역할분담.md) | A/B가 어느 폴더·파일에서 뭘 실행하고 뭘 남겨야 하는지 (브랜치/PR 규칙 포함) |

작업 전에 위 문서, 특히 자신이 맡은 이슈의 `ARCHITECTURE.md` 해당 섹션과 `ISSUES.md`를 먼저 읽는다.

## 2. 참고할 MCP 서버

현재 이 프로젝트는 별도 MCP 서버를 사용하지 않는다. 크롤링/분석은 일반 Python 라이브러리
(PRAW, requests, BeautifulSoup4, pandas)로 구현한다. 추후 필요해지면 (예: 브라우저 자동화가
필요한 경우 Playwright MCP 등) 이 섹션에 추가하고 팀에 공유한다.

## 3. 코드 스타일

- Python 3.11+, type hint 필수 (`def foo(x: int) -> str:`)
- Formatter/Linter: `ruff` (format + lint 겸용)
- 함수/클래스에는 docstring 대신 **왜(why) 그렇게 했는지가 비자명할 때만** 짧은 주석을 남긴다.
- CrewAI Tool은 반드시 `crewai.tools.BaseTool`을 상속하고, `_run` 메서드에 실제 로직을 둔다.
- 커밋 메시지: `feat:`, `fix:`, `docs:`, `refactor:` 등 conventional commits 스타일 권장.

## 4. 수정 금지 파일 / 소유권 규칙 (충돌 방지 핵심)

담당자 외에는 아래 파일을 **직접 수정하지 않는다.** 변경이 필요하면 담당자에게 요청하거나 PR
리뷰에서 코멘트로 제안한다.

| 파일/디렉토리 | 소유자 | 비고 |
|---|---|---|
| `src/galaxyfold_insight/tools/reddit_tool.py` | **A** | |
| `src/galaxyfold_insight/tools/dcinside_tool.py` | **A** | |
| `src/galaxyfold_insight/tools/data_store.py` | **A** | 공통 스키마. 변경 시 B에게 반드시 공유 |
| `src/galaxyfold_insight/tools/analysis_tool.py` | **B** | |
| `src/galaxyfold_insight/tools/report_tool.py` | **B** | |
| `src/galaxyfold_insight/crew.py`, `main.py`, `config/agents.yaml`, `config/tasks.yaml` | **B** (통합 담당, Issue #6) | A/B 작업이 각자 PR로 merge된 뒤 마지막에 통합 |
| `README.md`, `SPEC.md`, `DESIGN.md`, `ARCHITECTURE.md`, `AGENT.md`, `TASK.md`, `SKILL.md`, `ISSUES.md` | 공동, 단 **동시 편집 금지** | 수정 전 Slack/카톡 등으로 한마디 하고 수정 |
| `.env`, `.env.example`, API 키 | 각자 로컬 `.env`만 사용, `.env`는 git에 커밋 금지 | `.env.example`만 공유 저장소에 커밋 |

각자 자신의 브랜치/PR에서만 자기 소유 파일을 수정하면, 두 사람의 PR은 서로 다른 파일을 건드리므로
merge conflict가 원천적으로 발생하지 않는다.

## 5. 요구 사항

- 모든 Tool은 실제 네트워크 호출 없이도 테스트 가능하도록 **입출력을 함수로 분리**한다
  (예: `parse_dcinside_html(html: str) -> list[dict]` 를 별도로 두고 `_run`에서는 이 함수만 호출).
- B는 A의 실제 크롤러가 완성되기 전에도 **mock 데이터**(`tests/fixtures/`)로 분석/리포트 로직을
  개발할 수 있어야 한다. (병렬 개발 가능하게 하는 핵심 규칙)
- 새 기능/Tool 추가 시 `tests/`에 최소 1개 이상 테스트 작성.

## 6. 금지 사항

- **DC인사이드/Reddit 크롤링 시 과도한 요청 금지.** 요청 간 최소 1~2초 딜레이, User-Agent 명시.
- Reddit은 **PRAW(공식 API)만 사용**, 비공식 스크래핑(직접 HTML 파싱) 금지.
- 개인 식별 정보(실명, 연락처, 이메일 등) 수집·저장 금지. 닉네임/게시글/댓글 텍스트만 수집한다.
- API 키, `.env` 파일 git 커밋 금지.
- `main` 브랜치 직접 push 금지 — 항상 PR 통해서만 merge.
- 서로의 소유 파일(4번 표) 직접 수정 금지.
- 수집 데이터를 원 커뮤니티 밖으로 재배포/공개하지 않는다 (내부 분석 목적 한정).

## 7. Git 관리 방식

- Git으로 관리한다. GitHub 원격 저장소를 사용한다 (아직 미생성 — 생성 후 `git remote add origin ...`).
- 브랜치 전략: `main`은 항상 배포 가능한 상태 유지. 작업은 `feature/이슈번호-짧은설명` 브랜치에서
  진행 (예: `feature/1-reddit-crawler`).
- PR 필수, 최소 1인 리뷰 후 merge (2인 팀이므로 상대방이 리뷰).
- 이슈 기반 작업: [ISSUES.md](ISSUES.md)의 이슈 1개당 브랜치/PR 1개.
