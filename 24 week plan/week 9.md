# সপ্তাহ ৯ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ৮-এর `data/chunks.jsonl`-কে একটা **vector DB (ChromaDB)**-তে ঢুকিয়ে similarity search চালানো, তারপর retrieved chunk + conversation history দিয়ে **grounded answer + citation** সহ উত্তর দেওয়া — অর্থাৎ সপ্তাহ ৮-এর ingest-prep থেকে একটা **working basic RAG pipeline** দাঁড় করানো।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 3]** = InterviewDuniya "RAG: giving LLMs your knowledge" (Vector databases, Grounded answers), **[120D Day 17]** = Day 17 (ChromaDB Fundamentals), **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস।

> **সপ্তাহ ৮-এর সাথে সংযোগ:** সপ্তাহ ৮-এ `ingest/parse.py` → `ingest/chunk.py` → `ingest/embed.py` → `data/chunks.jsonl` (text + metadata + vector) বানিয়েছেন, আর brute-force cosine search CLI চালিয়েছেন। এই সপ্তাহে সেই chunk+vector-গুলোই **ChromaDB-র collection**-এ ঢুকবে; brute-force search-এর বদলে ChromaDB-র indexed query; তারপর retrieval-এর ফল দিয়ে **grounded answer + citation**। সপ্তাহ ১০-এর advanced retrieval (hybrid, rerank, access control, freshness, GraphRAG, eval) এখনো আসবে না — এই সপ্তাহ **basic**: ekta collection, ekta query, ekta grounded prompt, ekta citation।

> **নোট — ChromaDB কেন প্রথম:** InterviewDuniya Stage 3-এ "Vector databases" গুচ্ছে **Milvus, Qdrant, pgvector, Pinecone, OpenSearch** দেখায় — ChromaDB নাম নেই। কিন্তু ১২০ দিনের প্ল্যানে **Day 17 "ChromaDB Fundamentals"** — এবং ChromaDB-ই শেখার জন্য সবচেয়ে সহজ (embedded, persistence, zero infra — install করলেই চলে)। Milvus/Qdrant/pgvector-এ Migrating সহজ — concepts একই। **Stage 3-এর exit checklist-এর সাথে মিলিয়ে নিন** — সপ্তাহ ১০-এ hybrid/rerank/access-control/eval-এর সাথে Milvus/Qdrant/pgvector তুলনা করবেন।

---

## গুচ্ছ ১ — Vector DB Concept

### ১.১ কেন Vector DB — SQLite/Postgres LIKE/BM25 কেন যথেষ্ট নয়

**কী শিখবেন:** সপ্তাহ ২-এ SQL শিখেছেন — `WHERE text LIKE '%annual leave%'` দিয়ে substring খোঁজা যায়; সপ্তাহ ৮-এ brute-force cosine search চালিয়েছেন (সব vector গুনে) — ছোট ডেটায় চলে। **কেন Vector DB দরকার:**
- **Semantic search:** "বার্ষিক ছুটির নিয়ম" প্রশ্ন করলে "annual leave policy" ডকুমেন্টে **শব্দ মেলে না** — substring LIKE খুঁজে পাবে না। Embedding-এর cosine similarity অর্থগত closeness ধরে — মিলে যাবে।
- **Scale:** ১০ হাজার chunks-এ brute-force ঠিক আছে (Python loop ৫০ms), ১০ লাখ-কোটি chunks-এ খারাপ (second-এ কয়েক মিনিট) — **indexed ANN search** দরকার।
- **Metadata filter + vector search একসাথে:** "শুধু HR ডকুমেন্ট থেকে, top-5 semantic match" — relational query আর vector query একসাথে; চাইলে vector DB-র query API-তে metadata filter (where) — তবুও এটা vector index-এর সাহায্যে।
- **Persistence/collection/CRUD:** add, update, delete, list — vector DB collection-এ built-in।

**কেন:** সপ্তাহ ৯-এর ChromaDB query; সপ্তাহ ১০-এর "hybrid search" (BM25+dense — WHERE LIKE/BM25 fallback কোথায়); সপ্তাহ ১০-এর "metadata filters"; সপ্তাহ ১১-এর "retrieval eval" (কেন vector-only retrieval miss করে)। "কেন vector DB, SQLite-ই যথেষ্ট" — Interview-এ কমন প্রশ্ন; উত্তর: **semantic gap** (শব্দ নয় অর্থ) + **scale**।

**যাচাই:** একই প্রশ্ন ("বার্ষিক ছুটির নিয়ম") SQLite `LIKE` আর ChromaDB query — দুটোতেই চালিয়ে দেখুন কোনটা সঠিক ডকুমেন্ট আনে। LIKE-এ কোন শব্দে fail করল, vector search কোন chunk আনল — তুলনা করুন।

**সোর্স:** [ID Stage 3 — "Vector databases": How an index works] (পূর্বসূত্র) + [120D Day 17 — "ChromaDB Fundamentals"] + [IND — semantic vs lexical gap]

---

### ১.২ HNSW ও ANN Indexing (Concept)

**কী শিখবেন:** **ANN = Approximate Nearest Neighbor** — সব vector গুনে নয়,index দিয়ে "প্রায় সঠিক" top-k দ্রুত। **HNSW (Hierarchical Navigable Small World)** — সবচেয়ে কমন ANN index:
- **Graph-ভিত্তিক:** প্রতিটা vector একটা node; কাছাকাছি vector-দের মধ্যে edge।
- **Hierarchical:** چند স্তর — উপরের স্তরে দূরের লিঙ্ক (coarse), নিচের স্তরে কাছাকাছি (fine) — "skip list"-এর মতো। Query: উপরের স্তর থেকে শুরু → দ্রুত লক্ষ্যের কাছে → নিচের স্তরে নিখুঁত।
- **पैरामিটার (ধারণা):** `M` (প্রতি node-এর max edge — বেশি মানে ভালো recall, বেশি memory), `ef_search` (search-এ কত candidate দেখবে — বেশি মানে ভালো recall, ধীর)।
- **Approximate মানে:** কিছু ক্ষেত্রে সঠিক top-k মিস হয় — **recall** trade-off (speed vs accuracy)।
- **Alternatives (নাম):** IVF, PQ (Product Quantization), DiskANN — বড় স্কেল/কম মেমরির জন্য।

**এই সপ্তাহে গভীরে নয়** — ChromaDB-র query-তে `hnsw:space` / `hnsw:M` config আছে; ডিফল্ট ভালো; বোঝা দরকার "কেন index আছে" আর "approximate মানে কী"।

**কেন:** সপ্তাহ ১০-এর "reranking" (HNSW প্রথম pass — ANN approximate; cross-encoder পরের pass — নিখুঁত); সপ্তাহ ১১-এর "recall@k" (index-এর approximate recall-এর সাথে ডেটাসেটের real recall আলাদা); সপ্তাহ ১১-এর "index tuning" — M/ef_search বদলে retrieval qualidade। InterviewDuniya Stage 3: *"How an index works (HNSW, at concept level)"*।

**যাচাই:** একটা লাইনে বলতে পারবেন — HNSW কী করে, approximate মানে কী, M/ef_search বদলালে কী বদলায়। brute-force আর ANN-এ একই ১০০ query চালিয়ে top-k মিলিয়ে দেখুন — কত% মিলে (approximate recall)।

