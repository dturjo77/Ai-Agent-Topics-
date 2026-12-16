# সপ্তাহ ৭ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ৬-এর agent loop-কে একটা **HTTP API-তে** পরিণত করা — FastAPI-তে endpoint, Pydantic request/response validation, streaming (SSE), async/parallel LLM কল, timeout/cancellation — আর সেই API-কে **mocked LLM দিয়ে test** করা।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 1]** = InterviewDuniya "Backend engineering for AI apps" (FastAPI, Async Python, Testing), **[120D Day 44]** = Day 44 (FastAPI Deployment — endpoint অংশ), **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস (testing pyramid, TestClient, coverage)।

> **সপ্তাহ ৬-এর সাথে সংযোগ:** সপ্তাহ ৬-এ `run_agent()` loop বানিয়েছেন — CLI থেকে চালাতেন। এই সপ্তাহে সেই loop-কে `POST /chat` endpoint-এ বসাবেন; `agent_trace.jsonl`-এর structured log API-তেও চলবে। auth, Docker, PostgreSQL/Redis — **এই সপ্তাহে নয়** (সপ্তাহ ৮-এ)। এই সপ্তাহের ফোকাস: API স্তর + async + streaming + testing।

---

## গুচ্ছ ১ — FastAPI Basics (route, param, validation, docs)

### ১.১ FastAPI App ও প্রথম Route

**কী শিখবেন:** FastAPI app বানানো ও route:
```python
# app/main.py
from fastapi import FastAPI

app = FastAPI(title="Agent API", version="0.1.0")

@app.get("/health")
def health():
    return {"status": "ok"}
```
চালানো: `uvicorn app.main:app --reload` → `http://127.0.0.1:8000/health`। `--reload` dev-এ কোড বদলালে সার্ভার নিজে রিস্টার্ট করে (production-এ `--reload` নয়)। **কেন FastAPI:** Python-এর সবচেয়ে ব্যবহৃত LLM API framework — Pydantic বিল্ট-in, async প্রথম-শ্রেণির, auto docs, dependency injection।

**কেন:** সপ্তাহ ৬-এর loop CLI-তে ছিল; সপ্তাহ ৭-এ HTTP-তে — সপ্তাহ ১৪-এর MCP server (HTTP transport), সপ্তাহ ১৬-এর deployment, সপ্তাহ ১৭-এর observability — সব HTTP endpoint-এর ওপর দাঁড়ানো। InterviewDuniya Stage 1 "FastAPI" — Stage 1 exit checklist: *"FastAPI service with Pydantic models and working auto-generated docs"*।

**যাচাই:** `/health` চালু করে ব্রাউজারে/curl-এ হিট করুন — `{"status": "ok"}` আসে। Uvicorn log-এ request দেখুন। `--reload` কাজ করে দেখুন (ফাইল বদলান)।

**সোর্স:** [ID Stage 1 — "FastAPI": Routes] + [120D Day 44 — FastAPI Deployment (endpoint অংশ)]

---

### ১.২ Path Params ও Query Params

**কী শিখবেন:** URL-এ ডেটা পাঠানোর দুই উপায় — **path param** (resource চিহ্নিত করে) আর **query param** (ফিল্টার/সার্চ):
```python
@app.get("/conversations/{conversation_id}")
def get_conversation(conversation_id: str, limit: int = 10, include_trace: bool = False):
    return {"id": conversation_id, "limit": limit, "include_trace": include_trace}
```
- `{conversation_id}` — path param, function argument হিসেবে আসে; type hint দিলে FastAPI validate করে।
- `limit: int = 10` — query param (`/conversations/abc?limit=5`); ডিফল্ট দেওয়া থাকলে optional।
- `include_trace: bool = False` — `true`/`false` string FastAPI নিজে bool-এ বদলায়; ভুল হলে `422 Unprocessable Entity`।

**কেন:** সপ্তাহ ৯–১০-এর RAG endpoint (`/documents/{doc_id}`, `/search?query=...`), সপ্তাহ ১৪-এর MCP server routes — সব path/query param। REST-এর মূল ধারণা এখানে। Validation FastAPI নিজে করে — আপনার কোডে `if not isinstance(...)` লিখতে হয় না।

**যাচাই:** `limit=abc` দিলে কী হয় (`422` + JSON error detail)? `limit=-5` দিলে? — FastAPI type validate করে, কিন্তু range (≥0) চাইলে `Query(ge=0)` লাগবে (১.৪)।

**সোর্স:** [ID Stage 1 — "FastAPI": path and query parameters] + [120D Day 44]

---

### ১.৩ Pydantic Request/Response Models

**কী শিখবেন:** Body-তে JSON আসলে **Pydantic model** দিয়ে গ্রহণ করুন:
```python
from pydantic import BaseModel, Field

class ChatRequest(BaseModel):
    message: str = Field(min_length=1, max_length=4000)
    conversation_id: str | None = None
    temperature: float = Field(default=0.2, ge=0, le=2)

class ChatResponse(BaseModel):
    reply: str
    conversation_id: str
    steps: int
    cost_usd: float

@app.post("/chat", response_model=ChatResponse)
def chat(req: ChatRequest) -> ChatResponse:
    ...
```
**সপ্তাহ ৪-এর শিক্ষা এখানে ঘুরে আসে:** system prompt/LLM output-এ `model_validate_json` দিয়ে Pydantic লাগিয়েছেন — এখানে **request body validate** (client ভুল পাঠালে FastAPI `422` দেয়, আপনার কোড চলেই না) আর **response model** (`response_model=ChatResponse` — return করলে FastAPI validate করে; আপনার কোড ভুল shape দিলে server-side error, client ভুল ডেটা পায় না)।

**গুরুত্বপূর্ণ:** `response_model`-এ Pydantic model দিলে FastAPI: (ক) validate করে, (খ) extra field বাদ দেয় (security — internal `debug` ফিল্ড leak হয় না), (গ) auto docs-এ schema দেখায়।

**কেন:** সপ্তাহ ৮-এর FastAPI + PostgreSQL-এ একই প্যাটার্ন (notes API); সপ্তাহ ১৪-এর MCP server-এ tool arguments; সপ্তাহ ১৬-এর deployment-এ API contract। InterviewDuniya Stage 1 exit checklist: *"FastAPI service with Pydantic models"* — সরাসরি এটা।

