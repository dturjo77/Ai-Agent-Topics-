# সপ্তাহ ২৪ — বিস্তারিত প্ল্যান (Final Showcase + Destination)

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ১–২৩-এর পুরো journey-কে একটা **navigable final showcase**-এ রূপান্তর — ৪–৬টা polished case study (problem, options, decision, evidence), ২০+ interview প্রশ্নের উত্তর, একটা open-source contribution (MCP server বা eval dataset), ২৪-সপ্তাহের honest retrospective, "Destination: AI Agent Architect" — কী মানে, কী নয় — আর **সব Stage (0–17)-এর exit checklist audit** — অর্থাৎ ২৪-সপ্তাহের journey-এর **শেষ সপ্তাহ**; InterviewDuniya-র "Turn it into a job" + "Destination" + "Jargon buster"-এর পূর্ণ রূপ।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Destination]** = InterviewDuniya "Destination: AI Agent Architect", **[ID Turn into a job]** = "Turn it into a job" (Portfolio + Interview practice), **[W1–W23]** = পুনঃপ্রয়োগ/assembly, **[IND]** = ইন্ডাস্ট্রি প্র্যাকটিস।

> **W23-এর সাথে সংযোগ:** W23-এ business case + executive summary + ১০-মিনিটের presentation — strategic layer; W24-এ সেগুলো **showcase-এর অংশ**। W21 (architecture) + W22 (enterprise) + W23 (business) — তিনটে **Level 4-এর তিন স্তম্ভ**; W24 এগুলোর **presentation layer** — recruiter-এর জন্য "one-stop"।
>
> **নতুন কিছু শেখা নেই:** W24 **সম্পূর্ণ assembly + polish + interview prep + retrospective**। কোনো নতুন framework, টুল, বা টপিক নেই। ২৩ সপ্তাহের সব "পণ্য" — এখন প্যাকেজিং।
>
> **সতর্কতা — সবচেয়ে বেশি "নির্বাচন"সাপেক্ষ সপ্তাহ:** ২৩ সপ্তাহের ২৪+ module-এর মধ্যে কোনগুলো showcase-এ যাবে, কোনগুলো "ইতিহাস" হিসেবে থাকবে — নির্বাচন করতে হবে। **সবকিছু দেখানো = কিছুই দেখানো নয়।** Recruiter ১০ মিনিটে যা বুঝতে পারবে — সেটাই showcase; বাকিটা repo-র গভীরে।
>
> **Level 4-এর guide reading (এই সপ্তাহে):** "Destination: AI Agent Architect" + "Turn it into a job" + "Jargon buster" + "Interview practice questions" (৬টা) — সব একসাথে।
>
> **Final gate-এর nature:** W1–W23-এর সব exit gate-এর প্রশ্নের একটা composite — "২৪ সপ্তাহে আপনি সত্যিই architect হয়েছেন?" — honest self-assessment।

---

## গুচ্ছ ১ — Final Showcase Assembly (২৪ সপ্তাহ → এক navigable repo)

### ১.১ Cumulative Repo → `week24-final-showcase/`

**কী শিখবেন:** **রিচুয়াল ১-এর culmination** — `agent-learning-journey/` repo-তে ২৪টা module folder + এই সপ্তাহের `week24-final-showcase/` — recruiter-এর entry point।
**Showcase structure:**
```
agent-learning-journey/
├── README.md                        # 24-week journey overview + showcase link
├── week01-cli-tool/
├── week02-oop-sql/
├── ...
├── week23-business-case/
└── week24-final-showcase/
    ├── README.md                    # executive summary — 24 weeks, 5 major projects, 3 case studies
    ├── showcase.md                  # "24 weeks, 24 lessons" — key takeaways per week
    ├── case-studies/                # 4–6 polished case studies (গুচ্ছ ২)
    │   ├── cs-01-personal-knowledge-agent.md     # W16 (CS3-ish)
    │   ├── cs-02-document-qa-agent.md            # W11 (CS1-ish — HR policy)
    │   ├── cs-03-ma-due-diligence-agent.md       # W21 (CS6)
    │   ├── cs-04-support-agent.md                # W15 + W22 (CS2)
    │   ├── cs-05-sre-triage-agent.md             # W15 + W22 (CS4)
    │   └── cs-06-enterprise-agent-platform.md    # W22 (CS10)
    ├── architecture/
    │   ├── final-architecture.mmd               # W21/W22 reference architecture
    │   └── architecture.svg
    ├── security-model.md            # W18 + W19 — threat model + compliance
    ├── eval-report.md               # W17 + W19 — 100+ golden, pass@k, faithfulness
    ├── business-case.md             # W23 — ROI + executive summary
    ├── deployment.md                # W20 — cloud/on-prem/hybrid + runbook
    ├── governance.md                # W19 — EU AI Act, DPDP, system cards
    ├── demo-video.mp4               # 5-min comprehensive walkthrough
    ├── 10-min-executive-presentation.mp4  # W23
    ├── interview-prep.md            # 20+ questions with answers (গুচ্ছ ৩)
    ├── open-source.md               # contribution (গুচ্ছ ৪)
    ├── retrospective.md             # 24-week honest reflection (গুচ্ছ ৫)
    ├── roadmap-2027.md              # next steps (গুচ্ছ ৫.৩)
    ├── limitations.md               # honest what's still missing
    └── exit-checklist-audit.md      # Stage 0–17 audit (গুচ্ছ ৬)
```
**`README.md` (showcase root) — recruiter-এর জন্য:**
```markdown
# AI Agent Architect — 24-Week Journey

## What this is
A 24-week, self-directed journey from writing my first Python script (Week 1) to
designing enterprise agent platforms and writing business cases for them (Week 24).
Everything is here: architecture, code, evals, security, governance, deployment,
business analysis, and honest reflections.

## Start here (10 minutes)
1. [showcase.md](week24-final-showcase/showcase.md) — 24 weeks, 24 lessons
2. [case-studies/](week24-final-showcase/case-studies/) — 6 polished case studies
3. [final-architecture.mmd](week24-final-showcase/architecture/final-architecture.mmd) — 8-layer reference architecture
4. [demo-video.mp4](week24-final-showcase/demo-video.mp4) — 5-min walkthrough
5. [interview-prep.md](week24-final-showcase/interview-prep.md) — 20+ questions with my answers

## The numbers
- 24 weeks, 24 module folders, 5 major projects, 6 polished case studies
- 100+ golden set eval, pass@k/pass^k, faithfulness (Ragas)
- Threat model covering all 10 OWASP agentic risks + red-team suite
- Cost model with 3 scenarios + 30%+ savings via routing/caching
- SLOs, circuit breaker, failover, graceful degradation
- K8s + Helm + Terraform + CI/CD + vLLM on-prem + cloud/on-prem comparison
- C4 diagrams, 25+ ADRs, RFC with peer review, 8-layer reference architecture
- Business case with 3 scenarios + 10-min executive presentation
- 1 open-source contribution (MCP server or eval dataset)

## The 3 levels I covered
- **Level 1 (AI Builder):** Python, LLM API, structured output, RAG
- **Level 2 (Agent Engineer):** ReAct, tools, memory, LangGraph, MCP, multi-agent
- **Level 3 (Production Agent Engineer):** eval, observability, security, governance, cost, deployment
- **Level 4 (Agent Architect):** architecture thinking, enterprise platform, business case
```

**কেন:** রিচুয়াল ১-এর ২৪ সপ্তাহের culmination; ID "Turn it into a job: Portfolio — 4 to 6 polished case studies beat 30 tutorials" — সরাসরি; recruiter-এর ১০-মিনিটের entry point।

**যাচাই:** `week24-final-showcase/` — README + showcase + 6 case studies + architecture + security + eval + business + deployment + governance + demo + interview-prep + retrospective + roadmap + limitations + audit — সব এক জায়গায়; recruiter ১০ মিনিটে পুরো journey বোঝে।

