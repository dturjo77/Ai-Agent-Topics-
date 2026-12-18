# সপ্তাহ ১৫ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ১১-এর multi-agent mini আর সপ্তাহ ১৪-এর LangGraph subgraph/interrupt-কে **production-grade orchestration**-এ নেওয়া — ৭টা orchestration pattern-এর পূর্ণ মানচিত্র, **failure modes** (lost context, contradictions, loops/cost), **durable execution** (Temporal/LangGraph persistence/Step Functions, retries/idempotent steps), **HITL design** (approval points/timeouts, escalation, edit output), **specialized agents** (coding/browser/voice/document), আর **self-correction & guardrails** (output validation, retry with feedback, reflection loop, allowlist/denylist, fail-closed) — অর্থাৎ InterviewDuniya Stage 8 সম্পূর্ণ।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 8]** = InterviewDuniya "Multi-agent systems and orchestration", **[120D Day 24/26]** = Day 24 (Multi-Agent Basics) ও Day 26 (Self-Correction ও Guardrails), **[W11–W14]** = আগের সপ্তাহগুলোর পুনঃপ্রয়োগ, **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস (Temporal docs, Cognition, Why Multi-Agent Fail paper)।

> **সপ্তাহ ১৪-এর সাথে সংযোগ:** W14-এ LangGraph (StateGraph, checkpointer, interrupt, subgraph), MCP server (allowlist, write approval, audit), A2A — সব আছে। W15-এ সেগুলোই **multi-agent deeper**-এ: subgraph → hierarchical teams; interrupt → HITL design (timeouts + escalation); allowlist → permission boundary; checkpointer → durable execution।
>
> **সপ্তাহ ১৬-এর (Project Slot 3) জন্য প্রস্তুতি:** 120D-র W15–W16 Project 3 *"Secure Personal Knowledge Agent"* — W1+W2 (SQLite/CLI) + W13 (memory) + W14 (LangGraph/MCP/allowlist/approval) + W15 (durable/HITL/guardrails) — সব একসাথে। **W15-এর exit gate-এর সব টপিক Project 3-এ সরাসরি লাগবে।**
>
> **সতর্কতা — সবচেয়ে ভারী conceptual সপ্তাহ:** নতুন ৭টা orchestration pattern-এর মধ্যে ৪টা (router, sequential, hierarchical, group chat) নতুন; আর failure modes/durable/HITL/specialized/guardrails — ৫টা গুচ্ছ নতুন। সব করতে না পারলে priority: (১) failure modes + durable execution (W16-এর Project 3-এর قلب), (২) HITL design (approval points/timeouts/escalation), (৩) self-correction & guardrails (output validation + fail-closed)। **Specialized agents** — awareness + ১টা ছোট demo (coding agent সবচেয়ে সহজ); **group chat/swarm** — concept + ছোট implementation (W11/W14-এর supervisor/subgraph-এর সাথে তুলনা)।

---

## গুচ্ছ ১ — Multi-Agent Orchestration (৭টা pattern — পূর্ণ মানচিত্র)

> **নোট:** W11-এ supervisor, handoff, shared state, planner→executor (mini) দেখেছেন; W14-এ LangGraph subgraph। এখন **৭টা pattern-এর পূর্ণ মানচিত্র** — কোনটা কখন, 어떤 graph shape-এ (LangGraph-এ)।

### ১.১ Router (multi-agent সংস্করণ)

**কী শিখবেন:** W12-এর routing (single-agent, LLM classification → handler) — এখানে **multi-agent**: একটা central router LLM/function সিদ্ধান্ত নেয় কোন **agent** (নিজের goal/tools/loop) ডাকবে।
```python
# agents/registry.py — 3 specialized agents (W14-এর subgraph থেকে)
AGENTS = {
    "retriever_agent": retrieve_and_answer,          # W11 RAG
    "calculator_agent": calculator_agent_fn,
    "summarizer_agent": summarizer_agent_fn,
}

def router(task: str) -> str:
    """LLM-based router — structured output (W4 পুনঃপ্রয়োগ)."""
    raw = call_llm([
        {"role": "system", "content":
         "Choose the best agent for this task. "
         "Return JSON: {\"agent\": \"retriever_agent\"|\"calculator_agent\"|"
         "\"summarizer_agent\", \"reason\": str}"},
        {"role": "user", "content": task},
    ], json_mode=True, temperature=0)
    decision = json.loads(raw)
    if decision["agent"] not in AGENTS:
        return "retriever_agent"   # fallback — W12 routing পুনঃপ্রয়োগ
    return decision["agent"]

def run_router(task: str) -> dict:
    agent_name = router(task)
    result = AGENTS[agent_name](task)
    return {"agent": agent_name, "result": result}
```
**Router vs Supervisor (W11):** Router = **একবার** সিদ্ধান্ত (এক agent, এক call); Supervisor = **loop** — ফল দেখে পরের worker ঠিক করে। Router সহজ/সস্তা; supervisor dynamic multi-step।

**কেন:** ID Stage 8-এ **"Orchestration patterns: Router"** — সরাসরি; সপ্তাহ ১৪-এর LangGraph conditional edge — router-এর graph রূপ; সপ্তাহ ১৭-এর eval "routing accuracy" — সিদ্ধান্ত; সপ্তাহ ১৬-এর enterprise platform — "router agent → specialized agents"।

**যাচাই:** ২০টা task (৫ retriever, ৫ calculator, ৫ summarizer, ৫ mixed) → router accuracy? ভুল route → fallback? Latency/cost — router = ১× LLM call vs supervisor (multi)।

**সোর্স:** [ID Stage 8 — "Orchestration patterns: Router"] + [W12 routing পুনঃপ্রয়োগ]

---

### ১.২ Sequential Pipeline (multi-agent)

**কী শিখবেন:** W12-এর prompt chaining — এখানে **ভিন্ন agent** ধারাবাহিকভাবে: agent A → agent B → agent C (প্রত্যেকের নিজের tools/loop; একজনের output অন্যজনের input)।
```python
def sequential_pipeline(task: str) -> dict:
    # Agent 1: retrieval
    retrieved = retriever_agent(task)          # W11 RAG agent
    # Agent 2: analysis
    analysis = analyzer_agent(f"Analyze:\n{retrieved['answer']}")
    # Agent 3: summarization
    final = summarizer_agent(f"Summarize:\n{analysis}")
    return {"retrieved": retrieved, "analysis": analysis, "final": final}
```
**গুরুত্বপূর্ণ:**
- **Context handoff** — এজেন্ট থেকে এজেন্টে **summary** (পুরো output নয় — W11-এর handoff summary পুনঃপ্রয়োগ); total token বাড়ে।
- **Failure propagation** — Agent 1 fail → পুরো pipeline fail (W12 gate পুনঃপ্রয়োগ); মাঝে validation/gate।
- **LangGraph-এ:** `add_edge("retriever", "analyzer"); add_edge("analyzer", "summarizer")` — sequential edges; subgraph হিসেবে।

**কেন:** Stage 8 "Sequential pipeline"; W12 prompt chaining — multi-agent রূপ; সপ্তাহ ১৬-এর enterprise ingestion pipeline (parse → chunk → embed → index — ৪ এজেন্ট); সপ্তাহ ১৭-এর eval-এ "per-step failure analysis"।

**যাচাই:** ৩-এজেন্ট pipeline (retriever → analyzer → summarizer) — ২০টা task; মাঝে fail rate কত? Total latency vs single-agent? Context size (handoff summary না করলে)? 

**সোর্স:** [ID Stage 8 — "Orchestration patterns: Sequential pipeline"] + [W12 prompt chaining পুনঃপ্রয়োগ]

---

### ১.৩ Supervisor (recap + deeper — multi-worker with LangGraph)

**কী শিখবেন:** W11-এ supervisor mini (framework ছাড়া) — এখন **LangGraph-এ পূর্ণ**: supervisor node + worker subgraphs + conditional edge + checkpointer + max_steps/cost guard।
```python
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.sqlite import SqliteSaver

class SupervisorState(TypedDict):
    messages: Annotated[list, add_messages]
    next_worker: str
    worker_results: dict
    step: int
    cost_so_far: float

def supervisor_node(state: SupervisorState) -> dict:
    """Decide: which worker next or DONE."""
    raw = call_llm([
        {"role": "system", "content": SUPERVISOR_PROMPT},
        {"role": "user", "content": format_worker_results(state)},
    ], json_mode=True, temperature=0)
    decision = json.loads(raw)
    return {"next_worker": decision["worker"], "step": state["step"] + 1}

def route(state: SupervisorState) -> str:
    if state["step"] >= 8:
        return "give_up"
    if state["cost_so_far"] > 0.20:
        return "give_up"
    if state["next_worker"] == "DONE":
        return "finalize"
    return state["next_worker"]

g = StateGraph(SupervisorState)
g.add_node("supervisor", supervisor_node)
g.add_node("retriever_agent", retriever_app)      # W14-এর subgraph
g.add_node("calculator_agent", calculator_app)
g.add_node("finalize", finalize_node)
g.add_node("give_up", give_up_node)
g.set_entry_point("supervisor")
g.add_conditional_edges("supervisor", route, {
    "retriever_agent": "retriever_agent",
    "calculator_agent": "calculator_agent",
    "finalize": "finalize",
    "give_up": "give_up",
})
g.add_edge("retriever_agent", "supervisor")        # worker → supervisor (ফিরে)
g.add_edge("calculator_agent", "supervisor")
app = g.compile(checkpointer=SqliteSaver(...))
```
**W11-এর চেয়ে deeper:**
- **LangGraph-এ graph** — conditional edge + checkpointer + interrupt → approval (W14-এর পুনঃপ্রয়োগ)।
- **Guard:** `step >= 8` + `cost_so_far > 0.20` + **repeat detection** (একই worker-কে একই task — W6-এর পুনঃপ্রয়োগ)।
- **Worker-দের subgraph** — নিজেদের loop/state; supervisor-এর context-এ শুধু **summary** (context isolation — W14)।
- **Permission boundary (W14-এর allowlist):** supervisor সব worker ডাকতে পারে; worker একে অন্যকে নয়।

**কেন:** Stage 8 exit checklist: *"Supervisor system compared with a single-agent baseline on quality, cost and latency, with a written decision"* — সরাসরি এই গুচ্ছ; W14-এর LangGraph subgraph-এর ওপর; সপ্তাহ ১৭-এর eval "supervisor vs single-agent" — سند; সপ্তাহ ১৬-এর enterprise — multi-team supervisor।

**যাচাই:** Supervisor (retriever + calculator + summarizer) — ২০টা task: quality/cost/latency; single-agent (এক agent সব tools) — একই ২০টা task: তুলনা; **লিখিত সিদ্ধান্ত** (কোনটা বাছবেন, কেন)। W11-এর চেয়ে difference: LangGraph + checkpointer + interrupt (W14-এর পুনঃপ্রয়োগ)।

**সোর্স:** [ID Stage 8 — "Orchestration patterns: Supervisor"] + [ID Stage 8 exit checklist] + [W11/W14 পুনঃপ্রয়োগ]

---

### ১.৪ Hierarchical Teams (supervisor → supervisor → workers)

