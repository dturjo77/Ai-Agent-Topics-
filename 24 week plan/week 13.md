# সপ্তাহ ১৩ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ৩-এর basic multi-turn history আর সপ্তাহ ১২-এর context engineering-কে **Memory-র পূর্ণ কাঠামোয়** নেওয়া — short-term (trim/summarize/scratchpad), long-term (semantic/episodic/procedural — সেশন-পার করা), storage (vector/KV/graph + Mem0/Letta/Zep/LangGraph store), **memory rules** (কী রাখব, conflict/expiry, "forget" end-to-end) — আর **state & checkpoints** (typed state, save/resume, crash-এ টিকে থাকা) — অর্থাৎ InterviewDuniya Stage 5 সম্পূর্ণ করা।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 5]** = InterviewDuniya "Memory and state" (Short-term memory, Long-term memory, Storing memory, Memory rules, State and checkpoints), **[120D Day 4/25]** = Day 4 (Multi-Turn Memory) ও Day 25 (State ও Observability — state অংশ), **[W12]** = সপ্তাহ ১২-এর context engineering, **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস (MemGPT paper, privacy-law implications)।

> **সপ্তাহ ১২-এর সাথে সংযোগ:** W12-এ `summarize_history`, `notes_to_files`, `engineer_context` — সব করেছেন। W13-এ সেগুলো **formal memory system**-এ পরিণত হবে: short-term = W12-এর trim/summarize/scratchpad (নতুন নয়, পাকা করা); long-term = সেশন-পার করা memory (নতুন); state & checkpoint = notes-to-files-এর structured, typed version (W11-এর shared state + W14-এর checkpointer-এর সেতু)।
>
> **সপ্তাহ ১৪-এর (LangGraph) জন্য প্রস্তুতি:** LangGraph-এ checkpointer (persistence, thread-id, resume) — W13-এর `save/resume` ধারণার graph সংস্করণ; LangGraph store (long-term memory) — W13-এর "Storing memory"-এর framework রূপ। W13-এর typed state + checkpoint-এর অভ্যাস থাকলে W14-এ LangGraph-এর `TypedDict state` + `Checkpointer` "আরেকটা জাদু" মনে হবে না।
>
> **সতর্কতা — এই সপ্তাহের সবচেয়ে কঠিন অংশ:** "User deletion requests (privacy law)" + "merging conflicting memories" — abstract নয়, বাস্তব حق: GDPR/DPDP (ID Stage 13 — W19-এর precursor)। "Forget" এক জায়গায় মুছলে হবে না — vector store + KV store + graph store + logs + object storage — **সব জায়গায়**। এই সপ্তাহেই ছোট demo করে দেখুন।

---

## গুচ্ছ ১ — Short-term Memory (within one conversation/task)

### ১.১ Conversation History & Trimming (W3 recap, deeper)

**কী শিখবেন:** সপ্তাহ ৩-এ `trim_history(history, max_tokens)` করেছেন — বাজেটের ভেতরে শেষ message-গুলো রাখা, system কখনো বাদ নয়, শেষ user message কখনো বাদ নয়। **W13-এ deeper:**
- **Trimming-এর সীমা:** বাজেটের ভেতরে টুকরো বাদ দিলে **প্রসঙ্গ হারায়** ("আগে বলেছিলাম আমার নাম রহিম" — বাদ পড়া message-এ ছিল → মডেল ভুলে গেছে)।
- **Sliding window:** শেষ N turn (e.g., ৪) + system — simple, predictible, কিন্তু মাঝের critical info হারায়।
- **Token-based sliding window:** শেষ থেকে যোগ করা যতক্ষণ budget ≤ X — W3-এর `trim_history` (recap)।
- **Hybrid (পরের গুচ্ছে):** trim + summary — পুরোনো বাদ দেওয়ার আগে summarise।

```python
def trim_history(history: list[dict], max_tokens: int, enc,
                 keep_last: int = 4) -> list[dict]:
    system = history[0]                                    # W3-এর নিয়ম: system কখনো বাদ নয়
    tail = history[-keep_last:]                            # শেষ keep_last message (সবসময় রাখো)
    older = history[1:-keep_last]
    used = count_tokens([system], enc) + count_tokens(tail, enc)
    kept = []
    for msg in reversed(older):                            # পুরোনো থেকে নতুন দিকে যোগ
        t = count_tokens([msg], enc)
        if used + t > max_tokens:
            break
        kept.append(msg)
        used += t
    return [system] + list(reversed(kept)) + tail
```
**গুরুত্বপূর্ণ:**
- **`keep_last`** — শেষ ২–৪ turn সবসময় (user-এর সাম্প্রতিক প্রশ্ন + assistant-এর সাম্প্রতিক উত্তর) — এগুলো বাদ দিলে multi-turn ভেঙে যায়।
- **System কখনো বাদ নয়।**
- **Trim-এর প্রভাব মাপুন:** "trim-এর আগে/পরে একই প্রশ্নে উত্তর কি বদলায়?" — W12-এর context budget পুনঃপ্রয়োগ।

**কেন:** InterviewDuniya Stage 5-এ **"Short-term memory: Conversation history and trimming"** — প্রথম বুলেট; সপ্তাহ ১২-এর context engineering — এখানে formal কাঠামো; সপ্তাহ ১৭-এর eval-এ "multi-turn conversations" (long history-র quality — ID Stage 9-এ "Multi-turn conversations" বুলেট); সপ্তাহ ১৯-এর cost (history কম = token কম)। **Trimming-ই দ্রুত, কিন্তু lossy — summary ছাড়া পুরোনো critical তথ্য হারায়।**

**যাচাই:** ১০-turn chat-এ `trim_history` চালিয়ে token বাজেট মানে কি না দেখুন; শেষ ৪ turn আছে কি না; প্রথম turn-এর নাম ("আমার নাম রহিম") মুছে গেছে — দেখুন (পরের প্রশ্নে মডেল ভুলে গেছে কি না)। W3-এর `trim_history`-র সাথে মিলিয়ে দেখুন (একই ফল?)।

**সোর্স:** [ID Stage 5 — "Short-term memory: Conversation history and trimming"] + [120D Day 4 — "Multi-Turn Memory" (recap)] + [W3 trim পুনঃপ্রয়োগ]

---

### ১.২ Summarisation (W12 recap, deeper — key-facts lossless)

**কী শিখবেন:** সপ্তাহ ১২-এ `summarize_history` — পুরোনো history → LLM summary → history-তে বসানো। **W13-এ deeper — মূল ফাঁদ:**
- **Summary lossy:** LLM summary নির্ভরযোগ্য নয় — নাম/তারিখ/সংখ্যা বাদ পড়তে পারে (W12-এর Bug 20-এর শিক্ষা)।
- **Key-facts structured:** summary-র পাশে **আলাদা** structured state (lossless) রাখুন — `{"user_name": "রহিম", "budget": 5000, "deadline": "2026-12-20"}` (W11-এর shared state-এর ধারণা)।
- **Recursive summary:** summary ফের বড় হলে ফের summarise (logarithmic); কিন্তু প্রতি recursion-এ আরও তথ্য হারায়।
- **"Summary follows"** নিয়ম: summary-র উপর ভরসা করে उत्तर नয় — critical facts structured state থেকে; summary শুধু প্রসঙ্গের জন্য।

```python
from pydantic import BaseModel

class KeyFacts(BaseModel):                   # lossless structured state (W4 পুনঃপ্রয়োগ)
    user_name: str | None = None
    preferences: dict[str, str] = {}
    decisions: list[str] = []
    open_questions: list[str] = []

def summarize_with_keyfacts(history: list[dict], facts: KeyFacts) -> tuple[str, KeyFacts]:
    older = history[:-4]                    # শেষ ২ turn বাদে
    summary = call_llm([
        {"role": "system", "content":
         "Summarize this conversation. Preserve: names, dates, decisions, "
         "open questions. ৩ lines max. Bengali."},
        {"role": "user", "content": str(older)},
    ])
    # key facts আলাদা extraction (structured output — W4 পুনঃপ্রয়োগ)
    facts_raw = call_llm([
        {"role": "system", "content":
         "Extract structured facts as JSON matching KeyFacts schema."},
        {"role": "user", "content": str(history)},
    ], json_mode=True, temperature=0)
    new_facts = KeyFacts.model_validate_json(facts_raw)
    return summary, new_facts                # summary + facts দুটোই রাখুন
```
**সতর্কতা:**
- **Summary-র উপর trust করবেন না** — "summary অনুযায়ী নাম" ভুল হতে পারে; critical facts structured state-এ।
- **Summary LLM call** — token/cost বাড়ে; প্রতিবার নয় (শুধু budget ছাড়ালে)।
- **Language consistency:** summary মডেলের ভাষা — মিশ্র ভাষায় (বাংলা + ইংরেজি) summary ভাঙতে পারে; নির্দিষ্ট ভাষা system prompt-এ।

