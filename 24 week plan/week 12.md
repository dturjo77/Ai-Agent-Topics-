# সপ্তাহ ১২ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ৬-এর agent loop-কে **conceptual clarity + workflow patterns + context engineering + autonomy design** দিয়ে সম্পূর্ণ করা — অর্থাৎ "কখন agent, কখন workflow, কোন pattern, কত স্বায়ত্তশাসন, context-এ কী" — এই চারটা সিদ্ধান্তের কাঠামো পাকা করা (InterviewDuniya Stage 4 সম্পূর্ণ), সাথে **৫টা workflow pattern**-এর ছোট বাস্তবায়ন ও **context engineering** এর হাতে-কলমে অভ্যাস।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 4]** = InterviewDuniya "Agent fundamentals (from scratch)" (What makes an agent, The agent loop, Reasoning patterns, Workflow patterns, Context engineering, Autonomy levels), **[120D Day 9]** = Day 9 (ReAct Loop — loop বাস্তবায়নের পুনঃপ্রয়োগ), **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস।

> **সপ্তাহ ৬-এর সাথে সংযোগ:** W6-এ tool calling (schema/registry/validation/result) + ReAct loop (max_steps/max_cost/structured log) + fixed workflow তুলনা — সব করেছেন। W12-এ সেগুলো পুনরাবৃত্তি নয় — **নতুন স্তর**: (ক) "agent বনাম chatbot বনাম workflow" স্পষ্ট মডেল, (খ) ৫টা **workflow pattern** (chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer) — W6-এর "fixed workflow"-এর ভেতরের শ্রেণিবিভাগ, (গ) **context engineering** (context-এ কী ঢুকবে, কী বাদ, notes-to-files), (ঘ) **autonomy levels** (suggest/approve/notify/autonomous)।
>
> **সপ্তাহ ১১-এর সাথে সংযোগ:** W11-এ supervisor/handoff/shared-state/planner→executor mini — এগুলোই workflow pattern-গুলোর multi-agent সংস্করণ; W12-এ pattern-গুলো single-agent + workflow context-এ বাস্তবায়ন করবেন (framework ছাড়া), যাতে W14-এ LangGraph-এর node/edge-এর সাথে মেলানো সহজ হয়।
>
> **সপ্তাহ ১৪-এর (LangGraph) জন্য প্রস্তুতি:** W12-এর "workflow pattern → graph" ম্যাপিং (কোন pattern = কোন graph shape) — W14-এ সরাসরি লাগবে।

---

## গুচ্ছ ১ — Agent vs Chatbot vs Workflow (স্পষ্ট মানসিক মডেল)

### ১.১ Agent = LLM + Tools + Loop + Goal (+ Memory)

**কী শিখবেন:** Agent-এর পাঁচ উপাদান — এক একটার অভাব কী ঘটায়:
- **LLM:** সিদ্ধান্ত নেয় (reasoning engine)
- **Tools:** বাইরের জগতে কাজ করে (W6)
- **Loop:** think → act → observe → repeat (W6) — **এটাই agent-কে one-shot LLM call থেকে আলাদা করে**
- **Goal:** কোন দিকে যাবে — user task/system prompt
- **Memory (ঐচ্ছিক):** state, history, checkpoints — W13-এ গভীরে; এখানে awareness

**কেন:** InterviewDuniya Stage 4-এ প্রথম বাক্যেই এই definition। "Agent মানে কী" — Interview-এর প্রথম প্রশ্ন; উত্তর LLM+loop+tools (না হলে chatbot/workflow)। পাঁচ উপাদানের একটাও বাদ দিলে সেটা আর agent নয় — এই mental modelটাই পরের সব সিদ্ধান্তের ভিত্তি (কখন agent লাগবে, কখন নয়)।

**যাচাই:** একটা "agent" list করুন — ৫ উপাদানের প্রতিটা আছে কি না; যেটা নেই সেটা কোন শ্রেণিতে পড়ে (chatbot/workflow/pipeline)। W6-এর `run_agent()` — ৫ উপাদানের প্রতিটা কোথায় (কোডে দেখান)।

**সোর্স:** [ID Stage 4 — "What makes an agent": Agent = LLM + tools + a loop + a goal (+ memory)] + [120D Day 9]

---

### ১.২ Agent vs Chatbot vs Fixed Workflow (তিন-দিক পার্থক্য)

**কী শিখবেন:** তিনটে শ্রেণি — **স্পষ্ট সীমানা**:
- **Chatbot:** LLM + conversation history (multi-turn, W3) — **কোনো tool/loop নেই**; user প্রশ্ন → মডেল উত্তর → repeat। "প্রশ্নোত্তর যন্ত্র"।
- **Workflow:** **deterministic** ধাপের শৃঙ্খল — আপনি আগেই জানেন কোন ধাপ কখন (prompt chaining, routing, etc. — গুচ্ছ ৩)। মডেল ব্যবহার করা যেতে পারে, কিন্তু **control flow আপনার কোডে** — মডেল সিদ্ধান্ত নেয় না "পরের ধাপ কী"।
- **Agent:** **dynamic control flow** — মডেল নিজে সিদ্ধান্ত নেয় (loop-এর ভেতরে) কোন tool, কখন থামবে — আপনি আগেই জানেন না কত ধাপ লাগবে।

**পরীক্ষা (এক লাইনে):** "next step কার সিদ্ধান্ত?"
- Chatbot: প্রতি turn-এ user
- Workflow: আপনার কোড (fixed)
- Agent: **মডেল** (loop-এর ভেতরে dynamic)

**গুরুত্বপূর্ণ:** এরা mutually exclusive নয় — একটা সিস্টেম hybrid হতে পারে (e.g., ingestion = workflow; query = agent; chat = chatbot)। "কোনটা বাছব" = task-এর nature।

**কেন:** InterviewDuniya Stage 4-এ **"Agent vs chatbot vs fixed workflow"** সরাসরি বুলেট। Stage 4 exit checklist: *"Can explain when not to use an agent"*। সপ্তাহ ১১-এর multi-agent mini-ও এই তিনটে শ্রেণির সংমিশ্রণ (supervisor = agent; worker = agent বা workflow; chat = chatbot)। Interview-এ "আপনি কেন agent বাছলেন, workflow নয়" — এই গুচ্ছের উত্তর।

**যাচাই:** ৫টা task দিন — classify করুন chatbot/workflow/agent; প্রতিটার জন্য এক লাইনে যুক্তি (next step কার সিদ্ধান্ত?)। W6-এর `run_agent()` আর `workflows/fixed_workflow.py` — কোন শ্রেণি, কেন?

**সোর্স:** [ID Stage 4 — "What makes an agent": Agent vs chatbot vs fixed workflow]

---

### ১.৩ When to Use What (Decision Tree) + "সবচেয়ে Simple Pattern যা কাজ করে"

**কী শিখবেন:** Anthropic-র "Building Effective Agents"-এর মূল নিয়ম: **"use the simplest pattern that works"** — agent ডিফল্ট নয়, ব্যতিক্রম। Decision tree:
1. **সাধারণ প্রশ্নোত্তর?** → chatbot (W3) — LLM + history। **কোনো tool/loop দরকার নেই।**
2. **নির্দিষ্ট, predetermined ধাপ?** → workflow (গুচ্ছ ৩) — deterministic, predictible, debug সহজ, সস্তা।
3. **কোন ধাপ/কত ধাপ আগেই জানা নেই? মডেলকে সিদ্ধান্ত নিতে হবে?** → agent (W6 loop)।
4. **কঠিন, multi-step, multiple tools, dynamic path?** → agent + workflow hybrid (e.g., predefined routing, তারপর agent loop)।