**সোর্স:** [ID Stage 3 — "Vector databases": How an index works (HNSW, at concept level)] + [120D Day 17]

---

### ১.৩ Vector DB Options — Milvus / Qdrant / pgvector / Pinecone / OpenSearch

**কী শিখবেন:** বাজারে প্রধান বিকল্প — কোনটা কখন:
- **ChromaDB:** embedded (Python process-এ), zero infra — **শেখা/prototype/dev-এ সেরা**; production scale-এ সীমিত।
- **Milvus:** distributed, বড় scale (কোটি vector), cloud/self-hosted; heavy infra (etcd, object storage, 여러 컴포넌트)।
- **Qdrant:** Rust-ভিত্তিক vector DB, filter সহ ভালো, self-host/cloud; HNSW built-in; সিম্পল API।
- **pgvector:** PostgreSQL এক্সটেনশন — vector column + index (HNSW/IVF); **PostgreSQL-ই যদি DB হয়, vector কয়েক লাখ — pgvector-ই যথেষ্ট** (এক DB-তে relational + vector; JOIN/transaction/lock free)।
- **Pinecone:** fully-managed SaaS vector DB — zero ops, pay-per-use; ডেটা vendor-এ।
- **OpenSearch / Elasticsearch:** vector search + full-text search (BM25 + vector একসাথে — hybrid search natural) — বড় ecosystem।

**সিদ্ধান্তের নিয়ম (সহজ):**
- শেখা/ছোট প্রজেক্ট → **ChromaDB**
- PostgreSQL আছে + vector ≤ কয়েক লাখ → **pgvector** (এক DB)
- Hybrid search (BM25 + vector একসাথে গুরুত্বপূর্ণ) → OpenSearch/Elasticsearch, বা pgvector+tsvector
- বড় scale (কোটি vector) → Qdrant / Milvus (self-host) বা Pinecone (managed)
- Regulated (data বাইরে যাবে না) → self-hosted (Qdrant/Milvus/pgvector)

**কেন:** InterviewDuniya Stage 3-এ *"Milvus, Qdrant, pgvector, Pinecone, OpenSearch"* + *"When PostgreSQL with pgvector is enough"*; সপ্তাহ ১০-এর hybrid search (OpenSearch 자연스러움); সপ্তাহ ১১-এর "self-hosted vector DB (Milvus)" (ID Stage 11 — on-prem deployment); সপ্তাহ ১৬-এর enterprise platform-এ vector store decision। Interview-এ "কোন vector DB বাছবেন" — এই তালিকাটাই উত্তর।

**যাচাই:** একটা টেবিল বানান: ChromaDB / Qdrant / pgvector / Milvus / Pinecone / OpenSearch — scale, self-host, hybrid-search, filter, ops burden। আপনার সপ্তাহ ৮-এর Notes API (PostgreSQL)-এ pgvector যোগ করলে কী লাভ — এক লাইনে।

**সোর্স:** [ID Stage 3 — "Vector databases": Milvus, Qdrant, pgvector, Pinecone, OpenSearch; When PostgreSQL with pgvector is enough] + [ID Stage 11 — self-hosted vector DB (precursor)]

---

### ১.৪ Distance Metric (cosine, L2, inner product) ও Score অর্থ

**কী শিখবেন:** vector DB-তে distance/similarity মাপার ৩ উপায়:
- **Cosine similarity:** `dot(a,b)/(||a||·||b||)` — direction-based; -1..1, ১ = একই দিক, ০ = অসম্পর্কিত (সপ্তাহ ২-এর পুনঃপ্রয়োগ)।
- **L2 (Euclidean) distance:** `sqrt(sum((a-b)^2))` — ০ = একই, বড় = দূর; **distance** (কম = ভালো)।
- **Inner product (dot):** `sum(a*b)` — magnitude-নির্ভর; بعض embedding মডেল normalized век্টর দেয় (তখন cosine=inner product)।

**score/distanc-এর কথা সাবধান:**
- **distance ≠ similarity:** ChromaDB ডিফল্ট **distance** ফেরে (কম = ভালো); cosine similarity ব্যবহার করলে distance = `1 - cosine`। API ডকুমেন্টেশন না দেখে "score = 0.87" মানে "ভালো" ধরে নেবেন না।
- **Normalization:** আগেই normalized vector হলে cosine = dot product (দ্রুত হিসাব); নইলে distance মেট্রিক ভুল।
- **কোনটা বাছে:** সাধারণত **cosine** (টেক্সট embedding-এ সবচেয়ে কমন); কিছু মডেলের জন্য específic (Cohere — `embed-english-v3` cosine-এর জন্য tuned); embedding মডেলের recommended মেট্রিক দেখুন।

**কেন:** সপ্তাহ ৯-এর ChromaDB query-র ফল ব্যাখ্যা; সপ্তাহ ১০-এর hybrid search-এ RRF (rank-based) — score-এর scale ভিন্ন; সপ্তাহ ১০-এর rerank-এর আগে/পরে score তুলনা; সপ্তাহ ১১-এর "recall@k" — top-k সঠিক হলে score যাই হোক। Score বোঝা না থাকলে "কেন এই chunk আসল" — প্রশ্নের উত্তর দিতে পারবেন না।

**যাচাই:** দুটো vector-এ cosine, L2, inner product — তিনটে হিসাব করে দেখুন (কোনটা উপরের ক্রমে সাজায় — cosine আর inner প্রায় এক, L2 আলাদা)। ChromaDB query-র ফল `distances` — কম মানে কাছাকাছি কি না যাচাই করুন।

**সোর্স:** [ID Stage 3 — "Embeddings: Dimensions and similarity search"] (পুনঃপ্রয়োগ) + [120D Day 17]

---

## গুচ্ছ ২ — ChromaDB Hands-on

### ২.১ Persistent Collection (setup)

**কী শিখবেন:** ChromaDB ইনস্টল (`pip install chromadb`), persistent client (ডিস্কে থাকে), collection বানানো:
```python
import chromadb

client = chromadb.PersistentClient(path="data/chroma")   # 디스크 persist
collection = client.get_or_create_collection(
    name="hr_policies",
    metadata={"hnsw:space": "cosine"},     # distance metric
)
```
**মনে রাখুন:**
- **`PersistentClient`** (not `Client`) — `path`-এ data/storage persist; process restart-এ থাকে।
- **`get_or_create_collection`** — idempotent; বারবার চালানো নিরাপদ। `create_collection` দুবার চালালে error।
- **`hnsw:space: cosine`** — cosine distance (ChromaDBর ডিফল্ট `l2`; texto embedding-এ cosine সাধারণত ভালো)।
- **`metadata`** — collection-স্তরের metadata; per-document metadata `add`-এ যাবে (২.২)।
- **ChromaDB embedded** — Python process-এ চলে; আলাদা server/container লাগে না (production-এ `HttpClient` server mode-ও আছে)।

**কেন:** ১২০ দিনের Day 17 "ChromaDB Fundamentals" — collection বানানোর প্রথম ধাপ; সপ্তাহ ৯-এর query/insert সব এর ওপর; সপ্তাহ ১০-এর hybrid — ChromaDB-তে built-in না (BM25 আলাদা), তাই hybrid-এ 다른 DB/স্ট্র্যাটেজি লাগবে (এই সপ্তাহে awareness)।