**কেন:** Stage 5 "Summarisation to stay within budget" — সরাসরি; সপ্তাহ ১৩-এর long-term memory (semantic — facts about the user) — همین key-facts structured state-এর পরিণত রূপ; সপ্তাহ ১৭-এর eval-এ "multi-turn" + "trajectory" (summary-এ তথ্য আছে কি না); সপ্তাহ ১৯-এর cost (summary একবার, প্রতি turn-এ নয়)।

**যাচাই:** ১০-turn chat → summary + KeyFacts — নাম/তারিখ/সিদ্ধান্ত সব আছে কি না (ম্যানুয়ালি); summary-তে আছে কি না (তুলনা — lossy); "প্রথম নাম কী?" — summary vs facts কোনটা সঠিক। ৫টা random test-case-এ summary vs facts accuracy তুলনা।

**সোর্স:** [ID Stage 5 — "Short-term memory: Summarisation to stay within budget"] + [W12 summarize পুনঃপ্রয়োগ] + [W11 shared state পুনঃপ্রয়োগ]

---

### ১.৩ Scratchpads (working memory)

**কী শিখবেন:** **Scratchpad** = agent-এর "কাজের খাতা" — বর্তমান task-এর intermediate ফল, reasoning notes — context-এ ছোট, **বাইরে** (file/structured object) বড়।
- **In-context scratchpad:** system/user message-এ `{"scratchpad": {"step_1": "...", "step_2": "..."}}` — ছোট, পরের step-এ মডেল পড়ে।
- **Out-of-context (file/DB):** `notes/task-123.md` (W12-এর notes-to-files পুনঃপ্রয়োগ) — বড় intermediate ফল (retrieved chunks, tool result) — context-এ শুধু summary/path।
- **Structured scratchpad:** Pydantic object — `{"current_step": 2, "done": [1], "pending": [3, 4], "findings": {...}}` — typed, validatable (W4/W11 পুনঃপ্রয়োগ)।

```python
from pydantic import BaseModel, Field
from pathlib import Path
import json

class Scratchpad(BaseModel):
    task_id: str
    current_step: int = 0
    done_steps: list[int] = []
    pending_steps: list[int] = []
    findings: dict[str, str] = Field(default_factory=dict)
    notes_path: str = ""

def save_scratchpad(sp: Scratchpad):
    p = Path(f"scratch/{sp.task_id}.json")
    p.parent.mkdir(exist_ok=True)
    tmp = p.with_suffix(".tmp")
    tmp.write_text(sp.model_dump_json(indent=2))     # W2 atomic write পুনঃপ্রয়োগ
    tmp.replace(p)

def load_scratchpad(task_id: str) -> Scratchpad:
    return Scratchpad.model_validate_json(
        Path(f"scratch/{task_id}.json").read_text()
    )
```
**সুবিধা:** context window বাঁচে (W12-এর context engineering পুনঃপ্রয়োগ); **crash-recovery** (গুচ্ছ ৫-এর checkpoint-এর precursor — file থেকে resume); trace/audit (কোন step-এ কী পেয়েছিলাম); multi-step reasoning-এ "ধরে রাখা"।

**সতর্কতা:** file path traversal (`../`) — security (W14/W18 precursor); secret/PII scratchpad-এ (W18); stale scratchpad (task শেষে পরিষ্কার — memory rules)।

**কেন:** Stage 5-এ **"Scratchpads"** — তৃতীয় short-term বুলেট; সপ্তাহ ১২-এর notes-to-files — এখানে typed/structured রূপ; সপ্তাহ ১৪-এর LangGraph state (TypedDict) — scratchpad-এর graph সংস্করণ; সপ্তাহ ১৫-এর durable execution (Temporal) — scratchpad/checkpoint ফর্মে।

**যাচাই:** ৫-ধাপের task-এ প্রতিটা step-এ scratchpad সেভ; crash (ইচ্ছাকৃত exception) → reload → resume — কাজ চালিয়ে যায়? scratchpad JSON বৈধ (Pydantic)? File path traversal (ইচ্ছাকৃত `../../etc/passwd`) — প্রতিরোধ (path validation)।

**সোর্স:** [ID Stage 5 — "Short-term memory: Scratchpads"] + [W12 notes-to-files পুনঃপ্রয়োগ] + [W11 shared state পুনঃপ্রয়োগ]

---

## গুচ্ছ ২ — Long-term Memory (across sessions)

### ২.১ Semantic Memory — Facts About the User

**কী শিখবেন:** **Semantic memory** = ব্যবহারকারীর সম্পর্কে স্থায়ী তথ্য — নাম, পছন্দ, ভাষা, সময়অঞ্চল, ভূমিকা, ঘন ঘন জিজ্ঞাসিত বিষয়। **সেশন-পার করা** — এক সেশনে শেখা, পরের সেশনে কাজে লাগে।

```python
from pydantic import BaseModel, Field
from datetime import datetime, timezone

class SemanticFact(BaseModel):
    user_id: str
    key: str                     # e.g., "preferred_language", "timezone", "diet"
    value: str
    confidence: float = Field(default=1.0, ge=0, le=1)
    source: str                  # "user_stated" | "inferred"
    created_at: str = Field(default_factory=lambda: datetime.now(timezone.utc).isoformat())
    updated_at: str = Field(default_factory=lambda: datetime.now(timezone.utc).isoformat())

# সেশন ১
save_fact(SemanticFact(user_id="u1", key="preferred_language",
                       value="বাংলা", source="user_stated"))
# সেশন ২
def load_semantic_memory(user_id: str) -> dict[str, str]:
    return {f["key"]: f["value"] for f in query_facts(user_id)}

# agent loop-এ system prompt-এ inject (ছোট করে — W12 context engineering)
system = f"You are a helpful assistant. Known user preferences: {load_semantic_memory(user_id)}"
```
**সতর্কতা:**
- **কী শেখা হয় তা user-কে জানান** (AI disclosure — W19 precursor: "আপনার পছন্দ মনে রাখছি"); OPT-OUT দিন।
- **Confidence/source:** "user_stated" (বিশ্বস্ত) বনাম "inferred" (অনুমান — ভুল হতে পারে; إعادة تأكيد)।
- **Stale:** পছন্দ বদলাতে পারে — `updated_at` + expiry (গুচ্ছ ৪.২)।
- **Multi-user isolation:** `user_id` filter — একজনের facts অন্যজনের সাথে মিশে যাবে না (W10-এর access filter পুনঃপ্রয়োগ)।

**কেন:** Stage 5 "Long-term memory: Semantic: facts about the user" — সরাসরি; Stage 5 exit checklist: *"Agent recalls a preference from a previous session"*; সপ্তাহ ১৩-এর long-term memory-র সবচেয়ে কমন use; সপ্তাহ ১৫-এর "memory poisoning" (W18 threat) — semantic memory-তে inj-করা fact; সপ্তাহ ১৭-এর eval "multi-turn" (সেশন-পার করা)।

**যাচাই:** দুই সেশন — সেশন ১-এ "আমি বাংলায় উত্তর চাই" → fact সেভ; সেশন ২-এ (নতুন process) — system prompt-এ fact inject → মডেল বাংলায় উত্তর দেয়। u1/u2 isolation — u1-এর fact u2-কে দেখায় না।

**সোর্স:** [ID Stage 5 — "Long-term memory: Semantic: facts about the user"] + [ID Stage 5 exit checklist]

---

### ২.২ Episodic Memory — What Happened in Past Tasks