**কেন agent নয় — practical কারণ:**
- **অনির্ভরযোগ্যতা:** non-deterministic; একই task-এ ভিন্ন path — testing/eval কঠিন (W17-এর eval)
- **খরচ:** ৩–১৫× বেশি token (W10/W11-এর comparison); multi-step = বেশি LLM call
- **Latency:** loop = অনুক্রমিক LLM call; workflow = parallelizable
- **Debug:** workflow-এ "কোন ধাপে ভুল" সহজ; agent-এ "কেন এই সিদ্ধান্ত" — trace (W6) লাগে
- **Failure modes:** runaway loop, cost blowup (W6 guard), hallucinated tool calls (W6), prompt injection (W18)

**কেন:** Stage 4 exit checklist: *"Can explain when not to use an agent"* — সরাসরি এই গুচ্ছ; সপ্তাহ ১৭-এর eval-এ "agent vs workflow decision" — সিদ্ধান্ত; সপ্তাহ ১৪-এর "Agent or workflow?" (ID Stage 4 Q2) — পুরো একটা প্রশ্ন। **শুধু "agent করতে পারি" নয় — "কেন agent নয়" — architect-এর আসল দক্ষতা**।

**যাচাই:** ৫টা task-এ ("বার্ষিক ছুটির প্রশ্ন", "PDF → JSON extract", "Web search + calculate + summarize", "User-form → CRM entry", "Multi-step research") — প্রতিটার জন্য chatbot/workflow/agent ঠিক করুন + এক লাইনে যুক্তি। "সবচেয়ে simple pattern যা কাজ করে" — একটা উদাহরণ দিন যেখানে আপনি অতিরিক্ত জটিল pattern থেকে simple-এ ফিরে গেছেন।

**সোর্স:** [ID Stage 4 — "What makes an agent": Agent vs chatbot vs fixed workflow; "Workflow patterns": Rule: use the simplest pattern that works] + [ID Stage 4 Q2 "Agent or workflow?" (precursor, W14)]

---

## গুচ্ছ ২ — Reasoning Patterns Deeper (W6 recap + সিদ্ধান্তের কাঠামো)

> **নোট:** W6-এ ReAct loop (implement), Plan-and-Execute (concept), Reflection (concept) — সব দেখেছেন। এখানে পুনরাবৃত্তি নয় — **কখন কোনটা, কীভাবে combine, কী trap**।

### ২.১ ReAct (recap + when NOT)

**কী শিখবেন:** ReAct = step-by-step reason → act → observe। **শক্তি:** simple, dynamic, flexible — ছোট/মাঝারি task, unpredictable path, sequential tool dependency। **দুর্বলতা:** long-horizon task-এ দিশা হারায় (কয় ধাপে শেষ করবে জানে না — W6-এর max_steps hit), প্রতিটা step-এ LLM call (ধীর/দামি), step-এর মাঝে "global plan" দেখা যায় না।

**কখন ReAct নয়:** predetermined multi-step → workflow (গুচ্ছ ৩); বড় planning দরকার → Plan-and-Execute (২.২); সবসময় একই টুল chain → prompt chaining (৩.১)।

**কেন:** InterviewDuniya Stage 4 "Reasoning patterns" — "ReAct (reason then act)" বুলেট; সপ্তাহ ১৭-এর eval-এ "trajectory" — ReAct-এর step-sequence পরিমাপ; সপ্তাহ ১৪-এর "ReAct vs other patterns" সিদ্ধান্ত।

**যাচাই:** W6-এর ReAct loop-এ ৮ step-এর বেশি লাগে এমন task চালান — কোথায় দিশা হারায়? একই task Plan-and-Execute-এ (২.২) চালিয়ে step সংখ্যা তুলনা করুন।

**সোর্স:** [ID Stage 4 — "Reasoning patterns": ReAct (reason then act)] + [120D Day 9 — "ReAct Loop"] (recap)

---

### ২.২ Plan-and-Execute (deeper)

**কী শিখবেন:** দুই ধাপ — **Planner** পুরো plan বানায় (৩–৫ ধাপ, structured — W4-এর Pydantic `Plan`), **Executor** plan ধরে ধরে চালায়। W11-এর planner→executor multi-agent mini — এটারই সবচেয়ে সহজ রূপ; W12-এ single-agent-এ ধারণাটা আরও স্পষ্ট।

**ReAct vs Plan-and-Execute:**
| দিক | ReAct | Plan-and-Execute |
|---|---|---|
| Plan timing | step-by-step (implicit) | আগেই (explicit) |
| long-horizon | দিশা হারাতে পারে | ভালো (plan ধরে) |
| Dynamic path | ভালো | plan re-generation-এ (দুর্বল) |
| Cost | প্রতিটা step LLM call | planner ১ call + প্রতি step executor call |
| Debug | trace (W6) | plan + trace (দুটোই) |
| Failure | stuck loop | bad plan → all steps wrong |

**সতর্কতা:** plan quality = পুরো সিস্টেমের quality; plan invalid হলে → retry (W4-এর `model_validate_json` retry/repair); executor fail করলে plan revise (planner পুনরায় ডাকা)।

**কেন:** Stage 4 "Plan-and-execute" বুলেট; সপ্তাহ ১৪-এর LangGraph-এ "planner node → executor node" (conditional edge + checkpointer); সপ্তাহ ১৭-এর eval "trajectory" (plan + steps); সপ্তাহ ১৫-এর multi-agent supervisor (plan-and-execute-এর multi-agent সংস্করণ)। **সঠিক task-এ সঠিক pattern** — এই সিদ্ধান্তের দক্ষতা।

**যাচাই:** একই "৫-ধাপের ডকুমেন্ট বিশ্লেষণ" task ReAct আর Plan-and-Execute-এ চালান — step সংখ্যা, latency, cost, success তুলনা। bad plan (ইচ্ছাকৃত) দিয়ে দেখুন retry/repair কাজ করে।

**সোর্স:** [ID Stage 4 — "Reasoning patterns": Plan-and-execute] + [120D Day 9] (recap) + [W11 planner→executor পুনঃপ্রয়োগ]

---

### ২.৩ Reflection (deeper — self-critique loop)

**কী শিখবেন:** **Reflection** = মডেল নিজের আউটপুট দেখে critique করে, তারপর ঠিক করে। দুই রূপ:
- **Simple (১ pass):** answer → "তুমি যাচাই করো — সঠিক/সম্পূর্ণ?" → revise।
- **Loop:** answer → critique → revise → critique → ... (max ২–৩, নইলে infinite loop — W6-এর stop condition পুনঃপ্রয়োগ)।

**কখন কাজে:** নির্ভুলতা-নির্ভর (calculation, extraction), লম্বা লেখা (coherence/consistency), code generation (test দিয়ে verify)। **কখন নয়:** সহজ QA (token waste), deterministic verification থাকলে (কোডের unit test — সপ্তাহ ১৭-এর evals ভালো), latency-critical।

**সতর্কতা:** Reflection = **আরেকটা LLM call** — token/cost দ্বিগুণ; **hallucinated self-approval** ممكن (মডেল ভুলকে সঠিক বলে) — deterministic check (schema validation, unit test) থাকলে সেটা আগে; **"reflection-এর লাভ প্রমাণ"** — eval ছাড়া "ভালো লাগছে" যথেষ্ট নয় (W17)।

**কেন:** Stage 4 "Reflection and self-critique" বুলেট; সপ্তাহ ১৫-এর "self-correction & guardrails" (output validation, retry with feedback, reflection loop — সরাসরি); সপ্তাহ ১৭-এর "pass^k vs pass@k" (reflection-এ consistency বাড়ে?); সপ্তাহ ১৪-এর "evaluator-optimizer" workflow (৩.৫) — reflection-এর কাঠামোবদ্ধ রূপ।

**যাচাই:** একটা নির্ভুলতা-নির্ভর কাজে (e.g., JSON extraction) reflection সহ/ছাড়া চালান — accuracy বদলাল? token কত বাড়ল? লাভ/খরচ তুলনা করুন — `metrics.md`-এ।

