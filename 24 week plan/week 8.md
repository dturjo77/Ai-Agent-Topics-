# সপ্তাহ ৮ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ৭-এর Agent API-কে **প্রোডাকশন-স্তরে** নেওয়া — JWT auth, PostgreSQL + Redis, background worker (queue), `docker compose`-এ পুরো stack — یعنی InterviewDuniya-র **Stage 1 সম্পূর্ণ করা**; আর একইসাথে **RAG-এর ভিত্তি শুরু** — embedding, document processing, chunking, metadata — যেটা সপ্তাহ ৯-এর ChromaDB-র জন্য লাগবে।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 1]** = InterviewDuniya "Backend engineering for AI apps" (Auth and secrets, Data stores, Queues, Docker), **[ID Stage 3]** = "RAG: giving LLMs your knowledge" (Embeddings, Document processing), **[120D Day 15/16/30/45]** = Day 15 (Chunking), Day 16 (Embeddings ও Similarity), Day 30/45 (Docker), **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস।

> **সতর্কতা — এই সপ্তাহ সবচেয়ে ভারী:** এখানে **দুই ট্র্যাক** একসাথে — (ক) Stage 1-এর বাকি টিক (auth, DB, queue, Docker), (খ) Stage 3-এর প্রথম অংশ (embedding, chunking)। ১২০ দিনের প্ল্যানে এটা এক সপ্তাহে কম্প্রেস করা আছে। দুই ট্র্যাকের মধ্যে **ব্যাকএন্ড প্রথমে** (গুচ্ছ ১–৪), **RAG ভিত্তি পরে** (গুচ্ছ ৫–৮)। সময় কম পড়লে RAG অংশের শেষ টপিকগুলো (parent-child chunking, OCR) সপ্তাহ ৯-এর প্রথম দিকে টেনে নেওয়া যাবে — কিন্তু **embedding call + fixed/heading chunking + metadata** সপ্তাহ ৯-এর আগে পাকা হতে হবে।

> **সপ্তাহ ৭-এর সাথে সংযোগ:** `app/main.py`-তে `Depends` DI, Pydantic schemas, SSE streaming — সব আছে। এই সপ্তাহে সেখানেই JWT dependency যোগ হবে, storage SQLite থেকে PostgreSQL-এ যাবে, Redis cache যোগ হবে, background worker আসবে, আর `docker compose up`-এ পুরো stack উঠবে। `agent_trace.jsonl` ও cost logging চলবে।

---

## গুচ্ছ ১ — Auth ও Secrets (누কে ঢুকতে দেবেন)

### ১.১ API Keys (নিজের API-র জন্য)

**কী শিখবেন:** আপনার API-তে ক্লায়েন্ট (script/অন্য service) ঢুকতে চাইলে একটা shared secret — header-এ পাঠায় (`X-API-Key: sk-...`), আপনি validate করেন। কৌশল:
- **Issue:** প্রতিটা client-এর জন্য আলাদা key; DB-তে **hash করে** রাখুন (plaintext নয় — `sha256` বা `argon2`), prefix+hash (e.g., `key_id: prefix` দেখিয়ে DB-তে খুঁজুন)।
- **Validate:** header থেকে key নিন → hash করুন → DB-তে মেলান → client identity পান (rate limit/audit-এর জন্য)।
- **Rotation/revoke:** পুরোনো key-র `revoked_at` সেট করুন; নতুন key দিন — downtime ছাড়া।
- **Scope:** key-তে permission বাঁধুন (`read`, `write`) — least privilege (সপ্তাহ ১৮-এর precursor)।

```python
from fastapi import Header, HTTPException

def require_api_key(x_api_key: str = Header(...)):
    key_hash = hashlib.sha256(x_api_key.encode()).hexdigest()
    row = db.get_api_key_by_hash(key_hash)
    if not row or row.revoked_at:
        raise HTTPException(401, "Invalid or revoked API key")
    return row   # {client_id, scopes}
```

**কেন:** মেশিন-টু-মেশিন (script, অন্য service, webhook) কলের জন্য API key সবচেয়ে সরল উপায়; সপ্তাহ ১৪-এর MCP server-এ remote server auth (OAuth এর পাশাপাশি); সপ্তাহ ১৮-এর "each agent has its own identity" — API key ভিত্তিরই পরিণত রূপ। InterviewDuniya Stage 1: *"API keys and JWT tokens"*।

**যাচাই:** একটা endpoint `/notes`-এ `Depends(require_api_key)` বসান — header ছাড়া `401`/`403`, ভুল key `401`, সঠিক key `200`। DB-তে key plaintext আছে কি না দেখুন (থাকা যাবে না)। revoke করে দেখুন সাথে সাথে `401`।

**সোর্স:** [ID Stage 1 — "Auth and secrets": API keys and JWT tokens] + [IND — key hashing/rotation]

---

### ১.২ JWT Tokens (Login → Protected Endpoint)

**কী শিখবেন:** JWT = **তিন অংশের signed string** — `header.payload.signature` (base64url-encoded, `.` দিয়ে আলাদা)।
- **Header:** algorithm (`HS256`/`RS256`) ও type (`JWT`)।
- **Payload (claims):** `sub` (user id), `exp` (expiry, Unix ts), `iat` (issued at), `scope`/`role` — যা চান।
- **Signature:** header+payload-কে secret (HS256) বা private key (RS256) দিয়ে sign — **কেউ payload বদলালে signature মিলবে না**।

**Login → issue → verify প্যাটার্ন:**
```python
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError   # বা pyjwt

SECRET = settings.JWT_SECRET      # .env থেকে — কখনো কোডে নয়
ALGO = "HS256"

def create_access_token(user_id: str, expires_minutes: int = 30) -> str:
    payload = {"sub": user_id, "iat": datetime.now(timezone.utc),
               "exp": datetime.now(timezone.utc) + timedelta(minutes=expires_minutes)}
    return jwt.encode(payload, SECRET, algorithm=ALGO)

@app.post("/auth/login")
def login(body: LoginRequest):
    user = verify_username_password(body.username, body.password)  # bcrypt hash মিলিয়ে
    if not user:
        raise HTTPException(401, "Bad credentials")
    return {"access_token": create_access_token(user.id), "token_type": "bearer"}

def get_current_user(authorization: str = Header(...)):
    if not authorization.startswith("Bearer "):
        raise HTTPException(401, "Missing bearer token")
    token = authorization.removeprefix("Bearer ")
    try:
        payload = jwt.decode(token, SECRET, algorithms=[ALGO])
        return payload["sub"]
    except JWTError:
        raise HTTPException(401, "Invalid or expired token")

@app.get("/notes")
def list_notes(user: str = Depends(get_current_user)):
    ...
```
**গুরুত্বপূর্ণ:**
- **Password কখনো plaintext নয়** — `bcrypt`/`argon2` দিয়ে hash; `verify_password` এ hash মেলান।
- **Token verify = decode + signature check + expiry check** — `jwt.decode` দুটোই করে (`exp` পেরোলে `ExpiredSignatureError`)।
- **Short-lived token** (৩০ মিনিট) — সপ্তাহ ১৮-এর "short-lived tokens" ধারণা।
- **`sub` claim** = কে; আপনার সব endpoint-এ এই `user` দিয়ে row-level access নিয়ন্ত্রণ করুন (সপ্তাহ ১০-এর "per-user permissions" precursor)।

**কেন:** সপ্তাহ ৭-এর endpoint-গুলো auth ছাড়া ছিল — Stage 1 exit checklist: *"Endpoints protected with JWT"*। সপ্তাহ ৮-এর Notes API-র প্রতিটা user-এর নিজের notes (row-level) — JWT `sub` দিয়েই সেটা; সপ্তাহ ১৪-এর OAuth2 delegation (user-এর হয়ে agent-এর কাজ); সপ্তাহ ১৮-এর agent identity/token exchange — JWT-রই generalization। InterviewDuniya Stage 1-এর সবচেয়ে কমন backend প্রশ্ন।