**যাচাই:** `message: ""` পাঠান — `422` (min_length); `temperature: 5` — `422` (le=2); ভুল টাইপ (`message: 123`) — `422`। `response_model` বাদ দিয়ে extra ফিল্ড return করুন — ক্লায়েন্টে আসে কি না দেখুন (আসে — খারাপ)। `response_model`-এ থাকলে আসে না — যাচাই করুন।

**সোর্স:** [ID Stage 1 — "FastAPI": Request and response models with Pydantic, automatic validation] + [120D Day 44]

---

### ১.৪ HTTPException ও Error Responses

**কী শিখবেন:** Error ফেরত দেওয়ার সঠিক উপায়:
```python
from fastapi import HTTPException

@app.get("/conversations/{conversation_id}")
def get_conversation(conversation_id: str):
    conv = store.get(conversation_id)
    if conv is None:
        raise HTTPException(status_code=404, detail="Conversation not found")
    return conv

@app.post("/chat")
def chat(req: ChatRequest):
    try:
        return run_agent(req)
    except AgentMaxStepsError as e:
        raise HTTPException(status_code=422, detail=f"Agent stopped: {e}")
    except UpstreamLLMError as e:
        raise HTTPException(status_code=502, detail="LLM provider error")
```
**Status code-এর সঠিক ব্যবহার (সপ্তাহ ১-এর শিক্ষা পুনর্ব্যবহার):** `400` — client-এর request ভুল; `404` — resource নেই; `422` — validation fail (FastAPI default); `500` — আপনার কোডে অপ্রত্যাশিত bug; `502`/`503` — upstream (LLM provider) সমস্যা; `429` — rate limit (আপনার API-র সীমা)। **নিয়ম:** internal exception detail ক্লায়েন্টকে দেবেন না (stack trace leak); log-এ রাখুন, ক্লায়েন্টকে safe message দিন।

**কেন:** সপ্তাহ ৮-এর notes API-তে auth fail `401`/`403`; সপ্তাহ ১৭-এর observability-তে error rate metric (status code ভিত্তিক); সপ্তাহ ১৯-এর reliability (fallbacks, degraded mode)। সপ্তাহ ১-এ status code শিখেছেন abstractভাবে — এখানে নিজের API-তে প্রয়োগ।

**যাচাই:** `404` ট্রিগার করুন — JSON `{"detail": "Conversation not found"}` আসে; `422` (validation) আর `404` (not found)-এর body ফরম্যাট তুলনা করুন। mock LLM fail করান — `502` আসে, internal stack trace client-এ যায় না।

**সোর্স:** [ID Stage 1 — "FastAPI"] + [ID Stage 0 — "How the web works: status codes" (পুনঃপ্রয়োগ)]

---

### ১.৫ OpenAPI Docs (Auto-generated)

**কী শিখবেন:** FastAPI স্বয়ংক্রিয়ভাবে API ডকুমেন্টেশন বানায় — `http://127.0.0.1:8000/docs` (Swagger UI) আর `/redoc`। এটা **OpenAPI schema** থেকে তৈরি — যেটা আপনার Pydantic model, path/query param, response_model থেকে FastAPI নিজে বের করে।
```python
app = FastAPI(
    title="Agent API",
    description="Multi-tool LLM agent over HTTP",
    version="0.1.0",
)
```
**ভালো docs-এর কৌশল:** endpoint-এ `summary`, `description`, `response_model`, `tags`:
```python
@app.post("/chat", response_model=ChatResponse, tags=["chat"],
          summary="Send a message to the agent",
          description="Runs the ReAct loop; streams if `stream=true`.")
```
সবচেয়ে দামি: `/docs`-এ "Try it out" দিয়ে **ব্রাউজার থেকেই API কল** করা — curl/Postman ছাড়াই।

**কেন:** InterviewDuniya Stage 1 exit checklist: *"...working auto-generated docs"*; সপ্তাহ ১৪-এর "Turning OpenAPI specs into tools" — OpenAPI → MCP tool; সপ্তাহ ১৬-এর enterprise platform-এ API contract। recruiter `/docs` খুললে API-র মূল্য এক নজরে বোঝে।

**যাচাই:** `/docs` খুলুন — প্রতিটা endpoint, schema, example দেখা যায়? একটা request "Try it out" দিয়ে পাঠান — কাজ করে? `response_model`-এ field যোগ করে দেখুন `/docs`-এ schema আপডেট হয় কি না।

**সোর্স:** [ID Stage 1 — "FastAPI": Automatic API docs (OpenAPI)] + [ID Stage 7 — "Other standards: Turning OpenAPI specs into tools" (precursor)]

---

## গুচ্ছ ২ — Dependency Injection ও Background Tasks

### ২.১ Dependency Injection (DI)

**কী শিখবেন:** FastAPI-র `Depends` — endpoint-এ **shared dependency** inject করা:
```python
from fastapi import Depends

# shared resources
def get_llm_client():
    client = LLMClient(api_key=settings.OPENAI_API_KEY, model=settings.LLM_MODEL)
    return client

def get_storage():
    return ExpenseStorage(settings.DB_PATH)

@app.post("/chat")
def chat(req: ChatRequest,
         llm: LLMClient = Depends(get_llm_client),
         store: ExpenseStorage = Depends(get_storage)):
    ...
```
**কেন DI (আর শুধু global নয়):**
- **Testing-এ override:** `app.dependency_overrides[get_llm_client] = lambda: FakeLLMClient()` — test-এ আসল API কল ছাড়াই fake বসিয়ে দেওয়া (গুচ্ছ ৫.২ — mocking-এর মূল প্রক্রিয়া)।
- **Setup/teardown:** `yield` ব্যবহার করে connection খোলা-বন্ধ:
```python
def get_storage():
    store = ExpenseStorage(settings.DB_PATH)
    try:
        yield store
    finally:
        store.close()          # request শেষে connection বন্ধ
```
- **Resource sharing:** per-request DB connection reuse।

**সতর্কতা:** `Depends` function-এ heavy work (নতুন DB connection প্রতি request-এ) হলে performance সমস্যা — pool/প্রতি-request scope ভাবুন (সপ্তাহ ৮-এ Redis/PostgreSQL-এর সাথে)।