**যাচাই:** `data/chroma` ফোল্ডারে data persist হচ্ছে কি না দেখুন (process বন্ধ করে আবার চালিয়ে `collection.count()` > 0)। `hnsw:space` বদলে (l2 vs cosine) একই query-র rank বদলায় কি না দেখুন।

**সোর্স:** [120D Day 17 — "ChromaDB Fundamentals"] + [ID Stage 3 — "Vector databases": How an index works]

---

### ২.২ Add — Documents, Embeddings, IDs, Metadatas

**কী শিখবেন:** সপ্তাহ ৮-এর `chunks.jsonl` পড়ে collection-এ ঢোকানো:
```python
import json
from pathlib import Path

records = [json.loads(line) for line in Path("data/chunks.jsonl").read_text().splitlines()]

collection.add(
    ids=[r["id"] for r in records],                        # প্রতিটা chunk-এর unique id
    embeddings=[r["embedding"] for r in records],          # আগে embed করা vector (W8)
    documents=[r["text"] for r in records],                # মূল টেক্সট (ChromaDB রাখে)
    metadatas=[r["metadata"] for r in records],            # doc_id, section, page, owner...
)
print(collection.count())
```
**গুরুত্বপূর্ণ:**
- **`ids` unique** — একই id আবার `add` করলে error (বা `upsert` দিয়ে replace — ২.৬)।
- **embeddings দেওয়া optional** — না দিলে ChromaDB ডিফল্ট embedding function ব্যবহার করে (আপনার মডেলের সাথে মিলবে না! — তাই **সপ্তাহ ৮-এর embed করা vector-ই** দেওয়া ভালো; consistent embedding মডেল = consistent distance)। **নিয়ম:** যে মডেলে query embed করবেন, সেই মডেলেই ingestion embed — নইলে distance অর্থহীন।
- **metadata**: nested dict/array নয় (ChromaDB সীমিত — scalar/str/int/float/bool); پیچیده metadata JSON string-এ serialize করে রাখুন।
- **Batch:** বড় ডেটা টুকরো টুকরো `add` করুন (hundreds per batch); এক call-এ ১০ হাজার — memory/API limit।
- **id scheme:** `{doc_id}#p{page}#c{chunk_index}` — debug/citation সহজ (কোন chunk কোথা থেকে)।

**কেন:** সপ্তাহ ৯-এর collection; সপ্তাহ ১০-এর incremental indexing (নতুন chunk add, পুরোনো delete — id scheme লাগবে); সপ্তাহ ১৪-এর MCP server resource (documents) — একই ভাবনা। id scheme ঠিক না হলে সপ্তাহ ১০-এ "purani document-এর chunks মুছি" কঠিন হয়ে যাবে।

**যাচাই:** `collection.add` সফল — `count()` মেলান (chunks.jsonl-এর লাইন সংখ্যা == collection count)। একই id দ্বিতীয়বার `add` — error দেখুন। embeddings বাদ দিয়ে `add` করে দেখুন (`collection.count` বাড়ে, কিন্তু আপনার query embedding-এর সাথে distance ভুল আসে — মডেল ভিন্ন)।

**সোর্স:** [120D Day 17 — "ChromaDB Fundamentals": collection, add] + [ID Stage 3 — "Vector databases"]

---

### ২.৩ Query — query_embeddings, n_results, where

**কী শিখবেন:** Query করার দুই পথ:
```python
# পথ ১ — query_texts (ChromaDB ডিফল্ট embedding function ব্যবহার করে)
results = collection.query(query_texts=["বার্ষিক ছুটির নিয়ম কী?"], n_results=5)

# পথ ২ — query_embeddings (সপ্তাহ ৮-এর একই embedding মডেল — recommended)
from ingest.embed import embed_text   # W8 থেকে
q_vec = embed_text("বার্ষিক ছুটির নিয়ম কী?")
results = collection.query(query_embeddings=[q_vec], n_results=5)

# results কাঠামো (list of lists — batch query সাপোর্ট):
for i in range(5):
    print(results["ids"][0][i],
          results["distances"][0][i],           # distance (কম = ভালো)
          results["metadatas"][0][i]["doc_id"],
          results["documents"][0][i][:100])
```
**গুরুত্বপূর্ণ:**
- **`query_texts` vs `query_embeddings`:** ingestion-এ কোন মডেল দিয়ে embed করেছিলেন, query-ও সেই মডেলে হতে হবে — **`query_embeddings` নিরাপদ** (নিজে নিয়ন্ত্রণ)। `query_texts` সুবিধাজনক কিন্তু ChromaDB-র ডিফল্ট মডেল আপনার ingestion-মডেলের সাথে না মিললে distance ভুল।
- **`n_results` (top-k):** ৩–১০ সাধারণত; বেশি দিলে context window ভরে যাবে (গুচ্ছ ৩.৫); কম দিলে সঠিক chunk বাদ পড়ে (recall কমে)।
- **`where` (metadata filter)** — ২.৫-এ; **`where_document`** — text substring filter (BM25-এর মতো নয়, exact substring)।

**কেন:** সপ্তাহ ৯-এর retrieval; সপ্তাহ ১০-এর hybrid (একই query-তে BM25 + vector — top-k দুটো থেকে); সপ্তাহ ১০-এর "query rewriting/multi-query" (এক প্রশ্নের ৩ রূপ → ৩ query → merge top-k); সপ্তাহ ১১-এর "recall@k" (top-k বদলে recall বদলায়)। `query_embeddings` বনাম `query_texts` ভুল হলে distance meaningless —Interview-এ "আপনার RAG-এ embed মডেল কীভাবে consistent রাখেন" — উত্তর এটাই।

**যাচাই:** `query_embeddings` আর `query_texts` — একই প্রশ্নে ফল তুলনা করুন (distance ভিন্ন হবে — কারণ ভিন্ন embedding মডেল)। n_results=1, 3, 10 — ফল বদলায় কি না দেখুন। ২০ query চালিয়ে "সঠিক ডকুমেন্ট top-5-এ আছে কি না" — recall@5 মোটামুটি হিসাব করুন (সপ্তাহ ১০-১১-এর eval-এর پیش-রূপ)।

**সোর্স:** [120D Day 17 — "ChromaDB Fundamentals": query] + [ID Stage 3 — "Embeddings: similarity search"]

---

### ২.৪ Distance/Score বোঝা (ChromaDB-র বিশেষত্ব)

**কী শিখবেন:** ChromaDB **distance** ফেরে — **কম = কাছাকাছি**:
- `hnsw:space: l2` (ডিফল্ট) → L2 distance (0 = identical)।
- `hnsw:space: cosine` → `1 - cosine_similarity` distance (0 = identical, 2 = বিপরীত)।
- `hnsw:space: ip` → inner product distance (ChromaDB: `1 - dot` — কম = ভালো)।

**score/distance রূপান্তর:**
```python
# cosine distance → similarity
similarity = 1 - distance   # similarity ∈ [-1, 1]; 1 = identical
```
**প্রায়শ ভুল:** "score = 0.15 মানে খারাপ" — না! distance হলে 0.15 = খুব কাছাকাছি (ভালো)। **threshold:** `distance < 0.5` মানে "যথেষ্ট প্রাসঙ্গিক" — empirикал (সপ্তাহ ১১-এর eval দিয়ে ঠিক করুন)।