**সোর্স:** [ID Stage 4 — "Reasoning patterns": Reflection and self-critique] + [ID Stage 15 — "Self-correction & guardrails" (precursor, W15)]

---

### ২.৪ Reasoning Pattern-এর নির্বাচন কাঠামো

**কী শিখবেন:** চারটা বিকল্প — এক নজরে:
| Task প্রকৃতি | Pattern | কারণ |
|---|---|---|
| Predetermined sequential | workflow (গুচ্ছ ৩) | deterministic, সস্তা |
| Dynamic, ছোট/মাঝারি, چند tool | ReAct | flexible, simple |
| Long-horizon, plan-dominant | Plan-and-Execute | দিশা ধরে |
| নির্ভুলতা/গুণমান critical, latency সহনীয় | Reflection | self-correct |
| Dynamic + multi-agent | Supervisor (W11) | decentral vs central decision |

**"সবচেয়ে simple pattern যা কাজ করে"** — প্রায়ই workflow > ReAct > plan-and-execute > multi-agent; উপরে ওঠা evidance-ভিত্তিক।

**কেন:** InterviewDuniya-র Stage 4-এর সব reasoning pattern এক জায়গায়; সপ্তাহ ১৭-এর eval-এ "প্যাটার্ন বদলালে quality/cost/latency কী হয়"; সপ্তাহ ১৯-এর cost optimization (সস্তা pattern-এ fallback)। **Design decision framework** — interview-এ "কেন এই pattern" প্রশ্নের উত্তর।

**যাচাই:** আপনার W11 Project-এর RAG-কে — workflow (retrieval → prompt → answer, deterministic) না agent (dynamic tool selection) — কোনটা, কেন? একটা number দিয়ে justify করুন।

**সোর্স:** [ID Stage 4 — "Reasoning patterns"] + [ID Stage 4 — "Workflow patterns: Rule: use the simplest pattern that works"]

---

## গুচ্ছ ৩ — Workflow Patterns (৫টা — NEW, InterviewDuniya Stage 4)

> **মূল কথা:** Workflow = **deterministic control flow** (আপনার কোডে)। মডেল ব্যবহার করা যায়, কিন্তু "পরের ধাপ কী" আপনার কোড ঠিক করে — মডেল নয়। ৫টা ক্লাসিক প্যাটার্ন — Anthropic-এর "Building Effective Agents"-এ সংজ্ঞায়িত।

### ৩.১ Prompt Chaining

**কী শিখবেন:** **ধাপে ধাপে একটানা LLM call** — প্রতিটা ধাপ আগের আউটপুটের ওপর কাজ করে, **মাঝে programmatic gate** (validation/check) বসানো যায়।
```python
def prompt_chain(document: str) -> dict:
    # ধাপ ১ — extract
    outline = call_llm([{"role": "user", "content": f"Extract 3 key points:\n{document}"}])
    # gate — validation (না হলে stop/retry)
    if len(outline.strip()) < 20:
        raise ValueError("Outline too short")
    # ধাপ ২ — expand
    expanded = call_llm([{"role": "user", "content": f"Expand each point:\n{outline}"}])
    # ধাপ ৩ — format
    final = call_llm([
        {"role": "system", "content": "Format as JSON: {points: [...]}"},
        {"role": "user", "content": expanded},
    ], json_mode=True, temperature=0)
    return json.loads(final)
```
**শক্তি:** predictable, debug সহজ (কোন ধাপে ভুল — স্পষ্ট), প্রতিটা ধাপ আলাদা test/optimize; **দুর্বলতা:** ধাপ মিস হলে পুরো fail; dynamic path নেই।
**কখন:** Document summary → translate → format; Invoice OCR → extract → validate → DB entry; multi-step transformation।

**কেন:** InterviewDuniya Stage 4 "Prompt chaining" — প্রথম workflow pattern। সপ্তাহ ১৭-এর eval-এ "step failure analysis" — কোন ধাপে fail (per-step pass rate) — এই pattern-এ সহজ; সপ্তাহ ১৪-এর LangGraph-এ sequential edges।

**যাচাই:** ৩-ধাপের pipeline বানান (extract → transform → format) — মাঝে একটা gate (validation) বসান। ধাপ ২-এ ভুল ইনপুট দিলে gate ধরে কি না? — W4-এর retry/repair পুনঃপ্রয়োগ।

**সোর্স:** [ID Stage 4 — "Workflow patterns": Prompt chaining] + [ID Stage 4 — Anthropic "Building Effective Agents" (precursor)]

---

### ৩.২ Routing

**কী শিখবেন:** **শ্রেণিবিভাগ → வெவ்வேறு specialized handler** (আলাদা prompt/tool/model)। "সব প্রশ্ন একই pipeline-এ নয়" — প্রশ্নের ধরন বুঝে সঠিক পথে পাঠান।
```python
def route_and_answer(question: str) -> dict:
    category = call_llm([
        {"role": "system", "content":
            "Classify: 'billing' | 'technical' | 'general'. Output one word."},
        {"role": "user", "content": question},
    ], temperature=0).strip().lower()
    if category == "billing":
        return billing_handler(question)          # specialized prompt + tools
    elif category == "technical":
        return tech_handler(question)
    else:
        return general_handler(question)
```
**শক্তি:** প্রতিটা category-তে specialized prompt/tool/model; সস্তা/দক্ষ (সহজ প্রশ্নে ছোট মডেল — W4-এর model routing পুনঃপ্রয়োগ); **দুর্বলতা:** classification ভুল = ভুল পথ; "আউট-অব-স্কোপ" (fallback) দরকার।
**কখন:** Customer support (billing/tech/general); Multi-domain Q&A; LangGraph-এ "conditional edge" — এই pattern-ই।

**কেন:** Stage 4-এ "Routing" — দ্বিতীয় pattern; সপ্তাহ ১৪-এর LangGraph "Conditional routing" — সরাসরি এই pattern-এর graph রূপ; সপ্তাহ ১৭-এর eval-এ "routing accuracy"; সপ্তাহ ১১-এর multi-agent supervisor-এর "কোন worker" সিদ্ধান্ত — routing-এর multi-agent রূপ।

**যাচাই:** ৩-route classifier বানান (billing/tech/general) — ২০টা প্রশ্নে classification accuracy কত? ভুল route হলে (fallback: general handler) কী হয়? Route-ভেদে cost/latency তুলনা করুন।

**সোর্স:** [ID Stage 4 — "Workflow patterns": Routing] + [W4 model routing পুনঃপ্রয়োগ] + [ID Stage 6/14 LangGraph conditional edge (precursor)]

---

### ৩.৩ Parallelization (Sectioning & Voting)

**কী শিখবেন:** **সমান্তরালে** একাধিক LLM call (W7-এর `asyncio.gather` পুনঃপ্রয়োগ) — দুই ভিন্ন উদ্দেশ্যে:
- **Sectioning:** বড় কাজকে স্বতন্ত্র অংশে ভাগ করে সমান্তরালে চালানো (e.g., দীর্ঘ ডকুমেন্ট → সেকশন-ভিত্তিক summary → merge); **সময় বাঁচে**।
- **Voting:** একই কাজ N বার চালিয়ে সবচেয়ে সাধারণ/বিশ্বস্ত উত্তর নেওয়া (e.g., classification safety check — ৩ বার চালিয়ে majority); **নির্ভরযোগ্যতা বাড়ে**।
```python
import asyncio

# Sectioning
async def sectioning(document: str) -> str:
    sections = split_into_sections(document)     # 3 sections
    summaries = await asyncio.gather(*[
        call_llm_async([{"role": "user", "content": f"Summarize: {s}"}])
        for s in sections
    ])
    return merge_summaries(summaries)

# Voting — different "critical" checks
async def voting(question: str, n: int = 3) -> str:
    answers = await asyncio.gather(*[call_llm_async([...question...]) for _ in range(n)])
    return most_common(answers)
```
**গুরুত্বপূর্ণ:** parallelism = **asyncio (async)** — sync loop-এ serial হবে (W7); rate limit সাবধান (Semaphore + W3 retry); voting = N× cost (evidance দিয়ে justify); sectioning-এ merge step-এ আবার LLM (merge summary)।

