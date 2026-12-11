# AI 응용한 게시판 도우미 — Self Roadmap

## 1. 학습 목표

이번 과제의 목표는 기존 웹 개발 지식을 바탕으로 LLM 활용 기술인 RAG, MCP, Agent를 게시판 서비스에 연결하고, 각 기술의 역할과 실행 흐름을 이해하는 것이다.

단순히 기능을 구현하는 데 그치지 않고, 게시글 데이터가 AI 검색, 도구 호출, Agent 판단에 어떻게 사용되는지 설명할 수 있어야 한다.

## 2. 과제를 관통하는 핵심 질문

> AI는 어떻게 게시판 데이터를 근거로 사용자의 요청을 이해하고, 필요한 도구를 선택해 신뢰할 수 있는 결과를 만들어 내는가?

이 질문을 통해 다음을 이해한다.

- RAG: 답변에 필요한 근거를 어떻게 검색하는가?
- MCP: AI 애플리케이션이 게시판 기능과 데이터에 어떻게 접근하는가?
- Agent: 사용자의 요청을 분석하고 어떤 도구를 어떤 순서로 사용할지 어떻게 결정하는가?

## 3. 패스트 트랙 질문

> RAG, MCP, Agent는 각각 어떤 문제를 해결하며, 세 기술은 어떻게 연결되어야 사용자의 요청을 정확하게 처리할 수 있는가?

이 질문에 답하기 위해 세 기술의 역할을 구분하고, 각각을 작은 실험으로 검증한다.

1. RAG 없이 LLM에 질문한 결과와 RAG 검색 결과를 제공한 답변을 비교한다.
2. 일반 Python 함수 호출과 MCP Tool 호출의 입력, 실행, 반환 구조를 비교한다.
3. 고정된 실행 순서와 Agent가 도구를 선택하는 실행 방식을 비교한다.

## 4. 학습 및 구현 원칙

각 기술은 다음 순서로 학습한다.

1. **개념 이해:** 해결하려는 문제와 작동 원리를 파악한다.
2. **최소 코드 실험:** 게시판과 분리된 작은 코드로 동작을 확인한다.
3. **게시판 적용:** 실험한 기능을 게시판 데이터와 연결한다.
4. **결과 검증:** 입력, 출력, 오류, 실행 로그를 확인한다.
5. **학습 내용 정리:** 기술의 역할, 선택 이유, 한계점을 README와 WIL에 기록한다.

새로운 웹 프레임워크를 학습하는 데 시간을 쓰지 않는다. 이미 알고 있는 웹 기술을 사용하고, 이번 주차의 학습 목표인 AI 활용 기술에 집중한다.

## 5. Day별 학습 및 구현 계획

### Day 1. 게시판 기본 구조

**공부할 내용**

- 기존 웹 프레임워크의 API 요청과 응답
- 게시글 CRUD와 데이터베이스 구조
- LLM API의 기본 개념

**구현할 내용**

- Flask와 MongoDB 연결
- 게시글 목록·상세·작성 기능
- 댓글 조회·작성 기능
- 게시글 목록·상세·작성 화면
- 게시글 상세 화면의 AI 요약 버튼
- 게시글 Seed Data 30개 이상
- OpenAI API 연결 테스트 1회

**완료 기준**

- 게시판에서 게시글을 작성하고 조회할 수 있다.
- 댓글을 작성하고 조회할 수 있다.
- 게시글 상세 화면에서 AI 요약 기능을 실행할 수 있다.
- Seed Data가 30개 이상 준비되어 있다.
- OpenAI API에서 응답을 받을 수 있다.

### Day 2. OpenAI API와 RAG 준비

**공부할 내용**

- API Key와 Python SDK
- OpenAI Responses API
- Embedding과 Vector Search
- Chunking과 Metadata

**구현할 내용**

- OpenAI API 연결 모듈
- 게시글을 RAG 문서로 변환
- 게시글 제목·본문·태그·댓글을 문서에 포함
- 긴 게시글 본문 Chunking
- 게시글 임베딩 생성
- Vector Store에 저장
- 게시글 ID와 제목 등 Metadata 저장

**완료 기준**

- 게시글이 RAG 문서로 변환된다.
- 게시글을 벡터로 변환하고 저장할 수 있다.
- 임베딩과 원본 게시글을 연결할 수 있다.

### Day 3. RAG 질의응답

**공부할 내용**

- Cosine Similarity
- Top-k 검색
- 검색 결과와 Prompt 결합
- 검색 근거가 부족한 경우의 처리

**구현할 내용**

- 사용자 질문 임베딩
- 질문과 게시글 Chunk 간 유사도 계산
- 관련 게시글 Top-k 검색
- 검색 결과를 LLM Context로 전달
- 출처가 포함된 답변 생성
- 참고 게시글 ID와 제목 표시
- 검색 근거가 부족할 때 근거 부족 응답
- AI 도우미 화면 구현
  - 사용자 질문 입력
  - AI 답변 표시
  - 참고 게시글 목록 표시

**완료 기준**

- 질문에 대해 관련 게시글을 검색할 수 있다.
- 검색 결과를 근거로 답변을 생성한다.
- 답변에 참고 게시글 ID와 제목이 표시된다.
- 근거가 부족한 질문에는 근거가 부족하다고 안내한다.
- 브라우저에서 질문하고 답변을 확인할 수 있다.

### Day 4. MCP Tool 구현

**공부할 내용**