**কেন:** সপ্তাহ ৯-এর "grounded answer" — কোন chunk "প্রাসঙ্গিক" সেটা threshold দিয়ে ঠিক করা (৩.৪ — "I don't know" দরকার কি না); সপ্তাহ ১০-এর hybrid-এ RRF (rank-based) — distance scale ভিন্ন; সপ্তাহ ১১-এর "recall@k / MRR" — relevance সিদ্ধান্ত distance threshold-এর ওপর। Distance না বুঝে threshold বসালে "সব query-তেই I don't know" বা "কখনোই I don't know না" — দুটোই ভুল।

**যাচাই:** ৫টা সত্যিকারের প্রশ্ন আর ৫টা অপ্রাসঙ্গিক প্রশ্ন চালিয়ে `distances` देखें — প্রাসঙ্গিকদের distance কম, অপ্রাসঙ্গিকদের বেশি। একটা threshold (যেমন 0.5) বসিয়ে দেখুন "I don't know" কখন trigger হয়।

**সোর্স:** [120D Day 17] + [ID Stage 3 — "Grounded answers: Saying 'I don't know'" (precursor, W10)]

---

### ২.৫ Metadata Filter — where, where_document

**কী শিখবেন:** Query-তে metadata ফিল্টার — vector search + scalar filter একসাথে:
```python
# where: structured metadata filter (MongoDB-স্টাইল operators)
results = collection.query(
    query_embeddings=[q_vec],
    n_results=5,
    where={"doc_id": "hr-leave-policy-2026"},                    # exact match
)

# একাধিক শর্ত — $and / $or
results = collection.query(
    query_embeddings=[q_vec],
    n_results=5,
    where={"$and": [
        {"section": "Annual Leave"},
        {"owner": "HR"},
    ]},
)

# range/comparison — $eq, $ne, $gt, $gte, $lt, $lte, $in, $nin
results = collection.query(
    query_embeddings=[q_vec], n_results=5,
    where={"page": {"$gte": 3, "$lte": 10}},
)

# where_document: text substring filter (full-text নয় — exact substring)
results = collection.query(
    query_embeddings=[q_vec], n_results=5,
    where_document={"$contains": "annual leave"},
)
```
**গুরুত্বপূর্ণ:**
- **`where` vector search-এর সাথে combined** — ChromaDB HNSW index-এর ওপর metadata filter প্রয়োগ করে। ঠিকভাবে ব্যবহারে filter করা সেট থেকেই top-k আসে।
- **`where_document` substring match** — tokenized/fuzzy নয়; বানান ভিন্ন হলে miss; "BM25/hybrid"-এর জন্য它不是 (সপ্তাহ ১০)।
- **`$in` — list:** `where={"doc_id": {"$in": ["doc1", "doc2"]}}` — multiple documents।

**কেন:** সপ্তাহ ৯-এর retrieval refinement; সপ্তাহ ১০-এর **access control at retrieval time** — "user-এর অনুমতি আছে এমন `access_level` filter" **prompt-এ নয়, retrieval-এ** (ID Stage 3: "Filter by user permissions at retrieval time, never in the prompt")। সপ্তাহ ১০-এর "incremental indexing/freshness" — `updated_at` filter; সপ্তাহ ১১-এর eval — "শুধু HR ডকুমেন্ট" সাবসেটে retrieval eval।

**যাচাই:** `doc_id` filter দিয়ে query করুন — শুধু সেই ডকুমেন্টের chunks আসে। `access_level` metadata যোগ করে filter — অ-অনুমতির chunks বাদ পড়ে কি না দেখুন। `where_document`-এ substring ভুল বানান দিয়ে দেখুন — miss (BM25-এর ضرورت — সপ্তাহ ১০)।

**সোর্স:** [ID Stage 3 — "Vector databases: Metadata filters"] + [ID Stage 3 — "Access control and freshness" (precursor, W10)] + [120D Day 17]

---

### ২.৬ Update, Delete, Collection Info (মৌলিক CRUD)

**কী শিখবেন:**
```python
# update — metadata/text বদলানো
collection.update(ids=["chunk1"], metadatas=[{"access_level": "hr_only"}])

# upsert — id থাকলে replace, না থাকলে add (নিরাপদ re-ingest)
collection.upsert(ids=[...], embeddings=[...], documents=[...], metadatas=[...])

# delete — id / where দিয়ে
collection.delete(ids=["chunk1"])
collection.delete(where={"doc_id": "old-policy"})            # পুরোনো ডকুমেন্টের সব chunks

# count, peek
collection.count()                                            # মোট chunks
collection.peek(limit=3)                                      # প্রথম কয়েকটা (debug)
collection.get(ids=["chunk1"])                                # নির্দিষ্ট id
```
**কেন:** সপ্তাহ ১০-এর **"incremental indexing and deleting outdated documents"** — নতুন ডকুমেন্ট add + পুরোনো `doc_id`-র সব chunks `delete(where={...})` → re-ingest; সপ্তাহ ৯-এর "ইনডেক্স আপডেট" — dev-এ re-ingest বারবার (upsert নিরাপদ)। **সতর্কতা:** `delete(where=...)` ভুল filter দিলে অনেক chunks মুছে যাবে — dev-এ test kolekshon-এ চালান, prod-এ backup নিয়ে।

**কেন:** সপ্তাহ ১০-এর freshness/incremental indexing; সপ্তাহ ১১-এর eval — "before/after" ডেটাসেট সংস্করণ (একই collection-এ version metadata দিয়ে); সপ্তাহ ১৭-এর "deleting outdated documents" (ID Stage 10) — lifecycle।

**যাচাই:** একটা doc-এর সব chunks `delete(where={"doc_id": ...})` দিয়ে মুছুন — `count()` কমল কি না। upsert দিয়ে একই id-তে নতুন text — পুরোনো replace হলো কি না। `peek`-এ metadata ঠিক আছে কি না।

**সোর্স:** [120D Day 17 — "ChromaDB Fundamentals"] + [ID Stage 3 — "Access control and freshness: Incremental indexing and deleting outdated documents" (precursor, W10)]

---

## গুচ্ছ ৩ — Basic Grounded RAG (Retrieve → Prompt → Answer + Citation)

### ৩.১ Retrieve → Build Prompt (Context Assembly)

