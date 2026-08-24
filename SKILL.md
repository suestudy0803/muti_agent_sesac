# SKILL — 데이터 분석을 Agent에 잘 넣는 방법

이 문서는 이슈 #4(분석), #5(리포트) 담당자(B)를 위한 가이드다. CrewAI가 처음이라면 0절부터
읽는다.

## 0. CrewAI 기본 개념 3줄 요약

- **Agent** = 역할(role) + 목표(goal) + 배경(backstory) + 사용 가능한 Tool 목록. "이 에이전트는
  누구고, 뭘 하려고 하고, 뭘 쓸 수 있는가"를 정의한 것.
- **Tool** = 에이전트가 호출할 수 있는 실제 함수 (Python 코드). LLM은 "이 Tool을 이 입력으로
  불러라"라고 판단만 하고, 실제 계산/크롤링/파싱은 Tool 코드가 한다.
- **Task** = "이 Agent가 무엇을(description) 해서 어떤 형태로(expected_output) 결과를 내야
  하는가"의 지시서. **Crew**는 여러 Agent+Task를 묶어서 실행 순서(Process)를 정한 것.

> 핵심: Agent의 "실력"은 프롬프트(backstory)를 잘 쓰는 것보다, **어떤 Tool을 쥐어주는가**로
> 대부분 결정된다. 이게 이 문서의 핵심 주제다.

## 1. 가장 중요한 원칙: "계산은 코드가, 해석은 LLM이"

데이터 분석 Agent를 만들 때 흔한 실수는 "게시글 100개 텍스트를 통째로 프롬프트에 넣고
'감정분석하고 키워드 뽑아줘'라고 시키는 것"이다. 이렇게 하면:

- 게시글이 많아지면 컨텍스트가 넘치거나 잘려서 일부 데이터가 무시된다.
- LLM이 "긍정 63%" 같은 숫자를 만들어내는데, 실제로 세어본 게 아니라 **추정(hallucination)**
  일 가능성이 높다.
- 재실행할 때마다 숫자가 미묘하게 달라진다 (비결정적).

**따라서 이 프로젝트에서는 분석을 "결정적 계산 Tool" + "LLM 해석"으로 분리한다.**

| 단계 | 하는 일 | 누가 (무엇으로) | 결정적? |
|---|---|---|---|
| 1. 감정 점수 계산 | 텍스트 1건당 긍정/부정/중립 점수 | Tool (규칙 기반 사전 or 소형 분류기 or 배치 LLM 호출 후 **집계는 코드**) | O |
| 2. 키워드/빈도 계산 | 반복 등장 단어·N-gram 카운트 | Tool (`collections.Counter`, TF-IDF — pandas/sklearn) | O |
| 3. 이슈 클러스터링 | 비슷한 키워드를 묶어 "이슈"로 그룹화 | Tool (키워드 사전 매핑 또는 간단한 임베딩 유사도) | O |
| 4. 해석/요약/문장화 | "이번 주 힌지 불만이 급증했다" 같은 서술 | **Agent(LLM)** — 위 Tool들이 계산한 숫자/키워드를 근거로만 서술 | X (의도적으로 LLM이 담당) |

즉, Analyst Agent의 Tool은 **"숫자를 계산하는 함수"** 들의 모음이고, Agent 자신(LLM)은 그 숫자를
보고 "말로 풀어 설명"하는 역할만 맡는다. 이렇게 하면 숫자는 항상 재현 가능하고, LLM은 자기가
잘하는 것(요약/설명)만 한다.

## 2. Tool 설계 방법 (analysis_tool.py)

### 2.1 순수 함수로 먼저 만들고, Tool은 얇은 래퍼로

```python
# analysis_core.py — 네트워크/LLM 호출 없는 순수 함수. 유닛 테스트하기 쉬움.
from collections import Counter

SENTIMENT_LEXICON = {
    "positive": ["좋다", "만족", "great", "love", "good"],
    "negative": ["불량", "불만", "주름", "고장", "hinge crack", "creak", "bad"],
}

def score_sentiment(text: str) -> str:
    """아주 단순한 사전 기반 규칙. MVP는 이 정도로 시작하고, 필요하면
    LLM 기반 분류로 교체 가능하도록 함수 시그니처만 유지한다."""
    pos = sum(w in text for w in SENTIMENT_LEXICON["positive"])
    neg = sum(w in text for w in SENTIMENT_LEXICON["negative"])
    if pos > neg:
        return "positive"
    if neg > pos:
        return "negative"
    return "neutral"

def top_keywords(texts: list[str], n: int = 10) -> list[tuple[str, int]]:
    counter = Counter()
    for t in texts:
        counter.update(t.split())
    return counter.most_common(n)
```

```python
# analysis_tool.py — CrewAI가 호출하는 Tool. 로직은 없고 core 함수를 부른다.
from crewai.tools import BaseTool
from pydantic import BaseModel
from .analysis_core import score_sentiment, top_keywords

class AnalysisInput(BaseModel):
    records_path: str  # data/processed/{date}.json 경로

class AnalyzeCommunityDataTool(BaseTool):
    name: str = "analyze_community_data"
    description: str = (
        "정규화된 게시글/댓글 JSON 파일을 읽어 소스별(reddit/dcinside) 감정 비율과 "
        "Top 키워드를 계산해서 반환한다. 원본 텍스트를 직접 요약하지 말고 반드시 이 Tool로 "
        "계산된 숫자를 근거로 해석할 것."
    )
    args_schema: type[BaseModel] = AnalysisInput

    def _run(self, records_path: str) -> dict:
        ...  # 파일 읽기 -> score_sentiment/top_keywords 적용 -> dict 반환
```

