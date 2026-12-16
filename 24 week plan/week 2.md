# সপ্তাহ ২ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ১-এর CLI টুলটাকে **class-এ রূপান্তর** করা, JSON-এর বদলে (বা পাশাপাশি) **SQLite-এ ডেটা রাখা** যাতে JOIN চালাতে পারেন, নিজের **custom exception** দিয়ে error আলাদা করা, আর **pytest fixture/parametrize** দিয়ে ৫টা edge case test লেখা।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**।

---

## গুচ্ছ ১ — OOP (Class, `__init__`, `self`)

### ১.১ Class ও Object — কেন দরকার
**কী শিখবেন:** Class হলো blueprint, object হলো তার instance। `class QuoteFetcher:` দিয়ে সংজ্ঞা, `f = QuoteFetcher()` দিয়ে বানানো। কেন function-এর স্তূপ থেকে class-এ যাওয়া দরকার — **state + behavior একসাথে রাখা**। সপ্তাহ ১-এর CLI টুলে হয়তো `history = []` একটা global list ছিল; class-এ সেটা `self.history` হয়ে object-এর সাথে বাঁধা পড়ে।

**কেন:** প্রতিটা পরের stage-এ "object" ধারণাটা ফিরে আসবে — LangGraph-এর node, MCP-র server, tool registry-র প্রতিটা tool, Pydantic model-এর instance। Agent = একটা object যার ভেতরে state (memory, message history) আর method (run, call_tool) থাকে। এই ধারণাটা না পরিষ্কার হলে সপ্তাহ ১২-১৩-এ LangGraph-এর state কখনো ঠিকমতো ধরতে পারবেন না।

**যাচাই:** বলতে পারবেন — "একটা class আর একটা function-এর পার্থক্য কী, আর কখন class বেছে নেব"।

**সোর্স:** [ID Stage 0 — "Classes and objects"] + [120D Day 2 — "OOP"]

---

### ১.২ `__init__` ও `self`
**কী শিখবেন:** `__init__` কী করে (object বানানোর সময় স্বয়ংক্রিয়ভাবে চলে), `self` প্রথম parameter হিসেবে কীভাবে নিজের object-কে বোঝায়, `self.x = ...` দিয়ে instance attribute বানানো। একটা ছোট example: `class QuoteFetcher: def __init__(self, base_url): self.base_url = base_url`।

**কেন:** `self` না বুঝলে সপ্তাহ ১৩-এ LangGraph-এর node function লেখার সময় "কেন এই variable দেখা যাচ্ছে না" এই আটকে যাবেন। Pydantic model-এর `__init__`-ও পরে কাজে লাগবে।

**যাচাই:** একটা class লিখতে পারবেন যার `__init__` দুটো argument নেয় এবং সেগুলো `self.` দিয়ে রাখে, তারপর object বানিয়ে `obj.attr` দিয়ে পড়তে পারবেন।

**সোর্স:** [ID Stage 0 — "Classes and objects"] + [120D Day 2 — "OOP"]

---

### ১.৩ Instance attribute vs Class attribute
**কী শিখবেন:** `self.x` = প্রতিটা object-এর আলাদা; `ClassName.x` (বা class body-তে সরাসরি `x = ...`) = সব object-এ শেয়ারড। একটা example: `class Counter: count = 0` (class-level, সবাই মিলে) বনাম `self.count = 0` (প্রতি instance-এর নিজের)। mutable class attribute-এ bug হয় — `shared_list = []` class-level রাখলে সব instance একই list পায়।

**কেন:** এটা একদম কমন bug — বিশেষত tool registry বা config রাখার সময়। Class attribute ভুল জায়গায় রাখলে এক object-এর কাজ আরেক object-এ leak করে। সপ্তাহ ৬-এ tool registry লেখার সময় ঠিক এই ফাঁদেই পড়বেন যদি না আজ পরিষ্কার হয়।

**যাচাই:** বলতে পারবেন — "যদি প্রতিটা `QuoteFetcher`-এর আলাদা history চাই, কোথায় রাখব? যদি সবাই একই global counter চাই, কোথায় রাখব?"

**সোর্স:** [ID Stage 0 — "Classes and objects"]

---

### ১.৪ Methods (instance methods)
**কী শিখবেন:** `def fetch(self, ...)` — instance method কীভাবে `self` দিয়ে নিজের attribute পড়ে। Method থেকে আরেক method ডাকা (`self._save_json()`। leading underscore `_` দিয়ে "internal helper" বোঝানো — Python-এ জোর করে না, কিন্তু convention)।

**কেন:** সপ্তাহ ২-এর প্র্যাকটিস প্রজেক্টে `QuoteFetcher.fetch()`, `.save()`, `.search()` — এই তিনটা method লাগবে। এই গঠনটাই পরের সপ্তাহগুলোতে বারবার ফিরবে।