**কেন:** সপ্তাহ ৮-এর FastAPI + PostgreSQL + JWT (auth dependency); সপ্তাহ ১৪-এর MCP server resource dependency; সপ্তাহ ১৬-এর enterprise platform-এ shared gateway; InterviewDuniya Stage 1 "Dependency injection" বুলেট।

**যাচাই:** `Depends` দিয়ে `llm` inject করুন; `app.dependency_overrides` দিয়ে `FakeLLMClient` বসান — test-এ network ছাড়াই চলে কি না দেখুন। `yield` DI-তে `store.close()` request শেষে চলে কি না verify করুন (log)।

**সোর্স:** [ID Stage 1 — "FastAPI": Dependency injection] + [IND — testing via dependency_overrides]

---

### ২.২ Background Tasks

**কী শিখবেন:** দীর্ঘ কাজ request-এর ভেতরে না করে পেছনে চালানোর প্রথম ধাপ:
```python
from fastapi import BackgroundTasks

@app.post("/chat")
def chat(req: ChatRequest, background: BackgroundTasks):
    reply = run_agent(req)                      # fast path
    background.add_task(log_conversation, req, reply)   # response পাঠানোর পরে চলে
    return ChatResponse(...)
```
**সতর্কতা:** FastAPI-র `BackgroundTasks` **আসলে same process-এ, response পাঠানোর পর** চলে — সার্ভার crash হলে কাজ হারায়, multi-worker-এ একই কাজ দুইবার চলতে পারে। **দীর্ঘ/গুরুত্বপূর্ণ কাজের জন্য নয়** — সেখানে সপ্তাহ ৮-এর message queue (Celery/RQ) লাগবে। এখানে শুধু "fire-and-forget" ছোট কাজের জন্য (log, analytic event)।

**কেন:** সপ্তাহ ৮-এর "Long jobs run in the background so users are not kept waiting" — Celery/RQ; সপ্তাহ ১৫-এর durable execution (Temporal); সপ্তাহ ১৭-এর "events, queues, schedules" (ID Stage 1 Q39)। আজ BackgroundTasks চেনা না থাকলে সপ্তাহ ৮-এর queue কেন দরকার — সেটা বোঝা যাবে না।

**যাচাই:** background task-এ একটা slow job (`time.sleep(3)` + print) দিন — response কি সাথে সাথে আসে (task পরে চলুক)? task fail করলে response-এ error আসে কি না (আসে না — log-এ ধরা পড়ে)?

**সোর্স:** [ID Stage 1 — "FastAPI": background tasks] + [ID Stage 1 — "Queues and background workers" (precursor)]

---

## গুচ্ছ ৩ — Async Python (LLM কলের জন্য বাধ্যতামূলক)

### ৩.১ async / await — মৌলিক ধারণা

**কী শিখবেন:** `async def` function = **coroutine** — call করলে সাথে সাথে চলে না; `await` দিলে চলে। **কেন LLM-এ অপরিহার্য:** LLM API call ২–১০ সেকেন্ড; sync (`def`) হলে প্রতি request-এ একটা worker thread আটকে থাকে — ১০ জন user মানে ১০ thread; ১০০ জন মানে server বসে যায়।
```python
# sync — thread আটকে থাকে
def call_llm_sync(prompt): return requests.post(...)

# async — CPU ছেড়ে দেয় অন্য কাজের জন্য
async def call_llm_async(prompt):
    async with httpx.AsyncClient() as c:
        r = await c.post(url, json=...)
        return r.json()
```
FastAPI **sync `def` endpoint-কে threadpool-এ চালায়** (Python 3.10+); **`async def` endpoint اصلی event loop-এ চলে** — তাই `async def`-এর ভেতরে blocking `requests`/`time.sleep` **কখনো নয়** (পুরো event loop আটকে যায়)। LLM কলের জন্য: `httpx.AsyncClient`, `openai` SDK-র `acreate`/`ainvoke` (async variant)।

**কেন:** সপ্তাহ ৭-এর streaming (SSE) async generator-এর ওপর; সপ্তাহ ৮-এর PostgreSQL async (psycopg async); সপ্তাহ ১২-এর LangGraph `astream`; সপ্তাহ ১৬-এর deployment scaling (ইনফারেন্স performance)। InterviewDuniya Stage 1 "Async Python" — Stage 7 exit checklistের "Concurrent I/O"।

**যাচাই:** একটা `async def` endpoint-এ `await asyncio.sleep(2)` দিয়ে দুটো request concurrently পাঠান — total সময় ~2s (4s নয়) — এটাই event loop-এর লাভ। একই thing sync `def` + `time.sleep(2)` দিয়ে করুন — total ~4s (threadpool)।

**সোর্স:** [ID Stage 1 — "Async Python": async and await] + [120D Day 44]

---

### ৩.২ asyncio.gather — Parallel LLM কল

**কী শিখবেন:** একাধিক awaited call **একসাথে** (serial নয়):
```python
import asyncio

async def parallel_call(prompts: list[str]) -> list[str]:
    tasks = [call_llm_async(p) for p in prompts]
    return await asyncio.gather(*tasks)          # সব শেষ হওয়ার পর list
```
**উদাহরণ:** invoice-এ ৩টা ভিন্ন মডেলে তুলনা — serial-এ ৩×latency, `gather`-এ প্রায় max latency (সমসাময়িক)। **সতর্কতা:** `gather` default-এ একটা fail করলে পুরোটা fail করে; `return_exceptions=True` দিলে partial result + exceptions list আসে। Rate limit সাবধান — একসাথে ১০০টা call করলে provider `429` দেবে (সপ্তাহ ৩-এর retry/backoff)। **Concurrency সীমা:** `asyncio.Semaphore(10)` দিয়ে একসাথে সর্বোচ্চ ১০টা।
```python
sem = asyncio.Semaphore(10)
async def limited(p):
    async with sem:
        return await call_llm_async(p)
```

**কেন:** সপ্তাহ ৬-এর parallel tool call (মডেল এক response-এ দুটো tool ডাকতে পারে) — এখানে আপনার কোডে **asynchronously parallel** execution; সপ্তাহ ১০-এর query rewriting (multi-query parallel); সপ্তাহ ১১-এর multi-agent parallel; সপ্তাহ ১৪-এর A2A parallel tasks; সপ্তাহ ১৬-এর scaling। InterviewDuniya Stage 1: *"Running calls in parallel with asyncio.gather"*।