- MCP의 목적과 구조
- MCP Server와 Client
- Tool의 이름, 설명, 입력 스키마
- Tool 목록 조회와 호출
- Tool 호출과 반환값
- 일반 Python 함수 호출과 MCP Tool 호출의 차이

**구현할 내용**

공식 과제에서 제시한 MCP Tool 후보는 다음과 같다.

| Tool | 역할 | 구현 우선순위 |
|---|---|---|
| `search_posts` | 키워드·태그·기간으로 게시글 검색 | 필수 우선 |
| `get_post` | 게시글 ID로 본문과 댓글 조회 | 필수 우선 |
| `summarize_thread` | 게시글과 댓글 요약 | 필수 우선 |
| `suggest_tags` | 제목과 본문을 기반으로 태그 추천 | 필수 우선 |
| `detect_duplicate` | 새 글과 유사한 기존 게시글 탐지 | 통합 시나리오 |
| `create_post_draft` | 제목·본문·태그 초안 생성 | 선택 확장 |

공식 과제는 위 기능 중 최소 3개 구현을 요구한다.

이번 구현에서는 우선 5개를 목표로 하며, 시간에 따라 `create_post_draft`를 추가한다.

**공통 구현 사항**

- Tool 입력 스키마 정의
- 입력값 검증
- 잘못된 입력에 대한 오류 응답
- Tool 실행 결과 반환
- Tool 호출 로그 기록
- MCP Client에서 Tool 목록 조회
- MCP Client에서 Tool 호출
- 테스트 코드 또는 로컬 Script로 실행 결과 확인

**완료 기준**

- 최소 3개 MCP Tool이 구현된다.
- MCP Client에서 Tool 목록을 조회할 수 있다.
- MCP Client에서 Tool을 호출할 수 있다.
- Tool 입력과 반환값을 확인할 수 있다.
- 잘못된 입력과 실행 실패를 처리한다.
- Tool 호출 로그를 확인할 수 있다.

### Day 5. Agent 및 통합

**공부할 내용**

- Function Calling
- Agent 실행 루프
- Tool 선택과 실행 결과 전달
- 요청 유형 분류
- 최대 반복 횟수와 무한 반복 방지
- Tool 실행 실패 처리

**구현할 내용**

#### 1. 사용자 요청 유형 분류

공식 과제에서는 최소 4가지 요청 유형을 처리해야 한다.

| 요청 유형 | 사용자 요청 예시 | 처리 방식 |
|---|---|---|
| 게시판 질문 답변 | 프로세스와 스레드 차이를 설명한 글을 찾아줘 | RAG 검색 |
| 중복 글 확인 | 이 질문을 새 글로 올려도 될까? | 유사 게시글 검색 |
| 글쓰기 보조 | 제목과 태그를 추천해줘 | `suggest_tags` |
| 댓글 요약 | 이 게시글 댓글 흐름을 정리해줘 | `summarize_thread` |
| 운영자 보조 | 논쟁이 심한 댓글이 있는지 봐줘 | 댓글 조회 및 분석 |
| 주간 리포트 | 이번 주 많이 나온 주제를 알려줘 | 기간별 게시글 검색 및 집계 |

우선 앞의 4개 요청 유형을 구현하고, 나머지는 선택적으로 확장한다.

#### 2. Agent 실행 흐름

- 사용자 요청 분석
- 요청 유형 분류
- RAG 또는 MCP Tool 선택
- Tool 실행
- 실행 결과를 LLM에 전달
- 필요하면 추가 Tool 호출
- 최종 답변 생성

#### 3. 실행 안정성

- 최대 반복 횟수 설정
- 동일 Tool의 무한 반복 방지
- Tool 실행 실패 처리
- 실패 원인을 최종 답변에 반영
- 사용한 Tool 목록 표시
- Agent 실행 과정 로그 저장

#### 4. 브라우저 통합 시나리오

- 게시글 작성 화면에 AI 점검 버튼 추가
- 사용자가 작성한 제목과 본문을 Agent에 전달
- 유사 게시글 검색
- Agent가 MCP Tool로 관련 게시글 상세 정보 조회
- 중복 가능성 판단
- 제목과 태그 제안
- 참고 게시글 표시
- 새 게시글 작성 또는 기존 게시글 댓글 작성 제안
- 사용자가 결과를 확인한 뒤 게시글 작성 여부 결정

**완료 기준**

- Agent가 최소 4가지 요청 유형을 구분한다.
- 요청에 따라 RAG 또는 MCP Tool을 선택한다.
- 검색 또는 MCP Tool을 최소 1회 이상 호출한다.
- Tool 실행 결과를 활용해 최종 답변을 생성한다.
- 최대 반복 횟수와 오류 처리가 적용된다.
- 사용한 Tool과 실행 로그를 확인할 수 있다.
- 브라우저에서 게시글 초안을 AI가 점검하고 결과를 제안한다.

## 6. OpenAI API 학습 및 적용

이번 과제에서는 Python SDK를 사용한다.

### 6.1 환경 설정

```bash
pip install openai python-dotenv
```

`.env` 파일:

```env
OPENAI_API_KEY=your_api_key
OPENAI_MODEL=사용할_모델_ID
```

`.gitignore`에 `.env`를 추가한다. API Key를 코드나 Git 저장소에 직접 기록하지 않는다.

**보안 확인 사항**