**সোর্স:** [ID "Turn it into a job": Portfolio] + [রিচুয়াল ১ পুনঃপ্রয়োগ] + [W16/W17/W18/W19/W20/W21/W22/W23 পুনঃপ্রয়োগ]

---

### ১.২ "24 Weeks, 24 Lessons" — showcase.md

**কী শিখবেন:** recruiter-এর জন্য **একটা পৃষ্ঠার journey summary** — প্রতি সপ্তাহের এক লাইন শিক্ষা:
```markdown
# 24 Weeks, 24 Lessons

## The journey (in one paragraph)
From my first Python CLI (Week 1) to designing a 40-team enterprise agent platform
with business case, threat model, and eval suite (Week 24). Three major projects,
six case studies, one open-source contribution.

## Key lessons (one per week)
1. Traceback পড়তে শেখা — সবচেয়ে দামি skill
2. Mutable class attribute = bug factory
3. Token/context/temperature — LLM-এর সব হিসাবের একক
4. Structured output = validation + retry
5. Retry/repair — মডেলকে তার ভুল দেখানো
6. ReAct loop — agent-এর হৃদয়; max_steps/cost = শ্বাস
7. Async + SSE + testing = production API
8. Auth/queue/compose = Stage 1 complete
9. Embedding consistency — retrieval-এর সবচেয়ে বড় ফাঁদ
10. Hybrid + rerank = retrieval quality
11. Access control retrieval-এ, prompt-এ নয়
12. Simple pattern যা কাজ করে — agent ডিফল্ট নয়
13. "Forget" = সব store; checkpoint atomic
14. LangGraph = loop/graph; interrupt = approval
15. Policy engine prompt-এর বাইরে; fail-closed
16. Integration > invention — capstone assembly
17. Eval/observability = proof, not claims
18. Threat model before defence — injection সম্পূর্ণ বন্ধ হয় না
19. Cost per successful task; EU AI Act tier; fail-closed default
20. Deploy twice — cloud + on-prem vLLM; K8s/Helm/Terraform
21. Architect's output = decisions others can follow (C4, ADR, RFC)
22. Enterprise platform = 40 teams, one registry, shared gateways
23. Business case = discovery → ROI → executive summary → pilot
24. 24 weeks complete — but architect is a lifelong practice, not a badge

## What I'm proud of
- Getting from "never wrote Python" to "designed a platform blueprint"
- The honest bugs.md (45+ documented bugs — I learned from every one)
- The rejections (why Qdrant not chosen, why RPA is last resort)

## What I'd do differently
- Start the RAG eval set earlier (Week 10 → Week 6)
- More systematic CI from Week 7 (not Week 17)
- Weekly reflections from Week 1 (I did it, but should have been more structured)
```
**কেন:** recruiter-এর ২ মিনিটের journey summary; ID "Portfolio — One write-up per case: problem, options, decision, evidence" + "Explain why you rejected a design, not only what you built"।

**যাচাই:** `showcase.md` — ২৪ লাইন শিক্ষা; "what proud" + "what differently" honest; recruiter ২ মিনিটে বুঝে।

**সোর্স:** [ID "Turn it into a job": Portfolio] + [রিচুয়াল ১ পুনঃপ্রয়োগ]

---

### ১.৩ Showcase Architecture — ৮-স্তরের reference-এর শেষ রূপ

**কী শিখবেন:** W21-এর ৮-layer reference architecture + W22-এর platform blueprint + W23-এর business view — একসাথে **showcase-এর architecture diagram**:
```
Level 1: System Context (business users + external systems)
Level 2: Containers (API, orchestrator, gateways, tools, knowledge, memory, trust, ops)
Level 3: Components (per container)
Level 4: The 8-layer reference (generic template)
Level 5: The platform blueprint (40 teams)
Level 6: The business view (ROI + org)
```
**একটাই "showcase diagram"** — `week24-final-showcase/architecture/final-architecture.mmd` — সব স্তর এক diagram-এ (subgraph) — recruiter ৩০ সেকেন্ডে বুঝবে "২৪ সপ্তাহে কী বানালাম"।

**কেন:** ID "Destination: AI Agent Architect — decide when to use an agent, design it end to end, bound its authority, prove its value" — এই diagramটাই সেই দাবির প্রমাণ।

**যাচাই:** final architecture diagram — ৮ layer + platform + business; recruiter-কে দেখান — "কী বানিয়েছেন?" ৬০ সেকেন্ডে বোঝে।

**সোর্স:** [ID "Destination"] + [W21/W22 পুনঃপ্রয়োগ]

---

## গুচ্ছ ২ — Case Studies Polish (৪–৬টা)

### ২.১ Pick 4–6 Case Studies — From 10 roadmap cases

**কী শিখবেন:** InterviewDuniya-র ১০টা case study (CS1–CS10) থেকে **৪–৬টা বেছে** polish করুন — "সবগুলো নয়, সেরা ৬টা":
| Roadmap CS | Description | আপনার সপ্তাহ | নির্বাচন? |
|---|---|---|---|
| CS1 | HR policy assistant | W10/W11 | ✅ — RAG case study |
| CS2 | Customer support agent | W15/W22 | ✅ — tools + HITL case |
| CS3 | Company knowledge assistant | W16 | ✅ — capstone (personal knowledge agent) |
| CS4 | SRE incident triage | W15/W22 | ✅ — enterprise integration |
| CS5 | Clinic voice receptionist | W15 (concept) | ❌ — concept only |
| CS6 | M&A due diligence | W21 | ✅ — architecture case |
| CS7 | Coding agent for maintenance | W15 | ❌ — brief |
| CS8 | Insurance claims triage | W19 (governance) | ❌ — partial |
| CS9 | On-premise banking compliance | W18/W20 | ❌ — partial |
| CS10 | Enterprise agent platform | W22 | ✅ — platform case |
**নির্বাচিত ৬টা:** CS1, CS2, CS3, CS4, CS6, CS10 — متنوع (RAG, tools/HITL, capstone, enterprise integration, architecture, platform)।
**কেন "৪–৬টা":** recruiter ৬টার বেশি পড়বে না; ৩টা কম — breadth দেখায় না; ৬টা — depth + breadth balance।

**কেন:** ID "Turn it into a job: Portfolio — 4 to 6 polished case studies beat 30 tutorials" — সরাসরি; W10/W11/W15/W16/W21/W22-এর কাজ — এখন "case study" ফরম্যাটে।

**যাচাই:** ৬টা case study — متنوع (RAG/tools/capstone/enterprise/architecture/platform); "কেন এই ৬টা, বাকি ৪টা নয়" — যুক্তি।

**সোর্স:** [ID "Turn it into a job": Portfolio] + [roadmap 10 case studies]

---

### ২.২ Case Study Write-Up — Problem, Options, Decision, Evidence

**কী শিখবেন:** **প্রতিটা case study-এর structure** (ID "One write-up per case: problem, options, decision, evidence"):
```markdown
# Case Study — [Name]

## 1. The problem (3–5 lines)
- Business context, users, what's broken

## 2. Options considered (3–5)
- Option A: [name, 1-line, pros/cons]
- Option B: ...
- Option C: ...
- (Why rejected: explicit)

## 3. The decision (1–2 lines)
- Chosen option + rationale

## 4. Architecture (diagram)
- C4 context/container link

## 5. Evidence (numbers)
- Eval: [pass@k, faithfulness, recall@5, etc.]
- Cost: [cost/task, ROI]
- Safety: [red-team, threat model]
- SLO: [availability, latency]

## 6. What I rejected (why)
- Design X rejected: [reason]

## 7. What I'd do differently
- [honest]

## 8. Links
- Code: [week folder]
- ADRs: [list]
- Demo video: [link]
```
**কেন:** ID "Turn it into a job: One write-up per case: problem, options, decision, evidence" + "Explain why you rejected a design, not only what you built" — সরাসরি; W21-এর RFC (পুনঃপ্রয়োগ); W23-এর business case (পুনঃপ্রয়োগ)।

