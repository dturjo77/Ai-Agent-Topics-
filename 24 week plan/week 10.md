# সপ্তাহ ১০ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ৯-এর basic RAG-কে **advanced retrieval**-এ নেওয়া — hybrid search (BM25+dense), cross-encoder reranking, query rewriting — তারপর **access control retrieval-এ** ও **freshness/incremental indexing**, **GraphRAG** (multi-hop), আর **RAG measurement** (50-question test set, recall@k, MRR, faithfulness/Ragas) — অর্থাৎ InterviewDuniya Stage 3-এর বাকি exit checklist সম্পূর্ণ করা, এবং সপ্তাহ ১১-এর Project Slot 2-এর জন্য প্রস্তুত হওয়া।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 3]** = InterviewDuniya "RAG: giving LLMs your knowledge" (Better retrieval, Grounded answers, Access control and freshness, Knowledge graphs and GraphRAG, Measuring RAG), **[120D Day 18/19]** = Day 18 (RAG Pipeline), Day 19 (Retrieval Evaluation), **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস (HyDE, RRF, Ragas, Neo4j-Cypher)।

> **সপ্তাহ ৯-এর সাথে সংযোগ:** সপ্তাহ ৯-এ ChromaDB collection, `query_embeddings`, metadata filter, grounded prompt, citation, threshold "I don't know" — basic pipeline আছে। এই সপ্তাহে সেই একই pipeline-এ **hybrid search** (BM25 যোগ), **rerank** (cross-encoder), **query rewriting** (multi-query, HyDE) যোগ হবে; retrieval-এ **per-user access control** আর **freshness/incremental indexing** পাকা হবে; **GraphRAG** দিয়ে multi-hop প্রশ্নের demo; শেষে **50-question test set + eval** (recall@5, MRR, faithfulness) দিয়ে before/after প্রমাণ। সপ্তাহ ১১-এ এই সব একসাথে Project Slot 2-এ assemble হবে।

> **সতর্কতা — সবচেয়ে ভারী সপ্তাহ:** এই সপ্তাহে Stage 3-এর বাকি সব টপিক + eval framework — সব একসাথে। সব করতে না পারলে priority: (১) hybrid search + rerank, (২) access control + freshness, (৩) 50-question eval (recall@5 + faithfulness)। **GraphRAG** ছোট demo — পুরো পাইপলাইন নয়। সপ্তাহ ১১-এ ফাঁক পূরণ করা যাবে, কিন্তু Stage 3 exit checklist-এর ৬টা টিক — এই সপ্তাহেই হওয়া উচিত।

---

## গুচ্ছ ১ — Hybrid Search (BM25 + Dense + RRF)

### ১.১ BM25 — Keyword Search (কেন দরকার)

**কী শিখবেন:** **BM25** (Best Matching 25) = classical information retrieval score — query-র শব্দগুলো document-এ কতটা ভালো মেলে তার মাপ, **term frequency (TF) × inverse document frequency (IDF) × length normalization**-ভিত্তিক। মূল ধারণা:
- **TF:** শব্দ যত বার, score তত বেশি (saturation সহ — ১০০ বার ≠ ১০০×)।
- **IDF:** যত দুর্লভ শব্দ, তত বেশি গুরুত্বপূর্ণ ("the" কম, "ISO-27001" বেশি)।
- **length normalization:** ছোট ডকুমেন্টে ম্যাচ বেশি ওজন পায়।

**কেন BM25 দরকার (dense embedding-এর দুর্বলতা):**
- **Exact term match:** "ISO-27001", "invoice#12345", নির্দিষ্ট নাম/সংখ্যা/কোড — embedding প্রায়ই মিস করে (semantic closeness ধরে, exact string নয়)।
- **Rare/unseen terms:** embedding মডেলের প্রশিক্ষণে নেই এমন শব্দ/সংক্ষেপ — dense vector অর্থহীন।
- **Out-of-domain jargon:** কোম্পানির নিজস্ব পরিভাষা (acronyms)।

**উদাহরণ:** প্রশ্ন "ISO-27001 কী?" — dense retrieval "তথ্য নিরাপত্তা নীতি" আনতে পারে, কিন্তু "ISO-27001" শব্দটাই যেখানে আছে সেটা BM25 নিখুঁত আনে।

**টুল:** `rank_bm25` (Python library — ছোট/মাঝারি ডেটায় যথেষ্ট), বা OpenSearch/Elasticsearch (built-in BM25), বা PostgreSQL `tsvector`+`ts_rank` (full-text search)।

```python
from rank_bm25 import BM25Okapi

corpus = [chunk["text"].split() for chunk in chunks]   # tokenized (ভাষা-ভিত্তিক tokenizer ভালো)
bm25 = BM25Okapi(corpus)

def bm25_search(query: str, top_k: int = 10) -> list[tuple[int, float]]:
    tokens = query.split()
    scores = bm25.get_scores(tokens)
    ranked = sorted(enumerate(scores), key=lambda x: x[1], reverse=True)[:top_k]
    return [(i, s) for i, s in ranked if s > 0]
```

**কেন:** সপ্তাহ ১০-এর hybrid search-এর অর্ধেক; সপ্তাহ ১১-এর eval-এ "recall@5 before/after hybrid"; সপ্তাহ ১৪-এর "BM25 in production" (ID Stage 3 Q13: "Designing the retrieval layer"); সপ্তাহ ১৭-এর retrieval failure analysis। **শুধু vector search = অর্ধেক retrieval** — Interview-এ এটা hallmark।

**যাচাই:** ৫টা "exact-term" প্রশ্ন ("ISO-27001 কী?", "invoice#12345-এর তারিখ?") — BM25 vs dense/Alone তুলনা করুন: কোনটা সঠিক chunk আনে? সাধারণ প্রশ্ন ("ছুটির নিয়ম") — কোনটা ভালো? — দুই দিক দেখুন।

**সোর্স:** [ID Stage 3 — "Better retrieval": Keyword search (BM25) and hybrid search] + [120D Day 18 — "RAG Pipeline"]

---

### ১.২ Dense Retrieval + BM25 → Hybrid (কীভাবে জোড়া)

**কী শিখবেন:** দুটো retrieval **সমান্তরালে** চালিয়ে ফল **মেশানো** — hybrid search। কৌশল:
- **Score fusion:** BM25 score আর cosine/distance — আলাদা scale (BM25 unbounded, cosine -1..1); নরমালাইজ করে যোগ (min-max/z-score) — একটার আধিপত্য এড়াতে।
- **Rank fusion (RRF — গুচ্ছ ১.৩):** score নয়, **র‍্যাঙ্ক** মেশানো — বেশি সহজ, বেশি ব্যবহৃত।

```python
def hybrid_search(query: str, top_k: int = 10) -> list[dict]:
    # দূটো রিট্রিভাল সমান্তরালে (asyncio.gather — W7 পুনঃপ্রয়োগ)
    bm25_results = bm25_search(query, top_k=top_k * 2)        # (idx, score)
    dense_results = chroma_query(embed_text(query), top_k=top_k * 2)  # ids + distances

    # Fuse — RRF (গুচ্ছ ১.৩) বা score normalization
    fused = rrf_fuse(bm25_results, dense_results, k=60)
    return fused[:top_k]
```

**গুরুত্বপূর্ণ:**
- **Over-fetch:** প্রতিটা থেকে `top_k × 2` আনে তারপর fuse — নইলে র‍্যাঙ্ক lost।
- **Tokenization:** বাংলা/মিশ্র ভাষায় `split()` ভুল — `re.findall` বা ভাষা-ভিত্তিক tokenizer; stemmer/lemmatizer বাংলায় কঠিন, skip-ও করা যায়।
- **Metadata consistency:** BM25-এর `idx` ↔ ChromaDB-র `id` ↔ metadata — একই mapping (ইনজেকশনে id scheme ঠিক থাকলে সহজ)।

**কেন:** সপ্তাহ ১০-এর মূল retrieval; সপ্তাহ ১১-এর eval-এ hybrid-এর লাভ প্রমাণ; সপ্তাহ ১৪-এর "Hybrid search + reranker" (Stage 3 exit checklist); সপ্তাহ ১৭-এর retrieval error analysis। Hybrid ছাড়া RAG "মোটামুটি" চলে — তবে exact-match/rare-term কেসে বারবার fail করে।