**কী শিখবেন:** Retrieval-এর ফল (top-k chunks) + conversation history (সপ্তাহ ৩) + user প্রশ্ন — সব জমিয়ে prompt:
```python
def build_grounded_messages(question: str, retrieved: list[dict],
                            history: list[dict] | None = None) -> list[dict]:
    context = "\n\n".join(
        f"[{i+1}] ({chunk['metadata']['doc_id']}, "
        f"section={chunk['metadata'].get('section','')}, "
        f"page={chunk['metadata'].get('page','')})\n{chunk['text']}"
        for i, chunk in enumerate(retrieved)
    )
    system = (
        "You are an assistant that answers strictly from the provided context.\n"
        "Rules:\n"
        "- Use ONLY the context below to answer.\n"
        "- Cite sources inline as [1], [2], ... matching the context numbering.\n"
        "- If the context does not contain the answer, say exactly: "
        "'আমি এই তথ্য জানি না।'\n"
        "- Do not use outside knowledge.\n"
    )
    user = f"<context>\n{context}\n</context>\n\n<question>\n{question}\n</question>"
    messages = [{"role": "system", "content": system}]
    if history:
        messages.extend(history)          # W3/W7 থেকে — multi-turn conversation
    messages.append({"role": "user", "content": user})
    return messages
```
**গুরুত্বপূর্ণ:**
- **Tag করা (`<context>`, `<question>`)** — সপ্তাহ ৪-এর শিক্ষা: মডেল যেন "ডেটা" আর "প্রশ্ন" আলাদা করতে পারে; prompt injection-এর প্রথম স্তর (সপ্তাহ ১৪-এর deeper defence)।
- **Numbering `[1], [2], ...`** — citation সিস্টেমের ভিত্তি (৩.৩)।
- **Source metadata context-এ** — doc_id/section/page; মডেলকে "কোন chunk থেকে বলছে" জানতে দেয়; citation-এও লাগবে।
- **Conversation history** (W3): "আর তার মেয়াদ কত?" — আগের প্রশ্নের প্রসঙ্গ ধরে retrieval-ও করতে হয় (query rewriting — সপ্তাহ ১০-এর টপিক; এখন simple: শুধু history prompt-এ)।

**কেন:** সপ্তাহ ৪-এর prompt engineering (task/role/constraints, tags) এখানে retrieve-করা ডেটার জন্য; সপ্তাহ ৬-এর system prompt; সপ্তাহ ১০-এর "grounded answer prompts" (deeper — stricter rules, chunk рейтинг); সপ্তাহ ১১-এর "faithfulness" (উত্তর آیا শুধু retrieved text থেকে) — এই prompt-এর গুণেই। ID Stage 3: *"Prompts that use only retrieved text"*।

**যাচাই:** Retrieve করা chunk + প্রশ্ন — prompt তৈরি করুন; মডেলের উত্তর কি retrieved text-এর বাইরে গেছে (hallucination)? প্রতিটা দাবির পাশে citation `[n]` আছে? `history` যোগ করলে multi-turn কাজ করে (আগের প্রশ্নের রেফারেন্স ধরে)?

**সোর্স:** [ID Stage 3 — "Grounded answers": Prompts that use only retrieved text] + [W4 prompt engineering পুনঃপ্রয়োগ] + [W3 history পুনঃপ্রয়োগ]

---

### ৩.২ Grounded Answer — স্ট্রিক্ট নিয়ম

**কী শিখবেন:** "Grounded" মানে **উত্তর শুধু retrieved text-ভিত্তিক** — মডেলের নিজের জ্ঞান ব্যবহার বন্ধ। কঠিন নিয়ম:
- **"Use ONLY the context"** — স্পষ্টভাবে system prompt-এ।
- **"If the answer is not in the context, say I don't know"** — না বললে মডেল বানিয়ে দেবে (hallucination)।
- **"Do not infer beyond the context"** — অনুমান নয়।
- **Conflicting chunks:** দুই chunk পরস্পরবিরোধী হলে — "sources disagree" বলা ভালো (সপ্তাহ ১০-এর deeper)।
- **Temperature 0** — determinism (সপ্তাহ ৩-এর শিক্ষা); structured output চাইলে JSON schema (সপ্তাহ ৪)।

**যাচাই করার উপায়:**
- **Manual:** ১০টা প্রশ্ন — কতগুলোতে উত্তর được grounded (chunk থেকে উদ্ধৃত)?
- **Simple faithfulness check:** উত্তরের প্রতিটা দাবির জন্য — context-এ তার সমর্থন আছে কি না (ম্যানুয়াল বা LLM-as-judge — সপ্তাহ ১৭)।
- **Hallucination probe:** এমন প্রশ্ন যার উত্তর context-এ নেই — মডেল কি "I don't know" বলে, নাকি বানায়?

**কেন:** InterviewDuniya Stage 3-এর "Q15 Reducing hallucination" (পূর্ণ প্রশ্ন — সপ্তাহ ১০/১১); সপ্তাহ ১০-এর "Answers cite sources and refuse when nothing is found" (exit checklist); সপ্তাহ ১৭-এর "faithfulness and answer relevance (Ragas)" eval; সপ্তাহ ১৫-এর "structured output + validation" (JSON-এ `{answer, citations}`)। Grounded prompt-এর নিয়ম শক্ত না হলে retrieval ভালো হলেও উত্তর বানানো আসবে।

**যাচাই:** ১০টা প্রশ্ন চালান — ৫টা context-এর মধ্যে উত্তর আছে, ৫টা নেই। "নেই" প্রশ্নগুলোতে মডেল কি "জানি না" বলে? "আছে" প্রশ্নে মডেল কি context থেকে উত্তর দেয় (নিজের জ্ঞান থেকে নয়)? — ম্যানুয়াল চেক করুন; `metrics.md`-এ।

**সোর্স:** [ID Stage 3 — "Grounded answers": Prompts that use only retrieved text] + [ID Stage 3 — "Q15 Reducing hallucination" (precursor, W10/W11)]

---

### ৩.৩ Basic Citation — Source Attribution

**কী শিখবেন:** **Citation** = উত্তরের প্রতিটা দাবির পাশে উৎস (`[1]`, `[2]` — prompt-এর numbering অনুযায়ী)। দুই স্তর:
1. **Inline citation (মডেল করে):** prompt-এ বলুন "প্রতিটা দাবির পাশে `[n]` দাও — context-এর numbering অনুযায়ী"।
2. **Source mapping (আপনার কোড করে):** মডেলের `[1]` → retrieved[0]-র metadata (doc_id, title, section, page) — ব্যবহারকারীর জন্য।

```python
def format_citations(reply: str, retrieved: list[dict]) -> tuple[str, list[dict]]:
    import re
    cited_indices = {int(m) - 1 for m in re.findall(r"\[(\d+)\]", reply)}
    sources = [
        {"ref": i + 1,
         "doc_id": retrieved[i]["metadata"]["doc_id"],
         "title": retrieved[i]["metadata"].get("title"),
         "section": retrieved[i]["metadata"].get("section"),
         "page": retrieved[i]["metadata"].get("page"),
         "source_path": retrieved[i]["metadata"].get("source_path")}
        for i in sorted(cited_indices)
        if 0 <= i < len(retrieved)
    ]
    return reply, sources
```
**সতর্কতা:**
- **মডেল ভুল `[n]` দিতে পারে** — prompt-এ থাকা "বৈধ n: 1..5" — validation করুন (`if 0 <= i < len(retrieved)`); বাইরে হলে drop/warn।
- **Uncited claims:** উত্তরের দাবি যার পাশে `[n]` নেই — সন্দেহজনক (hallucination probe)।
- **Structured citation (ঐচ্ছিক, deeper):** JSON mode দিয়ে `{"answer": "...", "citations": [{"n": 1, "doc_id": "...", "page": 3}]}` — Pydantic validate (সপ্তাহ ৪-এর পুনঃপ্রয়োগ); parsing সহজ, hallucinated `n` ধরা যায়।

**কেন:** InterviewDuniya Stage 3: *"Answers cite sources..."*; *"Citations back to sources"*; সপ্তাহ ১০-এর deeper citations (multi-source, conflicting); সপ্তাহ ১১-এর faithfulness eval (উত্তর آیا retrieved থেকে); সপ্তাহ ১৭-এর "traces answer what happened" — citation-এ উৎস স্পষ্ট। Recruiter demo-তে সোর্স দেখানো — biggest UX win।