**যাচাই:** `/auth/login` → token; `/notes` header ছাড়া `401`; `Authorization: Bearer <token>` দিয়ে `200`। expiry ১ মিনিট সেট করে ৬১ সেকেন্ড পরে কল করুন — `401` (expired) আসে কি না। Token-এর payload signature বদলে দেখুন (এক অক্ষর ঘুরিয়ে) — `401` আসে কি না।

**সোর্স:** [ID Stage 1 — "Auth and secrets": API keys and JWT tokens] + [ID Stage 18 — short-lived tokens (precursor)]

---

### ১.৩ OAuth 2.0 Concepts ("Sign in with Google")

**কী শিখবেন:** OAuth2 = **authorization framework** — "তৃতীয় পক্ষকে আমার হয়ে কাজ করার সীমিত অনুমতি দেওয়া"। মূল ধারণা ও flow:
- **Authorization Code Flow (সবচেয়ে কমন, user-facing):** user → Google login → callback-এ `code` → আপনার server `code`+`client_secret` বিনিময়ে Google থেকে `access_token` (এবং প্রায়ই `id_token` JWT) নেয় → token দিয়ে user info।
- **Client Credentials Flow (machine-to-machine):** user নয় — আপনার service নিজের `client_id`+`client_secret` দিয়ে token নেয়।
- **Roles:** resource owner (user), client (আপনার app), authorization server (Google), resource server (Google API)।
- **Scopes:** কী কী করার অনুমতি — `openid`, `email`, `profile`, `https://www.googleapis.com/auth/drive.readonly`।
- **Refresh token:** access token short-lived; refresh token দিয়ে নতুন।
- **OAuth2 বনাম JWT:** OAuth2 হলো *কীভাবে অনুমতি নেবেন* (framework); JWT হলো *token-এর একটা ফরম্যাট* — OAuth2-র access token JWT হতে পারে (অথবা opaque string)।

**FastAPI-তে:** `fastapi.security.OAuth2PasswordBearer` — "Bearer token" scheme-কে Swagger UI-র "Authorize" বাটনে দেখায়, UI থেকে token দিয়ে try করা যায়। `OAuth2PasswordBearer(tokenUrl="/auth/login")` + `Depends` — একই `get_current_user` Dependency।

**এই সপ্তাহে গভীর বাস্তবায়ন নয়** — ধারণা + token validate করার প্যাটার্ন (HTTPBearer)। "Sign in with Google" интеграция সপ্তাহ ১৪-এর "OAuth for remote MCP servers" ও সপ্তাহ ১৫-এর "OAuth delegation" —那时的main topic।

**কেন:** সপ্তাহ ১৪-এর "OAuth for remote servers" — MCP remote server-এ OAuth; সপ্তাহ ১৫-এর "acting on behalf of a user (OAuth delegation, token exchange)"; সপ্তাহ ১৬-এর "SSO with Entra ID or Okta" (enterprise identity)। সপ্তাহ ৮-এ концепт না বুঝলে সপ্তাহ ১৪-এর OAuth flow আটকে যাবে। InterviewDuniya Stage 1: *"OAuth 2.0 concepts (like 'Sign in with Google')"*।

**যাচাই:** এক লাইনে বলতে পারবেন — Authorization Code flow-এ ৪টা ধাপ কী (user→Google→code→token)। OAuth2 আর JWT-এর পার্থক্য এক বাক্যে। `OAuth2PasswordBearer` Swagger UI-তে authorize বাটন দেখায় কি না দেখুন।

**সোর্স:** [ID Stage 1 — "Auth and secrets": OAuth 2.0 concepts] + [ID Stage 7/15 — OAuth for MCP/delegation (precursor)]

---

### ১.৪ Secrets Management (এখনও কোডে নয় — আরও জোর করে)

**কী শিখবেন:** সপ্তাহ ১-এ `.env` + `.gitignore` শিখেছেন। এখন **production-স্তরের** নিয়ম:
- **`.env` = dev only।** Production-এ environment variable/secret manager থেকে — কোডে, Git-এ, Dockerfile-এ, compose ফাইলে **কখনো hard-code নয়**।
- **Secret manager কী:** HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault — central storage + rotation + audit + access policy। ছোট প্রজেক্টে: CI/CD-র secret store (GitHub Actions secrets) + runtime env vars।
- **Rotation:** periodic বা incident-এ key/token বদল — পুরোনো invalid।
- **"Never in prompts"**: সপ্তাহ ১৮-এর নিয়ম — LLM-এর prompt/log/tool result-এ secret কখনো নয় (leak channel)। log-এ masking (`sk-...abc` শেষ ৪ অক্ষর)।
- **Docker/CI-তে:** compose-এ env interpolate (`${JWT_SECRET}` host env থেকে); CI-তে GitHub Secrets → env; `.env`的体积 ডিপোতে নয় (`.dockerignore`-এ `.env`)।

**কেন:** সপ্তাহ ১৮-এর "Secrets management: Vault and cloud secret managers; Never put secrets in prompts" — সরাসরি এই গুচ্ছের পরিণত রূপ; সপ্তাহ ১৬-এর deployment (CI/CD, Kubernetes secrets, Helm); সপ্তাহ ৯-এর `OPENAI_API_KEY` + DB password + JWT secret — সব এক জায়গায় manage। Stage 1-এর "keeping secrets in .env files and secret managers, never in code" — আজ এটাই।

**যাচাই:** `git log -p`-এ কোনো secret/password/key আছে কি না (নেই — যাচাই করুন); `.dockerignore`-এ `.env` আছে কি না; compose-এ `JWT_SECRET: ${JWT_SECRET}` (host env থেকে) আছে কি না, hard-coded নয়। log-এ secret masked হয় কি না (print করুন, দেখুন)।

**সোর্স:** [ID Stage 1 — "Auth and secrets": Keeping secrets in .env files and secret managers, never in code] + [ID Stage 12 — "Secrets management: Vault... Never put secrets in prompts" (precursor)]

---

## গুচ্ছ ২ — Data Stores (কোন ডেটা কোথায় রাখবেন)

### ২.১ PostgreSQL (বিজনেস ডেটার জন্য)

**কী শিখবেন:** PostgreSQL = প্রোডাকশন-স্তরের relational DB — সপ্তাহ ২-এর SQLite-র "বড় ভাই" (একই SQL, JOIN, transaction; কিন্তু concurrent access, indexing, replication, আরও টাইপ)। Python থেকে: `psycopg[binary]` (sync) বা `asyncpg`/`psycopg` async (সপ্তাহ ৭-এর async-এর সাথে) — অথবা ORM (`SQLAlchemy`)। এই সপ্তাহে ORM বাধ্যতামূলক নয় — raw SQL + connection pool 충분 (`psycopg`-র `ConnectionPool`)।
```python
import psycopg
from psycopg.rows import dict_row

conn = psycopg.connect(settings.DATABASE_URL, row_factory=dict_row)
with conn.cursor() as cur:
    cur.execute("SELECT id, title FROM notes WHERE user_id = %s", (user_id,))
    rows = cur.fetchall()
conn.commit()
```
**গুরুত্বপূর্ণ:** placeholder **`%s`** (SQLite-র `?` নয়!) — parameterized query একই ধারণা। **Connection pool** — প্রতি request-এ নতুন connection খরচ; pool reuse করুন। **Schema migration** ধারণা — schema বদলালে migration ফাইল (`alembic` বা হাতে `.sql`) — সপ্তাহ ১৬-এর CI/CD-তে। **Docker-এ PostgreSQL** — গুচ্ছ ৪-এর compose-এ `postgres:16` service।

**কেন:** সপ্তাহ ৮-এর Notes API-তে notes/users SQLite থেকে PostgreSQL-এ migrat — Stage 1 build *"FastAPI, PostgreSQL, Redis cache, JWT login, a background worker... with docker compose"*। সপ্তাহ ১০-এর RAG-এ chunks/documents-এর জন্য pgvector (PostgreSQL এক্সটেনশন — সপ্তাহ ৯-এর "When PostgreSQL with pgvector is enough")। সপ্তাহ ১৬-এর enterprise data platform (lakehouse, data contracts) — relational ভিত্তির ওপর।