**যাচাই:** একই ২০টা প্রশ্ন — dense-only vs BM25-only vs hybrid-এর top-5 তুলনা করুন। কোন কেসে hybrid জেতে (exact/rare term + semantic দুই-ই)? — `metrics.md`-এ।

**সোর্স:** [ID Stage 3 — "Better retrieval": Keyword search (BM25) and hybrid search] + [120D Day 18]

---

### ১.৩ RRF (Reciprocal Rank Fusion)

**কী শিখবেন:** RRF = একাধিক র‍্যাঙ্কড লিস্ট মেশানোর সরল, নির্ভরযোগ্য সূত্র:
```
score(doc) = Σ over lists L: 1 / (k + rank_L(doc))
```
যেখানে `k` = constant (সাধারণত ৬০)। **কেন কাজ করে:** র‍্যাঙ্ক-ভিত্তিক — score scale-নিরপেক্ষ (BM25-এর unbounded আর cosine-এর -1..1 — তুলনার দরকার নেই); ওপরের র‍্যাঙ্কগুলো বেশি ওজন পায়; একাধিক list-এ যে doc আসে (উপরের র‍্যাঙ্কে), সে জেতে।

```python
def rrf_fuse(*ranked_lists, k: int = 60, top_k: int = 10):
    scores: dict[str, float] = {}
    for lst in ranked_lists:
        for rank, doc_id in enumerate(lst, start=1):
            scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank)
    ranked = sorted(scores.items(), key=lambda x: x[1], reverse=True)
    return [doc_id for doc_id, _ in ranked[:top_k]]
```
**সতর্কতা:** `k` (60) সাধারণত ডিফল্ট ভালো; কিছু ক্ষেত্রে টিউন করা যায় — কিন্তু সপ্তাহ ১০-এ ডিফল্টই যথেষ্ট। RRF **score interpretable নয়** — শুধু rank; threshold দরকার হলে আলাদা (score-normalize fusion বা rerank-এর score)।

**কেন:** সপ্তাহ ১০-এর hybrid-এর backbone; সপ্তাহ ১০-এর multi-query (গুচ্ছ ৩.২) — একই RRF দিয়ে ৩টা query-র ফল merge; সপ্তাহ ১১-এর eval-এ retrieval metric (recall@k rank-ভিত্তিক)। RRF না জানলে "কীভাবে ২টা ভিন্ন score-scale একসাথে" প্রশ্নের উত্তর থাকবে না।

**যাচাই:** ২টা ছোট list (BM25 top-5, dense top-5) RRF-এ fuse করে দেখুন — যেটা দুই list-এই আছে সেটা উপরে আসে কি না। `k=60` বদলে (`k=10`, `k=100`) rank বদলায় কি না দেখুন (সাধারণত সামান্য)।

**সোর্স:** [IND — RRF (Cormack et al., 2009)] + [ID Stage 3 — hybrid search]

---

## গুচ্ছ ২ — Reranking (Cross-Encoder)

### ২.১ Cross-Encoder vs Bi-Encoder — মৌলিক পার্থক্য

**কী শিখবেন:** দুই ধরনের relevance model:
- **Bi-encoder (embedding):** query আর document **আলাদা** encode → vector comparison (cosine/dot)। দ্রুত (vector pre-computed, index-এ) — first-stage retrieval-এর জন্য; কিন্তু query-document মিথস্ক্রিয়া **গভীরভাবে দেখে না** (আলাদা vector — token-level cross-attention নেই)।
- **Cross-encoder:** query আর document **একসাথে** encode → relevance score (0–1)। ধীর (প্রতি (query, doc) জোড়ার জন্য একবার inference) — তাই **দ্বিতীয় স্তরে** (rerank): প্রথমে bi-encoder/BM25-এ top-50 আনুন → cross-encoder দিয়ে top-5-এ ছোট করুন।

**কারণ:** Cross-encoder query-document মিথস্ক্রিয়া নিখুঁতভাবে দেখে — "annual leave" আর "annual leave entitlement" — relevance score আরও সঠিক; প্রথম-স্তরের bi-encoder মিস করা কেস ধরে। **কিন্তু** সব million ডকুমেন্টে cross-encoder চালানো অসম্ভব (ধীর/ব্যয়বহুল) — তাই **দুই-ধাপ**: recall (bi-encoder/BM25) → precision (cross-encoder)।

**কেন:** সপ্তাহ ১০-এর মূল; সপ্তাহ ১১-এর eval *"before and after reranking"* (Stage 3 exit checklist-এ সরাসরি); সপ্তাহ ১৭-এর retrieval quality metric। Cross-encoder ছাড়া RAG-এ "প্রাসঙ্গিক" আর "সবচেয়ে প্রাসঙ্গিক" আলাদা করা কঠিন।

**যাচাই:** এক লাইনে বলতে পারবেন — কেন bi-encoder দিয়ে সব ডকুমেন্টে cross-encoder চালানো হয় না? দুই-ধাপ retrieval-এর প্রতিটা ধাপে কী হয়?

**সোর্স:** [ID Stage 3 — "Better retrieval": Reranking with cross-encoders] + [120D Day 18]

---

### ২.২ Cross-Encoder বাস্তবায়ন (sentence-transformers / Cohere Rerank)

**কী শিখবেন:** দুই উপায়:
1. **Open-source cross-encoder** (`sentence-transformers`): যেমন `cross-encoder/ms-marco-MiniLM-L-6-v2` (ইংরেজি) — লোকাল চলে (GPU/CPU), দাম নেই; বাংলা-মিশ্রণে দুর্বল হতে পারে।
2. **API (Cohere Rerank)**: `cohere.Client().rerank(query=..., documents=[...], model="rerank-multilingual-v3.0")` — multilingual ভালো, pay-per-use, দ্রুত শুরু।

```python
from sentence_transformers import CrossEncoder
reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

def rerank(query: str, candidates: list[dict], top_k: int = 5) -> list[dict]:
    pairs = [(query, c["text"]) for c in candidates]
    scores = reranker.predict(pairs)                    # list[float]
    ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)
    return [{"...": c, "rerank_score": s} for c, s in ranked[:top_k]]
```
```python
# Cohere সংস্করণ
import cohere
co = cohere.Client(api_key=settings.COHERE_API_KEY)
resp = co.rerank(query=query, documents=[c["text"] for c in candidates],
                 model="rerank-multilingual-v3.0", top_n=5)
# resp.results[i].index → candidates-এ index, resp.results[i].relevance_score → 0..1
```
**পূর্ণ পাইপলাইন:**
```python
def retrieve(query: str, top_k: int = 5) -> list[dict]:
    # Stage 1 — hybrid (recall-oriented, top-30)
    candidates = hybrid_search(query, top_k=30)
    # Stage 2 — cross-encoder (precision, top-5)
    return rerank(query, candidates, top_k=top_k)
```

**গুরুত্বপূর্ণ:**
- **Over-fetch:** cross-encoder-এ যত বেশি candidate, তত ভালো (৩০–৫০ কমন); latency/cost বাড়ে।
- **Rerank-এর score** (0–1 relevance) — threshold-এর জন্য ভালো (distance-এর চেয়ে interpretable)।
- **Multi-stage:** Bi-encoder/BM25 (fast, recall) → cross-encoder (slow, precision) — সপ্তাহ ১১-এর eval-এ প্রতিটা ধাপের প্রভাব মাপবেন।

**কেন:** সপ্তাহ ১০-এর মূল; সপ্তাহ ১১-এর eval-এ "before/after reranking"; সপ্তাহ ১৭-এর "retrieval quality measurement"; সপ্তাহ ১৯-এর cost-এ "rerank expensive — cheap model?" সিদ্ধান্ত। Cross-encoder = RAG-এর সবচেয়ে বড় precision boost — etapa-তে না করলে retrieval "মোটামুটি"।

**যাচাই:** ২০টা প্রশ্নে — hybrid top-5 vs hybrid+rerank top-5 — কতগুলোতে সঠিক chunk top-1-এ? (recall@5 এবং top-1 precision তুলনা)। latency কত বাড়ল? `metrics.md`-এ টেবিল।

**সোর্স:** [ID Stage 3 — "Better retrieval": Reranking with cross-encoders] + [120D Day 18]

---

### ২.৩ কখন Rerank (ও কখন নয়)

