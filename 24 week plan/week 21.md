# সপ্তাহ ২১ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ১৬–২০-এর capstone, deployment, eval, security ও governance-এর সিদ্ধান্তগুলোকে **formal architecture documentation**-এ রূপান্তর — NFR (measurable target), trade-off analysis (scored options + recorded decision), C4 diagrams (context/container/component) + sequence diagrams, ADRs (cumulative 10+), একটা full RFC design doc (peer-reviewed), আর 8-layer agent reference architecture — অর্থাৎ InterviewDuniya **Stage 15 — Architecture thinking and documentation** সম্পূর্ণ করা, **Level 4 (Agent Architect)**-এর প্রথম সপ্তাহ।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 15]** = InterviewDuniya "Architecture thinking and documentation", **[W14–W20]** = পুনঃপ্রয়োগ/formalize, **[IND]** = ইন্ডাস্ট্রি প্র্যাকটিস (Nygard ADRs, C4, AWS/Azure Well-Architected, TOGAF, Hohpe & Woolf)।

> **Level 3 → Level 4 transition:** W20 পর্যন্ত আপনি **বানানো, deploy করা, evaluate করা, secure করা, govern করা** শিখেছেন — এখন **সিদ্ধান্তগুলো লিখে রাখা শিখবেন** যাতে অন্য team সেগুলো follow করতে পারে, আর আপনি অন্য team-এর design review করতে পারেন। ID Stage 15-এর প্রথম লাইন: *"An architect's output is decisions others can follow."* — এই সপ্তাহের core।
>
> **W19/W20-এর সাথে সংযোগ:** W19-এর SLOs → NFR-এর ভিত্তি; W19-এর cost model → trade-off-এর দাম; W20-এর cloud vs on-prem comparison → trade-off analysis-এর উদাহরণ; W14/W15/W16/W17/W18/W19/W20-এ যে ADR-গুলো লিখেছেন (৭টা বা তার বেশি) → W21-এ **১০+ cumulative**; W16-এর Mermaid diagram → **C4 model** (formal ৩ স্তর)।
>
> **Skip শর্ত (ID Stage 15):** *"Skip if you regularly write design docs and ADRs that others review."* — বেশিরভাগের জন্য এটা প্রযোজ্য নয়; আপনি এখানে formal documentation practice শুরু করছেন।
>
> **Case study 6 — M&A due-diligence research:** ID Stage 15-এর build: *"Full architecture pack for case study 6."* — 120D case study 6: *"First-pass reports on target companies from filings, news and internal notes."* — এই সপ্তাহের প্র্যাকটিস প্রজেক্ট = **নতুন agent design** (W16-এর personal knowledge agent নয়) — যেখানে W1–W20-এর সব জ্ঞান architecture সিদ্ধান্তে প্রয়োগ করবেন।
>
> **Level 4-এর guide reading (এই সপ্তাহে):** Q17 *"The complete agent harness"* (20 min) + Q44 *"Scoping and the ladder"* (32 min) — Stage 15-এর সাথে walk করার জন্য।

---

## গুচ্ছ ১ — Non-Functional Requirements (NFRs)

### ১.১ Quality Attributes — সাতটা standard

**কী শিখবেন:** **NFR** = "system কেমন আচরণ করবে" (functional = "কী করবে" নয়)। মূল quality attributes (ID Stage 15-এর তালিকা + industry standard):
- **Reliability:** availability (৯৯.৯%), failure recovery (MTTR), graceful degradation।
- **Latency:** response time — p50/p95/p99; TTFT (streaming)।
- **Security:** auth, access control, threat model, red-team findings।
- **Cost:** per-task cost, per-user cost, budget/quota।
- **Scalability:** max users/RPS, autoscaling, bottleneck।
- **Maintainability:** modularity, test coverage, deployment frequency, onboarding time।
- **Compliance:** EU AI Act tier, GDPR/DPDP, audit trail, data residency।
**প্রতিটা attribute-এর metric:** W17-এর eval + W19-এর SLO + W20-এর load-test — সবই এই attribute-এর evidence।
| Attribute | What to measure (example) |
|---|---|
| Reliability | availability %, error rate %, MTTR (min) |
| Latency | p50/p95/p99 (ms), TTFT (ms) |
| Security | threat model + red-team findings fixed %, policy deny rate |
| Cost | cost per successful task ($), monthly total |
| Scalability | max RPS at p95<3s, GPU/replica scale factor |
| Maintainability | test coverage %, time-to-first-PR (new engineer) |
| Compliance | EU AI Act tier, DPIA complete, audit coverage % |

**কেন:** ID Stage 15-এর প্রথম বুলেট: **"Quality attributes: reliability, latency, security, cost, scalability, maintainability, compliance"** — সরাসরি; W19-এর SLOs (পুনঃপ্রয়োগ — SLO হলো NFR-এর measurable রূপ); W20-এর load test (evidence); W18-এর threat model (security-এর NFR)।

**যাচাই:** ৭টা attribute — প্রতিটার জন্য W16/W19/W20-এর কোন metric/evidence আছে? যেটা নেই — সেটা gap।

**সোর্স:** [ID Stage 15 — "Non-functional requirements: Quality attributes"] + [W17/W18/W19/W20 পুনঃপ্রয়োগ]

---

### ১.২ Measurable Targets — "fast and secure" কে সংখ্যায়

**কী শিখবেন:** **পরিমাপযোগ্য নয় = NFR নয়**। "System fast and secure" — অকেজো। **সঠিক ফরম্যাট:**
```
[metric] at [percentile] under [load] in [environment] — [window]
```
**উদাহরণ:**
- ❌ "Latency should be low."
- ✅ "p95 end-to-end latency < 3s at 1,000 concurrent users in production, measured over rolling 7-day window."
- ✅ "Availability ≥ 99.5% (monthly), measured via successful (non-5xx) requests."
- ✅ "Cost per successful task ≤ $0.10 (30-day rolling average)."
- ✅ "Task success rate ≥ 85% (7-day rolling eval on 100+ golden set)."
- ✅ "Red-team injection pass rate ≥ 95% (weekly promptfoo re-run)."
**ID Stage 15-এর উদাহরণ:** *"p95 under 3 seconds at 1,000 users"* — এই format-ই।
```yaml
# docs/nfr.yaml — case study 6 (M&A agent)
nfr:
  availability:
    target: 99.5%
    window: 30d
    measurement: "successful requests / total (5xx excluded)"
  latency:
    p95_ms: 3000
    p95_load: "1000 concurrent users"
    p95_window: 7d
    ttft_p95_ms: 1500
  task_success_rate:
    target: 85%
    eval_set: "100+ golden set, weekly"
  cost_per_successful_task:
    target: "$0.20"
    window: 30d
  security:
    injection_pass_rate: 95%
    threat_model_current: true
    audit_coverage: 100%
  compliance:
    eu_ai_act_tier: "limited"
    dpia_complete: true
    data_residency: "EU + India"
  scalability:
    max_rps: 200
    p95_under_load_sla: 3000
```
**কেন:** ID Stage 15: **"Writing measurable targets, for example 'p95 under 3 seconds at 1,000 users'"** — সরাসরি; W19-এর SLOs (পুনঃপ্রয়োগ); W20-এর load test (evidence)।

**যাচাই:** ৭টা attribute — প্রতিটার measurable target লিখুন (number + window + load); "fast" / "secure" / "good UX" — কোনটাই NFR নয়।

**সোর্স:** [ID Stage 15 — "Writing measurable targets"] + [W19 SLO পুনঃপ্রয়োগ]

---

### ১.৩ NFR থেকে Design Decision — সংযোগ

**কী শিখবেন:** **প্রতিটা architecture সিদ্ধান্তের পেছনে একটা NFR থাকা দরকার** — না হলে arbitrary choice:
| NFR | Design decision | Trade-off |
|---|---|---|
| p95 < 3s | Redis caching (W8) + rerank top-20 | extra latency vs quality |
| 99.5% availability | Circuit breaker + fallback (W19) | extra cost (fallback model) vs uptime |
| cost per task ≤ $0.10 | Model routing (W19) + prompt caching | routing accuracy vs cost |
| data cannot leave (DPDP) | on-prem vLLM (W20) | ops burden vs compliance |
| injection pass ≥ 95% | untrusted tags + policy engine (W18) | complexity vs security |
| audit 100% | append-only audit log (W18) | storage vs compliance |
**মূল কথা:** architecture pack-এ **প্রতিটা বড় সিদ্ধান্তের সাথে NFR link** — "কেন এই সিদ্ধান্ত" প্রশ্নের উত্তর।