**যাচাই:** SQLite-র `?` placeholderকে PostgreSQL-এ `%s`-এ বদলান (ভুল হলে error); একটা table বানিয়ে insert/select/JOIN করুন; pool দিয়ে দুটো concurrent request চালিয়ে দেখুন connection reuse হয় কি না। docker compose-এ Postgres service উঠিয়ে `psql` দিয়ে ঢুকে দেখুন।

**সোর্স:** [ID Stage 1 — "Data stores you will meet": PostgreSQL for business data] + [ID Stage 3 — pgvector (precursor), ID Stage 16 data platform (precursor)]

---

### ২.২ Redis (Cache ও Rate Limiting)

**কী শিখবেন:** Redis = **in-memory key-value store** — দ্রুত (মাইক্রোসেকেন্ড), TTL (expiry) সহ। ব্যবহার: (ক) **caching** — দামি query/embedding/compute-এর ফল কিছুক্ষণ রাখা; (খ) **rate limiting** — "প্রতি user-এর মিনিটে ১০ request" (counter + `INCR` + `EXPIRE`); (গ) session/token blocklist (revoked JWT); (ঘ) queue broker (Celery/RQ — গুচ্ছ ৩)।
```python
import redis.asyncio as redis

r = redis.from_url(settings.REDIS_URL, decode_responses=True)

# cache
cached = await r.get(f"note:{note_id}")
if cached:
    return json.loads(cached)
note = await db_get_note(note_id)
await r.set(f"note:{note_id}", json.dumps(note), ex=300)   # 5 মিনিট TTL

# rate limit (per user, per minute)
key = f"rl:{user_id}:{int(time.time() // 60)}"
count = await r.incr(key)
if count == 1:
    await r.expire(key, 60)
if count > 10:
    raise HTTPException(429, "Rate limit exceeded")
```
**সতর্কতা:** Redis **in-memory** — restart-এ volatile ডেটা হারায় (persistence config AOF/RDB আছে, কিন্তু cache হিসেবে ভাবুন)। Cache invalidation — note update/delete-এ `r.delete(f"note:{note_id}")` (নইলে পুরোনো ডেটা)।

**কেন:** Stage 1 build-এ *"Redis cache"* ও *"rate limiting"*; সপ্তাহ ৮-এর queue broker = Redis; সপ্তাহ ১৭-এর alert "cost spikes" — rate limit সীমায়; সপ্তাহ ১৯-এর cost cutting — prompt caching-এর ধারণা (Redis-এ response cache করার মতোই)। InterviewDuniya Stage 1 "Redis for caching and rate limiting"।

**যাচাই:** `GET /notes/{id}` দুইবার — দ্বিতীয়বার Redis থেকে (DB hit কমল কি না log-এ দেখুন); note update করার পর cache miss হয় কি না। rate limit — ১ মিনিটে ১১তম request-এ `429` আসে কি না।

**সোর্স:** [ID Stage 1 — "Data stores you will meet": Redis for caching and rate limiting] + [ID Stage 1 build]

---

### ২.৩ Object Storage (S3/MinIO) ও NoSQL (কখন ফিট)

**কী শিখবেন:** **Object storage** = ফাইল/blob (ছবি, PDF, অডিও, বড় ডকুমেন্ট) রাখার জায়গা — S3 (AWS), MinIO (self-hosted S3-compatible), GCS, Azure Blob। MongoDB/Redis-তে ফাইল নয় — DB-তে শুধু **reference** (`s3_key`/URL) রাখুন; ফাইল object storage-এ। বড় ফাইল DB-তে রাখলে backup/size সমস্যা। **Presigned URL** — সাময়িক download/upload URL (auth bypass নয় — টাইম-বাউন্ড অনুমতি)। **MinIO** — লোকাল/dev-এ S3-এর মতো (docker compose-এ `minio/minio`)।
**NoSQL (MongoDB, DynamoDB)** — когда ফিট: schema-loosely-changing document (নেস্টেড JSON, দ্রুত prototyp), massive scale key-value (DynamoDB), event log। **कब নয়:** relational/queries/JOIN/transactions দরকার হলে (তখন PostgreSQL)। **নিয়ম:** "কোন ডেটা কোথায়" সিদ্ধান্ত — Access pattern আগে ভাবুন।

**কেন:** সপ্তাহ ৮-এর RAG ingestion-এ PDF/ডকুমেন্ট object storage-এ (MinIO/S3), DB-তে শুধু `doc_id, path, metadata`; সপ্তাহ ১০-এর "incremental indexing, deleting outdated documents" — object storage + DB sync; সপ্তাহ ১৬-এর enterprise data platform; Stage 1 "Object storage (S3 or MinIO) for files"।

**যাচাই:** compose-এ MinIO service যোগ করুন; একটা PDF upload করে ফেরত URL/key পান; DB-তে শুধু key আছে কি না দেখুন। ৩টা ক্ষেত্র দিন (ছবি, note, event log) — কোন store (Postgres/Redis/S3/NoSQL) ও কেন, এক লাইনে বলুন।

**সোর্স:** [ID Stage 1 — "Data stores you will meet": Object storage (S3 or MinIO) for files; NoSQL (MongoDB, DynamoDB) and when it fits] + [ID Stage 3 — document storage (precursor)]

---

## গুচ্ছ ৩ — Queues ও Background Workers

### ৩.১ Message Queue — ধারণা

**কী শিখবেন:** Message queue = **producer → queue → consumer** প্যাটার্ন। Producer কাজের বার্তা পাঠায় ("এই PDF ingest করো"), queue রাখে, consumer (worker process) তুলে নেয় ও চালায়। মূল ধারণা:
- **Decoupling:** API দ্রুত response দেয়; দীর্ঘ কাজ queue-তে — worker পরে চালায়।
- **Durability:** queue ডেটা রাখে — worker crash হলে কাজ হারায় না (ack না দিলে আবার আসে — **at-least-once**)।
- **Acknowledgment:** worker সফল হলে ack — নইলে queue আবার deliver করে (তাই **idempotent** worker দরকার)।
- **At-least-once vs exactly-once:** কমন queue-গুলো at-least-once (কাজ দুইবার হতে পারে); exactly-once কঠিন/ব্যয়বহুল — তাই worker **idempotent** বানান (একই job id দুইবার চালালেও ফল একই)।
- **Retry + DLQ:** worker fail → কয়েকবার retry → তারপর Dead-Letter Queue-তে (বিশ্লেষণের জন্য)।

**কেন:** সপ্তাহ ৭-এর `BackgroundTasks` (same process, হারায়) — এর বড় ভাই queue; সপ্তাহ ১৫-এর durable execution (Temporal/Step Functions — একই ধারণা, আরও শক্তিশালী); সপ্তাহ ১৭-এর "Slow and flaky, simplified" (ID Stage 10 Q47); সপ্তাহ ১৪-এর MCP "long-running tasks"; Stage 1 exit checklist: *"A long task handed to a background worker through a queue"*।

**যাচাই:** `BackgroundTasks` আর queue-র পার্থক্য ৩টা বুলেটে বলতে পারবেন (process, durability, scaling)। At-least-once মানে কী — worker idempotent না হলে কী হয়, উদাহরণ দিন।

**সোর্স:** [ID Stage 1 — "Queues and background workers": What a message queue is] + [ID Stage 15 — durable execution (precursor)]

---

### ৩.২ Celery / RQ (বাস্তব worker)

