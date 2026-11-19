হ্যাঁ—এখন আমি **RAG-কে আগের vector database ব্যাখ্যার মতোই** বুঝাব: প্রথমে একটি পূর্ণ visual workflow, তারপর প্রতিটি internal step, এবং শেষে vector database-এর সাথে এর সংযোগ। RAG-এর পূর্ণরূপ **Retrieval-Augmented Generation**; এর মূল কাজ হলো LLM-কে উত্তর দেওয়ার আগে আপনার নিজের data থেকে relevant context খুঁজে দেওয়া। [learn.microsoft](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/rag)

## সবচেয়ে সহজ সংজ্ঞা

**RAG = Retrieval + Augmentation + Generation**

```text
Retrieval    = আপনার data থেকে relevant text খোঁজা
Augmentation = সেই text-কে user question-এর সাথে যোগ করা
Generation   = LLM সেই context পড়ে final answer লেখা
```

সহজ কথায়: **LLM সব উত্তর নিজের মাথা থেকে বানায় না; আগে আপনার documents থেকে relevant অংশ খুঁজে নেয়, তারপর সেই তথ্য দেখে উত্তর লেখে।** [learn.microsoft](https://www.learn.microsoft.com/en-us/training/modules/retrieval-augmented-generation-azure-databricks/2-workflow)

## পুরো RAG Workflow

```text
                         ┌──────────────────────────────┐
                         │        YOUR KNOWLEDGE         │
                         │  PDF, notes, website, manual, │
                         │  company policy, code docs    │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │       1. DATA LOADING         │
                         │  Read PDF / text / web page   │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │       2. TEXT CLEANING        │
                         │  Remove noise, normalize text │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │        3. CHUNKING            │
                         │  Break long document into     │
                         │  small meaningful pieces      │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │       4. METADATA CREATION    │
                         │  source, page, title, date,   │
                         │  document type, section       │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │      5. TOKENIZATION          │
                         │  Each chunk → tokens          │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │     6. EMBEDDING MODEL        │
                         │  Tokens → embedding vector    │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │      7. VECTOR DATABASE       │
                         │  Store chunk + vector +       │
                         │  metadata + ID + index        │
                         └──────────────────────────────┘


                         ═══════ USER ASKS A QUESTION ═══════


                         ┌──────────────────────────────┐
                         │      USER QUESTION             │
                         │ “What is our vacation policy?” │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │      8. QUERY TOKENIZATION     │
                         │  Question → tokens             │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │   9. QUERY EMBEDDING           │
                         │  Same model → query vector     │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │   10. RETRIEVAL                │
                         │  Vector DB finds top-k chunks  │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │  11. OPTIONAL RERANKING        │
                         │  Reorder best chunks           │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │      12. PROMPT BUILDING       │
                         │  System instruction +          │
                         │  retrieved context + question  │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │      13. LLM GENERATION        │
                         │  LLM reads context and writes  │
                         │  final answer                  │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌──────────────────────────────┐
                         │      14. FINAL ANSWER          │
                         │  “According to the policy…”    │
                         └──────────────────────────────┘
```

এখানে আপনার আগে শেখা vector database মূলত **Step 7 এবং Step 10-এ** কাজ করে: এটি chunk-এর embedding store করে এবং user question-এর জন্য সবচেয়ে relevant chunk খুঁজে দেয়। [anthropic](https://www.anthropic.com/research/contextual-retrieval)

## RAG-এর দুইটি Phase

RAG-এ দুটি আলাদা phase আছে:

| Phase | কখন চলে | কাজ |
|---|---|---|
| **Indexing / Ingestion phase** | একবার, বা data update হলে | Documents পড়া, chunk করা, embedding বানানো, vector DB-তে রাখা |
| **Query / Runtime phase** | প্রতিবার user প্রশ্ন করলে | Query embed করা, relevant chunks খোঁজা, LLM-কে context দেওয়া, answer তৈরি করা |

আপনার আগের vector database exercise-এ আমরা মূলত **indexing + retrieval** শিখেছি। RAG-এ তার সাথে **LLM generation** যোগ হয়েছে। [learn.microsoft](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/rag)

## Phase 1: Knowledge Base তৈরি

ধরুন আপনার কাছে একটি PDF আছে:

```text
Company_Employee_Handbook.pdf
```

এর ভেতরে একটি section আছে:

```text
Employees receive 20 days of paid annual leave.
Leave requests must be submitted at least 7 days in advance.
Unused annual leave can be carried forward for up to 3 months.
```

এখন আমরা দেখি এই PDF কীভাবে RAG system-এর knowledge base হয়।

### Step 1: Data Loading

প্রথমে application PDF-টি পড়ে এবং text extract করে।

```text
PDF file
   ↓
Text extraction
   ↓
Raw text
```

উদাহরণ:

```text
Employees receive 20 days of paid annual leave.
Leave requests must be submitted at least 7 days in advance.
Unused annual leave can be carried forward for up to 3 months.
```

এখানে PDF থেকে text বের করা হয়েছে, কিন্তু এখনো chunk, embedding, বা vector database-এ কিছুই যায়নি। [developers.openai](https://developers.openai.com/cookbook/examples/evaluation/evaluate_rag_with_llamaindex)

### Step 2: Text Cleaning

Raw text-এ অনেক সময় unnecessary জিনিস থাকে:

- Page number
- Header/footer
- Extra spaces
- Broken lines
- HTML tags
- Duplicate text

তাই system text clean করে।

```text
Before cleaning:
“  Employees receive 20 days \n of paid annual leave.  Page 12  ”

After cleaning:
“Employees receive 20 days of paid annual leave.”
```

এই ধাপের লক্ষ্য: embedding model যেন noise-এর বদলে আসল meaning শিখতে পারে।

### Step 3: Chunking

এটি RAG-এর অন্যতম গুরুত্বপূর্ণ step।

LLM-এর context window সীমিত, এবং বড় document সরাসরি embedding করলে meaning ঘোলাটে হতে পারে। তাই বড় document-কে ছোট ছোট meaningful অংশে ভাগ করা হয়; এগুলোকে **chunk** বলে। [learn.microsoft](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/rag)

উদাহরণ:

```text
Chunk 1:
“Employees receive 20 days of paid annual leave.”

Chunk 2:
“Leave requests must be submitted at least 7 days in advance.”

Chunk 3:
“Unused annual leave can be carried forward for up to 3 months.”
```

Chunking কেন দরকার?

- ছোট chunk-এর meaning বেশি focused থাকে
- Retrieval বেশি accurate হয়
- LLM-এর prompt-এ প্রয়োজনীয় context পাঠানো সহজ হয়
- একটি বড় PDF-এর সব text একসাথে পাঠানোর দরকার পড়ে না

সাধারণত একটি chunk কয়েকশ token হয়; অনেক implementation-এ 300–800 token range ব্যবহার করা হয়, তবে সঠিক size data ও use case-এর উপর নির্ভর করে। [anthropic](https://www.anthropic.com/research/contextual-retrieval)

### Step 4: Overlap যোগ করা

কখনও কখনও একটি তথ্য দুই chunk-এর মাঝে ভেঙে যেতে পারে। তাই পাশাপাশি chunk-এর মধ্যে কিছু অংশ overlap রাখা হয়।

```text
Chunk 1:
“Employees receive 20 days of paid annual leave.
Leave requests must be submitted at least 7 days in advance.”

Chunk 2:
“Leave requests must be submitted at least 7 days in advance.
Unused annual leave can be carried forward for up to 3 months.”
```

এখানে দ্বিতীয় sentence দুটি chunk-এই আছে। এটাই overlap।

এর সুবিধা: কোনো তথ্য chunk boundary-তে কেটে গেলেও retrieval-এর সময় হারিয়ে যায় না। [anthropic](https://www.anthropic.com/research/contextual-retrieval)

### Step 5: Metadata তৈরি

প্রতিটি chunk-এর সাথে metadata রাখা হয়।

```python
{
    "source": "Company_Employee_Handbook.pdf",
    "page": 12,
    "section": "Leave Policy",
    "chunk_id": "handbook_chunk_014",
    "document_type": "policy"
}
```

Metadata কেন দরকার?

- User-কে source citation দেওয়া যায়
- নির্দিষ্ট department, date, document type অনুযায়ী filter করা যায়
- ভুল result debug করা সহজ হয়
- একই শব্দ একাধিক document-এ থাকলে সঠিক source আলাদা করা যায়

RAG-এ metadata রাখা গুরুত্বপূর্ণ, বিশেষত citation ও filtered retrieval-এর জন্য। [learn.microsoft](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/rag)

## Phase 2: Chunk থেকে Vector

এখন প্রতিটি chunk-কে embedding-এ রূপান্তর করতে হবে।

### Step 6: Tokenization

ধরুন এই chunk-টি নিচ্ছেন:

```text
Employees receive 20 days of paid annual leave.
```

Embedding model এটিকে প্রথমে token-এ ভাগ করে।

```text
["Employees", " receive", " 20", " days", " of", " paid", " annual", " leave", "."]
```

আসল token ভিন্ন হতে পারে, কারণ tokenization model-এর vocabulary ও tokenizer rule-এর উপর নির্ভর করে। কিন্তু মূল কাজ একই: **text-কে model-readable ছোট unit-এ ভাগ করা।** [anthropic](https://www.anthropic.com/research/contextual-retrieval)

### Step 7: Token IDs

প্রতিটি token-এর একটি numeric ID থাকে:

```text
"Employees"  → 4821
" receive"   → 112
" 20"        → 834
" days"      → 412
" of"        → 19
" paid"      → 726
" annual"    → 918
" leave"     → 504
"."          → 5
```

তাই model-এর ভেতরে input:

```text
[4821, 112, 834, 412, 19, 726, 918, 504, 5]
```

এটি এখনো embedding নয়; এটি model-এর ভেতরের token ID sequence।

### Step 8: Embedding Creation

Embedding model এই token IDs process করে একটি fixed-length vector বানায়।

ধরুন model 1,536-dimensional embedding দেয়:

```text
[
  0.024, -0.091, 0.407, 0.003, -0.312,
  0.648, 0.121, -0.425, 0.079, 0.917,
  ...
]
```

মোট 1,536টি number।

এই vector-টি chunk-এর meaning represent করে। যেমন এই chunk-এর মূল বিষয়: annual leave, 20 days, paid leave। 

### Step 9: Vector Database-এ Storage

এখন প্রতিটি chunk-এর জন্য একটি complete record তৈরি হয়:

```text
ID: handbook_chunk_014

Document:
“Employees receive 20 days of paid annual leave.”

Metadata:
{
  "source": "Company_Employee_Handbook.pdf",
  "page": 12,
  "section": "Leave Policy"
}

Embedding:
[0.024, -0.091, 0.407, ..., 0.917]
```

এই record-টি vector database-এ ঢুকে যায়।

Vector database শুধু vector রাখে না; এটি original chunk text, metadata, ID এবং দ্রুত search-এর জন্য index-ও রাখে। [anthropic](https://www.anthropic.com/research/contextual-retrieval)

## Phase 3: User Question

এখন user জিজ্ঞেস করল:

```text
How many vacation days do I get?
```

লক্ষ্য করুন: user “annual leave” বলেনি, “20 days” বলেনি। কিন্তু meaning কাছাকাছি—vacation, leave, days।

### Step 10: Query Tokenization

User question-কেও token-এ ভাগ করা হয়:

```text
“How many vacation days do I get?”
```

→

```text
["How", " many", " vacation", " days", " do", " I", " get", "?"]
```

আসল token ভিন্ন হতে পারে, কিন্তু process একই।

### Step 11: Query Embedding

**একই embedding model** দিয়ে query-র embedding তৈরি হয়:

```text
[
  0.019, -0.088, 0.402, 0.006, -0.301,
  0.635, 0.128, -0.414, 0.082, 0.905,
  ...
]
```

গুরুত্বপূর্ণ: document chunk এবং user query—দুটোই একই embedding model দিয়ে তৈরি হতে হবে। নাহলে তারা একই vector space-এ থাকবে না এবং comparison meaningful হবে না। [learn.microsoft](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/rag)

## Phase 4: Retrieval

এটিই RAG-এর **R**—Retrieval।

### Step 12: Vector Database Query

Vector database query embedding-এর সাথে সব stored chunk embedding তুলনা করে।

```text
Query embedding
        ↓
Compare with chunk_001 embedding
Compare with chunk_002 embedding
Compare with chunk_003 embedding
...
Compare with chunk_500 embedding
        ↓
Find closest chunks
```

ধরুন result এভাবে আসল:

```text
chunk_014 → distance 0.06
chunk_015 → distance 0.12
chunk_022 → distance 0.58
chunk_031 → distance 0.79
```

এখানে `chunk_014` সবচেয়ে কাছাকাছি, তাই এটি সবচেয়ে relevant।

### Step 13: Top-k Selection

আপনি যদি `top_k=3` দেন, তাহলে system প্রথম ৩টি chunk নেবে:

```text
1. chunk_014 → “Employees receive 20 days of paid annual leave.”
2. chunk_015 → “Leave requests must be submitted at least 7 days in advance.”
3. chunk_022 → “Unused annual leave can be carried forward for up to 3 months.”
```

এই ৩টি chunk-ই LLM-কে দেওয়া হবে। [anthropic](https://www.anthropic.com/research/contextual-retrieval)

### Step 14: Metadata Filtering

ধরুন user শুধু HR policy সম্পর্কে জানতে চায়। তাহলে আপনি filter দিতে পারেন:

```python
where={"document_type": "policy"}
```

তাহলে vector database আগে শুধু policy document-এর chunk-গুলো রাখবে, তারপর semantic search করবে।

```text
All chunks
   ↓
Filter: document_type = policy
   ↓
Only policy chunks
   ↓
Semantic search
   ↓
Top-k policy chunks
```

এতে irrelevant technical document, marketing PDF, বা অন্য department-এর file বাদ পড়বে। [learn.microsoft](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/rag)

## Phase 5: Prompt তৈরি

এটিই RAG-এর **A**—Augmentation।

এখন আপনার কাছে আছে:

```text
User question:
“How many vacation days do I get?”
```

এবং retrieved chunks:

```text
Chunk 1:
“Employees receive 20 days of paid annual leave.”

Chunk 2:
“Leave requests must be submitted at least 7 days in advance.”

Chunk 3:
“Unused annual leave can be carried forward for up to 3 months.”
```

এখন আপনি একটি **augmented prompt** তৈরি করবেন।

```text
You are a helpful HR assistant.

Answer the user’s question using only the context below.
If the answer is not in the context, say that you do not know.

Context:
1. Employees receive 20 days of paid annual leave.
2. Leave requests must be submitted at least 7 days in advance.
3. Unused annual leave can be carried forward for up to 3 months.

Question:
How many vacation days do I get?
```

এটিই augmented prompt।

এখানে তিনটি জিনিস আছে:

| Prompt-এর অংশ | কাজ |
|---|---|
| System instruction | LLM-কে কীভাবে আচরণ করতে হবে বলে |
| Context | Vector database থেকে পাওয়া relevant chunks |
| User question | User-এর আসল প্রশ্ন |

RAG prompt-এ সাধারণত system message, retrieved context, user query এবং প্রয়োজনে example থাকে। [platform.openai](https://platform.openai.com/docs/guides/embeddings/pricing)

## Phase 6: LLM Answer Generation

এটিই RAG-এর **G**—Generation।

এখন augmented prompt LLM-কে পাঠানো হয়:

```text
LLM input:
System instruction
+ Retrieved context
+ User question
```

LLM context পড়ে এবং answer লেখে:

```text
You receive 20 days of paid annual leave.
Leave requests must be submitted at least 7 days in advance.
Unused annual leave can be carried forward for up to 3 months.
```

LLM এখানে নতুন তথ্য বানাচ্ছে না; এটি retrieved context-এর ভিত্তিতে answer লিখছে। একে **grounded response** বলা হয়। [learn.microsoft](https://www.learn.microsoft.com/en-us/training/modules/retrieval-augmented-generation-azure-databricks/2-workflow)

## RAG ছাড়া কী হতো?

LLM-কে শুধু এটা পাঠালে:

```text
How many vacation days do I get?
```

LLM সম্ভবত একটি general answer দেবে:

```text
Vacation days depend on your company policy.
```

কিন্তু এটি আপনার company-র আসল policy জানে না।

RAG ব্যবহার করলে:

```text
How many vacation days do I get?
+ Your company policy chunks
```

তখন LLM বলবে:

```text
You receive 20 days of paid annual leave.
```

এটাই RAG-এর আসল কাজ: **LLM-এর general knowledge-এর সাথে আপনার private/current data যোগ করা।** [learn.microsoft](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/rag)

## Vector Database কোথায় বসে?

এটা খুব গুরুত্বপূর্ণ। Vector database RAG-এর **সব কাজ করে না**। এটি শুধু retrieval-এর জন্য কাজ করে।

```text
Vector database:
- Stores chunks
- Stores embeddings
- Stores metadata
- Finds similar chunks

LLM:
- Reads retrieved chunks
- Understands question
- Writes final answer

RAG system:
- Connects vector database + LLM
```

সহজভাবে:

```text
Vector database = Search engine for meaning
LLM = Reader and writer
RAG = Search engine + Reader/writer
```

Vector database **answer generate করে না**। এটি শুধু বলে: “এই ৩টি chunk তোমার প্রশ্নের সাথে সবচেয়ে relevant।” তারপর LLM সেই chunk পড়ে answer লেখে। [anthropic](https://www.anthropic.com/research/contextual-retrieval)

## RAG-এর সঠিক মানসচিত্র

এই তিনটি আলাদা করে মনে রাখুন:

| Component | কাজ | উদাহরণ |
|---|---|---|
| **Document / chunk** | Original knowledge | “Employees receive 20 days of paid annual leave.” |
| **Embedding** | Meaning-এর numeric representation | `[0.024, -0.091, ...]` |
| **Vector database** | Embedding store ও semantic search | ChromaDB, Pinecone, Qdrant |
| **Retriever** | Relevant chunk খোঁজা | Top-k similar chunks |
| **Prompt builder** | Question + context একসাথে করা | “Answer using this context…” |
| **LLM** | Context পড়ে final answer লেখা | “You receive 20 days…” |

## RAG-এর একটি বাস্তব উদাহরণ

ধরুন আপনি একটি company support chatbot বানাচ্ছেন।

User জিজ্ঞেস করল:

```text
My order has not arrived. What should I do?
```

আপনার knowledge base-এ আছে:

```text
If an order has not arrived within 7 business days,
customers can contact support with their order ID.
```

RAG system:

```text
1. User question received
2. Question embedded
3. Vector DB searched
4. Relevant support-policy chunk found
5. Chunk added to prompt
6. LLM reads policy
7. LLM writes answer
```

Final answer:

```text
If your order has not arrived within 7 business days,
please contact support with your order ID.
```

এখানে LLM নিজে থেকে policy বানায়নি; এটি আপনার support document থেকে তথ্য নিয়ে answer লিখেছে। [developers.openai](https://developers.openai.com/cookbook/examples/vector_databases/pinecone/gen_qa)

## RAG-এর সবচেয়ে Common Confusion

অনেকে ভাবেন:

```text
RAG মানেই vector database
```

এটা ভুল।

সঠিক বোঝাটা হলো:

```text
Vector database = RAG-এর retrieval engine
RAG = Retrieval + Prompt augmentation + LLM generation
```

Vector database ছাড়াও RAG করা সম্ভব—যেমন SQL search, keyword search, বা API থেকে data আনা। কিন্তু unstructured text, PDF, notes, documentation-এর জন্য vector database খুবই জনপ্রিয়, কারণ এটি semantic similarity search করতে পারে। [learn.microsoft](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation)

## RAG-এর সীমাবদ্ধতা

RAG সব সময় perfect answer দেয় না। কারণ:

- Retrieval ভুল chunk দিলে LLM ভুল context পাবে
- Chunking খারাপ হলে গুরুত্বপূর্ণ তথ্য ভেঙে যেতে পারে
- Metadata ভুল হলে filter ভুল document বাদ দিতে পারে
- LLM context-এ না থাকলে ভুল তথ্য বানাতে পারে
- একাধিক source-এ conflict থাকলে LLM confusion-এ পড়তে পারে

তাই RAG-এর quality শুধু LLM-এর উপর নির্ভর করে না; **retrieval quality**-ও সমান গুরুত্বপূর্ণ। 

## আপনার এখনকার Mental Model

এই ৭টি বাক্য মনে রাখুন:

1. **RAG মানে Retrieval-Augmented Generation।**
2. **আগে আপনার documents-কে chunk-এ ভাগ করা হয়।**
3. **প্রতিটি chunk-কে embedding model দিয়ে vector-এ রূপান্তর করা হয়।**
4. **Vector, chunk text, ID ও metadata vector database-এ রাখা হয়।**
5. **User question-কেও একই model দিয়ে embedding করা হয়।**
6. **Vector database semantic similarity দিয়ে top-k relevant chunk বের করে।**
7. **LLM সেই chunks-কে context হিসেবে পেয়ে final answer লেখে।**

## এক লাইনে RAG

```text
RAG = আগে আপনার data থেকে relevant context খোঁজো, তারপর সেই context দেখে LLM উত্তর লেখো।
```

আপনার vector database knowledge RAG-এর জন্য ইতিমধ্যেই খুব দরকারি, কারণ RAG-এর retrieval part-টিই মূলত vector database দিয়ে করা হয়। পরের ধাপে আমরা RAG-এর **chunking, prompt template, LLM call, citation, evaluation, এবং একটি complete Python RAG project** ধাপে ধাপে বানাব। [learn.microsoft](https://learn.microsoft.com/en-us/dotnet/ai/conceptual/rag)