- API Key를 Python 코드에 하드코딩하지 않는다.
- `.env`와 API Key가 포함된 파일을 `.gitignore`에 추가한다.
- Git 커밋 전에 `git diff --cached`로 민감정보를 확인한다.
- 이미 Git에 노출된 API Key는 삭제만 하지 말고 폐기 후 새 Key를 발급한다.
- 이전 커밋에 노출된 Key가 남아 있다면 Git 기록도 정리한다.

### 6.2 Responses API 첫 호출

```python
import os
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

client = OpenAI(
    api_key=os.getenv("OPENAI_API_KEY")
)

response = client.responses.create(
    model=os.getenv("OPENAI_MODEL"),
    instructions="당신은 게시판 도우미입니다.",
    input="프로세스와 스레드의 차이를 설명해줘."
)

print(response.output_text)
```

**확인할 개념**

- `client`: OpenAI API와 통신하는 객체
- `responses.create()`: 모델에 요청을 보내는 메서드
- `instructions`: 모델의 역할과 응답 지침
- `input`: 모델에 전달하는 사용자 입력

첫 번째 목표는 API 호출에 성공하고 응답을 출력하는 것이다.

### 6.3 Embeddings API

```python
import os
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

client = OpenAI(
    api_key=os.getenv("OPENAI_API_KEY")
)

response = client.embeddings.create(
    model="text-embedding-3-small",
    input="프로세스와 스레드의 차이가 궁금합니다."
)

embedding = response.data[0].embedding

print(len(embedding))
print(embedding[:5])
```

**확인할 개념**

- `embeddings.create()`: 텍스트 임베딩 생성 요청
- `model`: 임베딩 모델 선택
- `input`: 벡터로 변환할 텍스트
- `data[0].embedding`: 생성된 임베딩 벡터

`text-embedding-3-small`의 기본 출력 차원은 1,536이다. 생성한 벡터를 Vector Store에 저장하고 사용자 질문의 벡터와 유사도를 비교한다.

**답해야 할 질문**

1. Embedding은 텍스트를 왜 벡터로 변환하는가?
2. 서로 다른 문장이 어떻게 의미적 유사도를 가질 수 있는가?
3. Cosine Similarity는 무엇을 비교하는가?
4. Top-k 검색은 어떤 기준으로 결과를 선택하는가?

### 6.4 Function Calling

기본 흐름:

1. 모델에 사용 가능한 함수 목록을 전달한다.
2. 모델이 특정 함수를 호출하겠다고 요청한다.
3. 애플리케이션이 실제 함수를 실행한다.
4. 실행 결과를 모델에 전달한다.
5. 모델이 최종 답변을 생성한다.

**구분**

- Function Calling: LLM이 애플리케이션의 함수 호출을 요청하는 방식
- MCP: AI 애플리케이션과 외부 도구 사이의 연결을 표준화하는 프로토콜

두 기술은 같은 개념이 아니다. 이번 과제에서는 각각의 역할과 연결 방식을 확인한다.

## 7. 공식문서 읽기 순서

공식문서를 처음부터 전부 읽지 않고, 구현 단계에 맞춰 필요한 부분을 읽는다.

### 1. OpenAI Developer Quickstart

- 링크: https://platform.openai.com/docs/quickstart
- 읽을 내용:
  - API Key 설정
  - Python SDK 설치
  - Responses API 첫 호출
- 목표: API 호출 성공

### 2. Responses API

- 링크: https://platform.openai.com/docs/api-reference/responses
- 읽을 내용:
  - `model`
  - `instructions`
  - `input`
  - `output_text`
  - `tools`
- 목표: 입력과 응답 구조 이해

### 3. Vector Embeddings

- 링크: https://platform.openai.com/docs/guides/embeddings
- 읽을 내용:
  - Embeddings 개념
  - Embedding 생성
  - Embedding 기반 검색
  - Cosine Similarity
- 목표: RAG의 검색 부분 이해

### 4. Function Calling

- 링크: https://platform.openai.com/docs/guides/function-calling
- 읽을 내용:
  - 작동 방식
  - Tool Calling 흐름
  - 함수 정의 방법
  - Function Call 처리
- 목표: Agent가 외부 함수를 호출하는 원리 이해

### 5. MCP

- 링크: https://platform.openai.com/docs/guides/tools-remote-mcp
- 읽을 내용:
  - MCP 개념
  - Remote MCP Server
  - Responses API와 MCP 연결
  - 승인 및 Tool 실행
- 목표: MCP Server와 Client의 연결 구조 이해

**주의:** OpenAI의 Remote MCP 기능은 공개적으로 접근 가능한 MCP 서버를 Responses API에 연결하는 방식이다. 로컬 MCP 서버를 개발하는 경우에는 별도의 MCP Client를 이용해 연결하는 방식도 고려한다. 과제에서 요구하는 MCP Server 구현과 Tool 호출 검증을 별도로 확인한다.

## 8. 그려본 아키텍처

### 8.1 전체 시스템 구조

게시판 애플리케이션에 RAG, MCP, Agent를 연결한 구조다.