**কী শিখবেন:** **RQ** (Redis Queue) — সরল, Redis broker-এ Python function enqueue করে; **Celery** — বেশি শক্তিশালী (broker: Redis/RabbitMQ; retries, scheduling, chains)। দুটোরই মডেল এক: **task function + worker process + result backend**।
```python
# tasks.py — RQ সংস্করণ (সরল)
from redis import Redis
from rq import Queue

q = Queue(connection=Redis.from_url(settings.REDIS_URL))

def ingest_document(doc_id: str):
    # দীর্ঘ কাজ: PDF parse → chunks → embeddings → DB
    ...

# API-তে enqueue
@app.post("/documents/{doc_id}/ingest")
def start_ingest(doc_id: str, user=Depends(get_current_user)):
    job = q.enqueue(ingest_document, doc_id, job_timeout="10m")
    return {"job_id": job.id, "status": "queued"}

@app.get("/jobs/{job_id}")
def job_status(job_id: str):
    job = q.fetch_job(job_id)
    return {"status": job.get_status(), "result": job.result if job.is_finished else None}
```
**Worker চালানো:** `rq worker` (বা `celery -A tasks worker --loglevel=info`) — আলাদা process (container-এ আলাদা service — গুচ্ছ ৪)। **Status polling:** client `job_id` নিয়ে `/jobs/{id}`-তে polling (বা webhook/SSE — সপ্তাহ ৭-এর SSE)।
**Celery:** `@celery_app.task(bind=True, max_retries=3, autoretry_for=(...))` — retry built-in; `chain`/`group`; result backend (`redis://`); Beat scheduler — periodic tasks। এই সপ্তাহে RQ দিয়ে শুরু করুন (সরল) — концепт এক, Celery-তে বদলানো সহজ।

**কেন:** সপ্তাহ ৮-এর Notes API/ingest-এ দীর্ঘ কাজ worker-এ — Stage 1 build *"a background worker"* + exit checklist *"A long task handed to a background worker through a queue"*; সপ্তাহ ১০-এর ingestion pipeline (incremental indexing — batch/background); সপ্তাহ ১৬-এর deployment (worker scaling, Kubernetes); সপ্তাহ ১৯-এর reliability (retry, DLQ)।

**যাচাই:** `/documents/{id}/ingest` → `job_id` সাথে সাথে; worker log-এ কাজ চলছে (API blocked নয়); `/jobs/{id}` polling-এ `queued → started → finished`; worker বন্ধ রেখে enqueue করুন → পরে worker চালু করলে কাজ চলবে (durability)।

**সোর্স:** [ID Stage 1 — "Queues and background workers": Celery or RQ workers] + [ID Stage 1 exit checklist]

---

### ৩.৩ Kafka / RabbitMQ / SQS (কনসেপ্ট লেভেল) ও Long Tasks

**কী শিখবেন:** তিনটে ভিন্ন ধরনের queue — পার্থক্য জানুন:
- **RabbitMQ:** traditional message broker — task queue, routing (exchange/queue/binding), at-least-once — Celery-র কমন broker।
- **Kafka:** distributed **event log** — append-only stream, partition, consumer group, replay (পুরোনো event আবার পড়া যায়)। Many consumers একই stream পড়তে পারে। Event-driven architecture-র ভিত্তি (সপ্তাহ ১৬-এর enterprise integration: Kafka events)।
- **SQS:** AWS-এর managed queue (standard/FIFO) — serverless-এর সাথে ভালো, scaling সহজ।
**কখন কোনটা (কনসেপ্ট):** task queue (একবার চালাও) → RabbitMQ/RQ/SQS; event stream (many consumers, replay, ordering) → Kafka; AWS ecosystem → SQS। **এই সপ্তাহে** গভীর নয় — কী পার্থক্য ও কখন কোনটা বোঝা।
**Long tasks:** API-তে দীর্ঘ কাজ (PDF ingest, eval run) enqueue → `202 Accepted` + `job_id` (সঠিক status code — সপ্তাহ ৭) → polling/webhook। API request-এর ভেতরে দীর্ঘ কাজ নয় (timeout, worker blocked)।

**কেন:** সপ্তাহ ১৬-এর "legacy systems via APIs, events (Kafka)"; সপ্তাহ ১৭-এর "events, queues, schedules" (ID Stage 1 Q39); সপ্তাহ ১৫-এর durable execution; সপ্তাহ ১৪-এর "A2A tasks/messages/streaming" — async task concept।

**যাচাই:** একটা টেবিলে ৪টা queue (RQ, RabbitMQ, Kafka, SQS) — durability, ordering, replay, when-to-use। "API-তে দীর্ঘ কাজ" — কেন `202` + `job_id` সঠিক, `200`+ব্লকিং কেন ভুল — ব্যাখ্যা করুন।

**সোর্স:** [ID Stage 1 — "Queues and background workers": Kafka, RabbitMQ and SQS at concept level] + [ID Stage 16 — Kafka events (precursor)]

---

## গুচ্ছ ৪ — Docker (এক 명령ে পুরো stack)

### ৪.১ Dockerfile, Images, Containers

**কী শিখবেন:** **Image** = ফাইলসিস্টেম + instructions (blueprint); **Container** = image-এর চলমান instance। `Dockerfile` লিখে image বানান:
```dockerfile
# ---- build stage ----
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ---- runtime stage (smaller image) ----
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY app ./app
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```
**মূল ধারণা:**
- **Layers ও cache:** প্রতিটা instruction একটা layer; `COPY requirements.txt` আগে + `pip install` তারপর (`COPY app` পরে) — কোড বদলালে dependency layer cache থেকে আসে (দ্রুত build)।
- **Multi-stage build:** build-এ দরকার (compiler, dev deps) — runtime image থেকে বাদ; চূড়ান্ত image ছোট, নিরাপদ (কম attack surface)।
- **`.dockerignore`:** `.env`, `.venv`, `__pycache__`, `.git`, `*.db`, `tests/` — image-এ অপ্রয়োজনীয়/সিক্রেট যাবে না।
- **`0.0.0.0` host:** container-এর ভেতরে `127.0.0.1` নয় — নইলে container-এর বাইরে থেকে পৌঁছানো যায় না।
- **`PYTHONUNBUFFERED=1`:** log সাথে সাথে (বাফার নয় — dev/debug-এ দরকার)।
- **Non-root user:** `RUN useradd ... USER appuser` — security-র প্রাথমিক ধাপ (সপ্তাহ ১৮-এর sandboxing precursor)।

**কেন:** Stage 1 exit checklist: *"Whole stack (app, PostgreSQL, Redis) starts with docker compose up"*; সপ্তাহ ১৬-এর Kubernetes deployment (একই image, Helm chart); সপ্তাহ ১৮-এর sandbox (containers/gVisor — Docker image-র concept-এর পরিণত রূপ); সপ্তাহ ১-এর "package an app so it runs the same everywhere"।

**যাচাই:** `docker build -t notes-api .` → `docker run -p 8000:8000 --env-file .env notes-api` → `/health` কাজ করে। Image size দেখুন (`docker images`) — slim+multi-stage-এ ছোট। `.dockerignore` ছাড়া build করলে size বাড়ে কি না দেখুন। `docker exec -it <id> whoami` — root নয় কি না।

**সোর্স:** [ID Stage 1 — "Docker": Dockerfile, images and containers] + [ID Stage 16 — Kubernetes (precursor)]

---

### ৪.২ docker compose — app + PostgreSQL + Redis + worker

**কী শিখবেন:** `docker-compose.yml` — এক 명령ে একাধিক container (service) একসাথে:
```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: notes
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: notes
    volumes:
      - pgdata:/var/lib/postgresql/data      # ডেটা persist — restart-এ হারায় না
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U notes"]
      interval: 5s
      retries: 10
  redis:
    image: redis:7
    # healthcheck omitted for brevity
  app:
    build: .
    environment:
      DATABASE_URL: postgresql://notes:${POSTGRES_PASSWORD}@db:5432/notes
      REDIS_URL: redis://redis:6379/0
      JWT_SECRET: ${JWT_SECRET}
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
  worker:
    build: .
    command: ["rq", "worker", "--url", "redis://redis:6379/0"]
    environment:
      DATABASE_URL: postgresql://notes:${POSTGRES_PASSWORD}@db:5432/notes
      REDIS_URL: redis://redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
volumes:
  pgdata:
```
**মূল ধারণা:**
- **Service name = hostname:** `app` থেকে DB-তে `db:5432` (localhost নয় — container-নেটওয়ার্কে service নামই DNS)।
- **`volumes`:** DB ডেটা host volume-এ persist — `docker compose down` (volume না মোছা) পরেও থাকে।
- **`depends_on` + `healthcheck`:** `app` আগে উঠলে DB-ready নয় — `service_healthy` শর্ত।
- **`environment`:** `${VAR}` host env/.env থেকে interpolate — secret compose ফাইলে hard-code নয়।
- **এক 명령:** `docker compose up --build` → db, redis, app, worker একসাথে; `docker compose down`।
- **`.env` (compose) বনাম `.env` (app):** compose নিজে `.env` পড়ে `${}` interpolate-এ — কিন্তু app-এর `environment`-এ স্পষ্ট pass করুন।

