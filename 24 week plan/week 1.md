# সপ্তাহ ১ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** এমন একটা Python স্ক্রিপ্ট লিখতে শেখা যেটা বাইরের একটা API-তে কল করে, ফলাফল JSON-এ রাখে, ভাঙলে traceback পড়ে নিজে ঠিক করতে পারে — এবং সেটা Git-এ সংরক্ষিত থাকে।

নিচে টপিকগুলোকে গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন গুরুত্বপূর্ণ → নিজেকে যাচাই** — এবং শেষে **সোর্স**। সোর্স ট্যাগ: **[ID Stage 0]** = InterviewDuniya-র Starter Pack, **[120D Day 1]** = ১২০ দিনের প্ল্যানের প্রথম দিন, **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস।

---

## গুচ্ছ ১ — Python Core

### ১.১ Variables, data types
**কী শিখবেন:** `int`, `float`, `str`, `bool`, `None` — প্রতিটার ব্যবহার ও রূপান্তর (`int("5")`, `str(5)`, `float("3.14")`)। `type()` দিয়ে যাচাই। mutable vs immutable-এর প্রাথমিক ধারণা (string immutable, list mutable)।

**কেন:** এর পরের ২৩ সপ্তাহের প্রতিটা লাইন এই পাঁচটা টাইপের ওপর দাঁড়িয়ে। Agent-এর state আসলে dict, tool-এর argument আসলে string/int/bool-এর মিশ্রণ, LLM-এর উত্তর আসলে string।

**যাচাই:** `"5" + 5` কেন `TypeError` দেয়, আর `"5" + str(5)` কেন দেয় না — ব্যাখ্যা করতে পারবেন।

**সোর্স:** [ID Stage 0 — "Python basics"] + [120D Day 1 — "Python Core"]

---

### ১.২ List ও Dictionary (সবচেয়ে গুরুত্বপূর্ণ)
**কী শিখবেন:**
- **List:** indexing (`lst[0]`, `lst[-1]`), slicing (`lst[1:3]`), `append`/`extend`/`pop`/`sort`/`len`/`in`।
- **Dict:** key-value access (`d["k"]`), `.get("k", default)`, `.keys()`/`.values()`/`.items()`, nested dict, dict comprehension (হালকা)।
- **Nesting:** list-এর ভেতরে dict, dict-এর ভেতরে list — অর্থাৎ JSON-এর আকৃতি।

**কেন:** LLM API-র প্রতিটা response আসলে nested dict/list। `messages` লিস্ট, প্রতিটা message একটা dict (`{"role": "user", "content": "..."}`)। Tool calling-এর ফলাফলও dict। RAG-এর retrieved chunk-ও dict-এর লিস্ট। এই দুটো না পারলে বাকি সব আটকে যাবে।

**যাচাই:** একটা nested JSON দেখে বলতে পারবেন — "এখানে list কোনটা, dict কোনটা, `data["results"][0]["title"]` কী দেবে"।

**সোর্স:** [ID Stage 0 — "Python basics"] + [120D Day 1]

---

### ১.৩ Loops ও Conditions
**কী শিখবেন:** `for` (list/dict/`range`-এর ওপর), `while`, `break`/`continue`, `if`/`elif`/`else`, comparison (`==`, `!=`, `>`, `<`, `in`), logical (`and`/`or`/`not`)।

**কেন:** Agent loop-এর কাঠামোই `while` — "tool ডাকো, ফল দেখো, আর দরকার হলে আবার"। Week 7-এ আপনি নিজে এটা লিখবেন। এখন `while` + `break` না বুঝলে সপ্তাহ ৭-এ আটকে যাবেন।

**যাচাই:** একটা `while` loop লিখতে পারবেন যেটা একটা list-এর ওপর চলে, একটা condition-এ থামে, আর `break` দিয়ে মাঝপথে বেরোয়।

**সোর্স:** [ID Stage 0 — "Python basics"]

---