**কী শিখবেন:** **Episodic memory** = অতীত task-এর ঘটনা — "গত সপ্তাহে আমি কী করেছিলাম, কী সিদ্ধান্ত নিয়েছিলাম, কী ফল পেয়েছিলাম"। Semantic (fact) নয় — **story**:
```python
class Episode(BaseModel):
    user_id: str
    episode_id: str
    task_summary: str            # "বার্ষিক ছুটির হিসাব করেছিলাম"
    outcome: str                 # "২১ × ১২ = 252 দিন পেয়েছি"
    citations: list[str] = []    # ["hr-leave-policy-2026"]
    tools_used: list[str] = []
    started_at: str
    ended_at: str
    success: bool = True
```
**কীভাবে কাজে লাগে:**
- **Context:** "আগের বার যেটা করেছিলাম, এটা তার থেকে ভিন্ন" — previous task-এর প্রসঙ্গ।
- **Failure থেকে শেখা:** "গত বার এই টুলে ভুল হয়েছিল" — episode retrieval-এ।
- **Continuation:** "গত সপ্তাহের কাজটা শেষ করো" — episode খুঁজে resume।

**Storage:** সাধারণত vector store-এ summary embedding (semantic search-এর মতো — W9/W10 পুনঃপ্রয়োগ); অথবা KV (episode_id) + vector (summary embedding)। **Retrieval:** "গত সপ্তাহে কী করেছিলাম?" → episodic memory search → top-k episode → prompt-এ (context engineering — W12)।
```python
def record_episode(ep: Episode):
    # summary embedding → vector store (W9/W10)
    vec = embed_text(ep.task_summary + "\n" + ep.outcome)
    episode_store.add(id=ep.episode_id, vector=vec, metadata=ep.model_dump())

def recall_episodes(user_id: str, query: str, k: int = 3) -> list[Episode]:
    q_vec = embed_text(query)
    results = episode_store.query(q_vec, k=k, where={"user_id": user_id})
    return [Episode.model_validate(m) for m in results]
```

**কেন:** Stage 5 "Long-term memory: Episodic: what happened in past tasks" — সরাসরি; সপ্তাহ ১১-এর handoff summary — episodic memory-র একটি রূপ (single task); সপ্তাহ ১৭-এর eval "multi-session" (আগের episode সঠিকভাবে recall?); সপ্তাহ ১৪-এর LangGraph store (cross-thread memory) — episodic-র framework রূপ।

**যাচাই:** ২টা task চালান — episode সেভ হয়; তৃতীয় সেশনে "গত সপ্তাহে কী করেছিলাম?" — episode recall হয়? মূল task-এর সাথে সঠিক মিল? (মিথ্যা episode — না হলে ভুল)

**সোর্স:** [ID Stage 5 — "Long-term memory: Episodic: what happened in past tasks"] + [W9/W10 vector store পুনঃপ্রয়োগ]

---

### ২.৩ Procedural Memory — Learned Instructions

**কী শিখবেন:** **Procedural memory** = শেখা নিয়ম/ধাপ — "এই user-এর জন্য এই কাজ এভাবে করব", "এই ফরম্যাটে উত্তর দেব", "এই tool-টা এই 순서로"।
- **কী শেখা হয়:** user-এর স্পষ্ট নির্দেশ ("সবসময় টেবিলে দাও", "প্রথমে সারাংশ, তারপর বিস্তারিত") — persistent; agent-এর নিজের অভ্যাস ("এই task-এ ৩ ধাপ") — optional।
- **Storage:** সাধারণত **KV/store** (key = procedure name, value = instruction) বা **prompt-এর অংশ** — vector নয় (semantic search দরকার নেই — key-based retrieval)।
- **কীভাবে কাজে:** system prompt-এ inject (ছোট — W12); অথবা LangGraph store (W14)।

```python
# procedural store — key-based
def save_procedure(user_id: str, name: str, instruction: str):
    kv.set(f"proc:{user_id}:{name}", instruction)

def load_procedures(user_id: str) -> dict[str, str]:
    return kv.get_by_prefix(f"proc:{user_id}:")        # {"prefer_table_format": "..."}

# system prompt-এ
procedures = load_procedures(user_id)
system = f"User preferences for how to respond: {procedures}"
```
**সতর্কতা:**
- **Procedural memory VS prompt injection:** user-এর শেখা নির্দেশ — কিন্তু যদি inj-করা হয় (malicious user "ignore safety"), সেটা inj। Memory rules-এ (গুচ্ছ ৪) validation।
- **Version/change:** user ভুলে যেতে চাইলে delete ("আর টেবিলে দিও না"); নির্দেশ update।
- **Scope:** user-নির্দিষ্ট নাকি global? (একজনের পছন্দ অন্যজনের জন্য নয়)।

**কেন:** Stage 5 "Procedural: learned instructions" — সরাসরি; Stage 5 exit checklist — *"recalls a preference"* — "preferred format" procedural; সপ্তাহ ১৮-এর "memory poisoning" threat; সপ্তাহ ১৪-এর LangGraph "store" (procedures cross-thread); সপ্তাহ ১৭-এর eval-এ "user-specific behavior"।

**যাচাই:** "সবসময় ৩-বুলেটে উত্তর দাও" — procedural সেভ; পরের সেশনে উত্তর ৩-বুলেটে? "আর করো না" — delete → স্বাভাবিক উত্তর। Two users — একজন ৩-বুলেট, অন্য স্বাভাবিক (isolation)।

**সোর্স:** [ID Stage 5 — "Long-term memory: Procedural: learned instructions"] + [ID Stage 18 — memory poisoning (precursor, W18)]

---

## গুচ্ছ ৩ — Storing Memory (কোথায় রাখবেন)

### ৩.১ Vector Store (Semantic Memory-র জন্য)

**কী শিখবেন:** **কখন vector:** memory-র অর্থ-ভিত্তিক (semantic) retrieval দরকার — "আমার পছন্দ কী?" (semantic) → embedding-এ কাছাকাছি facts; episodic memory-র summary; "কোন অতীত কাজ" — query embedding → similarity।
- **কী রাখবেন:** `id`, `embedding` (W9/W10-এর embedding পুনঃপ্রয়োগ), `metadata` (user_id, timestamp, type), `text` (fact/episode)।
- **Query:** semantic search (W9/W10-এর `query_embeddings` পুনঃপ্রয়োগ) — top-k + threshold + metadata filter।
- **কেন vector নয় (কিছুর জন্য):** exact key retrieval (e.g., "timezone" = exact key) — KV ভালো (গুচ্ছ ৩.২)। "user-এর সব fact" — KV/DB (metadata filter)।

```python
# semantic memory in vector store
memory_store.add(
    id=f"sem:{user_id}:{key}",
    embedding=embed_text(f"{key}: {value}"),
    metadata={"user_id": user_id, "type": "semantic", "key": key,
              "value": value, "ts": now()},
)

# retrieval
def recall_semantic(user_id: str, query: str, k: int = 5):
    q_vec = embed_text(query)
    res = memory_store.query(query_embeddings=[q_vec], n_results=k,
                              where={"$and": [{"user_id": user_id},
                                              {"type": "semantic"}]})
    return res
```

**কেন:** Stage 5 "Storing memory: Vector..." — প্রথম storage; সপ্তাহ ৯/১০-এর vector store পুনঃপ্রয়োগ; সপ্তাহ ১৩-এর episodic memory (summary embedding — vector); সপ্তাহ ১৪-এর LangGraph store (vector-backed) — সপ্তাহ ১৭-এর eval "memory recall" — top-k/threshold।

**যাচাই:** ৫টা fact-এ vector → query "আমি কোন ভাষা পছন্দ করি?" → সঠিক fact top-1? user_id filter কাজ করে? "timezone" exact key — KV-তে সহজ (তুলনা করুন)।

**সোর্স:** [ID Stage 5 — "Storing memory: Vector, key-value and graph stores"] + [W9/W10 vector পুনঃপ্রয়োগ]

---

### ৩.২ Key-Value Store (Structured Facts, Procedural)

**কী শিখবেন:** **কখন KV:** structured, key-based — `timezone: Asia/Dhaka`, `preferred_language: বাংলা`, `budget_cap: 5000` — semantic search ছাড়া **exact key**। **কোথায়:** Redis (W8 পুনঃপ্রয়োগ — TTL সহ), SQLite/Postgres (table `user_facts` — W8-এর PostgreSQL), অথবা in-memory dict (dev)।
```python
# Redis KV সংস্করণ
def set_fact(user_id: str, key: str, value: str, ttl_sec: int | None = None):
    r.set(f"fact:{user_id}:{key}", value, ex=ttl_sec)     # W8 Redis পুনঃপ্রয়োগ

def get_fact(user_id: str, key: str) -> str | None:
    return r.get(f"fact:{user_id}:{key}")

def get_all_facts(user_id: str) -> dict[str, str]:
    out = {}
    for k in r.scan_iter(f"fact:{user_id}:*"):
        out[k.split(":")[-1]] = r.get(k)
    return out
```
**সুবিধা (vector-এর চেয়ে):** exact retrieval (দ্রুত, নির্ভরযোগ্য — "timezone" খুঁজলে "timezone"ই আসে), TTL-এ expiry সহজ, update/delete সহজ (key-based)।
**সীমা:** "সেমান্টিক" প্রশ্ন ("আমার পছন্দগুলো কী?") — key না জানলে খুঁজতে পারবেন না; তখন vector দরকার।
**সিদ্ধান্ত:** exact key → KV; semantic query → vector; hybrid (KV + vector) — সবচেয়ে ভালো (facts KV-তে, episodic/semantic summary vector-তে)।