**কেন:** Stage 1 exit checklist: *"Whole stack (app, PostgreSQL, Redis) starts with docker compose up"*; সপ্তাহ ১৬-এর staging/prod deployment (Helm/Kubernetes — compose-এর পরিণত রূপ); সপ্তাহ ১৬-এর CI/CD (GitHub Actions-এ compose দিয়ে integration test)।

**যাচাই:** `docker compose up --build` → `http://localhost:8000/docs` কাজ করে; `docker compose down && docker compose up` → ডেটা থাকে (volume); app container থেকে `psql`/`redis-cli` দিয়ে service-এ পৌঁছানো যায় কি না; DB বন্ধ থাকলে `app` fail করে না — healthcheck-এর পর ওঠে (উল্টো করে দেখুন — `depends_on` ছাড়া fail-এর সম্ভাবনা)।

**সোর্স:** [ID Stage 1 — "Docker": docker compose to run app, database and Redis together] + [ID Stage 1 exit checklist]

---

## গুচ্ছ ৫ — Embeddings (RAG-এর প্রথম ইট)

> **এই থেকে RAG ভিত্তি শুরু** — Stage 3-এর প্রথম অংশ। গভীর RAG (hybrid search, rerank, GraphRAG) সপ্তাহ ৯–১০-এ।

### ৫.১ Embedding Models (কোনটা)

**কী শিখবেন:** টেক্সট → vector (সপ্তাহ ৩-এর ধারণা, এখন আসল call)। প্রধান বিকল্প:
- **OpenAI:** `text-embedding-3-small` (1536 dim, সস্তা), `text-embedding-3-large` (3072 dim, ভালো)।
- **Cohere:** `embed-english-v3`, `embed-multilingual-v3` — retrieval-উদ্দেশ্যে বিশেষ টিউন করা।
- **BGE** (BAAI — open-source, নিজে চালানো যায় — সপ্তাহ ১১-এর on-prem), **multilingual E5** (বাংলা/হিন্দিসহ ১০০ ভাষা)।
- **dimensions:** vector-এর উপাদান সংখ্যা (768, 1024, 1536, 3072...) — বড় dim = выразительный কিন্তু দামি/ধীর/বেশি জায়গা।
- **কোনটা বাছে:** বাংলা ডেটার জন্য multilingual মডেল (E5/BGE-multilingual); 영어-only + দ্রুত শুরু: OpenAI small; on-prem প্রয়োজন হলে open-weight (BGE/Multilingual E5)।
- **API call:** batch (একাধিক টেক্সট এক call-এ — দ্রুত/সস্তা) বনাম single; max token per input; rate limit।

```python
from openai import OpenAI
client = OpenAI()

resp = client.embeddings.create(
    model="text-embedding-3-small",
    input=["প্রথম টেক্সট", "দ্বিতীয় টেক্সট"],   # batch
)
vectors = [d.embedding for d in resp.data]     # list[list[float]]
print(len(vectors[0]))   # 1536
```

**কেন:** সপ্তাহ ৯-এর ChromaDB-তে এই vector-ই collection-এ ঢুকবে, query-ও embedding → similarity; সপ্তাহ ১০-এর hybrid search + reranking; সপ্তাহ ১১-এর retrieval evaluation; Stage 3-এর RAG। ভুল embedding মডেল (ভাষা/ডোমেইনে অমানানসই) = সব RAG ভুল — দামি সিদ্ধান্ত।

**যাচাই:** দুই বাংলা বাক্য embed করে cosine similarity বের করুন — কাছাকাছি অর্থে বেশি score আসে কি না। একটি ইংরেজি+বাংলা জোড়া মিলিয়ে দেখুন (multilingual মডেলে ভালো, انگلیسی-only মডেলে দুর্বল)। `dimensions` প্যারামিটার (OpenAI — dim কমানো যায়) দিয়ে দেখুন score/আকার trade-off।

**সোর্স:** [ID Stage 3 — "Embeddings": Embedding models (OpenAI, Cohere, BGE, multilingual E5)] + [120D Day 16 — "Embeddings ও Similarity"] + [ID Stage 3 — "Dimensions and similarity search"]

---

### ৫.২ Dimensions ও Similarity Search (এখনও index নয়)

**কী শিখবেন:** দুই vector-এর closeness = **cosine similarity** (সপ্তাহ ২-এর পুনঃপ্রয়োগ: `dot(a,b) / (||a|| ||b||)` — -1..1, বেশি মানে কাছাকাছি)। **Search:** query embed → collection-এর সব vector-এর সাথে similarity → **top-k** সর্বোচ্চ।
- **Brute-force (exact):** সব vector গুনে নেওয়া — ছোট (হাজার) ডেটায় ঠিক ও দ্রুতই।
- **Index (approximate, ANN):** লাখ-কোটি vector-এ brute-force ধীর — **HNSW** (graph-ভিত্তিক ANN index — সপ্তাহ ৯-এর গভীরে)। "Approximate" — খুবই সম্ভবত সঠিক top-k, гарантия নয়।
- **Normalization:** embedding normalized হলে cosine ≈ dot product (দ্রুত হিসাব)।

**এই সপ্তাহে brute-force (Python/SQLite-এ) — সপ্তাহ ৯-এ ChromaDB (HNSW বিল্ট-in)।**

**কেন:** সপ্তাহ ৯-এর ChromaDB query/score-এর অর্থ এখানেই — "distance/score কী" প্রশ্নের উত্তর cosine similarity; সপ্তাহ ১০-এর reranking-এর আগে/পরে স্কোর তুলনা; সপ্তাহ ১১-এর retrieval evaluation (recall@k, MRR — top-k-র ধারণা)। Brute-force-এ index-এর ضرورت না বুঝলে HNSW-এর trade-off (speed vs recall) বোঝা যাবে না।

**যাচাই:** ১০টা বাক্য embed করে pairwise cosine similarity ম্যাট্রিক্স বানান — semantically কাছাকাছি জোড়া বেশি score পায় কি না। একটা query নিয়ে brute-force top-3 বের করুন — কোড ১৫ লাইনের বেশি নয়।

**সোর্স:** [ID Stage 3 — "Embeddings": Dimensions and similarity search] + [120D Day 16] + [ID Stage 3 — "Vector databases: How an index works (HNSW, at concept level)" (precursor, W9)]

---

## গুচ্ছ ৬ — Document Processing (Garbage in, garbage out)

### ৬.১ Parsing: PDF, Table, HTML, OCR