### ১.৪ Functions (def, parameters, return, scope)
**কী শিখবেন:** `def`, positional vs keyword argument, default argument, `return` (একাধিক value return), local vs global scope, function-কে argument হিসেবে পাঠানো (পরে tool registry-তে লাগবে)।

**কেন:** Tool calling মানে — মডেল বলবে "এই function-টা চালাও, এই argument দিয়ে", আপনার কোড সেটা চালাবে। অর্থাৎ প্রতিটা tool একটা function। Scope না বুঝলে debug করতে পারবেন না কেন একটা variable function-এর ভেতরে "নেই"।

**যাচাই:** একটা function লিখতে পারবেন যেটা একটা dict নেয়, ভেতরে loop চালায়, আর একটা নতুন list ফেরত দেয়।

**সোর্স:** [ID Stage 0 — "Python basics"] + [120D Day 1 — "functions"]

---

## গুচ্ছ ২ — Python for Real Projects

### ২.১ Virtual environment ও package install
**কী শিখবেন:** `venv` দিয়ে environment বানানো ও activate/deactivate। `pip install <package>`। `pip freeze > requirements.txt` দিয়ে dependency লিস্ট করা, আর `pip install -r requirements.txt` দিয়ে আবার বসানো। `uv`-এর অস্তিত্ব জানা (দ্রুত বিকল্প, বাধ্যতামূলক না)।

**কেন:** প্রতিটা প্রজেক্টের আলাদা dependency থাকবে। Global install-এ conflict হবে। InterviewDuniya-র প্রতিটা পরের stage ধরে নেয় আপনি environment isolate করতে জানেন।

**যাচাই:** একটা ফাঁকা ফোল্ডারে নতুন venv বানিয়ে, একটা প্যাকেজ ইনস্টল করে, `requirements.txt` বানিয়ে, venv মুছে দিয়ে আবার সব বসাতে পারবেন।

**সোর্স:** [ID Stage 0 — "Python for real projects"]

---

### ২.২ Project folder structure
**কী শিখবেন:** একটা ছোট প্রজেক্ট কীভাবে সাজায় — entry point (`main.py`), আলাদা module (`utils.py`, `api_client.py`), `README.md`, `tests/` ফোল্ডার, `.gitignore`। কেন সব একটা ফাইলে না রাখা ভালো (পরে বাড়লে ভাঙে)।

**কেন:** Week 6-এর প্রজেক্ট, Week 12-এর প্রজেক্ট — সবেতেই একাধিক ফাইল লাগবে। এখন থেকেই অভ্যাস না করলে পরে refactor করতে গিয়ে সময় নষ্ট হবে। রিচুয়াল ১-এর রিপো স্ট্রাকচারও এখানেই শুরু।

**যাচাই:** একটা ৩-ফাইলের প্রজেক্ট বানাতে পারবেন — `main.py` (শুধু চালায়), `api.py` (শুধু API কল), `utils.py` (শুধু helper)।

**সোর্স:** [ID Stage 0 — "Python for real projects"]

---

### ২.৩ Type hints
**কী শিখবেন:** `def greet(name: str) -> str:`। `list[str]`, `dict[str, int]`, `Optional[str]` (বা `str | None`)। type hint Python-কে কিছু করতে বাধ্য করে না, কিন্তু মানুষ ও tooling-কে জানায় কী আশা করা হচ্ছে।

**কেন:** দুই জায়গায় সরাসরি লাগবে — (১) Week 6-এর Pydantic model, (২) LLM-এর tool schema (মডেলকে বলতে হয় "এই function-টা `location: str` নেয়")। এছাড়া IDE-র autocomplete ও bug ধরায় সাহায্য করে।

**যাচাই:** নিজের লেখা ৩টা function-এ type hint যোগ করতে পারবেন, এবং বলতে পারবেন `dict[str, list[int]]` মানে কী।

**সোর্স:** [ID Stage 0 — "Python for real projects"]

---