**কী শিখবেন:** Rerank সবসময় লাগে না — সিদ্ধান্তের নিয়ম:
- **কখন দরকার:** retrieval quality-তে precision critical (compliance/legal/medical), top-5-এর ভেতরে সঠিক chunk নিশ্চিত করতে হবে, hybrid-এর rank অস্থির, latency budget আছে।
- **কখন নয়:** latency-sensitive UI (streaming chat — ৫০–২০০ms যোগ), ছোট ডেটাসেট (১০০ chunk-এ bi-encoder-ই যথেষ্ট), top-1-ই যথেষ্ট (rerank শুধু reorder করে), খরচের সীমা (cross-encoder GPU/API দাম)।
- **কৌশল:** `top_k` কম রাখুন (৫), cross-encoder-এ candidate ২০–৩০; Cohere/multilingual বনাম локальный MiniLM — ভাষা ও দাম তুলনা; late-rerank (শুধু top-k-এ) বনাম early-rerank।

**কেন:** সপ্তাহ ১৭-এর "latency levers" (ID Stage 14); সপ্তাহ ১৯-এর cost optimization; সপ্তাহ ১১-এর eval-এ "rerank worth it?" — সংখ্যা দিয়ে। "সব stack-এ দিই" নয় — **evidance-ভিত্তিক** সিদ্ধান্ত।

**যাচাই:** ২০ প্রশ্নে — hybrid-only vs hybrid+rerank: recall@5 (বাড়ল?), latency (কত বাড়ল?), cost? লাভ খরচের যোগ্য কি না — এক লাইনে। আপনার ডেটায় দেখুন (ডিফল্টে "হ্যাঁ" ধরে নেবেন না)।

**সোর্স:** [ID Stage 3 — "Better retrieval"] + [ID Stage 14 — "Cost and latency levers" (precursor, W19)]

---

## গুচ্ছ ৩ — Query Rewriting (multi-query, HyDE)

### ৩.১ Multi-Query (query rewriting)

**কী শিখবেন:** ব্যবহারকারীর প্রশ্ন প্রায়ই অস্পষ্ট/সংক্ষিপ্ত — "ছুটি কত দিন?" — retrieval-এ একে "বার্ষিক ছুটি কত দিন?" বা "annual leave entitlement days" বানিয়ে खोजना ভালো। **Multi-query:** LLM দিয়ে ৩–৫টা ভিন্ন রূপ (rewrite) বানান → প্রতিটার জন্য retrieval → ফল **RRF-এ fuse**।

```python
def expand_queries(question: str, n: int = 3) -> list[str]:
    prompt = (
        f"Generate {n} alternative phrasings of this question for document retrieval. "
        f"Output only the {n} queries, one per line, no numbering.\n\nQuestion: {question}"
    )
    raw = call_llm([{"role": "user", "content": prompt}], temperature=0.3)
    return [line.strip() for line in raw.splitlines() if line.strip()][:n]

def multi_query_retrieve(question: str, top_k: int = 5) -> list[dict]:
    queries = [question] + expand_queries(question)
    all_lists = []
    for q in queries:
        results = hybrid_search(q, top_k=20)
        all_lists.append([r["id"] for r in results])
    fused_ids = rrf_fuse(*all_lists, top_k=top_k * 2)
    candidates = [get_chunk_by_id(i) for i in fused_ids]
    return rerank(question, candidates, top_k=top_k)
```
**গুরুত্বপূর্ণ:**
- **Orig question-ও list-এ রাখুন** — rewrite ভুল হতে পারে; মূল প্রশ্ন সবসময়।
- **Temperature 0.3–0.5** — বৈচিত্র্য দরকার (0 দিলে একই রূপ ৩ বার)।
- **খরচ:** ৩ রূপ × retrieval + ১ LLM call (rewrite) + rerank — latency/cost বাড়ে; evidance দিয়ে justify।
- **Conversational rewrite:** "আর তার মেয়াদ কত?" — আগের turn-এর সাথে মিলিয়ে rewrite ("আগের প্রশ্নেannual leave-এর মেয়াদ কত?") — multi-turn RAG-এর জন্য দরকার (W3 history)। সপ্তাহ ১০-এ simple case — ইচ্ছা করলে এক turn history দেখে rewrite।

**কেন:** সপ্তাহ ১১-এর eval-এ "multi-query-র লাভ"; সপ্তাহ ১৪-এর "Agentic RAG vs traditional RAG" (ID Stage 3 Q14 A/B) — multi-query প্রথম ধাপ; সপ্তাহ ১৭-এর retrieval quality। Multi-query = recall বাড়ানোর সস্তা উপায় — এটা না জানলে "কেন এই প্রশ্নে retrieval fail" প্রশ্নের উত্তর অসম্পূর্ণ।

**যাচাই:** ১০টা অস্পষ্ট প্রশ্নে — single-query vs multi-query: recall@5 কত বদলাল? rewrite গুণমান (manual দেখুন — অর্থ ঠিক আছে?)। latency/cost কত বাড়ল? `metrics.md`-এ।

**সোর্স:** [ID Stage 3 — "Better retrieval": Query rewriting and multi-query] + [120D Day 18]

---

### ৩.২ HyDE (Hypothetical Document Embeddings)

**কী শিখবেন:** **HyDE** = প্রশ্নের **কাল্পনিক উত্তর** (hypothetical document) বানিয়ে তার embedding দিয়ে retrieval — প্রশ্নের embedding নয়। কেন: প্রশ্ন (সংক্ষিপ্ত, প্রশ্নবোধক) আর ডকুমেন্ট (বিবৃতি, পূর্ণ বাক্য) — ভিন্ন ভঙ্গি; দুটোর embedding فضاء-এ দূরত্ব বেশি। LLM-এর বানানো উত্তর (ভুল হলেও) ডকুমেন্ট-ভঙ্গিতে — তার embedding ডকুমেন্টের কাছাকাছি।

```python
def hyde_query(question: str) -> str:
    prompt = (
        "Write a short factual paragraph that would answer the question below "
        "as if it were an excerpt from a company policy document. "
        "It's okay if facts are guesses — just match the style.\n\n"
        f"Question: {question}"
    )
    return call_llm([{"role": "user", "content": prompt}], temperature=0.3)

def hyde_retrieve(question: str, top_k: int = 5) -> list[dict]:
    hypothetical_doc = hyde_query(question)
    return hybrid_search(hypothetical_doc, top_k=top_k)   # প্রশ্নের বদলে নকল-ডকুমেন্ট দিয়ে search
```
**সতর্কতা:**
- **খরচ:** প্রতি প্রশ্নে এক LLM call (hyde) + retrieval — latency/cost বাড়ে; সব প্রশ্নে নয়।
- **ভুল তথ্য:** নকল উত্তর ভুল হতে পারে — কিন্তু **retrieval-এর জন্য** (উত্তরের জন্য নয়); embedding-এর দিক ঠিক হলে সঠিক ডকুমেন্ট আসে।
- **কখন কাজে:** প্রশ্নসংক্ষিপ্ত/অস্পষ্ট, ডকুমেন্ট দীর্ঘ/আনুষ্ঠানিক; **কখন নয়:** প্রশ্ন ইতিমধ্যেই বিবৃতিমূলক, latency-critical।
- **বাংলা:** বাংলা ডকুমেন্ট + বাংলা প্রশ্ন — HyDE-র লাভ কম; মিশ্র ভাষা/ইংরেজি ডকুমেন্টে বেশি। নিজের ডেটায় পরীক্ষা করুন।

**কেন:** সপ্তাহ ১০-এর advanced retrieval; সপ্তাহ ১১-এর eval-এ "HyDE worth it?"; সপ্তাহ ১৪-এর Agentic RAG (query planning)। HyDE = query rewriting-এর alternate — সব ক্ষেত্রে নয়, নির্দিষ্ট কেসে।

**যাচাই:** ১০টা প্রশ্নে — direct embedding vs HyDE — recall@5 তুলনা; নকল উত্তরে facts ভুল হলেও retrieval ঠিক আসে কি না দেখুন। latency/cost কত বাড়ল?

**সোর্স:** [IND — HyDE (Gao et al., 2022)] + [ID Stage 3 — "Better retrieval": query rewriting]

---

### ৩.৩ Query Rewriting-এর নির্বাচন (কোনটা কখন)