**কী শিখবেন:** RAG-এর সবচেয়ে অবমূল্যায়িত ধাপ — **ডকুমেন্ট থেকে পরিষ্কার টেক্সট বের করা**। প্রতিটা ফরম্যাটের ফাঁদ:
- **PDF (text layer আছে):** `pypdf`/`pdfplumber`/`pymupdf` — পেজ ধরে টেক্সট। **ফাঁদ:** multi-column লেআউটে টেক্সট এলোমেলো, header/footer প্রতি পেজে পুনরাবৃত্ত, hyphenation।
- **PDF (স্ক্যান করা — ছবি):** কোনো text layer নেই → **OCR** লাগে (`Tesseract` — `pytesseract`; বা cloud OCR — Google Vision/AWS Textract)। OCR ভুল করে (বিশেষত বাংলা/হস্তলিখিত) — quality যাচাই করুন।
- **Table:** `pdfplumber`-এর table extract; জটিল টেবিলে টেক্সট স্ট্রিমে মিশে যায় — টেবিল আলাদা করে 처리 (markdown/CSV রূপে) বা chunk-এ রাখা।
- **HTML:** `BeautifulSoup`/`selectolax` — মূল কনটেন্ট বের করুন (nav/footer/script বাদ); boilerplate বাদ না দিলে retrieval-এ আবর্জনা।
- **টুল (ঐচ্ছিক, শেখার জন্য):** `unstructured` — সব ফরম্যাট এক API-তে (ভারী dependency — ছোট প্রজেক্টে হাতে করা ভালো শেখায়)।
- **কী রেকর্ড করুন:** প্রতি পেজ/সেকশনের `page_number`/`source` — পরে citation (সপ্তাহ ১০) ও metadata-র জন্য।

```python
import pdfplumber
from pathlib import Path

def extract_pdf_pages(path: Path) -> list[dict]:
    pages = []
    with pdfplumber.open(path) as pdf:
        for i, page in enumerate(pdf.pages, start=1):
            text = page.extract_text() or ""
            tables = page.extract_tables() or []
            pages.append({"page": i, "text": text, "tables": tables})
    return pages
```

**কেন:** সপ্তাহ ৮-এর ingest pipeline-এর প্রথম ধাপ; সপ্তাহ ১০-এর "Document processing: Parsing PDFs, tables, HTML and scanned pages (OCR)" পুরোটা; সপ্তাহ ১৬-এর enterprise ডকুমেন্ট (ERP/CRM/legacy); Stage 3-এর *"Ingestion pipeline that handles PDFs with tables"* — সপ্তাহ ৯-এর exit checklist-এ সরাসরি।

**যাচাই:** একটা table-ওয়ালা PDF আর একটা HTML পেজ নিন — টেক্সট + table বের করুন; header/footer/boilerplate বাদ পড়ল কি না দেখুন। স্ক্যান করা পেজ (না থাকলে ছবি→PDF বানান) — text layer নেই দেখুন, OCR-এর প্রয়োজন নিশ্চিত করুন (OCR চালানো যদি সম্ভব হয় — Bengali Tesseract বান্ডল লাগবে)।

**সোর্স:** [ID Stage 3 — "Document processing": Parsing PDFs, tables, HTML and scanned pages (OCR)] + [120D Day 15]

---

## গুচ্ছ ৭ — Chunking (কীভাবে ভাঙবেন — retrieval quality-র মূল)

### ৭.১ Fixed-Size Chunking (ওভারল্যাপ)

**কী শিখবেন:** সহজ ও নির্ভরযোগ্য: নির্দিষ্ট **token/অক্ষর সংখ্যা**র টুকরো, সাথে **overlap** (যেমন ৫০০ token chunk, ৫০ token overlap) — overlap মানে পরের chunk আগের শেষের অংশ পুনরাবৃত্তি (কনটেক্সট কাটা না যায়)। **token-ভিত্তিক (tiktoken)** — মডেলের সীমার সাথে মেলে; অক্ষর-ভিত্তিক সহজ কিন্তু ভাষাভেদে অসম।
```python
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")

def fixed_chunks(text: str, chunk_tokens: int = 500, overlap: int = 50) -> list[str]:
    toks = enc.encode(text)
    chunks = []
    start = 0
    while start < len(toks):
        end = start + chunk_tokens
        chunks.append(enc.decode(toks[start:end]))
        if end >= len(toks):
            break
        start = end - overlap
    return chunks
```
**ফাঁদ:** বাক্য/অনুচ্ছেদের মাঝখানে কাটা (অর্থ ভাঙে); টেবিলের মাঝে কাটা; overlap বেশি হলে storage/token waste (embedding খরচ)।

**কেন:** সপ্তাহ ৯-এর ChromaDB collection; সপ্তাহ ১০-এর "Chunking: fixed size, by heading, semantic, parent-child" (ID Stage 3-এ সরাসরি — এখানে প্রথমটা); সপ্তাহ ১১-এর retrieval evaluation — chunk size-এর প্রভাব; 120D Day 15 — "Chunking"।

**যাচাই:** একটা ডকুমেন্টে ৫০০/৫০ চালান — কতগুলো chunk, কোথায় কাটা পড়ল দেখুন; ৩০০/৩০ আর ৮০০/৮০ তুলনা করুন (সংখ্যা/প্রসঙ্গে পার্থক্য)।

**সোর্স:** [120D Day 15 — "Chunking"] + [ID Stage 3 — "Document processing": Chunking: fixed size]

---

### ৭.২ Heading/Structure-Aware, Semantic ও Parent-Child (ধারণা)

**কী শিখবেন:** Fixed-এর পাশে আরও তিন কৌশল — ধারণা ও কখন কোনটা:
- **Heading/structure-aware:** Markdown/heading ধরে সেকশন অনুযায়ী ভাগ (heading-এর নিচের সব текст এক chunk, বড় হলে subdivided)। **সবচেয়ে ভালো ডিফল্ট** structured ডকুমেন্টে (রিপোর্ট, policy, wiki) — অর্থগত সীমানা মেলে। সপ্তাহ ৯-এর HR policy assistant-এ এটাই।
- **Semantic chunking:** বাক্যের embedding-এর মধ্যে দূরত্ব মেপে যেখানে "বিষয় বদলায়" সেখানে কাটা (threshold)। ধীর/দামি (প্রতি বাক্যে embedding) — বড়, असंरचित ডকুমেন্টে কাজে।
- **Parent-child:** **ছোট chunk-এ retrieve, বড় parent-কে মডেলকে দিন**। যেমন: বাক্য/অনুচ্ছেদ → retrieve; পুরো সেকশন → context-এ। ছোট chunk = নির্ভুল matching, বড় parent = সম্পূর্ণ প্রসঙ্গ। (সপ্তাহ ১০-এর "parent-child" — ID Stage 3-এ সরাসরি; সপ্তাহ ৯-এর "smart retrieval" precursor।)
- **কখন কোনটা:** structured → heading; বড় unstructured → semantic/fixed+overlap; precision-critical → parent-child। **আন্দাজে সিদ্ধান্ত নয়** — সপ্তাহ ১০-১১-এর eval দিয়ে তুলনা (recall@k, faithfulness)।

**কেন:** সপ্তাহ ১০-এর "Better retrieval" — chunking-ই retrieval quality-র অর্ধেক; সপ্তাহ ১১-এর eval-এ chunking পরিবর্তনের প্রভাব মাপা; ID Stage 3-এর exit checklist-এ *"50-question test set with recall@5 and faithfulness, before and after reranking"* — chunking তার আগের ধাপ। এখন শুধু ধারণা+একটা rough বাস্তবায়ন (heading) — গভীর তুলনা সপ্তাহ ১০-এ।

**যাচাই:** একটা Markdown/heading-ওয়ালা ডকুমেন্টে heading-based chunking লিখুন (৫–১০ লাইন) — সেকশনের সীমানা ঠিক রাখে কি না। Parent-child: প্রতিটা chunk-এ `parent_id`/`section_title` রাখুন। "কখন semantic দরকার" — এক উদাহরণ দিন।

**সোর্স:** [ID Stage 3 — "Document processing": Chunking: by heading, semantic, parent-child] + [120D Day 15]

---

## গুচ্ছ ৮ — Metadata (প্রতিটা chunk-এ কী জুড়বেন)

### ৮.১ কী metadata ও কেন