**কেন:** Stage 4-এ "Parallelization" — তৃতীয় pattern; সপ্তাহ ১৪-এর LangGraph "fan-out/fan-in" graph; সপ্তাহ ১৭-এর eval-এ "voting-এ pass@k से pass^k" (consistency); সপ্তাহ ৬-এর parallel tool call — এই pattern-এর tool-স্তরের রূপ।

**যাচাই:** ৩ সেকশনের ডকুমেন্ট — serial vs parallel: latency ~৩× কমে? Voting (৩ বার) — accuracy বাড়ল? cost কত বাড়ল? — `metrics.md`-এ।

**সোর্স:** [ID Stage 4 — "Workflow patterns": Parallelization] + [W7 asyncio.gather পুনঃপ্রয়োগ]

---

### ৩.৪ Orchestrator-Workers (dynamic decomposition)

**কী শিখবেন:** **Orchestrator** (central LLM) task দেখে **dynamic subtask** বানায়, worker-দের delegate করে, ফল merge করে। **Routing-এর থেকে পার্থক্য:** routing = predefined categories; orchestrator-workers = **subtask dynamically decide** (কতগুলো worker, কী কাজ — আগে জানা নেই)।
```python
def orchestrator_workers(task: str) -> str:
    # ১ — orchestrate: decompose
    subtasks_json = call_llm([
        {"role": "system", "content":
         "Decompose the task into 2–5 independent subtasks. "
         "Return JSON: {\"subtasks\": [{\"id\": 1, \"task\": \"...\"}, ...]}"},
        {"role": "user", "content": task},
    ], json_mode=True, temperature=0)
    subtasks = json.loads(subtasks_json)["subtasks"]

    # ২ — execute in parallel
    results = await asyncio.gather(*[
        worker_agent(st["task"]) for st in subtasks
    ])

    # ৩ — merge
    return call_llm([
        {"role": "user", "content": f"Merge:\n" + "\n".join(results)},
    ])
```
**শক্তি:** dynamic task-এ উপযুক্ত; параллелizable; **দুর্বলতা:** decomposition ভুল হতে পারে (plan quality = W11-এর planner→executor); worker-দের মধ্যে deduplication/conflict (W12-এর failure modes — W14-এর "How multi-agent systems fail" precursor); cost unpredictable (কত worker হবে জানা নেই)।

**Orchestrator-workers vs Supervisor (W11):**
- Orchestrator-workers: **একবার decompose** (plan) → workers → merge (deterministic control flow after plan — این می‌تواند workflow-ও হতে পারে)
- Supervisor: **loop** — worker ডাকার পরে ফল দেখে পরের worker ঠিক করে (dynamic loop, W11)।

**কেন:** Stage 4 "Orchestrator and workers" — চতুর্থ pattern; সপ্তাহ ১৪-এর LangGraph "subgraphs / fan-out"; সপ্তাহ ১১-এর supervisor (loop version) — দুটো মিলিয়ে multi-agent design space; সপ্তাহ ১৭-এর eval-এ "orchestration quality" (decomposition সঠিক?)।

**যাচাই:** "৩টা কোম্পানির দাম তুলনা করো" — orchestrator ৩ subtask বানাল? workers parallel? merge সঠিক? — decomposition ভুল (subtask duplicate/missing) হলে handle কীভাবে?

**সোর্স:** [ID Stage 4 — "Workflow patterns": Orchestrator and workers] + [W11 supervisor পুনঃপ্রয়োগ]

---

### ৩.৫ Evaluator-Optimizer (iterative refinement)

**কী শিখবেন:** দুই LLM: **Generator** (উত্তর বানায়) + **Evaluator** (rubric-এ যাচাই করে feedback দেয়) → **loop** যতক্ষণ না evaluator পাস/সর্বোচ্চ N pass।
```python
def evaluator_optimizer(task: str, max_iter: int = 3) -> dict:
    answer = call_llm([{"role": "user", "content": task}])
    for i in range(max_iter):
        evaluation = call_llm([
            {"role": "system", "content":
             "Evaluate the answer on 1–10 for accuracy and completeness. "
             "Return JSON: {\"score\": int, \"issues\": [str], \"passed\": bool}"},
            {"role": "user", "content": f"Task: {task}\nAnswer: {answer}"},
        ], json_mode=True, temperature=0)
        eval_obj = json.loads(evaluation)
        if eval_obj["passed"] or eval_obj["score"] >= 8:
            return {"answer": answer, "iterations": i + 1, "score": eval_obj["score"]}
        answer = call_llm([
            {"role": "user", "content":
             f"Task: {task}\nPrevious answer: {answer}\n"
             f"Issues: {eval_obj['issues']}\nRevise accordingly."},
        ])
    return {"answer": answer, "iterations": max_iter, "passed": False}
```
**Reflection vs Evaluator-Optimizer:**
- **Reflection:** self-critique (একই মডেল নিজে)। simple, সস্তা, কিন্তু hallucinated approval ممكن।
- **Evaluator-Optimizer:** **আলাদা evaluator** (ভিন্ন prompt/rubric — এবং চাইলে ভিন্ন মডেল)। বেশি শক্তিশালী (নির্দিষ্ট criteria), কিন্তু আরও calls।

**গুরুত্বপূর্ণ:** rubric স্পষ্ট (accuracy/completeness/format) + deterministic check (schema validation) আগে; **সর্বোচ্চ iter** (W6-এর stop condition পুনঃপ্রয়োগ); evaluator ভুল করলে — gold/human rating দিয়ে calibration (W17)।

**কেন:** Stage 4 "Evaluator and optimizer" — পঞ্চম pattern; সপ্তাহ ১৭-এর eval-এ "evaluator rubric vs human rating"; সপ্তাহ ১৫-এর self-correction (reflection/evaluator loop); সপ্তাহ ১৪-এর "Evaluator-optimizer" workflow example। **W4-এর LLM-as-judge-এর workflow সংস্করণ** — সরাসরি।

**যাচাই:** "প্রবন্ধ লেখো" — generator + evaluator (score 1–10) — ২–৩ iteration-এ গুণমান বাড়ল? evaluator-এর score human rating-এর সাথে মেলে (৫টা ম্যানুয়াল)? max_iter hit হলে what happens — `metrics.md`-এ।

**সোর্স:** [ID Stage 4 — "Workflow patterns": Evaluator and optimizer] + [ID Stage 9 — LLM-as-judge (precursor, W17)]

---

### ৩.৬ "সবচেয়ে Simple Pattern যা কাজ করে" — সিদ্ধান্তের নিয়ম

**কী শিখবেন:** সব পাঁচটা এক জায়গায় — **প্রায়শই simple-ই যথেষ্ট**:

| Situação | Pattern | কারণ |
|---|---|---|
| Fixed sequence of steps | Prompt chaining | সবচেয়ে simple |
| Different input types → different handlers | Routing | specialization |
| Independent subtasks / multiple views | Parallelization | সময়/নির্ভরযোগ্যতা |
| Dynamic decomposition | Orchestrator-workers | flexible |
| Quality critical, iteration | Evaluator-optimizer | self-improve |
| Dynamic path, unknown steps | ReAct (W6) | agent loop |
| Long-horizon | Plan-and-Execute | plan ধরে |
| Multi-agent collaboration | Supervisor/handoff (W11) | decentralized |

**নিয়ম (Anthropic-র মূল শিক্ষা):** workflow দিয়ে শুরু করুন; agent **শুধু তখনই** যখন workflow ভেঙে পড়ে (dynamic path, unpredictable steps)। "সব agent বানাব" — anti-pattern; "সব workflow" — dynamic task-এ আটকে যাবে।