### ২.৪ Logging
**কী শিখবেন:** `print` বনাম `logging`। `logging.basicConfig(level=logging.INFO)`। `logger.debug/info/warning/error`। কেন `print` ছেড়ে logging-এ যাওয়া দরকার (level নিয়ন্ত্রণ, ফাইলে লেখা, পরে structured log)।

**কেন:** Agent debug করার একমাত্র উপায় হলো log — কোন step-এ কী হলো, কোন tool ডাকা হলো, কী ফল এলো। সপ্তাহ ৭-এ আপনি "structured logging" করবেন; তার ভিত্তি এখানে।

**যাচাই:** একটা স্ক্রিপ্টে `print`-এর বদলে `logger.info` বসাতে পারবেন, এবং level বদলে দেখতে পারবেন কোনটা দেখায়/দেখায় না।

**সোর্স:** [ID Stage 0 — "Python for real projects"] + [120D Day 1]

---

### ২.৫ `.env` ও secrets
**কী শিখবেন:** কেন API key কোডে লেখা যায় না। `.env` ফাইলে `API_KEY=abc123` রাখা, `python-dotenv` দিয়ে load করা (`load_dotenv()`, `os.getenv("API_KEY")`)। `.env`-কে `.gitignore`-এ রাখা, আর টিমের জন্য `.env.example` রাখা (key ছাড়া, শুধু কী কী লাগবে)।

**কেন:** Week 3-এ প্রথম আসল LLM API key লাগবে — সেটা যেন Git-এ push হয়ে না যায়। এটা না শিখলে একদিন key leak হবে এবং bill আসবে।

**যাচাই:** `.env` থেকে key পড়ে API কল করতে পারবেন, আর `.git status`-এ `.env` দেখা যাবে না — এটা নিশ্চিত করতে পারবেন।

**সোর্স:** [ID Stage 0 — "Python for real projects"]

---

## গুচ্ছ ৩ — Terminal ও Git

### ৩.১ Command line basics
**কী শিখবেন:** `pwd`, `ls`, `cd`, `mkdir`, `touch`, `cp`, `mv`, `rm` (সাবধান!), `cat`। `python script.py` চালানো। `&&` দিয়ে দুটো কমান্ড জোড়া।

**কেন:** প্রতিটা পরের stage ধরে নেয় আপনি টার্মিনালে স্বচ্ছন্দ। Docker, deploy, MCP server — সব টার্মিনাল থেকে চালাতে হবে।

**যাচাই:** নতুন ফোল্ডার বানিয়ে, ভেতরে গিয়ে, ফাইল বানিয়ে, ফিরে এসে ফাইলটা দেখতে পারবেন — কোনো mouse ছাড়া।

**সোর্স:** [ID Stage 0 — "Command line and Git"] + [120D Day 1]

---

### ৩.২ Git — local
**কী শিখবেন:** `git init`, `git status`, `git add`, `git commit -m "..."`, `git log`, `git diff`। `.gitignore` লেখা (`*.env`, `__pycache__/`, `venv/`)। ভালো commit message কীভাবে লেখে ("fix bug" না, "add retry on 404 in fetch_weather")।

**কেন:** Version control ছাড়া debug-এর ইতিহাস নেই। রিচুয়াল ২-এ আপনি bug ঢুকিয়ে debug করবেন — Git থাকলে `git diff` দিয়ে দেখতে পারবেন কী বদলেছে।

**যাচাই:** ৩টা commit সহ একটা repo বানাতে পারবেন, আর প্রতিটার message থেকে বুঝতে পারবেন কী বদলেছিল।

**সোর্স:** [ID Stage 0 — "Command line and Git"]

---

### ৩.৩ Git — branch, merge, remote, PR
**কী শিখবেন:** `git branch`, `git switch -c new-feature`, কাজ করে `git add/commit`, `git switch main`, `git merge new-feature`। GitHub-এ `git remote add origin ...`, `git push -u origin main`। GitHub-এ একটা **Pull Request** খোলা, নিজে নিজের PR merge করা (অভ্যাসের জন্য)।