**যাচাই:** একটা class-এ অন্তত দুটো method লিখতে পারবেন যেখানে একটা আরেকটাকে ডাকে।

**সোর্স:** [120D Day 2 — "OOP"]

---

## গুচ্ছ ২ — Exception Handling (গভীরে)

### ২.১ `try/except/else/finally`
**কী শিখবেন:** চারটা ব্লকের কাজ — `try` (সন্দেহভাজন কোড), `except` (error ধরলে), `else` (error না হলে, rare কিন্তু কাজে লাগে), `finally` (সবসময়, error হোক বা না হোক — যেমন file/DB connection বন্ধ করা)। `except (ValueError, KeyError) as e:` দিয়ে একসাথে একাধিক exception ধরা।

**কেন:** সপ্তাহ ১-এ শুধু `try/except` করেছিলেন। এখন `finally`-র দরকার হবে SQLite connection বন্ধ করতে — না বন্ধ করলে lock থেকে যায়, পরের বার connection fail করে। এটা আসল bug, tutorial-এ দেখায় না।

**যাচাই:** একটা ফাংশনে `try/except/finally` লিখে দেখাতে পারবেন কখন `finally` চলছে — exception হোক বা না হোক।

**সোর্স:** [ID Stage 0 — "Python basics" (try/except)] + [120D Day 2 — "Exceptions"]

---

### ২.২ Custom exception
**কী শিখবেন:** `class FetchError(Exception): pass` — এতটুকুই। তারপর `raise FetchError("API returned 500")`। একটা custom exception-এ অতিরিক্ত তথ্য রাখতে পারেন (`def __init__(self, url, status): ...`)। কেন বানাবেন: call-site-এ `except FetchError` লিখলে বোঝা যায় এটা **আপনার** domain-এর error, সাধারণ network error না।

**কেন:** ছোট স্ক্রিপ্টে `Exception` ধরাই চলে; agent-এ যায় না। Agent-এর tool call ভেঙলে দুটো আলাদা জিনিস হতে পারে — (ক) tool-ই ভুল (retry করবেন না), (খ) নেটওয়ার্ক/rate-limit (retry করবেন)। custom exception দিয়ে আলাদা করলে sপ্তাহ ৩-এ retry/backoff সঠিকভাবে বসাতে পারবেন।

**যাচাই:** একটা custom exception বানিয়ে, সেটা raise করে, আর `except FetchError` দিয়ে আলাদাভাবে ধরতে পারবেন (অন্য exception-গুলো আলাদা থাকবে)।

**সোর্স:** [120D Day 2 — "Exceptions"] + [IND — domain-specific error discipline]

---

### ২.৩ কখন catch করবেন, কখন করবেন না
**কী শিখবেন:** সব `Exception` ধরা খারাপ — আসল bug লুকিয়ে যায়। নিয়ম: **যে error-এর জন্য আপনি কিছু করতে পারেন, শুধু সেটাই ধরুন**। `KeyboardInterrupt`, `SystemExit` ধরবেন না। Broad `except Exception` শুধু ঠিক তখনই, যখন সত্যিই log করে re-raise করবেন।

**কেন:** এই অভ্যাসটাই পরের সপ্তাহগুলোর পুরো "production-grade" thinking-এর বীজ। Agent-এ broad catch করলে দেখবেন "agent fail করছে" কিন্তু কোথায় তা log-এ নেই। log-এ traceback সহ দিতে শিখবেন এখানেই।

**যাচাই:** একটা পুরোনো কোড খুঁজে বের করতে পারবেন যেখানে `except Exception` লিখেছিলেন, আর বলতে পারবেন কেন সেটা ঠিক বা ভুল।

**সোর্স:** [IND — debugging discipline] + [120D Day 2-এর try/except প্রসঙ্গ]

---

## গুচ্ছ ৩ — File I/O ও JSON Deep Dive

### ৩.১ `pathlib` (not string paths)
**কী শিখবেন:** `from pathlib import Path`। `Path("data") / "quotes.json"` (path join)। `.exists()`, `.read_text()`, `.write_text()`, `.mkdir(parents=True, exist_ok=True)`, `.parent`, `.name`, `.suffix`। Windows/Linux path separator-এর ঝামেলা pathlib নিজেই সামলায়।

**কেন:** সপ্তাহ ১-এ সম্ভবত string path ব্যবহার করেছেন। pathlib-এ গেলে `os.path.join`-এর ঝামেলা নেই, আর সপ্তাহ ১১-১২-এ RAG-এ document parsing করার সময় ফাইল লিস্ট করতে (`Path("docs").glob("*.pdf")`) সরাসরি লাগবে।