**কেন:** Stage 4 "Rule: use the simplest pattern that works" — সরাসরি এই গুচ্ছ; সপ্তাহ ১৪-এর "Agent or workflow?" (ID Stage 4 Q2) — প্রশ্নের উত্তর; সপ্তাহ ১৭-এর eval-এ "workflow vs agent decision matrix"; Architect হিসেবে 가장 গুরুত্বপূর্ণ সিদ্ধান্ত।

**যাচাই:** আপনার W6/W11-এর projects-এ — কোন pattern, কেন? "একটা step" simple-এ নামিয়ে আনলে কী লাভ (cost/latency/reliability)? — এক লাইনে।

**সোর্স:** [ID Stage 4 — "Workflow patterns: Rule: use the simplest pattern that works"] + [Anthropic "Building Effective Agents" (precursor)]

---

## গুচ্ছ ৪ — Context Engineering (NEW)

### ৪.১ Choosing What Goes into the Context Window

**কী শিখবেন:** Context window = সীমিত, দামি (token × দাম — W3/W10), আর **"lost in the middle"** (লম্বা context-এ মাঝের তথ্য মডেল মিস করে)। তাই **প্রতিটা token justify করতে হবে** — "সব history + সব retrieved + সব tool result" — anti-pattern।
**Context-এর উপাদান ও সিদ্ধান্ত:**
- **System prompt** — সবসময়; ছোট রাখুন, স্থিতিশীল রাখুন (W19-এর prompt caching-এর জন্য)
- **Conversation history** — শেষ ২–৩ turn + summary (W3 trim/summarize পুনঃপ্রয়োগ)
- **Retrieved context** — top-k (W9/W10), token budget
- **Tool results** — **সংক্ষেপ** করুন (বড় JSON-এর পুরো dump নয় — দরকারি field/সারাংশ)
- **Scratchpad/plan** — ছোট, structured

**কৌশল (কী বাদ দেবেন):**
- **Stale data** — পুরোনো retrieved chunk, পুরোনো tool result
- **Noise** — metadata (doc_id/timestamps না দরকার হলে) — token waste
- **Verbosity** — বড় error messages (W6-এর "actionable but concise")
- **Irrelevant context** — threshold (W9) দিয়ে distance-cutting

```python
def engineer_context(messages, retrieved, tool_results, budget=8000):
    # system — সবসময়
    ctx = [messages[0]]
    used = count_tokens([messages[0]])
    # recent history — শেষ ২ turn
    for m in messages[-4:]:
        used += count_tokens([m])
        if used < budget * 0.4:
            ctx.append(m)
    # retrieved — distance-ভিত্তিক ছোট
    for ch in retrieved[:3]:
        t = count_tokens([{"role": "user", "content": ch["text"]}])
        if used + t < budget * 0.7:
            ctx.append({"role": "user", "content": f"<chunk>{ch['text']}</chunk>"})
            used += t
    # tool results — summary
    ctx.append({"role": "assistant", "content": summarize_tool_results(tool_results)})
    return ctx
```
**কেন:** Stage 4 "Context engineering" — সরাসরি এই গুচ্ছ; সপ্তাহ ১৭-এর eval-এ "cost per task" — input token কম = দাম কম; সপ্তাহ ১৯-এর "prompt caching" — system prompt-এর স্থিতিশীলতা; সপ্তাহ ১৪-এর "context isolation" — sub-agents-এর জন্য।

**যাচাই:** prompt-এ কত token — top-k ও history টিউন করে কমান (W10-এর هزینه পুনঃপ্রয়োগ)। "Lost in the middle" — মাঝের chunk বাদ দিলে কি উত্তর বদলায়? (দেখান — লম্বা context-এ মাঝেরটা গুরুত্বপূর্ণ হলে score কমে)।

**সোর্স:** [ID Stage 4 — "Context engineering": Choosing what goes into the context window] + [W3 token পুনঃপ্রয়োগ] + [W10 chunk budget পুনঃপ্রয়োগ]

---

### ৪.২ Summarising Long Histories

**কী শিখবেন:** দীর্ঘ conversation-এ history বাড়ে — **summarize** করে সংক্ষেপ (W3-এর পুনঃপ্রয়োগ, এখন গভীর):
- **Sliding window + summary:** শেষ ২–৩ turn full + পুরোনো সবুর summary একটি message-এ।
- **Recursive summary:** summary ফের বড় হলে ফের summarize (logarithmic)।
- **Key-facts extraction:** "নাম, তারিখ, সিদ্ধান্ত" — structured state (W11-এর shared state ধারণা) — পুরো টেক্সট নয়।
```python
def summarize_history(history, max_tokens):
    if count_tokens(history) < max_tokens:
        return history
    # পুরোনো অংশ (শেষ ২ turn বাদে) summarize
    older = history[:-4]
    summary = call_llm([
        {"role": "system", "content":
         "Summarize this conversation preserving: names, dates, decisions, "
         "open questions. ৩ lines max."},
        {"role": "user", "content": str(older)},
    ])
    return [{"role": "system", "content": f"[Earlier conversation]:\n{summary}"}] + history[-4:]
```
**সতর্কতা:** summary-এ **তথ্য হারাতে পারে** (গুরুত্বপূর্ণ নাম/সংখ্যা বাদ) — **structured key-facts** আলাদা রাখুন (lossless); summary প্রতিবার নতুন LLM call (cost); summary-কে **trust** করবেন না — "summary অনুযায়ী উত্তর" ভুল হতে পারে।

**কেন:** Stage 4 "Summarising long histories" বুলেট; সপ্তাহ ১৩-এর short-term memory (deep dive — W12-এর এই technique সেখানে extend হবে); সপ্তাহ ১৭-এর eval-এ "multi-turn conversations" (long history-র quality); সপ্তাহ ১৯-এর cost (কম history = কম token)।

**যাচাই:** ১০-turn chat → history token হিসাব করুন; summarize করে token কমান; summary-এ গুরুত্বপূর্ণ তথ্য আছে কি না verify; summary-র পরের প্রশ্নে মডেল সঠিক উত্তর দেয় কি না (multi-turn test)।

**সোর্স:** [ID Stage 4 — "Context engineering": Summarising long histories] + [W3 multi-turn পুনঃপ্রয়োগ]

---

### ৪.৩ Saving Notes and Plans to Files Instead of Context

**কী শিখবেন:** **মূল ধারণা:** সব context-এ রাখবেন না — **ফাইলে লিখে রাখুন**, দরকার হলে পড়ুন (like a scratchpad)। LLM-এর জন্য "auto memory" নেই — **external memory = files**।
- **Plan file:** Plan-and-Execute-এ plan ফাইলে (`plans/task-123.md`) — executor প্রতিটা ধাপে পড়ে, context-এ পুরো plan নয় (দরকারি step-শুধু)।
- **Notes file:** agent-এর প্রতিটা ধাপে গুরুত্বপূর্ণ finding (`notes.md`) — পরের turn-এ "পড়ে নাও" — full history নয়।
- **Scratchpad:** বড় intermediate result (JSON, retrieved chunks) — file-এ, context-এ শুধু summary/path।

```python
# notes.py
from pathlib import Path

def save_note(task_id: str, key: str, value: str):
    p = Path(f"notes/{task_id}.md")
    p.parent.mkdir(exist_ok=True)
    with p.open("a") as f:
        f.write(f"\n## {key}\n{value}\n")

def read_notes(task_id: str) -> str:
    p = Path(f"notes/{task_id}.md")
    return p.read_text() if p.exists() else ""

# agent loop-এ
# step ১: tool call → result → save_note(task_id, "found_leaves", result)
# step ৫: "আগে কী পাওয়া গিয়েছিল?" → read_notes(task_id) → context-এ inject (শুধু দরকারি অংশ)
```
**সুবিধা:** context window বাঁচে (token cost কম); **checkpoint** (W11/W14 — crash হলে resume-এর ভিত্তি); trace-এর জন্য audit; multi-session continuity (W13-এর long-term memory-র precursor)।
**সতর্কতা:** file path traversal (W14-এর security); secret/PII file-এ (W18); file clean-up (stale notes)।