**কেন:** ID Stage 15-এর "trade-off analysis" ও "ADRs" — NFR থেকেই আসে; W19-এর SLO → decision; W20-এর deployment choice → NFR (compliance/latency/cost)।

**যাচাই:** W16-এর ৫টা design decision — প্রতিটার পেছনে কোন NFR? "arbitrary choice" খুঁজে বের করুন।

**সোর্স:** [ID Stage 15 — "Non-functional requirements"] + [W19/W20 পুনঃপ্রয়োগ]

---

## গুচ্ছ ২ — Trade-off Analysis

### ২.১ Listing Realistic Options

**কী শিখবেন:** **Trade-off analysis** = "বাস্তব বিকল্প তালিকা করো, তারপর সিদ্ধান্ত নাও" — "শুধু एकটাই ভালো" নয়:
- **বাস্তব বিকল্প** = সত্যিই implementable (সময়/খরচ/team skill-এর মধ্যে)।
- **সীমা:** ২–৫টা বিকল্প (একটাও নয়, দশটাও নয়); **"do nothing"** (বর্তমান অবস্থা) — সবসময় একটা বিকল্প।
- **প্রতিটা বিকল্পের pros/cons** — নিরপেক্ষভাবে।
**উদাহরণ (case study 6 — M&A due-diligence):**
| Decision | Options |
|---|---|
| Vector DB | (a) ChromaDB (embedded) | (b) pgvector (Postgres) | (c) Qdrant (self-host) | (d) Pinecone (managed) | (e) Milvus (distributed) |
| LLM strategy | (a) closed API (GPT-4o) | (b) open-weight vLLM (Qwen 2.5) | (c) hybrid (data-sensitive → on-prem) |
| Agent design | (a) single-agent ReAct | (b) supervisor + workers | (c) workflow (sequential) |
| Deployment | (a) cloud managed (Bedrock) | (b) K8s self-host | (c) hybrid |
**"Do nothing" উদাহরণ:** "কোনো vector DB নয় — শুধু BM25" — দ্রুত/সস্তা, কিন্তু semantic recall কম।

**কেন:** ID Stage 15: **"Trade-off analysis: Listing realistic options"** — সরাসরি; W20-এর cloud vs on-prem (পুনঃপ্রয়োগ); W19-এর model routing options (পুনঃপ্রয়োগ)।

**যাচাই:** ৩টা বড় decision — প্রতিটার জন্য ৩–৫টা বাস্তব বিকল্প + "do nothing"; প্রতিটার pros/cons এক লাইনে।

**সোর্স:** [ID Stage 15 — "Trade-off analysis: Listing realistic options"] + [W19/W20 পুনঃপ্রয়োগ]

---

### ২.২ Scoring Options Against Requirements

**কী শিখবেন:** **Scoring matrix** — প্রতিটা বিকল্পকে প্রতিটা NFR-এ score (1–5 বা H/M/L); weighted sum → সিদ্ধান্ত:
```python
# docs/tradeoffs/vector-db.yaml (conceptual)
decision: "Which vector DB for case study 6?"
criteria:
  - name: "latency_p95"
    weight: 0.20
  - name: "cost"
    weight: 0.20
  - name: "ops_burden"
    weight: 0.15
  - name: "scalability"
    weight: 0.15
  - name: "compliance"
    weight: 0.15
  - name: "team_skill"
    weight: 0.15
options:
  - name: "ChromaDB"
    scores: {latency_p95: 4, cost: 5, ops_burden: 5, scalability: 2, compliance: 4, team_skill: 5}
    total: 4.4
  - name: "pgvector"
    scores: {latency_p95: 4, cost: 4, ops_burden: 4, scalability: 4, compliance: 5, team_skill: 4}
    total: 4.2
  - name: "Qdrant"
    scores: {latency_p95: 5, cost: 3, ops_burden: 3, scalability: 5, compliance: 4, team_skill: 3}
    total: 3.9
  - name: "Pinecone"
    scores: {latency_p95: 5, cost: 2, ops_burden: 5, scalability: 5, compliance: 3, team_skill: 4}
    total: 4.05
chosen: "pgvector"
rationale: "pgvector wins because existing Postgres reuse + compliance (in-region) + team skill; scalability enough for 10M chunks; ChromaDB close second but scalability is the sole blocker"
```
**কৌশল:**
- **Weight** — business priority প্রতিফলিত করে (compliance-heavy industry → weight high)।
- **Score criteria** — NFR থেকে নেওয়া (measurable-কে 1–5-এ ম্যাপ)।
- **Sensitivity check** — weights বদলালে সিদ্ধান্ত বদলায়? (যদি না — stable; যদি হ্যাঁ — sensitive decision, আরও বিশ্লেষণ)।
- **Not a formula:** score = input, decision = human judgment; score-এর সাথে অসঙ্গত সিদ্ধান্তও সম্ভব (বিশ্লেষণে কারণ লিখুন)।

**কেন:** ID Stage 15: **"Scoring options against requirements"** — সরাসরি; W19-এর cost model (NFR → weight); W20-এর deployment decision (trade-off matrix)।

**যাচাই:** ৩টা decision — score matrix; weights justify; "chosen" + rationale; sensitivity check (weights বদলালে কী হয়?)।

**সোর্স:** [ID Stage 15 — "Trade-off analysis: Scoring options against requirements"] + [W19/W20 পুনঃপ্রয়োগ]

---

### ২.৩ Recording Why One Won

**কী শিখবেন:** **decision + rationale = ADR** (গুচ্ছ ৪); trade-off analysis-এর ফল → ADR-এ:
- **কী বিকল্প ছিল** — alternatives
- **কেন বাছলাম** — rationale (score + qualitative)
- **কী বাদ দিলাম ও কেন** — rejected rationale
- **কী konsekvence** — consequences (কী লাভ, কী ঝুঁকি, কী technical debt)
**M&A case study (example):**
```
# ADR-003: pgvector over ChromaDB/Qdrant/Pinecone for case study 6

## Status
Accepted — 2026-12-18

## Context
M&A due-diligence agent — 10M document chunks (filings, news, internal notes),
EU + India data residency; team: 2 backend + 1 ML; ops capacity: limited (no dedicated DevOps).

## Alternatives considered
| Option | Pros | Cons |
|---|---|---|
| ChromaDB | Fast setup, embedded | Scalability limited beyond ~1M vectors; ops simplicity becomes liability at 10M |
| pgvector | Existing Postgres, in-region, SQL-friendly, transactional | HNSW index tuning; team knows Postgres well |
| Qdrant | Fast, hybrid-friendly | New service, new ops, learning curve |
| Pinecone | Managed, zero ops | Data leaves region — compliance blocker; per-query cost |

## Decision
pgvector — reuse existing Postgres; compliance in-region; team skill high.

## Consequences
+ Single DB for relational + vector — simpler operations
+ Compliance: data residency satisfied (RDS in-region)
+ Team skill: no new service to learn
- Scaling ceiling: 10M chunks fine; 100M would require Qdrant/Milvus
- HNSW tuning (M, ef_search) — new op skill
- No native BM25 in Postgres; use tsvector + custom rank fusion (W10 pattern)
```
**কেন:** ID Stage 15: **"Recording why one won"** — সরাসরি; ADR-এর সাথে একই; "rejected options" লিখলে পরে "কেন X নয়" প্রশ্নের উত্তর থাকে।

**যাচাই:** decision-এ alternatives + rejected rationale + consequences; "কেন pgvector, Qdrant নয়?" — ৩ লাইনে।

**সোর্স:** [ID Stage 15 — "Trade-off analysis: Recording why one won"] + [গুচ্ছ ৪ ADR পুনঃপ্রয়োগ]

---

## গুচ্ছ ৩ — Diagrams (C4 + Sequence)

### ৩.১ C4 Model — Context, Container, Component