**যাচাই:** একটা ফোল্ডার বানিয়ে ভেতরে JSON ফাইল লিখতে ও পড়তে পারবেন — শুধু pathlib দিয়ে।

**সোর্স:** [120D Day 2 — "Files"] + [ID Stage 0 — "Python for real projects" (file reading)]

---

### ৩.২ `json.load`/`dump` vs `loads`/`dumps`
**কী শিখবেন:** পার্থক্যটা পরিষ্কার করুন — **`s` = string**।
- `json.loads(text)` — string → dict
- `json.load(file)` — file → dict (file object দেয়)
- `json.dumps(obj)` — dict → string
- `json.dump(obj, file)` — dict → file-এ লেখে

সাথে `indent=2` (readable), `ensure_ascii=False` (বাংলা/হিন্দি text ঠিক রাখতে), `default=str` (datetime-এর মতো জিনিস serialize করতে)।

**কেন:** সপ্তাহ ৪-এ structured output আসবে LLM থেকে string হিসেবে — `json.loads` লাগবে। সপ্তাহ ৫-এ Pydantic-এর `model_validate_json` ঠিক এই ফাঁকটাই ভরাট করে। `ensure_ascii=False` না জানলে বাংলা text ফাইলে `\u0995` হয়ে যাবে — দেখতে ভয়ানক।

**যাচাই:** একই ডেটা string আর file দুইভাবেই save/load করতে পারবেন, আর বলতে পারবেন কখন কোনটা দরকার।

**সোর্স:** [120D Day 2 — "Files ও JSON"] + [ID Stage 0 — "How the web works" (JSON অংশ)]

---

### ৩.৩ `JSONDecodeError` handling
**কী শিখবেন:** `json.JSONDecodeError` (subclass of `ValueError`) কীভাবে ধরা যায়। কখন হয়: ফাইল খালি, ট্রেইলিং কমা, একক quote, comment, truncated JSON (network কেটে গেলে)। প্যাটার্ন: `try: data = json.load(f) except json.JSONDecodeError: log + rebuild / raise FetchError`।

**কেন:** সপ্তাহ ৫-এ LLM-এর structured output ভাঙা JSON আসতে পারে — তখন ঠিক এই প্যাটার্নই লাগবে ("retry and repair when output is invalid" — ID Stage 2-এ সরাসরি লেখা)। আজ ছোট স্কেলে অভ্যাস না করলে পরের বার panic হবে।

**যাচাই:** ইচ্ছাকৃত ভাঙা JSON ফাইল বানিয়ে, `try/except` দিয়ে ধরে সুন্দর error message দিতে পারবেন।

**সোর্স:** [120D Day 2 — "JSON"] + [ID Stage 2 — "Structured outputs" (retry/repair-এর precursor)]

---

### ৩.৪ Atomic write (আপনার কোডে ছোট কিন্তু দামি)
**কী শিখবেন:** ফাইলে সরাসরি `open(..., "w")` করে লেখা মাঝপথে crash হলে **অর্ধেক লেখা ফাইল** থেকে যায় — পরে পড়লে `JSONDecodeError`। প্যাটার্ন: temp ফাইলে লেখো, তারপর `os.replace(tmp, target)` দিয়ে atomic rename। অথবা `pathlib.Path.write_text`-এর আগে `.write_text(json_str)` সত্যিই atomic না, তাই temp ব্যবহার করুন।

**কেন:** একটা আসল উদাহরণ — history.json-এ ১০০টা quote জমেছে, নতুনটা লেখার সময় power চলে গেল। এখন history.json ভাঙা, সব হারাল। এই প্যাটার্নটা না জানলে সপ্তাহ ১৩-এ memory save/checkpoint-এ একই ফাঁদে পড়বেন।

**যাচাই:** আপনার কোডে temp-file + rename প্যাটার্ন বসাতে পারবেন, আর বলতে পারবেন কেন এটা দরকার।

**সোর্স:** [IND — real-world file safety] + [ID Stage 5 — "State and checkpoints" (precursor)]

---

## গুচ্ছ ৪ — SQL ও SQLite

### ৪.১ Table, Row, Column — mental model
**কী শিখবেন:** একটা table মানে এক ধরনের জিনিসের তালিকা। column = প্রতিটার একটা attribute (`id`, `quote`, `author`, `fetched_at`)। row = একটা রেকর্ড। primary key (`id` auto increment) দিয়ে row আলাদা করা।

**কেন:** এটাই সপ্তাহ ৩-১১-এর RAG পর্যন্ত যেকোনো "ডেটা রাখা" কাজের ভিত্তি। vector DB-তেও একই ধারণা — collection = table, document = row।

**যাচাই:** একটা schema কাগজে লিখতে পারবেন — `quotes(id, text, author, fetched_at)` — আর বলতে পারবেন কোনটা primary key।