```mermaid
flowchart TB
    USER["사용자"]

    subgraph APP["Application"]
        FLASK["Flask API"]
        BOARD["게시판 Service"]
        AI["AI Service"]
        AO["Agent Orchestrator"]
    end

    subgraph LLM["LLM"]
        API["OpenAI Responses API"]
        FC["Function Calling"]
    end

    subgraph MCP["MCP"]
        CLIENT["MCP Client"]
        SERVER["MCP Server"]

        subgraph TOOLS["MCP Tools"]
            T1["search_posts"]
            T2["get_post"]
            T3["summarize_thread"]
            T4["suggest_tags"]
            T5["detect_duplicate"]
            T6["create_post_draft"]
        end
    end

    subgraph RAG["RAG"]
        RS["RAG Service"]
        EMB["Embedding"]
        SEARCH["Vector Search"]
        VDB[("Vector Store")]
    end

    MDB[("MongoDB")]

    USER --> FLASK
    FLASK --> BOARD
    FLASK --> AI
    BOARD <--> MDB
    AI --> AO

    AO <-->|"API 요청 및 응답"| API
    API --> FC
    FC -->|"Tool 호출 요청"| AO

    AO --> CLIENT
    CLIENT <-->|"MCP Protocol"| SERVER

    SERVER --> TOOLS
    T1 --> MDB
    T2 --> MDB
    T3 --> MDB
    T4 --> API
    T5 --> RS
    T6 --> API

    RS --> EMB
    EMB --> SEARCH
    SEARCH <--> VDB
    RS --> MDB

    AO --> FLASK
    FLASK --> USER
```

### 8.2 각 구성 요소의 책임

| 구성 요소 | 역할 |
|---|---|
| Flask API | 브라우저 요청 수신 및 응답 반환 |
| 게시판 Service | 게시글과 댓글 CRUD 처리 |
| AI Service | AI 관련 기능 진입점 |
| Agent Orchestrator | LLM 요청·응답, Tool 실행, 결과 전달 및 반복 제어 |
| OpenAI Responses API | 사용자 요청 분석 및 답변 생성 |
| Function Calling | LLM이 사용할 Tool의 호출 요청 생성 |
| MCP Client | MCP Server와 통신하고 Tool 호출 |
| MCP Server | MCP Tool 제공 및 실행 |
| MCP Tools | 게시글 검색, 상세 조회, 댓글 요약, 태그 추천, 중복 탐지 등 |
| RAG Service | 임베딩 생성, 유사도 검색 및 검색 결과 구성 |
| MongoDB | 게시글과 댓글 원본 데이터 저장 |
| Vector Store | 게시글 Chunk와 임베딩 저장 및 검색 |

### 8.3 Agent Orchestrator 실행 흐름

Agent Orchestrator는 LLM과 외부 Tool 사이에서 전체 실행 흐름을 관리한다.

```mermaid
sequenceDiagram
    actor User as 사용자
    participant AO as Agent Orchestrator
    participant LLM as OpenAI Responses API
    participant MC as MCP Client
    participant MS as MCP Server
    participant RAG as RAG Service
    participant VDB as Vector Store

    User->>AO: 사용자 질문
    AO->>LLM: 질문 및 Tool 정의 전달
    LLM-->>AO: Function Calling 요청

    AO->>MC: Tool 실행 요청
    MC->>MS: MCP Tool 호출
    MS->>RAG: 게시글 검색 요청
    RAG->>VDB: 유사도 검색
    VDB-->>RAG: 검색 결과
    RAG-->>MS: 검색 결과 반환
    MS-->>MC: Tool 실행 결과
    MC-->>AO: 실행 결과 반환

    AO->>LLM: Tool 실행 결과 전달
    LLM-->>AO: 최종 답변 생성
    AO-->>User: 최종 답변 반환
```

실행 단계별 책임은 다음과 같다.

1. 사용자: 게시판에 질문을 입력한다.
2. Agent Orchestrator: 사용자 요청을 받아 LLM API에 전달한다.
3. OpenAI Responses API: 요청을 분석하고 필요한 Tool 호출을 요청한다.
4. Agent Orchestrator: Tool 호출 요청을 확인하고 실행을 관리한다.
5. MCP Client: MCP Server에 Tool 실행을 요청한다.
6. MCP Server: 등록된 MCP Tool을 실행한다.
7. RAG Service: 필요한 경우 임베딩과 벡터 검색을 수행한다.
8. MCP Server: Tool 실행 결과를 반환한다.
9. Agent Orchestrator: 실행 결과를 LLM에 전달한다.
10. OpenAI Responses API: 실행 결과를 바탕으로 최종 답변을 생성한다.
11. Agent Orchestrator: 최종 답변을 사용자에게 반환한다.

**참고:** 위 흐름은 MCP Tool을 호출하는 경우다. RAG 질의응답은 Agent가 직접 RAG Service를 호출하는 방식으로도 구성할 수 있다.

### 8.4 Function Calling과 MCP의 차이

두 기술은 서로 다른 역할을 담당한다.

| 구분 | Function Calling | MCP |
|---|---|---|
| 목적 | Tool 호출 요청 생성 | 외부 Tool 연결 및 실행 |
| 주체 | LLM API | MCP Client / MCP Server |
| 주요 역할 | 호출할 Tool과 인자 결정 | Tool 탐색, 호출 및 결과 반환 |
| 실행 | 애플리케이션이 실제 실행 | MCP Server가 Tool 실행 |

**실행 예시**

LLM이 `search_posts` 호출을 요청했다고 가정한다.

```json
{
  "name": "search_posts",
  "arguments": {
    "query": "Transformer 공부 방법"
  }
}
```

이 응답은 실제 게시글 검색 결과가 아니라 Tool 호출 요청이다.