**যাচাই:** ৩টা "slow" mock LLM call (sleep 1s each) — serial: ~3s; `gather`: ~1s। `return_exceptions=True` দিয়ে একটা fail করান — partial result পাবেন কি না দেখুন। `Semaphore` দিয়ে concurrency সীমিত করুন — কতগুলো একসাথে চলছে log করুন।

**সোর্স:** [ID Stage 1 — "Async Python": Running calls in parallel with asyncio.gather] + [ID Stage 14 — "Cost/latency levers" (precursor)]

---

### ৩.৩ Timeout ও Cancellation

**কী শিখবেন:** async call-এ **timeout**:
```python
import asyncio

try:
    result = await asyncio.wait_for(call_llm_async(prompt), timeout=30)
except asyncio.TimeoutError:
    raise HTTPException(status_code=504, detail="LLM timeout")
```
**Cancellation:** `wait_for` timeout হলে **coroutine-টি cancel** হয় (`asyncio.CancelledError` ভেতরে raise); cleanup (`finally` block) চলে। HTTP-তে আরও একটা জিনিস: **client connection কেটে দিলে** (user tab বন্ধ করল) — FastAPI/server request cancel করতে পারে (`asyncio.CancelledError`) — আপনি `try/finally`-তে cleanup লিখুন (DB connection বন্ধ, temp ফাইল মুছা)। **`httpx` timeout:** `httpx.AsyncClient(timeout=httpx.Timeout(30.0, connect=5.0))` — connect আর read আলাদা। **সতর্কতা:** sync code-এ timeout (সপ্তাহ ৬-এর `ThreadPoolExecutor` + `result(timeout=...)`) — সেটা "abandon" (thread চলতেই থাকে); async-এ real cancel হয়।

**কেন:** সপ্তাহ ৬-এর per-step timeout loop-এ; এখানে HTTP-তে; সপ্তাহ ১৪-এর MCP server long-running tasks; সপ্তাহ ১৫-এর durable execution (retry/cancel); সপ্তাহ ১৭-এর "Slow and flaky, simplified" (ID Stage 10 Q47); সপ্তাহ ১৯-এর SLO (p95 latency)। InterviewDuniya Stage 1: *"Timeouts and cancellation"*।

**যাচাই:** mock slow LLM (sleep 10s) + timeout=2s — 2s-এ `TimeoutError` → `504` আসে কি না দেখুন। `finally` block চলে কি না দেখুন (log)। `httpx`-এ connect timeout আর read timeout আলাদা সেট করুন।

**সোর্স:** [ID Stage 1 — "Async Python": Timeouts and cancellation] + [ID Stage 10 — "Slow and flaky" (precursor)]

---

## গুচ্ছ ৪ — SSE Streaming (FastAPI-তে LLM-এর respuesta ধাপে ধাপে)

### ৪.১ Server-Sent Events — মৌলিক ধারণা

**কী শিখবেন:** SSE = HTTP connection ধরে রেখে **server → client** দিকে text event পাঠানোর std mechanism (`Content-Type: text/event-stream`)। ফরম্যাট:
```
data: token1\n\n
data: token2\n\n
data: [DONE]\n\n
```
প্রতিটা event `data:` লাইনে, দুই newline (`\n\n`) দিয়ে আলাদা। ব্রাউজারের `EventSource` API বা `fetch`-এর ReadableStream দিয়ে পড়া যায়। **কেন SSE, WebSocket নয়:** SSE এক-দিক (server→client) — LLM streaming-এর জন্য যথেষ্ট; HTTP-র ওপরই চলে; দামা/proxy সহজ। WebSocket дву-দিক (চ্যাট bidirectional দরকার হলে — সপ্তাহ ১৪-এর AG-UI সিদ্ধান্তে এটা তুলনা আসবে)।

**কেন:** সপ্তাহ ৩-এ SDK-level streaming দেখেছেন; এখানে HTTP API থেকে ক্লায়েন্টে streaming; সপ্তাহ ১৪-এর "UX, streaming, the API" (ID Stage 1 Q38); সপ্তাহ ১৪-এর AG-UI/Vercel AI SDK — সব SSE/streaming-এর ওপর।

**যাচাই:** `curl -N http://127.0.0.1:8000/stream` (বা Postman/browser) — event-গুলো ধাপে ধাপে আসে কি না দেখুন (একবারে নয়)। DevTools Network-এ `Content-Type: text/event-stream` আর event timing দেখুন।

**সোর্স:** [ID Stage 1 — "FastAPI": Streaming responses with Server-Sent Events] + [ID Stage 1 Q38 — "UX, streaming, the API" (precursor)]

---

### ৪.২ StreamingResponse + Async Generator

**কী শিখবেন:** FastAPI-তে SSE endpoint:
```python
from fastapi.responses import StreamingResponse

async def event_stream(message: str):
    yield f"data: {json.dumps({'type': 'start'})}\n\n"
    try:
        async for chunk in llm_stream_async(message):        # LLM token-by-token
            yield f"data: {json.dumps({'delta': chunk})}\n\n"
        yield f"data: {json.dumps({'type': 'done'})}\n\n"
    except asyncio.CancelledError:
        # client কেটে দিয়েছে — cleanup
        yield f"data: {json.dumps({'type': 'cancelled'})}\n\n"   # (ঐচ্ছিক)
        raise

@app.post("/chat/stream")
async def chat_stream(req: ChatRequest):
    return StreamingResponse(
        event_stream(req.message),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
```
**গুরুত্বপূর্ণ:**
- **Async generator** (`async def` + `yield`) — `StreamingResponse`-এ দেয়।
- `X-Accel-Buffering: no` — nginx-এর মতো reverse proxy বাফার বন্ধ করে (production-এ দরকার — সপ্তাহ ১৬-এর deployment)।
- client কেটে দিলে `asyncio.CancelledError` — `try/finally`-তে cleanup (DB connection, LLM stream close)।
- SSE-তে JSON encode করা `data:` লাইনে — newline escape (`json.dumps` করলে `\n` escape হয় — নিরাপদ)।