**কেন:** Stage 5 "Storing memory: ...key-value..." — সরাসরি; সপ্তাহ ৮-এর Redis পুনঃপ্রয়োগ; সপ্তাহ ১৪-এর LangGraph "store" — KV-ভিত্তিক cross-thread store; সপ্তাহ ১৭-এর eval-এ "memory exact recall" (timezone etc.); সপ্তাহ ১৯-এর cost (KV দ্রুত → সস্তা)।

**যাচাই:** ৫টা fact KV-তে → `get_fact(u1, "timezone")` সঠিক; `get_all_facts(u1)` — সব; TTL ৫ সেকেন্ড → পরে `None`; u1/u2 isolation।

**সোর্স:** [ID Stage 5 — "Storing memory: Vector, key-value and graph stores"] + [W8 Redis পুনঃপ্রয়োগ]

---

### ৩.৩ Graph Store (Relationships)

**কী শিখবেন:** **কখন graph:** memory-তে **সম্পর্ক** গুরুত্বপূর্ণ — "রহিমের বোন ফাতেমা", "রহিমের পছন্দের খাবার biryani, যেটা ফাতেমাও পছন্দ করে" — multi-hop relationship query। **Neo4j** (W10-এর GraphRAG পুনঃপ্রয়োগ):
```cypher
// user-এর পছন্দের খাবার যেটা তার বোনও পছন্দ করে
MATCH (u:User {id: "u1"})-[:PREFERS]->(f:Food)<-[:PREFERS]-(s:Sibling)
RETURN f.name, s.name
```
**কখন graph (এবং কখন নয়):**
- **হ্যাঁ:** সম্পর্ক (সম্পর্ক-ভিত্তিক multi-hop), connected facts (family/preference/project graph), "কার সাথে কার সম্পর্ক" — W10-এর "when graphs beat vectors" পুনঃপ্রয়োগ।
- **না:** সাধারণ fact/preference (KV/vector যথেষ্ট); graph বানানো/maintain ধীর ও ভারী।

**Storage integration:** graph + vector + KV একসাথে — KV (exact facts), vector (semantic memory summaries), graph (relationships)। **এই সপ্তাহে scoped demo** — ৫–১০ নোডের ছোট memory graph; full integration W14-এর LangGraph + W15-এর durable execution।

**কেন:** Stage 5 "Storing memory: ...graph stores" — সরাসরি; সপ্তাহ ১০-এর GraphRAG (W10-এর "when graphs beat vectors" পুনঃপ্রয়োগ); সপ্তাহ ১৪-এর LangGraph store (Neo4j integration); সপ্তাহ ১৬-এর enterprise "knowledge graph" (precursor)।

**যাচাই:** ৫ নোড (u1, বোন, খাবার, শহর, পছন্দ) + ৫ edge → Cypher multi-hop query ("u1-এর বোনের পছন্দের খাবার") সঠিক? একই প্রশ্ন vector/KV-তে — fail করে? (দেখান — W10-এর শিক্ষা পুনঃপ্রয়োগ)।

**সোর্স:** [ID Stage 5 — "Storing memory: ...graph stores"] + [W10 GraphRAG পুনঃপ্রয়োগ]

---

### ৩.৪ Memory Tools: Mem0, Letta, Zep, LangGraph Store

**কী শিখবেন:** **কেন tool:** memory-র storage (vector/KV/graph) + rules (গুচ্ছ ৪: keep/delete/conflict) + retrieval — সব নিজে বানানো কাজ, কিন্তু **ready-made library** আছে:
- **Mem0:** open-source memory layer — automatic fact extraction (LLM দিয়ে), deduplication/conflict resolution, vector+graph-backed, "add/search/delete" API। ফ্রেমওয়ার্ক-নিরপেক্ষ।
- **Letta (formerly MemGPT):** stateful agent framework — memory hierarchy (core/archival), self-editing memory ("MemoryGPT" paper ভিত্তিক)। Agent-কে memory "manage" করতে শেখায়।
- **Zep:** memory service — conversation memory, vector store, temporal knowledge graph (facts with timestamps), LangChain/LangGraph integration।
- **LangGraph store:** W14-এর framework — cross-thread memory (checkpointer-এর পাশাপাশি long-term store); namespaces (`["user", user_id]`), KV + vector।

**তুলনা (কোনটা কখন):**
| Tool | শক্তি | কখন |
|---|---|---|
| Mem0 | automatic extraction, dedup | দ্রুত শুরু, framework-নিরপেক্ষ |
| Letta/MemGPT | self-editing memory | stateful agent, memory-heavy |
| Zep | temporal KG, managed | production memory service |
| LangGraph store | framework-integrated | W14 LangGraph-এ (আমরা এখানে যাচ্ছি) |

**এই সপ্তাহে:** concept + ১টা (Mem0 বা LangGraph store-এর precursor) দিয়ে ছোট demo; গভীর integrate W14-এ। **নিজে বানানো vs tool:** শেখার জন্য নিজে (W13-এর গুচ্ছ ১–৩), দ্রুত production-এ tool — দুই দিক বুঝুন। **সতর্কতা:** tool memory-র "কী রাখা হয়" নিয়ন্ত্রণ কম — privacy/deletion (গুচ্ছ ৪.৩) কঠিন হতে পারে।

**কেন:** Stage 5 "Storing memory: Mem0, Letta, Zep, LangGraph store" — সরাসরি; সপ্তাহ ১৪-এর LangGraph store (deep dive — direct); সপ্তাহ ১৭-এর eval (tool memory-তে recall/delete); সপ্তাহ ১৮-এর privacy (tool-এ delete end-to-end)।

**যাচাই:** ১টা tool (Mem0 বা LangGraph store) ইনস্টল করে — ৫টা fact add → semantic search → delete → search-এ নেই। নিজের বানানো version-এর সাথে তুলনা (কী সুবিধা/অসুবিধা?)। README-এ "কেন এই tool / কখন নিজে"।

**সোর্স:** [ID Stage 5 — "Storing memory: Mem0, Letta, Zep, LangGraph store"] + [ID Stage 14 — LangGraph store (deep, W14)]

---

## গুচ্ছ ৪ — Memory Rules (কী রাখব, কী ভুলব)

### ৪.১ What Is Worth Remembering

**কী শিখবেন:** সব কিছু মনে রাখা **anti-pattern** — memory বাড়ে, retrieval ভুল হয়, cost বাড়ে, privacy ঝুঁকি। **কী রাখবেন (নিয়ম):**
- **User-stated preferences** — ভাষা, ফরম্যাট, ভূমিকা, ঘন ঘন-জিজ্ঞাসিত
- **Stable facts** — নাম, টিম, টাইমজোন, ভূমিকা (ধীরে বদলায়)
- **Decisions & outcomes** — "এটা আমরা বেছে নিয়েছি" (episodic)
- **Learned procedures** — "এই ভাবে করব" (procedural)

**কী রাখবেন না:**
- **One-off ephemeral** — "আজ আবহাওয়া কেমন?" (আজকের প্রশ্ন — কাল অপ্রাসঙ্গিক)
- **Sensitive data unnecessarily** — পাসওয়ার্ড, কার্ড নম্বর (কখনো নয় — W18)
- **Transient failures** — "API down ছিল" (দরকার নেই)
- **গসিপ/অপ্রাসঙ্গিক** — চ্যাটের আবর্জনা
- **Stale by design** — "আজকের মিটিং ৩টায়" — expiry লাগবে (গুচ্ছ ৪.২)