**যাচাই:** retrieve করা ৩টা chunk + প্রশ্ন → মডেল `[1]`, `[2]` cite করল? `format_citations` — `[1]` → doc_id/section/page mapping সঠিক? hallucinated `[7]` (মোট ৫টা chunk) দিলে drop হয়? - ২০টা প্রশ্নে citation হার মাপুন (`metrics.md`)।

**সোর্স:** [ID Stage 3 — "Grounded answers": Citations back to sources] + [ID Stage 9 — "Faithfulness" (precursor, W11)]

---

### ৩.৪ "I don't know" — Basic Refusal

**কী শিখবেন:** **দুই স্তরে "জানি না"**:
1. **Prompt-স্তর:** system prompt-এ "If the context does not contain the answer, say `আমি এই তথ্য জানি না।`" — মডেল নিজেই refuse করে।
2. **Retrieval-স্তর (threshold):** সব top-k chunk-এর distance একটা threshold-এর বেশি হলে **retrieval-ই ফেরত দেয় "প্রাসঙ্গিক কিছু পাওয়া যায়নি"** — মডেলকে ডাকারও দরকার নেই (বা ডেকে prompt-এ শুধু "no relevant context" দেখিয়ে "জানি না" বলানো)।

```python
def retrieve_and_answer(question: str, top_k: int = 5, max_distance: float = 0.5):
    q_vec = embed_text(question)
    res = collection.query(query_embeddings=[q_vec], n_results=top_k)
    dists = res["distances"][0]
    if not dists or min(dists) > max_distance:
        return {"answer": "আমি এই তথ্য জানি না।", "sources": [], "reason": "no relevant context"}
    retrieved = [
        {"text": res["documents"][0][i], "metadata": res["metadatas"][0][i],
         "distance": dists[i]}
        for i in range(len(dists))
    ]
    messages = build_grounded_messages(question, retrieved)
    reply = call_llm(messages, temperature=0)      # W3/W4
    reply, sources = format_citations(reply, retrieved)
    return {"answer": reply, "sources": sources}
```
**গুরুত্বপূর্ণ:**
- **Threshold empirикаল** — সপ্তাহ ১০-১১-এর eval দিয়ে ঠিক করুন (0.3? 0.5?); ভুল threshold = "সবকিছুতে জানি না" বা "কিছুতেই জানি না না"।
- **দুই স্তর একসাথে:** retrieval threshold (retrieval-এর দোষ) + prompt refusal (মডেলের দোষ) — coverage বাড়ে।
- **"না" মানে honest না —** retrieval ভালো হলে আরো উত্তর আসবে; threshold টিউনিং পরের সপ্তাহের কাজ।

**কেন:** InterviewDuniya Stage 3: *"Answers cite sources and refuse when nothing is found"* — সপ্তাহ ৯-এর সবচেয়ে সরাসরি exit checklist টিক; সপ্তাহ ১০-এর "Saying 'I don't know' when nothing relevant is found" (deeper); সপ্তাহ ১১-এর eval-এ "no-answer" কেস (precision); সপ্তাহ ১৭-এর "escalation rate" — কতবার agent "জানি না" বলে escalate করে।

**যাচাই:** ১০টা প্রশ্ন — যেখানে উত্তর ডকুমেন্টে নেই (৫টা) → "জানি না" আসে? যেখানে আছে (৫টা) → উত্তর + citation? Confusion: উচ্চ distance (0.8) কিন্তু উত্তর আছে — threshold-এর প্রভাব দেখুন। `metrics.md`-এ: no-answer detection precision/recall।