**কী শিখবেন:** বড় scale-এ supervisor-এর **স্তর** — top supervisor → team supervisor → worker। E.g.:
```
top_supervisor
  ├── research_team_supervisor
  │     ├── web_search_agent
  │     └── rag_agent
  ├── analysis_team_supervisor
  │     ├── calculator_agent
  │     └── code_agent
  └── writing_team_supervisor
        └── summarizer_agent
```
**LangGraph-এ:** top supervisor → subgraph (team supervisor + workers) → team supervisor-এর ফল top-এ ফেরে।
```python
# team = subgraph (W14)
research_team = StateGraph(ResearchTeamState)
research_team.add_node("research_supervisor", research_sup_node)
research_team.add_node("web_search_agent", web_search_app)
research_team.add_node("rag_agent", rag_app)
research_team.add_conditional_edges("research_supervisor", route_research, {
    "web_search_agent": "web_search_agent",
    "rag_agent": "rag_agent",
    "DONE": END,
})
research_team.add_edge("web_search_agent", "research_supervisor")
research_team.add_edge("rag_agent", "research_supervisor")
research_team_app = research_team.compile()

# top-level
top = StateGraph(TopState)
top.add_node("top_supervisor", top_sup_node)
top.add_node("research_team", research_team_app)   # subgraph = node
top.add_node("analysis_team", analysis_team_app)
top.add_node("writing_team", writing_team_app)
top.add_conditional_edges("top_supervisor", route_top, {
    "research_team": "research_team",
    "analysis_team": "analysis_team",
    "writing_team": "writing_team",
    "DONE": END,
})
top.add_edge("research_team", "top_supervisor")
...
```
**গুরুত্বপূর্ণ:**
- **Context isolation:** top supervisor team-এর ভেতরের step দেখে না — শুধু team-এর **summary** (W11-এর handoff summary; W14-এর subgraph state isolation)।
- **Cost explosion:** hierarchical = ৩–১৫× token (ID Stage 8-এর "Value justifies 3 to 15 times more tokens") — evidance-ভিত্তিক সিদ্ধান্ত।
- **Failure isolation:** একটা team fail → top supervisor অন্য team দিয়ে কাজ চালাতে পারে।

**কেন:** Stage 8-এ **"Hierarchical teams"** — সরাসরি; W11/W14-এর supervisor/subgraph-এর পরিণত রূপ; সপ্তাহ ১৬-এর enterprise platform — multi-team/multi-tenant hierarchy; সপ্তাহ ১৭-এর eval — hierarchy worth it?

**যাচাই:** ৩-team hierarchy (research/analysis/writing) — একটা task ("কোম্পানির Q3 রিপোর্ট বিশ্লেষণ করে সারাংশ") — top supervisor team ডাকে, team supervisor workers ডাকে, ফল top-এ ফেরে। Latency/cost — flat supervisor-এর সাথে তুলনা।

**সোর্স:** [ID Stage 8 — "Orchestration patterns: Hierarchical teams"] + [W14 subgraph পুনঃপ্রয়োগ]

---

### ১.৫ Handoffs (recap + deeper)

**কী শিখবেন:** W11-এ handoff mini (allowlist + summary + max_handoffs) — এখন **LangGraph-এ** এবং **production-grade**:
```python
# handoff = conditional edge + context summary
class HandoffState(TypedDict):
    messages: Annotated[list, add_messages]
    current_agent: str
    handoff_count: int
    handoff_summary: str         # W11-এর summary পুনঃপ্রয়োগ

def should_handoff(state: HandoffState) -> str:
    last = state["messages"][-1]
    if getattr(last, "handoff_to", None):
        target = last.handoff_to
        # allowlist check (W14-এর পুনঃপ্রয়োগ)
        if target not in ALLOWED_HANDOFFS[state["current_agent"]]:
            return "illegal_handoff"
        if state["handoff_count"] >= 4:
            return "max_handoffs_exceeded"
        return target
    return END

g = StateGraph(HandoffState)
g.add_node("triage", triage_agent)
g.add_node("billing", billing_agent)
g.add_node("tech", tech_agent)
g.add_node("illegal_handoff", illegal_node)
g.add_conditional_edges("triage", should_handoff, {
    "billing": "billing", "tech": "tech", "illegal_handoff": "illegal_handoff",
    END: END,
})
# billing থেকে ফিরে triage? allowlist অনুযায়ী
```
**W11-এর চেয়ে deeper:**
- **Handoff summary auto-generate** — LLM দিয়ে (W12 summarize পুনঃপ্রয়োগ); `state["handoff_summary"]` context-এ inject।
- **Allowlist + max_handoffs + audit log** (W14-এর MCP audit পুনঃপ্রয়োগ — কোন agent কোন agent-কে handoff করল)।
- **Ping-pong guard** — A→B→A→B — max_handoffs; same handoff pair repeat detect।
- **Recipient validation** — target agent-এর "capability check" (agent card-এর skills — W14-এর A2A পুনঃপ্রয়োগ)।

**কেন:** Stage 8-এ **"Handoffs"** — সরাসরি; সপ্তাহ ১৪-এর A2A (handoff-এর remote রূপ); সপ্তাহ ১৫-এর failure modes ("lost context in handoffs" — এই summary প্যাটার্নই প্রতিরোধ); সপ্তাহ ১৬-এর enterprise — multi-team handoff।

**যাচাই:** Triage → billing → triage (২ handoff); প্রতিটার পর summary আছে? Illegal handoff (allowlist-এর বাইরে) → deny + audit log; ping-pong → max_handoffs।

**সোর্স:** [ID Stage 8 — "Orchestration patterns: Handoffs"] + [W11 handoff পুনঃপ্রয়োগ] + [ID Stage 8 — "Lost context in handoffs" (precursor)]

---

### ১.৬ Group Chat / Swarm

**কী শিখবেন:** **Group chat** = একাধিক agent একই conversation-এ — প্রতিটা agent **অন্যদের message দেখে**, kto-speaks সিদ্ধান্ত (round-robin, LLM চয়েস, বা moderator)। **Swarm** = decentralized — handoff-এর মাধ্যমে agent থেকে agent (LangGraph-এ swarm = many-to-many conditional edges)।
```python
# group chat — moderator decides speaker
class GroupChatState(TypedDict):
    messages: Annotated[list, add_messages]
    round: int

def moderator(state: GroupChatState) -> str:
    """LLM decides next speaker: researcher | writer | critic | DONE"""
    raw = call_llm([
        {"role": "system", "content":
         "You are moderating a team (researcher, writer, critic). "
         "Based on the conversation, decide who speaks next or DONE. "
         "Return JSON: {\"next\": \"researcher\"|\"writer\"|\"critic\"|\"DONE\"}"},
        {"role": "user", "content": format_messages(state["messages"])},
    ], json_mode=True, temperature=0)
    return json.loads(raw)["next"]

def researcher_node(state): return {"messages": [llm.call_as("researcher", state)]}
def writer_node(state): return {"messages": [llm.call_as("writer", state)]}
def critic_node(state): return {"messages": [llm.call_as("critic", state)]}

g = StateGraph(GroupChatState)
g.add_node("researcher", researcher_node)
g.add_node("writer", writer_node)
g.add_node("critic", critic_node)
g.add_conditional_edges("researcher", moderator, {"writer": "writer", "critic": "critic", "DONE": END})
g.add_conditional_edges("writer", moderator, {"researcher": "researcher", "critic": "critic", "DONE": END})
g.add_conditional_edges("critic", moderator, {"researcher": "researcher", "writer": "writer", "DONE": END})
```
**Swarm (decentralized handoff):** প্রতিটা agent নিজে সিদ্ধান্ত নেয় কাকে handoff করবে (W11 handoff পুনঃপ্রয়োগ); এটা handoff-এর multi-party রূপ।
**কেন:** Stage 8-এ **"Group chat or swarm"** — সরাসরি; সপ্তাহ ১৫-এর failure modes ("agents contradicting each other" — group chat-এ common); সপ্তাহ ১৭-এর eval — group chat-এ convergence কত দ্রুত।
**সতর্কতা:**
- **Convergence:** moderator না থাকলে infinite loop; max_rounds (W6/W11-এর guard পুনঃপ্রয়োগ)।
- **Cost:** প্রতি round = ১ LLM call × N agents; ৩ agent × ৫ round = ১৫ call।
- **Contradictions:** critic vs writer — "conflicting" resolution (কোন message authorized?) — failure mode (গুচ্ছ ২.৩)।
- **Group chat সবচেয়ে দুর্বল pattern (কম ব্যবহার):** DAG/hierarchy সুস্পষ্ট হলে group chat অপ্রয়োজনীয়।

**যাচাই:** ৩ agent (researcher/writer/critic) — moderator সিদ্ধান্ত; ৫ round-এ converge? Contradiction (critic writer-কে ভুল বলছে) — কী করে? W11/W14-এর supervisor-এর সাথে তুলনা।

**সোর্স:** [ID Stage 8 — "Orchestration patterns: Group chat or swarm"] + [W11 handoff পুনঃপ্রয়োগ]

---

### ১.৭ Shared Blackboard (recap + deeper)

**কী শিখবেন:** W11-এর shared state (Pydantic, write permissions) — এখানে **multi-agent-এর blackboard pattern**: সব agent এক central structured state পড়ে/লেখে (message-পাসিং নয়)।
```python
from pydantic import BaseModel, Field
from typing import Any

class Blackboard(BaseModel):
    task: str
    facts: dict[str, Any] = Field(default_factory=dict)
    findings: list[dict] = Field(default_factory=list)
    decisions: list[dict] = Field(default_factory=list)
    open_questions: list[str] = Field(default_factory=list)
    owner_writes: dict[str, set[str]] = Field(default_factory=dict)  # per-agent allowed fields
    version: int = 0

class BlackboardStore:
    def __init__(self, path: Path):
        self.path = path
        self.board = Blackboard(task="")
    
    def read(self, agent: str) -> dict:
        return self.board.model_dump()          # সব agent পড়তে পারে
    
    def write(self, agent: str, updates: dict):
        # permission check — W11 পুনঃপ্রয়োগ
        allowed = self.board.owner_writes.get(agent, set())
        for field, val in updates.items():
            if field not in allowed and field != "findings":
                raise PermissionError(f"{agent} cannot write {field}")
        if "findings" in updates:
            self.board.findings.extend(updates["findings"])
        if "decisions" in updates:
            self.board.decisions.extend(updates["decisions"])
        self.board.version += 1
        self._save_atomic()                     # W2/W13 atomic write পুনঃপ্রয়োগ
    
    def _save_atomic(self):
        tmp = self.path.with_suffix(".tmp")
        tmp.write_text(self.board.model_dump_json(indent=2))
        tmp.replace(self.path)
```
**Blackboard vs Supervisor:**
- **Supervisor:** central LLM সিদ্ধান্ত নেয় (কেন্দ্রীয় নিয়ন্ত্রণ)।
- **Blackboard:** agents স্বাধীনভাবে board পড়ে/লেখে (কেন্দ্রীয় নিয়ন্ত্রণ নেই — "opportunistic" collaboration); কে কখন লিখবে — rule-based।
**উদাহরণ:** Research team — researcher facts লেখে, writer facts পড়ে draft লেখে, critic draft+facts পড়ে comment করে (findings-এ যোগ) — supervisor ছাড়াই।
**কেন:** Stage 8 "Shared blackboard"; W11 shared state পুনঃপ্রয়োগ; সপ্তাহ ১৫-এর failure mode "contradictions" (blackboard-এ conflict resolution — version + timestamp); সপ্তাহ ১৬-এর enterprise — "shared tool gateway" ধারণা।