**কী শিখবেন:** **C4 model** (Simon Brown) = architecture diagram-এর ৪ স্তর, প্রতিটা "zoom level":
- **Level 1 — System Context:** আপনার system + user + external systems (LLM provider, storage, third-party APIs)।
- **Level 2 — Container:** deployable/runnable units — API, worker, LLM gateway, DB, vector store, MCP server, frontend, message queue।
- **Level 3 — Component:** একটা container-এর ভেতরের modules/services (e.g., API container → auth, chat router, agent orchestrator, tool dispatcher)।
- **Level 4 — Code:** class/function level — usually skipped (auto-generated from IDE for critical modules)।
```mermaid
C4Context
    title System Context — M&A Due-Diligence Agent (case study 6)

    Person(analyst, "M&A Analyst", "Uses agent for target research")
    Person(reviewer, "Compliance Reviewer", "Approves reports")

    System(agent, "M&A Due-Diligence Agent", "First-pass reports on target companies")

    System_Ext(llm, "LLM Provider (Cloud)", "GPT-4o / Claude — reasoning")
    System_Ext(vllm, "On-Prem LLM", "Qwen 2.5 — regulated data")
    System_Ext(sec, "SEC/SEBI Filings", "Public filings API")
    System_Ext(news, "News API", "Recent news")
    System_Ext(docs, "Internal Notes", "Confluence / SharePoint")

    Rel(analyst, agent, "Asks research questions")
    Rel(agent, llm, "LLM calls (public data)", "HTTPS")
    Rel(agent, vllm, "LLM calls (regulated data)", "HTTPS")
    Rel(agent, sec, "Fetch filings", "HTTPS")
    Rel(agent, news, "Fetch news", "HTTPS")
    Rel(agent, docs, "Read internal notes", "API")
    Rel(agent, reviewer, "Escalation / approval request")
```
```mermaid
C4Container
    title Container — M&A Due-Diligence Agent

    Person(analyst, "M&A Analyst")

    Container(ui, "Web UI", "React", "Chat + citations + approval")
    Container(api, "API", "FastAPI (W7)", "/chat /chat/stream /approvals /documents")
    Container(gw, "Agent Gateway", "Policy engine (OPA, W18) + LLM gateway (LiteLLM, W20)", "Auth, rate limit, routing, audit")
    Container(orchestrator, "Orchestrator", "LangGraph (W14)", "ReAct loop + supervisor")
    Container(mcp, "MCP Servers", "W14", "Filings, news, notes")
    Container(queue, "Queue", "Redis (W8)", "RQ worker for ingestion")
    Container(worker, "Worker", "RQ (W8)", "Fetch + parse + embed")
    ContainerDb(db, "Postgres", "W8", "State, audit, users")
    ContainerDb(vec, "pgvector", "W9-10", "10M chunks")
    ContainerDb(cache, "Redis", "W8", "Cache, rate limit")
    Container(obs, "Observability", "OTel + Langfuse (W17)", "Traces, dashboards, alerts")

    Rel(analyst, ui, "HTTPS")
    Rel(ui, api, "HTTPS", "REST + SSE")
    Rel(api, gw, "REST", "every request")
    Rel(gw, orchestrator, "invoke", "with policy-checked tools")
    Rel(orchestrator, mcp, "MCP protocol", "tool calls")
    Rel(orchestrator, vec, "pgvector query")
    Rel(orchestrator, db, "state + audit")
    Rel(api, queue, "enqueue")
    Rel(queue, worker, "process")
    Rel(worker, vec, "embed + upsert")
    Rel(orchestrator, obs, "traces")
    Rel(api, obs, "traces")
```
```mermaid
C4Component
    title Component — API Container

    Container_Boundary(api, "API (FastAPI)") {
        Component(auth, "Auth", "JWT (W8/W18)", "verify + issue")
        Component(chat, "Chat Router", "W7", "/chat, /chat/stream")
        Component(docs, "Documents Router", "W8", "upload / ingest / delete")
        Component(approvals, "Approvals", "W14/W15", "interrupt resume")
        Component(explain, "Explain", "W19", "/explain — citations + trace")
        Component(privacy, "Privacy", "W19", "/export /forget")
    }
    Rel(chat, approvals, "writes")
    Rel(chat, explain, "reads")
    Rel(docs, privacy, "coupled for delete")
```
**Stage 15 exit checklist: *"C4 diagrams for one case study"*** — সরাসরি।
**Stage 15 exit checklist: *"Your own agent reference architecture diagram"*** — গুচ্ছ ৬।

**কেন:** ID Stage 15: **"Diagrams: C4 model: context, container and component views"** — সরাসরি; W16/W20-এর Mermaid diagram → C4-তে formalize; enterprise architecture review-এ C4 standard।

**যাচাই:** ৩ স্তর C4 diagram (context, container, component) — case study 6-এর জন্য; Mermaid-এ render; recruiter/architect এক নজরে বোঝে।

**সোর্স:** [ID Stage 15 — "Diagrams: C4 model"] + [ID Stage 15 exit checklist] + [W16/W20 diagram পুনঃপ্রয়োগ]

---

### ৩.২ Sequence Diagrams — Agent Flows

**কী শিখবেন:** **Sequence diagram** = একা সময়-ভিত্তিক ধাপ (X → Y → Z → X)। **কোন flow-গুলো diagram করবেন:**
- **Query flow:** User → UI → API → Gateway → Orchestrator → LLM → tool → LLM → UI (answer + citations)।
- **Approval flow:** Orchestrator → interrupt → UI shows approval → human approve → resume → execute → audit।
- **Ingest flow:** Analyst uploads → API → queue → worker → parse → chunk → embed → vector store → UI poll।
- **Error/fallback flow:** LLM timeout → circuit breaker → fallback → user message।
```mermaid
sequenceDiagram
    participant U as User
    participant UI as Web UI
    participant A as API
    participant G as Agent Gateway
    participant O as Orchestrator
    participant L as LLM
    participant T as MCP Tool

    U->>UI: "What is TargetCo's revenue risk?"
    UI->>A: POST /chat
    A->>G: verify JWT, policy check, audit
    G->>O: invoke with policy-approved tools
    O->>L: system prompt + context
    L-->>O: tool_calls [search_filings, search_news]
    O->>T: search_filings("TargetCo revenue 2024")
    T-->>O: filings chunks + citations
    O->>T: search_news("TargetCo revenue 2024")
    T-->>O: news chunks + citations
    O->>L: tool results
    L-->>O: answer + citations
    O-->>G: response
    G-->>A: response
    A-->>UI: SSE stream / JSON
    UI-->>U: answer + citations

    Note over U,T: Approval flow (write)
    U->>UI: "Generate final report"
    UI->>A: POST /chat
    A->>O: invoke
    O->>O: write_report tool → interrupt()
    O-->>UI: approval_required (interrupt payload)
    UI-->>U: approval button
    U->>UI: Approve
    UI->>A: POST /approvals/{id} {approved: true}
    A->>O: resume(Command)
    O->>T: write_report (idempotent + policy check)
    T-->>O: report_id
    O-->>UI: done + audit link
```
**কেন:** ID Stage 15: **"Sequence diagrams for agent flows"** — সরাসরি; W14-এর interrupt, W15-এর HITL, W16-এর ingest — সব flow diagram-এ।

**যাচাই:** ৩টা flow (query, approval, ingest) — Mermaid sequence; error/fallback flow (ঐচ্ছিক)।

**সোর্স:** [ID Stage 15 — "Sequence diagrams for agent flows"] + [W14/W15/W16 পুনঃপ্রয়োগ]

---

### ৩.৩ Tools — draw.io, Mermaid, Structurizr

**কী শিখবেন:** **Diagramming tools — কোনটা কখন:**
- **Mermaid** — text-based — Git-এ versioned; GitHub/GitLab/Notion render; **code review-able** — diagram-as-code।
- **Structurizr** — C4-model-specific — DSL (`workspace { model { ... } views { ... } }`); auto-layout; 여러 C4 level এক model থেকে।
- **draw.io** — visual editor — free-form; presentation-এ ভালো; version control কঠিন।
**Recommendation (ID Stage 15-এর list):**
- **Mermaid** — সব diagram (C4, sequence, flowchart) — repo-তে `.mmd`/embed; code-review।
- **Structurizr** — বড় system, C4 formal — múltiple views এক model-এ।
- **draw.io** — stakeholder presentation-এ — PNG export।
```bash
# Structurizr DSL example (concept)
# workspace {
#   model {
#     analyst = person "M&A Analyst"
#     agent = softwareSystem "M&A Agent" {
#       api = container "API"
#       orchestrator = container "Orchestrator"
#       ...
#     }
#     analyst -> api "uses"
#   }
#   views {
#     systemContext agent { include *; autolayout }
#     container agent { include *; autolayout }
#   }
# }
```
**কেন:** ID Stage 15: **"Tools: draw.io, Mermaid, Structurizr"** — সরাসরি; W14/W16/W20-এর Mermaid (পুনঃপ্রয়োগ)।

**যাচাই:** repo-তে Mermaid C4 + sequence; Structurizr-এর ১টা workspace (ঐচ্ছিক); "কেন Mermaid primary" — version-controlled + code-review-able।