**সোর্স:** [ID Stage 3 — "Grounded answers": Saying 'I don't know' when nothing relevant is found] + [ID Stage 3 exit checklist]

---

### ৩.৫ Context Window Budget (top-k + chunk size + history)

**কী শিখবেন:** Prompt-এর প্রতিটা অংশ context window খায় — **token বাজেট** ভাগ করুন:
```
context_window (e.g., 128k for gpt-4o-mini? না, gpt-4o-mini 128k; ছোট মডেলে 8k–16k)
= system_prompt + retrieved_chunks + conversation_history + user_question + max_output_tokens
```
**সাধারণ বাজেট (ছোট মডেলে, ৮k–১৬k):**
- system prompt: ~২০০ token
- user question: ~৫০–২০০ token
- conversation history (W3-এর trim): ~১০০০–২০০০ token
- retrieved chunks (৫টা × ৫০০ token = ২৫০০ token): এক-তৃতীয়াংশ
- max_output_tokens: ~৫০০–১০০০ token
- **slack:** বাকিটা (বড় chunk/extra top-k-র জন্য)

**গণনা:**
```python
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")     # W3 থেকে

def estimate_prompt_tokens(messages: list[dict]) -> int:
    return sum(len(enc.encode(m["content"])) for m in messages) + 10 * len(messages)

def fit_budget(messages, max_total: int = 12000):
    # system কখনো বাদ নয়; history-র পুরোনো অংশ কেটে দাও (W3 trim)
    # retrieved chunk বেশি হলে শেষের (কম distance) রাখো
    ...
```
**কৌশল:**
- **top-k টিউন:** ৩ না ৫ না ১০ — evал দিয়ে (সপ্তাহ ১১); বেশি top-k = বেশি context = বেশি খরচ + মডেল confused (lost in the middle — সপ্তাহ ১১)।
- **Chunk size:** ছোট = নির্ভুল match, কম context; বড় = বেশি প্রসঙ্গ, বেশি token; parent-child (সপ্তাহ ১০/১১-এ deeper)।
- **History trim/summarize** (সপ্তাহ ৩-এর পুনঃপ্রয়োগ): multi-turn-এ পুরোনো history বাদ; শুধু শেষ ২–৩ turn।
- **Prompt caching:** সপ্তাহ ১৯-এর cost-cutting — একই system prompt বারবার → provider-এর prompt cache সস্তা।

**কেন:** সপ্তাহ ১০-এর context engineering (ID Stage 4: "Choosing what goes into the context window"); সপ্তাহ ১১-এর eval-এ "steps, latency, cost per successful task"; সপ্তাহ ১৭-এর "cost per successful task" — input token বাড়লে দাম বাড়ে; সপ্তাহ ১৯-এর "cut cost by 30%+ using caching/routing"। Context বাজেট না জানলে retrieval ভালোও হতে পারে, কিন্তু bill/error বাড়বে।

**যাচাই:** prompt-এর token হিসাব করুন — budget-এর কত %? top-k ১০ → ৩ কমিয়ে দেখুন (bill/context/latency কমে?)। multi-turn-এ history যোগ করে দেখুন কত token বাড়ে (trim-এর প্রয়োজন নিশ্চিত)। `metrics.md`-এ প্রতি call-এর in_tok লগ (সপ্তাহ ৩-এর পুনঃপ্রয়োগ)।

**সোর্স:** [W3 token/cost পুনঃপ্রয়োগ] + [ID Stage 4 — "Context engineering" (precursor, W12)] + [ID Stage 14 — "Cost per successful task" (precursor)]

---

## সপ্তাহ ৯-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** সপ্তাহ ৮-এর `data/chunks.jsonl`-কে ChromaDB-তে ঢুকিয়ে একটা **Basic RAG CLI** — retrieval + metadata filter + grounded answer + citation + basic "I don't know"।

**কাঠামো:**
```
agent-learning-journey/week09-rag-basic/
├── rag/
│   ├── __init__.py
│   ├── vectorstore.py         # ChromaDB PersistentClient, collection setup, add from chunks.jsonl
│   ├── retriever.py           # query_embeddings, top_k, where filter, distance threshold
│   ├── prompt.py              # build_grounded_messages (W4 পুনঃপ্রয়োগ + citations numbering)
│   ├── answer.py              # retrieve → prompt → LLM → format_citations; I don't know logic
│   └── cli.py                 # python -m rag.cli "প্রশ্ন" [--doc-id ...] [--top-k 5] [--max-distance 0.5]
├── ingest/                    # সপ্তাহ ৮ থেকে (chunk → embed → chunks.jsonl)
│   └── ... (W8 থেকে কপি/রিফারেন্স)
├── data/
│   ├── chunks.jsonl           # W8 থেকে
│   └── chroma/                # ChromaDB persistent storage (gitignore)
├── scripts/
│   ├── load_chroma.py         # chunks.jsonl → collection.add (batch); idempotent
│   └── probe_queries.py       # 10 known-answer + 10 no-answer প্রশ্ন → results লগ
├── experiments/
│   ├── similarity_compare.py  # query_embeddings vs query_texts — distance পার্থক্য
│   ├── filter_demo.py         # where filter: doc_id, access_level
│   ├── threshold_sweep.py     # max_distance 0.3/0.5/0.7 — no-answer trigger হার
│   └── delete_demo.py         # delete(where=doc_id) → count কমে
├── tests/
│   ├── conftest.py            # temp ChromaDB path fixture; fake_llm (W7 থেকে)
│   ├── test_vectorstore.py    # add/count/idempotent; id uniqueness
│   ├── test_retriever.py      # top-k, where filter, distance threshold
│   ├── test_prompt.py         # numbering, tags, history inclusion
│   ├── test_citations.py      # format_citations: valid n, hallucinated n drop
│   └── test_answer.py         # grounded answer (mock LLM), I don't know path
├── README.md                  # architecture (Mermaid); query examples; limitations
├── demo.md
├── bugs.md
├── metrics.md                 # cost logging + retrieval hit (recall@5 rough)
├── requirements.txt
├── .env.example
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **Working RAG:** সপ্তাহ ৮-এর ingest-prep → সপ্তাহ ৯-এর retrieval + grounded answer → একটা end-to-end "প্রশ্ন করো, সোর্স সহ উত্তর পাও" CLI।
2. **InterviewDuniya Stage 3 exit checklist-এর দুটো সরাসরি টিক (আংশিক/পুরো):**
   - *"Answers cite sources and refuse when nothing is found"* ✓ (basic version)
   - *(বাকি তিনটা: "Hybrid search + reranker", "50-question test set recall@5/faithfulness", "Users only see documents they are allowed to see" — সপ্তাহ ১০–১১)*
   - *"Ingestion pipeline that handles PDFs with tables"* — সপ্তাহ ৮-এ করা (এখানে পুনঃব্যবহার)
3. **সপ্তাহ ১০-এর foundation:** hybrid/rerank/access-control/freshness/GraphRAG/eval — সব এই বেসিক pipeline-এর ওপর বসবে। `test_answer.py`-তে "I don't know" path ও citation টেস্ট থাকা মানে সপ্তাহ ১০-এ eval যোগ করা সহজ।
4. **Demo:** `python -m rag.cli "বার্ষিক ছুটির নিয়ম কী?"` → উত্তর + `[HR Leave Policy, Annual Leave, p.3]`; "কোম্পানির IPO দাম কত?" → "আমি এই তথ্য জানি না।" — ৩ মিনিট।

**বোনাস (ঐচ্ছিক):**
- `rag/api.py` — সপ্তাহ ৭-এর FastAPI-তে `POST /rag/query` endpoint (Pydantic schema, DI; SSE streaming — ঐচ্ছিক)
- `rag/chainlit_ui.py` বা সাধারণ HTML/CLI streaming — সপ্তাহ ১৪-এর precursor
- `scripts/compare_pgvector.py` — একই chunks PostgreSQL+pgvector-এ (W8-এর DB-তে) — "pgvector কখন যথেষ্ট" নিজের চোখে

---

## ৫টা রিচুয়াল — সপ্তাহ ৯-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week09-rag-basic/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 9: Basic RAG — ChromaDB collection, retrieval (query_embeddings + metadata filter), grounded answer + citations + I don't know threshold"।
- `week01`–`week08` অক্ষত।
- README-এ **Mermaid diagram**: `question → embed (W8) → ChromaDB query (top-k, where) → threshold? → no: I don't know / yes: build prompt (context + history) → LLM → format citations → answer`।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই RAG-এ বাস্তব ফাঁদ):**
1. **Embedding consistency ভাঙা:** ingestion-এ `text-embedding-3-small`, query-তে `query_texts` (ChromaDB-র ডিফল্ট — ভিন্ন মডেল) — দেখুন distance/score ভুল আসে, top-k ভুল chunks, "সঠিক ডকুমেন্ট" retrieve হয় না।
2. **Citation index ভুল/out-of-range:** `format_citations`-এ range check (`0 <= i < len(retrieved)`) সরিয়ে দিন — mock LLM `[7]` (মোট ৫টা chunk) cite করলে crash (IndexError) বা ভুল source mapping।

`bugs.md`:
```
## Bug 13 — [তারিখ]
কী ভেঙেছিল: query-তে ChromaDB-র ডিফল্ট embedding (query_texts) ব্যবহার — ingestion-এর text-embedding-3-small-এর সাথে মেলেনি
কীভাবে ধরলাম: একই প্রশ্নে top-5 চunks অপ্রাসঙ্গিক; distance সব ~0.9+; query_embeddings দিয়ে চালালে ~0.2
কীভাবে ঠিক করলাম: query_embeddings=[embed_text(question)] (একই W8 মডেল)
শিক্ষা: embedding consistency — ingestion আর query একই মডেল; query_texts 편리 কিন্তু خطر

## Bug 14 — [তারিখ]
কী ভেঙেছিল: format_citations-এ `0 <= i < len(retrieved)` range check নেই
কীভাবে ধরলাম: mock LLM "[7]" cite করল (5 chunks) — IndexError / ভুল metadata mapping
কীভাবে ঠিক করলাম: range check + warn; out-of-range drop
শিক্ষা: LLM hallucinated citation index দিতে পারে — validate না করলে user-কে ভুল সোর্স
```

**বাইসাপ্তাহিক:** একটা open-source RAG রিপোতে (chroma, llamaindex, langchain-এ RAG) issue/PR পড়ুন — embedding consistency/citation/threshold সংক্রান্ত হলে ভালো।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**official চলছে**)
- **Retrieval:** ২০টা প্রশ্ন ১০ বার → গড়/প৯৫ latency (embedding API + ChromaDB query + LLM); top-k বদলে (3/5/10) latency ও **cost**।
- **Embedding:** ১০০ chunk embed → gড় latency, cost, rate limit; বনাম batch (100 এক call-এ) — baseline।
- **Threshold sweep:** `max_distance` 0.3 / 0.5 / 0.7 — ২০ প্রশ্নে (১০ known-answer + ১০ no-answer) কতগুলো "জানি না" (false positive = সঠিক প্রশ্নে "জানি না", false negative = অপ্রাসঙ্গিক প্রশ্নে উত্তর) — `metrics.md`-এ টেবিল।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**অষ্টম cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "RAG correctness (embedding consistency ingestion vs query), citation validation (out-of-range, uncited claims), retrieval quality (threshold, top-k, filter), prompt design (grounding rules, injection via context tag), test coverage — এই ৫-এ `rag/` কোড review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (ChromaDB/embedding consistency/citation নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note
`demo.md` (৩–৫ লাইন):
```
# Week 9 — Basic RAG (ChromaDB + Grounded Answer + Citations)
কী করে: W8 chunks.jsonl → ChromaDB collection → query (embedding + where filter) → threshold → grounded prompt (+history) → LLM → answer with [n] citations; no relevant → "জানি না"
কীভাবে চালাবে: python scripts/load_chroma.py ; python -m rag.cli "বার্ষিক ছুটির নিয়ম কী?" --top-k 5 --max-distance 0.5
কী ভাঙা: hybrid (BM25) নেই — শব্দ-ভিত্তিক মিস; rerank নেই; access control per-user নেই; threshold hard-coded (eval দিয়ে টিউন হয়নি); top-k/chunk size টিউন হয়নি
পরের ধাপ: Week 10 — hybrid search (BM25+dense), reranking, query rewriting, access control (filter at retrieval), incremental indexing/freshness, GraphRAG; Week 11 — retrieval eval (golden set, recall@k, MRR, faithfulness)
```
স্ক্রিন রেকর্ডিং এখনো নয় (সপ্তাহ ১০ থেকে)।