**কী শিখবেন:** প্রতিটা chunk-এর সাথে **dict** — কী ডকুমেন্ট থেকে, কোথায়:
```python
chunk = {
    "text": "...",
    "metadata": {
        "doc_id": "hr-leave-policy-2026",
        "title": "HR Leave Policy",
        "section": "Annual Leave",
        "page": 3,
        "owner": "HR",
        "updated_at": "2026-11-01",
        "access_level": "all_employees",      # সপ্তাহ ১০-এর per-user filter
        "source_path": "docs/hr/leave.pdf",
    },
}
```
**কেন দরকার:**
- **Filtering (সপ্তাহ ১০):** "শুধু HR সেকশন থেকে", "শুধু আমার অনুমতি আছে এমন ডকুমেন্ট" — retrieval-এ metadata filter, **prompt-এ নয়** (ID Stage 3: "Filter by user permissions at retrieval time, never in the prompt")।
- **Citation (সপ্তাহ ১০):** "উত্তরটি [HR Leave Policy, p.3] থেকে" — source_path/page_number।
- **Freshness:** পুরোনো `updated_at` বাদ/রিপ্লেস (সপ্তাহ ১০ — "Incremental indexing and deleting outdated documents")।
- **Debug/eval (সপ্তাহ ১১):** কোন ডকুমেন্ট retrieval-এ এসেছে — golden set-এর সাথে তুলনা।

**কেন:** সপ্তাহ ৯-এর ChromaDB `metadata` + `where` filter (ID Stage 3: "Metadata filters"); সপ্তাহ ১০-এর access control ও freshness; সপ্তাহ ১১-এর retrieval evaluation। Metadata ছাড়া RAG "ভালো উৎস" ও "অনুমতি" দুটোই দিতে পারে না।

**যাচাই:** আপনার ingest script-এ প্রতিটা chunk-এ উপরের metadata dict আছে কি না; `doc_id` দিয়ে filter করে দেখুন শুধু সেই ডকুমেন্টের chunk আসে। "permission filter retrieval time-এ, prompt-এ নয়" — কেন, এক লাইনে।

**সোর্স:** [ID Stage 3 — "Document processing": Adding metadata (source, date, owner)] + [120D Day 15] + [ID Stage 3 — "Access control and freshness" (precursor, W10)]

---

## সপ্তাহ ৮-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **দুই অংশ** — (ক) **Notes API (Stage 1 পূর্ণ)** — FastAPI + PostgreSQL + Redis + JWT + background worker + `docker compose up`; (খ) **Ingest prep script** — PDF/HTML → parse → chunk → embed → chunk+metadata JSON-এ (সপ্তাহ ৯-এ ChromaDB-তে ঢোকানোর প্রস্তুতি) → brute-force similarity search CLI।

**কাঠামো:**
```
agent-learning-journey/week08-notes-api/
├── app/
│   ├── main.py               # W7 থেকে + auth routes + notes CRUD + ingest/jobs routes
│   ├── schemas.py            # LoginRequest, TokenResponse, NoteCreate, NoteRead, JobStatus
│   ├── deps.py               # get_current_user (JWT), require_api_key, get_storage (Postgres), get_redis
│   ├── auth.py               # create_access_token, verify_password (bcrypt), JWT verify
│   ├── storage_postgres.py   # notes/users table, CRUD (psycopg, %s placeholder)
│   ├── cache.py              # Redis get/set + rate limit (INCR+EXPIRE)
│   ├── worker.py             # RQ task: ingest_document(doc_id) — W9-এ পূর্ণ হবে
│   └── agent/                # W6/W7 থেকে (loop, tools, registry)
├── ingest/                   # RAG প্রস্তুতি (Part খ)
│   ├── parse.py              # PDF (pdfplumber) / HTML (BeautifulSoup) → pages
│   ├── chunk.py              # fixed (tiktoken) + heading-aware; metadata
│   ├── embed.py              # OpenAI embedding batch → vectors
│   └── search.py             # brute-force cosine top-k CLI
├── data/
│   └── chunks.jsonl          # chunk + metadata + vector (W9-এ ChromaDB-তে যাবে)
├── tests/
│   ├── conftest.py           # TestClient + fake llm + Postgres/Redis fixture (compose বা sqlite-fallback)
│   ├── test_auth.py          # login → token → protected; wrong/expired token; API key
│   ├── test_notes.py         # CRUD + per-user isolation (JWT sub)
│   ├── test_cache.py         # cache hit/miss; rate limit 429
│   ├── test_worker.py        # enqueue → job_id → status
│   └── test_chunk_parse.py   # fixed/heading chunking; metadata
├── docker-compose.yml        # db, redis, app, worker
├── Dockerfile
├── .dockerignore
├── .env.example
├── README.md                 # architecture diagram; compose up instructions
├── demo.md
├── bugs.md
├── metrics.md                # cost logging চলবে + embedding cost
├── requirements.txt
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **Stage 1 সম্পূর্ণ:** InterviewDuniya Stage 1-এর build *"A 'notes API' with FastAPI, PostgreSQL, Redis cache, JWT login, a background worker and tests, all started with one docker compose command"* — সরাসরি এটা। Stage 1 exit checklist-এর বাকি ৩টা টিক এখানেই:
   - *"Endpoints protected with JWT"* ✓ (`test_auth`, `deps`)
   - *"Whole stack (app, PostgreSQL, Redis) starts with docker compose up"* ✓ (`docker-compose.yml`)
   - *"A long task handed to a background worker through a queue"* ✓ (`worker.py` + `/documents/{id}/ingest` + `/jobs/{id}`)
2. **RAG প্রস্তুতি:** `ingest/` — সপ্তাহ ৯-এর ChromaDB-তে `data/chunks.jsonl` ঢুকবে; chunking/embedding/metadata-র বাস্তব অভিজ্ঞতা।
3. **Demo:** `docker compose up` → `/docs` → login → note create → protected `GET /notes` → ingest enqueue → job status → similarity search CLI — ৩ মিনিট।

**বোনাস (ঐচ্ছিক):**
- `alembic`/`.sql` migration ফাইল (schema versioning)
- MinIO service compose-এ + PDF upload → `s3_key` DB-তে (object storage অভ্যাস)
- `docker compose up --profile test` — integration test চালানো

---

## ৫টা রিচুয়াল — সপ্তাহ ৮-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week08-notes-api/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 8: Stage 1 complete — JWT auth, PostgreSQL, Redis cache/rate limit, RQ worker, docker compose; + ingest prep (parse→chunk→embed→search)"।
- `week01`–`week07` অক্ষত।
- README-এ **Mermaid diagram** (compose): `client → app (FastAPI) → db (Postgres) / redis (cache+queue); worker → redis → db / embedding API`। `docker compose up` screenshot/instruction।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই auth/infra-র বাস্তব ফাঁদ):**
1. **JWT expiry check disable:** `jwt.decode(token, SECRET, algorithms=[ALGO], options={"verify_exp": False})` — expired token-এও `200` আসে কি না দেখুন (`test_auth`-এ ধরা পড়বে)।
2. **PostgreSQL volume বাদ compose-এ:** `volumes: pgdata` সরিয়ে `docker compose up` → note create → `docker compose down` → আবার `up` → ডেটা হারিয়ে গেছে কি না দেখুন। (অথবা: `depends_on` healthcheck বাদ → app DB-ready হওয়ার আগে উঠে crash-loop।)

`bugs.md`:
```
## Bug 11 — [তারিখ]
কী ভেঙেছিল: JWT expiry verify বন্ধ ছিল
কীভাবে ধরলাম: test_expired_token — ১ মিনিট expiry টোকেন ৬১ সেকেন্ড পরে 200 ফিরল
কীভাবে ঠিক করলাম: options থেকে verify_exp সরানো; decode-এর default expiry enforce
শিক্ষা: token decode = signature + expiry দুটোই; security option কখনো "সুবিধার জন্য" বন্ধ নয়

