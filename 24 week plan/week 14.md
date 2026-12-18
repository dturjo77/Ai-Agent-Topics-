# সপ্তাহ ১৪ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ৬–১৩-এর হাতে-লেখা agent loop, state, checkpointer, security layer — সব **LangGraph-এ migrate** করা (primary framework), নিজের Notes API-কে **MCP server** বানিয়ে agent-দের স্ট্যান্ডার্ড tool-জগতে যুক্ত করা, **MCP security hardening** (allowlist, path restriction, write approval, audit log), আর A2A + Agent UI-র concept + ছোট demo — অর্থাৎ InterviewDuniya Stage 6 + Stage 7 সম্পূর্ণ।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 6]** = InterviewDuniya "Agent frameworks", **[ID Stage 7]** = "Protocols and agent UIs", **[120D Day 31-37]** = LangGraph (mental model/state/HITL/migration), **[120D Day 23, 38-41]** = MCP, **[120D W14]** = "MCP hardening + multi-agent deeper", **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস।

> **সপ্তাহ ১৩-এর সাথে সংযোগ:** W13-এ `AgentState` (Pydantic), `Checkpointer` (atomic save/load), `forget_everything`, memory stores (KV/vector/graph), supervisor/handoff/planner-executor (W11) — সব আছে। W14-এ:
> - `AgentState` → LangGraph `TypedDict state`
> - `Checkpointer` → LangGraph `Checkpointer` (thread_id, resume)
> - `forget` → MCP tool + audit log
> - W11 multi-agent → MCP-এ জোড়া (permission boundary)
> - W6 loop → LangGraph `StateGraph`
>
> **সপ্তাহ ১৫-এর (HITL + durable execution) জন্য প্রস্তুতি:** LangGraph `interrupt` = W15-এর HITL-এর সরাসরি ভিত্তি; LangGraph checkpointer = W15-এর durable execution-এর ভিত্তি।
>
> **সতর্কতা — সবচেয়ে ভারী সপ্তাহ:** দুই পুরো Stage (6 + 7) = ~৪৫ ঘণ্টার টপিক এক সপ্তাহে। সব করতে না পারলে priority: (১) LangGraph (W15-এ এর ওপর দাঁড়ানো), (২) MCP server + MCP hardening (120D W14-এর মূল), (৩) A2A concept + ছোট card demo। **অন্য frameworks (OpenAI Agents SDK/Claude Agent SDK/Google ADK/CrewAI...) শুধু awareness** — hello-world নেই, নেই। **Agent UI** — ছোট CLI/web page (React/Next.js নয় — filaza না)।

---

## গুচ্ছ ১ — LangGraph Mental Model (StateGraph)

### ১.১ StateGraph — কেন framework, W6 loop-এর কোন সমস্যা সমাধান করে

**কী শিখবেন:** W6-এর `run_agent()` loop (W6-এর কোড) — hাতে-লেখা while-loop, `messages` list, `max_steps`/`max_cost`, `structured log`। **LangGraph** = এই loop-টাকে **graph/node/edge**-এ formalize করে। মূল ধারণা:
- **State** = একটা typed dict (`AgentState` — W13-এর Pydantic model → LangGraph-এ `TypedDict`) — graph-এর সব node পড়ে/লেখে।
- **Node** = একটা function (state → নতুন state) — LLM call, tool call, decision — W6-এর loop-এর প্রতিটা ধাপ।
- **Edge** = node থেকে node-এ যাওয়ার নিয়ম — deterministic (`add_edge`) বা conditional (`add_conditional_edges`)।
- **Compile** = graph-কে executable-এ রূপান্তর (`graph.compile()`); **Invoke/Stream** = চালানো।

**কেন LangGraph (W6-এর হাতের loop-এর চেয়ে):**
- **Conditional routing** — `if tool_calls: ... else: done` — graph-এর edge-এ declarative — debug-এ এক নজরে দেখা যায়।
- **Checkpointer** — প্রতি step-এ state persist (W13-এর `Checkpointer`-এর graph সংস্করণ); resume built-in।
- **Interrupts** — human approval (`interrupt()`) — W12-এর autonomy-র level-2 (approval gate)-এর framework রূপ।
- **Streaming** — token-level, step-level, node-level built-in।
- **Subgraphs** — এক graph আরেক graph-এর node হিসেবে — multi-agent (W11 supervisor) সহজ।

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[list, add_messages]   # reducer: নতুন message যোগ
    step: int
    cost_so_far: float
    done: bool

def call_model(state: AgentState) -> dict:
    resp = llm.invoke(state["messages"])      # W3-এর LLM call
    return {"messages": [resp]}               # reducer যোগ করে

def should_continue(state: AgentState) -> str:
    last = state["messages"][-1]
    if getattr(last, "tool_calls", None):
        return "tools"
    return END

graph = StateGraph(AgentState)
graph.add_node("agent", call_model)
graph.add_node("tools", tool_node)            # W6-এর registry dispatch
graph.set_entry_point("agent")
graph.add_conditional_edges("agent", should_continue,
                             {"tools": "tools", END: END})
graph.add_edge("tools", "agent")              # tool শেষে agent-এ ফিরে
app = graph.compile()
```

**কেন:** InterviewDuniya Stage 6-এ **"LangGraph deep dive"** — প্রথম এবং সবচেয়ে বড় বুলেট; Stage 6 exit checklist-এর *"LangGraph agent with conditional routing, a checkpointer and an approval interrupt"* — সরাসরি এই গুচ্ছ; সপ্তাহ ১৫-এর HITL + durable execution — LangGraph interrupt/checkpointer-এর ওপর; সপ্তাহ ১৬-এর deployment — LangGraph app deployed (as a service)। **আজ W6-এর loop-টা graph-এ migrate না করলে W15–W16 আটকে যাবে।**

**যাচাই:** W6-এর `run_agent()`-কে LangGraph-এ port করুন — একই task, একই ফল; `app.invoke({"messages": [...]})` → estado-তে `messages` শেষে assistant উত্তর। `should_continue` conditional edge কাজ করে (tool call → "tools" node; না থাকলে → END)। `get_graph().draw_mermaid()` — graph visualize করুন।

**সোর্স:** [ID Stage 6 — "LangGraph deep dive: Nodes, edges and state"] + [120D Day 31-37 — "LangGraph mental model"] + [W6 loop পুনঃপ্রয়োগ]

---

### ১.২ Nodes, Edges, State — تفصيل

**কী শিখবেন:** প্রতিটা উপাদান-formal:
- **State:** `TypedDict` — প্রতিটা field; **reducer** (`Annotated[list, add_messages]` — নতুন message list-এ যোগ করে; `operator.add` — list concat); reducer না দিলে node-এর return **পুরো field replace** করে (সাবধান — `messages`-এ reducer না দিলে আগের message হারাবে)।
- **Node function:** `def fn(state: AgentState) -> dict:` — state-এর **subset** return করে (পুরো state নয়; LangGraph merge করে); return-এর key = state-এর field।
- **Edge:** `add_edge("a", "b")` — a → b (fixed); `add_conditional_edges("a", router_fn, {return_value: target})` — router_fn-এর return অনুযায়ী target।
- **Entry point:** `set_entry_point("agent")` (শুরু কোথায়); **END** — graph শেষ।
- **Compile:** `app = graph.compile(checkpointer=...)` — 실행-যোগ্য; `invoke`, `stream`, `ainvoke`, `astream` — sync/async।

```python
# reducer variance — সতর্ক
class S1(TypedDict):
    messages: list     # reducer নেই — প্রতি node-এ replace (হারিয়ে যাবে!)

class S2(TypedDict):
    messages: Annotated[list, add_messages]   # reducer — append (ঠিক)
```
**সতর্কতা:**
- **Reducers:** `messages`-এর জন্য `add_messages` (LangChain message object-গুলো handle করে — ID, role); generic list-এ `operator.add`।
- **Node return:** সবসময় dict; state-এর field-এর subset; নতুন field যোগ = state schema-তে যোগ।
- **Loop-এ node re-visit:** `agent → tools → agent` — এই cycle graph-এ স্বাভাবিক (LangGraph цикল সাপোর্ট করে); `max_steps` guard — `state["step"]` increment করে conditional edge-এ চেক (W6-এর পুনঃপ্রয়োগ)।

**কেন:** Stage 6-এ **"Nodes, edges and state"** — সরাসরি; সপ্তাহ ১৫-এর multi-agent graph (subgraph/node) — এই ধারণার ওপর; সপ্তাহ ১৬-এর deployed agent — graph compiled।

**যাচাই:** `S1` বনাম `S2` — দুটো graph বানিয়ে ৩টা message পাঠান; `S1`-এ শুধু শেষ message আছে কি না দেখুন (বাগ); `S2`-এ সব আছে। `state["step"]` increment দিয়ে `max_steps` guard — edge-এ `if state["step"] >= 10: return END`।

**সোর্স:** [ID Stage 6 — "LangGraph deep dive: Nodes, edges and state"] + [120D Day 31-37]

---

### ১.৩ Conditional Routing

**কী শিখবেন:** `add_conditional_edges` — **router function** state দেখে সিদ্ধান্ত নেয় কোন node-এ যাবে:
```python
def router(state: AgentState) -> str:
    if state["step"] >= state["max_steps"]:
        return "give_up"
    last = state["messages"][-1]
    if getattr(last, "tool_calls", None):
        return "tools"
    return "answer"