**কী শিখবেন:** তিন কৌশলের তুলনা:
| কৌশল | কী করে | খরচ | কখন |
|---|---|---|---|
| **Multi-query** | ৩–৫ রূপ → RRF | LLM + N× retrieval | অস্পষ্ট/সংক্ষিপ্ত প্রশ্ন; recall বাড়াতে |
| **HyDE** | নকল ডকুমেন্ট → embed | LLM + retrieval | প্রশ্ন-ডকুমেন্ট ভঙ্গি-ফারাক; দীর্ঘ ডকুমেন্ট |
| **Conversational rewrite** | history থেকে self-contained প্রশ্ন | LLM | multi-turn চ্যাট ("আর তার...") |
| **কিছুই নয়** | মূল প্রশ্ন | 0 | প্রশ্ন ইতিমধ্যেই স্পষ্ট |

**নিয়ম:** "সবসময় multi-query" নয় — খরচ/লাভ evidance-ভিত্তিক; সপ্তাহ ১১-এর eval দিয়ে ঠিক করুন।

**কেন:** সপ্তাহ ১৭-এর latency/cost optimization; সপ্তাহ ১৯-এর "cost per successful task"; সপ্তাহ ১৪-এর "Agentic RAG" — query planning-এর সিদ্ধান্ত।

**যাচাই:** ১০ প্রশ্নে চারটা বিকল্প (none/multi-query/HyDE/conversational) চালিয়ে recall/cost তুলনা — `metrics.md`-এ। আপনার ডেটায় কোনটা সেরা?

**সোর্স:** [ID Stage 3 — "Better retrieval": Query rewriting and multi-query] + [IND — HyDE]

---

## গুচ্ছ ৪ — Access Control at Retrieval & Freshness

### ৪.১ Access Control at Retrieval Time (prompt-এ নয়)

**কী শিখবেন:** **মূল নিয়ম (ID Stage 3-এ সরাসরি):** *"Filter by user permissions at retrieval time, never in the prompt."* অর্থাৎ retrieval-এ **metadata filter** দিয়ে শুধু অনুমতিপ্রাপ্ত chunks আনুন — prompt-এ "শুধু এই ডকুমেন্ট থেকে উত্তর দাও" বলে নয় (মডেল prompt-এর নির্দেশ মানতে ভুল করতে পারে, আর অ-অনুমতির ডেটা prompt-এ ঢুকলে সেটা leak)।

**বাস্তবায়ন:**
```python
# প্রতিটা chunk-এ metadata: {"access_level": "hr_only" | "all_employees" | "team:<id>", ...}
# ingestion-এ ডকুমেন্টের owner/permission থেকে access_level বসান।

def user_filter(user: dict) -> dict:
    # user-এর role/team থেকে ChromaDB where filter
    allowed = ["all_employees"]
    if user["role"] == "hr":
        allowed.append("hr_only")
    if user.get("team"):
        allowed.append(f"team:{user['team']}")
    return {"access_level": {"$in": allowed}}

def secure_retrieve(query: str, user: dict, top_k: int = 5) -> list[dict]:
    q_vec = embed_text(query)
    res = collection.query(
        query_embeddings=[q_vec],
        n_results=top_k,
        where=user_filter(user),       # retrieval-time filter
    )
    # ...rerank, grounded prompt (W9) ...
```
**গুরুত্বপূর্ণ:**
- **Filter = query-এর অংশ** — না হলে top-k-এ শুধু অনুমতিহীন chunk আসবে, পরে "বাদ দেব" — ততক্ষণে retrieval потеря (recall কমে)। Filter আগে।
- **Row-level (per-document) vs role-level:** `access_level` + `owner`/`team` — ACL metadata-তে; ingestion-এ সঠিকভাবে বসানো (ভুল metadata = leak)।
- **Audit log:** কে কোন chunk পেল — log (সপ্তাহ ১৭-এর observability; সপ্তাহ ১৮-এর audit)।
- **Multi-tenant:** `tenant_id` metadata + filter — সব query-তে (সপ্তাহ ১৬-এর enterprise platform)।

**কেন:** InterviewDuniya Stage 3 exit checklist: *"Users only see documents they are allowed to see"* — সরাসরি এই গুচ্ছ। সপ্তাহ ১৪-এর MCP server resource access (OAuth/OAuth2 token-এ scopes); সপ্তাহ ১৮-এর least privilege; সপ্তাহ ১৬-এর enterprise multi-tenant। **এটা security boundary — prompt-এর নির্দেশ নয়, retrieval-এর filter।**

**যাচাই:** দুই user (HR আর employee) — একই প্রশ্নে "hr_only" ডকুমেন্ট — HR পায়, employee পায় না (retrieval-এ বাদ)। Metadata ছাড়া filter করলে কী হয় (সব chunks আসে) — দেখুন। Prompt-এ "শুধু把你的 ডকুমেন্ট দেখো" বলেও রক্ষা হয় না — এটা দেখান (একটা inj/leak test)।

**সোর্স:** [ID Stage 3 — "Access control and freshness": Filter by user permissions at retrieval time, never in the prompt] + [ID Stage 3 exit checklist]

---

### ৪.২ Incremental Indexing & Deleting Outdated Documents

**কী শিখবেন:** ডকুমেন্ট পরিবর্তনশীল — নতুন version, পুরোনো বাতিল, ডকুমেন্ট ডিলিট। **Incremental indexing:**
1. **ডকুমেন্ট fingerprint:** প্রতিটা ডকুমেন্টের content hash (`sha256(text)`) — ingestion-এ।
2. **Change detection:** নতুন ingestion চালালে — hash মিললে skip (unchanged); না মিললে পুরোনো chunks `delete(where={"doc_id": ...})` → নতুন chunks `add`/`upsert`।
3. **Deletion:** ডকুমেন্ট মুছে গেলে — `delete(where={"doc_id": ...})` (W9-এর CRUD পুনঃপ্রয়োগ)।
4. **Versioning:** `metadata: {"version": "2026-11-01", "updated_at": ...}` — freshness filter (`updated_at >= cutoff`) বা latest-only retrieval।

```python
def ingest_document(doc_id: str, text: str, metadata: dict):
    content_hash = hashlib.sha256(text.encode()).hexdigest()
    existing = collection.get(where={"doc_id": doc_id}, limit=1)
    if existing["metadatas"] and existing["metadatas"][0].get("content_hash") == content_hash:
        return {"status": "skipped", "reason": "unchanged"}
    # পুরোনো মুছুন
    collection.delete(where={"doc_id": doc_id})
    # নতুন chunks (W8 chunking পুনঃপ্রয়োগ)
    chunks = chunk_heading_aware(text)
    for i, ch in enumerate(chunks):
        add_chunk(collection, id=f"{doc_id}#v{metadata['version']}#c{i}",
                  text=ch, metadata={**metadata, "doc_id": doc_id,
                                     "content_hash": content_hash,
                                     "chunk_index": i})
    return {"status": "reingested", "chunks": len(chunks)}
```
**Freshness filter (retrieval-এ):** পুরোনো version বাদ — `where={"$and": [{"doc_id": ...}, {"updated_at": {"$gte": cutoff}}]}`; অথবা ingestion-এ পুরোনো version মুছে দেওয়া (সুপারিশ)।

**কেন:** সপ্তাহ ১০-এর freshness (ID Stage 3: *"Incremental indexing and deleting outdated documents"*); সপ্তাহ ১৭-এর "deleting outdated documents" (ID Stage 10); সপ্তাহ ১৮-এর "deleting a user's data" (ID Stage 10 Q49) — ডিলিট ছড়িয়ে পড়া (DB + vector DB + object storage); সপ্তাহ ১৬-এর enterprise platform-এ документ lifecycle। Incremental না থাকলে রি-ইনজেস্ট প্রতি বার সম্পূর্ণ (ধীর/দামি)।

**যাচাই:** একই ডকুমেন্ট দুইবার ingest — দ্বিতীয়বার `skipped` (hash মিলে)? text বদলে আবার — `reingested` (পুরোনো বাদ, নতুন আসে)? ডকুমেন্ট delete — `count()` কমল? পুরোনো version-এর chunk retrieval-এ আসে না?

**সোর্স:** [ID Stage 3 — "Access control and freshness": Incremental indexing and deleting outdated documents] + [ID Stage 10 — "Deleting a user's data" (precursor, W18)]