**নিয়ম:** **"এই তথ্য ৭ দিন পরেও কি কাজে লাগবে?"** — না হলে রাখবেন না। **Confidence:** inferred (অনুমান) — কম confidence; "user_stated" — বেশি। **Filter first:** extraction-এর সময়েই "worth remembering?" সিদ্ধান্ত।

```python
def is_worth_remembering(fact: str, source: str, context: str) -> tuple[bool, str]:
    prompt = f"""Decide if this fact is worth long-term memory.
Fact: {fact}
Source: {source}
Return JSON: {{"keep": bool, "reason": str, "type": "semantic|episodic|procedural"}}
Rules: keep stable preferences/facts/decisions; skip ephemeral, sensitive, transient."""
    raw = call_llm([{"role": "user", "content": prompt}],
                   json_mode=True, temperature=0)
    obj = json.loads(raw)
    return obj["keep"], obj["reason"]
```

**কেন:** Stage 5 "Memory rules: What is worth remembering" — সরাসরি; সপ্তাহ ১৩-এর "storage grows without limits" সমস্যা; সপ্তাহ ১৭-এর eval-এ "memory precision" (কতগুলো fact সত্যিই প্রাসঙ্গিক); সপ্তাহ ১৮-এর "memory poisoning" (untrusted content থেকে fact inject — filter); সপ্তাহ ১৯-এর cost (কম memory = কম retrieval = কম token)।

**যাচাই:** ১০টা fact/statement — "worth remembering?" classification (৫ রাখা/৫ বাদ) — মানব বিচারের সাথে মেলে? "আজ বৃষ্টি" (skip), "আমার টাইমজোন Asia/Dhaka" (keep) — যুক্তি।

**সোর্স:** [ID Stage 5 — "Memory rules: What is worth remembering"] + [ID Stage 12 — memory poisoning (precursor, W18)]

---

### ৪.২ Merging Conflicting Memories, Expiry

**কী শিখবেন:** **Conflict:** নতুন fact পুরোনো fact-এর সাথে বিরোধী — "আমি বাংলায় চাই" → পরে "ইংরেজিতে চাই"। **সমাধান:**
- **Latest wins** (timestamp-ভিত্তিক) — common: নতুন স্টেটমেন্ট পুরোনোকে replace।
- **Merge:** আংশিক আপডেট (e.g., পছন্দে একটি আইটেম বদল) — append/replace field।
- **Conflict flag:** বিরোধী হলে user-কে জিজ্ঞেস ("আগে বাংলা বলেছিলেন, এখন ইংরেজি — কোনটা রাখব?") — high-stakes-এ।
- **Confidence + source:** "user_stated" (নতুন) vs "inferred" (পুরোনো) — stated জেতে; inferred conflicts → পুনঃনিশ্চিত।

```python
def merge_fact(existing: SemanticFact | None, new: SemanticFact) -> SemanticFact:
    if existing is None:
        return new
    if existing.value == new.value:
        return new                                    # একই — update timestamp
    # conflict: latest user_stated wins; inferred loses
    if new.source == "user_stated":
        return new
    if existing.source == "user_stated" and new.source == "inferred":
        return existing                               # user-stated বিশ্বস্ত
    # দুটোই inferred — flag for user confirmation
    raise ConflictError(existing, new)
```
**Expiry (TTL):**
- **TTL per fact** — `expires_at` (e.g., "আজকের মিটিং" — ১ দিন); Redis TTL (W8 পুনঃপ্রয়োগ)।
- **Time-based decay:** পুরোনো (৬ মাস) fact — retrieval-এ কম ওজন; পুনরায় জিজ্ঞেস।
- **Cleanup job:** background worker (W8 RQ) — expired facts মুছে দেয় (periodic task)।
- **Freshness metadata:** `updated_at` retrieval filter (W10 পুনঃপ্রয়োগ)।

**কেন:** Stage 5 "Memory rules: Merging conflicting memories, expiry" — সরাসরি; সপ্তাহ ১৭-এর eval-এ "memory accuracy" (conflict-এ সঠিক সিদ্ধান্ত); সপ্তাহ ১৮-এর "memory poisoning" (inj-করা fact পুরোনো সঠিক fact replace করে দেয়? — source/confidence জরুরি); সপ্তাহ ১৯-এর cleanup cost।

**যাচাই:** "বাংলায় চাই" → fact; "ইংরেজিতে চাই" → conflict → নতুন (stated) জেতে; "আমি ইংরেজিতে চাই" (inferred, পুরোনো stated-এর বিরোধী) → পুরোনো থাকে; দুটোই inferred → ConflictError → user জিজ্ঞাসা। TTL ৫ সেকেন্ড — পরে `None`। Cleanup job — expired facts বাদ।

**সোর্স:** [ID Stage 5 — "Memory rules: Merging conflicting memories, expiry"] + [W8 Redis/TTL পুনঃপ্রয়োগ] + [ID Stage 18 — memory poisoning (precursor, W18)]

---

### ৪.৩ User Deletion Requests (Privacy Law — "Forget")

**কী শিখবেন:** **"Forget this"** = user-এর ডান — সব জায়গা থেকে memory মুছে দিতে হবে। **কঠিন (এবং যেখানে সবাই ভুল করে):**
- **কোথায় কোথায় memory থাকে (সব জায়গায় মুছতে হবে):**
  1. **KV store** (Redis/Postgres) — exact facts
  2. **Vector store** (ChromaDB/etc.) — semantic/episodic embeddings
  3. **Graph store** (Neo4j) — nodes/edges
  4. **Scratchpad/notes files** (W12/W13 scratchpad)
  5. **Session history / conversation logs** (W6 structured log — কতটা রাখা হয়?)
  6. **Backups / exports / analytics** (production-এ important)
  7. **LLM provider-side cache/prompt logs** (controlled আপনার হাতে নয় — provider-এর policy)
  8. **Memory tool-র internal store** (Mem0/Zep) — tool API দিয়ে delete

**বাস্তবায়ন:**
```python
def forget_everything(user_id: str) -> dict:
    # ১. KV — সব fact
    for k in r.scan_iter(f"fact:{user_id}:*"):
        r.delete(k)
    # ২. Vector store — metadata filter দিয়ে delete
    memory_store.delete(where={"user_id": user_id})     # W9/W10 delete(where) পুনঃপ্রয়োগ
    # ৩. Graph store — user node + edges
    with neo4j_session() as s:
        s.run("MATCH (u:User {id: $id}) DETACH DELETE u", id=user_id)
    # ৪. Scratchpad/notes file
    for p in Path("scratch").glob(f"{user_id}-*.json"):
        p.unlink()
    # ৫. Conversation logs (structured log filter)
    rewrite_logs_without_user(user_id)
    # ৬. Audit trail — deletion event (রেকর্ড রাখা দরকার, GDPR-র মতো — "deletion log" নয় memory)
    audit_log("memory_deleted", user_id=user_id, ts=now())
    return {"status": "deleted", "stores": ["kv", "vector", "graph", "files", "logs"]}
```
**কেন:**
- **Privacy law:** GDPR (Right to Erasure — W19-এ বিস্তারিত), India DPDP Act 2023 (W19), "deletion request" — قانونি বাধ্যতামূলক; মেনে না চললে জরিমানা।
- **Stage 5 exit checklist: *"'Forget' deletes the memory end to end"*** — সরাসরি এই গুচ্ছ; **"end-to-end" মানে সব store**।
- **Stage 10 Q49 "Deleting a user's data"** (W18-এ deeper) — একই ধারণা, আরও বিস্তৃত (DB + logs + backups)।
- **সপ্তাহ ১৩-এর demo "obey 'forget this'"** — semantic/episodic/procedural/KV/vector/graph সব।

**সতর্কতা:**
- **Audit trail vs memory:** delete-এর রেকর্ড রাখা দরকার (compliance), কিন্তু সেই রেকর্ডে deleted data থাকবে না।
- **Cascade deletion:** episodics (user-এর) + semantic (user-এর) + graph (user-এর node/edges) — সব।
- **"Soft delete" নয়:** "is_deleted" ফ্ল্যাগ — قانونি "erasure" নয়; **আসল মুছে ফেলা**।
- **Third-party/LLM logs:** আপনার নিয়ন্ত্রণের বাইরে — provider-কে জানানো (enterprise-এ DPA)।

**যাচাই:** সব store-এ user-এর ৫টা fact/episode/graph node → `forget_everything` → KV `None`, vector query খালি, graph node নেই, scratch file নেই; audit log-এ deletion আছে (data নেই)। **Cross-check:** কোনো store-এ থেকে গেছে কি না — "forgot user" test (সব store query)।