graph.add_conditional_edges("agent", router, {
    "tools": "tools",
    "answer": "answer_node",
    "give_up": "give_up_node",
})
```
**Pattern ম্যাপিং (W12 পুনঃপ্রয়োগ):**
- **Routing** (W12) → `add_conditional_edges` — "classification" → target node
- **ReAct loop** (W6) → `agent → tools → agent` cycle, `should_continue` conditional
- **Plan-and-Execute** (W6/W11) → `planner → executor → planner` (conditional: plan done?)
- **Evaluator-optimizer** (W12) → `generator → evaluator → (pass? END : generator)`
- **Supervisor** (W11) → `supervisor → worker → supervisor` (conditional: কোন worker)

**কেন:** Stage 6 exit checklist-এর *"conditional routing"* — সরাসরি; সপ্তাহ ১৫-এর multi-agent supervisor graph — conditional edge দিয়ে "কোন worker ডাকব"; সপ্তাহ ১৬-এর enterprise design — graph routing সিদ্ধান্ত।

**যাচাই:** ৩-route graph (billing/tech/general — W12 routing) — `router(state)` classification করে সঠিক node-এ পাঠায়। `max_steps` exceed → "give_up" node। `get_graph().draw_mermaid()` — conditional edge চিহ্নিত।

**সোর্স:** [ID Stage 6 — "LangGraph deep dive: Conditional routing"] + [W12 routing পুনঃপ্রয়োগ]

---

### ১.৪ Compile, Invoke, Stream (LangGraph-এর run model)

**কী শিখবেন:**
```python
app = graph.compile(checkpointer=checkpointer)   # checkpointer: গুচ্ছ ২.১

# ১) sync invoke — পুরো graph চালিয়ে final state
result = app.invoke({"messages": [{"role": "user", "content": "..."}]},
                    config={"configurable": {"thread_id": "thread-1"}})

# ২) stream — step-by-step / node-by-node
for chunk in app.stream(inputs, config={"configurable": {"thread_id": "t1"}},
                         stream_mode="updates"):
    print(chunk)   # {"agent": {...new state...}}, {"tools": {...}}, ...

# ৩) async variants
async for chunk in app.astream(inputs, stream_mode="messages"):
    # token-level streaming (LLM token আসা মাত্র)
    print(chunk)
```
**`stream_mode`:** `"values"` (প্রতি step-এ পুরো state), `"updates"` (প্রতি node-এর return), `"messages"` (LLM token-level — chat UI-র জন্য), `"debug"` (বিস্তারিত)। **SSE-র সাথে mapping (W7 পুনঃপ্রয়োগ):** `astream(stream_mode="messages")` → SSE `data:` লাইনে — W7-এর `StreamingResponse`-এর সাথে সরাসরি।

**কেন:** Stage 6-এ **"Streaming and subgraphs"** — সরাসরি; সপ্তাহ ১৪-এর Agent UI (গুচ্ছ ৭) — `stream_mode="messages"` দিয়ে token-level streaming; সপ্তাহ ১৫-এর multi-agent — `stream_mode="updates"` দিয়ে কোন worker চলছে দেখানো; সপ্তাহ ১৬-এর deployed agent — stream endpoint।

**যাচাই:** `invoke` → final state; `stream(stream_mode="updates")` → প্রতি node-এর return; `stream(stream_mode="messages")` → token-by-token আসে। `thread_id` config — checkpointer-এর সাথে (গুচ্ছ ২.১)।

**সোর্স:** [ID Stage 6 — "LangGraph deep dive: Streaming and subgraphs"] + [120D Day 31-37] + [W7 SSE পুনঃপ্রয়োগ]

---

## গুচ্ছ ২ — LangGraph Persistence & Control

### ২.১ Checkpointers — thread_id ও Resume

**কী শিখবেন:** W13-এর `Checkpointer` (atomic save/load) → LangGraph-এর built-in checkpointer:
```python
from langgraph.checkpoint.memory import MemorySaver
# বা production: SqliteSaver, PostgresSaver (W8-এর PostgreSQL পুনঃপ্রয়োগ)

checkpointer = MemorySaver()
app = graph.compile(checkpointer=checkpointer)

config = {"configurable": {"thread_id": "user-1:session-abc"}}

# run 1
app.invoke({"messages": [{"role": "user", "content": "আমার নাম রহিম"}]}, config)
# run 2 — একই thread_id → আগের state মনে আছে
app.invoke({"messages": [{"role": "user", "content": "আমার নাম কী?"}]}, config)
```
**মূল ধারণা:**
- **`thread_id`** = conversation/session-এর identifier — একই `thread_id` = একই state-history; নতুন `thread_id` = নতুন session।
- **Checkpoint প্রতি step-এ:** প্রতিটা node execution-এর পরে state snapshot — `MemorySaver` (dev), `SqliteSaver`/`PostgresSaver` (production — W8-এর DB পুনঃপ্রয়োগ)।
- **Resume:** crash হলে একই `thread_id` দিয়ে `invoke(None, config)` — শেষ checkpoint থেকে চালু (W13-এর crash-resume ধারণা, এখন built-in)।
- **State history:** `app.get_state(config)` — 현재 state; `app.get_state_history(config)` — সব checkpoint (time-travel/debugging)।
- **Thread isolation:** user A-র thread_id user B-র থেকে আলাদা — data leak নেই (W10/W13-এর access control পুনঃপ্রয়োগ)।

**কেন:** Stage 6 exit checklist-এর **"checkpointer"** — সরাসরি; Stage 6-এ **"Checkpointers (persistence)"** বুলেট; সপ্তাহ ১৫-এর durable execution (LangGraph persistence — ID Stage 8-এ "LangGraph persistence" সরাসরি); সপ্তাহ ১৭-এর eval "resume" (crash → resume); সপ্তাহ ১৬-এর deployed app-এ persistence।

**যাচাই:** একই `thread_id`-তে দুটো `invoke` — দ্বিতীয়টায় প্রথমটার কথা মনে আছে? নতুন `thread_id` — আগের কথা নেই? `MemorySaver` → প্রসেস বন্ধ → `SqliteSaver` দিয়ে reload — state আছে? `get_state_history` — সব checkpoint দেখা যায়?

**সোর্স:** [ID Stage 6 — "LangGraph deep dive: Checkpointers (persistence)"] + [120D Day 31-37] + [W13 checkpointer পুনঃপ্রয়োগ]

---

### ২.২ Interrupts — Human Approval (HITL)

**কী শিখবেন:** LangGraph-এর `interrupt()` — graph-কে মাঝপথে **থামিয়ে** মানুষের অনুমোদনের অপেক্ষা:
```python
from langgraph.types import interrupt, Command

def write_tool_node(state: AgentState) -> dict:
    action = state["pending_action"]           # {"tool": "send_email", "args": {...}}
    # graph থামাও — human-কে জিজ্ঞেস
    decision = interrupt({
        "question": f"Approve {action['tool']} with args: {action['args']}?",
        "action": action,
    })
    if decision.get("approved"):
        result = execute_tool(action["tool"], action["args"])   # W6 dispatch
        return {"messages": [tool_result_msg(result)], "pending_action": None}
    return {"messages": [{"role": "tool", "content": "User denied."}],
            "pending_action": None}

# caller দিক
app = graph.compile(checkpointer=checkpointer)   # interrupt-এর জন্য checkpointer বাধ্যতামূলক

# ১) প্রথম invoke — interrupt-এ থামবে
result = app.invoke({"messages": [...], "pending_action": write_action}, config)
# result["__interrupt__"] → question/action

# ২) human decision নিয়ে resume
app.invoke(Command(resume={"approved": True}), config)
```
**মূল ধারণা:**
- **`interrupt()`** — node-এর মাঝখানে state সংরক্ষণ + graph থামানো; caller-এর কাছে `__interrupt__` payload ফেরে।
- **`Command(resume=...)`** — human decision নিয়ে graph আবার চালু; `interrupt()`-এর return value = resume-এ পাঠানো value।
- **Checkpointer বাধ্যতামূলক** — interrupt-এর আগের state persist না হলে resume হয় না।
- **W12-এর autonomy level 2 (approval gate)** — এই একই ধারণার framework রূপ; **W15-এর HITL design**-এর ভিত্তি।

**কেন:** Stage 6 exit checklist-এর **"an approval interrupt"** — সরাসরি; Stage 6-এ **"Interrupts for human approval"** বুলেট; সপ্তাহ ১৫-এর HITL design (approval points, timeouts, escalation) — LangGraph interrupt-এ; সপ্তাহ ১৮-এর "approval for irreversible actions" — interrupt-এর policy।

**যাচাই:** write tool node-এ `interrupt` — প্রথম `invoke` → `__interrupt__` আসে, graph থেমে যায়। `Command(resume={"approved": True})` → graph চলু, tool চলে। `resume={"approved": False}` → tool চলে না, denial message। Same `thread_id` — resume আগের state থেকে।

**সোর্স:** [ID Stage 6 — "LangGraph deep dive: Interrupts for human approval"] + [120D Day 31-37 — "HITL"] + [W12 autonomy পুনঃপ্রয়োগ]

---

### ২.৩ Streaming (recap + LangGraph-specific)

**কী শিখবেন:** (গুচ্ছ ১.৪-এ overview) — এখানে **practical:** `stream_mode`—এর選択:
- **`"messages"`** — LLM token-level — chat UI-তে token-by-token (W7-এর SSE পুনঃপ্রয়োগ)।
- **`"updates"`** — প্রতি node-এর return — "agent ভাবছে", "tool কল করছে" — progress UI (W14-এর Agent UI, গুচ্ছ ৭)।
- **`"values"`** — প্রতি step-এ পুরো state — debug/eval (W17-এর trajectory)।
- **`"debug"`** — সবচেয়ে বিস্তারিত — eval/debug।

```python
# SSE-র সাথে (W7 পুনঃপ্রয়োগ)
async def sse_stream(inputs, thread_id):
    async for chunk in app.astream(inputs, config={"configurable": {"thread_id": thread_id}},
                                    stream_mode="messages"):
        # chunk = (message_chunk, metadata) — token
        yield f"data: {json.dumps({'token': chunk[0].content})}\n\n"