---

## সপ্তাহ ৯-এর exit gate

সপ্তাহ ১০-এ (advanced retrieval) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. Vector DB কেন SQLite `LIKE`-এর চেয়ে ভালো — semantic gap কী?
2. HNSW কী (concept)? "Approximate" মানে কী? M/ef_search বদলালে কী বদলায়?
3. Milvus, Qdrant, pgvector, Pinecone, OpenSearch — কখন কোনটা? PostgreSQL+pgvector কখন যথেষ্ট?
4. Cosine similarity আর L2 distance — কোনটা কখন? ChromaDB `hnsw:space: cosine`-এ distance কী (0 = কী, 2 = কী)?
5. `query_embeddings` আর `query_texts`-এর পার্থক্য — কোনটা নিরাপদ, কেন?
6. Ingestion-এ আর query-তে ভিন্ন embedding মডেল হলে কী হয়? (দুটো symptom বলুন)
7. ChromaDB-তে metadata filter (`where`) কীভাবে vector search-এর সাথে কাজ করে? `access_level` filter কেন retrieval-এ, prompt-এ নয়?
8. `upsert` আর `add`-এর পার্থক্য। `delete(where={"doc_id": ...})` কেন incremental indexing-এর জন্য দরকার?
9. Grounded prompt-এর ৩টা নিয়ম কী? Tag (`<context>`) কেন?
10. Citation: `[n]` numbering কীভাবে তৈরি? `format_citations`-এ range check না করলে কী হয়?
11. "I don't know" দুই স্তরে (prompt + retrieval threshold) — কেন দুটোই দরকার?
12. Context window বাজেট — top-k/chunk size/history/max_output — কোনটা বাড়ালে কী ক্ষতি?
13. threshold 0.5 কীভাবে ঠিক করবেন — "hard-code" নয় কেন? False positive/negative মানে কী?

**১৩-এর মধ্যে ৯টা পারলে** সপ্তাহ ১০-এ যান। কম হলে — বিশেষত **প্রশ্ন ৫, ৬, ৭, ১০, ১১** — আবার দেখে নিন, কারণ সপ্তাহ ১০-এর hybrid search (৫ — embedding consistency), access control at retrieval (৭), citations deeper (১০), "I don't know" eval (১১) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Why vector DB (semantic vs lexical gap) | ID Stage 3 "Vector databases" | 120D Day 17, IND |
| HNSW ও ANN index | ID Stage 3 "Vector databases": How an index works | 120D Day 17 |
| Vector DB options (Milvus/Qdrant/pgvector/Pinecone/OpenSearch) | ID Stage 3 "Vector databases" | ID Stage 11 self-host (precursor) |
| When PostgreSQL+pgvector is enough | ID Stage 3 "Vector databases" | ID Stage 16 data platform (precursor) |
| Distance metric (cosine/L2/ip) ও score অর্থ | ID Stage 3 "Embeddings: similarity search" (পুনঃপ্রয়োগ) | 120D Day 17 |
| ChromaDB persistent collection | 120D Day 17 "ChromaDB Fundamentals" | ID Stage 3 "Vector databases" |
| ChromaDB add (ids, embeddings, documents, metadatas) | 120D Day 17 | ID Stage 3 |
| ChromaDB query (embeddings/texts, n_results) | 120D Day 17 | ID Stage 3 |
| Distance vs similarity বোঝা | 120D Day 17 | ID Stage 3 grounded answers (precursor) |
| Metadata filter (`where`, `where_document`) | ID Stage 3 "Vector databases: Metadata filters" | ID Stage 3 "Access control and freshness" (precursor), 120D Day 17 |
| Update/delete/upsert, collection info | 120D Day 17 | ID Stage 3 "Incremental indexing/deleting outdated" (precursor) |
| Retrieve → prompt assembly (tags, numbering, history) | ID Stage 3 "Grounded answers: Prompts that use only retrieved text" | W3 history পুনঃপ্রয়োগ, W4 prompt engineering পুনঃপ্রয়োগ |
| Grounded answer rules (only context, no outside) | ID Stage 3 "Grounded answers" | ID Stage 3 "Q15 Reducing hallucination" (precursor) |
| Basic citation (inline `[n]`, source mapping) | ID Stage 3 "Grounded answers: Citations back to sources" | ID Stage 9 "Faithfulness" (precursor) |
| "I don't know" (prompt + retrieval threshold) | ID Stage 3 "Grounded answers: Saying 'I don't know'..." | ID Stage 3 exit checklist |
| Context window budget (top-k + chunk + history) | W3 token/cost পুনঃপ্রয়োগ | ID Stage 4 "Context engineering" (precursor), ID Stage 14 "Cost per successful task" (precursor) |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) embedding consistency — ingestion আর query একই মডেল, `query_embeddings` নিরাপদ; distance/similarity-র অর্থ (কম distance = কাছাকাছি, `1 - cosine`); (২) metadata filter (`where`) retrieval-এ — `doc_id`/`access_level` filter; `delete(where=...)`/`upsert` (incremental indexing-এর ভিত্তি); (৩) grounded prompt + citation validation — `[n]` numbering, range check, "জানি না" দুই স্তরে (prompt + threshold)। বাকি সব (hybrid search, rerank, query rewriting, access control full, freshness, GraphRAG, eval) সপ্তাহ ১০–১১-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ১০-এর advanced retrieval, সপ্তাহ ১১-এর retrieval evaluation-এর ভিত্তি। আর **exit gate-এর ৫, ৬, ৭, ১০, ১১ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ১০-এ যাবেন না।