**কেন:** সপ্তাহ ৬-এর agent loop-কে streaming-এ চালানো: first token দ্রুত, তারপর tool call step-এর event (`{"type": "tool_call", "name": "get_time"}`), তারপর final answer — মডেলের প্রতিটা step ক্লায়েন্টে দেখানো (সপ্তাহ ১৪-এর AG-UI-র ভিত্তি)। সপ্তাহ ১৭-এর "UX, streaming" eval। InterviewDuniya Stage 1 exit checklist: *"A streaming endpoint using Server-Sent Events"*।

**যাচাই:** `curl -N -X POST /chat/stream -d '{"message": "..."}' -H 'Content-Type: application/json'` — token ধাপে ধাপে আসে? client abort করলে (`Ctrl+C`) server-এ `CancelledError` handler চলে কি না log-এ দেখুন? bộfার না হলে event instantaneous আসে কি না।

**সোর্স:** [ID Stage 1 — "FastAPI": Streaming responses with Server-Sent Events] + [120D Day 44]

---

### ৪.৩ Streaming + Agent Loop (Tool Events সহ)

**কী শিখবেন:** সপ্তাহ ৬-এর `run_agent()` কে streaming generator-এ রূপান্তর — প্রতিটা step-এর event ক্লায়েন্টে পাঠানো:
```python
async def agent_event_stream(task: str):
    yield sse({"type": "start", "task": task})
    messages = [{"role": "system", "content": AGENT_SYSTEM},
                {"role": "user", "content": task}]
    for step in range(MAX_STEPS):
        # LLM call streaming
        async for delta in call_llm_stream(messages):
            yield sse({"type": "text", "delta": delta})
        # tool call হলে
        for tc in pending_tool_calls:
            yield sse({"type": "tool_call", "name": tc.name, "args": tc.args})
            result = await run_tool(tc)
            yield sse({"type": "tool_result", "name": tc.name,
                       "summary": truncate(result)})
        if done:
            yield sse({"type": "done", "reply": final_text})
            break
```
**UX-এর মূল কথা:** ব্যবহারকারী দেখে "agent কী করছে" — text আসছে, tool ডাকছে, ফল পাচ্ছে — trust বাড়ে; সপ্তাহ ১৪-এর AG-UI/approval button-এর ভিত্তি (stream-এ `{"type": "approval_request", "id": ...}` পাঠানো, ক্লায়েন্ট POST করে `approve` — সপ্তাহ ১৫-এর HITL-এর প্রস্তুতি)।

**কেন:** সপ্তাহ ১৪-এর "Web page that streams answers and shows tool calls with an approval button"; সপ্তাহ ১৫-এর HITL; সপ্তাহ ১৭-এর streaming eval (কত দ্রুত first token)। সপ্তাহ ৬-এর loop-এ event যোগ না করলে UI ক্লায়েন্টে "agent কী করছে" দেখানো যাবে না।

**যাচাই:** stream-এ `tool_call` ও `tool_result` events আসে? final `done`-এ সম্পূর্ণ reply? UI/CLI ক্লায়েন্ট বানান (ঐচ্ছিক — `curl -N` + jq দিয়েই দেখানো যায়)।

**সোর্স:** [ID Stage 1 — "Streaming responses with SSE"] + [ID Stage 7 — "Agent user interfaces: Showing tool progress" (precursor)] + [ID Stage 1 Q38]

---

## গুচ্ছ ৫ — Testing (mocked LLM, TestClient, coverage)

### ৫.১ Testing Pyramid (Unit / Integration / E2E)

**কী শিখবেন:** তিন স্তরের test, প্রতিটার ভূমিকা:
- **Unit test:** একটা function/class আলাদা করে — দ্রুত (ms), নির্ভরযোগ্য, কোনো network/DB নয়। উদাহরণ: `extract_invoice`-এর Pydantic validation, `trim_history`।
- **Integration test:** چند component একসাথে — endpoint + DB (TestClient + temp DB), অথবা agent loop + mocked LLM। মাঝারি গতি।
- **E2E test:** পুরো system বাস্তবের মতো — असল LLM API (খরচ হয়, ধীর, flaky — CI-তে কম চালান, রাতে/scheduled)। 
**নিয়ম (testing pyramid):** অনেক unit, কিছু integration, খুব কম E2E। উল্টোটা (many E2E) ধীর + ভঙ্গুর + দামি।

**কেন:** সপ্তাহ ১৭-এর eval (golden set + LLM-as-judge) — এটা E2E-র পরিণত রূপ; সপ্তাহ ১৮-এর security test (red-team, sandbox); সপ্তাহ ৬-এর mock LLM দিয়ে loop test — এটা integration। InterviewDuniya Stage 1 "Testing" + [IND testing pyramid]।

**যাচাই:** আপনার Week 6 প্রজেক্টের test-গুলো ভাগ করুন — কতগুলো unit (no DB/network), কতগুলো integration (TestClient+mock)। نسبت pyramid মেনে চলে?

**সোর্স:** [ID Stage 1 — "Testing"] + [IND — testing pyramid]

---

### ৫.২ Mocking External APIs (LLM) — Network ছাড়াই Test

**কী শিখবেন:** **আসল LLM কল test-এ কখনো নয়** — ধীর, দামি, nondeterministic, rate-limit-এ ভাঙে। Mock করার দুটো উপায়:
1. **`dependency_overrides`** (গুচ্ছ ২.১-এ শেখা DI):
```python
from fastapi.testclient import TestClient

class FakeLLMClient:
    def __init__(self, scripted): self.scripted = list(scripted)
    def call(self, messages, **kwargs):
        return self.scripted.pop(0)

def test_chat_success():
    app.dependency_overrides[get_llm_client] = lambda: FakeLLMClient([
        '{"tool_calls": [{"id": "c1", "function": {"name": "get_time", "arguments": "{\\"timezone\\":\\"Asia/Dhaka\\"}"}}]}',
        '{"content": "এখন ঢাকায় 2:23 PM"}',
    ])
    client = TestClient(app)
    r = client.post("/chat", json={"message": "ঢাকার সময় বলো"})
    assert r.status_code == 200
    assert "2:23 PM" in r.json()["reply"]
    app.dependency_overrides.clear()
```
2. **`unittest.mock.patch` / `pytest-mock`:** সরাসরি function/module patch — DI না থাকলে বা SDK-level-এ।
```python
from unittest.mock import patch

def test_extract_invalid_then_valid():
    with patch("app.extractor.call_llm", side_effect=["bad json", '{"vendor":"X",...}']):
        result = extractor.extract("receipt text")
    assert result.vendor == "X"
```
**সতর্কতা:** fake-এ `side_effect` দিয়ে **ভুল → সঠিক** script করুন — retry/repair loop-এর test (সপ্তাহ ৫-এর প্যাটার্ন)। `app.dependency_overrides.clear()` `finally`-তে বা fixture teardown-এ — নইলে পরের test-এ leak করে।