# progress events — agent/tool/node
async for chunk in app.astream(inputs, stream_mode="updates"):
    for node_name, node_output in chunk.items():
        yield f"data: {json.dumps({'node': node_name, 'output': str(node_output)[:200]})}\n\n"
```
**কেন:** Stage 6-এ **"Streaming and subgraphs"** — সরাসরি; সপ্তাহ ১৪-এর Agent UI-তে "stream text and steps" — এই দুই mode; সপ্তাহ ১৭-এর eval-এ "trajectory" — `values`/`debug` stream থেকে।

**যাচাই:** `stream_mode="messages"` — token-level আসে (delay দেখা যায়)? `"updates"` — প্রতিটা node execution-এ event? SSE endpoint-এ (W7)-এর সাথে जोड़।

**সোর্স:** [ID Stage 6 — "LangGraph deep dive: Streaming"] + [ID Stage 7 — "Agent user interfaces" (precursor, গুচ্ছ ৭)]

---

### ২.৪ Subgraphs (multi-agent + modular graph)

**কী শিখবেন:** একটা compiled graph-কে আরেক graph-এর **node** হিসেবে ব্যবহার:
```python
# subgraph ১ — retriever agent (W11 Document Q&A)
retriever_graph = StateGraph(RetrieverState)
# ... nodes/edges ...
retriever_app = retriever_graph.compile()

# subgraph ২ — calculator agent
calculator_app = ...

# parent graph — supervisor
parent = StateGraph(SupervisorState)
parent.add_node("retriever", retriever_app)     # subgraph = node
parent.add_node("calculator", calculator_app)
parent.add_node("supervisor", supervisor_node)
parent.add_conditional_edges("supervisor", route_to_worker, {
    "retriever": "retriever", "calculator": "calculator", "done": END,
})
# subgraph → supervisor ফিরে (W11 supervisor pattern পুনঃপ্রয়োগ)
parent.add_edge("retriever", "supervisor")
parent.add_edge("calculator", "supervisor")
app = parent.compile()
```
**সুবিধা:**
- **Modular:** প্রতিটা agent আলাদা graph — আলাদা test, আলাদা deploy।
- **State isolation:** subgraph-এর state parent থেকে আলাদা (context isolation — W11-এর handoff summary ধারণা)।
- **Reusable:** একই subgraph একাধিক parent-এ।

**কেন:** Stage 6-এ **"subgraphs"** — সরাসরি; W11-এর supervisor/handoff — LangGraph-এ এই subgraph pattern; সপ্তাহ ১৫-এর multi-agent deeper (ID Stage 8 — "Orchestration patterns, sub-agents and context isolation"); সপ্তাহ ১৬-এর enterprise platform (multi-team agent composition)।

**যাচাই:** W11-এর supervisor (retriever + calculator worker) → LangGraph subgraph-এ — parent supervisor conditional edge → subgraph → supervisor-এ ফেরে। `draw_mermaid()` — subgraph-এর ভেতরের node দেখা যায়।

**সোর্স:** [ID Stage 6 — "LangGraph deep dive: subgraphs"] + [W11 supervisor পুনঃপ্রয়োগ] + [ID Stage 8 — "Sub-agents and context isolation" (precursor, W15)]

---

## গুচ্ছ ৩ — Other Frameworks + Choice + Portability

> **নোট:** এই গুচ্ছ **awareness-level** — hello-world নেই, গভীর তুলনা নেই। LangGraph আপনার primary (W15/W16-এর ওপর); বাকিগুলো "কী আছে, কখন какойটা" জানা।

### ৩.১ Other Major Frameworks (awareness)

**কী শিখবেন:** LangGraph ছাড়া প্রধান framework:
- **OpenAI Agents SDK** — OpenAI-র নিজস্ব; handoffs, guardrails, tracing built-in; OpenAI-centric।
- **Claude Agent SDK** — Anthropic-র; Claude-centric, tool use, subagents।
- **Google ADK** — Agent Development Kit; Gemini/Vertex-centric; multi-agent।
- **Microsoft Agent Framework** — AutoGen + Semantic Kernel-এর উত্তরসূরি; Azure-এ ভালো।
- **CrewAI** — role-based multi-agent (crew, tasks); দ্রুত prototype, opinionated।
- **LlamaIndex agents** — RAG-heavy agent; W10-এর RAG-এর সাথে ভালো।
- **Pydantic AI** — Pydantic-প্রথম (W4-এর পুনঃপ্রয়োগ); type-safe, Pythonic।

**কেন:** InterviewDuniya Stage 6-এ **"The other major frameworks"** — সরাসরি; Interview-এ "কেন LangGraph বাছলেন, CrewAI/AutoGen নয়" — এই list টা। سপ্তাহ ১৪-এর framework choice (৩.২) — এই awareness-এর ওপর।

**যাচাই:** ২ বাক্যে প্রতিটার "শক্তি + কখন বাছবেন" বলতে পারবেন। "OpenAI Agents SDK vs LangGraph" — এক লাইনে পার্থক্য।

**সোর্স:** [ID Stage 6 — "The other major frameworks"] + [IND]

---

### ৩.২ Choosing a Framework (decision criteria)

**কী শিখবেন:** Framework বাছার সিদ্ধান্তের কাঠামো (ID Stage 6-এর ৪ বুলেট):
- **Control vs convenience:** LangGraph = low-level control (node/edge নিজে); CrewAI = opinionated, দ্রুত।
- **State and durability:** checkpointer/interrupt/streaming built-in? (LangGraph = হ্যাঁ; beberapa অন্যদের নেই)
- **Language & cloud alignment:** Python/.NET? OpenAI-centric/Gemini-centric/Azure-centric?
- **Community, maturity, lock-in:** GitHub stars, release cadence, deprecation risk; vendor lock-in (OpenAI Agents SDK → OpenAI-তে আটকে?)
- **আরও:** Tracing/observability (LangSmith; W17), deployment (LangGraph Platform; W16), learning curve।

**সিদ্ধান্তের নিয়ম:**
- LangGraph: **production-grade, multi-agent, complex state, checkpointer/interrupt** দরকার → এটা
- OpenAI Agents SDK: simple, OpenAI-centric, tracing built-in → এটা
- CrewAI: দ্রুত prototype, role-based multi-agent → এটা
- LlamaIndex: RAG-heavy → এটা
- Pydantic AI: type-safety foremost → এটা

**কেন:** Stage 6-এ **"Choosing a framework"** — সরাসরি; সপ্তাহ ১৬-এর enterprise "build vs buy" (framework)? W14-এর "staying portable" (৩.৩)।

**যাচাই:** আপনার W11 Project-এর জন্য — LangGraph বনাম অন্য framework — ৩টা মানদণ্ডে তুলনা করে সিদ্ধান্ত (এক প্যারা)।

**সোর্স:** [ID Stage 6 — "Choosing a framework"] + [IND]

---

### ৩.৩ Staying Portable (framework বদলানো সহজ রাখা)

**কী শিখবেন:** Framework বদলায় প্রতি বছরে; business logic framework-এ আটকে রাখা == vendor lock-in। **নিয়ম (ID Stage 6):**
- **Business logic outside the framework:** tool functions, prompts, Pydantic schemas, retriever, storage — সব framework-নিরপেক্ষ (W4/W5/W6/W9-এর কোড)।
- **Thin adapters:** framework-এর সাথে 연결 শুধু একটা thin layer (e.g., `graph.py`) — node/edge-এ business logic নয়, শুধু framework-এর API কল।
```python
# tools/invoice_extract.py — W5/W6-এর code, framework-agnostic
def extract_invoice(text: str) -> Invoice: ...

# tools/registry.py — framework-agnostic
TOOLS = {"extract_invoice": extract_invoice, ...}

# graph/langgraph_adapter.py — thin layer
from langgraph.graph import StateGraph
def build_langgraph(registry):
    graph = StateGraph(AgentState)
    graph.add_node("tools", make_tool_node(registry))
    ...