**কেন:** InterviewDuniya-র Stage 0 exit checklist-এ সরাসরি লেখা আছে "Used a Git branch and merged it with a pull request"। এটা শুধু formality না — রিচুয়াল ১-এর রিপোতে সপ্তাহে অন্তত একটা branch+PR অভ্যাস করলে সপ্তাহ ১৬-এ ১৬টা PR-এর ইতিহাস থাকবে, যেটা recruiter দেখে বুঝবে আপনি টিমে কাজ করতে জানেন।

**যাচাই:** একটা branch বানিয়ে, সেখানে commit করে, GitHub-এ push করে, একটা PR খুলে, merge করতে পারবেন।

**সোর্স:** [ID Stage 0 — "Command line and Git"] + [ID Stage 0 exit checklist]

---

## গুচ্ছ ৪ — Web Basics (আপনার API কল করার ভিত্তি)

### ৪.১ Client-server ও HTTP
**কী শিখবেন:** Client (আপনার স্ক্রিপ্ট) → Server (API) → Response। HTTP request-এ থাকে method, URL, headers, body। Response-এ থাকে status code, headers, body। `GET` (ডেটা চাওয়া) বনাম `POST` (ডেটা পাঠানো)।

**কেন:** প্রতিটা LLM API, প্রতিটা MCP server, প্রতিটা deployment health check — সব HTTP। এটা না বুঝলে "401 Unauthorized" দেখে বুঝবেন না key ভুল, আর "429" দেখে বুঝবেন না rate limit।

**যাচাই:** ব্রাউজারের DevTools খুলে একটা request দেখে বলতে পারবেন — method কী, status কী, response-এ কী এসেছে।

**সোর্স:** [ID Stage 0 — "How the web works"]

---

### ৪.২ Status codes (মুখস্থ নয়, অর্থ বুঝে)
**কী শিখবেন:** `2xx` = সফল (200 OK, 201 Created)। `4xx` = আপনার দোষ (400 bad request, 401 unauthenticated, 403 forbidden, 404 not found, 429 too many requests)। `5xx` = সার্ভারের দোষ (500 internal error, 503 unavailable)।

**কেন:** Sপ্তাহ ৩-এ retry/backoff শিখবেন — তখন জানতে হবে 429/500 retry করার যোগ্য, কিন্তু 400/401 নয় (একই request আবার পাঠালে একই ফল আসবে)। এখনই এই ভাগটা পরিষ্কার হলে পরে সহজ।

**যাচাই:** একটা API-তে ভুল URL দিয়ে 404 পাবেন, ভুল key দিয়ে 401 পাবেন — আর পার্থক্য বলতে পারবেন কেন একটা retry-যোগ্য, অন্যটা না।

**সোর্স:** [ID Stage 0 — "How the web works"]

---

### ৪.৩ JSON
**কী শিখবেন:** JSON-এর গঠন (`{}` object, `[]` array, `"key": value`, value可以是 string/number/bool/null/nested)। Python-এ `json.loads(text)` → dict, `json.dumps(obj)` → text। `json.load(file)` / `json.dump(obj, file)` দিয়ে ফাইল থেকে/তে।

**কেন:** JSON হলো LLM-এর সাথে আপনার কথাবার্তার ভাষা। Structured output, tool call, RAG chunk — সব JSON। `json.loads` আর `json.dumps` না জানলে Week 5-এ Pydantic-এ আটকে যাবেন।

**যাচাই:** একটা JSON string নিয়ে dict বানাতে পারবেন, সেটার একটা field বদলে আবার JSON string বানাতে পারবেন, ফাইলে লিখে আবার পড়তে পারবেন।

**সোর্স:** [ID Stage 0 — "How the web works"] + [120D Day 2-এর JSON অংশের পূর্বসূত্র]

---