**কেন:** Stage 4 "Saving notes and plans to files instead of context" বুলেট; সপ্তাহ ১৩-এর "state & checkpoints" (typed state — W11-এর shared state + file-based notes); সপ্তাহ ১৪-এর LangGraph checkpointer (this is the structured version); সপ্তাহ ১৫-এর durable execution (Temporal persistence)। **Context engineering-এর সবচেয়ে বড় lever — "computation vs context"**।

**যাচাই:** ৫-ধাপের task-এ প্রতিটা step-এ notes.md-এ লিখুন; প্রতিটা step-এ context-এ শুধু notes + দরকারি অংশ — token কত কমল? notes থেকে "আগে কী পেয়েছিলাম" প্রশ্নের উত্তর সঠিক? — file-ভিত্তিক trace।

**সোর্স:** [ID Stage 4 — "Context engineering": Saving notes and plans to files instead of context] + [W11 shared state পুনঃপ্রয়োগ]

---

## গুচ্ছ ৫ — Autonomy Levels (NEW)

### ৫.১ চার স্তরের স্বায়ত্তশাসন

**কী শিখবেন:** Agent-কে কতটা স্বাধীনতা দেবেন — **৪ ধাপ** (ID Stage 4: "Autonomy levels"):
1. **Suggest only:** agent পরামর্শ দেয় — **কোনো action নেয় না**; user নিজে করে। (e.g., "এই refund approve করুন" — suggestion, execution নয়)
2. **Act with approval:** agent action প্রস্তাব করে, **user অনুমোদন করলে** চালায়। (write tool-এর আগে approval hook — W6-এর read/write separation পুনঃপ্রয়োগ)
3. **Act and notify:** agent চালায়, তারপর **জানায়** (log/notification)। (routine write — reversible)
4. **Fully autonomous within limits:** agent নিজে চালায় — **hard limits** (cost cap, rate limit, allowlist of actions, time window)। (background sync, monitoring)

**Design implication — প্রতিটা action-এর জন্য ঠিক করুন:**
| Action | Level | কারণ |
|---|---|---|
| Read/document search | 4 (autonomous) | নিরাপদ, reversible |
| Draft email | 2 (approval) | irreversibility-র ঝুঁকি কম, কিন্তু user দ্রুত দেখুক |
| Send email | 2/3 (approval or notify) | irreversibile — external side-effect |
| Delete data | 2 (approval) | irreversible |
| Issue refund (capped) | 2 (approval) | مالی — "capped refund" == Stage 4 interview Q |
| Background ingest | 4 (autonomous, limits) | routine, idempotent |
| Code generation + PR | 2 (approval) | review প্রক্রিয়া |

**কেন:** Stage 4 "Autonomy levels" — সরাসরি এই গুচ্ছ; সপ্তাহ ১৫-এর **HITL design** ("Approval points and timeouts, escalation with full context, letting people edit agent output") — সরাসরি এই ৪ স্তরের উপর; সপ্তাহ ১৮-এর "least-privilege tools; approval for irreversible actions" — same; InterviewDuniya-র "Design a bank support agent that can issue capped refunds" — প্রশ্নের উত্তর এই ৪ স্তর দিয়ে।

**যাচাই:** আপনার W11 Project-এ প্রতিটা tool-কে ৪ স্তরের একটায় assign করুন (table); write tool-এ approval hook বসান (W6-এর read/write পুনঃপ্রয়োগ); "send email" vs "read email" — কেন আলাদা level?

**সোর্স:** [ID Stage 4 — "Autonomy levels"] + [ID Stage 8 — "Human-in-the-loop design" (precursor, W15)] + [ID Stage 12 — "least-privilege tools; approval for irreversible actions" (precursor, W18)]

---

### ৫.২ Autonomy-র বাস্তবায়ন (Approval Gate + Escalation)

**কী শিখবেন:** Approbation gate-এর mini implementation:
```python
# autonomy.py
def maybe_execute(tool_name: str, args: dict, autonomy_level: int) -> dict:
    if autonomy_level == 1:                                     # suggest only
        return {"status": "suggestion",
                "suggested_action": {"tool": tool_name, "args": args},
                "message": "Please review; not executed."}
    if autonomy_level == 2:                                     # approval required
        if not ask_user_approval(tool_name, args):
            return {"status": "denied_by_user"}
    result = execute_tool(tool_name, args)                      # W6-এর dispatch
    if autonomy_level == 3:                                     # act and notify
        notify_user(f"Executed: {tool_name}({args})")
    return {"status": "executed", "result": result}

def ask_user_approval(tool_name: str, args: dict) -> bool:
    print(f"\n[APPROVAL REQUIRED] {tool_name} with args:")
    print(json.dumps(args, indent=2, ensure_ascii=False))
    return input("Approve? [y/N]: ").strip().lower() == "y"
```
**Escalation (W15-এর precursor):** autonomi-তে আটকে গেলে (e.g., "policy covers নেই", "amount cap-এর বাইরে") — agent **মানুষের কাছে escalate** (full context সহ — W11-এর handoff summary-এর মতো); timeout — approval না এলে **fail-safe** (কিছু করো না / default رد)।

**কেন:** সপ্তাহ ১৫-এর "HITL design" (approval points + timeouts + escalation + edit agent output); সপ্তাহ ১৮-এর "policy engine outside the prompt (OPA/Cedar)"; সপ্তাহ ১৭-এর eval-এ "escalation rate" — মেট্রিক; সপ্তাহ ৬-এর read/write separation — এখন full implementation।

**যাচাই:** write tool-এ approval hook — user "না" বললে action হয়নি; "হ্যাঁ" বললে হয়েছে + notify; level 1-এ শুধু suggestion; escalate (আটকে গেলে) message; timeout (mock) — default deny।

**সোর্স:** [ID Stage 4 — "Autonomy levels"] + [ID Stage 8 — "Human-in-the-loop design" (precursor, W15)] + [W6 read/write পুনঃপ্রয়োগ]

---

### ৫.৩ Autonomy Level-এর Design সিদ্ধান্ত

**কী শিখবেন:** প্রতিটা action-এ কোন স্তর — **কী ভাববেন**:
- **Reversibility:** reversible (read, draft) → higher autonomy; irreversible (send, delete, pay) → lower (approval)
- **Blast radius:** ছোট ক্ষতি (draft email) → approve+notify; বড় (issue $10k refund) → approval + cap + escalate
- **Frequency:** উচ্চ frequency (read/search) → autonomy level 4 (নইলে approval fatigue); নিম্ন frequency (delete account) → level 2
- **Trust level:** নতুন agent / নতুন domain → কম autonomy; proven agent → ধীরে বাড়ান
- **Cost implication:** approval-এ human time লাগে (expensive!); autonomous-এ cost cap দরকার
- **Audit:** প্রতিটা action log (কে, কী, কখন) — W6-এর structured log পুনঃপ্রয়োগ; সপ্তাহ ১৮-এর "audit logs of every action" (precursor)

**কেন:** InterviewDuniya "Design a bank support agent that can issue capped refunds" — প্রতিটা action-এর স্তর justify করুন; সপ্তাহ ১৫-এর HITL design; সপ্তাহ ১৬-এর enterprise design review checklist ("autonomy, tools and permissions" — সরাসরি); সপ্তাহ ১৮-এর "excessive agency" threat।

**যাচাই:** একটা "support agent" design করুন — ৫টা action (search orders, refund ≤ $50, refund > $50, send email, update address) — প্রতিটার autonomy level + justify; "capped refund" — কেন level 2 + cap + escalate (بزرگ refund-এ)।

