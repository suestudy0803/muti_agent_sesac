# Issue #0 — [공통] 프로젝트 부트스트랩 (선행 작업)

- **라벨**: `setup`
- **담당**: A 또는 B 중 먼저 시작하는 사람 (1~6 시작 전 완료, PR 1개로 `main` merge)
- **의존**: 없음 (가장 먼저 진행)
- **건드리는 파일**: `pyproject.toml`, `src/galaxyfold_insight/__init__.py`,
  `src/galaxyfold_insight/main.py`(빈 스켈레톤), `.env.example`, `.gitignore`, `tests/` 디렉토리

## 설명

CrewAI 프로젝트 기본 골격을 만든다. `crewai create crew galaxyfold_insight` 로 생성되는
표준 구조를 참고해 [README.md](../README.md) 6절의 디렉토리 구조로 정리한다.

## 완료 조건

- [ ] `pyproject.toml`에 `crewai`, `praw`, `beautifulsoup4`, `pandas`, `pydantic` 의존성 명시
- [ ] `.env.example`에 `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET`, `REDDIT_USER_AGENT`,
      `ANTHROPIC_API_KEY`(또는 `OPENAI_API_KEY`) 플레이스홀더 포함
- [ ] `.gitignore`에 `.env`, `data/raw/`, `data/processed/`, `output/` 추가
- [ ] `python -m galaxyfold_insight.main` 실행 시 (내용은 비어있어도) 에러 없이 종료

## 참고 문서

- [README.md](../README.md) 6절 — 예상 프로젝트 구조
- [AGENT.md](../AGENT.md) — 코드 스타일, git 브랜치 전략