### ৪.৪ Python থেকে API কল — `requests` (বা `httpx`)
**কী শিখবেন:** `requests.get(url, params={...}, headers={...}, timeout=...)`। `resp.status_code` চেক করা। `resp.json()` দিয়ে JSON-এ রূপান্তর। `raise_for_status()`। `timeout` দেওয়া বাধ্যতামূলক — না দিলে স্ক্রিপ্ট চিরকাল আটকে থাকতে পারে। `try/except requests.RequestException` দিয়ে network error ধরা।

**কেন:** এটাই আপনার প্রথম "বাইরের জগতের সাথে কথা বলা"। Week 3-এ LLM API, Week 6-এ tool calling — সব এই প্যাটার্নের ওপর দাঁড়ানো।

**যাচাই:** একটা ফ্রি পাবলিক API (যেমন quotes, weather, jokes) থেকে ডেটা এনে print করতে পারবেন, আর খারাপ URL দিলে crash না করে সুন্দর error message দিতে পারবেন।

**সোর্স:** [ID Stage 0 — "How the web works"]

---

## গুচ্ছ ৫ — Error/Traceback পড়া

### ৫.১ Traceback পড়া
**কী শিখবেন:** Traceback **নিচ থেকে উপরে** পড়া — শেষ লাইনে exception type + message, তার উপরের লাইনগুলো call chain (কোথা থেকে কোথায় গিয়ে ভাঙল)। `File "main.py", line 12` — মানে ওই লাইনে সমস্যা। `^` চিহ্নটা দেখায় ঠিক কোন জায়গায়।

**কেন:** এটা এই সপ্তাহের সবচেয়ে দামি স্কিল। Bug injection রিচুয়াল, agent debug, production incident — সবের প্রথম ধাপ traceback পড়া। যিনি traceback পড়তে জানেন, তিনি AI-র ওপর কম নির্ভর করেন।

**যাচাই:** ইচ্ছাকৃত ভাঙা একটা স্ক্রিপ্টের traceback দেখে বলতে পারবেন — কোন লাইনে, কী exception, কেন।

**সোর্স:** [120D Day 1 — "error message পড়া"] + [IND — debugging discipline]

---

### ৫.২ সাধারণ exception-গুলো চেনা
**কী শিখবেন:** `TypeError` (ভুল টাইপ), `KeyError` (dict-এ key নেই), `IndexError` (list-এ index নেই), `AttributeError` (object-এ attribute নেই), `ValueError` (টাইপ ঠিক কিন্তু মান ভুল, যেমন `int("abc")`), `JSONDecodeError` (JSON ভাঙা), `FileNotFoundError`, `ConnectionError`/`TimeoutError`।

**কেন:** প্রতিটার নাম দেখেই কারণ অনুমান করতে পারলে debug ৫ মিনিটের কাজ হয়ে যায়। `try/except` লেখার সময়ও জানতে হবে কোনটা ধরবেন — সব `Exception` ধরলে আসল bug লুকিয়ে যায়।

**যাচাই:** ৭টা exception-এর প্রতিটার জন্য এক লাইনে বলতে পারবেন "কখন হয়"।

**সোর্স:** [ID Stage 0 — "Python basics" (try/except)] + [120D Day 2-এর try/except-এর পূর্বসূত্র]

---

## সপ্তাহ ১-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** একটা ছোট CLI টুল — ইউজার টার্মিনালে চালাবে, টুলটা একটা ফ্রি পাবলিক API-তে কল করবে (যেমন random quote বা weather), ফলাফল সুন্দর করে print করবে, আর প্রতিটা কলের ফল একটা JSON ফাইলে জমা করবে (history হিসেবে)। ভুল URL বা নেটওয়ার্ক বন্ধ থাকলে crash না করে পরিষ্কার error message দেবে। সাথে **৩টা pytest test** — একটা success path, একটা ভুল status code, একটা malformed JSON।

**কেন এই প্রজেক্ট:** এটা সপ্তাহ ১-এর প্রায় সব টপিক একসাথে প্রয়োগ করে — functions, dict/list, JSON, requests, try/except, logging, `.env` (API key থাকলে), `.gitignore`, Git commit, pytest। InterviewDuniya-র Stage 0-এর বড় build (API → SQLite → search) সপ্তাহ ২-এ SQL শেখার পরে করবেন; এটা তার ছোট precursor।