---

## গুচ্ছ ৫ — GraphRAG (multi-hop প্রশ্নের জন্য)

### ৫.১ Entities, Relationships, Neo4j/Cypher Basics

**কী শিখবেন:** **Knowledge graph** = entities (নোড) + relationships (edge), e.g., `(Employee)-[:REPORTS_TO]->(Manager)`, `(Policy)-[:APPLIES_TO]->(Department)`। **Neo4j** = সবচেয়ে কমন graph DB; **Cypher** = query language:
```cypher
// 5-hop limit-এর ভেতরে প্রাসঙ্গিক নোড
MATCH (a:Employee {name: "Rahim"})-[:REPORTS_TO]->(m:Manager)<-[:OWNS]-(d:Department)
RETURN m.name, d.name

// multi-hop: employee → department → policy
MATCH (e:Employee {name: "Rahim"})-[:BELONGS_TO]->(d:Department)
      -[:GOVERNED_BY]->(p:Policy)
RETURN p.title, p.owner
```
**গঠনের ধাপ:**
1. ডকুমেন্ট/text থেকে entities + relations extract (LLM দিয়ে: "এই বাক্য থেকে entity ও relation বের করো" — JSON: `{entities: [...], relations: [{src, type, dst}]}`)।
2. Neo4j-তে নোড/edge তৈরি।
3. Retrieval-এ: প্রশ্ন → entities → Cypher query → graph traversal → संबंधित information → prompt-এ।

**কেন:** সপ্তাহ ১০-এর GraphRAG; সপ্তাহ ১৪-এর "Corrective RAG and GraphRAG, Part B" (ID Stage 3 Q14 B); সপ্তাহ ১৭-এর knowledge graph use cases (multi-hop QA)। সপ্তাহ ৮-এর metadata (entities) — graph ingestion-এর কাঁচামাল।

**যাচাই:** Neo4j (docker: `neo4j:5` / Neo4j AuraDB free) — ৩টা entity, ৪টা relation ঢুকিয়ে ১টা Cypher query চালান। LLM দিয়ে একটা বাক্য থেকে entity+relation extract করুন — JSON valid?

**সোর্স:** [ID Stage 3 — "Knowledge graphs and GraphRAG": Entities and relationships; Neo4j and Cypher basics] + [ID Stage 3 Q14 B (precursor, W14)]

---

### ৫.২ When Graphs Beat Vectors (multi-hop)

**কী শিখবেন:** **কখন graph vector-এর চেয়ে ভালো:**
- **Multi-hop:** উত্তর পেতে একাধিক সম্পর্ক অনুসরণ — "রহিমের manager-এর department-এর policy কী?" — vector search এক chunk-এ পুরো chain পায় না; graph traversal multi-hop পথ খুঁজে।
- **Structured relations:** "কে কার রিপোর্ট করে", "কোন পণ্য কোন সাপ্লায়ার থেকে" — relational reasoning।
- **Aggregation:** "কতজন employee HR-এ?" — graph/count।
- **কখন vector-ই যথেষ্ট:** সাধারণ factual QA ("ছুটির নিয়ম কী?") — single chunk; GraphRAG overkill (graph বানানো ধীর/দামি)।

**উদাহরণ (vector fail):** "SRE team-এর manager-এর department-এর budget কে approve করে?" — vector search হয়তো ১–২টা chunk আনবে, কিন্তু chain (employee → manager → department → approver) এক chunk-এ নয়। Graph traversal ঠিক উত্তর দেয়।

**কেন:** সপ্তাহ ১০-এর GraphRAG demo (Stage 3 exit checklist: *"A GraphRAG demo answering a multi-hop question that vector search gets wrong"*); সপ্তাহ ১৪-এর "Corrective RAG + GraphRAG" deep dive; সপ্তাহ ১৭-এর eval — graph vs vector তুলনা। GraphRAG সব RAG-এ নয় — **specific multi-hop need**-এ।

**যাচাই:** একই multi-hop প্রশ্ন vector search + graph query — দুটোতেই চালান; vector fail করে, graph সঠিক উত্তর দেয় — দেখান (এই demo-ই Stage 3 checklist)।

**সোর্স:** [ID Stage 3 — "Knowledge graphs and GraphRAG": When graphs beat vectors (multi-hop questions)] + [ID Stage 3 exit checklist]

---

### ৫.৩ GraphRAG Demo (ছোট, end-to-end)

**কী শিখবেন:** পুরো GraphRAG নয় — **ছোট demo** যা multi-hop প্রশ্নে vector-কে হারায়:
1. **Extraction:** ৩–৫টা ডকুমেন্ট (org chart, policy) থেকে LLM দিয়ে entities + relations বের করুন (JSON schema: Pydantic — W4 পুনঃপ্রয়োগ)।
2. **Graph build:** Neo4j-এ নোড/edge (Python driver: `neo4j` package)।
3. **Query:** প্রশ্ন → entities চিনুন (LLM বা regex) → Cypher traversal → ফল → prompt → উত্তর + citations।
4. **তুলনা:** একই প্রশ্ন vector RAG-এ — fail; graph RAG-এ — pass।

```python
from neo4j import GraphDatabase
driver = GraphDatabase.driver(settings.NEO4J_URI, auth=(settings.NEO4J_USER, settings.NEO4J_PASS))

def query_graph(question: str) -> list[dict]:
    entities = extract_entities(question)   # LLM: ["Rahim", "SRE", "budget"]
    with driver.session() as s:
        result = s.run("""
            MATCH (e:Employee {name: $name})-[:REPORTS_TO]->(m:Manager)
            MATCH (m)-[:BELONGS_TO]->(d:Department)-[:APPROVED_BY]->(a:Approver)
            RETURN e.name AS employee, m.name AS manager,
                   d.name AS department, a.role AS approver
        """, name=entities[0])
        return [dict(r) for r in result]
```
**এই সপ্তাহে scoped demo** — ১০–২০ entity-র graph-ই যথেষ্ট; পুরো knowledge graph ingestion/scale সপ্তাহ ১৪-এ।

**কেন:** Stage 3 exit checklist: *"A GraphRAG demo answering a multi-hop question that vector search gets wrong"* — সরাসরি এই demo; সপ্তাহ ১১-এর Project Slot 2-এ এটা পোর্টফোলিও অংশ; সপ্তাহ ১৪-এর GraphRAG deep dive-এর ভিত্তি।

**যাচাই:** ২–৩টা multi-hop প্রশ্নে — vector fail, graph pass; demo.md-এ দুটোর আউটপুট পাশাপাশি।

**সোর্স:** [ID Stage 3 — "Knowledge graphs and GraphRAG"] + [ID Stage 3 exit checklist]

---

## গুচ্ছ ৬ — Measuring RAG (50-question test set, recall@k, MRR, faithfulness, Ragas)

### ৬.১ Building a Question-Answer Test Set