**সোর্স:** [ID Stage 4 — "Autonomy levels"] + [ID Stage 8 — HITL design (precursor)] + [ID Stage 12 — "excessive agency" (precursor)]

---

## সপ্তাহ ১২-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **Workflow Patterns Showcase + Context Engineering + Autonomy Gate** — ৫টা workflow pattern-এর বাস্তবায়ন (একটা ছোট CLI-তে চালানো যায়), context engineering-এর demo (long conversation + notes-to-files), আর autonomy-র approval gate।

**কাঠামো:**
```
agent-learning-journey/week12-workflow-patterns/
├── patterns/
│   ├── __init__.py
│   ├── prompt_chaining.py     # extract → expand → format; mid-gates
│   ├── routing.py             # classifier + specialized handlers (billing/tech/general)
│   ├── parallelization.py     # sectioning (asyncio.gather) + voting
│   ├── orchestrator.py        # dynamic decompose → workers → merge
│   └── evaluator_optimizer.py # generator + evaluator loop (Pydantic scores)
├── agent_vs_workflow/
│   ├── decision.py            # classify(task) → chatbot|workflow|agent (LLM-based decision tree)
│   └── compare.py             # একই task — chatbot / fixed workflow / ReAct agent — quality/cost/latency
├── context_engineering/
│   ├── budget.py              # engineer_context — top-k + history + tool results budgets
│   ├── summarize.py           # summarize_history + key-facts extraction (lossless)
│   └── notes_to_files.py      # save_note/read_notes + agent loop-এ file-based scratchpad
├── autonomy/
│   ├── levels.py              # AutonomyLevel enum; maybe_execute() (suggest/approve/notify/auto)
│   ├── approval.py            # CLI approval gate + timeout
│   └── escalation.py          # escalate(context) + fail-closed on timeout
├── demo/
│   ├── workflow_demo.py       # ৫টা pattern একসাথে চালানোর CLI
│   ├── context_demo.py        # 10-turn chat → summarize → notes → resume
│   └── autonomy_demo.py       # write tool-এ approval; deny/approve
├── tests/
│   ├── test_prompt_chain.py   # gate fails → error; happy path
│   ├── test_routing.py        # classification accuracy (mock LLM)
│   ├── test_parallel.py       # sectioning (mock) & voting (mock)
│   ├── test_orchestrator.py   # plan validation (Pydantic); dedup check
│   ├── test_evaluator.py      # loop termination; max_iter; pass condition
│   ├── test_decision.py       # chatbot/workflow/agent classification (mock LLM)
│   ├── test_context.py        # budget; summarize; notes save/read
│   └── test_autonomy.py       # 4 levels; deny/approve; timeout fail-closed
├── metrics.md                 # pattern-ভেদে cost/latency; context budget before/after
├── bugs.md
├── demo.md
├── README.md                  # pattern decision tree diagram (Mermaid)
├── requirements.txt
├── .env.example
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **InterviewDuniya Stage 4 সম্পূর্ণ — exit checklist সব টিক:**
   - *"Agent loop with 3 tools, maximum steps and a cost cap, no framework"* ✓ (W6 থেকে, W12-এ re-verify)
   - *"Same task built as a fixed workflow, compared on success, cost and latency"* ✓ (`agent_vs_workflow/compare.py` — chatbot vs workflow vs agent)
   - *"Rewrote one badly described tool and showed fewer errors"* ✓ (W6 থেকে)
   - *"Can explain when not to use an agent"* ✓ (`agent_vs_workflow/decision.py` + README-এ decision tree)
2. **সপ্তাহ ১৪-এর LangGraph-এর "mental model" ভিত্তি:** প্রতিটা workflow pattern = একটা graph shape (chaining = sequential edges; routing = conditional edge; parallelization = fan-out/fan-in; orchestrator = dynamic subgraph; evaluator-optimizer = loop edge) — LangGraph-এ map করা সহজ হবে।
3. **সপ্তাহ ১৫-এর HITL ও সপ্তাহ ১৮-এর security-র precursor:** Autonomy levels + approval gate + escalation — সরাসরি।
4. **Demo:** `workflow_demo.py` — একই প্রশ্নে routing, chaining, parallelization চালান; `context_demo.py` — ১০-turn chat → summary; `autonomy_demo.py` — "send email" — approval prompt (deny/approve); decision tree diagram।

**বোনাস (ঐচ্ছিক):**
- `patterns/graph_mapping.md` — প্রতিটা pattern-এর LangGraph node/edge স্কেচ (W14-এর প্রস্তুতি)
- `agent_vs_workflow/compare.py`-তে eval — ৫টা task-এ তিন শ্রেণির সঠিকতা/খরচ/ল্যাটেন্সি (W17-এর eval precursor)
- `context_engineering/budget.py` — prompt-token হিসাব → cost অনুমান (`metrics.md`-এ)

---

## ৫টা রিচুয়াল — সপ্তাহ ১২-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week12-workflow-patterns/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 12: Workflow patterns (5 types) + context engineering (budget/summarize/notes-to-files) + autonomy gate (4 levels) + agent-vs-workflow decision tree"।
- `week01`–`week11` অক্ষত।
- README-এ **decision tree Mermaid diagram**:
  `task → chatbot? (yes) → done; (no) → predetermined steps? → workflow (5 patterns); (no) → dynamic steps? → ReAct/Plan-and-Execute/agent loop`।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই Stage 4-এর বাস্তব ফাঁদ):**
1. **Evaluator-optimizer-এ max_iter বাদ:** generator-evaluator loop-এ pass না হলে infinite loop — দেখুন ৩+ iteration-এ চলে, token/cost বাড়ে; `max_iter` বসিয়ে (W6 stop condition পুনঃপ্রয়োগ) থামে কি না।
2. **Summarization-এ "key facts" বাদ:** summarize_history-এ শুধু সাধারণ summary — নাম/তারিখ/সংখ্যা হারায়; পরের প্রশ্নে মডেল ভুল উত্তর দেয় (multi-turn test-এ ধরা পড়ে)।

`bugs.md`:
```
## Bug 19 — [তারিখ]
কী ভেঙেছিল: evaluator-optimizer-এ max_iter check নেই — evaluator "passed": false দিলে loop চলতেই থাকে
কীভাবে ধরলাম: mock evaluator সববার score 4 দিল → 10+ iteration; cost ৫× বেড়ে গেল
কীভাবে ঠিক করলাম: max_iter=3; pass না হলেও return
শিক্ষা: loop-এ stop condition (max_iter) বাধ্যতামূলক — W6-এর শিক্ষা পুনরাবৃত্তি