**সোর্স:** [120D Day 1 — "ছোট CLI টুল, Git commit, ৩টা test"] + [ID Stage 0 build-এর সরলীকৃত রূপ]

---

## ৫টা রিচুয়াল — সপ্তাহ ১-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — একটাই ক্রমবর্ধমান রিপো
**সপ্তাহ ১-এ এটাই সবচেয়ে গুরুত্বপূর্ণ রিচুয়াল, কারণ রিপো এখানেই জন্ম নেয়।**

- GitHub-এ `agent-learning-journey` নামে **public** repo বানান।
- লোকালে clone করে ভেতরে `week01-cli-tool/` ফোল্ডার বানান।
- ভেতরে রাখুন: `main.py`, `test_main.py`, `README.md`, `demo.md`, `bugs.md`, `requirements.txt`, `.gitignore`।
- **এই সপ্তাহে অন্তত একটা branch + PR** করুন (যেমন `week01-setup` branch → main-এ merge)। এতে রিচুয়াল ১ আর Stage 0-এর exit checklist একসাথে টিক হবে।
- এরপরের ২৩ সপ্তাহে শুধু নতুন ফোল্ডার যোগ হবে — কখনো আলাদা repo বানাবেন না।

**সপ্তাহ ১-এ বিশেষ নোট:** এই একবারই সেটআপে একটু বেশি সময় লাগবে (ফোল্ডার বানানো, `.gitignore`, README টেমপ্লেট)। সপ্তাহ ২ থেকে এটা মিনিমাল হবে।

---

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**সপ্তাহ ১-এ প্রথম cycle:** CLI টুলটা কাজ করার পর, নিজে (বা AI-কে বলে) ২টা bug ঢোকান — যেমন (ক) JSON save-এর সময় key-এর নাম ভুল করে দিন, (খ) `try/except`-টা সরিয়ে দিন যাতে network error-এ crash করে। তারপর **আসল কোড না দেখে** traceback পড়ে debug করুন।

`bugs.md`-এ লিখুন:
```
## Bug 1 — [তারিখ]
কী ভেঙেছিল: JSON save-এ "quotes" key-এর বদলে "quote" হয়ে গিয়েছিল
কীভাবে ধরলাম: KeyError: 'quotes' — traceback-এ line 34
কীভাবে ঠিক করলাম: key নাম মিলিয়ে দিলাম
শিক্ষা: dict key সবসময় এক জায়গায় constant হিসেবে রাখব
```

**সাথে (বাইসাপ্তাহিক অংশ):** একটা open-source agent রিপো (যেমন LangGraph বা MCP-র ছোট কোনো রিপো) বেছে নিন। একটা issue বা PR পড়ুন — শুধু বোঝার চেষ্টা করুন "কী ভাঙছিল, কে কী ঠিক করল"। এটা আপনার ২-সপ্তাহ পরের রিচুয়াল ৪-এর জন্য জমি তৈরি করবে।

---

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট
**সপ্তাহ ১-এ এটা পুরোপুরি প্রযোজ্য নয় — এটা সপ্তাহ ৮ থেকে শুরু।** তবে একটা **precursor** করুন: CLI টুল দিয়ে API কল করার সময় একবার মেপে `metrics.md`-এ লিখুন — কত সময় লাগল (latency), response কত বড় (bytes), status code কী। এতে "মাপা" অভ্যাসটা এখনই বীজ বোনা হবে, আর সপ্তাহ ৮-এ লোড টেস্ট শুরু করলে তুলনার baseline পাবেন।

---

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**সপ্তাহ ১-এ এখনো নিজের কোড review-যোগ্য পরিমাণে নেই।** তাই এই সপ্তাহে শুধু **প্রস্তুতি**: রিচুয়াল ২-এর বাইসাপ্তাহিক অংশে যে repo-টা বেছে নিলেন, তার একটা issue-এর comment thread পড়ুন — দেখুন কীভাবে অভিজ্ঞ developer feedback দেয়। সপ্তাহ ২-এ আপনার CLI টুলের ওপর প্রথম আসল review cycle করবেন।