**কেন:** InterviewDuniya Stage 1 exit checklist: *"pytest suite that mocks external calls"*; সপ্তাহ ১৭-এর eval — actual LLM-এ চালানো (তখন আর mock নয়, কিন্তু তার আগে mock দিয়ে সব logic যাচাই); সপ্তাহ ৭-এর CI-তে (সপ্তাহ ১৬-এর GitHub Actions) mock test চলে, আসল LLM নয় (খরচ/ফ্লেকি)। mock-এ ভালো না হলে সপ্তাহ ১৭-এর eval suite ধীর/দামি/ভঙ্গুর হবে।

**যাচাই:** endpoint-এর success path, validation error (422), LLM 502, retry-then-success — চারটার test mock দিয়ে লিখুন; network ছাড়াই pass। `dependency_overrides` clear না করলে পরের test fail করে কি না — ইচ্ছাকৃতভাবে দেখুন।

**সোর্স:** [ID Stage 1 — "Testing": Mocking external APIs so tests never call a real LLM] + [ID Stage 1 exit checklist]

---

### ৫.৩ pytest Fixtures (Deep) ও TestClient

**কী শিখবেন:** সপ্তাহ ২-এ fixture basics (temp DB) করেছেন; এখানে **TestClient + fixture composition**:
```python
import pytest
from fastapi.testclient import TestClient

@pytest.fixture
def fake_llm():
    return FakeLLMClient([...default script...])

@pytest.fixture
def client(fake_llm, tmp_path):
    app.dependency_overrides[get_llm_client] = lambda: fake_llm
    app.dependency_overrides[get_storage] = lambda: ExpenseStorage(tmp_path / "test.db")
    try:
        yield TestClient(app)
    finally:
        app.dependency_overrides.clear()

def test_health(client):
    r = client.get("/health")
    assert r.status_code == 200
```
- **Fixture scope:** `function` (default — প্রতি test-এ নতুন), `module`, `session` (একবার) — দ্রুত vs isolate-এর trade-off।
- **Fixture-এর ওপর fixture:** `client` depends on `fake_llm` ও `tmp_path` — composition।
- **`yield` fixture:** setup → yield → teardown (`finally`) — DI-র মতো প্যাটার্ন।
- **`TestClient`:** httpx-ভিত্তিক, ASGI app সরাসরি in-process चलाय — network/port দরকার নেই।

**কেন:** সপ্তাহ ৭-এর প্রতিটা endpoint test `client` fixture দিয়ে; সপ্তাহ ১৭-এর eval suite fixture-heavy (golden set load, DB seed); সপ্তাহ ১৮-এর security test (mock malicious doc)। InterviewDuniya Stage 1: *"pytest and fixtures"*।

**যাচাই:** `client` fixture থেকে `get`/`post` করুন; `tmp_path`-এর DB test শেষে মুছে যায় (mutation leak নেই) — যাচাই করুন। `scope="module"` fixture-এ DB একবার বানিয়ে সব test চালিয়ে দেখুন (দ্রুততর)।

**সোর্স:** [ID Stage 1 — "Testing": pytest and fixtures] + [120D Day 7 pytest practice (পুনঃপ্রয়োগ)]

---

### ৫.৪ Coverage (কতটা কোড test-এ ঢেকে আছে)

**কী শিখবেন:** `pytest --cov=app --cov-report=term-missing` (install: `pytest-cov`) — প্রতিটা ফাইল/লাইনের কতটা test-এ ঢেকে, কোন লাইন uncovered। **টার্গেট:** ID Stage 1 exit checklist — *"pytest suite ... with 80% coverage"*। **সতর্কতা:** coverage **संख्या** নয় — ৮০% মানে কোডের ৮০% লাইন চলে, মানে bugs নেই না। critical path (loop guards, validation, error handling)-এ ১০০% চেষ্টা করুন, boilerplate-এ নয়। `# pragma: no cover` দিয়ে exempt করা যায় (সাবধান — misuse হলে coverage মিথ্যা)। **আরও দামি:** mutation testing (mutmut) — কোড বদলে দেখে test ধরে কি না (optional, পরে)।

**কেন:** সপ্তাহ ১৭-এর eval-এ "regression-catching"; সপ্তাহ ১৬-এর CI/CD (GitHub Actions) — coverage threshold; InterviewDuniya Stage 1 exit checklist: *"80% coverage"*। Coverage না মাপলে "test আছে" আর "test কাজ করে" — দুটো আলাদা করা যায় না।

**যাচাই:** `pytest --cov=app --cov-report=html` চালিয়ে `htmlcov/index.html` দেখুন — uncovered লাইন চিহ্নিত; error path (500/502 branch) uncovered থাকলে test যোগ করুন। ৭০% হলে "80% target" — কোন ফাইল বাদ পড়েছে দেখুন।

**সোর্স:** [ID Stage 1 — "Testing": Measuring test coverage] + [ID Stage 1 exit checklist]

---

## সপ্তাহ ৭-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **Agent API** — সপ্তাহ ৬-এর multi-tool agent-কে FastAPI-তে expose: `/health`, `/chat` (JSON), `/chat/stream` (SSE), Pydantic request/response, DI (LLM client + storage), async parallel, timeout, background logging, mocked-LLM test suite (≥80% coverage)।