```
**কেন:** ID Stage 6-এ **"Staying portable: Keep business logic outside the framework; Thin adapters so you can switch later"** — সরাসরি; সপ্তাহ ১৬-এর enterprise design — framework migration risk; সপ্তাহ ১৭-এর eval — business logic framework-নিরপেক্ষ (eval轻易)।

**যাচাই:** আপনার W14 LangGraph project-এ — কোন ফাইলে business logic, কোন ফাইলে framework-নির্ভরতা? "Framework বদলাতে হলে কতগুলো ফাইল বদলাতে হবে?" — সীমিত রাখুন।

**সোর্স:** [ID Stage 6 — "Staying portable"] + [IND]

---

## গুচ্ছ ৪ — MCP (Model Context Protocol)

> **নোট:** W14-এর সবচেয়ে বেশি hands-on অংশ — 120D W14-এর "MCP hardening + multi-agent deeper" এবং ID Stage 7-এর "Model Context Protocol (MCP)"। **MCPServer বানানো sẽ là portfolio piece.**

### ৪.১ Hosts, Clients, Servers — MCP-র архитектура

**কী শিখবেন:** **MCP = agent-কে tools/resources/prompts-এর সাথে যুক্ত করার স্ট্যান্ডার্ড প্রোটোকল** (Anthropic, ২০২৪) — USB-C-র মতো: এক стандарт, অনেক device।
- **Host** = আপনার application (e.g., Claude Desktop, আপনার LangGraph agent, IDE) — MCP client ধারণ করে।
- **Client** = host-এর ভেতরে যে MCP server-এর সাথে connection চালায় (1 server = 1 client)।
- **Server** = যেকোনো প্রোগ্রাম (Python/TypeScript) যেটা MCP protocol-এ tools/resources/prompts expose করে।
```mermaid
Host (LangGraph agent) → MCP Client (1 per server) → MCP Server (notes-api) → resources/tools/prompts
```

**কেন:** ID Stage 7-এ **"Model Context Protocol (MCP): Hosts, clients and servers"** — সরাসরি; সপ্তাহ ১৪-এর MCP server (৪.৫) — একটি MCP server চালু; সপ্তাহ ১৫-এর multi-agent-এ MCP (permission boundary — 120D W14-এর "multi-agent deeper"); সপ্তাহ ১৬-এর enterprise-এ MCP gateway (ID Stage 11 — "shared tool (MCP) gateway")।

**যাচাই:** আপনার LangGraph agent = Host; Notes API = MCP server (৪.৫); client server-এর সাথে connect — MCP protocol (stdio/HTTP)।

**সোর্স:** [ID Stage 7 — "Model Context Protocol (MCP): Hosts, clients and servers"] + [120D Day 23, 38-41]

---

### ৪.২ Tools, Resources, Prompts — MCP-র তিন প্রিমিটিভ

**কী শিখবেন:** MCP server তিন ধরনের জিনিস expose করে:
- **Tools:** callable function — `get_notes()`, `create_note(title, content)`, `search_notes(query)` — মডেল সিদ্ধান্ত নেয় কখন ডাকবে (W6-এর tool calling-এর মতো)। **Side effects可能的** — permission লাগে।
- **Resources:** read-only data — `notes://all`, `note://{id}` — URI-ভিত্তিক; মডেল "পড়ে" — function call নয়। **Read-only** — safe।
- **Prompts:** reusable prompt templates — `summarize_notes` — user/host ডাকে; server-এর knowledge/skills।
```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("notes-api")

@mcp.tool()
def search_notes(query: str, limit: int = 10) -> list[dict]:
    """Search notes by keyword."""           # description → মডেলের দিশা
    return storage.search(query, limit)

@mcp.resource("notes://all")
def all_notes() -> str:
    """List all notes (read-only)."""
    return json.dumps(storage.list_all())

@mcp.prompt()
def summarize_notes(note_ids: str) -> str:
    """Prompt template: summarize given notes."""
    return f"Summarize these notes: {note_ids}"
```
**গুরুত্বপূর্ণ:** **tools vs resources** — tools = action (side effect, permission লাগে), resources = read-only data (safe)। **Description** = মডেলের দিশা (W6/W4-এর পুনঃপ্রয়োগ)। **`@mcp.tool()`** decorator — W6-এর registry-এর মতো।

**কেন:** ID Stage 7-এ **"Tools, resources and prompts"** — সরাসরি; W6-এর tool calling পুনঃপ্রয়োগ; সপ্তাহ ১৪-এর MCP server (Notes API) — tools + resources দুটোই; সপ্তাহ ১৫-এর MCP server hardening — tools vs resources-এর separation।

**যাচাই:** `search_notes` (tool) + `notes://all` (resource) + `summarize_notes` (prompt) — তিনটে expose করুন; MCP client (LangGraph/Claude Desktop) থেকে consume করুন।

**সোর্স:** [ID Stage 7 — "Model Context Protocol (MCP): Tools, resources and prompts"] + [W6 tool পুনঃপ্রয়োগ]

---

### ৪.৩ Local (stdio) vs Remote (HTTP) — Transport

**কী শিখবেন:** MCP server-এর সাথে connection দুই ধরনের:
- **stdio (local):** server = subprocess — stdin/stdout দিয়ে JSON-RPC; **host-এর সাথে same machine**। সহজ, দ্রুত, no network — **dev/CLI-তে**।
- **HTTP/SSE (remote):** server = HTTP service — host remote server-এ HTTP request পাঠায়; **network-crossing** — **production/multi-user/remote**।
```python
# stdio (local — LangGraph host-এর মতো)
from mcp import ClientSession, StdioServerParameters
server_params = StdioServerParameters(command="python", args=["mcp_server/notes_server.py"])
async with ClientSession(stdio_client(server_params)) as session:
    await session.initialize()
    tools = await session.list_tools()

# HTTP (remote)
from mcp.client.streamable_http import streamablehttp_client
async with streamablehttp_client("http://localhost:8001/mcp") as (read, write, _):
    async with ClientSession(read, write) as session:
        ...
```
**কেন:** ID Stage 7-এ **"Local (stdio) vs remote (HTTP) servers"** — সরাসরি; সপ্তাহ ১৬-এর deployment (remote MCP server — HTTP + OAuth); সপ্তাহ ১৪-এর MCP server (৪.৫) — দুটো transport-ই পরীক্ষা; সপ্তাহ ১৫-এর "Long-running tasks" (MCP server-এ background job — W8 worker পুনঃপ্রয়োগ)।

**যাচাই:** একই Notes server — stdio-তে local client থেকে call; HTTP-তে (FastAPI-র মতো) remote client থেকে call; পার্থক্য (network vs subprocess) verify।

**সোর্স:** [ID Stage 7 — "MCP: Local (stdio) vs remote (HTTP) servers"] + [W7 FastAPI পুনঃপ্রয়োগ]

---

### ৪.৪ OAuth for Remote Servers + Ready-made Servers

**কী শিখবেন:** **OAuth (remote MCP server-এর জন্য):** remote server-এ access-control দরকার — OAuth 2.0 (W8-এর পুনঃপ্রয়োগ):
- **Client credentials** (machine-to-machine) — service-টু-service; **Authorization Code** (user-facing) — "Sign in with Google"-style।
- **Server:** OAuth-protected resource — token validate করে; **client:** token সহ request পাঠায়।
- **W8-এর JWT পুনঃপ্রয়োগ:** MCP server-এ auth middleware (জে.ডব্লিউ.টি. validate)।
```python
# MCP server-এ auth (HTTP transport — W8-এর JWT পুনঃপ্রয়োগ)
from fastapi import Depends, HTTPException
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

@app.post("/mcp")  # MCP HTTP endpoint
async def mcp_endpoint(req: Request, creds=Depends(security)):
    user = verify_jwt(creds.credentials)     # W8-এর JWT verify
    if not user.scopes.get("notes:read"):
        raise HTTPException(403, "Missing scope")
    return handle_mcp_request(req, user)
```
**Ready-made servers (W8/W9-এর পুনঃপ্রয়োগ):**
- **GitHub MCP server** — repo/issues/PRs access।
- **PostgreSQL MCP server** — SQL query (read-only)।
- **Slack MCP server** — message পাঠানো/পড়া।
- **Filesystem MCP server** — local file access (sandboxed)।
**কেন ব্যবহার:** দিনের পরিশ্রম বাঁচে (নির্দিষ্ট server বানানোর দরকার নেই); **সতর্কতা:** third-party server — trusted? pinned version? (গুচ্ছ ৫)।

**কেন:** ID Stage 7-এ **"OAuth for remote servers"** + **"Using ready-made servers (GitHub, PostgreSQL, Slack)"** — সরাসরি; সপ্তাহ ১৬-এর enterprise MCP gateway (ID Stage 11-এ "shared tool (MCP) gateway"); সপ্তাহ ১৫-এর multi-agent-এ MCP server-দের permission boundary (W14-এর "multi-agent deeper")।

**যাচাই:** Notes MCP server-এ JWT (W8-এর token) — সঠিক token ছাড়া `401`; scope ছাড়া `403`। Ready-made server-এর একটি (GitHub/PostgreSQL) connect — tool list করা।

**সোর্স:** [ID Stage 7 — "MCP: OAuth for remote servers; Using ready-made servers"] + [W8 JWT পুনঃপ্রয়োগ]

---

### ৪.৫ Building Your Own MCP Server (Notes API)

**কী শিখবেন:** W8-এর Notes API (FastAPI + PostgreSQL + Redis + JWT) → **MCP server**-এ wrap — অর্থাৎ Stage 7 build *"Wrap your Stage 1 notes API as an MCP server"*:
```python
# mcp_server/notes_server.py
from mcp.server.fastmcp import FastMCP
from app.storage_postgres import NotesStorage    # W8-এর DB layer পুনঃপ্রয়োগ
from app.auth import verify_jwt                   # W8-এর auth পুনঃপ্রয়োগ

mcp = FastMCP("notes-api")

@mcp.tool()
def create_note(title: str, content: str, user_token: str) -> dict:
    """Create a new note for the authenticated user."""
    user = verify_jwt(user_token)                 # auth — token verify
    if not user:
        return {"error": "Unauthorized"}
    note = NotesStorage.create(user_id=user.sub, title=title, content=content)
    return {"id": note.id, "title": note.title, "created_at": note.created_at}

@mcp.tool()
def search_notes(query: str, user_token: str, limit: int = 10) -> list[dict]:
    """Search notes by keyword (only the user's own notes)."""
    user = verify_jwt(user_token)
    return NotesStorage.search(user_id=user.sub, query=query, limit=limit)

@mcp.resource("notes://{user_id}/all")
def all_notes(user_id: str) -> str:
    """Read-only: all notes for a user (must match token)."""
    # access control — token-এ user_id match করতে হবে (W10 access filter পুনঃপ্রয়োগ)
    return json.dumps(NotesStorage.list_all(user_id))

if __name__ == "__main__":
    mcp.run(transport="stdio")                    # local; production → streamable_http
```
**কেন:** Stage 7 build-এর সরাসরি প্রথম অংশ (*"Wrap your Stage 1 notes API as an MCP server"*); W8-এর 전체 auth/DB পুনঃপ্রয়োগ; সপ্তাহ ১৪-এর agent-কে MCP server-এ connect (client দিক — LangGraph host); সপ্তাহ ১৫-এর "MCP hardening" (গুচ্ছ ৫)।