## Bug 12 — [তারিখ]
কী ভেঙেছিল: compose-এ Postgres volume বাদ — down/up-এ ডেটা হারায়
কীভাবে ধরলাম: note create → down → up → GET /notes খালি; db logs-এ "database system was shut down"
কীভাবে ঠিক করলাম: named volume pgdata:/var/lib/postgresql/data যোগ
শিক্ষা: container ephemeral — state volume/volume mount-এ; down -v ছাড়া volume থাকে
```

**বাইসাপ্তাহিক:** একটা open-source রিপোতে (fastapi-jwt, rq, docker-compose উদাহরণ) issue/PR পড়ুন — auth বা worker বা compose সংক্রান্ত।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**এই সপ্তাহ থেকে official**)
সপ্তাহ ৮ থেকেই বাধ্যতামূলক — এই সপ্তাহে:
- **Notes API:** ১০টা `GET /notes` (httpx loop) → latency (p50/p95), cache hit rate; ১০০টা (Semaphore(10) concurrent) → rate limit 429 আসে? Redis/DB connection pool সীমা? baseline।
- **Ingest:** ১০টা ছোট ডকুমেন্ট chunk+embed → গড় embedding latency, token, **cost**; ১০০টা chunk → total time, error (rate limit?) — baseline। `metrics.md`-এ।
- **Worker:** ১০টা ingest job enqueue → worker throughput (jobs/min), queue wait time। ১০০টা → backlog আচরণ।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**সপ্তম cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "JWT/auth sécurité (expiry, algorithm confusion, secret leakage), SQL injection (placeholder), compose correctness (healthcheck, volumes, secrets), worker idempotency, cache invalidation, coverage — এই ৬-এ `app/` + `docker-compose.yml` + `ingest/` review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (JWT/RQ/Docker নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note
`demo.md` (৩–৫ লাইন):
```
# Week 8 — Notes API (Stage 1 complete) + Ingest Prep
কী করে: JWT login → protected notes CRUD (PostgreSQL + Redis cache + rate limit) → /documents/{id}/ingest enqueue → RQ worker; ingest CLI: PDF/HTML → chunks+metadata → embeddings → cosine search
কীভাবে চালাবে: docker compose up --build ; open http://localhost:8000/docs ; pytest --cov=app ; python -m ingest.search "annual leave"
কী ভাঙা: refresh token নেই (৩০-মিনিট access token পুনরায় login); OCR ধাপ optional (Bengali Tesseract সেটআপ লাগে); semantic/parent-child chunking শুধু ধারণা+স্কেচ
পরের ধাপ: Week 9 — ChromaDB collection (data/chunks.jsonl থেকে), metadata filter, grounded answer + citation
```
স্ক্রিন রেকর্ডিং এখনো নয় (সপ্তাহ ১০ থেকে)।

---

## সপ্তাহ ৮-এর exit gate

সপ্তাহ ৯-এ (ChromaDB + basic RAG) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. API key আর JWT-র পার্থক্য — কখন কোনটা? API key DB-তে কীভাবে রাখবেন (hash/revoke)।
2. JWT-র তিন অংশ কী? `exp` claim না থাকলে/verify না করলে কী ঝুঁকি?
3. OAuth2 আর JWT-র পার্থক্য এক বাক্যে। Authorization Code flow-এর ৪ ধাপ।
4. Password কখনো plaintext রাখা যায় না কেন — কোন algorithm (bcrypt/argon2)?
5. Redis-এ caching-এর TTL কেন? Cache invalidation কোথায় করতে ভুলবেন না?
6. `BackgroundTasks` আর message queue (RQ/Celery)-র ৩টা পার্থক্য। At-least-once মানে কী?
7. Worker idempotent না হলে at-least-once queue-তে কী সমস্যা?
8. Celery/RQ আর Kafka-র পার্থক্য (concept) — কখন কোনটা?
9. Docker image আর container-এর পার্থক্য। Multi-stage build কেন? `.dockerignore`-এ `.env` না থাকলে কী হয়?
10. compose-এ `app` থেকে DB-তে hostname কী (`db`? `localhost`?) — কেন? `depends_on: condition: service_healthy` কী সমাধান করে?
11. compose-এ Postgres volume না দিলে `down/up`-এ কী হয়?
12. PostgreSQL-এ placeholder `?` নয় `%s` — কেন? `asyncpg`/`psycopg` pool কেন দরকার?
13. Embedding মডেল বাছার দুটো মানদণ্ড (ভাষা/ডোমেইন, dim/cost)।
14. Cosine similarity ১ আর ০ মানে কী? Brute-force search আর ANN index (HNSW) পার্থক্য (concept)।
15. Chunking-এর ৪ কৌশল (fixed/heading/semantic/parent-child) — কখন কোনটা? Metadata-তে কী থাকা দরকার ও কেন (filter/citation/freshness)?

**১৫-এর মধ্যে ১১টা পারলে** সপ্তাহ ৯-এ যান। কম হলে — বিশেষত **প্রশ্ন ২, ৬, ৭, ৯, ১৫** — আবার দেখে নিন, কারণ সপ্তাহ ৯-এর ChromaDB metadata filter (প্রশ্ন ১৫), সপ্তাহ ১০-এর access control/freshness, সপ্তাহ ১৫-এর durable execution (প্রশ্ন ৬/৭), সপ্তাহ ১৬-এর deployment (প্রশ্ন ৯/১০) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| API keys, JWT tokens | ID Stage 1 "Auth and secrets" | ID Stage 18 short-lived tokens (precursor) |
| OAuth 2.0 concepts | ID Stage 1 "Auth and secrets" | ID Stage 14/15 OAuth MCP/delegation (precursor) |
| Secrets in .env / secret managers | ID Stage 1 "Auth and secrets" | ID Stage 12 Vault/never in prompts (precursor), W1 পুনঃপ্রয়োগ |
| PostgreSQL | ID Stage 1 "Data stores" | ID Stage 3 pgvector (precursor), ID Stage 16 data platform (precursor) |
| Redis (cache, rate limit) | ID Stage 1 "Data stores" | ID Stage 1 build, W19 caching (precursor) |
| Object storage (S3/MinIO) | ID Stage 1 "Data stores" | ID Stage 3 document storage (precursor) |
| NoSQL (when fits) | ID Stage 1 "Data stores" | — |
| Message queue concept | ID Stage 1 "Queues and background workers" | ID Stage 15 durable execution (precursor) |
| Celery / RQ workers | ID Stage 1 "Queues" | ID Stage 1 exit checklist |
| Kafka/RabbitMQ/SQS concept | ID Stage 1 "Queues" | ID Stage 16 Kafka events (precursor), ID Stage 1 Q39 (precursor) |
| Dockerfile/images/containers | ID Stage 1 "Docker" | ID Stage 16 Kubernetes (precursor), 120D Day 30/45 |
| docker compose | ID Stage 1 "Docker" | ID Stage 1 exit checklist, 120D Day 30/45 |
| Embedding models | ID Stage 3 "Embeddings" | 120D Day 16 |
| Dimensions & similarity search | ID Stage 3 "Embeddings" | 120D Day 16, W2 cosine পুনঃপ্রয়োগ |
| Document processing (PDF/tables/HTML/OCR) | ID Stage 3 "Document processing" | 120D Day 15, ID Stage 3 exit checklist (precursor) |
| Chunking (fixed/heading/semantic/parent-child) | ID Stage 3 "Document processing" | 120D Day 15, ID Stage 3 exit checklist (precursor) |
| Metadata (source/date/owner) | ID Stage 3 "Document processing" | 120D Day 15, ID Stage 3 access/freshness (precursor) |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) JWT login → protected endpoint (verify signature+expiry, `sub` দিয়ে per-user data) + secret কোথাও hard-code নয়, (২) `docker compose up`-এ PostgreSQL + Redis + app + worker একসাথে — volume, healthcheck, `${VAR}` — এবং worker-এ দীর্ঘ কাজ enqueue → `job_id` → polling, (৩) chunk + metadata (doc_id/section/page/owner) সহ ingest script — embedding call করে cosine top-k বের করা। বাকি সব (OAuth2 deep, Kafka, MinIO, OCR, semantic/parent-child chunking) সপ্তাহ ৯–১৬-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ৯-এর ChromaDB + metadata filter, সপ্তাহ ১০-এর access control/citation/freshness, সপ্তাহ ১৪-এর MCP auth, সপ্তাহ ১৬-এর deployment-এর ভিত্তি। আর **exit gate-এর ২, ৬, ৭, ৯, ১৫ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ৯-এ যাবেন না।