**কী শিখবেন:** **Golden set** = আপনার RAG-এর মূল্যায়নের ভিত্তি — প্রশ্ন + প্রত্যাশিত উত্তর + (retrieval-এর জন্য) সঠিক source/chunk। **কীভাবে বানাবেন:**
- **সোর্স থেকে প্রশ্ন:** প্রতিটা ডকুমেন্ট/সেকশন থেকে ৩–৫টা প্রশ্ন (ম্যানুয়াল — ধীর কিন্তু নির্ভরযোগ্য; LLM দিয়ে draft + human review)।
- **প্রশ্নের ধরন (mix):**
  - Factual (উত্তর সরাসরি এক chunk) — ~৬০%
  - Multi-source (২+ chunk) — ~২০%
  - Exact-term (BM25-critical: ISO-27001, invoice#) — ~১০%
  - No-answer (ডকুমেন্টে উত্তর নেই — "I don't know" পরীক্ষার জন্য) — ~১০%
- **প্রতিটা entry:**
```json
{
  "id": "q_001",
  "question": "বার্ষিক ছুটি কত দিন?",
  "expected_answer": "২১ দিন (পূর্ণ কর্তব্যভোগের পরে)...",
  "source_doc_ids": ["hr-leave-policy-2026"],
  "source_section": "Annual Leave",
  "type": "factual",
  "no_answer_expected": false
}
```
- **৫০+ প্রশ্ন** — Stage 3 exit checklist: *"50-question test set with recall@5 and faithfulness, before and after reranking"*।
- **Real usage:** সপ্তাহ ১৭-এর "past failures → golden set" (ID Stage 9) — এখানেই শুরু; production fail-গুলোকে test set-এ যোগ করবেন।

**কেন:** সপ্তাহ ১০-এর eval; সপ্তাহ ১১-এর Project Slot 2-এর মূল্যায়ন; সপ্তাহ ১৭-এর "building eval datasets" (ID Stage 9); সপ্তাহ ১৯-এর "regression" — সব পদ্ধতির প্রমাণ। Golden set ছাড়া "RAG ভালো হয়েছে" — দাবি, প্রমাণ নয়।

**যাচাই:** ৫০টা প্রশ্নের golden set JSON — প্রতিটায় source_doc_ids, type, no_answer_expected। LLM-draft + human review (বা সম্পূর্ণ ম্যানুয়াল) — ভুল প্রশ্ন/উত্তর ধরুন।

**সোর্স:** [ID Stage 3 — "Measuring RAG": Building a question and answer test set] + [120D Day 19 — "Retrieval Evaluation"] + [ID Stage 9 — "Building eval datasets" (precursor, W17)]

---

### ৬.২ Retrieval Metrics — Recall@k, MRR

**কী শিখবেন:** Retrieval quality-র মাপ (উত্তর নয় — **সঠিক chunk এসেছে কি না**):
- **Recall@k:** top-k-এর মধ্যে কমপক্ষে একটা সঠিক source (expected doc/section) আছে কি না — শতাংশ। "কত প্রশ্নে সঠিক chunk পেল?" — RAG-এর জন্য সবচেয়ে গুরুত্বপূর্ণ।
  - `recall@5 = (প্রশ্ন যেগুলোতে সঠিক source top-5-এ আছে) / (মোট প্রশ্ন)`
- **MRR (Mean Reciprocal Rank):** সঠিক source প্রথম কত নম্বরে — 1/rank গড়। প্রথমে (rank 1) = 1.0, দ্বিতীয় = 0.5, তৃতীয় = 0.33... — "কত তাড়াতাড়ি সঠিক source মেলে"।
- **Precision@k** (ঐচ্ছিক): top-k-এর মধ্যে কতগুলো প্রাসঙ্গিক — **recall-ই মূল** (RAG-এ সঠিক chunk বাদ পড়লে উত্তর হয় না; extra chunk ক্ষতি কম)।

```python
def eval_retrieval(test_set: list[dict], retrieve_fn, k: int = 5) -> dict:
    recall_hits, mrr_sum = 0, 0.0
    for q in test_set:
        if q.get("no_answer_expected"):
            continue                                  # retrieval eval-এ ছাড়া
        retrieved_ids = [r["metadata"]["doc_id"] for r in retrieve_fn(q["question"], top_k=k)]
        ranks = [i + 1 for i, did in enumerate(retrieved_ids) if did in q["source_doc_ids"]]
        if ranks:
            recall_hits += 1
            mrr_sum += 1.0 / ranks[0]
    n = sum(1 for q in test_set if not q.get("no_answer_expected"))
    return {"recall@k": recall_hits / n, "mrr": mrr_sum / n, "k": k, "n": n}
```
**কেন:** Stage 3 exit checklist: *"recall@5"*; সপ্তাহ ১০-এর before/after reranking প্রমাণ; সপ্তাহ ১১-এর Project Slot 2-এর eval রিপোর্ট; সপ্তাহ ১৭-এর eval (trajectory/retrieval)। **Retrieval fail হলে উত্তর fail** — তাই retrieval এখানেই মাপা হয় (generation-এর আগে)।

**যাচাই:** ৫০-প্রশ্নে `eval_retrieval` — dense-only, +hybrid, +rerank — তিন সংস্করণে চালিয়ে recall@5 ও MRR তুলনা। টেবিল `metrics.md`/eval report-এ।

**সোর্স:** [ID Stage 3 — "Measuring RAG": Recall@k and MRR for retrieval] + [120D Day 19]

---

### ৬.৩ Faithfulness ও Answer Relevance (Ragas)

**কী শিখবেন:** Generation quality-র মাপ (retrieval ঠিক হলেও উত্তর ভুল হতে পারে — hallucination, context-বহির্ভূত দাবি):
- **Faithfulness:** উত্তরের প্রতিটা দাবি retrieved context থেকে সমর্থিত কি না — `[context-এ সমর্থিত দাবি] / [মোট দাবি]`। ১.০ = পুরো উত্তর context-ভিত্তিক; <১.০ = hallucination আছে।
- **Answer Relevance:** উত্তর প্রশ্নের সাথে প্রাসঙ্গিক কি না (উত্তর প্রশ্নের پاسخ দিচ্ছে?) — LLM-as-judge।
- **Context Precision/Recall** (Ragas-এর অন্যান্য): retrieved context-এর কতটা প্রাসঙ্গিক; সব দরকারি তথ্য এসেছে কি না।
- **Ragas** (open-source Python library): এই মেট্রিকগুলো LLM-as-judge দিয়ে হিসাব করে — `faithfulness`, `answer_relevancy`, `context_precision`, `context_recall`।

```python
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_precision
from datasets import Dataset

data = Dataset.from_dict({
    "question": questions,
    "answer": answers,                     # আপনার RAG-এর উত্তর
    "contexts": contexts,                  # retrieved chunks (list[str])
    "ground_truth": expected_answers,      # golden set থেকে
})
result = evaluate(data, metrics=[faithfulness, answer_relevancy, context_precision])
print(result)
```
**গুরুত্বপূর্ণ:**
- **LLM-as-judge** — দাম/সময় লাগে (Ragas evaluation নিজেই LLM call করে); ছোট স্যাম্পল (১০–২০) দিয়ে শুরু।
- **Calibration:** Ragas-এর score को human rating-এর সাথে মিলিয়ে দেখুন (সপ্তাহ ১৭-এর "LLM judge agreeing with 50 human ratings" — Stage 9 exit checklist)। প্রথমবার ৫–১০টা ম্যানুয়ালি রেট করে তুলনা।
- **No-answer কেস:** "I don't know" সঠিক হলে faithfulness=1; ভুলভাবে বানিয়ে দিলে faithfulness কম — golden set-এর no-answer প্রশ্ন দিয়ে যাচাই।
- **Ragas বনাম নিজের:** Ragas 편리 কিন্তু "কেন score কম" — ব্যাখ্যা খুঁজতে নিজের LLM-as-judge rubric (W4) কাজে দেয়; বড় প্রজেক্টে দুটোই।

**কেন:** Stage 3 exit checklist: *"faithfulness, before and after reranking"*; সপ্তাহ ১১-এর Project Slot 2-এর eval রিপোর্ট; সপ্তাহ ১৭-এর "LLM-as-judge with rubrics, calibrated against human ratings" (ID Stage 9); সপ্তাহ ১০-এর "Reducing hallucination" (ID Stage 3 Q15)। Faithfulness ছাড়া "RAG ভালো" বলার কোনো প্রমাণ নেই।

**যাচাই:** ২০–৩০টা প্রশ্নে Ragas — faithfulness, answer_relevancy; ৫টা ম্যানুয়ালি রেট করে মিলিয়ে দেখুন (calibration)। "Before rerank vs after rerank" — faithfulness কত বদলাল? `metrics.md`-এ।

**সোর্স:** [ID Stage 3 — "Measuring RAG": Faithfulness and answer relevance (Ragas)] + [120D Day 19] + [ID Stage 9 — LLM-as-judge (precursor, W17)]

---

### ৬.৪ Before/After Report (rerank, hybrid, rewriting)

**কী শিখবেন:** **Ablation study** — প্রতিটা component যোগ করার প্রভাব আলাদা মাপা:
| সংস্করণ | recall@5 | MRR | faithfulness | latency p95 | cost/query |
|---|---|---|---|---|---|
| Baseline (dense only) | — | — | — | — | — |
| + Hybrid (BM25+RRF) | — | — | — | — | — |
| + Rerank (cross-encoder) | — | — | — | — | — |
| + Multi-query | — | — | — | — | — |
| + HyDE | — | — | — | — | — |

**কীভাবে:** ৫০-প্রশ্ন golden set-এ প্রতিটা সংস্করণ চালিয়ে মেট্রিক + latency + cost — টেবিল। **সিদ্ধান্ত:** কোন component রাখবেন (লাভ > খরচ), কোনটা বাদ।

**কেন:** সপ্তাহ ১০-এর মূল্যায়ন রিপোর্ট; সপ্তাহ ১১-এর Project Slot 2-এর ডেলিভারেবল; সপ্তাহ ১৭-এর "regression" (কোন পরিবর্তন ক্ষতি করল); সপ্তাহ ১৯-এর "cost per successful task" (rerank worth it?)। Ablation ছাড়া "সব যোগ করলাম" — সিদ্ধান্ত নয়।

**যাচাই:** ৫০-প্রশ্নে টেবিল পূরণ — প্রতিটা component-এর লাভ/খরচ দেখুন; "rerank রাখব?" — সংখ্যা দিয়ে উত্তর দিন। `metrics.md`/`eval_report.md`।

**সোর্স:** [ID Stage 3 — "Measuring RAG"] + [120D Day 19] + [ID Stage 3 exit checklist]

---

## সপ্তাহ ১০-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** সপ্তাহ ৯-এর basic RAG-কে **Advanced RAG**-এ রূপান্তর — hybrid search + rerank + multi-query + access control + freshness + GraphRAG demo + 50-question eval report। এটাই Stage 3 exit checklist সম্পূর্ণ করার প্রজেক্ট (সপ্তাহ ১১-এ Project Slot 2-এ assemble হবে)।

**কাঠামো:**
```
agent-learning-journey/week10-rag-advanced/
├── rag/
│   ├── __init__.py
│   ├── bm25.py               # BM25Okapi index (chunks.jsonl থেকে)
│   ├── hybrid.py             # hybrid_search: BM25 + dense → RRF fuse
│   ├── rerank.py             # cross-encoder (sentence-transformers/Cohere) rerank
│   ├── query_rewrite.py      # multi_query, hyde, conversational_rewrite
│   ├── retriever.py          # retrieve(query, user, top_k): hybrid → rerank
│   ├── access.py             # user_filter(user) → where; access_level metadata
│   ├── freshness.py          # content_hash, incremental ingest, delete(where)
│   ├── prompt.py             # W9 থেকে (grounded prompt, numbering, history)
│   ├── answer.py             # W9 থেকে (retrieve → prompt → LLM → citations; I don't know)
│   └── cli.py                # python -m rag.cli "প্রশ্ন" --user hr --top-k 5
├── graphrag/
│   ├── extract.py            # LLM → entities/relations JSON (Pydantic schema)
│   ├── load_neo4j.py         # Neo4j: nodes/edges
│   ├── query.py              # Cypher traversal → multi-hop answer
│   └── demo.py               # vector fail vs graph pass — পাশাপাশি
├── eval/
│   ├── golden_set.json       # 50+ প্রশ্ন (type, source_doc_ids, no_answer_expected)
│   ├── retrieval_eval.py     # recall@k, MRR
│   ├── generation_eval.py    # Ragas: faithfulness, answer_relevancy, context_precision
│   ├── ablation.py           # baseline / +hybrid / +rerank / +multi-query / +hyde
│   └── report.py             # eval_report.md auto-generate
├── ingest/                   # W8/W9 থেকে (chunk, embed, metadata)
├── scripts/
│   ├── load_chroma.py        # chunks → collection (W9)
│   └── migrate_access.py     # metadata: access_level যোগ (per doc/user)
├── data/
│   ├── chunks.jsonl
│   ├── chroma/
│   └── golden_set.json       # eval-এর কপি
├── tests/
│   ├── conftest.py           # temp ChromaDB; fake LLM; tiny BM25 index; tiny neo4j/mock
│   ├── test_bm25.py          # exact-term hits; ranking
│   ├── test_hybrid_rrf.py    # RRF fusion; over-fetch
│   ├── test_rerank.py        # cross-encoder score ordering (mock)
│   ├── test_query_rewrite.py # multi-query variants; HyDE (mock LLM)
│   ├── test_access.py        # HR vs employee filter; prompt-injection leak prevented
│   ├── test_freshness.py     # hash skip; delete-then-reingest; old version gone
│   ├── test_eval_metrics.py  # recall@k, MRR 손গণনা (known inputs)
│   └── test_citations.py     # W9 পুনঃপ্রয়োগ
├── eval_report.md            # ablation টেবিল + সিদ্ধান্ত
├── metrics.md                # cost/latency logging (W3 থেকে)
├── bugs.md
├── demo.md
├── README.md
├── requirements.txt
├── .env.example
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **Stage 3 exit checklist সম্পূর্ণ — ৬টা টিক একসাথে:**
   - *"Ingestion pipeline that handles PDFs with tables"* ✓ (W8 পুনঃপ্রয়োগ)
   - *"Hybrid search plus a reranker"* ✓ (`hybrid.py` + `rerank.py`)
   - *"Answers cite sources and refuse when nothing is found"* ✓ (W9 + threshold)
   - *"50-question test set with recall@5 and faithfulness, before and after reranking"* ✓ (`eval/` + `eval_report.md`)
   - *"Users only see documents they are allowed to see"* ✓ (`access.py` + `test_access`)
   - *"A GraphRAG demo answering a multi-hop question that vector search gets wrong"* ✓ (`graphrag/demo.py`)
2. **সপ্তাহ ১১-এর Project Slot 2-এর কাঁচামাল:** এই সব component-ই সপ্তাহ ১১-এ Project 2 (Document Q&A Agent with Citations)-এ assemble হবে।
3. **Demo:** `python -m rag.cli "ISO-27001 কী?" --user hr` → hybrid+rerank → answer + citations; "রহিমের manager-এর department-এর policy?" → vector fail, `graphrag/demo` → pass; `eval_report.md` — ablation টেবিল।

**বোনাস (ঐচ্ছিক):**
- `rag/api.py` — W7-এর FastAPI-তে `POST /rag/query` (`user` from JWT — W8 auth পুনঃপ্রয়োগ)
- `scripts/compare_pgvector.py` — একই chunks PostgreSQL+pgvector (W8 DB-তে) — "pgvector কখন যথেষ্ট" নিজের চোখে
- `eval/ragas_report.json` — Ragas-এর বিস্তারিত আউটপুট

---

## ৫টা রিচুয়াল — সপ্তাহ ১০-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমর্বর্ধমান রিপো
- `agent-learning-journey/week10-rag-advanced/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 10: Advanced RAG — hybrid+RRF, cross-encoder rerank, multi-query/HyDE, access control at retrieval, freshness/incremental, GraphRAG demo, 50-q eval (recall@5/MRR/faithfulness/Ragas) + ablation report"।
- `week01`–`week09` অক্ষত।
- README-এ **Mermaid diagram**: `question → rewrite (multi-query/HyDE) → [BM25 ∥ dense] → RRF → top-30 → cross-encoder → top-5 (user filter) → grounded prompt → LLM → citations/refusal`; পাশে `graphrag/` আলাদা box।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই RAG-এ বাস্তব ফাঁদ):**
1. **Access filter prompt-এ, retrieval-এ নয়:** `user_filter` বাদ দিয়ে retrieval চালান; prompt-এ "শুধু hr_only ডকুমেন্ট দেখো" যোগ করুন — employee user-এর প্রশ্নে hr_only chunk prompt-এ ঢুকে leak করে দেখুন।
2. **Rerank-এ over-fetch বাদ:** `hybrid_search(query, top_k=5)` → `rerank(candidates, top_k=5)` — cross-encoder-এর কাছে মাত্র ৫টা; որ সঠিক chunk প্রথম pass-এ top-5-এর বাইরে ছিল — rerank-এও আসে না (recall কমে)।