**সোর্স:** [ID Stage 0 — "Databases basics"]

---

### ৪.২ SELECT, INSERT, UPDATE
**কী শিখবেন:** `INSERT INTO quotes (text, author) VALUES (?, ?)`। `SELECT text, author FROM quotes WHERE author = ?`। `UPDATE quotes SET text = ? WHERE id = ?`। `ORDER BY fetched_at DESC LIMIT 10`। `?` placeholder ব্যবহার — **f-string নয়** (নিচে ৪.৪-এ কেন)।

**কেন:** সপ্তাহ ২-এর প্র্যাকটিস প্রজেক্টে CLI টুল থেকে আসা quote গুলো SQLite-এ ঢোকাতে হবে, ফেরাতে হবে। এই তিনটা ছাড়া কিছু হবে না।

**যাচাই:** কোড না দেখে একটা SELECT আর একটা INSERT লিখতে পারবেন।

**সোর্স:** [ID Stage 0 — "Databases basics"]

---

### ৪.৩ JOIN
**কী শিখবেন:** দুই table কীভাবে জোড়া লাগে। example — `quotes` আর `authors` (name, bio)। `SELECT q.text, a.name FROM quotes q JOIN authors a ON q.author_id = a.id`। `LEFT JOIN` (একপাশে না থাকলেও আসবে)। Foreign key-এর ধারণা।

**কেন:** InterviewDuniya Stage 0-এর exit checklist-এ সরাসরি আছে — "Wrote SQL queries that use JOIN"। এটা formality না — সপ্তাহ ৯-১০-এ RAG-এ metadata filter আর retrieval একসাথে লিখতে গেলে এই ধারণাই লাগবে (chunk table আর document table JOIN করে source citation বের করা)। এছাড়া সপ্তাহ ১৬-এর enterprise integration-এ ERP/CRM ডেটা JOIN করেই আসবে।

**যাচাই:** দুই table বানিয়ে একটা JOIN query কাগজে লিখতে পারবেন, আর বলতে পারবেন `JOIN` আর `LEFT JOIN`-এর পার্থক্য।

**সোর্স:** [ID Stage 0 — "Databases basics"] + [ID Stage 0 exit checklist]

---

### ৪.৪ Python থেকে SQLite (`sqlite3`)
**কী শিখবেন:** `import sqlite3`। `conn = sqlite3.connect("data.db")`। `cur = conn.cursor()`, `cur.execute(sql, params)`, `cur.fetchall()`, `conn.commit()`, `conn.close()`। Context manager: `with sqlite3.connect(...) as conn:` (কিন্তু এটা transaction-এর জন্য, connection বন্ধ করে না — এটা কমন ফাঁদ)। `sqlite3.Row` দিয়ে dict-এর মতো row পড়া (`row["text"]`)।

**কেন:** এই প্যাটার্নটাই সপ্তাহ ২ থেকে সপ্তাহ ১৬ পর্যন্ত বারবার ফিরবে। শেষে FastAPI + PostgreSQL-এ গিয়ে `psycopg` হলেও ধারণা একই থাকবে।

**যাচাই:** একটা স্ক্রিপ্টে table বানিয়ে, দুটো row ঢুকিয়ে, SELECT করে print করতে পারবেন।

**সোর্স:** [ID Stage 0 — "Databases basics"]

---

### ৪.৫ Parameterized queries (SQL injection)
**কী শিখবেন:** কেন `"SELECT * FROM quotes WHERE author = '" + user_input + "'"` **কখনো** লিখবেন না — user_input-এ `' OR '1'='1` দিলে সব row বেরিয়ে যাবে। এর বদলে `cur.execute("... WHERE author = ?", (user_input,))`। প্লেসহোল্ডার driver নিজেই escape করে।

**কেন:** এটা শুধু "সপ্তাহ ২-এ শিখে ফেলে দেওয়া" নয়। Agent-এর tools-এ user input সরাসরি SQL-এ যেতে পারে — সপ্তাহ ১৮-এর security-র একাংশ এখানেই বীজ বোনা। এখন অভ্যাস না করলে পরে massive refactor।

**যাচাই:** একটা ভাঙা (f-string) query আর একটা ঠিক (?) query দুটোই লিখে, ভাঙাটায় `' OR '1'='1` পাঠিয়ে দেখতে পারবেন কি হয়।

**সোর্স:** [ID Stage 0 — "Databases basics"] + [ID Stage 12 — "Security for agents" (precursor)]

---

### ৪.৬ `finally` দিয়ে connection বন্ধ
**কী শিখবেন:** `try: ... cur.execute(...) finally: conn.close()`। বা `contextlib.closing(conn)`। এটা না করলে script crash হলে `.db` file lock থেকে যায়, পরের বার `database is locked` error।