- LLM: 사용할 Tool과 인자 결정
- Agent Orchestrator: 호출 요청 확인 및 실행 관리
- MCP Client: MCP Server에 호출 요청 전달
- MCP Server: `search_posts` 실행
- 게시판 Service 또는 RAG Service: 관련 게시글 검색
- Agent Orchestrator: 실행 결과를 LLM에 전달

즉, LLM은 Tool 호출을 요청하고 애플리케이션이 실제 실행을 관리한다.

### 8.5 MCP Server와 RAG Service의 관계

MCP Server와 RAG Service는 반드시 별도의 서버 프로세스일 필요는 없다.

이번 과제에서는 다음과 같이 구성할 수 있다.

- MCP Server: 게시판 기능을 MCP Tool로 제공
- RAG Service: 임베딩, 벡터 검색 및 검색 결과 구성
- Vector Store: 게시글 임베딩 저장 및 검색

예를 들어 의미 기반 검색 기능이 필요한 경우 RAG Service를 호출하도록 구성한다.

```text
MCP Client
    |
    v
MCP Server
    |
    v
search_posts()
    |
    v
게시판 Service 또는 RAG Service
    |
    +---- MongoDB 조회
    |
    +---- Embedding
    |
    +---- Vector Search
    |
    v
검색 결과 반환
```

다만 MCP Server가 반드시 RAG Service를 거쳐야 하는 것은 아니다.

- 일반 게시글 조회: MongoDB 직접 조회
- 키워드·태그·기간 검색: 게시판 Service 조회
- 의미 기반 게시글 검색: RAG Service 호출
- 댓글 요약: MongoDB에서 댓글 조회 후 LLM에 전달

검색 로직을 독립적으로 관리하거나 여러 기능에서 재사용할 필요가 있을 때 RAG Service를 분리한다.

### 8.6 구현 시 고려할 두 가지 연결 방식

| 구분 | 방식 A | 방식 B |
|---|---|---|
| Tool 연결 | 애플리케이션이 MCP Client 사용 | Responses API에 Remote MCP Server 연결 |
| 실행 관리 | Agent Orchestrator가 관리 | Responses API의 MCP Tool 연동 기능 활용 |
| MCP Client | 애플리케이션에 구현 | 별도 Client 구현 없이 API 기능 활용 가능 |
| 이번 과제 | 우선 구현 | 비교 및 확장 학습 |

이번 과제에서는 **방식 A를 우선 구현**한다.

직접 MCP Client와 Server를 연결하면서 Tool 목록 조회, 호출, 반환값, 오류 처리 과정을 확인하기 위해서다.

OpenAI Responses API의 Remote MCP 기능은 별도의 연결 방식으로 이해하고, 직접 구현한 구조와 비교한다.

## 9. LangChain 학습 전략

처음부터 LangChain을 도입하지 않는다.

1. OpenAI SDK로 직접 LLM 호출
2. 직접 Embedding 및 Vector Search
3. 직접 RAG 구성
4. MCP Server와 Client 구현
5. Function Calling으로 Agent 구성
6. 시간이 남으면 LangChain으로 일부 기능을 재구현해 비교

**비교할 질문**

- 직접 구현한 코드보다 얼마나 간결해지는가?
- 내부 실행 과정을 얼마나 쉽게 추적할 수 있는가?
- Tool 연결과 오류 처리가 얼마나 편리해지는가?
- 프레임워크에 종속되는 부분은 무엇인가?

LangChain은 공식 과제의 필수 기술이 아니다. 직접 구현을 완료한 후 학습 목적에 따라 선택적으로 비교한다.

## 10. 하루 학습 시간 배분

| 구분 | 권장 비율 |
|---|---:|
| 개념 학습 | 20% |
| 직접 구현 | 50% |
| 테스트 및 정리 | 30% |

각 기술을 공부할 때 다음 질문에 답할 수 있어야 한다.

1. 이 기술은 어떤 문제를 해결하는가?
2. 입력과 출력은 무엇인가?
3. 내부적으로 어떤 순서로 동작하는가?
4. 기존 방식과 비교하면 무엇이 달라지는가?
5. 실패하는 상황은 무엇인가?

개념을 이해한 뒤 작은 실험을 진행하고, 결과를 확인한 다음 게시판에 적용한다.

## 11. 진행 체크리스트

### Day 1 · 게시판 기본 구조

- [ ] 기존 웹 프레임워크와 DB 구조 확인
- [ ] Flask와 MongoDB 연결
- [ ] 게시글 목록·상세·작성 API 구현
- [ ] 댓글 조회·작성 API 구현
- [ ] 게시글 목록·상세·작성 화면 구현
- [ ] 게시글 상세 화면 AI 요약 버튼 구현
- [ ] Seed Data 30개 이상 생성
- [ ] OpenAI API 첫 호출 성공

### Day 2 · LLM 및 RAG 준비

- [ ] OpenAI Python SDK 설정
- [ ] Responses API 이해
- [ ] Embedding 생성
- [ ] 게시글 문서 변환
- [ ] 긴 게시글 Chunking
- [ ] Metadata 구성
- [ ] 게시글 임베딩 저장
- [ ] 원본 게시글과 임베딩 연결 확인

### Day 3 · RAG

- [ ] 질문 임베딩 생성
- [ ] Cosine Similarity 검색
- [ ] Top-k 검색 구현
- [ ] Context 기반 답변 생성
- [ ] 참고 게시글 ID와 제목 출력
- [ ] 근거 부족 응답 처리
- [ ] AI 도우미 화면 구현
- [ ] 브라우저에서 질문 및 답변 확인