**যাচাই:** ৩ agent (researcher/writer/critic) blackboard-এ লেখে/পড়ে — findings.md-এ সব; writer researcher-এর facts পায়; critic-এর comment writer দেখে? Version increment; atomic write — crash-এ corrupt নয়।

**সোর্স:** [ID Stage 8 — "Orchestration patterns: Shared blackboard"] + [W11 shared state পুনঃপ্রয়োগ]

---

### ১.৮ Orchestration Decision Framework (কোনটা কখন)

**কী শিখবেন:** ৭টা pattern — সিদ্ধান্তের নিয়ম:
| Pattern | Graph shape | কখন | খরচ |
|---|---|---|---|
| **Router** | 1 LLM → N branches | ভিন্ন input → ভিন্ন specialized agent (1 step) | কম |
| **Sequential** | Linear chain | Predetermined ধাপ, ভিন্ন agent | মাঝারি |
| **Supervisor** | Cycle (supervisor ↔ workers) | Dynamic multi-step, central decision | বেশি |
| **Hierarchical** | Nested subgraphs | বড় scale, team-based ownership | সবচেয়ে বেশি |
| **Handoff** | Decentralized conditional edges | Triage → specialist (phone transfer) | মাঝারি |
| **Group chat** | Many-to-many conditional | Iterative refinement, multi-perspective | বেশি |
| **Blackboard** | Shared state (no explicit edges) | Opportunistic collaboration | মাঝারি |

**নিয়ম (W12-এর "সবচেয়ে simple pattern যা কাজ করে" পুনঃপ্রয়োগ):** Router < Sequential < Handoff < Supervisor < Blackboard < Group chat < Hierarchical — **প্রায়শই simple-ই যথেষ্ট**। Multi-agent **ডিফল্ট নয়** — W11-এর ৬ শর্ত (independent subtasks, different tools/permissions, context overflow, different teams, value justifies 3-15×)।

**কেন:** ID Stage 8-এর সব orchestration pattern এক জায়গায়; সপ্তাহ ১৭-এর eval — pattern বদলে quality/cost/latency; সপ্তাহ ১৬-এর enterprise design review checklist ("orchestration pattern" — সরাসরি); Interview-এ "কেন supervisor, router নয়?" — এই table।

**যাচাই:** ৫টা task ("ছুটির প্রশ্ন", "৩ কোম্পানির দাম তুলনা", "Invoice extract", "Research + analysis + summary", "Multi-turn support chat") — প্রতিটার জন্য pattern + এক লাইনে যুক্তি।

**সোর্স:** [ID Stage 8 — "Orchestration patterns"] + [ID Stage 8 — "When to split into multiple agents"]

---

## গুচ্ছ ২ — When to Split & Failure Modes (multi-agent-এর বাস্তব বিপদ)

### ২.১ When to Split (deeper decision framework)

**কী শিখবেন:** W11-এ ৬ শর্ত দেখেছেন — এখন **deeper quantificação**:
- **Quantitative gates:** (ক) Single-agent baseline-এর quality কত? (খ) multi-agent-এ quality কত বাড়ল (%)? (গ) cost/latency কত বাড়ল (×)? **"Quality × 1.2, cost × 5" — worth it?**
- **Reversibility test:** "এক agent-এ করলে কী হয়?" — এক agent-এর context overflow? এক agent-এর tool permission অতি-প্রশস্ত? — **সুনির্দিষ্ট কারণ**।
- **Value justification (ID Stage 8):** multi-agent ≈ 3–15× token; evidance-ভিত্তিক সিদ্ধান্ত (eval দিয়ে)।
- **Cognition-র সতর্কতা:** *"Don't Build Multi-Agents"* — handoff-এ context হারায়; parallel subagents একে অপরের কাজের ওপর নির্ভর করতে পারে না; "single-threaded linear agent" প্রায়শই ভালো।
- **সিদ্ধান্তের লিখিত রূপ:** "Single-agent baseline: [quality X, cost Y, latency Z]. Multi-agent: [quality X', cost Y', latency Z']. Decision: [split/keep] — কারণ [...]।" — Stage 8 exit checklistে *"with a written decision"*।

**কেন:** ID Stage 8-এর "When to split into multiple agents" — ৬ শর্ত + quantitative; Stage 8 exit checklist: *"Supervisor system compared with a single-agent baseline on quality, cost and latency, with a written decision"* — সরাসরি; সপ্তাহ ১৭-এর eval "agent vs multi-agent decision"; সপ্তাহ ১৫-এর failure modes (কেন split করলে ভাঙে)।

**যাচাই:** আপনার W11/W14/W15-এর project-এ — single-agent vs supervisor (২০ task-এ quality/cost/latency) — লিখিত সিদ্ধান্ত। "কেন multi-agent" — evidance ছাড়া "দেখতে সুন্দর" — নয়।

**সোর্স:** [ID Stage 8 — "When to split into multiple agents"] + [ID Stage 8 exit checklist] + [ID Stage 8 — Cognition "Don't Build Multi-Agents"]

---

### ২.২ Failure Mode ১: Lost Context in Handoffs

**কী শিখবেন:** **সবচেয়ে কমন multi-agent failure** — agent A থেকে B-তে context হারায় (summary-তে গুরুত্বপূর্ণ তথ্য বাদ)।
**উদাহরণ:** Supervisor → retriever-কে "বার্ষিক ছুটি কত দিন, WITH effective date" — retriever শুধু "২১ দিন" ফেরে; supervisor-এর context-এ "effective date" নেই → final answer incomplete।
**কারণ:**
- **Summary lossy** (W13-এর Bug 20 পুনঃপ্রয়োগ) — handoff summary-তে key facts বাদ
- **Truncation** — worker-এর output truncate; supervisor পুরো দেখে না
- **Implicit assumptions** — "user চেয়েছিল বাংলায়" — supervisor জানে না (ভুলে গেছে)
- **Tool result large** — supervisor শুধু summary পায়, original নয়
**প্রতিরোধ:**
- **Structured handoff** — `{"task": ..., "required_fields": [...], "constraints": [...], "context_refs": [...]}` — چه তথ্য লাগবে স্পষ্ট
- **Key-facts preservation** (W13 পুনঃপ্রয়োগ) — `KeyFacts` structured state; handoff summary + facts দুটোই
- **Reference/pointer** — পুরো 결과 (file/DB) — worker লিখে রাখে, supervisor path পায় (W12 notes-to-files পুনঃপ্রয়োগ)
- **Eval:** handoff summary quality মাপা — "কত % handoff-এ সব required_fields আছে?"
- **Verification step:** supervisor result পেয়ে "সব required_fields আছে?" check

**কেন:** ID Stage 8 "How multi-agent systems fail: Lost context in handoffs" — সরাসরি; সপ্তাহ ১৫-এর failure modes — সবচেয়ে কমন; সপ্তাহ ১৭-এর eval "handoff quality" — metric; সপ্তাহ ১৬-এর enterprise — audit trail।

**যাচাই:** Supervisor → worker: handoff-এ "required_fields" — worker result-এ সব আছে? Handoff summary vs full result — ২০ task-এ quality তুলনা। "lost context" event — log-এ ধরা (required field missing)।

**সোর্স:** [ID Stage 8 — "How multi-agent systems fail: Lost context in handoffs"] + [W11/W13 পুনঃপ্রয়োগ]

---

### ২.৩ Failure Mode ২: Agents Contradicting Each Other

**কী শিখবেন:** দুই agent — বিপরীত উত্তর; কে "ঠিক"? **উদাহরণ:**
- Retriever: "ছুটি ২১ দিন"; Calculator: "২১ × ১২ = 252" — consistent; কিন্তু
- Retriever (document A): "২১ দিন"; Retriever (document B): "৩০ দিন" — document conflict
- Writer: "উত্তর A"; Critic: "না, B সঠিক" — agent conflict
**কারণ:**
- **Conflicting sources** — পুরোনো vs নতুন document (W10-এর freshness পুনঃপ্রয়োগ)
- **Different views** — agent-ভেদে ভিন্ন context/state
- **Hallucinations** — একজন বানিয়ে বলছে
- **No canonical source** — "কে সঠিক" — কোনো arbitrating authority নেই
**প্রতিরোধ:**
- **Freshness/authority metadata** — `updated_at`, `source_priority` (W10 পুনঃপ্রয়োগ) — retrieval-এ latest/high-authority
- **Conflict flagging** — দুই agent-এর ফল মিলছে না — supervisor-কে জানানো (silent override নয়)
- **Human escalation** — high-stakes conflict → escalate (গুচ্ছ ৪.২)
- **Authoritative source rule** — "company policy document > employee note" — system prompt-এ
- **Voting** — W12-এর parallelization voting পুনঃপ্রয়োগ (৩ agent → majority)
- **Citation check** — প্রতিটা দাবির সোর্স আছে কি না (W9/W10 পুনঃপ্রয়োগ)

**কেন:** ID Stage 8 — "Agents contradicting each other" — সরাসরি; সপ্তাহ ১৫-এর group chat/common; সপ্তাহ ১৭-এর eval "consistency" (multi-agent result consistent?); সপ্তাহ ১৬-এর enterprise — conflicting sources handle (policy vs email)।

**যাচাই:** দুই retriever (fresh vs stale doc) — conflict; freshness filter এড়াল? Conflict flag — supervisor-কে জানায়? "Conflict detected" → escalate (human) — high-stakes।

**সোর্স:** [ID Stage 8 — "How multi-agent systems fail: Agents contradicting each other"] + [W10 freshness পুনঃপ্রয়োগ]

---

### ২.৪ Failure Mode ৩: Infinite Loops & Cost Blowups

**কী শিখবেন:** W6-এর max_steps/max_cost-এর পুনঃপ্রয়োগ — multi-agent-এ **কঠিন কারণ:**
- **Supervisor → worker → supervisor → ...** — supervisor চায় "আরো একবার" (worker result-এ সন্তুষ্ট নয় — "আরো বিস্তারিত", "আরো সোর্স") — infinite refinement।
- **Handoff ping-pong** — A→B→A→B; "আমি পারছি না, তুমি দেখো"।
- **Group chat** — moderator "DONE" না বলা পর্যন্ত চলতেই থাকে।
- **Cost compounding:** multi-agent = 3–15× token; infinite loop = unbounded।
**প্রতিরোধ:**
- **Global max_steps** — supervisor-এর বাইরে (graph-এ) — total steps limit
- **Global max_cost** — সব agent-এর cost যোগ; এক জায়গায় (checkpoint state-এ `cost_so_far`)
- **Repeat detection** — একই (worker, task) দুইবার → escalate/stop (W6-এর পুনঃপ্রয়োগ)
- **Timeout** — wall-clock timeout পুরো task-এ (W7-এর async timeout পুনঃপ্রয়োগ)
- **Step-level budget:** supervisor-এর "আরো একবার" চাওয়ার حق সীমিত — `max_refinements: 2`
- **Alert:** cost spike — log/alert (W17-এর observability precursor)
- **Graceful degradation:** budget শেষ — best-effort উত্তর (W19-এর "degraded modes" precursor)