**সোর্স:** [ID Stage 5 — "Memory rules: User deletion requests (privacy law)"] + [ID Stage 5 exit checklist] + [ID Stage 13 — DPDP/GDPR (precursor, W19)] + [ID Stage 10 Q49 "Deleting a user's data" (precursor, W18)]

---

## গুচ্ছ ৫ — State and Checkpoints

### ৫.১ Typed State Objects (Pydantic / TypedDict)

**কী শিখবেন:** W12-এর scratchpad unstructured ছিল; W13-এ **typed state** — Pydantic model (W4 পুনঃপ্রয়োগ) যেখানে পুরো agent-এর state:
```python
from pydantic import BaseModel, Field
from typing import Any

class AgentState(BaseModel):
    task_id: str
    user_id: str
    goal: str
    messages: list[dict] = Field(default_factory=list)          # short-term history
    scratchpad: dict[str, Any] = Field(default_factory=dict)    # working memory
    retrieved: list[dict] = Field(default_factory=list)         # RAG context (W9/W10)
    tool_results: dict[str, Any] = Field(default_factory=dict)  # W6 থেকে
    plan: list[dict] = Field(default_factory=list)              # W11/W12 থেকে
    step: int = 0
    max_steps: int = 15
    cost_so_far: float = 0.0
    next_action: str | None = None
    done: bool = False
```
**কেন typed (dict/JSON নয় সরাসরি):**
- **Validation:** ভুল type/field → error (W4 পুনঃপ্রয়োগ)।
- **Schema:** serialize → checkpoint (গুচ্ছ ৫.২) — restore-এ valid।
- **Migration:** নতুন field (default value) — পুরোনো checkpoint-এ কাজ করে।
- **W14-এর LangGraph `TypedDict state`** — এই same ধারণা, graph node-এ passed; W13-এর typed state অভ্যাস থাকলে W14 সহজ।

**সতর্কতা:**
- **Mutable default** (`default_factory=list`) — W2-এর class attribute bug পুনঃরোধ।
- **বড় state:** retrieved chunks (হাজার token) state-এ — checkpoint ফাইলে বড়; reference/path রাখুন (W12 notes-to-files পুনঃপ্রয়োগ)।
- **Secret/PII:** state-এ password/key কখনো নয় (W1/W18)।

**কেন:** Stage 5 "State and checkpoints: Typed state objects" — সরাসরি; সপ্তাহ ১৪-এর LangGraph state (TypedDict) — direct precursor; সপ্তাহ ১৫-এর durable execution (state persists across crashes); সপ্তাহ ১৭-এর eval-এ "trajectory" (state-র ধাপগুলো); সপ্তাহ ১৬-এর enterprise platform — agent state schema।

**যাচাই:** `AgentState` বানিয়ে state.model_dump_json() → reload → `model_validate_json` — মিলে? ভুল field (`max_steps: "many"`) → ValidationError? নতুন field যোগ (default) → পুরোনো checkpoint restore হয়?

**সোর্স:** [ID Stage 5 — "State and checkpoints: Typed state objects"] + [W4 Pydantic পুনঃপ্রয়োগ] + [W14 LangGraph state (precursor, W14)]

---

### ৫.২ Saving Checkpoints and Resuming

**কী শিখবেন:** **Checkpoint** = agent-এর state-এর snapshot — crash/restart-এর পরেই resume। **কীভাবে:**
```python
from pathlib import Path
import json

class Checkpointer:
    def __init__(self, path: Path = Path("checkpoints")):
        self.path = path
        self.path.mkdir(exist_ok=True)

    def save(self, state: AgentState) -> str:
        key = f"{state.task_id}:step-{state.step}"
        fp = self.path / f"{key}.json"
        tmp = fp.with_suffix(".tmp")
        tmp.write_text(state.model_dump_json(indent=2))     # W2 atomic write পুনঃপ্রয়োগ
        tmp.replace(fp)
        # latest pointer
        (self.path / f"{state.task_id}.latest").write_text(key)
        return key

    def load_latest(self, task_id: str) -> AgentState | None:
        latest = self.path / f"{task_id}.latest"
        if not latest.exists():
            return None
        fp = self.path / f"{latest.read_text().strip()}.json"
        return AgentState.model_validate_json(fp.read_text())
```
**agent loop-এ:**
```python
def run_agent_resumable(task_id: str, goal: str, user_id: str):
    state = checkpointer.load_latest(task_id)
    if state is None:
        state = AgentState(task_id=task_id, user_id=user_id, goal=goal)
        state.messages.append({"role": "user", "content": goal})
    while not state.done and state.step < state.max_steps:
        state.step += 1
        # think → act (W6)
        decision = call_llm([...])            # tool choose
        if decision["action"] == "done":
            state.done = True
            state.messages.append({"role": "assistant", "content": decision["answer"]})
            break
        result = execute_tool(decision["tool"], decision["args"])
        state.tool_results[f"step_{state.step}"] = result
        state.messages.append({"role": "tool", ...})
        state.scratchpad["last_action"] = decision["tool"]
        # checkpoint প্রতি step-এ (বা প্রতি ৩ step-এ)
        checkpointer.save(state)
    checkpointer.save(state)
    return state
```
**গুরুত্বপূর্ণ:**
- **Checkpoint frequency:** প্রতি step-এ (safe, ধীর/বেশি disk) বনাম প্রতি N step-এ (দ্রুত, crash-এ N step হারায়) — trade-off।
- **Atomic write** (W2 পুনঃপ্রয়োগ) — crash mid-write → corrupt checkpoint প্রতিরোধ।
- **Idempotent resume:** checkpoint-এ `step` + `done_steps` — replay-এ একই step দুইবার নয় (W15-এর durable execution precursor)।
- **Resume logic:** checkpoint-এ `tool_results` + `messages` — মডেল আগের ধাপ "মনে করে" (state থেকে)।

**কেন:** Stage 5 "State and checkpoints: Saving checkpoints and resuming" — সরাসরি; **Stage 5 exit checklist: *"A crashed task resumes from its checkpoint"*** — এই গুচ্ছের exit; সপ্তাহ ১৪-এর LangGraph checkpointer (persistence, thread_id, resume — ID Stage 6 "Checkpointers (persistence)") — direct; সপ্তাহ ১৫-এর durable execution (Temporal/LangGraph persistence); সপ্তাহ ১৭-এর eval "resume" (eval-এ crash-recovery test)।

**যাচাই:** ৫-ধাপের task — step ৩-এ crash (exception throw) → reload → step ৪ থেকে চালু — task সম্পূর্ণ? duplicate step হয়নি? checkpoint ফাইল বৈধ JSON/Pydantic? Atomic write — মাঝপথে kill করলে corrupt হয়নি?

**সোর্স:** [ID Stage 5 — "State and checkpoints: Saving checkpoints and resuming"] + [ID Stage 5 exit checklist] + [ID Stage 6 — "Checkpointers (persistence)" (precursor, W14)]

---

### ৫.৩ Durable Execution (light preview — W15-এর জন্য)

**কী শিখবেন:** **Durable execution** = state checkpoints + retries + idempotency + **long-running job**-এ crash-এর পরেও কাজ চালিয়ে যাওয়া — "Temporal/Step Functions"-style। W13-এর checkpoint — এর **হালকা সংস্করণ**:
- **Step-level checkpoint:** প্রতিটা step-এর পরে persist (উপরে ৫.২)।
- **Idempotent steps:** একই step পুনরায় চালালেও ফল একই — W6-এর read/write separation পুনঃপ্রয়োগ।
- **Retryable vs fatal errors:** network/429 — retry (W3); business error — fail (escalate — W12)।
- **Replay:** checkpoint থেকে step পুনরায় চালানো — side effects (write tool) পুনরায় হবে না (idempotency)।

**এই সপ্তাহে:** concept + W13-এর checkpoint-এর সাথে মিলিয়ে ছোট demo (crash → resume, side effect একবার)। **গভীর W15-এ** — Temporal, LangGraph persistence, Step Functions, retries + idempotent steps (ID Stage 8 "Durable execution")।