### Day 4 · MCP

- [ ] MCP Server 구현
- [ ] MCP Client 연결
- [ ] MCP Tool 최소 3개 구현
- [ ] 우선 구현할 Tool 5개 검토
- [ ] Tool 입력 스키마 정의
- [ ] Tool 목록 조회 확인
- [ ] 입력 검증 및 오류 처리
- [ ] Tool 호출 로그 저장
- [ ] 테스트 코드 또는 로컬 Script에서 Tool 호출 확인

### Day 5 · Agent 통합

- [ ] Function Calling 구현
- [ ] 사용자 요청 유형 최소 4개 분류
- [ ] RAG 및 MCP Tool 연동
- [ ] Tool 선택 및 실행 결과 전달
- [ ] 검색 또는 MCP Tool 최소 1회 이상 호출
- [ ] 최대 반복 횟수 설정
- [ ] 동일 Tool 무한 반복 방지
- [ ] Tool 실행 실패 처리
- [ ] 사용한 Tool 목록 표시
- [ ] Agent 실행 로그 저장
- [ ] 게시글 작성 화면 AI 점검 기능 구현
- [ ] 통합 시나리오 테스트
- [ ] 테스트 질문 5개 및 결과 기록
- [ ] README 작성
- [ ] WIL 정리 및 발표 준비

## 12. 최종 검증 및 제출물

### 12.1 필수 화면

- [ ] 게시글 목록 화면: 제목, 작성자, 태그, 작성일 표시
- [ ] 게시글 상세 화면: 본문, 댓글, AI 요약 버튼 표시
- [ ] 게시글 작성 화면: 제목, 본문, 태그 입력
- [ ] AI 도우미 화면: 질문 입력, 답변, 참고 게시글 표시
- [ ] AI 점검 기능: 게시글 초안 분석 및 작성 제안

### 12.2 필수 API

- [ ] `GET /api/posts`: 게시글 목록 조회
- [ ] `GET /api/posts/<id>`: 게시글 상세 조회
- [ ] `POST /api/posts`: 게시글 작성
- [ ] `POST /api/posts/<id>/comments`: 댓글 작성
- [ ] `GET /api/posts/<id>/comments`: 댓글 조회
- [ ] `POST /api/rag/ask`: RAG 질의응답
- [ ] `POST /api/agent/run`: Agent 실행

로그인 및 회원가입은 구현 범위에 포함하지 않는다. 작성자는 임의의 문자열로 입력할 수 있도록 한다.

### 12.3 데이터 및 AI 기능

- [ ] 게시글 Seed Data 30개 이상
- [ ] 게시글 제목·본문·태그·댓글을 RAG 문서로 변환
- [ ] 긴 본문 Chunking
- [ ] 임베딩 생성 및 저장
- [ ] Top-k 검색
- [ ] 검색 결과를 Context로 전달
- [ ] 참고 게시글 ID와 제목 표시
- [ ] 근거 부족 응답
- [ ] MCP Tool 최소 3개
- [ ] Tool 입력 검증 및 오류 응답
- [ ] Tool 호출 로그
- [ ] Agent 요청 유형 최소 4개
- [ ] Agent 검색 또는 MCP Tool 호출
- [ ] Agent 최대 반복 횟수 및 무한 반복 방지
- [ ] Tool 실패 처리 및 실행 로그

### 12.4 통합 시나리오

공식 과제의 마지막 통합 시나리오를 기준으로 검증한다.

1. 사용자가 게시글 작성 화면에 질문 초안을 입력한다.
2. 사용자가 AI로 점검 버튼을 누른다.
3. Agent가 유사 게시글을 검색한다.
4. Agent가 MCP Tool로 관련 게시글 상세 정보를 가져온다.
5. Agent가 중복 가능성, 추천 제목, 추천 태그, 참고 게시글을 제안한다.
6. 사용자는 제안을 참고해 게시글을 저장한다.

**예시 입력**

프로세스와 스레드의 차이를 공부했는데 문맥 교환 비용이 아직 헷갈립니다. 이 질문을 게시판에 올려도 될까요?

**예시 출력에 포함할 내용**

- 중복 가능성 판단
- 관련 게시글 목록
- 새 글 작성 또는 기존 글 댓글 작성 제안
- 개선된 제목
- 추천 태그
- 사용한 Tool 목록

### 12.5 테스트 질문 5개

서로 다른 기능을 검증할 수 있도록 질문을 구성한다.

1. **게시판 정보 검색:** 특정 주제에 관한 게시글을 찾아 요약해줘.
2. **근거 확인:** 특정 기술에 관한 게시글의 핵심 내용을 출처와 함께 알려줘.
3. **중복 게시글 확인:** 작성하려는 게시글과 유사한 게시글이 있는지 확인해줘.
4. **댓글 요약:** 특정 게시글의 댓글에서 주요 의견을 요약해줘.
5. **게시글 작성 지원:** 작성한 초안을 검토하고 제목과 태그를 추천해줘.

각 질문에 대해 다음 내용을 기록한다.

| 기록 항목 | 내용 |
|---|---|
| 입력 질문 | 사용자가 입력한 질문 |
| 예상 동작 | RAG 또는 MCP Tool의 실행 예상 |
| 실제 실행 | 실제 선택된 Tool과 실행 결과 |
| 최종 답변 | LLM이 생성한 답변 |
| 참고 자료 | 검색된 게시글 ID와 제목 |
| 평가 | 정확성, 근거 적절성, 오류 여부 |