**কাঠামো:**
```
agent-learning-journey/week07-agent-api/
├── app/
│   ├── main.py               # FastAPI app; routes; DI; startup
│   ├── schemas.py            # ChatRequest, ChatResponse, StreamEvent (Pydantic)
│   ├── deps.py               # get_llm_client, get_storage, get_agent
│   ├── agent/
│   │   ├── loop.py           # W6 থেকে — async version (run_agent_async, run_agent_stream)
│   │   ├── tools.py          # W6 থেকে
│   │   ├── registry.py       # W6 থেকে
│   │   └── arg_models.py     # W6 থেকে
│   ├── llm_client.py         # async LLM client (httpx.AsyncClient), retry (W3), cost log (W3)
│   └── storage.py            # W5 থেকে — conversations store (SQLite)
├── tests/
│   ├── conftest.py           # fixtures: fake_llm, client, fake_storage
│   ├── test_health.py
│   ├── test_chat.py          # success, validation 422, LLM 502, max_steps 422
│   ├── test_stream.py        # SSE events: start/text/tool_call/tool_result/done
│   ├── test_agent_loop.py    # W6 loop tests (async মাইগ্রেটেড)
│   └── test_deps.py          # dependency_overrides cleanup
├── experiments/
│   ├── concurrency_bench.py  # sync def vs async def + asyncio.gather
│   └── streaming_demo.py     # curl-like client যে SSE পড়ে (httpx stream)
├── README.md                 # architecture diagram (Mermaid), /docs screenshot, curl examples
├── demo.md
├── bugs.md
├── metrics.md
├── requirements.txt
├── .env.example
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **সপ্তাহ ৬-এর loop → HTTP:** CLI agent থেকে API-তে — সপ্তাহ ৮ (auth+DB+queue), সপ্তাহ ১৪ (MCP+UI), সপ্তাহ ১৬ (Docker+deploy) — সব এই API-র ওপর।
2. **InterviewDuniya Stage 1 exit checklist-এর তিনটা সরাসরি টিক:**
   - *"FastAPI service with Pydantic models and working auto-generated docs"* ✓
   - *"A streaming endpoint using Server-Sent Events"* ✓
   - *"pytest suite that mocks external calls, with 80% coverage"* ✓
   *(৪র্থ: *"Endpoints protected with JWT"* — সপ্তাহ ৮-এ; ৫ম: docker compose — সপ্তাহ ৮/১৬; ৬ষ্ঠ: background worker through queue — সপ্তাহ ৮।)*
3. **Demo সহজ:** `curl /docs` দেখানো, `/chat/stream`-এ token আসছে ধাপে ধাপে, `/chat` JSON, `pytest --cov` আউটপুট — ৩ মিনিটে।

**বোনাস (ঐচ্ছিক):**
- `concurrency_bench.py` — sync vs async def latency (উপরের ৩.১ যাচাই)
- `streaming_demo.py` — ছোট CLI ক্লায়েন্ট SSE পড়ে print করে (সপ্তাহ ১৪-এর "UI দেখানো"-র precursor)
- coverage threshold `pytest --cov=app --cov-fail-under=80`

---

## ৫টা রিচুয়াল — সপ্তাহ ৭-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week07-agent-api/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 7: FastAPI agent API (Pydantic schemas, DI, SSE streaming, async parallel, mocked-LLM tests ≥80% cov)"।
- `week01`–`week06` অক্ষত।
- README-এ **Mermaid diagram**: `client → /chat/stream → FastAPI → agent loop → LLM (async) / tools → SSE events → client`। `/docs`-এর screenshot যোগ করুন।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই async/streaming-এর বাস্তব ফাঁদ):**
1. **`async def` endpoint-এ blocking `requests`/`time.sleep`:** `call_llm_async`-এর বদলে sync `requests.post` (বা `time.sleep(3)`) বসান — দুটো concurrent request-এর মোট latency ~2× হয় (event loop আটকে থাকে) — `concurrency_bench.py`-তে ধরা পড়বে।
2. **`dependency_overrides.clear()` ফাঁদ:** `client` fixture-এর `finally` থেকে clear সরিয়ে দিন — দেখুন পরের test ফেক LLM-এর sebelumnya estado পায় / unexpected fail করে।

`bugs.md`:
```
## Bug 9 — [তারিখ]
কী ভেঙেছিল: async endpoint-এ sync requests.post — event loop ব্লক
কীভাবে ধরলাম: concurrency_bench — ২ concurrent request-এ total ~4s (expected ~2s); uvicorn log-এ "blocked"
কীভাবে ঠিক করলাম: httpx.AsyncClient (async) ব্যবহার; sync def হলে threadpool-এ চলে, কিন্তু async def-এ blocking নিষিদ্ধ
শিক্ষা: async def-এর ভেতরে কখনো blocking call নয় — threadpool-এ sync def, বা truly async client