**কেন:** ID Stage 8 — "Infinite loops and cost blowups" — সরাসরি; Stage 8 exit checklist: *"Loop guard that stops a runaway agent"* — সরাসরি; সপ্তাহ ৬-এর max_steps/max_cost পুনঃপ্রয়োগ; সপ্তাহ ১৭-এর alerts "cost spikes and runaway loops" (ID Stage 10); সপ্তাহ ১৮-এর "denial of wallet"; সপ্তাহ ১৯-এর cost.

**যাচাই:** Mock LLM: supervisor "আরো একবার" বারবার বলছে — global max_steps-এ থামে? Cost `cost_so_far > limit` → "give_up" node? Repeat detection — একই (worker, task) ২বার → stop। ২分钟内で থামা (wall-clock timeout)।

**সোর্স:** [ID Stage 8 — "How multi-agent systems fail: Infinite loops and cost blowups"] + [ID Stage 8 exit checklist] + [W6 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৩ — Durable Execution (long jobs survive crashes)

### ৩.১ Temporal / LangGraph Persistence / Step Functions

**কী শিখবেন:** W13-এর checkpoint (atomic save/load) + W14-এর LangGraph checkpointer — এখন **durable execution**-এর পূর্ণ চিত্র:
- **LangGraph persistence** — checkpointer (SqliteSaver/PostgresSaver) — প্রতি node-এ state snapshot; crash → resume; **thread_id** দিয়ে identify। W14-এর পুনঃপ্রয়োগ — multi-agent supervisor-এ।
- **Temporal** — dedicated durable execution engine — workflow = code, activity = side effect; automatic retries; history replay; "code as workflow"।
- **AWS Step Functions** — serverless state machine — state transitions; retries; long-running (মিনিট থেকে দিন); AWS ecosystem।
- **কখন কোনটা:** LangGraph = agent-native (Python, LangGraph-এর সাথে tight); Temporal = "workflows everywhere" (service orchestration, long-running); Step Functions = AWS-centric, serverless।
**মূল ধারণা (তিনটেই একই):**
- **Workflow = deterministic orchestration** (আপনার কোড) — ধাপের ক্রম, retries, timeouts
- **Activity = side effect** (LLM call, DB write, email) — retryable, idempotent
- **History = event log** — crash হলে replay (activity ইতিমধ্যে সফল হলে repeat নয়)
- **State persist** — প্রতিটা step-এর পরে; resume 가능

```python
# LangGraph durable execution — supervisor + checkpointer (W14 পুনঃপ্রয়োগ)
from langgraph.checkpoint.postgres import PostgresSaver    # W8 PostgreSQL পুনঃপ্রয়োগ

checkpointer = PostgresSaver.from_conn_string(settings.DATABASE_URL)
app = supervisor_graph.compile(checkpointer=checkpointer)

# crash → resume (same thread_id)
config = {"configurable": {"thread_id": f"task-{task_id}"}}
try:
    app.invoke({"messages": [...], "task": task}, config)
except Exception as e:
    # crashed — state checkpoint-এ আছে
    # resume:
    app.invoke(None, config)        # শেষ checkpoint থেকে চালু
```
**কেন:** ID Stage 8-এ **"Durable execution: Temporal, LangGraph persistence, AWS Step Functions"** — সরাসরি; W13/W14-এর checkpointer পুনঃপ্রয়োগ; সপ্তাহ ১৫-এর HITL (long-running + approval); সপ্তাহ ১৭-এর "Slow and flaky, simplified" (ID Stage 10 Q47); সপ্তাহ ১৬-এর enterprise deployment (long-running jobs); সপ্তাহ ১৯-এর reliability (graceful degradation)।

**যাচাই:** LangGraph supervisor — crash (exception mid-flow) → resume (same thread_id) — complete? Temporal hello-world (ঐচ্ছিক) — "workflow + activity" basic। Step Functions concept — কখন কোনটা (table)।

**সোর্স:** [ID Stage 8 — "Durable execution"] + [W13/W14 checkpointer পুনঃপ্রয়োগ]

---

### ৩.২ Retries & Idempotent Steps

**কী শিখবেন:** Durable execution-এর القلب — **retries + idempotency**:
- **Retryable errors:** transient (network, 429, 503, timeout) — retry with backoff (W3 পুনঃপ্রয়োগ); **non-retryable:** validation, business error, auth — fail (escalate)।
- **Idempotency:** activity একবারের বেশি চালালেও ফল একই। **কীভাবে:**
  - **Idempotency key:** activity-র argument-এ unique key (e.g., `task_id:step_id`); server/DB check — "ইতিমধ্যে হয়েছে?" → return existing result
  - **Read/write separation** (W6 পুনঃপ্রয়োগ) — read: always safe retry; write: idempotent design (`upsert` not `insert`, `set_status` not `append_log`)
  - **Activity result persist** — checkpoint-এ "step 완료" — replay-এ skip
```python
# idempotent write tool
def send_email_idempotent(to: str, subject: str, body: str, idempotency_key: str) -> dict:
    if cache.exists(f"email_sent:{idempotency_key}"):
        return cache.get(f"email_sent:{idempotency_key}")   # already sent — return cached
    result = email_provider.send(to, subject, body)
    cache.set(f"email_sent:{idempotency_key}", result, ex=86400)  # 24h
    return result

# LangGraph activity
def email_node(state):
    key = f"{state['task_id']}:send_email"
    result = send_email_idempotent(
        to=state["recipient"], subject=state["subject"], body=state["body"],
        idempotency_key=key,
    )
    return {"email_result": result}
```
**কেন:** ID Stage 8 "Retries and idempotent steps" — সরাসরি; সপ্তাহ ৬-এর read/write separation পুনঃপ্রয়োগ; সপ্তাহ ১৫-এর HITL (approval → resume → email send — একবারই); সপ্তাহ ১৮-এর "side effects" (eval-এ); সপ্তাহ ১৬-এর enterprise reliability।

**যাচাই:** Mock crash after email sent → resume → email আবার পাঠায় না (cache hit)? Retryable vs non-retryable error classification — correct? Idempotency key = `task_id:step_id` — সঠিক।

**সোর্স:** [ID Stage 8 — "Durable execution: Retries and idempotent steps"] + [W3/W6 পুনঃপ্রয়োগ]

---

### ৩.৩ Replay & Recovery (event history)

**কী শিখবেন:** **Replay** = crash-এর পরে checkpoint/history থেকে step-by-step পুনরায় চালানো — **activity ইতিমধ্যে সফল হলে repeat নয়** (result checkpoint থেকে নেওয়া)।
```python
# LangGraph checkpointer-এ history
history = list(app.get_state_history(config))      # সব checkpoint (newest first)
for cp in history:
    print(cp.values.get("step"), cp.values.get("done"))
# crash → resume:
app.invoke(None, config)                          # শেষ checkpoint থেকে চালু
```
**Recovery:**
- **Deterministic workflow code** — replay-এ একই পথ; غیر-নির্ধারিত জিনিস (datetime, random) checkpoint-এ store (Temporal এটা করে)
- **Side effects** — activity (idempotent) — replay-এ "ইতিমধ্যে হয়েছে" → skip
- **Partial failure** — multi-agent-এ এক worker fail — supervisor অন্য worker/alternative পথে চালিয়ে যেতে পারে (graceful degradation)
- **Time-travel debugging:** `get_state_history` — পুরোনো checkpoint থেকে replay (fix করে আবার চালানো)

**কেন:** ID Stage 8 "Durable execution" — সরাসরি; সপ্তাহ ১৭-এর eval "resume/crash recovery" — metric; সপ্তাহ ১৬-এর enterprise — incident recovery; সপ্তাহ ১৫-এর "multi-agent fail" — partial recovery।

**যাচাই:** Checkpoint history (৫+ checkpoint) — get_state_history-এ দেখা? Crash at step 4 → resume → step 5 থেকে; step ১–৪ repeat হয়নি; time-travel — পুরোনো checkpoint থেকে replay করে ভিন্ন input এ চালানো।

**সোর্স:** [ID Stage 8 — "Durable execution"] + [W14 checkpointer পুনঃপ্রয়োগ]

---

## গুচ্ছ ৪ — Human-in-the-Loop (HITL) Design

### ৪.১ Approval Points & Timeouts

**কী শিখবেন:** W12-এর autonomy level 2 (approval gate) + W14-এর LangGraph interrupt — এখন **production-grade HITL**:
- **কোথায় approval point বসাবেন:** irreversible actions (send, delete, pay), cost threshold (e.g., >$100), policy-নির্ধারিত (refund >$50 — Stage 4 interview Q), external-facing (email/post), high-risk (security/policy)।
- **কতগুলো approval:** বেশি = approval fatigue (user অসন্তুষ্ট); কম = lack of control। **"Critical path-এ approval, routine-এ autonomy"** (W12-এর ৪ স্তরের মিশ্রণ)।
- **Timeout:** approval request-এ **deadline** — না এলে কী? **Fail-closed** (কিছু করো না — safe) বনাম **fail-open** (চালিয়ে যাও — risky)। **Default: fail-closed** (security)।
```python
# LangGraph-এ HITL with timeout (W14 interrupt পুনঃপ্রয়োগ + W7 timeout পুনঃপ্রয়োগ)
from langgraph.types import interrupt, Command
from datetime import datetime, timedelta

class HITLState(TypedDict):
    messages: Annotated[list, add_messages]
    pending_action: dict | None
    approval_deadline: str            # ISO timestamp
    approval_decision: dict | None

def approval_node(state: HITLState) -> dict:
    action = state["pending_action"]
    if not action:
        return {}
    # deadline check
    if state.get("approval_deadline") and datetime.fromisoformat(state["approval_deadline"]) < datetime.now(timezone.utc):
        return {"approval_decision": {"approved": False, "reason": "timeout"},
                "messages": [{"role": "system", "content": "Approval timed out — action not executed."}]}
    # interrupt — human decision-এর জন্য থামো
    decision = interrupt({
        "type": "approval",
        "action": action,
        "deadline": state.get("approval_deadline"),
        "timeout_behavior": "fail_closed",
    })
    return {"approval_decision": decision}

def execute_if_approved(state: HITLState) -> dict:
    d = state["approval_decision"]
    if d and d["approved"]:
        result = execute_tool(state["pending_action"]["tool"], state["pending_action"]["args"])
        audit_log("approved_action", action=state["pending_action"], result=result, user=d.get("approved_by"))
        return {"messages": [tool_result_msg(result)], "pending_action": None}
    audit_log("denied_action", action=state["pending_action"], reason=d.get("reason", "denied"))
    return {"messages": [{"role": "system", "content": "Action denied."}], "pending_action": None}
```
**Timeout enforcement:** LangGraph interrupt-এ built-in timeout নেই — **deadline state-এ** রাখতে হয় + resume-এ check; বা external scheduler (cron/background — W8 worker পুনঃপ্রয়োগ)।
**কেন:** ID Stage 8 — "Human-in-the-loop design: Approval points and timeouts" — সরাসরি; W12-এর autonomy পুনঃপ্রয়োগ; W14-এর interrupt পুনঃপ্রয়োগ; সপ্তাহ ১৭-এর eval "escalation rate" — metric; সপ্তাহ ১৮-এর "approval for irreversible actions" (ID Stage 12)।

**যাচাই:** Write action → interrupt; approve → executed + audit; deny → not executed + audit; **timeout** → mock deadline পার — fail-closed (কিছু হয়নি)। 

**সোর্স:** [ID Stage 8 — "Human-in-the-loop design: Approval points and timeouts"] + [W12/W14 পুনঃপ্রয়োগ]

---

### ৪.২ Escalation with Full Context

**কী শিখবেন:** Agent আটকে গেলে (unsolvable, low confidence, policy conflict, cost limit) — **মানুষের কাছে escalate** — সাথে **full context**:
```python
def should_escalate(state) -> bool:
    return (
        state.get("confidence", 1.0) < 0.6 or              # low confidence
        state.get("policy_conflict", False) or             # conflicting sources
        state.get("cost_so_far", 0) > 0.18 or              # budget nearly exhausted
        state.get("retry_count", 0) >= 3 or                # persistent failure
        state.get("user_requested_human", False)           # user asked
    )

def escalate(state) -> dict:
    escalation = {
        "reason": determine_reason(state),                 # "low_confidence"|"cost"|...
        "task": state["task"],
        "attempts": state.get("attempts", []),             # what was tried
        "context": {                                       # full context
            "messages": state["messages"][-6:],            # recent history
            "retrieved_docs": state.get("retrieved", [])[:3],
            "tool_results": state.get("tool_results", {}),
            "cost_so_far": state["cost_so_far"],
            "agent_path": state.get("agent_path", []),
        },
        "suggested_next_action": "human_decision",
        "deadline": (now() + timedelta(hours=1)).isoformat(),
    }
    # routed to human queue (ticket/email/Slack — W14 MCP পুনঃপ্রয়োগ)
    notify_human(escalation)
    audit_log("escalated", escalation=escalation)
    return {"escalated": True, "escalation_id": ticket_id(), "status": "awaiting_human"}
```
**Full context মানে:**
- **কী চেষ্টা করা হয়েছে** — attempts/traces
- **কী তথ্য পাওয়া গেছে** — retrieved docs, tool results
- **কেন আটকে গেছে** — error/conflict/limit
- **কী সিদ্ধান্ত দরকার** — specific question
- **না থাকবে:** secret/PII (W18-এর precursor)।
**Human feedback loop:** human decision → agent resume (W14 interrupt পুনঃপ্রয়োগ) → audit log।
**কেন:** ID Stage 8 "Escalation with full context" — সরাসরি; সপ্তাহ ১৭-এর eval "escalation rate" (কত % escalate হয় — কম হলে under-confident, বেশি হলে ক্ষমতা কম); সপ্তাহ ১৬-এর enterprise — support ticketing/ServiceNow (W14 A2A); সপ্তাহ ১২-এর autonomy-র level 2+।

**যাচাই:** Mock low-confidence → escalate → escalation object-এ full context (attempts/retrieved/cost) আছে? Human decision → resume? ২০ task-এ escalation rate?

**সোর্স:** [ID Stage 8 — "Human-in-the-loop design: Escalation with full context"] + [W14 interrupt পুনঃপ্রয়োগ]

---

### ৪.৩ Letting People Edit Agent Output

**কী শিখবেন:** Human-in-the-loop **শুধু approve/deny নয়** — human **output edit** করতে পারে (before send/publish):
```python
# LangGraph-এ edit pattern — interrupt → human edit → resume with edited value
def review_and_edit_node(state: HITLState) -> dict:
    draft = state["draft"]
    edited = interrupt({
        "type": "edit",
        "draft": draft,
        "message": "Review and edit before sending. Return {edited_text: str}.",
    })
    return {"final_text": edited["edited_text"]}

def send_node(state: HITLState) -> dict:
    # final_text = human-approved edit
    result = send_email_idempotent(..., body=state["final_text"], ...)
    return {"messages": [tool_result_msg(result)]}
```
**Edit-এর প্রকার:**
- **Approve as-is:** `edited_text = draft`
- **Edit field:** partial correction (e.g., পরিবর্তন "Dear Sir" → "Dear Mr. Rahim")
- **Rewrite:** পুরো নতুন text (human domain knowledge)
- **Reject + redirect:** "এই পথে নয় — retry with instruction X" (W14 resume-এ feedback)
**Audit:** draft + edited + who edited — audit log (compliance — গুচ্ছ ৩.২ পুনঃপ্রয়োগ)।
**কেন:** ID Stage 8 "Letting people edit agent output" — সরাসরি; সপ্তাহ ১৭-এর eval "human edit delta" (human কত edit করে — "agent quality" metric); সপ্তাহ ১৬-এর enterprise — legal/compliance review; সপ্তাহ ১২-এর autonomy — "act and notify"-তে human override।

**যাচাই:** Draft → interrupt → human edit (changed text) → send — final text = human-edited; audit log-এ draft vs edited; "reject with feedback" → agent revise (W4/W12 পুনঃপ্রয়োগ)।

**সোর্স:** [ID Stage 8 — "Human-in-the-loop design: Letting people edit agent output"] + [W14 interrupt পুনঃপ্রয়োগ]

---

## গুচ্ছ ৫ — Specialized Agents Tour (কী আছে, কখন লাগে)

> **নোট:** এই গুচ্ছ **awareness + ১টা ছোট demo** — প্রতিটার পূর্ণ বাস্তবায়ন নয়। Coding agent সবচেয়ে সহজ (W14-এর MCP + W15-এর sandbox-এর পুনঃপ্রয়োগ)।

### ৫.১ Coding Agents — Sandboxes, Tests, Pull Requests

**কী শিখবেন:** Coding agent = LLM + code tools (read/write file, run tests, git) + loop — **maintenance**: ছোট ticket → PR।
**মূল উপাদান (ID Stage 8):**
- **Sandboxes:** code execution → isolated (Docker container, gVisor, Firecracker, E2B) — W14-এর path restriction + W18-এর sandboxing precursor; **network-less** (ইন্টারনেট access নেই — security)।
- **Tests:** agent নিজে test চালায় (pytest — W1 পুনঃপ্রয়োগ); pass না হলে iterate; **test pass = success criteria** (deterministic verification)।
- **Pull Requests:** agent branch বানায়, commit করে, PR খোলে (W1 Git পুনঃপ্রয়োগ); **human review** = final gate (HITL — গুচ্ছ ৪)।
- **AGENTS.md** (W14 পুনঃপ্রয়োগ) — repo instructions।
**কেন:** ID Stage 8 "Specialised agents tour: Coding agents" — সরাসরি; সপ্তাহ ১৭-এর eval "code agent — test pass rate" (ID Stage 9-এ "SWE-bench" — public benchmark); সপ্তাহ ১৮-এর "sandboxes for code execution" (ID Stage 12); সপ্তাহ ১৬-এর enterprise — maintenance coding agent (120D case study 7 — Coding agent for maintenance)।

**যাচাই:** ছোট coding agent — "fix this bug" (একটা simple test fail করা function) — read file → edit → run pytest → pass? → branch + commit (PR প্রস্তুত)। **Network-less sandbox** — "এই code-টা network call করে" — deny।

**সোর্স:** [ID Stage 8 — "Specialised agents tour: Coding agents"] + [W1/W14 পুনঃপ্রয়োগ] + [ID Stage 12 — sandboxes (precursor, W18)]

---

### ৫.২ Browser & Computer-Use Agents — only when no API

**কী শিখবেন:** **Browser/computer-use agent** = browser/desktop GUI চালায় (click, type, screenshot) — **শেষ বিকল্প** (ID Stage 8: *"only when there is no API"*)।
**কেন "শেষ বিকল্প":**
- **ধীর, ভঙ্গুর** — UI বদলালে agent ভাঙে; captcha/anti-bot
- **নিরাপত্তা:** agent যা দেখে (web page) — prompt injection (W18); browser-এ credential
- **খরচ:** screenshot → vision model → slow/expensive
**কখন ব্যবহার (তবু):**
- Legacy system — API নেই; GUI-only (পুরোনো ERP, government portal)
- Manual workflow — "প্রতিদিন সকালে এই site থেকে report download"
- **API থাকলে API** — "API → MCP server → agent" (W14 পুনঃপ্রয়োগ) — browser নয়।
**এই সপ্তাহে:** concept + ১টা স্কেচ (Playwright-স্টাইল pseudocode — বাস্তব browser চালানো নয়)।
```python
# concept — browser agent loop (pseudocode)
async def browser_agent(task: str):
    page = await open_browser()                 # Playwright/Selenium
    for step in range(max_steps):
        screenshot = await page.screenshot()
        decision = await llm_vision(
            f"Task: {task}\nCurrent page. Next action?",
            screenshot,
        )  # {"action": "click"|"type"|"goto"|"done", "selector": ..., "value": ...}
        await execute_browser_action(page, decision)
        if decision["action"] == "done":
            break
```
**কেন:** ID Stage 8 "Browser and computer-use agents: only when there is no API" — সরাসরি; সপ্তাহ ১৬-এর enterprise "legacy via APIs, events, file drops, **RPA as a last resort**" (ID Stage 11); সপ্তাহ ১৮-এর browser agent security (prompt injection via webpage — W18-এর "lethal trifecta")।

**যাচাই:** "কখন browser agent, কখন API" — ৩টা ক্ষেত্র; browser agent-এর ৩টা ঝুঁকি (ভঙ্গুর/ধীর/injection); "API → MCP" — alternative।

**সোর্স:** [ID Stage 8 — "Specialised agents tour: Browser and computer-use agents"] + [W14/W18 পুনঃপ্রয়োগ]

---

### ৫.৩ Voice Agents — STT → LLM → TTS → realtime, sub-second latency

**কী শিখবেন:** Voice agent = **speech-to-text (STT) → LLM → text-to-speech (TTS)** — ফোন/voice-এ کتابি interaction।
**পাইপলাইন:**
```
User audio → STT (Whisper/Deepgram/Google STT) → text → LLM (dialog) → response text → TTS (ElevenLabs/Azure/Google) → audio → user
```
**কঠিন অংশ (ID Stage 8: "sub-second latency"):**
- **Latency budget:** < ১ সেকেন্ড end-to-end (মানুষ ১.৫s+ অপেক্ষা অস্বস্তিকর) — STT + LLM + TTS 합쳐।
- **Realtime APIs:** streaming STT + streaming LLM + streaming TTS (W7/W14-এর streaming পুনঃপ্রয়োগ) — প্রথম partial result দ্রুত।
- **Interruption:** user মাঝপথে কথা বললে agent থামা (barge-in)।
- **Turn-taking:** VAD (voice activity detection) — কখন user শেষ করল।
- **Hallucination/errors:** STT ভুল (সংখ্যা, নাম) — confirmation ("আপনি ২১ দিন বললেন, ঠিক?")।
**এই সপ্তাহে:** concept + ১টা ছোট demo (ঐচ্ছিক — STT/TTS API + W3/W7-এর LLM — end-to-end ১টা turn, sub-second নয় তবে pipeline কাজ করে)।
**কেন:** ID Stage 8 "Voice agents: speech-to-text, LLM, text-to-speech, realtime APIs, sub-second latency" — সরাসরি; সপ্তাহ ১৬-এর enterprise — clinic voice receptionist (120D case study 5); সপ্তাহ ১৭-এর eval "latency p95" — voice-এ সবচেয়ে critical।

**যাচাই:** Voice pipeline diagram (STT→LLM→TTS) — ১ turn demo (ঐচ্ছিক); "latency budget" — কোন ধাপে কত ms? Interruption/barge-in — কীভাবে?

**সোর্স:** [ID Stage 8 — "Specialised agents tour: Voice agents"] + [120D case study 5 (precursor, W16)]

---

### ৫.৪ Document-Processing Agents

**কী শিখবেন:** W8/W9/W10-এর RAG + W4/W5-এর structured output — এর **document-processing agent**:
- **Ingest:** PDF/HTML/OCR (W8 পুনঃপ্রয়োগ) — parse → chunk → embed
- **Extract:** invoice/contract → Pydantic structured output (W4/W5 পুনঃপ্রয়োগ)
- **Validate:** schema + business rules (total matches items — W5 পুনঃপ্রয়োগ)
- **Route:** classify (invoice/contract/report) → appropriate handler (W12 routing পুনঃপ্রয়োগ)
- **Long-running:** ingestion = background worker (W8 queue পুনঃপ্রয়োগ); durable execution (গুচ্ছ ৩)।
**উদাহরণ:** "Invoice inbox" — প্রতিদিন ১০০ invoice আসে → agent: classify → extract → validate → DB → (low confidence → escalate — গুচ্ছ ৪.২)।
**কেন:** ID Stage 8 "Specialised agents tour: Document-processing agents" — সরাসরি; W8/W9/W10-এর পুনঃপ্রয়োগ; সপ্তাহ ১৬-এর enterprise — insurance claims (120D case study 8 — claims triage); সপ্তাহ ১৭-এর eval "document extraction accuracy"।

**যাচাই:** আপনার W5 invoice extractor + W8 ingest + W10 eval — "document-processing agent" হিসেবে চিহ্নিতকরণ; long-running (worker) — 100 invoice batch; low-confidence → escalate।

**সোর্স:** [ID Stage 8 — "Specialised agents tour: Document-processing agents"] + [W4/W5/W8/W10 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৬ — Self-Correction & Guardrails (120D Day 26)

### ৬.১ Output Validation (before sending/executing)

**কী শিখবেন:** Agent-এর ফল **user-কে দেওয়া/action চালানোর আগে** যাচাই — **स्तर:**
- **Schema validation:** Pydantic (W4/W5 পুনঃপ্রয়োগ) — `model_validate_json`; structured output invalid → retry (W4-এর পুনঃপ্রয়োগ)।
- **Business-rule validation:** "total = sum(items)" (W5-এর validator পুনঃপ্রয়োগ); "refund <= policy cap"; "date in future"।
- **Citation validation:** W9-এর `format_citations` — hallucinated `[n]` drop; uncited claim flag।
- **Safety validation:** PII redaction; profanity; policy violation (e.g., "রাজনৈতিক পরামর্শ" — domain-নির্দিষ্ট)।
- **Format validation:** JSON/Markdown/HTML — যেটা ক্লায়েন্ট চায়।
```python
def validate_output(output: dict, expected_schema: type[BaseModel]) -> tuple[bool, str]:
    # 1) schema
    try:
        expected_schema.model_validate_json(json.dumps(output))
    except ValidationError as e:
        return False, f"schema: {e}"
    # 2) citations (W9 পুনঃপ্রয়োগ)
    if "citations" in output:
        for c in output["citations"]:
            if not valid_source(c):
                return False, f"citation: {c} not in retrieved"
    # 3) business rule
    if "refund_amount" in output and output["refund_amount"] > 5000:
        return False, "refund exceeds cap"
    # 4) PII/safety (W18 precursor)
    if contains_pii(output.get("answer", "")):
        return False, "PII detected in output"
    return True, "ok"

def output_node(state) -> dict:
    ok, reason = validate_output(state["draft"], AgentOutput)
    if ok:
        return {"final_output": state["draft"], "validated": True}
    # retry with feedback (গুচ্ছ ৬.২)
    return {"validation_error": reason, "retry_needed": True}
```
**কেন:** ID Stage 8-এর exit checklist: *"Write actions blocked by a policy engine outside the prompt"*; 120D Day 26 "Output validation"; সপ্তাহ ১৭-এর eval "side effects — did the right record change?" (ID Stage 9); সপ্তাহ ১৮-এর "guardrails" + "PII redaction"; সপ্তাহ ১৬-এর enterprise compliance।

**যাচাই:** Invalid output (schema violation, hallucinated citation, refund > cap) → caught? Retry with feedback (৬.২) → fix? Valid output → proceed। "Policy engine outside the prompt" — code-এ validation, prompt-এ নয়।

**সোর্স:** [120D Day 26 — "Output validation"] + [ID Stage 8 exit checklist] + [W4/W5/W9 পুনঃপ্রয়োগ]

---

### ৬.২ Retry with Feedback

**কী শিখবেন:** Validation fail → agent-কে **error message সহ** retry (W4-এর `extract_with_repair` পুনঃপ্রয়োগ — এখন generalizado):
```python
def retry_with_feedback(state, validation_error: str, max_retries: int = 3) -> dict:
    if state.get("retry_count", 0) >= max_retries:
        return {"escalate": True, "reason": f"max_retries: {validation_error}"}
    messages = state["messages"] + [
        {"role": "assistant", "content": json.dumps(state["draft"])},
        {"role": "user", "content":
         f"Your output failed validation: {validation_error}\n"
         f"Fix and return valid output."},
    ]
    new_draft = call_llm(messages, json_mode=True, temperature=0)
    return {"messages": messages + [{"role": "assistant", "content": new_draft}],
            "draft": json.loads(new_draft),
            "retry_count": state.get("retry_count", 0) + 1,
            "retry_needed": False}
```
**গুরুত্বপূর্ণ:**
- **Error message** — agent কী ভুল করেছে (actionable — W6-এর "helpful error message" পুনঃপ্রয়োগ)
- **History-তে previous attempt** — agent তার ভুল দেখে (W4/W5-এর পুনঃপ্রয়োগ)
- **Max retries** — W6-এর stop condition পুনঃপ্রয়োগ
- **Retry ব্যয়:** প্রতি retry = LLM call + latency; budget (গুচ্ছ ২.৪)
**কেন:** 120D Day 26 "Retry with feedback" — সরাসরি; W4/W5/W6-এর repair পুনঃপ্রয়োগ; সপ্তাহ ১৭-এর eval "retry rate" — metric; সপ্তাহ ১৬-এর enterprise reliability।

**যাচাই:** Validate fail → retry (previous attempt history-তে) → success? ৩ retry-এও fail → escalate? Retry count log-এ?

**সোর্স:** [120D Day 26 — "Retry with feedback"] + [W4/W5/W6 পুনঃপ্রয়োগ]

---

### ৬.৩ Reflection Loop

**কী শিখবেন:** W12-এর reflection (concept) — এখন **loop**: draft → critique → revise → critique → ... (max_iter), **deterministic check আগে**।
```python
def reflection_loop(task: str, max_iter: int = 3) -> dict:
    draft = call_llm([{"role": "user", "content": task}], temperature=0.2)
    for i in range(max_iter):
        critique = call_llm([
            {"role": "system", "content":
             "Evaluate this answer. Return JSON: "
             "{\"score\": 1-10, \"issues\": [str], \"passed\": bool}"},
            {"role": "user", "content": f"Task: {task}\nAnswer: {draft}"},
        ], json_mode=True, temperature=0)
        c = json.loads(critique)
        if c["passed"] or c["score"] >= 8:
            return {"answer": draft, "iterations": i + 1, "score": c["score"]}
        draft = call_llm([
            {"role": "user", "content":
             f"Task: {task}\nDraft: {draft}\nIssues: {c['issues']}\nRevise."},
        ])
    return {"answer": draft, "iterations": max_iter, "passed": False}
```
**গুরুত্বপূর্ণ (W12-এর সতর্কতা পুনঃপ্রয়োগ):**
- **Deterministic check আগে** — schema validation/unit test থাকলে প্রথমে সেটা; reflection শুধু subjective quality-তে
- **Cost:** প্রতিটা iter = ২ LLM call (critique + revise) — max_iter ছোট (২–৩)
- **Hallucinated approval:** মডেল ভুলকে সঠিক বলে — calibration (W17-এর LLM-as-judge)।
**কেন:** 120D Day 26 "Reflection loop" — সরাসরি; W12 পুনঃপ্রয়োগ; সপ্তাহ ১৫-এর evaluator-optimizer (W12-এর পুনঃপ্রয়োগ); সপ্তাহ ১৭-এর eval "pass@k vs pass^k" (reflection consistency)।

**যাচাই:** Determininistic check fail হলে reflection-এ যাওয়ার আগে retry (৬.২); reflection loop (max ৩ iter) — score/quality বাড়ল? cost কত বাড়ল?

**সোর্স:** [120D Day 26 — "Reflection loop"] + [W12 পুনঃপ্রয়োগ]

---

### ৬.৪ Allowlist / Denylist

**কী শিখবেন:** W14-এর MCP allowlist-এর generalizado — **কী করতে পারবে, কী পারবে না**:
- **Tool allowlist (per-agent):** W14-এর `ALLOWED_TOOLS_PER_AGENT` — supervisor সব; worker নির্দিষ্ট।
- **Action denylist:** কখনো নয় — `delete_all_data`, `drop_table`, `send_email_to_external` (policy)।
- **Domain allowlist:** tool argument-এর রেঞ্জ — refund ≤ 5000, email domain `@company.com`।
- **File path allowlist:** W14-এর `safe_path` পুনঃপ্রয়োগ।
- **Rate/cost limit:** per-user/per-agent (W8 Redis rate limit পুনঃপ্রয়োগ)।
```python
# policy engine outside the prompt (ID Stage 12-এর precursor)
DENY_LIST = {"delete_all_data", "drop_table", "execute_shell"}
DOMAIN_LIMITS = {
    "refund": {"max_amount": 5000, "currency": "BDT"},
    "send_email": {"allowed_domains": ["@company.com"]},
    "read_file": {"root": "/data/notes"},
}

def policy_check(tool_name: str, args: dict, user: dict) -> tuple[bool, str]:
    # 1. denylist
    if tool_name in DENY_LIST:
        return False, f"tool '{tool_name}' is denied by policy"
    # 2. allowlist (W14 পুনঃপ্রয়োগ)
    if not check_tool_allowed(user["agent"], tool_name):
        return False, f"agent '{user['agent']}' not allowed to call '{tool_name}'"
    # 3. domain limits
    limits = DOMAIN_LIMITS.get(tool_name, {})
    if "max_amount" in limits and args.get("amount", 0) > limits["max_amount"]:
        return False, f"amount exceeds limit {limits['max_amount']}"
    if "allowed_domains" in limits:
        recipient = args.get("to", "")
        if not any(recipient.endswith(d) for d in limits["allowed_domains"]):
            return False, f"recipient {recipient} outside allowed domains"
    # 4. path restriction (W14 পুনঃপ্রয়োগ)
    if "path" in args:
        try:
            safe_path(args["path"])
        except ValueError as e:
            return False, str(e)
    return True, "ok"

# dispatch-এ policy check — prompt-এ নয় (ID Stage 12: "Policy engines outside the prompt")
def dispatch_with_policy(tool_name: str, args: dict, user: dict) -> dict:
    ok, reason = policy_check(tool_name, args, user)
    if not ok:
        audit_log("policy_denied", tool=tool_name, args=args, reason=reason, user=user)
        return {"error": f"Policy denied: {reason}"}
    return execute_tool(tool_name, args)
```
**মূল কথা (ID Stage 12):** **Policy engine prompt-এর বাইরে** — system prompt-এ "refund ৫০০০-এর বেশি দিও না" বলা যথেষ্ট নয় (মডেল ভুল করতে পারে / injection-এ manipulate হতে পারে); **কোডে** policy check বাধ্যতামূলক।
**কেন:** ID Stage 8 exit checklist: *"Write actions blocked by a policy engine outside the prompt"* — সরাসরি; W14-এর allowlist/path restriction পুনঃপ্রয়োগ; সপ্তাহ ১৮-এর "Policy engines outside the prompt (OPA, Cedar)" (ID Stage 12) — এই generalizado রূপ; সপ্তাহ ১৭-এর eval "policy compliance rate"।

**যাচাই:** Refund ১০,০০০ (cap ৫০০০) → policy deny? Email outside company → deny? `../etc/passwd` → deny? Worker `create_note` (allowlist-এ নেই) → deny? সব audit log-এ।

**সোর্স:** [120D Day 26 — "allowlist/denylist"] + [ID Stage 8 exit checklist] + [ID Stage 12 — "Policy engines outside the prompt" (precursor, W18)] + [W14 পুনঃপ্রয়োগ]

---

### ৬.৫ Fail-Closed (safe by default)

**কী শিখবেন:** **Fail-closed** = সন্দেহ/error/uncertainty হলে **কিছু করো না** (safe state) — fail-open (চালিয়ে যাও, hope for the best)-এর বিপরীত।
**কোথায় fail-closed:**
- **Approval timeout:** human approve না করলে — action হয় না (গুচ্ছ ৪.১)
- **Policy engine error:** policy check চালাতে না পারলে (DB down) — deny (default)
- **Validation uncertain:** schema/rule যাচাই করা না গেলে — reject + escalate
- **LLM error/parse fail:** retry ব্যর্থ — "জানি না" / escalate (W9-এর "I don't know" পুনঃপ্রয়োগ)
- **Tool exception:** unknown exception — retry নয় (W6-এর error classification)
- **Auth ambiguity:** token invalid/expired — 401 (W8 পুনঃপ্রয়োগ)
```python
def fail_closed_wrapper(fn, *args, **kwargs) -> dict:
    """Wrap any action — error হলে default-deny."""
    try:
        return {"ok": True, "result": fn(*args, **kwargs)}
    except PolicyError as e:
        audit_log("policy_error", error=str(e))
        return {"ok": False, "error": "Policy check failed — action blocked (fail-closed)"}
    except AuthError as e:
        return {"ok": False, "error": "Authentication failed — action blocked"}
    except Exception as e:
        # unexpected — safe default
        audit_log("unexpected_error", error=str(e))
        return {"ok": False, "error": "Action could not be completed safely — escalated"}
```
**Fail-closed vs Fail-open — সিদ্ধান্ত:**
- **Fail-closed default** — write/irreversible/high-risk actions-এ (security)
- **Fail-open selective** — read-only, low-risk (e.g., UI analytics; "best-effort" degradation) — W19-এর "graceful degradation" (precursor)
**কেন:** 120D Day 26 "fail-closed" — সরাসরি; সপ্তাহ ১৫-এর approval timeout (৪.১) — fail-closed; সপ্তাহ ১৮-এর security (default-deny — ID Stage 12); সপ্তাহ ১৭-এর eval "fail-closed behavior tested?"; সপ্তাহ ১৯-এর "graceful degradation"।

**যাচাই:** Policy DB down (mock exception) → action blocked (fail-closed) — audit log-এ; approval timeout → blocked; unexpected tool exception → blocked + escalate; "fail-open" ক্ষেত্র (read-only) — என்று decided? (documented)।

**সোর্স:** [120D Day 26 — "fail-closed"] + [ID Stage 12 — default-deny (precursor, W18)] + [W14 পুনঃপ্রয়োগ]

---

## সপ্তাহ ১৫-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **Secure Multi-Agent Orchestration** — W14-এর LangGraph agent + MCP server-কে multi-agent (supervisor + hierarchical) বানানো, durable execution (checkpointer + retry/idempotent), HITL (approval + timeout + escalation + edit), guardrails (output validation + retry with feedback + policy engine + fail-closed) — Stage 8 সম্পূর্ণ।

**কাঠামো:**
```
agent-learning-journey/week15-multi-agent-durable/
├── orchestration/
│   ├── router.py              # router pattern (W12/W14 পুনঃপ্রয়োগ)
│   ├── sequential.py          # sequential pipeline
│   ├── supervisor.py          # LangGraph supervisor (W14 subgraph পুনঃপ্রয়োগ)
│   ├── hierarchical.py        # top supervisor → team subgraphs
│   ├── handoff.py             # allowlist + summary + max_handoffs
│   ├── group_chat.py          # moderator + researcher/writer/critic
│   ├── blackboard.py          # shared state + write permissions (W11 পুনঃপ্রয়োগ)
│   └── decision.py            # orchestration decision framework (README-এ table)
├── durable/
│   ├── checkpointer.py        # LangGraph PostgresSaver/SqliteSaver (W14 পুনঃপ্রয়োগ)
│   ├── idempotency.py         # idempotency keys; read/write separation (W6 পুনঃপ্রয়োগ)
│   ├── retry_policy.py        # retryable vs non-retryable; backoff (W3 পুনঃপ্রয়োগ)
│   └── resume.py              # crash → resume; replay; time-travel
├── hitl/
│   ├── approval.py            # interrupt + deadline + fail-closed (W14 পুনঃপ্রয়োগ)
│   ├── escalation.py          # full context → human queue
│   └── edit.py                # draft → interrupt → edit → send; audit
├── guardrails/
│   ├── validate.py            # schema + business rules + citations + PII
│   ├── retry_feedback.py      # validation error → LLM retry (W4 পুনঃপ্রয়োগ)
│   ├── reflection.py          # loop (W12 পুনঃপ্রয়োগ)
│   ├── policy.py              # allowlist/denylist/domain limits (W14 পুনঃপ্রয়োগ)
│   └── fail_closed.py         # wrapper; default-deny
├── specialized/
│   ├── coding_agent.py        # small: read file → edit → pytest → branch/commit (sandboxed)
│   ├── document_agent.py      # W4/W5/W8/W10 পুনঃপ্রয়োগ (invoice/contract)
│   └── voice_concept.md       # STT→LLM→TTS pipeline + latency budget
├── tests/
│   ├── conftest.py            # compiled graph fixtures; fake LLM; tmp checkpointer
│   ├── test_orchestration.py  # router, sequential, supervisor, hierarchical, handoff, group_chat, blackboard
│   ├── test_failure_modes.py  # lost context, contradictions, infinite loops/cost
│   ├── test_durable.py        # crash → resume; idempotency; replay
│   ├── test_hitl.py           # approval, timeout, escalation, edit
│   ├── test_guardrails.py     # validation, retry with feedback, reflection
│   ├── test_policy.py         # allowlist/denylist, domain limits, path restriction
│   └── test_fail_closed.py    # policy error → blocked; timeout → blocked
├── experiments/
│   ├── supervisor_vs_single.py # 20 task-এ quality/cost/latency + written decision
│   ├── failure_mode_demos.py   # 3 failure modes (repro + prevention)
│   ├── crash_resume_demo.py    # durable execution demo
│   └── hitl_demo.py            # approval timeout + escalation + edit
├── docs/
│   ├── architecture.mmd        # hierarchical graph + HITL + guardrails
│   ├── threat_model.md         # multi-agent + HITL + policy threats
│   └── adr/
│       ├── adr-001-supervisor-vs-single.md
│       ├── adr-002-hitl-timeout-fail-closed.md
│       └── adr-003-policy-engine-outside-prompt.md
├── docker-compose.yml          # postgres + redis + app + worker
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

1. **InterviewDuniya Stage 8 exit checklist — সব ৫টা টিক:**
   - *"Supervisor system compared with a single-agent baseline on quality, cost and latency, with a written decision"* ✓ (`experiments/supervisor_vs_single.py` + ADR)
   - *"Workflow that resumes after its process is killed"* ✓ (`durable/resume.py` + `crash_resume_demo`)
   - *"Approval step with timeout and escalation"* ✓ (`hitl/approval.py` + `hitl/escalation.py`)
   - *"Loop guard that stops a runaway agent"* ✓ (`orchestration/supervisor.py` — global max_steps/max_cost + repeat)
   - *"Built one specialised agent (voice, browser or coding)"* ✓ (`specialized/coding_agent.py` — সবচেয়ে সহজ; W14 sandbox/MCP পুনঃপ্রয়োগ)
2. **Stage 8-এর build:** *"Case study 2 (support agent) and case study 4 (SRE triage)"* — এই প্রজেক্টের component-গুলোই সেখানে প্রয়োগ।
3. **120D W15-এর "security layer (approval flow, allowlist, fail-closed)"** — সরাসরি এই প্রজেক্টে।
4. **W16-এর Project Slot 3 (Secure Personal Knowledge Agent)-এর প্রস্তুতি:** W13 (memory) + W14 (LangGraph/MCP/allowlist/approval) + W15 (durable/HITL/guardrails) — সব W16-এ assemble হবে।
5. **Demo:** Supervisor → hierarchical → crash/resume → HITL timeout → escalation → policy deny → fail-closed — ৫ মিনিট।

**বোনাস (ঐচ্ছিক):**
- **Temporal hello-world** — `durable/temporal_demo.py` — workflow + activity basic (LangGraph-এর সাথে তুলনা)
- **Voice agent ১-turn demo** — STT API + LLM + TTS API — pipeline কাজ করে (`specialized/voice_concept.md`-এর বাস্তবায়ন)
- **Group chat vs supervisor** — একই task-এ ২ pattern: convergence, cost, quality তুলনা

---

## ৫টা রিচুয়াল — সপ্তাহ ১৫-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week15-multi-agent-durable/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 15: Multi-agent orchestration (7 patterns, LangGraph) + failure modes + durable execution (checkpointer, idempotency, resume) + HITL (timeout, escalation, edit) + guardrails (validation, policy engine, fail-closed) + coding agent specialized"।
- `week01`–`week14` অক্ষত।
- README-এ **Mermaid diagram**: `top_supervisor → team_supervisors → workers (subgraphs); HITL interrupt → approval; guardrails (validate → policy → execute); durable checkpointer`।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই multi-agent/durable-এর বাস্তব ফাঁদ):**
1. **Supervisor-এ global max_cost বাদ:** worker-দের loop guard আছে, কিন্তু supervisor-এর `cost_so_far > 0.20` check নেই — worker বারবার "আরো বিস্তারিত" চাইছে → cost 0.50+। Mock LLM দিয়ে দেখান।
2. **Idempotency key বাদ (email send):** crash after send → resume → email আবার পাঠায় (double email)। Idempotency key (`task_id:step_id`) যোগ → cache hit → একবারই।

`bugs.md`:
```
## Bug 25 — [তারিখ]
কী ভেঙেছিল: supervisor-এ cost guard বাদ — worker-এর local guard থাকলেও supervisor unbounded
কীভাবে ধরলাম: failure_mode_demos — mock worker "আরো বিস্তারিত" চাইল, supervisor ১০ step-এও থামল না; cost 0.52 (>0.20 budget)
কীভাবে ঠিক করলাম: supervisor router-এ `cost_so_far > 0.20 → give_up`
শিক্ষা: multi-agent-এ guard শুধু worker-এ নয়, supervisor-এও (global); cost суммарно

## Bug 26 — [তারিখ]
কী ভেঙেছিল: send_email idempotent নয় — crash after send → resume → ডুপ্লিকেট email
কীভাবে ধরলাম: crash_resume_demo — email log-এ ২টা entry একই recipient
কীভাবে ঠিক করলাম: idempotency_key = f"{task_id}:send_email"; cache check → return existing
শিক্ষা: durable execution-এ side effect idempotent না হলে crash recovery = duplicate; W6-এর read/write separation পুনঃপ্রয়োগ
```

**বাইসাপ্তাহিক:** Cognition-র "Don't Build Multi-Agents" পোস্ট + "Why Do Multi-Agent LLM Systems Fail?" paper (abstract + key findings) — পড়ুন; Anthropic-র "How we built our multi-agent research system" — failure/success notes।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**official চলছে**)
- **Supervisor:** ২০ task × ১০ run = ২০০ — quality (pass rate), cost (গড়/মোট), latency (p50/p95), max_steps hit rate; single-agent-এর সাথে তুলনা।
- **Crash/resume:** ১০ crash → resume → complete? duplicate side effect (email/DB)? — audit log-এ।
- **HITL:** ২০ write action — approval rate, timeout rate, escalation rate; human edit delta (কত edit)।
- **Policy:** ১০০ tool call — deny rate (allowlist/denylist); policy error → fail-closed ১০০%?

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**চৌদ্দ নম্বর cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "Orchestration patterns (7টা — সব কাজ করে?), failure mode prevention (lost context/contradictions/loops — test?), durable execution (checkpointer + idempotency + resume — crash-এ data loss নেই?), HITL (timeout fail-closed + escalation + edit + audit), guardrails (policy engine outside prompt + fail-closed + retry with feedback), coding agent sandbox (network-less, allowlist) — এই ৬-এ পুরো repo review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (multi-agent/durable/HITL নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + ২-মিনিটের demo video (বাধ্যতামূলক)
`demo.md` (৩–৫ লাইন):
```
# Week 15 — Multi-Agent Orchestration + Durable + HITL + Guardrails (Stage 8 complete)
কী করে: ৭ orchestration pattern (LangGraph); failure mode prevention; durable (checkpointer + idempotent + resume); HITL (approval + timeout fail-closed + escalation + edit); guardrails (validation + policy engine + fail-closed); coding agent (sandboxed)
কীভাবে চালাবে: docker compose up --build ; python -m experiments.supervisor_vs_single ; python -m experiments.crash_resume_demo ; python -m experiments.hitl_demo ; python -m specialized.coding_agent
কী ভাঙা: Temporal শুধু hello-world (LangGraph persistence primary); voice agent concept-only; browser agent concept-only; hierarchical depth ২ (আরও স্তর সম্ভব)
পরের ধাপ: Week 16 — Project Slot 3 (Secure Personal Knowledge Agent): W1+W2+W13+W14+W15 assemble; FastAPI+Docker deploy; eval suite 30+ test; final showcase
```
**২ মিনিটের demo video:** Supervisor (worker call) → crash → resume → HITL timeout → escalation → policy deny → fail-closed → coding agent → pytest pass।

---

## সপ্তাহ ১৫-এর exit gate

সপ্তাহ ১৬-এ (Project Slot 3) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. ৭টা orchestration pattern — এক লাইনে প্রতিটা; কোনটা কোন graph shape (LangGraph)?
2. Router vs Supervisor — পার্থক্য; কখন কোনটা?
3. Handoff-এ summary + allowlist + max_handoffs — কেন তিনটাই দরকার?
4. Multi-agent-এর ৩টা failure mode — প্রতিটার প্রতিরোধ (lost context, contradictions, infinite loops)?
5. Supervisor vs single-agent — decision framework (quantitative gate)?
6. Durable execution — Temporal vs LangGraph persistence vs Step Functions; কখন কোনটা?
7. Idempotency key কীভাবে কাজ করে? `send_email` idempotent না হলে crash recovery-তে কী হয়?
8. Replay — checkpoint history থেকে; side effect duplicate হয় না কেন?
9. Approval timeout — fail-open না fail-closed? কেন?
10. Escalation-এ "full context" — কী থাকবে, কী থাকবে না?
11. "Letting people edit" — draft → edit → send; audit-এ কী থাকে?
12. Coding agent — sandbox/network-less/test/PR — ৪টার প্রতিটার যুক্তি?
13. Browser agent — কেন "শেষ বিকল্প"? ৩টা ঝুঁকি?
14. Voice agent — STT→LLM→TTS; sub-second latency-র চ্যালেঞ্জ?
15. Output validation — schema + business rules + citations + PII — ৪ স্তর?
16. Policy engine prompt-এর বাইরে কেন? ("refund ≤ 5000" prompt-এ বললে কী হয়?)
17. Fail-closed — কোন ক্ষেত্রে (write/high-risk); fail-open selective (read-only)? উদাহরণ?

**১৭-এর মধ্যে ১২টা পারলে** সপ্তাহ ১৬-এ যান। কম হলে — বিশেষত **প্রশ্ন ৫, ৭, ৯, ১৬, ১৭** — আবার দেখে নিন, কারণ সপ্তাহ ১৬-এর Project Slot 3 (Secure Personal Knowledge Agent)-এর core: supervisor vs single decision (৫), durable execution (৭), HITL timeout (৯), policy engine (১৬), fail-closed (১৭)।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Router | ID Stage 8 "Orchestration patterns" | W12 routing পুনঃপ্রয়োগ |
| Sequential pipeline | ID Stage 8 "Orchestration patterns" | W12 prompt chaining পুনঃপ্রয়োগ |
| Supervisor (deeper, LangGraph) | ID Stage 8 "Orchestration patterns" | W11/W14 পুনঃপ্রয়োগ, ID Stage 8 exit checklist |
| Hierarchical teams | ID Stage 8 "Orchestration patterns" | W14 subgraph পুনঃপ্রয়োগ |
| Handoffs (deeper) | ID Stage 8 "Orchestration patterns" | W11 handoff পুনঃপ্রয়োগ |
| Group chat / swarm | ID Stage 8 "Orchestration patterns" | W11 handoff পুনঃপ্রয়োগ |
| Shared blackboard | ID Stage 8 "Orchestration patterns" | W11 shared state পুনঃপ্রয়োগ |
| When to split (deeper) | ID Stage 8 "When to split into multiple agents" | ID Stage 8 exit checklist, Cognition "Don't Build Multi-Agents" |
| Failure mode: lost context | ID Stage 8 "How multi-agent systems fail" | W11/W13 পুনঃপ্রয়োগ |
| Failure mode: contradictions | ID Stage 8 "How multi-agent systems fail" | W10 freshness পুনঃপ্রয়োগ |
| Failure mode: loops/cost blowup | ID Stage 8 "How multi-agent systems fail" | ID Stage 8 exit checklist, W6 পুনঃপ্রয়োগ |
| Durable execution (Temporal/LangGraph/Step Functions) | ID Stage 8 "Durable execution" | W13/W14 checkpointer পুনঃপ্রয়োগ |
| Retries + idempotent steps | ID Stage 8 "Durable execution" | W3/W6 পুনঃপ্রয়োগ |
| Replay & recovery | ID Stage 8 "Durable execution" | W14 checkpointer পুনঃপ্রয়োগ |
| Approval points + timeouts | ID Stage 8 "Human-in-the-loop design" | W12/W14 পুনঃপ্রয়োগ |
| Escalation with full context | ID Stage 8 "Human-in-the-loop design" | W14 interrupt পুনঃপ্রয়োগ |
| Letting people edit output | ID Stage 8 "Human-in-the-loop design" | W14 interrupt পুনঃপ্রয়োগ |
| Coding agents (sandbox, tests, PRs) | ID Stage 8 "Specialised agents tour" | W1/W14 পুনঃপ্রয়োগ, ID Stage 12 sandbox (precursor, W18) |
| Browser / computer-use agents | ID Stage 8 "Specialised agents tour" | ID Stage 11 RPA last resort (precursor, W16) |
| Voice agents (STT/LLM/TTS, sub-second) | ID Stage 8 "Specialised agents tour" | 120D case study 5 (precursor, W16) |
| Document-processing agents | ID Stage 8 "Specialised agents tour" | W4/W5/W8/W10 পুনঃপ্রয়োগ |
| Output validation (schema/business/citations/PII) | 120D Day 26 "Output validation" | W4/W5/W9 পুনঃপ্রয়োগ, ID Stage 8 exit checklist |
| Retry with feedback | 120D Day 26 "Retry with feedback" | W4/W5/W6 পুনঃপ্রয়োগ |
| Reflection loop | 120D Day 26 "Reflection loop" | W12 পুনঃপ্রয়োগ |
| Allowlist / denylist (policy) | 120D Day 26 "allowlist/denylist" | W14 পুনঃপ্রয়োগ, ID Stage 12 policy engine outside prompt (precursor, W18) |
| Fail-closed | 120D Day 26 "fail-closed" | ID Stage 12 default-deny (precursor, W18), W14 পুনঃপ্রয়োগ |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **Multi-agent failure modes + durable execution** — lost context (structured handoff + key-facts), contradictions (freshness + conflict flag + escalate), infinite loops (global max_steps/max_cost + repeat detection — supervisor-এও!); durable: checkpointer (LangGraph PostgresSaver) + idempotency key (`task_id:step_id`) + crash → resume; (২) **HITL design** — approval interrupt + **deadline + fail-closed**; escalation-এ full context (attempts + retrieved + cost + question; secret নয়); human edit (draft → interrupt → edited → send; audit); (৩) **Guardrails — policy engine prompt-এর বাইরে** — allowlist/denylist + domain limits + path restriction (W14 পুনঃপ্রয়োগ); validation (schema → citations → business → PII); retry with feedback; **fail-closed default** (policy error/auth error/unexpected exception → action blocked)। বাকি সব (hierarchical depth >২, group chat convergence, Temporal full integration, voice/browser agent demo) সপ্তাহ ১৬-এর Project Slot 3-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা W16-এর "Secure Personal Knowledge Agent"-এর قلب: durable resume + approval flow + allowlist + fail-closed + policy engine। আর **exit gate-এর ৫, ৭, ৯, ১৬, ১৭ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ১৬-এ যাবেন না।