**যাচাই:** ৬টা case study — প্রতিটায় ৮টা section; "rejected" স্পষ্ট; "numbers" evidance-সহ।

**সোর্স:** [ID "Turn it into a job"] + [W21/W23 পুনঃপ্রয়োগ]

---

### ২.৩ Why Reject a Design (the hardest part)

**কী শিখবেন:** **recruiter সবচেয়ে বেশি impressed হয় "কেন এই design নয়" শুনে** — কারণ এটা judgment দেখায়:
**Example (Case Study — CS6 M&A due diligence):**
> "I chose pgvector over Qdrant because: (1) existing Postgres in-region — data residency satisfied; (2) team already knew Postgres — no new service to learn; (3) 10M chunks fit in pgvector — scalability ceiling wasn't the blocker। Qdrant rejected: faster, hybrid-friendly, but new ops burden. Pinecone rejected: zero ops, but data leaves region — compliance blocker for regulated target data. ChromaDB rejected: fast setup, but scalability limited beyond ~1M vectors. If we hit 100M chunks — Qdrant/Milvus would be right choice."
**বাকি ৫টাও similarly:** প্রতিটা case-এ ২–৩টা rejected design + reason।
**কেন:** ID "Explain why you rejected a design, not only what you built" — সরাসরি; W21-এর ADR (alternatives section — পুনঃপ্রয়োগ); W22-এর build vs buy scorecard (পুনঃপ্রয়োগ)।

**যাচাই:** প্রতিটা case study-তে "rejected" section — ৩+ decision; "কেন X নয়" — specific reason।

**সোর্স:** [ID "Turn it into a job"] + [W21 ADR পুনঃপ্রয়োগ]

---

## গুচ্ছ ৩ — Interview Prep (২০+ প্রশ্ন)

### ৩.১ Roadmap-এর ৬টা practice question

**কী শিখবেন:** InterviewDuniya-র "Turn it into a job: Interview practice questions" — ৬টা **shape-defining** প্রশ্ন:
1. **Design a bank support agent that can issue capped refunds**
   - Answer: W15-এর capped refund example (autonomy levels — level 2 + cap + escalate); W18-এর policy engine; W17-এর eval।
2. **Design a knowledge assistant over 50 million documents with per-user permissions**
   - Answer: W10/W11-এর RAG (hybrid+rerank); W10-এর access control at retrieval; W22-এর MCP gateway; W17-এর eval।
3. **Deploy an agent for a bank that cannot use public cloud**
   - Answer: W20-এর on-prem vLLM; W18-এর air-gapped; W19-এর RBI data localisation; W22-এর hybrid।
4. **Success rate dropped from 85% to 70% after a model upgrade. What do you do?**
   - Answer: W17-এর eval + regression block + W21-এর ADR (pin model); W20-এর rollback; W17-এর runbook (bad release)।
5. **The LLM bill tripled. Find the cause and halve it**
   - Answer: W19-এর cost per successful task + routing + caching; W17-এর dashboard (cost per user/agent/task); W19-এর budget/quota; W18-এর denial of wallet।
6. **An agent leaked data after reading a web page. Redesign it**
   - Answer: W18-এর prompt injection + lethal trifecta; access control at retrieval (W10); policy outside prompt (W15/W18); sandbox (W18); approval (W15)।

**কীভাবে উত্তর দেবেন — "the shape of the question a panel actually asks" (ID):**
- **সংক্ষিপ্ত (৬০–৯০ সেকেন্ড)** — number + component + trade-off।
- **Structure:** "আমি এভাবে ভাবব: (1) decision (2) components (3) evals (4) cost (5) safety (6) trade-off"।
- **Follow-up:** "কেন X, Y নয়?" — ADR-এর alternatives।
- **Evidance:** "আমার case study-তে এই design — eval-এ [number], cost [number]"।
**প্রতিটার উত্তর ৫–১০ লাইন — code/experiment-এর evidance সহ** (interview-prep.md-এ)।

**কেন:** ID "Turn it into a job: Interview practice questions" — সরাসরি; "Those are the shape of the question a panel actually asks। The Interview Duniya guide answers 65 questions at that length" — এই ৬টা answer-এর "shape"।

**যাচাই:** ৬টা প্রশ্ন — ৫–১০ লাইন উত্তর, "আমার case study-তে [evidence]" সহ; follow-up anticipated।

**সোর্স:** [ID "Turn it into a job": Interview practice questions] + [W15/W17/W18/W19/W20/W21/W22 পুনঃপ্রয়োগ]

---

### ৩.২ ২০+ Interview Questions — با answers

**কী শিখবেন:** **২০+ interview questions** — সব Stage জুড়ে; প্রতিটার ৫–১০ লাইন উত্তর — evidance-সহ:
**Example (`interview-prep.md` — ২০টা):**
```markdown
# 20+ Interview Questions with My Answers

## Design / Architecture
1. Design a bank support agent that can issue capped refunds. [W15/W18/W17]
2. Design a knowledge assistant over 50M docs with per-user permissions. [W10/W11/W22]
3. Deploy an agent for a bank that cannot use public cloud. [W18/W20/W19]
4. When do you use an agent vs workflow vs chatbot? [W12]
5. Design a multi-agent system for a support team. [W11/W15/W22]
6. Explain the 8-layer reference architecture for agents. [W21]

## Production / Operations
7. Success rate dropped 85% → 70% after model upgrade. What do you do? [W17/W21]
8. The LLM bill tripled. Find the cause and halve it. [W19]
9. An agent leaked data after reading a web page. Redesign it. [W18]
10. Design observability for an agent: traces, dashboards, alerts. [W17]
11. Design evals for a non-deterministic agent. [W17]
12. How do you handle a runaway agent loop? [W6/W15/W17]
13. What's the difference between pass@k and pass^k? [W17]
14. How do you measure cost per successful task? [W19]

## Security / Governance
15. How do you defend against prompt injection? [W18]
16. What is the lethal trifecta? [W18]
17. How do you implement human-in-the-loop? [W15]
18. How do you classify an AI use case under the EU AI Act? [W19]
19. What is "forget" and how do you implement it end-to-end? [W13/W16]

## Business / Strategy
20. Build a business case for an agent. What's in it? [W23]
21. How do you estimate an AI project under uncertainty? [W23]
22. How do you decide build vs buy? [W22]
23. What does "when not to use an agent" mean? [W12/W17]
24. How do you run a design review for an agent? [W23]
25. What's the biggest lesson from 24 weeks? [W24]

## Each answer structure
- 5–10 lines
- Evidence: "In my case study [X], I did [Y]; eval [number], cost [number]"
- Trade-off: "I rejected [Z] because [reason]"
```
**কীভাবে প্রস্তুত:** প্রতিটা প্রশ্নের উত্তর **লিখিত** — em provável follow-up-ও; "কেন X নয়" — ADR থেকে; "number" — eval/cost/business case থেকে।

**কেন:** ID "Turn it into a job: Interview practice questions" — ৬টার বাইরে expand; ২৪ সপ্তাহের সব knowledge — ২৫+ প্রশ্নের answer-এ; recruiter/interviewer-এর প্রশ্নের "shape"।

**যাচাই:** ২০+ প্রশ্ন — ৫–১০ লাইন উত্তর; evidance + trade-off; "আমার case study-তে" — specific reference।

**সোর্স:** [ID "Turn it into a job"] + [W1–W23 পুনঃপ্রয়োগ]

---

### ৩.৩ "The shape of the question" — কী শুনবেন, কীভাবে ভাববেন