## Bug 20 — [তারিখ]
কী ভেঙেছিল: summarize_history-এ সাধারণ summary — গুরুত্বপূর্ণ key facts (নাম/তারিখ) হারায়
কীভাবে ধরলাম: 10-turn chat → summary → "প্রথম নাম কী?" প্রশ্নে ভুল উত্তর
কীভাবে ঠিক করলাম: structured key-facts আলাদা রাখা (lossless); summary-তে "preserve names/dates/decisions" নির্দেশ
শিক্ষা: summary lossy — critical data আলাদা (structured state) রাখতে হয় (W13-এর memory rules precursor)
```

**বাইসাপ্তাহিক:** Anthropic-র "Building Effective Agents" পেপার/ব্লগ একবার পড়ুন (workflow patterns + agent design) — আন্ডারলাইন করুন কোন pattern আপনার প্রজেক্টে apply হয়। (এটা প্রায় ১০-মিনিটের পড়া; W14-এর LangGraph-এর আগে বাধ্যতামূলক।)

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**official চলছে**)
- **Pattern-ভেদে তুলনা:** একই task (e.g., "৫-পয়েন্টের ডকুমেন্ট summary") — prompt chaining vs parallelization vs ReAct: latency, cost, success — ১০টা task × প্রতিটা pattern → `metrics.md`।
- **Context engineering:** context budget 4000 vs 8000 vs unlimited — token/cost, latency, quality (ঐচ্ছিক eval) — ১০টা query।
- **Voting:** ১০টা critical classification — ১ বার vs ৩ বার voting (accuracy/cost)।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**এগারো নম্বর cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "Stage 4 correctness (agent vs chatbot vs workflow decision — README-এ যুক্তি), workflow patterns implemented correctly (chaining gate, routing fallback, parallel asyncio, orchestrator validation, evaluator max_iter), context engineering (budget respected, summary lossless?), autonomy (4 levels, approval gate, fail-closed timeout), test coverage — এই ৫-এ `patterns/`, `context_engineering/`, `autonomy/`, `agent_vs_workflow/` review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (workflow pattern / agent design নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + ২-মিনিটের demo video (ঐচ্ছিক এই সপ্তাহে)
`demo.md` (৩–৫ লাইন):
```
# Week 12 — Workflow Patterns + Context Engineering + Autonomy
কী করে: ৫টা workflow pattern (chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer); context budget + summarize + notes-to-files; ৪-স্তরের autonomy + approval gate + escalation; agent-vs-workflow decision tree
কীভাবে চালাবে: python -m demo.workflow_demo ; python -m demo.context_demo ; python -m demo.autonomy_demo ; python -m agent_vs_workflow.compare
কী ভাঙা: approval gate CLI-only (UI/SSE-এ W14-এ); notes-to-files file-path security (W18-এ); evaluator-এর rubric simple (W17-এ LLM-judge calibration)
পরের ধাপ: Week 13 — Memory (short-term trim/summarize, long-term semantic/episodic/procedural, state & checkpoints)
```
স্ক্রিন রেকর্ডিং W10 থেকে চালু — এই সপ্তাহে ঐচ্ছিক (W13 থেকে প্রতিটা সপ্তাহে বাধ্যতামূলক)।

---

## সপ্তাহ ১২-এর exit gate

সপ্তাহ ১৩-এ (memory) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. Agent-এর ৫ উপাদান কী? কোনটা বাদ দিলে সেটা আর agent নয়?
2. Agent vs chatbot vs workflow — এক লাইনের পার্থক্য (next step কার সিদ্ধান্ত)?
3. "সবচেয়ে simple pattern যা কাজ করে" — কেন agent ডিফল্ট নয়? ৫টা task দিন যেখানে agent **নয়**।
4. ReAct vs Plan-and-Execute — এক লাইনে পার্থক্য; কখন কোনটা?
5. Reflection-এ লাভ কখন হয়, কখন নয়? determininistic check (schema validation) থাকলে প্রতিফলন দরকার?
6. Prompt chaining-এ "gate" কী কাজে?
7. Routing-এ classification ভুল হলে কী হয়? Fallback কীভাবে?
8. Parallelization-এর দুই রূপ (sectioning/voting) — পার্থক্য, কখন কোনটা?
9. Orchestrator-workers আর supervisor (W11) — পার্থক্য?
10. Evaluator-optimizer-এ "evaluator = আলাদা prompt" কেন — reflection-এর চেয়ে কী লাভ?
11. Context engineering — context-এ কী ঢুকবে, কী বাদ (৩টা উদাহরণ)?
12. "Lost in the middle" কী? কীভাবে handle করবেন?
13. Notes-to-files — context-এ না রেখে ফাইলে রাখার দুইটা লাভ? (W11-এর shared state-এর সাথে সম্পর্ক?)
14. Autonomy-র ৪ স্তর কী? "Send email" vs "Read email" — কোন স্তর, কেন?
15. Approval gate-এ timeout হলে **fail-open** না **fail-closed** — কেন?

**১৫-এর মধ্যে ১১টা পারলে** সপ্তাহ ১৩-এ যান। কম হলে — বিশেষত **প্রশ্ন ২, ৩, ৪, ১৩, ১৫** — আবার দেখে নিন, কারণ সপ্তাহ ১৩-এর memory (notes-to-files-এর পরিণত রূপ), সপ্তাহ ১৪-এর LangGraph (workflow patterns-এর graph রূপ), সপ্তাহ ১৫-এর HITL (autonomy levels-এর গভীর রূপ) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Agent = LLM+tools+loop+goal+memory | ID Stage 4 "What makes an agent" | 120D Day 9 (recap) |
| Agent vs chatbot vs workflow | ID Stage 4 "What makes an agent" | ID Stage 4 Q2 (precursor, W14) |
| When to use what (decision tree) | ID Stage 4 "What makes an agent" + "Simplest pattern" | ID Stage 4 exit checklist |
| ReAct (when NOT) | ID Stage 4 "Reasoning patterns" | 120D Day 9 (recap) |
| Plan-and-Execute (deeper) | ID Stage 4 "Reasoning patterns" | W11 planner→executor পুনঃপ্রয়োগ |
| Reflection (deeper, cost/trap) | ID Stage 4 "Reasoning patterns" | ID Stage 15 self-correction (precursor, W15) |
| Reasoning pattern choice framework | ID Stage 4 "Reasoning patterns" | ID Stage 4 "Simplest pattern" |
| Prompt chaining | ID Stage 4 "Workflow patterns" | Anthropic "Building Effective Agents" (precursor) |
| Routing | ID Stage 4 "Workflow patterns" | W4 model routing পুনঃপ্রয়োগ, ID Stage 6/14 conditional edge (precursor) |
| Parallelization (sectioning + voting) | ID Stage 4 "Workflow patterns" | W7 asyncio.gather পুনঃপ্রয়োগ |
| Orchestrator-workers | ID Stage 4 "Workflow patterns" | W11 supervisor পুনঃপ্রয়োগ |
| Evaluator-optimizer | ID Stage 4 "Workflow patterns" | ID Stage 9 LLM-as-judge (precursor, W17) |
| "Simplest pattern that works" rule | ID Stage 4 "Workflow patterns" | Anthropic "Building Effective Agents" (precursor) |
| Context window — what goes in | ID Stage 4 "Context engineering" | W3 token পুনঃপ্রয়োগ, W10 chunk budget পুনঃপ্রয়োগ |
| Summarising long histories | ID Stage 4 "Context engineering" | W3 multi-turn পুনঃপ্রয়োগ |
| Notes/plans to files | ID Stage 4 "Context engineering" | W11 shared state পুনঃপ্রয়োগ, W13/W14 checkpointer (precursor) |
| Autonomy levels (4) | ID Stage 4 "Autonomy levels" | ID Stage 8 HITL (precursor, W15), ID Stage 12 excessive agency (precursor, W18) |
| Approval gate + escalation | ID Stage 4 "Autonomy levels" | W6 read/write পুনঃপ্রয়োগ, ID Stage 8 HITL (precursor) |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **Decision tree** — "কখন agent, কখন workflow, কোন pattern" — ৫টা task classify করে এক লাইনে যুক্তি বলতে পারা (agent ডিফল্ট নয়); (২) **৫টা workflow pattern-এর বাস্তবায়ন** — chaining gate, routing fallback, parallel asyncio, orchestrator Pydantic plan, evaluator max_iter — সব ছোট ছোট হলেও কাজ করে এবং debug করা যায়; (৩) **Context engineering + autonomy** — context budget (summarize + notes-to-files) আর ৪-স্তরের autonomy (approval gate + fail-closed timeout) — সরাসরি W13-এর memory ও W15-এর HITL-এর ভিত্তি। বাকি সব (voting accuracy, escalate logic, approval UI) সপ্তাহ ১৩–১৫-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ১৩-এর state/checkpoint, সপ্তাহ ১৪-এর LangGraph (workflow pattern → graph), সপ্তাহ ১৫-এর HITL/durable execution-এর ভিত্তি। আর **exit gate-এর ২, ৩, ৪, ১৩, ১৫ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ১৩-এ যাবেন না।