**কেন:** Stage 5 exit checklist *"crashed task resumes"* — W13-এর checkpoint demo; সপ্তাহ ১৫-এর "Durable execution" (Temporal/LangGraph persistence, Step Functions, retries/idempotent steps); সপ্তাহ ১৭-এর "Slow and flaky, simplified" (ID Stage 10 Q47); সপ্তাহ ১৪-এর "checkpointer" (LangGraph)। **W13-এ checkpoint-এর অভ্যাস থাকলে W15-এর durable execution "জাদু" মনে হবে না।**

**যাচাই:** mock crash (step ৩-এ exception) → resume → side effect (write tool) একবারই হয়েছে? checkpoint log-এ step-by-step আছে? "replay" — আগের step-গুলো পুনরায় চালালেও ফল একই (idempotent)।

**সোর্স:** [ID Stage 5 — "State and checkpoints"] + [ID Stage 8 — "Durable execution" (precursor, W15)] + [ID Stage 10 Q47 (precursor, W15)]

---

## সপ্তাহ ১৩-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **Personal Assistant with Memory** — Stage 5-এর build: *"A personal assistant that remembers your preferences across sessions and obeys 'forget this'."* — Short-term (trim/summarize/scratchpad), long-term (semantic/episodic/procedural, KV+vector+graph), memory rules (worth/conflict/expiry), **"forget" end-to-end**, এবং **state + checkpoint resume (crash → resume)**।

**কাঠামো:**
```
agent-learning-journey/week13-memory-assistant/
├── memory/
│   ├── __init__.py
│   ├── semantic.py             # SemanticFact (Pydantic), KV+vector-backed
│   ├── episodic.py             # Episode (Pydantic), vector store
│   ├── procedural.py           # KV: user_id → procedures
│   ├── graph.py                # Neo4j: User/Preference/Relationship
│   ├── store.py                # unified Memory facade (add/recall/forget)
│   ├── rules.py                # is_worth_remembering, merge_fact (conflict), TTL/expiry
│   ├── forget.py               # forget_everything(user_id) — all stores
│   └── tools/                  # Mem0/LangGraph store (concept demo, optional)
├── context/
│   ├── trim.py                 # W3/W12 পুনঃপ্রয়োগ
│   ├── summarize.py            # summarize + KeyFacts (W12 পুনঃপ্রয়োগ)
│   └── scratchpad.py           # Pydantic Scratchpad, save/load (W12 পুনঃপ্রয়োগ)
├── state/
│   ├── agent_state.py          # AgentState (Pydantic)
│   ├── checkpointer.py         # save/load_latest (atomic write — W2 পুনঃপ্রয়োগ)
│   └── resume.py               # run_agent_resumable — crash → resume
├── agent/
│   ├── loop.py                 # W6 loop (memory + checkpoint hooked)
│   └── prompts.py              # system prompt-এ memory inject
├── tools/                      # memory tools for the assistant (remember/recall/forget)
│   ├── remember.py             # add_fact (LLM extract → is_worth → store)
│   ├── recall.py               # query memory (semantic/vector + KV + episodic)
│   └── forget.py               # user invocation → forget_everything
├── demos/
│   ├── session1.py             # সেশন ১: "আমি বাংলায় চাই", "আমার টাইমজোন Asia/Dhaka" → memory
│   ├── session2.py             # নতুন process: recall preference (semantic + procedural)
│   ├── forget_demo.py          # "forget my language" → all stores clean
│   ├── crash_resume.py         # step ৩-এ crash → resume → complete
│   └── conflict_demo.py        # "বাংলা চাই" → "ইংরেজি চাই" → latest wins
├── tests/
│   ├── conftest.py             # tmp KV/vector/checkpoint fixtures; fake LLM
│   ├── test_semantic.py        # add/recall/isolation
│   ├── test_episodic.py        # record/recall top-k
│   ├── test_procedural.py      # save/load/delete; per-user isolation
│   ├── test_rules.py           # worth/conflict/TTL
│   ├── test_forget.py          # all stores cleaned; audit trail no data
│   ├── test_trim_summarize.py  # W3/W12 পুনঃপ্রয়োগ
│   ├── test_scratchpad.py      # atomic save/load; path safety
│   ├── test_state.py           # AgentState Pydantic; migration
│   ├── test_checkpoint.py      # save/load_latest; atomic; corrupt prevention
│   └── test_resume.py          # crash → resume; idempotent side effect
├── metrics.md                  # cost/latency; memory sizes; recall stats
├── bugs.md
├── demo.md
├── README.md                   # memory architecture diagram (Mermaid)
├── requirements.txt
├── .env.example
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **InterviewDuniya Stage 5 exit checklist — সব টিক:**
   - *"Agent recalls a preference from a previous session"* ✓ (`demos/session1.py` → `session2.py`; semantic + procedural)
   - *"Summarisation keeps a long chat within a token budget"* ✓ (`context/summarize.py` + test)
   - *"'Forget' deletes the memory end to end"* ✓ (`forget_demo.py` + `test_forget.py` — KV + vector + graph + files + logs)
   - *"A crashed task resumes from its checkpoint"* ✓ (`crash_resume.py` + `test_resume.py` — atomic checkpoint)
2. **Stage 5 build সরাসরি:** *"A personal assistant that remembers your preferences across sessions and obeys 'forget this'"* — হুবহু এই প্রজেক্টের description।
3. **W14-এর LangGraph-এর ভিত্তি:** typed state (Pydantic → TypedDict), checkpoint save/resume → LangGraph checkpointer; memory store → LangGraph store।
4. **W15-এর durable execution + HITL-এর precursor:** checkpoint/resume + idempotency + escalation।
5. **W18/W19-এর privacy precursor:** forget-everything + audit trail — "Deleting a user's data" (ID Stage 10 Q49) + DPDP/GDPR।
6. **Demo:** session 1 (শেখা) → session 2 (মনে আছে) → forget (সব জায়গায় মুছে গেছে) → crash → resume — ৪ মিনিট।

**বোনাস (ঐচ্ছিক):**
- **Mem0 یا LangGraph store demo** — একই ৫ fact দিয়ে, নিজের implementation-এর সাথে তুলনা
- **Neo4j memory graph demo** — "u1-এর বোনের পছন্দের খাবার" — multi-hop (W10 পুনঃপ্রয়োগ)
- **`memory/cleanup.py`** — background worker (RQ — W8 পুনঃপ্রয়োগ) TTL-expired facts periodic clear
- **`demos/README.md`** — ৩-মিনিটের demo script

---

## ৫টা রিচুয়াল — সপ্তাহ ১৩-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week13-memory-assistant/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 13: Memory assistant — short-term (trim/summarize/scratchpad), long-term (semantic/episodic/procedural; KV+vector+graph), memory rules (worth/conflict/TTL), forget end-to-end, typed state + checkpoint/resume"।
- `week01`–`week12` অক্ষত।
- README-এ **Mermaid diagram**: `user → assistant → short-term (trim/summarize/scratchpad) / long-term (KV: facts, vector: semantic/episodic, graph: relationships); state → checkpoint (atomic) → resume`।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই memory-র বাস্তব ফাঁদ):**
1. **"Forget" শুধু KV-তে, vector/graph-এ নয়:** `forget_everything` থেকে vector-store delete ও Neo4j `DETACH DELETE` বাদ দিন — দেখুন `forget my language` → `recall`-এ fact এখনো আসে (vector store)। `test_forget` fail করবে।
2. **Checkpoint atomic write বাদ:** `tmp.replace(fp)` সরিয়ে সরাসরি `fp.write_text(...)` — step-এর mid-এ crash (ইচ্ছাকৃত exception) → checkpoint ফাইল আধা-লেখা (JSONDecodeError) → resume fail। atomic-এ ফেরত — resume কাজ করে।

`bugs.md`:
```
## Bug 21 — [তারিখ]
কী ভেঙেছিল: forget_everything শুধু KV + files মুছছিল; vector store + Neo4j অক্ষত
কীভাবে ধরলাম: test_forget — forget-এর পরও semantic recall-এ fact ফিরে আসল
কীভাবে ঠিক করলাম: memory_store.delete(where={"user_id": user_id}) + Neo4j DETACH DELETE
শিক্ষা: memory একাধিক store-এ — "forget" = সব store (KV + vector + graph + files + logs)