## Bug 10 — [তারিখ]
কী ভেঙেছিল: client fixture-এ dependency_overrides.clear() missing
কীভাবে ধরলাম: test_a pass করার পর test_b mock LLM-এর পুরোনো script পাচ্ছিল; TestClient(app) সব test-এ একই
কীভাবে ঠিক করলাম: fixture finally-তে app.dependency_overrides.clear()
শিক্ষা: global state (app) mutate করলে test-এ teardown বাধ্যতামূলক
```

**বাইসাপ্তাহিক:** একটা open-source FastAPI/SSE রিপোতে (fastapi, sse-starlette, httpx, openai-python streaming) issue/PR পড়ুন — streaming/timeout/dependency সংক্রান্ত হলে ভালো।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (এখন আংশিক)
**সপ্তাহ ৮ থেকে official** — কিন্তু সপ্তাহ ৩ থেকে cost logging চলছে। এই সপ্তাহে:
- `/chat` endpoint-এ ১০টা request (httpx দিয়ে loop) → `metrics.md`-এ: গড়/প৯৫ latency, status distribution, cost, max_steps hit।
- ১০০টা (একটা script দিয়ে concurrent, Semaphore(10)) → rate limit hit? timeout? 502? — baseline লিখুন।
- `/chat/stream`-এর first-token latency আর total latency আলাদা মাপুন (SSE streaming-এর মূল लाभ — "time to first token")।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**ষষ্ঠ cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "FastAPI best practices (DI ব্যবহার, response_model, status codes), async correctness (কোনো blocking call নেই?), SSE cleanup (CancelledError), test isolation (override clear), coverage gaps — এই ৬-এ আমার `app/` কোড review করো; প্রতিটা comment-এ line number; শুধু praise নয়" — তারপর যাচাই করুন।
- (খ) Reddit/GitHub-এ একটা PR/issue-এ comment (FastAPI/SSE/async নিয়ে)।
- (গ) partner-এর সাথে swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note
`demo.md` (৩–৫ লাইন):
```
# Week 7 — Agent API (FastAPI + SSE + Tests)
কী করে: W6-এর multi-tool agent HTTP-তে — /chat (JSON), /chat/stream (SSE: start/text/tool_call/tool_result/done), /health; Pydantic validation; DI; async parallel; timeout
কীভাবে চালাবে: uvicorn app.main:app --reload ; open http://127.0.0.1:8000/docs ; curl -N -X POST /chat/stream ... ; pytest --cov=app --cov-fail-under=80
কী ভাঙা: auth নেই (সপ্তাহ ৮); BackgroundTasks শুধু fire-and-forget (queue নয়); streaming-এ mid-stream error-এ partial reply
পরের ধাপ: Week 8-এ auth (JWT), PostgreSQL+Redis, Celery worker, docker compose (Stage 1 exit-এর বাকি টিক)
```
স্ক্রিন রেকর্ডিং **এই সপ্তাহ থেকে শুরু** — ২ মিনিট (সপ্তাহ ১০ থেকে প্রতিটা সপ্তাহে; এই সপ্তাহে ঐচ্ছিক, বাধ্যতামূলক নয়)।

---

## সপ্তাহ ৭-এর exit gate

সপ্তাহ ৮-এ (auth + DB + queue + Docker) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. `def` endpoint আর `async def` endpoint — FastAPI-তে কীভাবে চলে? `async def`-এ blocking `requests` লিখলে কী হয়?
2. Path param আর query param-এর পার্থক্য — কখন কোনটা?
3. `response_model` দিলে FastAPI-তে কী তিনটা লাভ? না দিলে কী ঝুঁকি?
4. `Depends` DI কেন — global variable-এর চেয়ে কী লাভ? `dependency_overrides` কী কাজে?
5. `yield` DI-তে কী হয় (`try/finally`-র সাথে) — DB connection-এর উদাহরণ দিন।
6. `BackgroundTasks` কী সমস্যার সমাধান, আর কী সমস্যার সমাধান **নয়**? (কেন queue লাগে?)
7. SSE-র data ফরম্যাট কী (`data: ...\n\n`)? SSE আর WebSocket-এর পার্থক্য?
8. `StreamingResponse`-এ async generator কেন? `X-Accel-Buffering: no` কেন?
9. Client abort করলে server-এ কী exception আসে — cleanup কোথায় লিখবেন?
10. `asyncio.gather` আর serial await-এর পার্থক্য? `return_exceptions=True` কেন?
11. `asyncio.wait_for` timeout-এ coroutine-কে কী হয়? sync timeout (`ThreadPoolExecutor`) আর async timeout-এর পার্থক্য?
12. Test pyramid-এর তিন স্তর — mock LLM কোথায় ফিট করে? কেন আসল LLM test-এ নয়?
13. `dependency_overrides` clear না করলে কী হয়?
14. Coverage ৮০% — মানে কী, আর কী মানে নয়?
15. `/docs` কোথা থেকে আসে (OpenAPI schema) — এটা কীভাবে সপ্তাহ ১৪-এ tool বানাতে লাগবে?

**১৫-এর মধ্যে ১১টা পারলে** সপ্তাহ ৮-এ যান। কম হলে — বিশেষত **প্রশ্ন ১, ৪, ৮, ১১, ১২** — আবার দেখে নিন, কারণ সপ্তাহ ৮-এর auth DI, PostgreSQL/Redis, Celery queue, Docker compose — সব এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| FastAPI app, route | ID Stage 1 "FastAPI: Routes" | 120D Day 44 (endpoint অংশ) |
| Path/query params | ID Stage 1 "FastAPI" | 120D Day 44 |
| Pydantic request/response models | ID Stage 1 "FastAPI" | 120D Day 44, W4/W5 পুনঃপ্রয়োগ |
| HTTPException, status codes | ID Stage 1 "FastAPI" | ID Stage 0 "How the web works" (পুনঃপ্রয়োগ) |
| OpenAPI / auto docs | ID Stage 1 "FastAPI" | ID Stage 7 "OpenAPI → tools" (precursor) |
| Dependency injection (`Depends`, `yield`) | ID Stage 1 "FastAPI" | IND testing via dependency_overrides |
| Background tasks | ID Stage 1 "FastAPI" | ID Stage 1 "Queues" (precursor), ID Stage 1 Q39 (precursor) |
| async/await | ID Stage 1 "Async Python" | 120D Day 44 |
| asyncio.gather parallel | ID Stage 1 "Async Python" | ID Stage 14 "Cost/latency levers" (precursor) |
| Timeout, cancellation | ID Stage 1 "Async Python" | ID Stage 10 Q47 "Slow and flaky" (precursor), W6 per-step timeout পুনঃপ্রয়োগ |
| SSE (event format, StreamingResponse) | ID Stage 1 "FastAPI" | ID Stage 1 Q38 "UX, streaming, the API" (precursor) |
| Streaming + tool events | ID Stage 1 "SSE" | ID Stage 7 "Agent UIs" (precursor), ID Stage 1 Q38 |
| Testing pyramid | ID Stage 1 "Testing" | IND |
| Mocking external/LLM APIs | ID Stage 1 "Testing" | ID Stage 1 exit checklist |
| pytest fixtures (deep) + TestClient | ID Stage 1 "Testing" | 120D Day 7 (পুনঃপ্রয়োগ), IND TestClient |
| Coverage (pytest-cov, 80% target) | ID Stage 1 "Testing" | ID Stage 1 exit checklist |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) Pydantic request/response + `response_model` + DI (`Depends` + `dependency_overrides`), (২) `async def` endpoint + `asyncio.gather` + timeout/cancellation — এবং **blocking call নিষিদ্ধ**, (৩) SSE streaming (`StreamingResponse` + async generator + `CancelledError` cleanup)। বাকি সব (background tasks deep, OpenAPI nuances, coverage tuning) সপ্তাহ ৮–১৭-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ৮-এর auth+DB+queue+Docker compose, সপ্তাহ ১৪-এর MCP+UI, সপ্তাহ ১৬-এর deployment-এর ভিত্তি। আর **exit gate-এর ১, ৪, ৮, ১১ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ৮-এ যাবেন না।