**কেন:** এটাই সপ্তাহ ২-এর গুচ্ছ ২ আর গুচ্ছ ৪-এর সংযোগ। exception handling জেনে সরাসরি SQLite-এ প্রয়োগ করছেন — abstract না রেখে।

**যাচাই:** ইচ্ছাকৃত exception ফেলে দেখতে পারবেন connection বন্ধ হয় কিনা।

**সোর্স:** [IND — resource safety]

---

## গুচ্ছ ৫ — Just Enough Math

### ৫.১ Vector, dot product
**কী শিখবেন:** vector = সংখ্যার একটা তালিকা (`[1.2, 0.5, -0.3]`)। dot product = position-wise গুণ করে যোগ — `sum(a[i] * b[i])`। দুটো vector একই direction-এ থাকলে dot product বড় positive; লম্ব হলে ০; বিপরীত হলে negative।

**কেন:** Embedding মানেই vector, আর cosine similarity দিয়েই খোঁজা হয় — যা dot product-এর ওপর দাঁড়ানো। সপ্তাহ ৮-এ RAG শুরু হলে এই দুইটা ছাড়া কিছুই বোঝা যাবে না।

**যাচাই:** দুটো ৩-মাত্রার vector দিয়ে কোড না দেখে dot product বের করতে পারবেন।

**সোর্স:** [ID Stage 0 — "Just enough math"]

---

### ৫.২ Cosine similarity
**কী শিখবেন:** `cos_sim(a, b) = dot(a,b) / (||a|| * ||b||)` — যেখানে `||a|| = sqrt(sum(x**2))`। ফলাফল -1 থেকে 1; 1 = একই direction, 0 = সম্পর্কহীন, -1 = বিপরীত। dot product-এর বদলে cosine ব্যবহার করার কারণ: vector-এর দৈর্ঘ্য (magnitude) বাদ দিয়ে শুধু direction-এ মনোযোগ।

**কেন:** InterviewDuniya Stage 0-এর exit checklist-এ সরাসরি: "Computed cosine similarity between two vectors in Python"। এটা formality না — সপ্তাহ ৮-৯-এ vector DB-তে query করলে "score" এটাই, আর reranking-এর পরও score-এর অর্থ বোঝা দরকার। সপ্তাহ ১০-এ retrieval evaluation-এও (recall@k, MRR) এই মানদণ্ড।

**যাচাই:** কোড না দেখে একটা cosine similarity function লিখতে পারবেন (math.sqrt সহ), আর দুটো vector-এ চালিয়ে ফল ব্যাখ্যা করতে পারবেন।

**সোর্স:** [ID Stage 0 — "Just enough math"] + [ID Stage 0 exit checklist]

---

### ৫.৩ Basic probability
**কী শিখবেন:** event, probability (0–1), mutually exclusive, conditional probability (`P(A|B)`) ধারণা। LLM-এর `temperature`, `top-p` — এগুলো 확률ের ওপর কাজ করে; আজ গভীরে না ঢুকে শুধু "0.7 মানে বড় সম্ভাবনায় থাকা token বেছে নেওয়া" এই intuition রাখুন।

**কেন:** সপ্তাহ ৪-এ `temperature`/`top-p` শিখবেন, তার ভিত্তি এখানে। আর retrieval eval-এ "recall@k" এই 확률-ধারণারই অংশ।

**যাচাই:** একটা fair coin-এ দুবার head পড়ার 확概率 বলতে পারবেন, আর explain করতে পারবেন `temperature=0` মানে কী।

**সোর্স:** [ID Stage 0 — "Just enough math"]

---

## গুচ্ছ ৬ — pytest (গভীরে)

### ৬.১ `assert` ও test structure
**কী শিখবেন:** `def test_something(): assert result == expected`। ফাইল নাম `test_*.py`, ফাংশনের নাম `test_*` — pytest এভাবেই খুঁজে পায়। `assert` ভাঙলে pytest সুন্দর diff দেখায়। `pytest -v`, `pytest -k "keyword"`।

**কেন:** সপ্তাহ ১-এ ৩টা test-এর 맛 দেখেছেন। এখন edge case-এ যাওয়ার পালা।

**যাচাই:** একটা ফাংশনে দুটো test লিখতে পারবেন — একটা pass, একটা fail — আর fail-এর message বুঝতে পারবেন।

**সোর্স:** [120D Day 7 — pytest practice] + [ID Stage 1 — "Testing" (precursor)]

---

### ৬.২ Fixture
**কী শিখবেন:** `@pytest.fixture def temp_db(tmp_path): ...` — test-এর আগে সেটআপ, পরে cleanup। `tmp_path` (pytest-এর built-in) দিয়ে temp ডিরেক্টরি — আসল `data.db` কে স্পর্শ না করে test চালানো। Fixture-কে test-এ parameter হিসেবে নিলেই inject হয়ে যায়।