**কী শিখবেন:** **Interview question-এর "shape"** — ID: *"Those are the shape of the question a panel actually asks"*:
| Shape | Example | What they're testing |
|---|---|---|
| **Design from scratch** | "Design a bank support agent" | Structure, components, trade-offs |
| **Debug a scenario** | "Success rate dropped — what do you do?" | Systematic thinking, evals, rollback |
| **Cost problem** | "Bill tripled — halve it" | Cost per successful task, routing, caching |
| **Security incident** | "Leaked data — redesign" | Threat model, injection, access, policy |
| **Compliance** | "EU AI Act tier?" | Regulation, governance, system card |
| **Business** | "Business case for this?" | Discovery, ROI, executive thinking |
| **Trade-off** | "Build vs buy?" | Judgment, scoring, lock-in |
**"কীভাবে ভাববেন" — framework (প্রতিটা প্রশ্নে apply):**
```
1. Clarify — "কোন industry? কত users? কী data?"
2. Structure — "আমি এভাবে ভাবব: decision → components → evals → cost → safety → trade-off"
3. Number — "eval-এ [number], cost-এ [number]"
4. Trade-off — "X বনাম Y — আমি X বাছলাম কারণ..."
5. Failure — "কী ভাঙতে পারে? (W15 failure modes)"
6. Evidance — "আমার case study-তে [specific]"
```
**কেন:** ID "the shape of the question" — সরাসরি; interview-এ "কী বলবেন" নয় — "কীভাবে ভাববেন" —这才是 architect-level।

**যাচাই:** ৭টা shape — প্রতিটার জন্য ১টা উত্তর outline (৬০–৯০ সেকেন্ড); "clarify → structure → number → trade-off → failure → evidence" — প্রতিটা answer-এ।