**সোর্স:** [IND]

---

### রিচুয়াল ৫ — সাপ্তাহিক demo note
**সপ্তাহ ১-এ প্রত্যেক দিন না, বরং সপ্তাহের শেষে একবার `demo.md` লিখুন** (৩–৫ লাইন):

```
# Week 1 — CLI Quote Fetcher
কী করে: টার্মিনাল থেকে চালালে quote আনে, JSON-এ history রাখে
কীভাবে চালাবে: python main.py
কী ভাঙা: rate limit-এ 429 এলে retry নেই, শুধু error দেখায়
পরের ধাপ: Week 3-এ LLM API-তে একই প্যাটার্ন প্রয়োগ
```

এই সপ্তাহে screen recording **করবেন না** — সেটা সপ্তাহ ১০ থেকে শুরু। কিন্তু লেখার অভ্যাসটা এখনই শুরু, নাহলে সপ্তাহ ১৬-এ ১৬টা demo একসাথে লিখতে গিয়ে ভয় পাবেন।

---

## সপ্তাহ ১-এর exit gate

সপ্তাহ ২-এ যাওয়ার আগে **কোড না দেখে** নিচের প্রশ্নগুলোর উত্তর দিতে পারলে তবেই এগোবেন (সপ্তাহ ৬-এর গেটের মতোই কঠিন):

1. `"5" + 5` আর `"5" + str(5)` — কোনটা `TypeError`, কেন?
2. একটা list আর একটা dict-এর পার্থক্য এক লাইনে, আর কখন কোনটা বেছে নেবেন?
3. `def fetch(url: str, timeout: int = 10) -> dict:` — এই লাইনে প্রতিটা অংশ কী বলছে?
4. একটা traceback দেখে বলুন কোন লাইনে ভাঙল, কী exception, কেন।
5. `.env` ফাইল কী কাজে, আর কেন এটা `.gitignore`-এ থাকা বাধ্যতামূলক?
6. `git branch` আর `git checkout -b` (বা `git switch -c`) — কী পার্থক্য, কখন কোনটা?
7. একটা API-তে গিয়ে 404 আর 401 পেলে — কোনটা retry করবেন, কোনটা করবেন না, কেন?
8. `venv` কী কাজ করে, আর না থাকলে কী সমস্যা হয়?

৮টার মধ্যে ৭টা পারলেই সপ্তাহ ২-এ যান। ৬ বা কম হলে, যে টপিকগুলোতে আটকেছেন সেগুলো একবার আবার দেখে নিন — বিশেষ করে traceback আর dict/list, কারণ সপ্তাহ ২-এর পুরোটা এদের ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Variables/types/list/dict/loops/functions | ID Stage 0 "Python basics" | 120D Day 1 |
| venv/pip/project structure/type hints/logging/.env | ID Stage 0 "Python for real projects" | — |
| Terminal ও Git (init→PR) | ID Stage 0 "Command line and Git" | — |
| Client-server/HTTP/status codes/JSON/requests | ID Stage 0 "How the web works" | — |
| Traceback পড়া, exception চেনা | 120D Day 1 "error message পড়া" | IND (debugging discipline) |
| pytest (৩টা test) | 120D Day 7-এর practice (প্রস্তুতি) | ID Stage 1 "Testing"-এর precursor |
| Repo structure (রিচুয়াল ১) | IND | — |

**শেষ কথা:** এই সপ্তাহে "সব পারলাম" না হলেও সমস্যা নেই — কিন্তু traceback পড়া আর dict/list যেন পাকা হয়। বাকি সব তার ওপর দাঁড়ানো। সপ্তাহ ২-এ OOP, JSON file, SQL, আর pytest আসবে — যেটা এই সপ্তাহের ভিত্তির ওপর সরাসরি বসবে।