`bugs.md`:
```
## Bug 15 — [তারিখ]
কী ভেঙেছিল: access_level filter retrieval-এ নয়, prompt-এ নির্দেশে
কীভাবে ধরলাম: employee user প্রশ্নে hr_only chunk prompt-এ ঢুকে answer-এ leak; test_access fail
কীভাবে ঠিক করলাম: collection.query(..., where=user_filter(user)) — retrieval-time filter
শিক্ষা: access control retrieval-এর filter, prompt-এর নির্দেশ নয় (ID Stage 3: "never in the prompt")

## Bug 16 — [তারিখ]
কী ভেঙেছিল: hybrid top_k=5 → rerank top_k=5 — over-fetch নেই
কীভাবে ধরলাম: recall@5 baseline-এর থেকে কমল (rerank-এর আগে সঠিক chunk ৫-এর বাইরে ছিল; cross-encoder দেখতেই পেল না)
কীভাবে ঠিক করলাম: hybrid top_k=30 → rerank top_k=5
শিক্ষা: rerank = precision stage; recall stage-এ 충분히 over-fetch করতে হয়
```

**বাইসাপ্তাহিক:** একটা open-source RAG রিপোতে (chroma, rank_bm25, sentence-transformers, ragas, neo4j-graphrag) issue/PR পড়ুন — hybrid/rerank/access/eval সংক্রান্ত হলে ভালো।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**official চলছে**)
- **Retrieval:** ৫০-প্রশ্ন golden set × baseline/+hybrid/+rerank — recall@5, MRR; latency p95; cost/query (embedding + rewrite + rerank API)।
- **Scale:** ১০০-প্রশ্ন (৫০ × ২) চালান — rate limit? ChromaDB query latency বাড়ে? BM25 index memory? — baseline `metrics.md`।
- **Ragas:** ২০–৩০ প্রশ্নে — evaluation latency/cost নিজেই (Ragas LLM call করে) — baseline।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**নবম cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "access control (filter retrieval-এ, prompt-এ নয় — test দিয়ে prove), hybrid/RRF correctness (over-fetch, mapping), rerank latency/cost, freshness (hash/delete), eval metrics correct (recall@k/MRR হাত গণনা মেলে?), GraphRAG demo honest (vector সত্যিই fail করে?) — এই ৬-এ `rag/`, `graphrag/`, `eval/` review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (hybrid/rerank/Ragas নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note
`demo.md` (৩–৫ লাইন):
```
# Week 10 — Advanced RAG (Stage 3 exit checklist complete)
কী করে: hybrid (BM25+RRF) + cross-encoder rerank + multi-query/HyDE; access control retrieval-time; incremental indexing/freshness; GraphRAG demo (multi-hop); 50-q eval (recall@5, MRR, faithfulness/Ragas) + ablation report
কীভাবে চালাবে: python scripts/load_chroma.py ; python -m rag.cli "ISO-27001 কী?" --user hr ; python -m graphrag.demo ; python -m eval.ablation
কী ভাঙা: GraphRAG শুধু 10–20 entity demo (full KG ingestion/scale নেই); Ragas 20–30 প্রশ্নে (50-তে সব নয়); multi-query/HyDE সব প্রশ্নে নয় (s Elective)
পরের ধাপ: Week 11 — Project Slot 2 (Document Q&A Agent with Citations): W9+W10 assemble; FastAPI/CLI; demo; portfolio polish
```
স্ক্রিন রেকর্ডিং **এই সপ্তাহ থেকে বাধ্যতামূলক** (সপ্তাহ ১০ থেকে — ২ মিনিট) — eval report + demo দেখান।