**যাচাই:** stdio server → `mcp dev` CLI বা MCP client (Claude Desktop/LangGraph host) থেকে call; JWT ছাড়া unauthorized; user-এর notes search — সঠিক।

**সোর্স:** [ID Stage 7 — build: "Wrap your Stage 1 notes API as an MCP server"] + [W8 auth/DB পুনঃপ্রয়োগ]

---

## গুচ্ছ ৫ — MCP Safety & Hardening (120D W14-specific)

### ৫.১ Trusted Servers, Pinned Versions

**কী শিখবেন:** MCP server-কে **trust boundary** হিসেবে দেখুন — untrusted server = attack surface:
- **Only trusted servers:** source যাচাই করুন (official MCP registry, verify signatures, code review); third-party server — sandbox-এ চালান।
- **Pinned versions:** `mcp-server@1.2.3` — latest নয়; version pin (W4-এর "prompt version control" ধারণার মতো — nondeterminism কমান)।
- **Integrity:** server-এর docker image/package hash (supply chain attack)।
```json
// mcp_config.json
{
  "servers": {
    "github": {"command": "npx", "args": ["-y", "@modelcontextprotocol/server-github@1.2.3"]},
    "notes": {"command": "python", "args": ["mcp_server/notes_server.py"],
              "env": {"DB_URL": "${DB_URL}", "JWT_SECRET": "${JWT_SECRET}"}}
  }
}
```
**কেন:** ID Stage 7-এ **"MCP safety: Only trusted servers, pinned versions"** — সরাসরি; সপ্তাহ ১৮-এর "malicious MCP servers and packages" (ID Stage 12 — "Malicious MCP servers and packages" threat); সপ্তাহ ১৬-এর enterprise MCP gateway (approved servers registry); সপ্তাহ ১৪-এর W8/W13-এর secrets management পুনঃপ্রয়োগ।

**যাচাই:** আপনার Notes server — env vars (DB_URL/JWT_SECRET) `.env` থেকে (hard-code নয়); третья-party server-এর version pin (latest নয়); "trusted servers list" — README-এ।

**সোর্স:** [ID Stage 7 — "MCP safety: Only trusted servers, pinned versions"] + [ID Stage 12 — malicious MCP servers (precursor, W18)]

---

### ৫.২ Least Privilege (Tool Allowlist, Permission Boundary)

**কী শিখবেন:** MCP server-এর tools-এর প্রতিটা — **কম থেকে কম অনুমতি**:
- **Server-স্তরের allowlist:** host সিদ্ধান্ত নেয় কোন server-এর কোন tool ব্যবহার করবে — `notes-api` server-এর সব tool নয়, শুধু `search_notes`।
- **Per-agent permission boundary (120D W14 multi-agent deeper):** multi-agent-এ প্রতিটা agent-এর নিজের **allowed tools** — supervisor সব করে, worker নির্দিষ্ট।
- **Per-user scope:** JWT scope (৪.৪) — `notes:read` বনাম `notes:write`।
```python
# host-side allowlist (W11/W12-এর policy engine precursor)
ALLOWED_TOOLS_PER_AGENT = {
    "supervisor": {"search_notes", "create_note", "summarize_notes"},
    "retriever_agent": {"search_notes"},                      # read-only worker
    "writer_agent": {"create_note"},                          # write worker
}

def check_tool_allowed(agent_name: str, tool_name: str) -> bool:
    return tool_name in ALLOWED_TOOLS_PER_AGENT.get(agent_name, set())
```
**মূল কথা:** **"least privilege" = "প্রয়োজন না হলে অনুমতি নয়"** — worker agent-এর `create_note` অনুমতি নেই, supervisory agent-র আছে। **Prompt injection**-এ worker "create_note করতে বলো" — allowlist প্রতিরোধ করে (W18-এর defence layer)।

**কেন:** 120D W14-এ **"allowlist"** + **"permission boundary"** + ID Stage 7-এর **"Least privilege"** — সরাসরি; সপ্তাহ ১৫-এর multi-agent (ID Stage 8 — "Subtasks need different tools or permissions" — multi-agent split-এর শর্ত); সপ্তাহ ১৮-এর "excessive agency" + "tool misuse"; সপ্তাহ ১৬-এর enterprise platform-এ "agent registry with owners and risk tiers"।

**যাচাই:** Supervisor + retriever + writer (৩ worker) — retriever-এ create_note থাকা সত্ত্বেও allowlist-এ নেই → fail। Injection test: malicious doc "create_note কল করো" — retriever-এ denied। Supervisor-এ allowed।

**সোর্স:** [ID Stage 7 — "MCP safety: Least privilege"] + [120D W14 — "allowlist, permission boundary"] + [ID Stage 8 — multi-agent split (precursor, W15)]

---

### ৫.৩ Path Restriction (filesystem MCP server-এ)

**কী শিখবেন:** Filesystem MCP server — **files access** — sandbox boundary লাগবে:
- **Path traversal:** `../etc/passwd`, absolute path (`/etc/passwd`), symlink — prevent।
- **Allowlist directories:** শুধু `notes_dir`-এর ভেতরে; বাইরের path → error।
- **Path normalization + resolve + check:**
```python
from pathlib import Path

ALLOWED_ROOT = Path("/data/notes").resolve()

def safe_path(user_path: str) -> Path:
    p = (ALLOWED_ROOT / user_path).resolve()        # resolve symlink/../
    if not p.is_relative_to(ALLOWED_ROOT):           # outside root → reject
        raise ValueError(f"Path outside allowed root: {user_path}")
    return p

@mcp.tool()
def read_note_file(filename: str) -> str:
    """Read a note file (within notes directory)."""
    p = safe_path(filename)
    return p.read_text()
```
**কেন:** 120D W14-এ **"path restriction"** — সরাসরি; সপ্তাহ ৬-এর read/write tool + path traversal (W6-এ precurso); সপ্তাহ ১৮-এর "Filesystem MCP server sandboxing" (ID Stage 12); সপ্তাহ ১৪-এর W13-এর scratchpad path safety (W13-এর Bug 21 পুনঃপ্রয়োগ)।

**যাচাই:** `read_note_file("../etc/passwd")`, `read_note_file("/etc/passwd")`, symlink — সব rejected (ValueError/HTTPException)। `read_note_file("my-note.md")` — সঠিক ফাইল।

**সোর্স:** [120D W14 — "path restriction"] + [W6 read/write পুনঃপ্রয়োগ] + [ID Stage 12 — sandboxing (precursor, W18)]

---

### ৫.৪ Write Approval + Audit Log

**কী শিখবেন:** MCP server-এ **write tool** — human approval (W12-এর autonomy level 2; LangGraph interrupt — গুচ্ছ ২.২ পুনঃপ্রয়োগ) + **audit log** (প্রতিটা action-এর রেকর্ড):
```python
# server-side approval flag (client human decision নেয়)
@mcp.tool()
def delete_note(note_id: str, user_token: str, approved: bool = False) -> dict:
    """Delete a note. Requires explicit approval flag."""
    user = verify_jwt(user_token)
    if not approved:
        return {"error": "Approval required: set approved=true after human confirmation"}
    note = NotesStorage.get(note_id, user.sub)
    if not note:
        return {"error": "Not found or not owned by user"}
    NotesStorage.delete(note_id)
    audit_log({"action": "delete_note", "user": user.sub,
               "note_id": note_id, "ts": now()})     # audit log
    return {"status": "deleted"}

@mcp.tool()
def create_note(title: str, content: str, user_token: str) -> dict:
    """Create a note (audited)."""
    user = verify_jwt(user_token)
    note = NotesStorage.create(user_id=user.sub, title=title, content=content)
    audit_log({"action": "create_note", "user": user.sub,
               "note_id": note.id, "ts": now()})
    return {"id": note.id, "title": note.title}
```
**Audit log — কী থাকবে:**
- `ts`, `user`, `action` (tool name), `args` (summary/truncated), `result` (status), `agent` (কোন agent)।
- **না থাকবে:** secret/PII (W1/W8 পুনঃপ্রয়োগ — log-এ masking)।
- **Format:** structured JSONL (W6-এর পুনঃপ্রয়োগ) — `jq` দিয়ে query; W17-এর observability-র ভিত্তি।

**কেন:** 120D W14-এ **"write approval, audit log"** — সরাসরি; সপ্তাহ ৬-এর read/write separation পুনঃপ্রয়োগ; সপ্তাহ ১৮-এর "audit logs of every action" (ID Stage 12) + "Policy engine outside the prompt (OPA/Cedar)"; সপ্তাহ ১৭-এর "Tracing — which step/tool/prompt" (ID Stage 10)।