**সোর্স:** [ID "Turn it into a job": "shape of the question"] + [W1–W23 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৪ — Open-Source Contribution

### ৪.১ One MCP Server OR One Eval Dataset

**কী শিখবেন:** ID "Turn it into a job: Contribute one open-source MCP server or eval dataset" — **একটা কর্নার্স্টোন**:
**Option A — MCP server:**
- **কী:** W14-এর Notes MCP server (বা W16-এর enterprise system MCP server — SAP/Salesforce/ServiceNow) → open-source (GitHub public repo)।
- **কী দিতে হবে:** README, install, example, tests, license (MIT/Apache)।
- **কোথায়:** MCP registry (`modelcontextprotocol.io`); Awesome MCP servers list; package (PyPI/npm)।
- **কেন এটা দামি:** "আমি নিজে MCP server বানিয়েছি, publish করেছি" — agent ecosystem-এ contribution।
**Option B — Eval dataset:**
- **কী:** W17-এর golden set (১০০+ Bengali/English agent Q&A with citations) → open-source dataset।
- **কী দিতে হবে:** schema, license (CC-BY), README, download।
- **কোথায়:** Hugging Face Datasets; GitHub; awesome-llm-evals list।
- **কেন এটা দামি:** "আমি একটা eval dataset বানিয়েছি Bengali agent-দের জন্য" — unique contribution।
**সুপারিশ (সবচেয়ে realistic):** **Option B — eval dataset** — W17-এর golden set-এর একটি anonymized version (১০০+ question + expected answer + source doc IDs) — Bengali RAG eval dataset। আমাদেরcase-এ এটা unique asset।
**কীভাবে করবেন:**
1. **Pick asset** — MCP server (W14) বা eval dataset (W17)।
2. **Anonymize** — PII/company-identifiable data বাদ; generic domain (HR policy/leave, product info)।
3. **Package** — repo/README/license/example script।
4. **Publish** — GitHub public; Hugging Face (dataset-এর জন্য); MCP registry (server-এর জন্য)।
5. **Announce** — LinkedIn/X; r/LocalLLaMA/r/MachineLearning; relevant Discord।
6. **Maintain** — issues/PRs; version tags।
**Example README (`eval-dataset-bengali-agent-qa/README.md`):**
```markdown
# Bengali Agent Q&A Eval Dataset

100+ questions (Bengali + mixed) for evaluating RAG agents on Bengali documents.
Includes expected answers, source doc IDs, and question types (factual, multi-hop,
exact-term, no-answer).

## Dataset structure
- `golden_set.json` — 100+ entries
- `schema.json` — field definitions

## Why this dataset
Bengali RAG eval datasets are scarce. This one focuses on:
- Real-world HR/product policies
- Exact-term matching (ISO codes, invoice numbers)
- No-answer cases (agent should refuse)

## How to use
```python
from datasets import load_dataset
ds = load_dataset("yourname/bengali-agent-qa-eval")
```

## License: CC-BY 4.0
## Citation
@misc{...}
```
**কেন:** ID "Turn it into a job" — সরাসরি; "একটা open-source contribution" — recruiter-এর জন্য "beyond portfolio" — community contribution।

**যাচাই:** ১টা open-source — repo/README/license/example; published (GitHub/Hugging Face); "why this matters" — README-তে।

**সোর্স:** [ID "Turn it into a job": Open-source contribution] + [W14/W17 পুনঃপ্রয়োগ]

---

### ৪.২ How to Contribute — GitHub PR/Issue + Community

**কী শিখবেন:** **কীভাবে contribute করবেন:**
- **Existing repo-তে small PR** — bug fix, doc fix, test addition — W17-এর `promptfoo`, LangGraph, MCP server — যেকোনো repo-তে।
- **New repo** — নিজের MCP server/eval dataset publish।
- **Discussions** — relevant GitHub discussions/Reddit/X — "আমি এই dataset বানিয়েছি" — feedback।
- **License** — MIT/Apache/CC-BY — standard।
**Ethical/reputational:**
- **Honest naming** — "bengali-agent-qa-eval" (নিজের contribution) — "SOTA"-দাবি নয়।
- **Maintain** — issues respond (২–৪ সপ্তাহ)।
- **Credit** — inspiration/source credit।

**কেন:** ID "Contribute one open-source MCP server or eval dataset" — সরাসরি; community contribution — recruiter-এর জন্য "proof of collaboration"।

**যাচাই:** ১টা contribution — PR merged বা new repo published; maintain plan (issues/PRs)।

**সোর্স:** [ID "Turn it into a job"] + [IND]

---

## গুচ্ছ ৫ — Final Retrospective + The "Destination"

### ৫.১ ২৪-সপ্তাহের Honest Retrospective

**কী শিখবেন:** **retrospective.md** — ২৪ সপ্তাহের journey — honest:
```markdown
# 24-Week Retrospective

## What I built (numbers)
- 24 module folders, 5 major projects, 6 polished case studies
- 100+ golden set eval, 45+ bugs documented, 25+ ADRs, 4 RFCs
- 1 open-source contribution
- 24-week timeline at ~15-20 hours/week

## What went well
- **Traceback discipline** — debug habit from Week 1 — saved me in every later week.
- **Eval-first mindset** (Week 17) — reframed "does this work?" into "what's the evidence?"
- **ADR/architecture discipline** (Weeks 21-22) — forced me to say "why"
- **Security-first** (Week 18) — threat model before defence

## What was hard
- **Multi-agent failure modes** (Week 15) — lost context, contradictions, loops
- **Durable execution + idempotency** (Week 15) — subtle but critical
- **Business case** (Week 23) — writing in CFO language, not engineer language
- **HITL timeout** (Week 15) — fail-closed vs fail-open decision

## What I'd do differently
- Start eval set earlier (Week 10 → Week 6)
- Structured CI from Week 7 (not Week 17)
- Weekly reflections from Week 1 (started okay, but more discipline)
- Try a second framework earlier (OpenAI Agents SDK, W14)
- More actual practitioner discovery workshops (Week 23 was mock)

## What I'd tell myself at Week 1
"You will feel lost in Week 12-15 (multi-agent, durable execution). That's normal.
Keep going. The clarity comes in Week 16 (capstone) and Week 21 (architecture).
Don't skip the boring stuff (Git, pytest, SQL) — it compounds."

## The biggest surprise
- "Simple pattern that works" (Week 12) — most production agents are workflows,
  not autonomous agents.
- "Prompt injection cannot be fully blocked" (Week 18) — defence-in-depth, not a
  single control.
- "Cost per successful task" (Week 19) — not cost per call. This shifted my mental
  model about "efficient" agents.
```
**কেন:** ID "Destination: AI Agent Architect — lifelong practice" — retrospective honest; recruiter-কে "self-aware" দেখায়।

**যাচাই:** `retrospective.md` — what went well, hard, differently; "what I'd tell myself at Week 1"; honest "biggest surprises"।

**সোর্স:** [ID "Destination"] + [IND retrospective practice]

---

### ৫.২ "Destination: AI Agent Architect" — কী মানে, কী নয়

**কী শিখবেন:** ID-এর "Destination" — architect-এর answerability:
```markdown
# What is an AI Agent Architect

## You can do (after 24 weeks)
- **Decide when to use an agent** — and say no to the ones that don't need it
- **Design end to end** — orchestration, tools/permissions, retrieval/memory,
  model choice, human-in-the-loop
- **Bound the agent's authority** — what it may do alone, what needs approval,
  what it may never do, and prove it after the fact (audit)
- **Own the economics** — cost per successful task, cloud vs on-prem
- **Prove it works** — evals on every change, traces that answer "what happened",
  release process that blocks regression
- **Write decisions down** — so other teams can follow, and review theirs

## You are NOT
- A model trainer/researcher (you use models — you don't pre-train)
- An infra-only SRE (you design the whole system)
- A prompt-only "prompt engineer" (you're past that)
- Someone who says "yes" to every agent request

## Roles this opens
- AI Agent Architect
- GenAI Architect
- Principal AI Engineer
- LLM Platform Architect
- Enterprise AI Architect
```
**কেন:** ID "Destination: AI Agent Architect" — সরাসরি; "Roles this opens: AI agent architect, GenAI architect, principal AI engineer" — পেশাগত লক্ষ্য।

**যাচাই:** "architect কী করেন" — ৬টা bullet; "কী নন" — ৩টা; "roles" — ৫টা; নিজেকে ৬টা bullet-এ evaluate করুন।

**সোর্স:** [ID "Destination: AI Agent Architect"]

---

### ৫.৩ Roadmap 2027 — Next Steps (Level 3 depth)

**কী শিখবেন:** **২৪ সপ্তাহ শেষ — কিন্তু journey শেষ নয়**। Level 3 (Production) আরও গভীরতা চায় — W17/W18/W19/W20-এর topics **Level 3 exit checklist**-এর সব টিক আমরা করেছি, কিন্তু "Level 3 deep" (নিচে):
**Roadmap 2027 (৬–১২ মাস):**
- **W25–W28 (Stage 9 deep):** Eval — ১০০+ golden → ১০০০+; LLM-judge calibration with ৫০ human ratings (W17); public benchmarks; eval CI infrastructure; online A/B (W17) → live।
- **W29–W32 (Stage 10 deep):** Observability — OTel + Langfuse + Grafana (W17); 1000+ traces; incident runbooks; cost dashboards per user/agent/task (W17) → production-grade।
- **W33–W36 (Stage 12 deep):** Security — threat model + red-team (W18) → ongoing; promptfoo/PyRIT/garak (W18) → deeper; sandbox (W18) → gVisor/Firecracker; OWASP (W18) → periodic audits।
- **W37–W40 (Stage 11 + 14 deep):** Deployment — K8s/Helm/Terraform (W20) → multi-region; vLLM (W20) → production cluster; GPU sizing (W20) → optimization; cost model (W19) → FinOps (W19 Q34)।
- **W41–W44 (Stage 13 + 16 deep):** Governance + enterprise — EU AI Act (W19) → full compliance; system cards (W19) → per-agent; enterprise platform (W22) → 40 teams onboarding।
**"Architect is a lifelong practice"** — ID-এর শেষ লাইন:
> *"About 3 weeks of study, then lifelong practice."*
- **Years 2–3:** W21-এর architecture thinking → Enterprise level; W22-এর platform → ৪০ team; W23-এর business → real sponsors।
- **Years 3–5:** Full Enterprise Architect (TOGAF), Chief Architect; leadership।
**Roadmap-এ "যা নেই" — honest:**
- Fine-tuning deep (W4-এর SFT/LoRA/distillation awareness → deep practice)
- Multi-modal agents (vision/audio — W15 concept → deep)
- Real GPU cluster operation (W20 → years-long)
- Full OAuth2/OIDC implementation (W8/W18 → deep)
- Legal/legal-advice (always consult a lawyer)

**কেন:** ID "Destination: AI Agent Architect — lifelong practice"; W23-এর estimation (২–৩ বছর); honest "what's still missing" — recruiter-কে "aware of limitations" দেখায়।

**যাচাই:** `roadmap-2027.md` — ৬–১২ মাসের ৪ level; "lifelong practice" honest; "what's missing" ৫টা; "next 90 days" — ১টা focus।

**সোর্স:** [ID "Destination"] + [ID "Level 3 deep"] + [W23 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৬ — Final Review: All Exit Checklists Audit

### ৬.১ Stage 0–17 Coverage — Honest Audit

**কী শিখবেন:** **সব Stage-এর exit checklist audit** — honest gap:
```markdown
# Exit Checklist Audit — Stages 0-17

## Stage 0 (Python, Git, Web, Math, SQL) — W1/W2
- [x] Finished a Python project 300+ lines — W1 CLI + W2 QuoteFetcher
- [x] Used a Git branch + PR — W1 onward
- [x] Called a public API + error handle — W1
- [x] SQL JOIN — W2
- [x] Cosine similarity — W2/W3

## Stage 1 (Backend for AI) — W7/W8
- [x] FastAPI service with Pydantic + auto docs — W7
- [x] SSE streaming endpoint — W7
- [x] pytest suite mocked with 80% coverage — W7
- [x] Endpoints protected with JWT — W8
- [x] docker compose up (app + Postgres + Redis) — W8
- [x] Long task via queue worker — W8

## Stage 2 (LLM fundamentals) — W3/W4
- [x] Explain tokens/context/temperature — W3
- [x] Streaming chat endpoint — W7
- [x] Structured output Pydantic + retry — W4/W5
- [x] Tool calling end-to-end with 2 tools — W6
- [x] Comparison 3 models — W4/W5

## Stage 3 (RAG) — W9/W10/W11
- [x] Ingestion PDFs with tables — W8
- [x] Hybrid search + reranker — W10
- [x] Answers cite sources + refuse — W9/W11
- [x] 50-q eval recall@5 + faithfulness before/after — W10/W11
- [x] Users only see allowed documents — W10/W11
- [x] GraphRAG demo multi-hop — W10

## Stage 4 (Agent fundamentals) — W6/W12
- [x] Agent loop 3 tools + max_steps + cost cap — W6
- [x] Same task as fixed workflow — W6/W12
- [x] Rewrote badly described tool — W6
- [x] Can explain when not to use agent — W12

## Stage 5 (Memory + state) — W13
- [x] Agent recalls preference from previous session — W13
- [x] Summarisation within token budget — W13
- [x] "Forget" end-to-end — W13
- [x] Crashed task resumes from checkpoint — W13

## Stage 6 (LangGraph) — W14
- [x] LangGraph agent conditional routing + checkpointer + approval interrupt — W14
- [x] Same agent in second framework — W14 (optional, awareness)
- [x] One-page framework comparison — W14

## Stage 7 (MCP + A2A + UI) — W14
- [x] Remote MCP server OAuth + 3 tools + two clients — W14
- [x] Agent published with A2A card — W14
- [x] Web page streaming answers + tool calls + approval button — W14

## Stage 8 (Multi-agent) — W15
- [x] Supervisor vs single-agent baseline + written decision — W15
- [x] Workflow resumes after process kill — W15
- [x] Approval step with timeout + escalation — W15
- [x] Loop guard for runaway agent — W15
- [x] Specialised agent (coding) — W15

## Stage 9 (Eval) — W17
- [x] Golden set 100+ with 20+ past failures — W17
- [x] Trajectory evals — W17
- [x] LLM judge agreeing with 50 human ratings — W17
- [x] CI pipeline blocks regression — W17
- [x] pass^k reported alongside pass@k — W17

## Stage 10 (Observability) — W17
- [x] OTel traces in two tools (Langfuse + Grafana) — W17
- [x] Cost dashboard by user, agent, task — W17
- [x] Prompt canary with automatic rollback — W17
- [x] Runbook for runaway agent loop — W17

## Stage 11 (Deployment) — W20
- [x] CI/CD staging + prod with Terraform + Helm — W20
- [x] Agent on managed cloud platform — W20 (concept + one)
- [x] Same agent on K8s with vLLM + open-weight — W20
- [x] GPU sizing sheet 70B — W20
- [x] Load-test report p95 + tokens/sec — W20
- [x] Written cloud vs on-prem — W20

## Stage 12 (Security) — W18
- [x] Threat model covering all 10 OWASP agentic risks — W18
- [x] Prompt injection red-team suite + issues fixed — W18
- [x] Tool acting with user's permissions — W18
- [x] Write actions blocked by policy engine outside prompt — W18
- [x] Code execution in sandbox without network — W18

## Stage 13 (Governance) — W19
- [x] Classified 3 use cases under EU AI Act tiers — W19
- [x] System card for one agent — W19
- [x] Data-flow + privacy impact document — W19
- [x] Governance checklist with risk tiers — W19

## Stage 14 (Cost + reliability) — W19
- [x] Cost model with 3 scenarios — W19
- [x] Cut cost by 30%+ using routing + caching, evals prove quality — W19
- [x] SLO document — W19
- [x] Demo failover to second model provider — W19

## Stage 15 (Architecture) — W21
- [x] C4 diagrams for one case study — W21
- [x] 10+ ADRs across projects — W21
- [x] One design document reviewed by a peer — W21
- [x] Own agent reference architecture diagram — W21

## Stage 16 (Enterprise) — W22
- [x] Integration design for agent touching 3 enterprise systems + identity flow — W22
- [x] Platform blueprint for multiple teams — W22
- [x] Build vs buy scorecard — W22

## Stage 17 (Business) — W23
- [x] Ran mock discovery workshop + process map — W23
- [x] Scored and ranked 5 use cases — W23
- [x] ROI model with 3 scenarios — W23
- [x] Recorded 10-min executive presentation — W23
- [x] Used design review checklist on peer's project — W23

## Honest gaps (what's NOT covered or shallow)
- [ ] Fine-tuning deep practice (SFT/LoRA/distillation)
- [ ] Real GPU cluster operation (only sizing + vLLM single-node)
- [ ] Production multi-region K8s (only single-cluster)
- [ ] Full OAuth2/OIDC implementation with Entra/Okta (concept + mock)
- [ ] 1000+ golden set (only 100+)
- [ ] Real customer discovery workshop (only mock)
- [ ] Voice/browser agent (concept only)
- [ ] Multi-language evaluation beyond Bengali/English
```
**কেন:** ID "Stage 0–17 exit checklists" — honest audit; "what's missing" — recruiter-কে "aware" দেখায়; W24-এর "final review"।

**যাচাই:** `exit-checklist-audit.md` — Stage 0–17; সব টিক চিহ্নিত; honest "what's missing" ৮টা।

**সোর্স:** [ID Stage 0–17 exit checklists] + [W1–W23 পুনঃপ্রয়োগ]

---

### ৬.২ Final Self-Assessment — "Am I really an architect?"

**কী শিখবেন:** **self-assessment** — ID "Destination"-এর ৬টা answerability — প্রতিটায় honest rating:
```markdown
# Final Self-Assessment — Am I an Architect?

| Dimension | ID "Destination" | My rating (1-5) | Evidence |
|---|---|---|---|
| Decide when to use agent | ✅ | 4 | W12 decision tree; W23 "does this need agent" test |
| Design end to end | ✅ | 4 | W16 capstone; W21 architecture pack |
| Bound authority | ✅ | 4 | W18 threat model + policy; W15 HITL |
| Own economics | ✅ | 3 | W19 cost model; W23 ROI — needs real data |
| Prove it works | ✅ | 4 | W17 eval + observability; W16 eval suite |
| Write decisions down | ✅ | 4 | W21 25+ ADRs + RFC; W23 business case |

**Average: 3.8/5** — "architect who is still building real-world evidence"

## What would move me to 5
- 4: "Own economics" — real production cost data (not estimates)
- 4: "Design end to end" — one production system in the wild
- 4: "Bound authority" — red-team a real system with a real team
```
**কেন:** ID "Destination: AI Agent Architect" — honest self-assessment; recruiter-কে "self-aware" দেখায়; "architect" badge নয় — lifelong practice।

**যাচাই:** self-assessment — ৬টা dimension; honest rating; "what would move me to 5"।

**সোর্স:** [ID "Destination"] + [W1–W23 honest reflection]

---

### ৬.৩ Final Gate — Composite ২৪-সপ্তাহের প্রশ্ন

**কী শিখবেন:** **Final gate** — ২৪ সপ্তাহের সব exit gate-এর একটা composite:
**"আপনি কি এখন AI Agent Architect — Level 4 (Agent Architect) সম্পূর্ণ?"**
**Composite questions (২৪টা — W1–W23-এর সবচেয়ে গুরুত্বপূর্ণ):**
1. **Agent-এর ৫ উপাদান** — LLM+tools+loop+goal+memory — আপনার capstone-এ প্রতিটা কোথায়? (W16)
2. **Agent vs workflow vs chatbot** — আপনার capstone-এ কোনটা কেন? (W12)
3. **RAG pipeline** — ingest → chunk → embed → hybrid → rerank → access → prompt → citation → I don't know — প্রতিটা ধাপের যুক্তি? (W10/W11)
4. **Access control retrieval-time-এ** — prompt-এ নয় কেন? (W10)
5. **Memory** — semantic/episodic/procedural — কোনটা কোথায় (KV/vector/graph)? Forget — ৫ store? (W13)
6. **LangGraph** — StateGraph/node/edge/reducer/checkpointer/interrupt — এক লাইনে? (W14)
7. **MCP** — host/client/server; tools/resources/prompts; stdio vs HTTP; allowlist + path + approval + audit? (W14)
8. **A2A** — agent card; function call vs A2A কখন? (W14)
9. **Multi-agent failure modes** — lost context, contradictions, loops — প্রতিটার প্রতিরোধ? (W15)
10. **Durable execution** — checkpointer + idempotency + resume; idempotency key? (W15)
11. **HITL** — approval + timeout (fail-closed) + escalation + edit; full context? (W15)
12. **Policy engine outside prompt** — refund cap prompt-এ বললে কী হয়? কোডে কেন? (W15/W18)
13. **Fail-closed** — কোন ক্ষেত্রে; fail-open selective? (W15)
14. **Prompt injection** — defence layers (tag + access + policy + approval + validation) — ৫টা? (W18)
15. **Eval** — recall@5, MRR, faithfulness (Ragas); pass@k vs pass^k; ৩০+ test-এর ৫ ভাগ? (W17)
16. **Deployment** — `docker compose up` — ৫ service; secrets কোথা থেকে? (W16/W20)
17. **K8s + Helm + Terraform** — ৩ replica + HPA + probes + secrets; dev/prod values ভিন্ন? (W20)
18. **On-prem vLLM** — Qwen 2.5 7B; GPU sizing 70B (FP16/INT8/INT4); quantization eval? (W20)
19. **Cloud vs on-prem** — data sensitivity → on-prem/cloud; DPDP/GDPR region pin? (W19/W20)
20. **Eval/observability** — 100+ golden; CI regression block; OTel traces; cost dashboard per user/agent/task; canary auto-rollback? (W17)
21. **Security** — threat model OWASP 10 + STRIDE; red-team findings fixed; OPA policy; sandbox no-network; agent identity + OAuth delegation + audit? (W18)
22. **Governance** — EU AI Act classification; system card; DPDP/GDPR (data export + forget); approval gate; bias testing; AI disclosure? (W19)
23. **Architecture** — NFR (measurable target); C4 (context/container/component); ADR (context/decision/alternatives/consequences); RFC + peer review; ৮-layer reference architecture? (W21)
24. **Enterprise + Business** — SSO/SCIM/RBAC/ABAC; agent registry; shared MCP/LLM gateway; golden path; multi-tenancy; build vs buy; discovery/process/prioritisation; ROI 3 scenarios; executive summary; 10-min presentation? (W22/W23)

**পাসের শর্ত:** ২৪টার মধ্যে **১৮টা** পারলে — architect (Level 4) complete। কম হলে — যে gap, তার সপ্তাহে ফিরে যান।

**কেন:** ID "Destination: AI Agent Architect" — ২৪ সপ্তাহের সব exit gate-এর composite; "architect" দাবির honest চেক।

**যাচাই:** ২৪টা প্রশ্ন — ১৮টা পারলে architect; "কোনটা কঠিন?" honest; gap → WXX revisit।

**সোর্স:** [ID "Destination"] + [W1–W23 exit gates] + [W24 self-assessment]

---

## সপ্তাহ ২৪-এর প্র্যাকটিস প্রজেক্ট = Final Showcase

**যা বানাবেন:** **`week24-final-showcase/`** — ২৪ সপ্তাহের সব एक navigable repo-তে; ৬টা polished case study; ২০+ interview Q&A; ১টা open-source contribution; retrospective; roadmap 2027; exit checklist audit; final architecture diagram; demo video (৫ মিনিট); ১০-মিনিটের executive presentation।

**কাঠামো:** (উপরে ১.১-এ দেখানো)
```
week24-final-showcase/
├── README.md
├── showcase.md
├── case-studies/ (6 polished)
├── architecture/ (final-architecture.mmd + svg)
├── security-model.md
├── eval-report.md
├── business-case.md
├── deployment.md
├── governance.md
├── demo-video.mp4
├── 10-min-executive-presentation.mp4
├── interview-prep.md
├── open-source.md
├── retrospective.md
├── roadmap-2027.md
├── limitations.md
├── exit-checklist-audit.md
└── self-assessment.md
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **ID "Turn it into a job" — সব ৫টা:**
   - *"4 to 6 polished case studies"* ✓ (৬টা)
   - *"One write-up per case: problem, options, decision, evidence"* ✓
   - *"Explain why you rejected a design"* ✓ (প্রতিটা case-এ "rejected" section)
   - *"Contribute one open-source MCP server or eval dataset"* ✓ (গুচ্ছ ৪)
   - *"Interview practice questions"* ✓ (২০+)
2. **ID "Destination: AI Agent Architect" — সব ৬টা:**
   - Decide when to use agent ✓
   - Design end to end ✓
   - Bound authority ✓
   - Own economics ✓
   - Prove it works ✓
   - Write decisions down ✓
3. **ID Stage 0–17 exit checklist audit — honest:**
   - ৭০+ টিক ✓
   - ৮টা honest gap ✓
4. **২৪ সপ্তাহের journey — recruiter ১০ মিনিটে বোঝে:**
   - README → showcase → case studies → architecture → demo → interview-prep → retrospective।
5. **Demo:** ৫-মিনিটের comprehensive video + ১০-মিনিটের executive presentation — recruiter/interviewer-এর জন্য।

**বোনাস (ঐচ্ছিক):**
- **Open-source contribution (গুচ্ছ ৪) — published** — GitHub/Hugging Face
- **LinkedIn post** — "২৪ সপ্তাহের journey" — recruiter attraction
- **Hugging Face dataset** — Bengali eval dataset (CSV/JSON/Parquet) + dataset card

---

## ৫টা রিচুয়াল — সপ্তাহ ২৪-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো (**Final Culmination**)
- `week24-final-showcase/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 24 — Final showcase: 6 case studies, 20+ interview Q&A, open-source contribution, retrospective, roadmap 2027, exit checklist audit, self-assessment"।
- `week01`–`week23` অক্ষত — **ইতিহাস গুরুত্বপূর্ণ**।
- **Root `README.md`** — showcase-এ link; ২৪-সপ্তাহের overview।
- **Cumulative ADR index** (W21–W23 থেকে) — মোট ~৩৫+।
- **Open-source contribution** — repo link README-তে।

### রিচুয়াল ২ — সাপ্তাহিক "showcase bug" injection (adapted)
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই showcase-এর বাস্তব ফাঁদ):**
1. **Case study-তে "rejected" section বাদ:** CS-03 (M&A) থেকে "what I rejected" সরিয়ে দিন — recruiter "কেন pgvector, Qdrant নয়?" — কোনো উত্তর নেই। ADR-023-এর alternatives section থেকে ফেরত।
2. **Interview-prep-এ "evidance" বাদ:** প্রশ্ন ৯ (bill tripled) — শুধু "routing + caching" — "আমার case study-তে $0.069 → $0.045, ৩০% savings" — সংখ্যা বাদ। Fix — evidance যোগ।

`bugs.md`:
```
## Bug 43 — [তারিখ]
কী ভেঙেছিল: CS-03 (M&A) — "what I rejected" section বাদ
কীভাবে ধরলাম: peer review — "কেন Qdrant নয়?" — উত্তর নেই; ADR-023-এর alternatives link missing
কীভাবে ঠিক করলাম: rejected section — Qdrant/Pinecone/ChromaDB + reason; ADR-023 link
শিক্ষা: "কেন X নয়" — recruiter-এর সবচেয়ে দামি প্রশ্ন; ADR-এর alternatives থেকে আনুন

## Bug 44 — [তারিখ]
কী ভেঙেছিল: interview-prep Q9 (bill tripled) — evidance missing (শুধু "routing + caching")
কীভাবে ধরলাম: mock interview — follow-up "how much? what evidence?" — উত্তর নেই
কীভাবে ঠিক করলাম: "$0.069 → $0.045 — ৩০% savings (W19); eval quality held — pass@k unchanged"
শিক্ষা: প্রতিটা answer-এ number + case study reference; "আমার case study-তে" — proof
```

**বাইসাপ্তাহিক:** ID "Destination" + "Turn it into a job" + "Jargon buster" — একবার পড়ুন। নিজের self-assessment-এর সাথে মিলিয়ে দেখুন।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**adapted — final metrics roll-up**)
**এই সপ্তাহে "load test" নয় — "final numbers roll-up"**:
- **সব সপ্তাহের metric এক টেবিলে:** recall@5 (W10), faithfulness (W10/W17), pass@k/pass^k (W17), cost per successful task (W19), latency p95 (W17/W20), injection pass rate (W18), availability (W19), coverage % (W17), open-source stars/forks (W24)।
- **Recruiter-এর "dashboard"** — `week24-final-showcase/metrics.md` — ২৪ সপ্তাহের সব সংখ্যা।
- **২৪ সপ্তাহে কত bugs (৪৫+), কত ADRs (৩৫+), কত test (৩০+ per project), কত eval (১০০+), কত cost saved (৩০%+)** — story in numbers।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ (**Final Portfolio Review**)
**বাইশ নম্বর cycle।** যেকোনো একটা:
- (ক) **AI strict reviewer** — showcase-এর উপর: "Review this final showcase as a senior recruiter/architect. Check: case studies (4-6, problem/options/decision/evidence, rejected design), interview-prep (20+, 5-10 lines, evidence), open-source (published, license, README), retrospective (honest, what-differently), roadmap (2027, honest gaps), exit-checklist audit (Stage 0-17), self-assessment (honest ratings), demo video (5-min), executive presentation (10-min). Be strict. Cite line numbers. Blocking vs non-blocking." — `docs/portfolio-review.md`-এ record।
- (খ) **মানুষ reviewer** — recruiter/senior architect-কে showcase দেখান; ৩০ মিনিটের feedback।
- (গ) **Self-review against ID "Destination"** — ৬টা answerability; honest gap।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + **Final Demo Video (৫ মিনিট)** + **১০-মিনিটের executive presentation**
`demo.md` (৩–৫ লাইন):
```
# Week 24 — Final Showcase + Destination
কী করে: ২৪-সপ্তাহের journey navigable repo; ৬টা polished case study (CS1/CS2/CS3/CS4/CS6/CS10); ২০+ interview Q&A with evidence; ১টা open-source (MCP server or Bengali eval dataset); retrospective (honest); roadmap 2027 (Level 3 deep + lifelong); exit-checklist audit (Stage 0-17, ৮ honest gaps); self-assessment (3.8/5); final architecture; ৫-মিনিটের comprehensive demo; ১০-মিনিটের executive presentation
কীভাবে চালাবে: open week24-final-showcase/README.md ; open case-studies/ ; open interview-prep.md ; open demo-video.mp4 ; open 10-min-executive-presentation.mp4
কী ভাঙা: ৬টা case study (বাকি ৪টা roadmap CS থেকে brief); open-source — eval dataset (Bengali, CC-BY); "real discovery workshop" mock (W23)
পরের ধাপ: Level 3 deep (2027) — eval/observability/security/deployment/governance deep; Level 4 — architect practice (years 2-3); 2,000+ hours to "journeyman"; 5,000+ hours to "architect"
```
**Final demo video (৫ মিনিট):**
- `README` → `showcase.md` → ৬টা case study (১ মিনিট each) → architecture → eval numbers → security → deployment → business case → interview-prep → retrospective।
- Recruiter ৫ মিনিটে পুরো journey দেখে।