**কেন:** সপ্তাহ ২-এর প্র্যাকটিস প্রজেক্টে SQLite table বানিয়ে, test চালিয়ে, তারপর file মুছে ফেলা — এই সাইকেল বারবার হবে। Fixture ছাড়া প্রতিটা test-এ ১০ লাইন সেটআপ-কোড copy-paste করবেন। সপ্তাহ ৯-এর RAG eval-এ golden dataset load করাও fixture দিয়েই হবে।

**যাচাই:** একটা fixture বানাতে পারবেন যেটা temp ফোল্ডারে ফাঁকা SQLite বানায়, আর দুটো test সেটা ব্যবহার করে।

**সোর্স:** [120D Day 7 — pytest practice]

---

### ৬.৩ `@pytest.mark.parametrize`
**কী শিখবেন:** একই test logic ভিন্ন input-এ চালানো। `@pytest.mark.parametrize("input,expected", [(1,1), (2,4), (3,9)]) def test_square(input, expected): ...`। প্রতিটা tuple আলাদা test হিসেবে দেখায় — কোনটা pass, কোনটা fail আলাদা করে দেখা যায়।

**কেন:** সপ্তাহ ২-এর ৫টা edge case (empty list, bad JSON, network timeout, wrong key, duplicate insert) parametrize দিয়ে চমৎকার fit করে। সপ্তাহ ১৭-এর eval suite-এ (pass@k, pass^k) প্রতিটা case parametrize দিয়ে চালানো হবে।

**যাচাই:** একটা parametrize test লিখতে পারবেন যেটা ৪টা ভিন্ন input-এ আলাদা result চেক করে, আর `-v`-তে চারটা আলাদা লাইন দেখতে পারবেন।

**সোর্স:** [120D Day 7 — pytest practice] + [ID Stage 9 — "Evals" (precursor)]

---

### ৬.৪ Edge case চেনা (৫টা টেস্ট)
**কী শিখবেন:** normal case test করা সহজ; skill হলো **edge case** বের করা। এই সপ্তাহের ৫টা:
1. API খালি `[]` ফেরত দিলে
2. API malformed JSON ফেরত দিলে
3. API timeout হলে
4. ফাইলে পড়ার সময় file না থাকলে
5. SQLite-এ একই `id` দুবার ঢোকাতে গেলে (constraint violation)

**কেন:** "Agent silently fail করে" — এটাই সপ্তাহ ৯-এর evaluation-এর মূল সমস্যা। এখন থেকে edge case চেনার অভ্যাস তৈরি হবে, যা সপ্তাহ ১৭-এ "past failures → golden set"-এ পরিণত হবে।

**যাচাই:** উপরের পাঁচটার প্রতিটার জন্য একটা test লিখতে পারবেন।

**সোর্স:** [IND — testing discipline] + [ID Stage 9 — "Building eval datasets" (precursor)]

---

## সপ্তাহ ২-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** সপ্তাহ ১-এর CLI টুলকে **class-এ রূপান্তর + SQLite সংযোজন**।

**কাঠামো:**
- `QuoteFetcher` class — `__init__(self, api_url)`, methods: `fetch()`, `save_json()`, `save_sqlite()`, `search(keyword)`
- Custom exception: `FetchError`, `StorageError`
- দুই SQLite table: `quotes(id, text, author_id, fetched_at)` আর `authors(id, name)` — JOIN দিয়ে query
- JSON persistence আগের মতোই থাকবে (তুলনার জন্য)
- Atomic write (temp + rename) JSON-এর জন্য
- Parameterized queries
- Connection `finally`-তে বন্ধ
- `tests/test_quotes.py` — ৫টা test (fixture + parametrize ব্যবহার করে)

**কেন এই প্রজেক্ট:** এটা সপ্তাহ ২-এর **প্রায় সব টপিক একসাথে** প্রয়োগ করে — OOP, custom exception, pathlib, JSON, SQL + JOIN, parametrized query, pytest fixture/parametrize, edge case। সাথে InterviewDuniya Stage 0-এর দুটো exit checklist একসাথে টিক হবে — "JOIN query" আর "cosine similarity" (পরেরটা আলাদা ছোট স্ক্রিপ্টে)। এছাড়া Stage 0-এর build "API → SQLite → search" প্রায় সম্পূর্ণ হয়ে যাবে।

**সোর্স:** [120D Day 2 — practice "সপ্তাহ ১-এর CLI টুল class-এ রূপান্তর, JSON persist, ৫ edge case test"] + [ID Stage 0 — build + exit checklist]