**সোর্স:** [ID Stage 15 — "Diagrams: Tools"] + [W16/W20 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৪ — ADRs (Architecture Decision Records)

### ৪.১ ADR Template — Context, Decision, Alternatives, Consequences

**কী শিখবেন:** **ADR** (Michael Nygard, 2011) — ছোট এক-পাতার নোট, একটা major decision ব্যাখ্যা করে:
- **Title:** "ADR-003: pgvector over ChromaDB"
- **Status:** Proposed / Accepted / Superseded / Deprecated
- **Date:** when
- **Context:** কী problem/requirement — সংক্ষেপে (NFR/trade-off/case)
- **Decision:** কী ঠিক করলাম — স্পষ্ট
- **Alternatives considered:** কী কী বিকল্প ছিল + কেন বাদ
- **Consequences:** কী লাভ, কী ঝুঁকি, কী technical debt, কী follow-up
- **Links:** trade-off analysis, related ADRs
**Example (already shown in ২.৩)** — এই template-ই।
**কোথায় রাখবেন:** `docs/adr/adr-NNN-title.md` — Git-এ; `README`/`docs/adr/README.md`-এ index।

**কেন:** ID Stage 15: **"Architecture Decision Records (ADRs): The standard template: context, decision, alternatives, consequences"** — সরাসরি; W14/W15/W16-এ ADR শুরু (৩–৫টা) → W21-এ cumulative ১০+।

**যাচাই:** ১০টা ADR — প্রতিটায় status + context + decision + alternatives + consequences; dates; linked (related ADRs)।

**সোর্স:** [ID Stage 15 — "Architecture Decision Records (ADRs)"] + [W14/W15/W16 পুনঃপ্রয়োগ]

---

### ৪.২ Which Decisions Deserve an ADR

**কী শিখবেন:** **সব সিদ্ধান্ত ADR নয়** — எதுக்கு?
- **Irreversible:** DB choice, deployment target — বদলানো কঠিন → ADR।
- **Expensive to change:** message broker, vector DB — migration খরচ lớn → ADR।
- **Cross-cutting:** auth strategy, logging format — সব team-কে প্রভাবিত → ADR।
- **Contentious:** team-এ বিতর্ক — decision লিখে রাখা দরকার।
- **Novel to team:** নতুন tech/pattern — শেখার জন্য।
- **Architectural style:** monolith vs microservices, sync vs async — ADR।
**কখন ADR নয়:**
- Routine choice (variable naming, small library) → code review comment।
- Easily reversible (A/B test, feature flag on/off) → log/monitor।
- Team-already-agreed standard (Python version) → tech radar, not ADR।
**Test:** "৬ মাস পর নতুন ইঞ্জিনিয়ার আসবে — এই সিদ্ধান্তের 'কেন' জানা দরকার?" — হ্যাঁ → ADR।

**কেন:** ID Stage 15: **"Which decisions deserve an ADR"** — সরাসরি; W16-এ এটা করেছিলেন (access control, policy, fail-closed) — W21-এ classify করুন।

**যাচাই:** আপনার W11–W20-এর সিদ্ধান্তগুলো — কোনগুলো ADR-worthy, কোনগুলো নয়? "৬ মাস পর নতুন ইঞ্জিনিয়ার" test।

**সোর্স:** [ID Stage 15 — "Architecture Decision Records (ADRs): Which decisions deserve an ADR"] + [W14–W20 পুনঃপ্রয়োগ]

---

### ৪.৩ Cumulative ১০+ ADRs Across Your Projects

**কী শিখবেন:** **Stage 15 exit checklist: *"10+ ADRs across your projects"*** — এখন পর্যন্ত আপনার ADR-এর হিসাব:
| Week | ADR | Decision |
|---|---|---|
| W14 | ADR-001 | LangGraph over raw loop (W14 §৩.১) |
| W14 | ADR-002 | MCP over custom tool API |
| W14 | ADR-003 | A2A for cross-org only |
| W15 | ADR-004 | Supervisor vs single (W15 §১.৩) |
| W15 | ADR-005 | HITL timeout fail-closed |
| W15 | ADR-006 | Policy engine outside prompt |
| W16 | ADR-007 | Access control at retrieval (W10 পুনঃপ্রয়োগ) |
| W17 | ADR-008 | Eval-first CI |
| W17 | ADR-009 | LLM judge calibrated |
| W17 | ADR-010 | Pin model versions |
| W18 | ADR-011 | Untrusted content tags |
| W18 | ADR-012 | OPA outside prompt |
| W18 | ADR-013 | Sandbox no-network |
| W18 | ADR-014 | Agent identity per-agent |
| W19 | ADR-015 | EU AI Act limited risk disclosure |
| W19 | ADR-016 | Model routing cost savings |
| W19 | ADR-017 | SLO error budget |
| W19 | ADR-018 | Graceful degradation |
| W20 | ADR-019 | K8s over serverless |
| W20 | ADR-020 | vLLM over other servers |
| W20 | ADR-021 | Cloud-managed for public data |
| W20 | ADR-022 | On-prem for regulated data |
| W21 | ADR-023 | pgvector over ChromaDB (case study 6) |
| W21 | ADR-024 | Hybrid LLM strategy (case study 6) |
| W21 | ADR-025 | Supervisor + workers (case study 6) |
| W21 | ADR-026 | Deployment: hybrid (case study 6) |
**লক্ষ্য:** ১০+ ADRs cumulative — **নতুন ৫টা এই সপ্তাহে** (case study 6) + পুরোনো ৭টা = **২৫+ ADRs**। **Index file:** `agent-learning-journey/docs/adr/README.md` — সব ADR-এর তালিকা, status, related।

**কেন:** ID Stage 15 exit checklist: *"10+ ADRs across your projects"* — সরাসরি; portfolio-তে recruiter-কে দেখানোর মতো "engineering rigor"; W14–W20-এর সিদ্ধান্ত এক জায়গায়।

**যাচাই:** cumulative ১০+ ADR — সব `docs/adr/`-এ; index; status; date; related। নতুন ৫টা (case study 6) — trade-off analysis থেকে।

**সোর্স:** [ID Stage 15 exit checklist] + [W14–W20 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৫ — Design Documents (RFCs) + Peer Review

### ৫.১ RFC Template — Problem, Goals, Non-Goals, Options, Decision, Risks, Rollout Plan

**কী শিখবেন:** **RFC (Request for Comments)** = design document — ADR-এর চেয়ে বড়, একটা full feature/system design:
- **Title:** "RFC-001: M&A Due-Diligence Agent — v1 Design"
- **Author(s) + Date + Status:** Draft / In Review / Accepted / Rejected
- **Problem:** কী সমস্যা সমাধান করছি; কার জন্য (user/stakeholder)।
- **Goals:** measurable outcome — "৮০% প্রথম-pass reports ২৪ ঘণ্টায়; analyst ৪০% সময় বাঁচবে"
- **Non-goals:** কী এই RFC-তে নয় — স্পষ্ট scope boundary (e.g., "no automatic investment decisions", "no voice interface")
- **Background:** related systems, prior art
- **Options considered:** (link to trade-off analysis) — ২–৫টা
- **Recommendation:** selected option + rationale
- **Architecture:** C4 diagram + components (link)
- **Data model:** entities, storage
- **APIs:** endpoints, contracts
- **Security:** threat model, policy, audit (link W18)
- **Evaluation:** golden set, metrics (link W17)
- **Cost:** per-task estimate (link W19)
- **Risks:** technical, business, compliance; mitigation
- **Rollout plan:** phases, feature flags, canary (W17/W20), acceptance criteria, rollback
- **Open questions:** unresolved items — for reviewers
- **Appendix:** references, prior RFCs
**Example (case study 6 — extract):**
```markdown
# RFC-001: M&A Due-Diligence Agent v1

**Status:** In Review | **Author:** You | **Date:** 2026-12-18

## Problem
M&A analysts spend ~40% of first-pass due diligence compiling filings, news,
and internal notes for target companies. Target: reduce to <24h first-pass.

## Goals
- 80% first-pass reports delivered within 24h of target intake
- Citation-backed claims (100% with source)
- Compliance: EU AI Act limited-risk, DPDP/GDPR, data residency EU+India
- Cost per report ≤ $2.00
- p95 latency ≤ 3s (interactive query)

## Non-goals
- Automated investment decisions
- Real-time market data (delayed 15m OK)
- Voice interface
- Cross-language (English only in v1; Hindi/Bengali v2)

## Architecture
See C4 context/container diagrams: docs/c4/context.mmd, docs/c4/container.mmd

## Options considered
- Vector DB: pgvector (chosen, ADR-003) — alternatives: ChromaDB, Qdrant, Pinecone
- LLM: hybrid (public → GPT-4o, regulated → on-prem Qwen 2.5) — ADR-004
- Orchestration: supervisor + workers (search_filings, search_news, search_notes, writer) — ADR-005
- Deployment: hybrid (K8s self-host for regulated; cloud-managed for public) — ADR-006

## Security
- Threat model (OWASP 10 + STRIDE): docs/threat-model.md
- Policy engine: OPA (write actions + cross-tenant) — ADR-008
- Approval: human-in-loop for final report + external send

## Evaluation
- Golden set: 100+ (filings, news, notes mix)
- Metrics: recall@5 ≥ 0.75; faithfulness ≥ 0.80; citation coverage 100%
- CI block: regression > 5% on success rate

## Cost
- Model routing (W19): 70% simple → gpt-4o-mini; 30% complex → gpt-4o
- Est. $0.10–$2.00 per report
- Budgets: $500/team/month; hard stop at 100%

## Risks
| Risk | Mitigation |
|---|---|
| Hallucinated filing dates | Citation + date-from-source-only prompt |
| Regulated data leakage to cloud | LLM gateway routes regulated → on-prem |
| Filing API rate limit | Queue + cache + backoff (W3/W8) |
| Compliance: high-risk? | Classified as limited-risk (chat/report only, human decides) |

## Rollout plan
1. Phase 1 (internal, 4 weeks) — analysts only; 20 targets
2. Phase 2 (limited) — 3 teams; feature flag 5% → 25% → 50%
3. Phase 3 (GA) — 100%; quarterly review

## Open questions
- Do we need news dedup across sources? (Recommend: yes, v1.1)
- Filing parser OCR support for scanned PDFs — v1 or v2? (v1 limited to text PDFs)

## Appendix
- ADRs: 003, 004, 005, 006, 007, 008
- Threat model: docs/threat-model.md
- Eval report: docs/eval.md
- Cost model: docs/cost.md
```

**কেন:** ID Stage 15: **"Design documents (RFCs): Template: problem, goals, non-goals, options, decision, risks, rollout plan"** — সরাসরি; enterprise-এ "design review" — RFC-ই unit।

**যাচাই:** RFC-001 — সব section; C4 diagram link; ADR link; open questions; rollout plan।

**সোর্স:** [ID Stage 15 — "Design documents (RFCs)"] + [W17/W18/W19/W20 পুনঃপ্রয়োগ]

---

### ৫.২ Peer Review — Getting Feedback

**কী শিখবেন:** **Peer review** = RFC/ADR শেয়ার করে feedback নেওয়া — design review-এর संस्कृति:
- **কে review করবে:** senior engineer, security, DPO, legal, business owner — stakeholders (W19-এর approval gate পুনঃপ্রয়োগ)।
- **কীভাবে:** RFC লিখে share (email/Slack/PR) — "review by date, please comment inline/PR"।
- **কী জিজ্ঞেস করবেন:** "কী miss করেছি? কী alternative? কোন risk অবমূল্যায়ন?" — open question।
- **কীভাবে respond করবেন:** প্রতিটা comment address; "accepted" → RFC আপডেট; "declined" → rationale।
- **Timeline:** ৩–৫ কার্যদিবস; blocking comment → resolve; non-blocking → next version।
**Stage 15 exit checklist: *"One design document reviewed by a peer"*** — সরাসরি।
**AI-কে strict reviewer বানানো (যদি real peer না থাকে):**
```
"Act as a senior architect. Review this RFC against:
- Completeness (problem, goals, non-goals, options, decision, risks, rollout)
- NFR measurability (are targets measurable?)
- C4 diagram correctness (missing containers/external systems?)
- ADR alignment (decisions backed by trade-offs?)
- Security (threat model, policy, audit)
- Cost (model, budget)
- Compliance (EU AI Act, DPDP/GDPR)
Be strict. Cite line numbers. List blocking vs non-blocking comments."
```
**Peer review record (`docs/rfc/001-review.md`):**
```markdown
# RFC-001 Review

## Reviewer: [name / AI strict rubric] | Date: 2026-12-18

## Blocking comments
- §Non-goals: "automated investment decisions" — need explicit "human-in-loop"
  language per ADR-005 → **Resolved: added**
- §Risks: missing "model provider outage" → **Resolved: added fallback ADR-009**

## Non-blocking
- §Cost: add "worst case" scenario (all complex model) → addressed in v1.1
- §Open questions: filing parser OCR — recommend deferring → noted

## Overall
Approved after 2 blocking items resolved. 1 non-blocking follow-up for v1.1.
```

**কেন:** ID Stage 15: **"Getting peer review"** — সরাসরি; Stage 15 exit checklist; W19-এর approval gate (পুনঃপ্রয়োগ)।

**যাচাই:** RFC-001 — ২+ reviewer (manusia বা AI strict rubric); blocking/non-blocking comment; resolution record; "approved" status।

**সোর্স:** [ID Stage 15 — "Getting peer review"] + [ID Stage 15 exit checklist]

---

## গুচ্ছ ৬ — Reference Architecture for Agents (8 layers)

### ৬.১ The 8 Layers — চ্যানেল থেকে অপারেশন পর্যন্ত

**কী শিখবেন:** ID Stage 15-এর **8-layer agent reference architecture**:
```
┌────────────────────────────────────────────────────────────┐
│ 1. Channels                                                │
│    Web / Chat UI / Voice / API / Email / SMS               │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│ 2. Agent Gateway                                           │
│    Auth (JWT) · Rate limit · Routing · Cost track ·        │
│    Policy engine (OPA) · Audit (W8/W18/W19/W20)            │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│ 3. Orchestration                                           │
│    Agent loop (ReAct) · Supervisor · Workflows ·           │
│    State/checkpoint (W6/W12/W14/W15)                       │
└────────────────────────────────────────────────────────────┘
         ↓                    ↓                       ↓
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ 4. Models        │  │ 5. Tools         │  │ 6. Knowledge &   │
│  LLM API/gateway │  │  Registry        │  │    Memory        │
│  Routing         │  │  Validation      │  │  RAG, vector DB  │
│  Pinning         │  │  MCP, sandbox    │  │  KV, graph       │
│  Caching (W4,    │  │  Approval (W6,   │  │  (W9/W10/W13)    │
│  W17, W19, W20)  │  │  W14, W18)       │  │                  │
└──────────────────┘  └──────────────────┘  └──────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│ 7. Trust                                                   │
│    Security (threat model, red-team) · Guardrails ·        │
│    Policy · Compliance (EU AI Act, DPDP, GDPR)             │
│    (W17/W18/W19)                                           │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│ 8. Operations                                              │
│    Observability (traces) · Evals (CI) ·                   │
│    Incident response (runbooks) · Deployment (K8s/cloud/   │
│    on-prem/hybrid) · Capacity (W17/W20)                    │
└────────────────────────────────────────────────────────────┘
```
**Stage 15 exit checklist: *"Your own agent reference architecture diagram"*** — সরাসরি।
**Mermaid version:**
```mermaid
flowchart TB
    subgraph L1[1. Channels]
        ch1[Web/Chat UI]
        ch2[Voice]
        ch3[API]
        ch4[Email/SMS]
    end
    subgraph L2[2. Agent Gateway]
        gw1[Auth JWT]
        gw2[Rate limit]
        gw3[Policy OPA]
        gw4[LLM gateway LiteLLM]
        gw5[Audit]
    end
    subgraph L3[3. Orchestration]
        o1[Agent loop ReAct]
        o2[Supervisor]
        o3[Workflows]
        o4[State/checkpoint]
    end
    subgraph L4[4. Models]
        m1[Cloud LLM]
        m2[On-prem vLLM]
        m3[Embeddings]
        m4[Reranker]
    end
    subgraph L5[5. Tools]
        t1[Registry]
        t2[Validation]
        t3[MCP servers]
        t4[Sandbox]
        t5[Approval]
    end
    subgraph L6[6. Knowledge & Memory]
        k1[Vector DB]
        k2[BM25]
        k3[KV memory]
        k4[Graph memory]
    end
    subgraph L7[7. Trust]
        tr1[Threat model]
        tr2[Guardrails]
        tr3[Compliance]
    end
    subgraph L8[8. Operations]
        op1[Traces OTel]
        op2[Evals CI]
        op3[Runbooks]
        op4[Deployment]
    end
    L1 --> L2 --> L3
    L3 --> L4
    L3 --> L5
    L3 --> L6
    L3 --> L7
    L8 -.-> L1
    L8 -.-> L3
```

**কেন:** ID Stage 15: **"Reference architecture for agents: Eight layers: channels, agent gateway, orchestration, models, tools, knowledge and memory, trust, operations"** — সরাসরি; Stage 15 exit checklist — *"Your own agent reference architecture diagram"*; W14/W16/W20-এর component diagram → এই reference-এ generalize।

**যাচাই:** ৮ স্তর — প্রতিটায় component (আপনার W1–W20-এর কোনটি কোন স্তরে?); Mermaid diagram; "নতুন agent design-এ এই reference কীভাবে apply?"

**সোর্স:** [ID Stage 15 — "Reference architecture for agents: Eight layers"] + [ID Stage 15 exit checklist]

---

### ৬.২ Own Reference Architecture — Case Study 6 Application

**কী শিখবেন:** **Reference architecture** = generic "কীভাবে agent বানায়" — আপনি এটাকে **case study 6-এ apply** করে দেখান:
- **Channels:** Web UI (analyst), Email (alerts), API (internal tools)।
- **Gateway:** JWT + policy (OPA) + LLM gateway (LiteLLM) + audit।
- **Orchestration:** supervisor (LangGraph) + 4 workers (search_filings, search_news, search_notes, writer)।
- **Models:** public → GPT-4o-mini/4o; regulated → Qwen 2.5 (vLLM)।
- **Tools:** MCP filings/news/notes; writer (approval-gated)।
- **Knowledge & memory:** pgvector + BM25 hybrid; semantic/episodic memory (analyst preferences)।
- **Trust:** threat model + guardrails + EU AI Act limited-risk disclosure।
- **Operations:** OTel → Langfuse; eval CI; runbooks; K8s hybrid deploy।
**Reference vs case study:**
- Reference = reusable template।
- Case study = reference applied + specific decisions (ADRs) + diagrams।

**কেন:** ID Stage 15 exit checklist; "reference architecture" — enterprise-এ "golden path" (W20-এর "agent platform" precursor — W22-এর Stage 16)।

**যাচাই:** case study 6 — reference architecture-এর ৮ স্তরে map; প্রতিটা স্তরে specific choice + ADR link।

**সোর্স:** [ID Stage 15 — "Reference architecture for agents"] + [ID Stage 15 exit checklist]

---

## গুচ্ছ ৭ — Frameworks to Know (awareness)

### ৭.১ AWS Well-Architected Generative AI Lens

**কী শিখবেন:** **AWS Well-Architected Framework** — ৬টা pillar: operational excellence, security, reliability, performance efficiency, cost optimization, sustainability। **Generative AI Lens** — GenAI-specific guidance:
- **Model selection & customization** (prompt/RAG/fine-tune — W4 পুনঃপ্রয়োগ)
- **Agent design** (tools, guardrails, memory)
- **Guardrails & safety** (W18 পুনঃপ্রয়োগ)
- **Token economics** (W19 পুনঃপ্রয়োগ)
- **Evaluation** (W17 পুনঃপ্রয়োগ)
- **Deployment patterns** (W20 পুনঃপ্রয়োগ)
**কীভাবে ব্যবহার:** architecture review checklist — "এই pillar-এ আমাদের design কী?" — gap চিহ্নিত।
**কেন:** ID Stage 15: **"Frameworks to know: AWS Well-Architected Generative AI Lens"** — সরাসরি; cloud deployment-এ AWS-এর standard; W20-এর cloud choice (Bedrock)।

**যাচাই:** ৬ pillar — প্রতিটায় GenAI-specific question (২–৩টা); আপনার case study 6-এ coverage।

**সোর্স:** [ID Stage 15 — "Frameworks to know: AWS Well-Architected Generative AI Lens"] + [W4/W17/W18/W19/W20 পুনঃপ্রয়োগ]

---

### ৭.২ Azure Well-Architected for AI

**কী শিখবেন:** **Azure Well-Architected Framework** — ৫টা pillar: reliability, security, cost optimization, operational excellence, performance efficiency। **AI-specific guidance** — Azure OpenAI, Foundry Agent Service, RAG reference architectures, AI guardrails।
**Amazon vs Azure — তুলনা:**
| দিক | AWS Well-Architected GenAI Lens | Azure Well-Architected for AI |
|---|---|---|
| Pillar | 6 (incl. sustainability) | 5 |
| Agent platform | Bedrock AgentCore | Foundry Agent Service |
| Guardrails | Bedrock Guardrails | Azure AI Content Safety |
| Enterprise identity | IAM | Entra ID |
**কেন:** ID Stage 15: **"Azure Well-Architected for AI"** — সরাসরি; multi-cloud (W20 পুনঃপ্রয়োগ); enterprise choice।

**যাচাই:** ৫ pillar — AI-specific question; "AWS vs Azure — কোনটা আমাদের জন্য?" — ৩ যুক্তি।

**সোর্স:** [ID Stage 15 — "Frameworks to know: Azure Well-Architected for AI"] + [W20 পুনঃপ্রয়োগ]

---

### ৭.৩ TOGAF Vocabulary

**কী শিখবেন:** **TOGAF** (The Open Group Architecture Framework) — enterprise architecture framework; **vocabulary** (full ADM নয় — awareness):
- **ADM (Architecture Development Method):** phases — Preliminary, A (Architecture Vision), B (Business Architecture), C (Information Systems), D (Technology Architecture), E (Opportunities & Solutions), F (Migration Planning), G (Implementation Governance), H (Change Management)।
- **Architecture domains:** business / data / application / technology।
- **Building blocks:** ABB (Architecture Building Block — conceptual), SBB (Solution Building Block — concrete)।
- **Capability:** business capability map।
- **Governance:** architecture board, compliance review।
**কেন architect-দের সাথে কথা বলার সময় TOGAF শব্দগুলো আসে** — "এটা কোন ADM phase-এ?", "এটা কোন architecture domain?"। Full TOGAF certification নয় — vocabulary।
**আপনার project-এ mapping (informal):**
- **Business architecture:** M&A due-diligence process, analyst workflow।
- **Data architecture:** filings/news/notes storage (pgvector, Postgres)।
- **Application architecture:** API, orchestrator, MCP servers।
- **Technology architecture:** K8s, vLLM, OpenAI API, Postgres।

**কেন:** ID Stage 15: **"TOGAF vocabulary"** — সরাসরি; enterprise architect-দের ভাষা; W22-এর "enterprise integration" (precursor)।

**যাচাই:** ৪ architecture domain — আপনার case study 6-এ map; ADM phase — current design কোথায় (C/D/E)।

**সোর্স:** [ID Stage 15 — "Frameworks to know: TOGAF vocabulary"] + [W22 precursor]

---

### ৭.৪ Enterprise Integration Patterns (Hohpe & Woolf)

**কী শিখবেন:** **Enterprise Integration Patterns** (Gregor Hohpe, Bobby Woolf) — messaging system-এর classic pattern catalog:
- **Message channels:** point-to-point, publish-subscribe, datatype channel।
- **Message routing:** content-based router, message filter, splitter, aggregator, resequencer।
- **Message transformation:** envelope wrapper, content enricher, content filter, claim check।
- **Messaging endpoints:** request-reply, event-driven consumer, polling consumer।
- **Management:** control bus, wire tap, message history।
**আপনার agent-এ mapping:**
- **Content-based router (W12) → routing pattern**
- **Aggregator (W12 parallelization) → aggregator**
- **Message queue (W8) → point-to-point channel**
- **Event-driven (W8 worker) → event-driven consumer**
- **Claim check (W12 notes-to-files) → claim check** (বড় payload — file-এ, path message-এ)
- **Wire tap (W17 traces) → wire tap** (observation without affecting flow)
**কেন:** ID Stage 15: **"Enterprise integration patterns"** — সরাসরি; W8/W12/W17-এর patterns → Hohpe & Woolf-এর catalog-এ চিনে রাখা; W22-এর "Enterprise systems" (precursor)।

**যাচাই:** ৩টা pattern — আপনার project-এ কোথায় (e.g., aggregator = parallelization; wire tap = trace); "enterprise integration-এ pattern ভাষা"।

**সোর্স:** [ID Stage 15 — "Frameworks to know: Enterprise integration patterns"] + [W8/W12/W17 পুনঃপ্রয়োগ]

---

## সপ্তাহ ২১-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **Full Architecture Pack — Case Study 6 (M&A Due-Diligence Agent)** — ID Stage 15-এর build *"Full architecture pack for case study 6"* — নতুন agent design (W16-এর personal knowledge agent নয়); W1–W20-এর সব জ্ঞান architecture সিদ্ধান্তে প্রয়োগ।

**কাঠামো:**
```
agent-learning-journey/week21-architecture-pack/
├── README.md                          # Pack overview + navigation
├── 01-problem-and-goals.md            # problem, goals, non-goals, stakeholders
├── 02-nfr.yaml                        # measurable NFRs (৭ attribute)
├── 03-tradeoffs/
│   ├── vector-db.md                   # decision + scoring matrix
│   ├── llm-strategy.md
│   ├── agent-design.md
│   └── deployment.md
├── 04-c4/
│   ├── context.mmd                    # Level 1
│   ├── container.mmd                  # Level 2
│   └── component.mmd                  # Level 3
├── 05-sequences/
│   ├── query-flow.mmd
│   ├── approval-flow.mmd
│   ├── ingest-flow.mmd
│   └── error-fallback.mmd
├── 06-adr/                            # NEW ADRs for this case
│   ├── adr-023-pgvector-over-chromadb.md
│   ├── adr-024-hybrid-llm-strategy.md
│   ├── adr-025-supervisor-workers.md
│   ├── adr-026-hybrid-deployment.md
│   └── adr-027-...                    # ৫ম (e.g., citations/grounding)
├── 07-rfc/
│   ├── rfc-001-design.md              # full RFC — problem→rollout
│   └── rfc-001-review.md              # peer review record
├── 08-reference-architecture/
│   ├── eight-layer.mmd                # own reference architecture
│   └── case-study-6-application.md    # ৮ স্তরে case study 6 apply
├── 09-security/
│   ├── threat-model.md                # OWASP 10 + STRIDE (W18 পুনঃপ্রয়োগ)
│   └── policy-engine.md               # OPA rules (W18 পুনঃপ্রয়োগ)
├── 10-eval/
│   └── eval-plan.md                   # golden set + metrics (W17 পুনঃপ্রয়োগ)
├── 11-cost/
│   └── cost-model.md                  # ৩ scenario (W19 পুনঃপ্রয়োগ)
├── 12-deployment/
│   ├── k8s-plan.md                    # (W20 পুনঃপ্রয়োগ)
│   └── cloud-vs-onprem.md             # decision (W20 পুনঃপ্রয়োগ)
├── 13-governance/
│   ├── eu-ai-act-classification.md    # (W19 পুনঃপ্রয়োগ)
│   └── system-card.md                 # (W19 পুনঃপ্রয়োগ)
├── 14-frameworks/
│   ├── aws-wa-genai-lens.md           # pillar mapping
│   ├── azure-wa-ai.md
│   ├── togaf-mapping.md
│   └── eip-mapping.md                 # enterprise integration patterns
└── adr-index.md                        # cumulative ADR list (W14–W21, 25+)
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **ID Stage 15 exit checklist — সব ৪টা টিক:**
   - *"C4 diagrams for one case study"* ✓ (`04-c4/` — context/container/component)
   - *"10+ ADRs across your projects"* ✓ (`06-adr/` + `adr-index.md` — cumulative ২৫+; W14–W20 থেকে ৭+ + W21 থেকে ৫+)
   - *"One design document reviewed by a peer"* ✓ (`07-rfc/rfc-001-design.md` + `rfc-001-review.md`)
   - *"Your own agent reference architecture diagram"* ✓ (`08-reference-architecture/eight-layer.mmd`)
2. **ID Stage 15 build:** *"Full architecture pack for case study 6"* — হুবহু এই প্রজেক্টের description।
3. **W16/W17/W18/W19/W20-এর সব জ্ঞান architecture সিদ্ধান্তে:** threat model (W18), eval plan (W17), cost model (W19), deployment (W20), governance (W19) — সব "decision + rationale + diagram"-এ।
4. **W22-এর (Enterprise integration + platform design)-এর প্রস্তুতি:** reference architecture → enterprise platform blueprint; ADRs → "build vs buy" সিদ্ধান্ত।
5. **Demo:** ৫ মিনিট — problem/goals → NFR → trade-off matrix → C4 diagram → sequence → ADR → RFC review → ৮-layer reference → framework mapping।

**বোনাস (ঐচ্ছিক):**
- **Structurizr workspace** — C4 model-এর formal DSL — `structurizr/workspace.dsl`।
- **Sensitivity analysis** — trade-off matrix-এ weights ±২০% — decision بدلায়? (পাদটীকা: "robust decision")।
- **2-minute narrated video** — pack walkthrough — recruiter-কে।

---

## ৫টা রিচুয়াল — সপ্তাহ ২১-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week21-architecture-pack/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 21: Stage 15 — full architecture pack for case study 6 (NFR, trade-offs, C4, sequences, 5 new ADRs, RFC + peer review, 8-layer reference, framework mappings)"।
- `week01`–`week20` অক্ষত।
- **Cumulative ADR index** — `agent-learning-journey/docs/adr/README.md` — সব ADR (W14–W21, ২৫+) এক জায়গায়; status (accepted/superseded), date, related।
- **README**-এ overview + navigation (problem → NFR → trade-off → C4 → sequences → ADRs → RFC → reference → security → eval → cost → deploy → governance → frameworks)।

### রিচুয়াল ২ — সাপ্তাহিক "documentation bug" injection (adapted)
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই documentation-এর বাস্তব ফাঁদ):**
1. **ADR-এ "Alternatives considered" বাদ:** ADR-023 (pgvector) থেকে alternatives section সরিয়ে দিন — "কেন Qdrant নয়?" — কোনো উত্তর নেই। "৬ মাস পর নতুন engineer" test fail — re-do।
2. **NFR unmeasurable:** `nfr.yaml`-এ `latency: "fast"` (measurable নয় — "p95_ms: 3000" নয়) — "fast" কেউ measure করতে পারবে না; ambiguity। Fix — measurable target।

`bugs.md`:
```
## Bug 37 — [তারিখ]
কী ভেঙেছিল: ADR-023-এ Alternatives considered বাদ — শুধু decision + consequences
কীভাবে ধরলাম: RFC-001 review — "কেন Qdrant নয়?" প্রশ্নের উত্তর ADR-এ নেই; trade-off analysis link missing
কীভাবে ঠিক করলাম: Alternatives table (ChromaDB/Qdrant/Pinecone) + rejected rationale + link to 03-tradeoffs/vector-db.md
শিক্ষা: ADR-এর "alternatives" অংশ বাদ দিলে decision retroactively re-litigate হবে; rejected rationale অপরিহার্য

## Bug 38 — [তারিখ]
কী ভেঙেছিল: nfr.yaml-এ latency: "fast" — unmeasurable
কীভাবে ধরলাম: peer review — "fast কত? p95? ms? কোন load-এ?" — উত্তর নেই
কীভাবে ঠিক করলাম: "p95_ms: 3000, p95_load: '1000 concurrent users', window: 7d"
শিক্ষা: "fast/secure/good" — NFR নয়; number + percentile + window + load
```

**বাইসাপ্তাহিক:** Michael Nygard-এর "Documenting Architecture Decisions" (মূল ADR পোস্ট) + C4 model website (c4model.com) — context/container/component-এর মূল পাঠ।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**adapted — NFR validation**)
**এই সপ্তাহে "load test" নয় — "NFR validation"** (W20-এর load test থেকে evidence):
- ৭টা NFR-এর প্রতিটার জন্য W16/W19/W20-এর metric — **meet করে?** — table।
  - Availability: W17 dashboard → ৯৯.৫%? 
  - Latency p95 < 3s: W20 load test → p95 = ?
  - Cost per task ≤ $0.10: W19 cost → $0.069?
  - Injection pass ≥ 95%: W18 red-team → pass rate?
  - Audit coverage 100%: W18 audit → 100%?
- **Gap:** যেটা meet করে না — ADR/NFR target adjust (realistic) অথবা action item (fix)।
- **`docs/nfr-validation.md`** — NFR table + actual + meet/gap + action।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ (**adapted — RFC peer review**)
**উনিশ নম্বর cycle।** যেকোনো একটা:
- (ক) **AI strict reviewer** — RFC-001-এর উপর (গুচ্ছ ৫.২-এর prompt): "Act as senior architect. Review RFC-001 against completeness (problem/goals/non-goals/options/decision/risks/rollout), NFR measurability, C4 correctness, ADR alignment, security, cost, compliance. Be strict. Cite line numbers. List blocking vs non-blocking." — তারপর comment address; `rfc-001-review.md`-এ record।
- (খ) **মানুষ peer review** — colleague/senior engineer-কে RFC পাঠান; ২–৩ দিনে feedback; comment incorporate।
- (গ) **Architecture review checklist** — W19-এর approval gate checklist (পুনঃপ্রয়োগ) — pack-এর противে চেক।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + ২-মিনিটের demo video (বাধ্যতামূলক)
`demo.md` (৩–৫ লাইন):
```
# Week 21 — Architecture Pack (Stage 15 — Level 4 begins)
কী করে: case study 6 (M&A due-diligence agent) — NFR (৭ attribute, measurable); trade-off analysis (৪ decision, scoring matrix); C4 (context/container/component) + sequences (query/approval/ingest/error); ADR-023..027 (new) + cumulative index (W14–W21, ২৫+); RFC-001 + peer review; 8-layer reference architecture; frameworks (AWS WA GenAI, Azure WA AI, TOGAF, EIP)
কীভাবে চালাবে: cat 01-problem-and-goals.md ; cat 02-nfr.yaml ; open 04-c4/container.mmd ; cat 07-rfc/rfc-001-design.md ; cat 08-reference-architecture/eight-layer.mmd
কী ভাঙা: case study 6 = architecture design (no code); Structurizr workspace optional; framework mapping awareness-level (full certification নয়); "peer review" — AI strict rubric fallback
পরের ধাপ: Week 22 — Enterprise integration + platform design (ERP/CRM/ITSM, MCP wrapping, SSO/SCIM, lakehouses, agent platform blueprint, build vs buy)
```
**২ মিনিটের demo video:** problem/goals → NFR (measurable) → trade-off matrix → C4 container → sequence → ADR → RFC review → ৮-layer reference → framework mapping।

---

## সপ্তাহ ২১-এর exit gate

সপ্তাহ ২২-এ (Enterprise integration + platform design) যাওয়ার আগে **কাগজে/ডকুমেন্ট না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. **NFR-এর ৭টা quality attribute** — কোনটা? "fast" কেন NFR নয়? measurable target-এর ফরম্যাট?
2. **Measurable target example:** "p95 under 3 seconds at 1,000 users" — window/percentile/load — কেন这三টে দরকার?
3. **NFR → design decision** — একটি উদাহরণ (e.g., "data cannot leave" → on-prem vLLM)।
4. **Trade-off analysis** — "realistic options" মানে? "do nothing" কেন always একটা option? Scoring matrix-এ weight কী?
5. **Sensitivity check** — weights বদলালে সিদ্ধান্ত বদলায়? এটা কেন গুরুত্বপূর্ণ?
6. **C4 model** — context vs container vs component — এক লাইনে প্রতিটা; Level 4 (code) কেন usually বাদ?
7. **Sequence diagram** — query flow (user → API → orchestrator → LLM → tool → response) — ৬ ধাপ।
8. **ADR template** — context/decision/alternatives/consequences; status; "which decisions deserve an ADR" (test: "৬ মাস পর নতুন engineer")?
9. **আপনার cumulative ADR** — কতগুলো? সবচেয়ে গুরুত্বপূর্ণ ৩টা কী?
10. **RFC template** — problem/goals/non-goals/options/decision/risks/rollout; goals measurable; non-goals scope boundary।
11. **Peer review** — কে review করবে; blocking vs non-blocking; comment address; "approved" status।
12. **8-layer reference architecture** — ৮টা layer-এর নাম; প্রতিটায় ২–৩টা component।
13. **Reference vs case study** — reference generic template; case study = reference applied + specific choices + ADRs।
14. **AWS Well-Architected GenAI Lens** — ৬ pillar; GenAI-specific guidance (৩টা)।
15. **Azure Well-Architected for AI** — ৫ pillar; AWS-এর থেকে পার্থক্য।
16. **TOGAF vocabulary** — ৪ architecture domain (business/data/application/technology); ADM phase-এ আপনি কোথায়?
17. **Enterprise Integration Patterns** — ৩টা pattern + আপনার project-এ উদাহরণ (aggregator, wire tap, claim check)।

**১৭-এর মধ্যে ১১টা পারলে** সপ্তাহ ২২-এ যান। কম হলে — বিশেষত **প্রশ্ন ১, ৪, ৬, ৮, ১২** — আবার দেখে নিন, কারণ W22-এর enterprise integration (platform blueprint — ১২, build vs buy — ADR — ৮), W23-এর business case (NFR/cost — ১/৪) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Quality attributes (৭টা) | ID Stage 15 "Non-functional requirements" | W17/W18/W19/W20 পুনঃপ্রয়োগ |
| Measurable targets | ID Stage 15 "Writing measurable targets" | W19 SLO পুনঃপ্রয়োগ |
| NFR → design decision | ID Stage 15 "Non-functional requirements" | W19/W20 পুনঃপ্রয়োগ |
| Listing realistic options | ID Stage 15 "Trade-off analysis" | W19/W20 পুনঃপ্রয়োগ |
| Scoring options against requirements | ID Stage 15 "Trade-off analysis" | W19 cost model পুনঃপ্রয়োগ |
| Recording why one won | ID Stage 15 "Trade-off analysis" | ADR (গুচ্ছ ৪) |
| C4 — context/container/component | ID Stage 15 "Diagrams: C4 model" | ID Stage 15 exit checklist, W16/W20 পুনঃপ্রয়োগ |
| Sequence diagrams for agent flows | ID Stage 15 "Diagrams: sequence" | W14/W15/W16 পুনঃপ্রয়োগ |
| Tools (draw.io, Mermaid, Structurizr) | ID Stage 15 "Diagrams: Tools" | W16/W20 Mermaid পুনঃপ্রয়োগ |
| ADR template (context/decision/alternatives/consequences) | ID Stage 15 "ADRs" | W14/W15/W16 পুনঃপ্রয়োগ |
| Which decisions deserve an ADR | ID Stage 15 "ADRs" | IND |
| 10+ ADRs cumulative | ID Stage 15 exit checklist | W14–W20 পুনঃপ্রয়োগ |
| RFC template (problem→rollout) | ID Stage 15 "Design documents (RFCs)" | W17/W18/W19/W20 পুনঃপ্রয়োগ |
| Getting peer review | ID Stage 15 "Getting peer review" | ID Stage 15 exit checklist, W19 approval gate পুনঃপ্রয়োগ |
| 8-layer reference architecture | ID Stage 15 "Reference architecture for agents" | ID Stage 15 exit checklist |
| Own reference architecture diagram | ID Stage 15 exit checklist | W14/W16/W20 পুনঃপ্রয়োগ |
| AWS Well-Architected GenAI Lens | ID Stage 15 "Frameworks to know" | W4/W17/W18/W19/W20 পুনঃপ্রয়োগ |
| Azure Well-Architected for AI | ID Stage 15 "Frameworks to know" | W20 পুনঃপ্রয়োগ |
| TOGAF vocabulary | ID Stage 15 "Frameworks to know" | W22 precursor |
| Enterprise Integration Patterns (Hohpe & Woolf) | ID Stage 15 "Frameworks to know" | W8/W12/W17 পুনঃপ্রয়োগ |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **NFR + trade-off analysis** — ৭টা quality attribute, measurable target (number + percentile + load + window — "fast" নয়); scoring matrix (options × criteria × weight → chosen + rationale); sensitivity check; NFR → decision link; (২) **C4 + sequence + ADRs + RFC** — context/container/component diagram; query/approval/ingest sequence; ADR template (context/decision/alternatives/consequences — alternatives কখনো বাদ নয়); cumulative **১০+ ADR** (W14–W21 index); RFC-001 (problem→rollout) + peer review record (blocking/non-blocking — resolved); (৩) **8-layer reference architecture** — channels/gateway/orchestration/models/tools/knowledge-memory/trust/operations — Mermaid diagram + case study 6 application; framework mapping (AWS WA GenAI ৬ pillar, Azure WA ৫ pillar, TOGAF ৪ domain, EIP — aggregator/wire tap/claim check — আপনার project-এ)। বাকি সব (Structurizr formal, TOGAF full certification, EIP full catalog, AWS/Azure architecture center deep) W22+ (Level 4 — Enterprise/Leadership) বা years-long practice-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা **Level 4-এর ভিত্তি**: W22-এর enterprise platform blueprint (৮-layer reference — ৩), W23-এর business case/ROI (NFR + trade-off — ১), W24-এর final showcase (cumulative ADR + RFC — ২) — সব। আর **exit gate-এর ১, ৪, ৬, ৮, ১২ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ২২-এ যাবেন না।

**Level 3 (Production Agent Engineer) — ১৭–২০ — সম্পূর্ণ। Level 4 (Agent Architect) — W21 প্রথম সপ্তাহ — আপনার architecture pack এখন "সিদ্ধান্ত others can follow" — formal documentation-এ। W22 থেকে enterprise integration + platform design — "whole organisations-এর জন্য design"।**