---

## সপ্তাহ ১০-এর exit gate

সপ্তাহ ১১-এ (Project Slot 2) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. BM25 কী? Dense retrieval-এর কোন দুর্বলতা BM25 পূরণ করে (২টা উদাহরণ)?
2. Hybrid search-এ score fusion আর rank fusion (RRF) — পার্থক্য? RRF-এর সূত্র ও `k=60` কী করে?
3. Bi-encoder আর cross-encoder — কেন দুই-ধাপ (recall → precision)? Cross-encoder সব ডকুমেন্টে চালানো হয় না কেন?
4. Rerank-এ over-fetch কেন (top-30 → top-5)? over-fetch না করলে কী হয়?
5. Multi-query আর HyDE — প্রতিটা কী করে, কখন কোনটা? খরচ কত?
6. Conversational rewrite কী সমস্যার সমাধান?
7. Access control retrieval-time-এ কেন, prompt-এ নয়? ("never in the prompt" — কেন?)
8. Incremental indexing — content hash কীভাবে কাজ করে? ডকুমেন্ট delete হলে কোথায় কোথায় মুছবেন (DB + vector DB + object storage)?
9. GraphRAG কখন vector-এর চেয়ে ভালো — multi-hop উদাহরণ দিন। Cypher query-তে traversal কী?
10. Golden set-এ কোন ধরনের প্রশ্ন (৪ প্রকার) — কেন mix দরকার?
11. Recall@5 আর MRR — সূত্র ও পার্থক্য? কোনটা RAG-এ বেশি গুরুত্বপূর্ণ?
12. Faithfulness কী মাপে? Answer relevance? Ragas-এর LLM-as-judge calibration কীভাবে করবেন?
13. Ablation report-এ কোন component রাখবেন — সংখ্যা দিয়ে সিদ্ধান্ত কীভাবে?

**১৩-এর মধ্যে ৯টা পারলে** সপ্তাহ ১১-এ যান। কম হলে — বিশেষত **প্রশ্ন ২, ৩, ৪, ৭, ১১** — আবার দেখে নিন, কারণ সপ্তাহ ১১-এর Project Slot 2-এর eval রিপোর্ট (recall@5/faithfulness), access control test, hybrid+rerank pipeline — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| BM25 (keyword search) | ID Stage 3 "Better retrieval" | 120D Day 18 |
| Hybrid search (BM25+dense) | ID Stage 3 "Better retrieval" | 120D Day 18 |
| RRF (rank fusion) | IND (Cormack et al., 2009) | ID Stage 3 hybrid |
| Cross-encoder reranking | ID Stage 3 "Better retrieval" | 120D Day 18 |
| Bi-encoder vs cross-encoder | ID Stage 3 "Better retrieval" | IND |
| When to rerank (cost/latency) | ID Stage 3 "Better retrieval" | ID Stage 14 cost/latency (precursor, W19) |
| Multi-query | ID Stage 3 "Better retrieval" | 120D Day 18 |
| HyDE | IND (Gao et al., 2022) | ID Stage 3 query rewriting |
| Conversational rewrite | W3 history পুনঃপ্রয়োগ | ID Stage 3 query rewriting (precursor) |
| Access control retrieval-time-এ | ID Stage 3 "Access control and freshness" | ID Stage 3 exit checklist |
| Incremental indexing + deleting outdated | ID Stage 3 "Access control and freshness" | ID Stage 10 "Deleting a user's data" (precursor, W18) |
| Knowledge graph entities/relations, Neo4j/Cypher | ID Stage 3 "Knowledge graphs and GraphRAG" | ID Stage 3 Q14 B (precursor, W14) |
| When graphs beat vectors (multi-hop) | ID Stage 3 "Knowledge graphs and GraphRAG" | ID Stage 3 exit checklist |
| GraphRAG demo (multi-hop) | ID Stage 3 exit checklist | ID Stage 3 Q14 B (precursor, W14) |
| 50-question test set | ID Stage 3 "Measuring RAG" | 120D Day 19, ID Stage 9 (precursor, W17) |
| Recall@k, MRR | ID Stage 3 "Measuring RAG" | 120D Day 19 |
| Faithfulness, answer relevance (Ragas) | ID Stage 3 "Measuring RAG" | 120D Day 19, ID Stage 9 LLM-as-judge (precursor, W17) |
| Before/after ablation report | ID Stage 3 exit checklist | ID Stage 3 "Measuring RAG" |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) hybrid (BM25 + dense + RRF) → over-fetch → cross-encoder rerank — recall → precision দুই-ধাপ, evidance-ভিত্তিক; (২) access control retrieval-time-এ (`where=user_filter(user)`), prompt-এ নয় — leak test দিয়ে prove; আর freshness (hash/delete-then-reingest); (৩) 50-question golden set + recall@5/MRR + faithfulness (Ragas) + ablation টেবিল — Stage 3 exit checklist-এর ৬টা টিক, সবগুলো প্রমাণসহ। বাকি সব (GraphRAG full scale, HyDE সব প্রশ্নে, Ragas 50-এ) সপ্তাহ ১১–১৭-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ১১-এর Project Slot 2, সপ্তাহ ১৪-এর "Corrective RAG/GraphRAG deep dive", সপ্তাহ ১৭-এর eval framework-এর ভিত্তি। আর **exit gate-এর ২, ৩, ৪, ৭, ১১ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ১১-এ যাবেন না।