**বোনাস (যদি সময় থাকে):** একটা `math_utils.py` — `dot_product(a, b)`, `cosine_similarity(a, b)`, সাথে ৩টা parametrized test। এতে Stage 0-এর "cosine similarity" চেকলিস্টও টিক হবে।

---

## ৫টা রিচুয়াল — সপ্তাহ ২-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/`-এ নতুন ফোল্ডার `week02-oop-sql/` যোগ করুন।
- ভেতরে: `quote_fetcher.py` (class), `main.py`, `tests/test_quotes.py`, `README.md`, `demo.md`, `bugs.md`, `requirements.txt`, `.gitignore` (এতে `*.db` যোগ করুন — ডেটাবেস ফাইল commit করবেন না)।
- **অন্তত একটা branch + PR** এই সপ্তাহেও। (Stage 0-এর "branch + PR" চেকলিস্ট এই সপ্তাহে দ্বিতীয়বার টিক হবে।)
- `week01-cli-tool/` ফোল্ডার অক্ষত থাকবে — রিপোতে ইতিহাস থাকা দরকার।

**বিশেষ নোট:** এটাই প্রথম সপ্তাহ যেখানে আগের ফোল্ডারের কোড নতুন ফোল্ডারে "বিবর্তিত" হচ্ছে। PR-এর description-এ লিখুন "Refactored Week 1 CLI to class-based QuoteFetcher + SQLite storage" — এতে ভবিষ্যতে আপনি নিজেই বুঝবেন কী বদলেছে। এই commit-history প্যাটার্নটাই রিচুয়াল ১-এর আসল মূল্য।

---

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান:**
1. `QuoteFetcher.__init__`-এ `self.history = []`-কে class-level `history = []` করে দিন — একাধিক object বানিয়ে দেখুন history leak করে।
2. `finally: conn.close()`-টা সরিয়ে দিন — ইচ্ছাকৃত exception ফেলে দেখুন পরের bar `database is locked`।

`bugs.md`-এ লিখুন:
```
## Bug 2 — [তারিখ]
কী ভেঙেছিল: history class-level ছিল, দ্বিতীয় object প্রথমটার history দেখছিল
কীভাবে ধরলাম: test_isolated_histories fail করল, print-এ দেখা গেল shared list
কীভাবে ঠিক করলাম: __init__-এ self.history = [] করলাম
শিক্ষা: mutable ডিফল্ট class attribute কখনো নয়
```

**বাইসাপ্তাহিক (এই সপ্তাহে):** একটা open-source রিপোতে (LangGraph, MCP, বা fastapi) একটা ছোট issue/PR পড়ুন। **এবার একটু এগিয়ে যান:** কোথায় কী বদলেছে সেটা নিজে বোঝার চেষ্টা করুন — review comment-এ কেউ কী ধরেছিল সেটা খুঁজুন। সপ্তাহ ১-এ শুধু পড়েছিলেন, এবার **বিশ্লেষণ** করুন।

---

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট
**এখনো officialভাবে শুরু হয়নি (সপ্তাহ ৮ থেকে)।** কিন্তু sপ্তাহ ১-এর তুলনায় নতুন baseline নিন:
- SQLite-এ ১০টা quote ঢোকান, একটা SELECT+JOIN-এর latency মাপুন, `metrics.md`-এ লিখুন।
- ১০০টা ঢোকান, আবার মাপুন — কোথায় বাড়ল latency? (INSERT ১০০ বার আলাদা আলাদা execute করলে ধীর, এক transaction-এ করলে দ্রুত — এই পার্থক্যটা নিজে খুঁজে বের করুন।)

এই অভ্যাসটা সপ্তাহ ৮-এর ১০x/১০০x টেস্টের সঠিক precursor।

---

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**এই সপ্তাহে প্রথম real cycle।** সপ্তাহ ১-এ শুধু issue পড়েছিলেন; এবার **প্রথম actual review** করুন। তিনটার যেকোনো একটা:
- (ক) একটা open-source রিপোতে ছোট PR বা docs fix পাঠান।
- (খ) Reddit r/learnpython বা GitHub-এ একটা নতুন PR-এ একটা comment লিখুন (বিনয়ের সাথে, "have you considered...").
- (গ) সবচেয়ে সহজ: **AI-কে strict rubric দিন** — "correctness, readability, error handling, security, testability — এই ৫-এ আমার `quote_fetcher.py` review করো, প্রতিটা comment-এ line number দাও, শুধু praise নয়, কী বদলাতে হবে সেটা বলো"। তারপর **প্রতিটা comment** নিজে যাচাই করুন — কোনটা মানবেন, কোনটা মানবেন না, কেন — সেটাও লিখে রাখুন।

**সোর্স:** [IND — collaboration discipline]

---