### 12.6 README 필수 항목

- [ ] 프로젝트 소개 및 학습 목표
- [ ] 기술 스택
- [ ] 설치 및 실행 방법
- [ ] 환경변수 설정 방법
- [ ] 프로젝트 디렉터리 구조
- [ ] 주요 화면 및 실행 결과
- [ ] API 목록 및 요청·응답 예시
- [ ] 데이터 스키마
- [ ] RAG 처리 흐름
- [ ] MCP Server와 Client 구조
- [ ] MCP Tool 목록과 입력·출력
- [ ] Agent 실행 흐름 및 요청 유형
- [ ] 통합 시나리오 실행 결과
- [ ] 테스트 질문 5개와 결과
- [ ] 학습한 내용
- [ ] 구현 과정에서 발생한 문제와 해결 방법
- [ ] 시스템의 한계와 개선 방향

### 12.7 공식 제출물

**첫날 금요일 자정까지**

- [ ] 팀 GitHub Repository URL 제출 (팀당 1명)
- [ ] 팀 GitHub Projects URL 제출 (팀당 1명)

**마지막 날 목요일 오후 6시까지**

- [ ] 이번 주 작성한 개인 블로그 게시물
- [ ] 블로그 URL을 지정 태그와 함께 포럼에 등록
- [ ] WIL(Weekly I Learned) 작성

## 13. 최종 학습 목표

최종적으로 다음을 설명하고 시연할 수 있어야 한다.

- LLM API에 요청을 보내고 응답을 받는 과정
- 게시글을 임베딩하고 관련 데이터를 검색하는 과정
- 검색 결과를 근거로 답변을 생성하는 RAG 흐름
- MCP Server가 게시판 기능을 Tool로 제공하는 방식
- MCP Client가 Tool을 조회하고 호출하는 과정
- Agent가 사용자 요청에 따라 RAG 또는 MCP Tool을 선택하고 실행하는 과정
- Function Calling과 MCP의 역할 차이
- 직접 구현과 LangChain 활용 방식의 차이
- 시스템의 한계와 개선 방향

**최종 목표:** LLM API → RAG → MCP → Agent로 이어지는 AI 애플리케이션의 전체 실행 구조를 이해하고, 각 계층의 역할과 설계 이유를 설명할 수 있다.

---

## 14. 공식 과제 및 팀 진행 일정 일치 여부

### 14.1 공식 과제 요구사항과 Self Roadmap 비교

| 공식 과제 요구사항 | Self Roadmap 반영 위치 | 일치 여부 |
|---|---|---|
| LLM 활용 기술 RAG, MCP, Agent 학습 | 1~5절 | 일치 |
| 기존 웹 기술 활용 | 4절, Day 1 | 일치 |
| 게시글 Seed Data 30개 이상 | Day 1, 12.3 | 일치 |
| 게시글 목록·상세·작성 화면 | Day 1, 12.1 | 일치 |
| 댓글 조회·작성 | Day 1, 12.2 | 일치 |
| AI 요약 버튼 | Day 1, 12.1 | 일치 |
| AI 도우미 화면 | Day 3, 12.1 | 일치 |
| 제목·본문·태그·댓글 RAG 문서화 | Day 2 | 일치 |
| 긴 본문 Chunking | Day 2 | 일치 |
| Embedding 생성 및 저장 | Day 2 | 일치 |
| Top-k 검색 및 Context 구성 | Day 3 | 일치 |
| 출처 게시글 ID와 제목 표시 | Day 3 | 일치 |
| 근거 부족 응답 | Day 3 | 일치 |
| MCP Tool 최소 3개 | Day 4, 12.3 | 일치 |
| Tool 입력 검증 및 오류 응답 | Day 4 | 일치 |
| Tool 호출 로그 | Day 4 | 일치 |
| MCP Client Tool 호출 확인 | Day 4 | 일치 |
| Agent 요청 유형 최소 4개 | Day 5 | 일치 |
| 검색 또는 MCP Tool 최소 1회 호출 | Day 5 | 일치 |
| 최대 반복 횟수 및 무한 반복 방지 | Day 5 | 일치 |
| Tool 실패 이유 반영 | Day 5 | 일치 |
| 사용한 Tool 목록 표시 | Day 5 | 일치 |
| Agent 실행 로그 저장 | Day 5 | 일치 |
| 통합 시나리오 AI 점검 | Day 5, 12.4 | 일치 |
| 테스트 질문 5개와 실행 결과 | 12.5 | 일치 |
| README 및 한계점 정리 | 12.6 | 일치 |
| WIL 및 블로그 제출 | 12.7 | 일치 |

### 14.2 공식 과제에서 추가로 확인할 사항

| 항목 | 공식 과제 기준 | 개인 계획 |
|---|---|---|
| MCP Tool | 제시된 6개 중 최소 3개 | 우선 5개, 나머지 1개 선택 확장 |
| Agent 요청 유형 | 최소 4개 | 우선 4개, 추가 2개 확장 |
| 게시판 API | 예시 API 구현 | 동일한 API 구성 |
| AI 요약 | 상세 화면에 버튼 표시 | 별도 기능으로 구현 |
| AI 도우미 | 질문·답변·참고 게시글 | 동일하게 구현 |
| 테스트 | 질문 5개와 결과 | 질문 및 실행 결과 기록 |
| LangChain | 필수 요구사항 없음 | 선택적 비교 학습 |