## Bug 22 — [তারিখ]
কী ভেঙেছিল: checkpoint save atomic নয় (tmp + replace বাদ)
কীভাবে ধরলাম: crash_resume demo — crash mid-write → checkpoint ফাইল অসম্পূর্ণ → JSONDecodeError → resume fail
কীভাবে ঠিক করলাম: tmp-এ লেখা → tmp.replace(fp) (W2 atomic write পুনঃপ্রয়োগ)
শিক্ষা: crash-recovery-এর জন্য checkpoint atomic লেখা অপরিহার্য; W2-এর শিক্ষা পুনরাবৃত্তি
```

**বাইসাপ্তাহিক:** একটা open-source memory রিপোতে (Mem0, Letta/MemGPT, Zep, LangGraph store) issue/PR পড়ুন — "forget/delete" বা "conflict" সংক্রান্ত হলে ভালো। W14-এর LangGraph checkpointer/store-এর প্রস্তুতি।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**official চলছে**)
- **Memory growth:** ১০০টা fact সেভ → semantic recall latency (top-k); ১০০০টা fact → latency bang? (HNSW — W10-এর ধারণা) — `metrics.md`।
- **Forget:** ১০০ fact/episode/graph node → `forget_everything` latency; সব store-এ verify।
- **Checkpoint:** ১০০ step checkpoint → disk size, save/load latency; resume time।
- **Resume:** ১০ crash → resume → ১০টা complete; idempotent side effect (write tool) একবার — log-এ।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**দ্বাদশ cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "Memory correctness (semantic/episodic/procedural; KV+vector+graph — সঠিক store-এ?), rules (worth/conflict/TTL — source/confidence যুক্তি?), forget completeness (৫ store + audit trail; data-free audit), checkpoint atomic + resume idempotent, state schema (Pydantic; migration), privacy (PII/secrets memory-তে নেই?) — এই ৬-এ `memory/`, `state/`, `agent/`, `demos/` review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (memory/forget/checkpoint নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + **২-মিনিটের demo video (বাধ্যতামূলক এই সপ্তাহ থেকে)**
`demo.md` (৩–৫ লাইন):
```
# Week 13 — Memory Assistant (Stage 5 complete)
কী করে: short-term (trim/summarize/scratchpad), long-term (semantic/episodic/procedural; KV+vector+graph), memory rules (worth/conflict/TTL), forget end-to-end (সব store), typed state + checkpoint/resume (crash → resume, idempotent)
কীভাবে চালাবে: python -m demos.session1 ; python -m demos.session2 ; python -m demos.forget_demo ; python -m demos.crash_resume
কী ভাঙা: Mem0/LangGraph store শুধু concept demo (W14-এ LangGraph store-এ full migrate); Neo4j small graph (১০ নোড); summarization lossy (key-facts structured state-এ — partial)
পরের ধাপ: Week 14 — LangGraph (state/graph/node/edge, checkpointer, interrupts); LangGraph store (long-term); MCP + A2A + AG-UI
```
**২ মিনিটের demo video (লুম/OBS):** ৪ ধাপ — session1 (শেখা) → session2 (মনে আছে) → forget (সব store খালি) → crash → resume।

---

## সপ্তাহ ১৩-এর exit gate

সপ্তাহ ১৪-এ (LangGraph + MCP/A2A) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. Short-term vs long-term memory — পার্থক্য? কোনটা কোন scope (এক session/সেশন-পার)?
2. Trim আর summarize — প্রতিটার সীমা? কেন summary-র পাশে structured key-facts লাগে?
3. Scratchpad কী? In-context vs out-of-context (file) — কখন কোনটা?
4. Semantic/episodic/procedural memory — প্রতিটার উদাহরণ দিন।
5. Vector vs KV vs graph store — প্রতিটা কখন (৩টা উদাহরণ)?
6. "What is worth remembering" — ৩টা রাখার, ৩টা না রাখার উদাহরণ; "৭ দিন পরেও কাজে লাগবে?" — এই নিয়মের যুক্তি?
7. Conflict: "বাংলা চাই" → "ইংরেজিতে চাই" — কে জেতে? দুটোই inferred হলে?
8. Expiry — TTL + cleanup job (W8 RQ পুনঃপ্রয়োগ) — কীভাবে?
9. "Forget" — কোথায় কোথায় মুছতে হবে (৫টা store)? Audit trail-এ কী থাকবে, কী থাকবে না?
10. Typed state (Pydantic) — dict-এর চেয়ে ৩টা লাভ?
11. Checkpoint atomic write কেন? না করলে crash-এ কী হয়?
12. Resume — idempotent side effect (write tool) কীভাবে নিশ্চিত করবেন?
13. Durable execution — W13-এর checkpoint আর W15-এর Temporal-এর পার্থক্য কী হবে?

**১৩-এর মধ্যে ৯টা পারলে** সপ্তাহ ১৪-এ যান। কম হলে — বিশেষত **প্রশ্ন ১, ৫, ৯, ১০, ১২** — আবার দেখে নিন, কারণ সপ্তাহ ১৪-এর LangGraph state/checkpointer (১০, ১২), LangGraph store (৫ — vector/KV), forget/delete (৯ — LangGraph store + W18), episodic/semantic (১) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Conversation history & trimming | ID Stage 5 "Short-term memory" | 120D Day 4 (recap), W3 পুনঃপ্রয়োগ |
| Summarisation (+ key-facts lossless) | ID Stage 5 "Short-term memory" | W12 summarize পুনঃপ্রয়োগ |
| Scratchpads (in-context / file) | ID Stage 5 "Short-term memory" | W12 notes-to-files পুনঃপ্রয়োগ, W11 shared state |
| Semantic memory (facts about user) | ID Stage 5 "Long-term memory" | ID Stage 5 exit checklist |
| Episodic memory (past tasks) | ID Stage 5 "Long-term memory" | W9/W10 vector store পুনঃপ্রয়োগ |
| Procedural memory (learned instructions) | ID Stage 5 "Long-term memory" | ID Stage 18 memory poisoning (precursor) |
| Vector store for memory | ID Stage 5 "Storing memory" | W9/W10 পুনঃপ্রয়োগ |
| Key-value store (facts, procedural) | ID Stage 5 "Storing memory" | W8 Redis পুনঃপ্রয়োগ |
| Graph store (relationships) | ID Stage 5 "Storing memory" | W10 GraphRAG পুনঃপ্রয়োগ |
| Memory tools (Mem0, Letta, Zep, LangGraph store) | ID Stage 5 "Storing memory" | ID Stage 14 LangGraph store (deep, W14) |
| What is worth remembering | ID Stage 5 "Memory rules" | ID Stage 12 memory poisoning (precursor, W18) |
| Merging conflicts, expiry | ID Stage 5 "Memory rules" | W8 TTL পুনঃপ্রয়োগ |
| User deletion / "forget" | ID Stage 5 "Memory rules" + exit checklist | ID Stage 13 DPDP/GDPR (precursor, W19), ID Stage 10 Q49 (precursor, W18) |
| Typed state objects (Pydantic) | ID Stage 5 "State and checkpoints" | W4 Pydantic পুনঃপ্রয়োগ, W14 LangGraph state (precursor) |
| Saving checkpoints & resuming | ID Stage 5 "State and checkpoints" + exit checklist | W2 atomic write পুনঃপ্রয়োগ, ID Stage 6 "Checkpointers" (precursor, W14) |
| Durable execution (light) | ID Stage 5 "State and checkpoints" | ID Stage 8 "Durable execution" (precursor, W15), ID Stage 10 Q47 (precursor, W15) |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **Long-term memory-র তিন শ্রেণি + সঠিক store** — semantic/episodic/procedural; KV (exact facts) + vector (semantic/episodic) + graph (relationships); "কোনটা কোথায়" — এক লাইনে justify করা; (২) **"Forget" end-to-end** — KV + vector + graph + scratch files + logs (audit trail data-free) — সব store-এ মুছে দিয়ে demo/test-এ প্রমাণ; (৩) **Typed state + checkpoint/resume** — Pydantic `AgentState`, atomic save (W2 পুনঃপ্রয়োগ), crash → resume, idempotent side effect — Stage 5 exit checklistের শেষ দুটো টিক। বাকি সব (Mem0/LangGraph store full integration, Neo4j memory graph scale, recursive summary, cleanup worker) সপ্তাহ ১৪–১৫-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ১৪-এর LangGraph checkpointer/store, সপ্তাহ ১৫-এর durable execution + HITL, সপ্তাহ ১৭-এর eval "multi-session/resume", সপ্তাহ ১৮-এর "deleting a user's data"-এর ভিত্তি। আর **exit gate-এর ১, ৫, ৯, ১০, ১২ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ১৪-এ যাবেন না।