### রিচুয়াল ৫ — সাপ্তাহিক demo note
সপ্তাহের শেষে `demo.md` লিখুন (৩–৫ লাইন):

```
# Week 2 — Class-based QuoteFetcher + SQLite
কী করে: fetch → JSON-এ backup → SQLite-এ JOIN-যোগ্য schema-তে save → keyword search
কীভাবে চালাবে: python main.py
কী ভাঙা: rate limit-এ 429 এলে retry নেই, শুধু FetchError throw করে
পরের ধাপ: Week 3-এ একই প্যাটার্ন LLM API-তে, retry/backoff যোগ হবে
```

**স্ক্রিন রেকর্ডিং এখনো নয়** — সপ্তাহ ১০ থেকে শুরু।

---

## সপ্তাহ ২-এর exit gate

সপ্তাহ ৩-এ যাওয়ার আগে **কোড না দেখে** নিচের প্রশ্নগুলোর উত্তর দিতে পারলে তবেই এগোবেন:

1. `class QuoteFetcher:` আর `def fetch_quote():` — প্রথমটা কী দেয় যা দ্বিতীয়টা দেয় না?
2. `__init__` কখন চলে, আর `self` কী?
3. একটা instance attribute `self.history` আর class attribute `history` — কোনটা কখন রাখবেন, একটা উদাহরণ দিন।
4. `try/except/else/finally` — চারটা ব্লকের প্রতিটা কখন চলে?
5. কেন custom exception বানাবেন? সব `Exception` ধরলে কী সমস্যা?
6. `json.load` আর `json.loads` — কোনটা কখন? `ensure_ascii=False` কেন দরকার?
7. একটা SELECT+JOIN কোড না দেখে লিখতে পারবেন?
8. কেন `cur.execute("... WHERE id = ?", (id,))` লিখব, `f"... WHERE id = {id}"` নয়?
9. Cosine similarity কী মাপে, dot product আর এর পার্থক্য কী?
10. pytest fixture কী সমস্যার সমাধান করে?
11. `@pytest.mark.parametrize` কেন ৫টা আলাদা test function-এর চেয়ে ভালো?

**১১-এর মধ্যে ৯টা পারলে** সপ্তাহ ৩-এ যান। কম হলে — বিশেষ করে **প্রশ্ন ৩, ৫, ৮, ৯**-এ আটকালে আবার দেখে নিন, কারণ সপ্তাহ ৪-৯-এ এরা সরাসরি ফিরে আসবে (LLM settings, retry, tool schema, RAG retrieval)।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Class, `__init__`, `self`, instance method | ID Stage 0 "Classes and objects" | 120D Day 2 "OOP" |
| Instance vs class attribute | ID Stage 0 "Classes and objects" | IND (bug pattern) |
| try/except/else/finally | ID Stage 0 "Python basics" | 120D Day 2 "Exceptions" |
| Custom exception | 120D Day 2 "Exceptions" | IND (domain error discipline) |
| pathlib | 120D Day 2 "Files" | ID Stage 0 file I/O |
| json.load/dump vs loads/dumps | 120D Day 2 "Files" | ID Stage 0 "How the web works" |
| JSONDecodeError handling | 120D Day 2 "JSON" | ID Stage 2 "Structured outputs" (precursor) |
| Atomic write | IND | ID Stage 5 "State/checkpoints" (precursor) |
| Tables/rows/columns | ID Stage 0 "Databases basics" | — |
| SELECT/INSERT/UPDATE | ID Stage 0 "Databases basics" | — |
| JOIN | ID Stage 0 "Databases basics" + exit checklist | — |
| sqlite3 from Python | ID Stage 0 "Databases basics" | — |
| Parameterized queries | ID Stage 0 "Databases basics" | ID Stage 12 "Security" (precursor) |
| Vector/dot product | ID Stage 0 "Just enough math" | — |
| Cosine similarity | ID Stage 0 "Just enough math" + exit checklist | — |
| Basic probability | ID Stage 0 "Just enough math" | — |
| pytest assert | 120D Day 7 practice | ID Stage 1 "Testing" (precursor) |
| Fixture | 120D Day 7 practice | — |
| Parametrize | 120D Day 7 practice | ID Stage 9 "Evals" (precursor) |
| Edge case thinking | IND | ID Stage 9 "Building eval datasets" (precursor) |

**শেষ কথা:** এই সপ্তাহে যদি সব না হয়, কিন্তু **`self`/instance attribute, JOIN, আর parameterized query** — এই তিনটা যেন পাকা হয়। বাকি সব (pytest গভীরতা, cosine similarity, atomic write) সপ্তাহ ৩-৪-এ টেনে নেওয়া যাবে, কিন্তু ওই তিনটা সপ্তাহ ৬-৯-এর ভিত্তি।