**왜 이렇게 나누는가**: `analysis_core.py`는 LLM/CrewAI 없이도 `pytest`로 바로 테스트 가능하다.
`analysis_tool.py`는 그 함수를 CrewAI가 이해하는 인터페이스로 감싸기만 한다. 로직 버그와
"Agent가 Tool을 잘 못 부르는" 문제를 분리해서 디버깅할 수 있다.

### 2.2 Tool의 description은 "언제/어떻게 써야 하는지"를 명시

LLM은 `description` 필드를 보고 Tool 사용 여부를 판단한다. 애매하게 쓰면 Agent가 Tool을
안 쓰고 자기가 직접 숫자를 지어낸다. "반드시 이 Tool로 계산된 숫자를 근거로 하라" 처럼
**직접 계산 금지를 명시적으로 지시**하는 것이 효과적이다.

### 2.3 출력은 Pydantic으로 구조화 (Task의 output)

`tasks.yaml`에서 `expected_output` 뿐 아니라, Python 코드에서 `output_pydantic`을 지정하면
Reporter Agent(B가 작성하는 report_tool.py)가 자유 텍스트를 파싱할 필요 없이 필드로 바로
접근할 수 있다.

```python
class IssueInsight(BaseModel):
    keyword: str
    mentions: int
    sentiment: str  # "positive" | "negative" | "neutral"

class AnalysisResult(BaseModel):
    source_breakdown: dict[str, float]   # {"reddit": 0.4, "dcinside": 0.6}
    top_issues: list[IssueInsight]
    overall_sentiment_kr: str
    overall_sentiment_en: str
```

## 3. Analyst Agent 정의 예시 (agents.yaml)

```yaml
analyst:
  role: >
    갤럭시 폴드 커뮤니티 반응 분석가
  goal: >
    수집된 Reddit/DC인사이드 게시글과 댓글에서 감정 분포와 반복되는 이슈를
    Tool을 통해 정확하게 계산하고, 그 결과를 근거로만 해석한다.
  backstory: >
    너는 숫자를 지어내지 않는다. 항상 analyze_community_data Tool을 먼저 호출해서
    감정 비율과 키워드를 계산한 뒤, 그 결과만 근거로 인사이트를 서술한다.
    Tool 결과에 없는 수치는 절대 언급하지 않는다.
  tools:
    - analyze_community_data
```

`backstory`에 "숫자를 지어내지 마라 / Tool 결과만 근거로 써라"를 명시하는 것이 실무에서
효과가 크다 — 이게 이 프로젝트에서 데이터 분석 Skill을 Agent에 넣을 때 가장 중요한 프롬프트
패턴이다.

## 4. Task 정의 예시 (tasks.yaml)

```yaml
analyze_task:
  description: >
    {processed_data_path} 파일을 analyze_community_data Tool로 분석하라.
    소스별(reddit/dcinside) 감정 비율, Top 5 이슈 키워드와 언급 횟수를 계산하고,
    각 이슈에 대해 한국어로 1문장씩 해석을 덧붙여라. 절대 Tool이 반환하지 않은
    숫자를 만들어내지 마라.
  expected_output: >
    AnalysisResult 스키마(JSON)와 그 아래 각 이슈에 대한 한국어 해설 문단.
  agent: analyst
  output_pydantic: AnalysisResult
```

## 5. 점진적 고도화 경로 (MVP → v2)

- MVP: 규칙/사전 기반 감정분석 (`analysis_core.py`의 `score_sentiment`), 단순 단어 빈도 키워드.
- v2 후보: 한국어는 형태소 분석기(예: `kiwipiepy`)로 토크나이징 품질 개선, 영어는 사전학습
  감정분석 모델(예: `transformers` 감정분류 파이프라인)로 교체. **함수 시그니처
  (`score_sentiment(text) -> str`) 는 그대로 유지**하면 Tool/Agent 쪽 코드는 건드릴 필요가 없다.
- v2 후보: 키워드 → 이슈 클러스터링을 임베딩 기반 유사도로 고도화.

이 구조 덕분에 "분석 알고리즘 교체"는 `analysis_core.py` 내부만 바꾸면 되고, Agent/Task
정의(YAML)는 그대로 유지된다 — Skill(=Tool+Agent 정의)과 알고리즘 구현을 분리해두는 것이
이 문서에서 전달하고 싶은 핵심 설계 원칙이다.

## 6. 체크리스트 (이슈 #4, #5 PR 올리기 전)

- [ ] `analysis_core.py`의 함수들에 LLM/네트워크 호출이 없다 (순수 함수).
- [ ] `analysis_core.py`에 대한 유닛 테스트가 `tests/`에 있다.
- [ ] Tool의 `description`에 "언제 쓰는지 + 직접 계산 금지" 문구가 있다.
- [ ] Agent의 `backstory`에 "Tool 결과만 근거로 서술" 문구가 있다.
- [ ] Task의 `output_pydantic`이 지정되어 Reporter Agent가 파싱 없이 필드로 접근 가능하다.
- [ ] `tests/fixtures/`의 mock 정규화 데이터로 A의 크롤러 없이도 전체 분석 흐름을 테스트했다.