### 14.3 팀 진행 일정과 개인 일정 비교

| 날짜 | 공식 과제 진행 흐름 | 개인 Self Roadmap | 일치 여부 |
|---|---|---|---|
| 12/10 목 | 학습 시작 | LLM API 개념, API Key, 환경 설정, 첫 호출 | 일치 |
| 12/11 금 | 게시판 기본 구조 준비 | Flask + MongoDB, 게시글·댓글 API와 화면 | 일치 |
| 12/12 토 | 게시판 기능 보완 | Seed Data, AI 요약 버튼 | 일치 |
| 12/13 일 | RAG 준비 및 질의응답 | Chunking, Embedding, Vector Store, RAG API | 일치 |
| 12/14 월 | MCP 구현 | MCP Server/Client, Tool 5개 목표, 검증·오류·로그 | 일치 |
| 12/15 화 | Agent 통합 | Agent 실행 루프, 요청 유형, 통합 시나리오 | 일치 |
| 12/16 수 | 결과물 검증 및 정리 | 테스트 5개, README, 발표 리허설 | 일치 |
| 12/17 목 | 주간 결과 발표 및 WIL 제출 | 발표 및 WIL 제출 | 일치 |

### 14.4 별도로 확인해야 하는 팀 일정

| 일정 | 공식 일정 | 개인 대응 |
|---|---|---|
| 팀 선택 설문 | 금요일 낮 12시까지 | 설문 제출 |
| 팀 매칭 발표 | 금요일 오후 6시까지 | 팀 구성 확인 |
| GitHub Repository 제출 | 첫날 금요일 자정까지 | 팀 Repository URL 제출 |
| GitHub Projects 제출 | 첫날 금요일 자정까지 | 팀 Projects URL 제출 |
| AWS 특강 | 화요일 오전 10시, 8시간 | 개인 프로젝트 일정과 병행 조정 |
| 주간 결과 발표 | 목요일 오전 10시 | README 기반 4분 발표 준비 |
| WIL 제출 | 마지막 날 목요일 오후 6시까지 | 개인 블로그 URL과 지정 태그 등록 |

**협업 관련 참고**

- 공식 과제는 개인 프로젝트이며, 팀원 모두 AI 활용 기술을 익히는 것이 목표다.
- 오전 팀 미팅에서 서로 진도를 확인한다.
- 저녁 코어타임에서 기술적인 질문과 문제를 해결한다.
- 최종 발표는 팀 대표 1명이 진행한다.
- 발표자는 개별 브랜치의 README.md를 기반으로 4분 발표를 준비한다.

### 14.5 추가 운영 체크리스트

**GitHub**

- [ ] 팀 Repository 생성 및 URL 확인
- [ ] 팀 GitHub Projects 생성 및 URL 확인
- [ ] 개인 브랜치 생성 및 관리
- [ ] README.md 작성
- [ ] API Key 및 `.env` Git 추적 여부 확인
- [ ] GitHub Push Protection 오류 확인 및 해결

**AWS**

- [ ] AWS 크레딧 적용 여부 확인
- [ ] 비용 확인
- [ ] CloudWatch 결제 경보 생성
- [ ] 프로젝트 종료 후 사용한 AWS 리소스 삭제

**발표 및 WIL**

- [ ] 프로젝트 소개
- [ ] RAG 구현 흐름 설명
- [ ] MCP Server와 Client 설명
- [ ] Agent 실행 과정 설명
- [ ] 통합 시나리오 시연
- [ ] 구현 과정에서 배운 점과 한계점 정리
- [ ] 4분 발표 리허설
- [ ] 개인 블로그 및 WIL 제출

---

## 15. 최종 진행 원칙

이번 과제에서는 다음 순서로 구현한다.

1. 게시판 자체가 정상적으로 동작하도록 만든다.
2. 게시글 데이터를 RAG에서 사용할 수 있는 형태로 변환한다.
3. 검색된 게시글을 근거로 LLM이 답변하도록 구현한다.
4. MCP Server와 Client를 연결해 게시판 기능을 Tool로 제공한다.
5. Agent가 사용자 요청을 분석하고 필요한 RAG 또는 MCP Tool을 선택하도록 구현한다.
6. 브라우저에서 통합 시나리오를 실행하고 결과를 검증한다.
7. README, 테스트 결과, WIL을 정리한다.

**최종 구현 방향**

```text
Flask + MongoDB
       |
       v
    AI Service
       |
       v
Agent Orchestrator
       |
       +----------> RAG Service
       |                  |
       |                  v
       |              Vector Store
       |
       v
  OpenAI API
       |
       v
Function Calling
       |
       v
  MCP Client
       |
       v
  MCP Server
       |
       v
    MCP Tools
       |
       v
 MongoDB / RAG Service
```

RAG와 MCP는 서로 대체하는 기술이 아니다. RAG는 게시판 데이터를 검색해 답변의 근거를 제공하고, MCP는 게시판 기능을 AI 애플리케이션이 호출할 수 있도록 제공한다. Agent는 사용자 요청에 따라 필요한 기능을 선택하고 실행한다.

이번 과제의 최종 목표는 단순히 AI 게시판을 완성하는 것이 아니라, **LLM API, RAG, MCP, Agent가 하나의 애플리케이션에서 어떻게 연결되고 실행되는지 직접 구현하고 설명하는 것**이다.