**১০-মিনিটের executive presentation video** (W23 থেকে — final polish)।

---

## সপ্তাহ ২৪-এর exit gate (**Final Gate — ২৪-সপ্তাহ সম্পূর্ণ**)

**"আপনি কি এখন AI Agent Architect?"** — ২৪ সপ্তাহের সব exit gate-এর composite (উপরে ৬.৩-এ ২৪টা প্রশ্ন)।

**পাসের শর্ত: ২৪টার মধ্যে ১৮টা পারলে — Level 4 complete (Agent Architect)।**

**কম হলে — honest:**
- **১৮-২২:** "strong agent engineer + architect in training" — ২–৩ মাসের focused practice।
- **১২-১৭:** "advanced agent engineer" — Level 4-এর আরও practice (W21–W23 revisit)।
- **<১২:** "Level 3 production agent engineer" — Level 4-এর foundation solid; W21–W23 revisit।

**Recruiter-কে কী বলবেন:** "২৪ সপ্তাহে — Level 1–4 complete। ৩ major project, ৬ case study, ১ open-source contribution। Honest gaps: fine-tuning deep, real GPU cluster, full OAuth2/OIDC implementation। Next 90 days: [১টা focus]."

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Cumulative repo → week24-final-showcase | রিচুয়াল ১ পুনঃপ্রয়োগ | ID "Turn it into a job" |
| "24 weeks, 24 lessons" | ID "Turn it into a job" | রিচুয়াল ১ পুনঃপ্রয়োগ |
| Showcase architecture (final diagram) | ID "Destination" | W21/W22 পুনঃপ্রয়োগ |
| Pick 4–6 case studies | ID "Turn it into a job: Portfolio" | roadmap 10 case studies |
| Case write-up — problem/options/decision/evidence | ID "Turn it into a job" | W21/W23 পুনঃপ্রয়োগ |
| Why reject a design | ID "Turn it into a job" | W21 ADR পুনঃপ্রয়োগ |
| 6 interview practice questions | ID "Turn it into a job" | W15/W17/W18/W19/W20/W21/W22 পুনঃপ্রয়োগ |
| 20+ interview Q&A | ID "Turn it into a job" | W1–W23 পুনঃপ্রয়োগ |
| "Shape of the question" | ID "Turn it into a job" | IND |
| Open-source MCP server / eval dataset | ID "Turn it into a job" | W14/W17 পুনঃপ্রয়োগ |
| How to contribute (GitHub PR/community) | ID "Turn it into a job" | IND |
| Honest retrospective | ID "Destination" | IND |
| "Destination: AI Agent Architect" — what it means | ID "Destination" | IND |
| Roadmap 2027 (Level 3 deep, lifelong) | ID "Destination" + Level 3 deep | W23 estimation পুনঃপ্রয়োগ |
| Exit checklist audit Stage 0–17 | ID Stage 0–17 exit checklists | W1–W23 পুনঃপ্রয়োগ |
| Final self-assessment | ID "Destination" | honest reflection |
| Final composite gate (২৪ questions) | ID "Destination" | W1–W23 exit gates |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **Showcase navigable** — `week24-final-showcase/` README → showcase → ৬টা case study (problem/options/decision/evidence + rejected) → architecture → demo video (৫ মিনিট) + ১০-মিনিটের executive presentation; recruiter ১০ মিনিটে পুরো journey বোঝে; (২) **Interview-ready** — ২০+ প্রশ্ন, ৫–১০ লাইন উত্তর, প্রতিটায় "আমার case study-তে [number]" evidance + "কেন X নয়" trade-off; ৬টা roadmap question-এর "shape" অনুযায়ী (design/debug/cost/security/compliance/business/trade-off); (৩) **Honest self-assessment** — exit checklist audit (Stage 0–17, ৭০+ টিক, ৮টা honest gap); self-assessment (৬টা dimension, honest rating); retrospective (what went well/hard/differently); roadmap 2027 (Level 3 deep + lifelong practice); "architect নয় — lifelong practice" honest। বাকি সব (fine-tuning deep, real GPU cluster, full OAuth2/OIDC, 1000+ golden, real discovery workshop) **roadmap 2027 (Level 3 deep)**-এ — honest "what's missing"।

**Level 4 (Agent Architect) — W21 (Architecture) + W22 (Enterprise) + W23 (Business) + W24 (Final Showcase) — এখন সম্পূর্ণ।**

**২৪ সপ্তাহ — Level 1 (AI Builder) → Level 2 (Agent Engineer) → Level 3 (Production Agent Engineer) → Level 4 (Agent Architect) — journey complete।**

**ID "Destination" — শেষ লাইন:** *"You can decide when to use an agent, design it end to end, bound its authority, prove its value and lead other teams to do the same।"* — ২৪ সপ্তাহে আপনি এটাই করেছেন।

**Recruiter-কে এক লাইনে:** *"২৪ সপ্তাহে — ১টা Python CLI থেকে ৪০-team enterprise platform blueprint পর্যন্ত; ৩ major project, ৬ case study, ১ open-source; honest gaps: fine-tuning deep, real GPU cluster। Next 90 days: [X]।"*

**শুভকামনা — আপনি এখন AI Agent Architect (Level 4 complete)। Architect কিন্তু lifelong practice — ২–৩ বছর real-world experience-এ journey অব্যাহত।** 🎯