**যাচাই:** `delete_note(approved=False)` → error (action হয়নি); `approved=True` → deleted + audit log entry; `create_note` → audit log entry (user, tool, ts); log-এ secret নেই। Audit log `jq` দিয়ে query — "গত ঘণ্টায় কে কী deleted"।

**সোর্স:** [120D W14 — "write approval, audit log"] + [W6 read/write পুনঃপ্রয়োগ] + [ID Stage 12 — audit logs (precursor, W18)]

---

## গুচ্ছ ৬ — A2A (Agent2Agent)

### ৬.১ Agent Cards (কী করতে পারে)

**কী শিখবেন:** **A2A = Agent-to-Agent protocol** (Google, ২০২৫) — **ভিন্ন team/company-র agent-দের সাথে collaboration**-এর স্ট্যান্ডার্ড। **Agent card** = একটা JSON — "এই agent কী করতে পারে":
```json
{
  "name": "Document Q&A Agent",
  "description": "Answers questions from company documents with citations.",
  "url": "https://agent.example.com/a2a",
  "version": "1.0.0",
  "capabilities": {"streaming": true, "pushNotifications": false},
  "skills": [
    {"id": "rag-query", "name": "Document Q&A",
     "description": "Retrieve + answer from indexed documents"},
    {"id": "summarize", "name": "Summarization"}
  ],
  "defaultInputModes": ["text"],
  "defaultOutputModes": ["text", "json"],
  "authentication": {"schemes": ["bearer"]}
}
```
**কেন:** ID Stage 7-এ **"Agent2Agent (A2A): Agent cards (what an agent can do)"** — সরাসরি; সপ্তাহ ১৬-এর enterprise platform — "agent registry" (agent card-এর संग्रह); সপ্তাহ ১৫-এর multi-agent (different teams' agents — A2A-র মাধ্যমে)।

**যাচাই:** আপনার W11 Document Q&A Agent-এর একটা agent card JSON — name/description/url/skills/auth; `.well-known/agent.json`-এ publish (A2A specification)।

**সোর্স:** [ID Stage 7 — "A2A: Agent cards"] + [120D Day 23, 38-41]

---

### ৬.২ Tasks, Messages, Streaming

**কী শিখবেন:** A2A-র মূল concept:
- **Task** = একটা কাজের request — `POST /a2a` — `{"task": "বার্ষিক ছুটি কত দিন?", "context": ...}` → response।
- **Message** = task-এর ভেতরের বার্তা — multi-turn 가능 (user agent → remote agent → result)।
- **Streaming** — SSE (W7-এর পুনঃপ্রয়োগ) — remote agent response ধাপে ধাপে।
- **Authentication:** bearer token/JWT (W8/W14-এর OAuth — ৪.৪ পুনঃপ্রয়োগ)।
```python
# A2A client (agent-1 → agent-2)
import httpx

async def call_remote_agent(agent_card_url: str, task: str):
    card = (await httpx.get(agent_card_url)).json()        # agent card
    resp = await httpx.post(card["url"], json={"task": task},
                            headers={"Authorization": f"Bearer {token}"})
    return resp.json()

# A2A server side (FastAPI — W7 পুনঃপ্রয়োগ)
from fastapi import FastAPI
app = FastAPI()

@app.post("/a2a")
async def a2a_handler(task: dict, user=Depends(get_current_user)):  # W8 JWT পুনঃপ্রয়োগ
    result = await run_document_qa(task["task"], user=user)          # W11 agent
    return {"result": result}
```

**কেন:** ID Stage 7-এ **"A2A: Tasks, messages and streaming"** — সরাসরি; Stage 7 build: *"expose your agent over A2A"* — আপনার W11 agent-কে A2A endpoint-এ publish; সপ্তাহ ১৬-এর enterprise "agent registry" (A2A cards); সপ্তাহ ১৫-এর multi-agent — agents from different teams (A2A)।

**যাচাই:** আপনার W11 agent — agent card (`/`.well-known/agent.json) + `/a2a` endpoint (FastAPI); অন্য agent (client) — card URL পড়ে agent call করে, ফল পায়; streaming (ঐচ্ছিক) — SSE।

**সোর্স:** [ID Stage 7 — "A2A: Tasks, messages and streaming"] + [W7/W8/W11 পুনঃপ্রয়োগ]

---

### ৬.৩ When to Use A2A vs Simple Function Call

**কী শিখবেন:** A2A **সবসময় নয়** — সিদ্ধান্তের নিয়ম:
- **Simple function call (W6-এর tool calling):** একই প্রসেসে, একই team-এর tool — function call যথেষ্ট। **সবচেয়ে সাধারণ কেস** — MCP/function call-ই।
- **A2A:** ভিন্ন **team/company/organization**-এর agent — network-crossing; ভিন্ন framework/language; discoverable (agent card); auth-প্রয়োজনীয়।
**নিয়ম (ID Stage 7):** "When to use A2A vs a simple function call" — A2A = **federation** (organizational boundary), MCP = **local tool access** (same organization, standard protocol)।
- MCP = "আমার agent → আমার tools" (host → server)।
- A2A = "আমার agent → তোমার agent" (peer → peer)।

**কেন:** ID Stage 7-এ **"When to use A2A vs a simple function call"** — সরাসরি; সপ্তাহ ১৬-এর enterprise design — "build vs buy" + multi-team; সপ্তাহ ১৫-এর "different teams own different agents" (ID Stage 8 — multi-agent split শর্ত)।

**যাচাই:** ৩টা ক্ষেত্র — (ক) আমার Notes DB-তে search (MCP/function), (খ) অন্য কোম্পানির agent-কে প্রশ্ন (A2A), (গ) আমার другой agent-কে task (W11 supervisor — LangGraph subgraph) — প্রতিটার জন্য কোন protocol।

**সোর্স:** [ID Stage 7 — "When to use A2A vs a simple function call"] + [W6 tool পুনঃপ্রয়োগ]

---

## গুচ্ছ ৭ — Agent UIs + Other Standards

### ৭.১ Agent UIs — Streaming + Tool Progress + Approval Buttons

**কী শিখবেন:** User-কে দেখান "agent কী করছে" — chat UI-র মূল ৩ উপাদান:
- **Streaming text** — LLM token-by-token (LangGraph `stream_mode="messages"` — ২.৩; SSE — W7 পুনঃপ্রয়োগ)।
- **Tool progress** — "🔧 search_notes ডাকছে…", "✅ ফল পেয়েছি" — `stream_mode="updates"`।
- **Approval buttons** — interrupt (২.২)-এ human decision — UI-তে Approve/Deny বাটন।
**প্রধান UI টুল:**
- **AG-UI protocol** — agent ↔ UI standard — SSE event-ভিত্তিক; streaming text, tool calls, approval — সব স্ট্যান্ডার্ড इवेंट।
- **Vercel AI SDK** — React/Next.js-র জন্য (useChat hook); streaming built-in।
- **CopilotKit** — React-এ agent UI — CopilotKit components।
**এই সপ্তাহে:** React/Next.js **নয়** — ছোট **CLI/HTML** — `curl -N` + `jq` বা simple HTML page (W7-এর SSE-র ওপর) — concept স্পষ্ট। React/Next.js "just enough" — W15-এর HITL-এ লাগবে (approval button)।

```python
# FastAPI-তে simple SSE endpoint (W7 পুনঃপ্রয়োগ + LangGraph stream)
@app.post("/chat/stream")
async def chat_stream(req: ChatRequest):
    async def events():
        # ১) token-level (messages stream)
        async for chunk in app.astream(inputs, config,
                                        stream_mode="messages"):
            yield f"data: {json.dumps({'type': 'token', 'text': chunk[0].content})}\n\n"
        # ২) tool progress (updates stream) — alternate
        # ৩) interrupt — approval request
    return StreamingResponse(events(), media_type="text/event-stream")
```
**কেন:** ID Stage 7-এ **"Agent user interfaces: Streaming text and steps to a web page; Showing tool progress and approval buttons; AG-UI protocol, Vercel AI SDK, CopilotKit; Just enough React or Next.js"** — সরাসরি; Stage 7 build: *"add a small chat page"*; সপ্তাহ ১৫-এর HITL (approval button + timeout); সপ্তাহ ১৬-এর deployed agent UI।

**যাচাই:** `/chat/stream` — token-level events আসে; `updates`-এ "🔧 search_notes" progress; approval-এ interrupt → "Approve/Deny" UI (CLI বা HTML); SSE client (`curl -N` বা simple HTML)।

**সোর্স:** [ID Stage 7 — "Agent user interfaces"] + [W7 SSE পুনঃপ্রয়োগ] + [W14-এর LangGraph stream পুনঃপ্রয়োগ]

---

### ৭.২ AGENTS.md + OpenAPI → Tools

**কী শিখবেন:** **দুই standard** — "অন্য standard" (ID Stage 7-এর "Other standards"):
- **AGENTS.md** — coding agent-দের জন্য নির্দেশ ফাইল (repo-তে) — agent-কে বলে "এই repo-তে কীভাবে কাজ করবে" (test command, style, conventions, چه করতে নেই)। Coding agent (Claude Code, Cursor) এই ফাইল পড়ে।
```markdown
# AGENTS.md — repo instructions for coding agents

## Tests
Run `pytest -q` before committing.

## Style
- Python 3.12, type hints mandatory.
- Pydantic for schemas — no dict validation.

## Don't
- Never commit `.env` or secrets.
- Don't touch `vendor/`.
```
- **OpenAPI → tools:** আপনার REST API (W8-এর Notes API) — OpenAPI schema (W7-এর auto docs) → MCP tool schema-তে convert। প্রতিটা endpoint → একটা tool — `GET /notes` → `list_notes`, `POST /notes` → `create_note`। **সুবিধা:** existing API → দ্রুত MCP server।
**টুল:** `openapi-mcp`/`fastapi-mcp` (Python library) — OpenAPI spec থেকে auto MCP server।

**কেন:** ID Stage 7-এ **"Other standards: AGENTS.md for coding agents; Turning OpenAPI specs into tools"** — সরাসরি; সপ্তাহ ১৬-এর enterprise (existing APIs → MCP — খরচ বাঁচে); সপ্তাহ ১৫-এর coding agent (W14-এর AGENTS.md — coding agent-কে গাইড)।

**যাচাই:** repo-তে `AGENTS.md` — coding agent (Claude Code/Cursor) এই নির্দেশ মানে (test চালায়, style মানে); W8-এর OpenAPI spec → MCP server (auto convert) — tools তৈরি হয়।

**সোর্স:** [ID Stage 7 — "Other standards: AGENTS.md; Turning OpenAPI specs into tools"] + [W7 OpenAPI পুনঃপ্রয়োগ]

---

## সপ্তাহ ১৪-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **LangGraph-migrated Document Q&A Agent + Notes MCP Server (hardened) + A2A card + simple chat page** — Stage 6 + Stage 7 exit checklist-এর সব একসাথে।

**কাঠামো:**
```
agent-learning-journey/week14-langgraph-mcp/
├── graph/
│   ├── state.py               # AgentState (TypedDict) — W13's Pydantic → TypedDict
│   ├── nodes.py               # W6's tools dispatch → node functions
│   ├── graph.py               # StateGraph: nodes, edges, conditional routing
│   ├── checkpointer.py        # SqliteSaver/PostgresSaver (W8 পুনঃপ্রয়োগ)
│   ├── interrupt.py           # write tool → interrupt() → Command(resume=...)
│   └── app.py                 # compiled app; invoke/stream wrappers
├── mcp_server/
│   ├── notes_server.py        # FastMCP: tools (create/search) + resources (all notes) + prompts
│   ├── auth.py                # JWT verify (W8 পুনঃপ্রয়োগ)
│   ├── sandbox.py             # safe_path (path restriction — ৫.৩)
│   ├── allowlist.py           # per-agent/per-tool allowlist (৫.২)
│   ├── approval.py            # write approval flag (৫.৪)
│   └── audit.py               # audit_log (JSONL) — W6 পুনঃপ্রয়োগ
├── a2a/
│   ├── agent_card.json        # agent card (name/description/skills/auth)
│   ├── server.py              # FastAPI /a2a + /.well-known/agent.json
│   └── client.py              # call remote agent (agent card → POST)
├── ui/
│   ├── chat.html              # simple HTML + EventSource (SSE) — W7 পুনঃপ্রয়োগ
│   └── api.py                 # FastAPI /chat/stream — LangGraph astream → SSE
├── experiments/
│   ├── langgraph_migration.md # W6 loop → LangGraph migration notes (before/after)
│   ├── framework_compare.md   # LangGraph vs others — decision criteria
│   ├── injection_test.py      # malicious doc → worker denied (allowlist test)
│   └── interrupt_demo.py      # write tool → interrupt → resume (approve/deny)
├── tests/
│   ├── conftest.py            # compiled graph fixture; fake LLM; temp checkpointer
│   ├── test_graph.py          # state/graph/node/edge; conditional routing; max_steps
│   ├── test_checkpointer.py   # thread_id persistence; resume; isolation
│   ├── test_interrupt.py      # interrupt → resume (approve/deny); checkpointer বাধ্যতামূলক
│   ├── test_mcp_tools.py      # tools/resources/prompts; auth
│   ├── test_mcp_safety.py     # allowlist; path restriction; write approval; audit log
│   ├── test_a2a.py            # agent card; /a2a endpoint; client call
│   └── test_stream.py         # messages/updates stream; SSE events
├── docs/
│   ├── architecture.mmd       # LangGraph graph + MCP + A2A + UI
│   ├── threat_model.md        # MCP safety — ৩ threat (injection, path, excessive agency)
│   └── adr/
│       ├── adr-001-langgraph-over-raw-loop.md
│       ├── adr-002-mcp-over-custom-tool-api.md
│       └── adr-003-a2a-for-cross-org-only.md
├── docker-compose.yml         # postgres + redis + app + mcp_server (HTTP)
├── Dockerfile
├── .env.example
├── README.md
├── demo.md
├── bugs.md
├── metrics.md
├── requirements.txt
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **InterviewDuniya Stage 6 exit checklist — সব টিক:**
   - *"LangGraph agent with conditional routing, a checkpointer and an approval interrupt"* ✓ (`graph/`)
   - *"Same agent built in a second framework"* — **ঐচ্ছিক** (সময় কম হলে skip; "conditional routing + checkpointer + interrupt" LangGraph-এ দেখানোই মূল)
   - *"One-page comparison of the two frameworks with a recommendation"* ✓ (`experiments/framework_compare.md`)
2. **InterviewDuniya Stage 7 exit checklist — সব টিক:**
   - *"Remote MCP server with OAuth and 3 tools, used by two different clients"* ✓ (`mcp_server/notes_server.py` — HTTP + JWT; stdio + HTTP client)
   - *"Agent published with an A2A card and called by an agent from another framework"* ✓ (`a2a/agent_card.json` + `server.py`)
   - *"Web page that streams answers and shows tool calls with an approval button"* ✓ (`ui/chat.html` + `/chat/stream`)
3. **120D W14 specific:** MCP hardening — allowlist, path restriction, write approval, audit log ✓; multi-agent permission boundary (supervisor/worker allowlist) ✓।
4. **W15-এর durable execution + HITL-এর প্রস্তুতি:** LangGraph checkpointer (persistence) + interrupt (approval) — সরাসরি W15-এ।
5. **Demo:** LangGraph agent → checkpointer (thread_id) → interrupt (write approval) → MCP server (notes) → A2A card → simple UI — ৪ মিনিট।

**বোনাস (ঐচ্ছিক):**
- **দ্বিতীয় framework-এ hello-world** (OpenAI Agents SDK বা Pydantic AI) — `experiments/second_framework.py` — ৩০ মিনিটের কাজ; Stage 6 exit checklist-এর *"Same agent built in a second framework"* টিক হবে।
- **OpenAPI → MCP** — W8-এর OpenAPI spec → auto MCP server (`fastapi-mcp`) — `experiments/openapi_to_mcp.py`।
- **AGENTS.md** — repo-র root-এ — coding agent-দের জন্য।

---

## ৫টা রিচুয়াল — সপ্তাহ ১৪-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week14-langgraph-mcp/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 14: LangGraph migration (state/checkpointer/interrupt) + Notes MCP server (tools/resources/prompts + hardening: allowlist, path restriction, write approval, audit) + A2A card + simple SSE chat UI"।
- `week01`–`week13` অক্ষত।
- README-এ **Mermaid diagram**: `user → chat UI (SSE) → LangGraph agent (StateGraph + checkpointer + interrupt) → MCP client → Notes MCP server (tools/resources/prompts; auth; allowlist; sandbox; audit)` + `A2A card/server` আলাদা box।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই LangGraph/MCP-এর বাস্তব ফাঁদ):**
1. **`add_messages` reducer বাদ (`messages: list`):** — state-এ `messages` reducer ছাড়া — প্রতিটা node return-এ আগের message হারায়; multi-turn ভাঙে।
2. **Checkpointer ছাড়া interrupt:** — `app = graph.compile()` (checkpointer নেই) + `interrupt()` → resume fail (`ValueError` — "interrupt requires checkpointer")। অথবা: MCP server-এ `safe_path` বাদ — `../etc/passwd` read হয়ে যায়।

`bugs.md`:
```
## Bug 23 — [তারিখ]
কী ভেঙেছিল: AgentState-এ messages reducer (add_messages) বাদ — generic list
কীভাবে ধরলাম: test_graph — ২য় turn-এ মডেল ১ম turn-এর কথা ভুলে গেল; state print-এ শুধু শেষ message
কীভাবে ঠিক করলাম: messages: Annotated[list, add_messages]
শিক্ষা: LangGraph-এ reducer = merge নিয়ম; না দিলে replace (হারায়) — W2-এর mutable state শিক্ষা পুনরাবৃত্তি

## Bug 24 — [তারিখ]
কী ভেঙেছিল: MCP notes_server-এ safe_path (path restriction) বাদ → read_note_file("../etc/passwd") পড়ল
কীভাবে ধরলাম: test_mcp_safety — path traversal test pass হলো (হওয়ার কথা নয়) → leak
কীভাবে ঠিক করলাম: safe_path (resolve + is_relative_to ALLOWED_ROOT)
শিক্ষা: filesystem MCP server-এ path restriction বাধ্যতামূলক; W6/W13-এর শিক্ষা পুনরাবৃত্তি
```

**বাইসাপ্তাহিক:** Anthropic-র MCP documentation (modelcontextprotocol.io) — "security best practices" + "server examples" — পড়ুন; LangGraph-এর checkpointer/interrupt documentation।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**official চলছে**)
- **LangGraph:** ১০টা query (একই thread_id-তে sequential) → latency, state size, checkpoint count; ১০০টা → thread isolation (এক thread_id-তে ১০০ message?) — baseline।
- **MCP:** ১০০টা `search_notes` call — latency (stdio vs HTTP); audit log entry; rate limit (ঐচ্ছিক)।
- **Interrupt:** ১০টা write — approve/deny ratio; latency (interrupt → resume)।
- **A2A:** ১০০টা remote call — latency (network vs local); auth fail rate।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**তেরো নম্বর cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "LangGraph correctness (state/reducers, conditional routing, checkpointer, interrupt — সব বাধ্যতামূলক?), MCP safety (allowlist, path restriction, write approval, audit — সব?), A2A (agent card/endpoint/auth), framework portability (business logic framework-নিরপেক্ষ?), test coverage — এই ৬-এ `graph/`, `mcp_server/`, `a2a/`, `ui/` review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (LangGraph/MCP/interrupt নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + ২-মিনিটের demo video (বাধ্যতামূলক)
`demo.md` (৩–৫ লাইন):
```
# Week 14 — LangGraph + MCP + A2A + UI (Stage 6 + Stage 7)
কী করে: LangGraph agent (state/conditional routing/checkpointer/interrupt) → MCP server (notes: tools/resources/prompts; auth; allowlist; path sandbox; write approval; audit) → A2A card + /a2a endpoint → SSE chat UI (token stream + tool progress + approval button)
কীভাবে চালাবে: docker compose up --build ; python -m graph.app ; python -m mcp_server.notes_server (stdio/HTTP); open ui/chat.html ; python -m a2a.client ...
কী ভাঙা: UI simple HTML (React/Next নয়); A2A streaming partial (basic POST); MCP OAuth partial (JWT — full OAuth2 flow W15/W16); LangGraph Platform deployment নেই (W16)
পরের ধাপ: Week 15 — Multi-agent deeper (supervisor/handoff/network/hierarchy, failure modes, durable execution, HITL design)
```
**২ মিনিটের demo video:** LangGraph agent — thread_id → checkpointer → interrupt (write approval) → MCP server — allowlist deny → audit log → A2A card → UI।

---

## সপ্তাহ ১৪-এর exit gate

সপ্তাহ ১৫-এ (multi-agent deeper + durable execution + HITL) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. LangGraph-এর StateGraph — state, node, edge, conditional edge — এক লাইনে প্রতিটা?
2. `add_messages` reducer কী করে? না দিলে কী হয়?
3. Conditional routing — `add_conditional_edges`-এ router function কী ফেরে?
4. Checkpointer — `thread_id` কী কাজে? resume কীভাবে? W13-এর `Checkpointer`-এর সাথে তুলনা করুন।
5. Interrupt — `interrupt()` + `Command(resume=...)`; checkpointer কেন বাধ্যতামূলক?
6. `stream_mode` — messages vs updates vs values — কোনটা কোন UI-তে?
7. Subgraphs — multi-agent supervisor (W11)-এর সাথে মিলিয়ে?
8. Other frameworks — ২টা নাম + শক্তি; "কেন LangGraph বাছলেন" — ৩টা যুক্তি।
9. Framework portability — business logic কোথায় থাকবে? adapter কী?
10. MCP — host/client/server; tools/resources/prompts — পার্থক্য ও উদাহরণ?
11. stdio vs HTTP — কখন কোনটা? OAuth (remote)-এ কী role?
12. MCP safety — ৪টা defence (trusted/pinned, least privilege, path restriction, write approval/audit) — প্রতিটার এক লাইনের যুক্তি?
13. Path restriction — `safe_path` কীভাবে path traversal/symlink ঠেকায়?
14. A2A vs function call — এক লাইনে পার্থক্য? Agent card-এ কী থাকে?
15. Agent UI — streaming text + tool progress + approval button — LangGraph stream-এর কোন mode?

**১৫-এর মধ্যে ১১টা পারলে** সপ্তাহ ১৫-এ যান। কম হলে — বিশেষত **প্রশ্ন ২, ৪, ৫, ১২, ১৩** — আবার দেখে নিন, কারণ সপ্তাহ ১৫-এর multi-agent deeper (LangGraph subgraph — ৭), durable execution (checkpointer — ৪), HITL (interrupt — ৫), MCP multi-agent permission boundary (allowlist — ১২), security (path restriction — ১৩) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| StateGraph (state/node/edge) | ID Stage 6 "LangGraph deep dive" | 120D Day 31-37 |
| Nodes, edges, state (reducers) | ID Stage 6 "LangGraph deep dive" | 120D Day 31-37, W13 TypedDict পুনঃপ্রয়োগ |
| Conditional routing | ID Stage 6 "LangGraph deep dive" | W12 routing পুনঃপ্রয়োগ |
| Compile, invoke, stream | ID Stage 6 "LangGraph deep dive" | W7 SSE পুনঃপ্রয়োগ |
| Checkpointer (thread_id, resume) | ID Stage 6 "LangGraph deep dive: Checkpointers" | W13 checkpointer পুনঃপ্রয়োগ, 120D Day 31-37 |
| Interrupts (human approval) | ID Stage 6 "LangGraph deep dive: Interrupts" | W12 autonomy পুনঃপ্রয়োগ, 120D Day 31-37 (HITL) |
| Streaming (messages/updates/values) | ID Stage 6 "LangGraph deep dive: Streaming" | W7 SSE পুনঃপ্রয়োগ |
| Subgraphs | ID Stage 6 "LangGraph deep dive: subgraphs" | W11 supervisor পুনঃপ্রয়োগ, ID Stage 8 sub-agents (precursor, W15) |
| Other frameworks (OpenAI/Claude/Google/MS/CrewAI/LlamaIndex/Pydantic AI) | ID Stage 6 "The other major frameworks" | IND |
| Choosing a framework | ID Stage 6 "Choosing a framework" | IND |
| Staying portable | ID Stage 6 "Staying portable" | IND |
| MCP — hosts/clients/servers | ID Stage 7 "MCP: Hosts, clients and servers" | 120D Day 23, 38-41 |
| MCP — tools/resources/prompts | ID Stage 7 "MCP: Tools, resources and prompts" | W6 tool পুনঃপ্রয়োগ |
| MCP — stdio vs HTTP | ID Stage 7 "MCP: Local (stdio) vs remote (HTTP) servers" | W7 FastAPI পুনঃপ্রয়োগ |
| MCP — OAuth for remote servers | ID Stage 7 "MCP: OAuth for remote servers" | W8 JWT পুনঃপ্রয়োগ |
| MCP — ready-made servers | ID Stage 7 "MCP: Using ready-made servers" | W8/W9 পুনঃপ্রয়োগ |
| MCP — build your own server | ID Stage 7 build "Wrap your Stage 1 notes API as an MCP server" | W8 auth/DB পুনঃপ্রয়োগ |
| MCP safety — trusted servers, pinned versions | ID Stage 7 "MCP safety" | ID Stage 12 malicious MCP (precursor, W18) |
| MCP safety — least privilege, allowlist, permission boundary | ID Stage 7 "MCP safety: Least privilege" | 120D W14 "allowlist, permission boundary", ID Stage 8 multi-agent split (precursor, W15) |
| MCP safety — path restriction | 120D W14 "path restriction" | W6/W13 path safety পুনঃপ্রয়োগ, ID Stage 12 sandboxing (precursor, W18) |
| MCP safety — write approval + audit log | 120D W14 "write approval, audit log" | W6 read/write পুনঃপ্রয়োগ, ID Stage 12 audit (precursor, W18) |
| A2A — agent cards | ID Stage 7 "A2A: Agent cards" | 120D Day 23, 38-41 |
| A2A — tasks, messages, streaming | ID Stage 7 "A2A: Tasks, messages and streaming" | W7/W8/W11 পুনঃপ্রয়োগ |
| A2A vs function call | ID Stage 7 "When to use A2A vs a simple function call" | W6 tool পুনঃপ্রয়োগ |
| Agent UIs — streaming + tool progress + approval | ID Stage 7 "Agent user interfaces" | W7 SSE পুনঃপ্রয়োগ, W14 LangGraph stream পুনঃপ্রয়োগ |
| AG-UI, Vercel AI SDK, CopilotKit | ID Stage 7 "Agent user interfaces" | IND |
| AGENTS.md | ID Stage 7 "Other standards: AGENTS.md" | IND |
| OpenAPI → tools | ID Stage 7 "Other standards: Turning OpenAPI specs into tools" | W7 OpenAPI পুনঃপ্রয়োগ |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **LangGraph migration** — W6-এর loop → `StateGraph`, `AgentState` (TypedDict, reducers!), conditional routing, `checkpointer` (thread_id), `interrupt` (approval), `stream` (messages/updates) — Stage 6 exit checklistের "conditional routing + checkpointer + interrupt" এক graph-এ; (২) **MCP server + hardening** — W8-এর Notes API → FastMCP server (tools/resources/prompts; JWT); allowlist (per-agent/per-tool), `safe_path` (path traversal প্রতিরোধ), write approval, audit log — 120D W14-এর "allowlist, path restriction, write approval, audit log" সব; (৩) **A2A card + simple SSE UI** — agent card + `/a2a` endpoint; `/chat/stream` (LangGraph astream → SSE) + token stream + tool progress + approval। বাকি সব (দ্বিতীয় framework, OpenAPI→MCP, A2A streaming, full OAuth2) সপ্তাহ ১৫–১৬-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ১৫-এর multi-agent subgraphs (LangGraph), durable execution (checkpointer), HITL (interrupt), MCP permission boundary (allowlist), সপ্তাহ ১৬-এর deployment-এর ভিত্তি। আর **exit gate-এর ২, ৪, ৫, ১২, ১৩ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ১৫-এ যাবেন না।
