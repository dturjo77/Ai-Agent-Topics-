# সপ্তাহ ৩ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** একটা আসল LLM API-র সাথে কথা বলা শেখা — token, temperature, context window, streaming, retry/backoff বোঝা — এবং conversation history ধরে রেখে multi-turn chat চালানো, প্রতিটা কলের token ও cost লগ করা।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 2]** = InterviewDuniya-র LLM Fundamentals, **[120D Day 3/4]** = ১২০ দিনের প্ল্যানের Day 3 (Environment, Secrets ও LLM API) ও Day 4 (Multi-Turn Memory), **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস।

> **নোট:** সপ্তাহ ১-এ `.env` ও API call basics দেখেছেন। এই সপ্তাহে সেটা আসল LLM API-তে প্রয়োগ করবেন — নতুন করে শেখা নয়, প্রয়োগ। আর "conversation state" এখানে **basic** — গভীর memory (short-term/long-term, semantic/episodic/procedural) সপ্তাহ ১৩-এ আসবে। এখন শুধু messages list, role, truncation, summarization।

---

## গুচ্ছ ১ — LLM Internals (Intuition, ভারী গণিত নয়)

### ১.১ Token ও Tokenizer (BPE)

**কী শিখবেন:** LLM অক্ষর নয়, **token** নামের একক দেখে। Token মানে শব্দের টুকরো — কখনো পুরো শব্দ (`"token"`), কখনো শব্দের অংশ (`"token"` → `"tok"` + `"en"`?), কখনো একটা অক্ষর। Tokenizer হলো সেই নিয়ম যেটা টেক্সটকে token-এ ভাঙে — সাধারণত **BPE (Byte Pair Encoding)** বা তার ভ্যারিয়েন্ট। `tiktoken` দিয়ে দেখুন: `enc.encode("Hello world")` → সংখ্যার তালিকা, `enc.decode(...)` → টেক্সট ফেরত। একটা গুরুত্বপূর্ণ বাস্তবতা: **ইংরেজি শব্দ ≈ ১ token, বাংলা/হিন্দি শব্দ অনেক বেশি token** — কারণ tokenizer মূলত ইংরেজি-প্রধান কোর্পাসে প্রশিক্ষিত। "কেমন আছেন" হয়তো ৪–৬ token, "How are you" ৩ token।

**কেন:** Token হলো LLM-এর সব হিসাবের একক — context window token-এ মাপা, দাম token-এ, rate limit token-এ, output limit token-এ। Token না বুঝলে "কেন আমার বাংলা prompt-এর বিল বেশি" বা "কেন context window শেষ হয়ে গেল" — কোনোটাই বুঝবেন না। সপ্তাহ ৮-এর chunking, সপ্তাহ ১৭-এর eval cost — সব token-এর হিসাব।

**যাচাই:** `tiktoken` দিয়ে একই বাক্য ইংরেজি ও বাংলায় encode করে token সংখ্যা তুলনা করুন। "বাংলা কেন বেশি token খায়" এক লাইনে ব্যাখ্যা করতে পারবেন।

**সোর্স:** [ID Stage 2 — "How LLMs work (intuition)": Tokens and tokenizers] + [120D Day 3]

---

### ১.২ Embedding

**কী শিখবেন:** Embedding = টেক্সটকে সংখ্যার vector-এ বদলানো, যেখানে **অর্থ কাছাকাছি হলে vector-ও কাছাকাছি**। `"king"` আর `"queen"`-এর embedding-এর cosine similarity বেশি, `"king"` আর `"banana"`-র কম। এখানে গভীরে নয় — শুধু ধারণা: টেক্সট → `[0.12, -0.44, 0.08, ...]` (কয়েকশো/কয়েক হাজার সংখ্যা)। সপ্তাহ ২-এ শেখা cosine similarity এখানেই কাজে লাগে।

**কেন:** সপ্তাহ ৮-এ RAG শুরু হবে embedding দিয়ে — документ chunk → embedding → vector DB → query embedding → nearest neighbor। আজ শুধু "embedding কী" পরিষ্কার হলে সপ্তাহ ৮-এ "কেন cosine similarity দিয়ে খোঁজা হয়" প্রশ্নটা আর থাকবে না। এছাড়া semantic memory (সপ্তাহ ১৩) embedding-ভিত্তিক।

**যাচাই:** দুটো বাক্যের embedding বানিয়ে cosine similarity বের করুন (বা বর্ণনা করুন) — কোন জোড়া বেশি কাছাকাছি, কেন।

**সোর্স:** [ID Stage 2 — "How LLMs work (intuition)": Embeddings] + [120D Day 3]

---

### ১.৩ Transformer ও Attention (Concept Level)

**কী শিখবেন:** Transformer হলো LLM-এর আর্কিটেকচার। মূল ধারণা **attention**: প্রতিটা token "দেখে" আগের কোন token-গুলোর সাথে তার সম্পর্ক বেশি — সেই ওজন অনুযায়ী তথ্য মেশায়। "The cat sat on the mat because **it** was tired" — "it" কোনটাকে বোঝাচ্ছে? Attention ওই সম্পর্কটা ধরতে পারে।Self-attention, multi-head attention — নাম জানুন, ভেতরের গণিত নয়। মূল বোঝা: attention-এর কারণেই মডেল প্রসঙ্গ (context) বুঝে উত্তর দেয়।

**কেন:** "কেন context window বাড়লে মডেল ভালো উত্তর দেয়" বা "কেন লম্বা কথোপকথনে মডেল প্রথম দিকের কথা ভুলে যায়" — এই প্রশ্নগুলোর উত্তর attention ও context window-তে। সপ্তাহ ১১-এর context engineering ("কী context-এ রাখব") এই ধারণার ওপর দাঁড়ানো। Interview-এ "attention কী" প্রশ্নটা concept-level-এ আসে।

**যাচাই:** একজন non-technical বন্ধুকে ২ মিনিটে attention ব্যাখ্যা করতে পারবেন — "মডেল প্রতিটা শব্দ দেখে বুঝে নেয় আগের কোন শব্দগুলোর সাথে তার সম্পর্ক গুরুত্বপূর্ণ"।

**সোর্স:** [ID Stage 2 — "How LLMs work (intuition)": Transformers and attention at concept level]

---

### ১.৪ Next-Token Prediction

**কী শিখবেন:** LLM আসলে কী করে? এটা **পরের token-এর সম্ভাব্যতা বিতরণ** বের করে। `"The capital of France is"` → `"Paris"`-এর সম্ভাবনা সবচেয়ে বেশি, কিন্তু `"Lyon"`, `"a"`, `"the"`-এরও কিছু সম্ভাবনা থাকে। তারপর একটা token বেছে (sampling) সেটা যোগ করে আবার পরের token predicts — এভাবে একটার পর একটা। এজন্যই temperature/top-p উত্তর বদলায় (গুচ্ছ ২)। এজন্যই hallucination হয় (১.৬)।

**কেন:** "মডেল জানে" বনাম "মডেল সম্ভাবনা অনুমান করে" — এই পার্থক্যটা না বুঝলে structured output (সপ্তাহ ৫), tool calling (সপ্তাহ ৬), eval (সপ্তাহ ১৭) — সবই জাদুর মতো লাগবে। মডেল deterministic calculator নয়, probabilistic text generator — এই মানসিক মডেলটাই সব সিদ্ধান্তের ভিত্তি।

**যাচাই:** ব্যাখ্যা করতে পারবেন — temperature বাড়লে next-token prediction-এ কী বদলায়, আর সেটা কেন "সৃজনশীল" কিন্তু "অনির্ভরযোগ্য" উত্তর দেয়।

**সোর্স:** [ID Stage 2 — "How LLMs work (intuition)": Next-token prediction]

---

### ১.৫ Pretraining vs Instruction Tuning vs RLHF

**কী শিখবেন:** একটা LLM তিন ধাপে তৈরি হয়:
1. **Pretraining:** ইন্টারনেট-স্কেল টেক্সটে next-token prediction শেখা — ভাষা, জ্ঞান, প্যাটার্ন। ফল: "base model" — completion করে, কিন্তু নির্দেশ মানে না ভালোভাবে।
2. **Instruction tuning (SFT):** (instruction, response) জোড়ায় fine-tune — "প্রশ্নের উত্তর দাও", "সারাংশ করো" শেখানো। ফল: chat model।
3. **RLHF / DPO:** মানুষের পছন্দের ডেটায় মডেলকে "ভালো উত্তর" বেছে নিতে শেখানো — helpful, harmless, honest।

**কেন:** "কেন base model-এ প্রশ্ন করলে সে প্রশ্নের উত্তর না দিয়ে প্রশ্নটা লিখে দেয়" — এটা pretraining-এর ফল। "কেন chat model নিরাপদ/ভদ্রভাবে উত্তর দেয়" — instruction tuning + RLHF-এর ফল। সপ্তাহ ৪-এ fine-tuning (SFT/LoRA) শিখবেন — তখন এই তিন ধাপের পার্থক্য জানা থাকা লাগবে। Interview-এ "pretraining আর fine-tuning-এর পার্থক্য" কমন প্রশ্ন।

**যাচাই:** তিনটা ধাপ এক লাইনে করে বলতে পারবেন — কোন ধাপে কী শেখানো হয়, আর কোন ধাপ বাদ দিলে কী হয়।

**সোর্স:** [ID Stage 2 — "How LLMs work (intuition)": pretraining vs instruction tuning vs RLHF]

---

### ১.৬ Hallucination কেন হয়

**কী শিখবেন:** Hallucination = মডেল আত্মবিশ্বাসের সাথে ভুল/বানানো তথ্য বলে। কারণগুলো:
- **Next-token prediction** — মডেল "সত্য" যাচাই করে না, "সম্ভাব্য পরের token" বেছে। ভুল তথ্যও স্মুথভাবে আসতে পারে।
- **জ্ঞানের সীমা** — প্রশিক্ষণ ডেটায় নেই এমন কিছু জিজ্ঞেস করলে মডেল "জানি না" না বলে অনুমান করে।
- **Context অনুপস্থিত** — আপনার কোম্পানির ডকুমেন্ট মডেলের জানা নেই, তাই বানিয়ে বলে।
- **Temperature** — বেশি temperature-এ ভুল সম্ভাবনা বাড়ে।
- **Long context-এ attention দুর্বল** — অনেক দূরের তথ্য মডেল মিস করে।

**কেন:** সপ্তাহ ৩-এর পর থেকে প্রতিটা ডিজাইন সিদ্ধান্ত hallucination কমানোর জন্য — RAG (সপ্তাহ ৯–১০), citation, "I don't know" rule, structured output validation, eval (সপ্তাহ ১৭)। InterviewDuniya-র Stage 3-এ "Reducing hallucination" পুরো একটা প্রশ্ন। আজ কারণগুলো পরিষ্কার না হলে পরে সমাধানগুলো মুখস্থ হয়ে যাবে।

**যাচাই:** কমপক্ষে ৩টা কারণ বলতে পারবেন, আর প্রতিটার জন্য এক লাইনের সমাধান বলতে পারবেন (যেমন "জ্ঞান নেই → RAG")।

**সোর্স:** [ID Stage 2 — "How LLMs work (intuition)": Why hallucinations happen] + [ID Stage 3 — "Reducing hallucination" (precursor)]

---

## গুচ্ছ ২ — Key Settings (প্রতিটা উত্তরের নিয়ন্ত্রণ)

### ২.১ Context Window ও Max Output Tokens

**কী শিখবেন:** **Context window** = মডেল একবারে যত token "দেখতে" পারে — input (system + history + user) + output মিলিয়ে। **Max output tokens** = মডেল সর্বোচ্চ যত token লিখতে পারবে (আলাদা সেটিং)। উদাহরণ: context window 128k, max output 4k — মানে ইনপুট যত বড়ই হোক, উত্তর 4k token-এর বেশি হবে না। Context window ছাড়িয়ে গেলে API error (বা truncation) — provider-ভেদে ভিন্ন। হিসাব: `input_tokens + max_output_tokens ≤ context_window` — না হলে request fail।

**কেন:** সপ্তাহ ৪-এ conversation history বাড়বে — তখন context window হিসাব করতে হবে (কত token বাকি আছে?)। সপ্তাহ ১১-এ context engineering — কোনটা context-এ রাখব, কোনটা বাদ। সপ্তাহ ১৭-এ cost — input token বেশি মানে বিল বেশি। এই হিসাবটা না জানলে "কেন request fail করছে" বুঝবেন না।

**যাচাই:** একটা হিসাব করুন — system prompt 200 token, history 3000 token, user 100 token, max output 1000 token — context window 4096 হলে request চলবে কি না, কেন।

**সোর্স:** [ID Stage 2 — "Key settings": Context window and max output tokens]

---

### ২.২ Temperature

**কী শিখবেন:** Temperature নিয়ন্ত্রণ করে next-token সম্ভাবনা বিতরণ কত "ধারালো" বা "সমতল" হবে। `temperature=0` → প্রায়-deterministic (সবচেয়ে সম্ভাব্য token বেছে)। `temperature=1` → স্বাভাবিক বিতরণ। `temperature=1.5–2` → আরও এলোমেলো/সৃজনশীল (কিন্তু ভুলও বেশি)। সাধারণত 0–2 রেঞ্জ; provider-ভেদে ভিন্ন। **ব্যবহার:** factual/extraction/structured output → temperature 0–0.2; creative writing → 0.7–1.0; brainstorming → 1.0+।

**কেন:** সপ্তাহ ৫-এ structured output-এ temperature 0 দরকার (JSON ভাঙা কমাতে)। সপ্তাহ ৬-এ tool calling-এ tool বাছাই নির্ভরযোগ্য করতে কম temperature। সপ্তাহ ১৭-এ eval-এ pass^k — একই প্রশ্নে একই উত্তর আসে কি না, সেটা temperature-এর ওপর নির্ভর করে। আজ practical তুলনা না করলে এই intuition আসবে না।

**যাচাই:** একই prompt তিনবার `temperature=0`-এ আর তিনবার `temperature=1.2`-এ চালিয়ে দেখুন — কোনটা একই রকম আসে, কোনটা বদলায়। `temperature=0` কি সত্যিই ১০০% deterministic? (উত্তর: প্রায়, কিন্তু provider/model-ভেদে সামান্য ভিন্নতা থাকতে পারে — এটা জেনে রাখা ভালো।)

**সোর্স:** [ID Stage 2 — "Key settings": Temperature and top-p] + [120D Day 3 practice "temperature তুলনা"]

---

### ২.৩ Top-p (Nucleus Sampling)

**কী শিখবেন:** Top-p আরেকটা sampling নিয়ন্ত্রণ — সম্ভাবনা অনুযায়ী সাজিয়ে সবচেয়ে সম্ভাব্য token-গুলোর **ক্রমবর্ধমান সম্ভাবনা** যতক্ষণ না `p`-এ পৌঁছায়, শুধু সেই সেট থেকে বেছে। `top_p=0.9` মানে: শীর্ষ token-গুলো যাদের মোট সম্ভাবনা 90%, তাদের থেকেই বাছাই; বাকি 10% বাদ। `top_p=1.0` মানে সব token বিবেচনা। **নিয়ম:** সাধারণত temperature আর top-p দুটো একসাথে বদলাবেন না — একটা বদলে দেখুন। অনেক provider-এ `temperature=0` দিলে top-p কার্যত উপেক্ষিত।

**কেন:** "কেন মডেল অদ্ভুত/অপ্রাসঙ্গিক শব্দ বেছে নিল" — উত্তর প্রায়ই temperature/top-p-তে। Structured output-এ top-p কম রাখলে भांগা JSON কমে। সপ্তাহ ১৭-এর eval-এ model config-এর অংশ হিসেবে এটা record করবেন (কোন setting-এ কোন ফল)।

**যাচাই:** `top_p=0.5` আর `top_p=1.0`-এ একই creative prompt চালিয়ে তুলনা করুন — কোনটা বেশি বৈচিত্র্যময়।

**সোর্স:** [ID Stage 2 — "Key settings": Temperature and top-p]

---

### ২.৪ Stop Sequences

**কী শিখবেন:** Stop sequence = নির্দিষ্ট string দেখলে মডেল generation থামিয়ে দেবে। উদাহরণ: `stop=["\n\n"]` দিলে দুটো newline এলে থামবে। Structured output-এ `stop=["}"]`? — সাবধান, এতে JSON-এর শেষ brace কাটা যেতে পারে। মূল ব্যবহার: নির্দিষ্ট delimiter-এ থামানো (যেমন `"###"`), বা অপ্রয়োজনীয় আউটপুট কাটা। Provider-ভেদে `stop` প্যারামিটার নাম/আকার ভিন্ন (একটা string বা list)।

**কেন:** সপ্তাহ ৫-এ structured output-এ "retry and repair" করার সময় stop sequence ভুল হলে output অসম্পূর্ণ আসবে — তখন `JSONDecodeError`। সপ্তাহ ৭-এ streaming-এ stop sequence কীভাবে কাজ করে সেটা জানা দরকার। ছোট কিন্তু দরকারি নিয়ন্ত্রণ।

**যাচাই:** একটা prompt-এ `stop=["END"]` দিয়ে দেখুন মডেল "END" লিখলে থেমে যায় কি না, আর stop sequence নিজে output-এ আসে কি না (সাধারণত আসে না)।

**সোর্স:** [ID Stage 2 — "Key settings": Stop sequences]

---

## গুচ্ছ ৩ — Calling LLM APIs (বাস্তব কল)

### ৩.১ Chat Messages — system / user / assistant

**কী শিখবেন:** Chat API-তে ইনপুট যায় **messages** নামের লিস্টে — প্রতিটা একটা dict: `{"role": "system"|"user"|"assistant", "content": "..."}`।
- **system:** মডেলের আচরণ/ভূমিকা/নিয়ম — "You are a concise assistant. Answer in Bengali." (সবচেয়ে শক্তিশালী নির্দেশনা, সাধারণত প্রথমে)
- **user:** ব্যবহারকারীর বার্তা
- **assistant:** মডেলের আগের উত্তর (history-তে রাখলে মডেল প্রসঙ্গ বোঝে)

উদাহরণ (OpenAI-স্টাইল; Anthropic/Gemini-তে API ভিন্ন কিন্তু ধারণা একই):
```python
from openai import OpenAI
import os
from dotenv import load_dotenv

load_dotenv()
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "You are a concise assistant."},
        {"role": "user", "content": "Token কী, এক লাইনে বলো।"},
    ],
    temperature=0.2,
)
print(resp.choices[0].message.content)
```
**গুরুত্বপূর্ণ:** `system` আর `user`-এর পার্থক্য বুঝুন — system হলো নিয়ম, user হলো প্রশ্ন। system-কে user-এর সাথে মিশিয়ে ফেললে মডেল নির্দেশ মানতে ভুল করে।

**কেন:** প্রতিটা পরের সপ্তাহে messages-ই আপনার ইন্টারফেস — সপ্তাহ ৫-এ structured output, সপ্তাহ ৬-এ tool calling (messages-এ tool result ঢোকে), সপ্তাহ ৭-এ streaming, সপ্তাহ ৯-এ RAG (retrieved text system/user-এ ঢোকে)। এই ফরম্যাট না জানলে কিছুই হবে না। InterviewDuniya Stage 2-এর "Chat messages" বুলেট এটাই।

**যাচাই:** system prompt বদলে দেখুন উত্তর কীভাবে বদলায় (যেমন "Answer in one word" vs "Explain in detail")। messages list-এ assistant role যোগ করে দেখুন মডেল আগের উত্তর ধরে চলে কি না।

**সোর্স:** [ID Stage 2 — "Calling LLM APIs": Chat messages: system, user, assistant] + [120D Day 3]

---

### ৩.২ Streaming

**কী শিখবেন:** সাধারণত API পুরো উত্তর তৈরি করে একবারে দেয় — লম্বা উত্তরে অপেক্ষা করতে হয়। **Streaming**-এ উত্তর token-এর পর token আসতে থাকে (Server-Sent Events-এর মতো), আপনি সাথে সাথে print করতে পারেন। Python SDK-তে সাধারণত `stream=True` দিলে একটা iterator পাবেন:
```python
stream = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=messages,
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
```
মনে রাখুন: streaming-এ পুরো response object একবারে পান না — শেষে usage (token count) আলাদা করে আনতে হয় (অনেক SDK-তে `stream_options={"include_usage": True}` বা আলাদা call)।

**কেন:** সপ্তাহ ৭-এ FastAPI-তে SSE streaming endpoint বানাবেন — "chat apps show text as it is generated" (ID Stage 1)। সপ্তাহ ৭-এর আগে SDK-স্তরে streaming না দেখলে SSE-র концепт শুকনো লাগবে। UX-এর দিক থেকেও streaming দরকার — ১০ সেকেন্ড অপেক্ষা vs সাথে সাথে লেখা দেখা।

**যাচাই:** একই prompt streaming আর non-streaming-এ চালিয়ে দেখুন — streaming-এ প্রথম token কত দ্রুত আসে, শেষ কতক্ষণে। `flush=True` না দিলে output বাফার হয়ে একবারে আসতে পারে — এটা নিজে দেখুন।

**সোর্স:** [ID Stage 2 — "Calling LLM APIs": Streaming responses] + [ID Stage 1 — "FastAPI: Streaming responses with SSE" (precursor)]

---

### ৩.৩ Multimodal Input — Image, PDF, Audio

**কী শিখবেন:** অনেক মডেল এখন শুধু টেক্সট নয়, **ছবি** (vision), **PDF** (সাধারণত পেজ→ছবি বা টেক্সট extraction), **অডিও** (কিছু মডেল সরাসরি; নয়তো আলাদা speech-to-text মডেল) ইনপুট নিতে পারে। API-তে সাধারণত content-কে list বানিয়ে তার ভেতরে টেক্সট ও image part রাখতে হয় (provider-ভেদে ফরম্যাট ভিন্ন — base64 বা URL)। এখানে শুধু **একটা ছবি পাঠিয়ে বর্ণনা নেওয়ার** মতো একটা কল করুন — গভীরে নয়।

**কেন:** সপ্তাহ ৫-এর প্র্যাকটিস প্রজেক্ট "invoice extractor — PDF/photo → JSON" — সেখানে ছবি/PDF ইনপুট লাগবে। সপ্তাহ ৮-এর document processing (OCR, scanned pages) — একই ধারণা। InterviewDuniya-র Stage 2-এ "Images, PDFs and audio as inputs" আলাদা বুলেট। আজ একবার করে দেখলে পরে "এটা কীভাবে করে" প্রশ্ন থাকবে না।

**যাচাই:** একটা ছবি (যেমন invoice বা ছোট ছবি) পাঠিয়ে মডেলকে বর্ণনা করতে বলুন। বলতে পারবেন — ইনপুটটা messages-এ কীভাবে গেল, আর টেক্সট-only কলের থেকে কী বদলাল।

**সোর্স:** [ID Stage 2 — "Calling LLM APIs": Images, PDFs and audio as inputs] + [ID Stage 2 — "Q16 Documents, images, audio and screens" (precursor)]

---

### ৩.৪ Token Counting (`tiktoken`)

**কী শিখবেন:** কোডে token গোনা:
```python
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")  # বা encoding_for_model("gpt-4o-mini")
tokens = enc.encode("Hello world")
print(len(tokens))          # token সংখ্যা
print(enc.decode(tokens))   # ফেরত টেক্সট
```
messages-এর মোট token হিসাব করতে হলে প্রতিটা message-এর content encode করে যোগ করুন, সাথে সামান্য overhead (role/formatting-এর জন্য; provider হিসাব ভিন্ন হতে পারে)। **সতর্কতা:** `tiktoken` OpenAI-র tokenizer — Anthropic/Gemini-র tokenizer ভিন্ন, তাই ওদের জন্য provider-এর count API বা আনুমানিক হিসাব ব্যবহার করুন। শেখার জন্য আনুমানিক হিসাবই যথেষ্ট।

**কেন:** সপ্তাহ ৪-এ conversation history-তে token বাজেট হিসাব করবেন (কত token বাকি?)। সপ্তাহ ১৭-এ cost model — input token × দাম। সপ্তাহ ১৮-এ "denial of wallet" — কেউ ইচ্ছাকৃতভাবে বড় prompt পাঠিয়ে বিল বাড়াতে পারে; token হিসাব জানলে প্রতিরোধ করা যায়। আজ থেকে প্রতিটা কলের token লগ করা শুরু করুন (রিচুয়াল ৩)।

**যাচাই:** একটা বাংলা বাক্য আর তার ইংরেজি অনুবাদ encode করে token সংখ্যা তুলনা করুন। messages list-এর মোট token হিসাব করার একটা ছোট function লিখুন।

**সোর্স:** [ID Stage 2 — "Calling LLM APIs": Counting tokens and estimating cost] + [120D Day 3]

---

### ৩.৫ Cost Estimation

**কী শিখবেন:** খরচের হিসাব: `cost = (input_tokens × input_price_per_token) + (output_tokens × output_price_per_token)`। দাম সাধারণত প্রতি ১M (মিলিয়ন) token-এ দেওয়া থাকে — তাই ভাগ করতে হয় `1_000_000` দিয়ে। Input আর output-এর দাম আলাদা (output সাধারণত বেশি)। কিছু মডেলে prompt caching থাকলে cached input সস্তা। প্রতিটা response-এ provider usage দেয় (OpenAI: `resp.usage.prompt_tokens`, `completion_tokens`) — এটাই সবচেয়ে নির্ভরযোগ্য হিসাব।

```python
in_tok = resp.usage.prompt_tokens
out_tok = resp.usage.completion_tokens
cost = in_tok * IN_PRICE_PER_TOKEN + out_tok * OUT_PRICE_PER_TOKEN
```
**লগ:** প্রতিটা কলের `model, in_tok, out_tok, latency, cost` একটা লাইনে লিখুন (`metrics.md` বা `costs.jsonl`) — সপ্তাহ ৩ থেকেই (IND)।

**কেন:** সপ্তাহ ১৭-এর "cost per successful task" — সফল টাস্কপ্রতি খরচ, call-প্রতি নয়। সপ্তাহ ১৯-এর cost cutting — model routing, prompt caching, batch API। আজ থেকে মাপা না শুরু করলে পরে "কেন বিল বেড়েছে" প্রশ্নের উত্তর দিতে পারবেন না। এটা `metrics.md`-এর প্রথম আসল ডেটা।

**যাচাই:** একটা কলের actual usage দেখে দাম হিসাব করুন (provider-এর দামের পাতা থেকে)। `metrics.md`-এ অন্তত ৫টা কলের এন্ট্রি থাকবে।

**সোর্স:** [ID Stage 2 — "Calling LLM APIs": Counting tokens and estimating cost] + [ID Stage 14 — "Cost per successful task" (precursor)] + [IND — সপ্তাহ ৩ থেকে cost logging]

---

### ৩.৬ Rate Limits, Retries with Backoff

**কী শিখবেন:** Provider-এ rate limit থাকে (requests per minute / tokens per minute)। সীমা ছাড়ালে **429 Too Many Requests** আসে (সপ্তাহ ১-এ status code শিখেছেন — এটা 4xx, কিন্তু retry-যোগ্য)। Server-side সাময়িক সমস্যায় **500/502/503** — এগুলোও retry-যোগ্য। কিন্তু **400 (bad request), 401 (bad key), 403, 404** — retry করবেন না (একই request আবার পাঠালে একই ফল)।

**Exponential backoff:** ব্যর্থ হলে অপেক্ষা করে আবার চেষ্টা — প্রতিবার অপেক্ষা দ্বিগুণ (1s, 2s, 4s, 8s...) সাথে সামান্য random jitter (যাতে সব client একসাথে আবার না ধাক্কা দেয়)। `Retry-After` header থাকলে সেটা মানুন।
```python
import time, random

def call_with_retry(fn, max_retries=4):
    for attempt in range(max_retries):
        try:
            return fn()
        except RateLimitError:  # 429
            wait = (2 ** attempt) + random.random()
            time.sleep(wait)
        except APIStatusError as e:
            if e.status_code >= 500 and attempt < max_retries - 1:
                time.sleep((2 ** attempt) + random.random())
            else:
                raise
    raise RuntimeError("Exhausted retries")
```
(অনেক SDK নিজেই retry করে — `max_retries` প্যারামিটার থাকে; কিন্তু নিজে লিখে বুঝলে পরে সপ্তাহ ৭-এ FastAPI background worker আর সপ্তাহ ১৫-এ durable execution সহজ হবে। `tenacity` লাইব্রেরিও দেখতে পারেন — optional।)

**কেন:** সপ্তাহ ৬-এ agent loop-এ tool failure-এ retry লাগবে; সপ্তাহ ৭-এ timeout/cancellation; সপ্তাহ ১৫-এ durable execution (retries, idempotent steps); সপ্তাহ ১৭-এ reliability (fallbacks, circuit breakers)। আজ নিজে লিখে না বুঝলে পরে library-র জাদু মনে হবে। Interview-এ "API rate limit কীভাবে handle করবেন" কমন প্রশ্ন।

**যাচাই:** ইচ্ছাকৃতভাবে একটা 429/500 তৈরি করে (যেমন ভুল rate limit সেটিং বা mock) দেখুন retry কাজ করে কি না। log-এ দেখুন প্রতিটা attempt-এর wait কত ছিল। `400` দিলে retry না হয়ে সরাসরি raise হয় কি না দেখুন।

**সোর্স:** [ID Stage 2 — "Calling LLM APIs": Rate limits, retries with backoff] + [ID Stage 14 — "Reliability: fallbacks" (precursor)] + [120D Day 6.5 — timeout/backoff/logging-এর পূর্বসূত্র]

---

## গুচ্ছ ৪ — Conversation State (Basic Multi-Turn)

> **আবার মনে করিয়ে দিই:** এখানে basic conversation state — messages list ধরে রাখা, truncation, summarization। গভীর memory (long-term, semantic/episodic/procedural, Mem0/Letta, deletion) সপ্তাহ ১৩-এ। এখন শুধু "চ্যাটে প্রসঙ্গ ধরে রাখা"।

### ৪.১ Messages List ও Role

**কী শিখবেন:** Multi-turn চ্যাট মানে প্রতিটা user বার্তা আর assistant উত্তর **history-তে জমা রাখা**, আর প্রতিটা নতুন কলে পুরো history পাঠানো। LLM নিজে কিছু মনে রাখে না — আপনি history পাঠান, সে প্রসঙ্গ বোঝে।
```python
history = [{"role": "system", "content": "You are a helpful assistant."}]

def chat(user_msg: str) -> str:
    history.append({"role": "user", "content": user_msg})
    resp = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=history,
        temperature=0.2,
    )
    answer = resp.choices[0].message.content
    history.append({"role": "assistant", "content": answer})
    return answer
```
**গুরুত্বপূর্ণ:** assistant-এর উত্তর history-তে যোগ করতে ভুলবেন না — না হলে মডেল আগের উত্তর "দেখে" না, প্রসঙ্গ ভেঙে যায়। system message সাধারণত সবসময় প্রথমে থাকে, কখনো truncate করবেন না।

**কেন:** সপ্তাহ ৬-এ agent loop-এ প্রতিটা step-এর ফল messages-এ যোগ হবে; সপ্তাহ ১২-এ LangGraph state-এ messages থাকবে; সপ্তাহ ১৩-এ memory এই ধারণার গভীর রূপ। আজ messages list সঠিকভাবে maintain না করলে সব ভেঙে যাবে।

**যাচাই:** ২–৩ turn চ্যাট করুন যেখানে দ্বিতীয় প্রশ্ন প্রথম উত্তরের ওপর নির্ভর করে (যেমন "আমার নাম রহিম" → "আমার নাম কী?")। assistant role যোগ না করে দেখুন মডেল ভুলে যায় কি না।

**সোর্স:** [ID Stage 2 — "Calling LLM APIs": Chat messages] + [120D Day 4 — "Multi-Turn Memory"]

---

### ৪.২ Truncation (Context বাজেটের ভেতরে রাখা)

**কী শিখবেন:** History বাড়তে থাকলে context window ভরে যাবে — তখন কী করবেন? **Truncation** = পুরোনো বার্তা বাদ দেওয়া। কৌশল:
- **সরল:** শেষ N turn রাখুন (system + শেষ ১০টা message)। বাকিটা বাদ।
- **Token-বাজেট:** system + শেষ থেকে যতগুলো message যোগ করলে মোট token `budget` (যেমন 2000) এর মধ্যে থাকে, ততগুলো রাখুন। বাকিটা বাদ।
- **গুরুত্বপূর্ণ:** system message কখনো বাদ নয়; user-এর সর্বশেষ প্রশ্নও নয়।
```python
def trim_history(history, max_tokens, enc):
    system = history[0]
    rest = history[1:]
    total = count_tokens([system], enc)
    kept = []
    for msg in reversed(rest):
        t = count_tokens([msg], enc)
        if total + t > max_tokens:
            break
        kept.append(msg)
        total += t
    return [system] + list(reversed(kept))
```
(শেষ থেকে শুরু করে যোগ করা — যাতে সাম্প্রতিক প্রসঙ্গ আগে রাখা হয়।)

**কেন:** সপ্তাহ ৭-এ background worker-এ long conversations; সপ্তাহ ১১-এ context engineering ("কী context-এ রাখব, কী বাদ"); সপ্তাহ ১৩-এ summarization + memory rules। আজ trim function না লিখলে context window error-এ আটকে যাবেন।

**যাচাই:** একটা trim function লিখুন যেটা token বাজেটের ভেতরে history রাখে; test করুন: system সবসময় থাকে, শেষ user message থাকে, পুরোনো message বাদ পড়ে।

**সোর্স:** [ID Stage 2 — "Chat messages" + conversation state] + [120D Day 4 — "history limit test"]

---

### ৪.৩ Summarization (পুরোনো কথা সংক্ষেপে রাখা)

**কী শিখবেন:** Truncation-এ পুরোনো তথ্য হারায়। **Summarization** = পুরোনো turn-গুলোকে মডেল দিয়ে সংক্ষেপ করে একটা বার্তায় বদলে দেওয়া — তারপর সেটা history-তে রাখা। প্যাটার্ন:
1. history-তে message সংখ্যা/ token সীমা ছাড়ালে —
2. পুরোনো অংশ (system বাদে) মডেলকে দিয়ে সারাংশ বানান: "এই কথোপকথনের মূল তথ্যগুলো ৩ লাইনে সংক্ষেপ করো"
3. পুরোনো অংশ বাদ দিয়ে একটা `assistant` বা `system` বার্তায় সারাংশ বসান
4. নতুন turn-গুলো স্বাভাবিকভাবে চলতে থাকে
```python
def summarize_old(history):
    old = history[1:-4]  # system + শেষ ২ turn বাদে
    summary = call_llm("Summarize this conversation:", old)
    return [history[0], {"role": "assistant", "content": f"[Earlier summary]: {summary}"}] + history[-4:]
```
**সতর্কতা:** summarization নিজেও একটা LLM call — খরচ ও ভুলের সুযোগ আছে। গুরুত্বপূর্ণ তথ্য (নাম, তারিখ, সিদ্ধান্ত) হারাতে পারে — তাই সপ্তাহ ১৩-এ "memory rules" (কী রাখব, কী ভুলব) আসবে।

**কেন:** সপ্তাহ ১৩-এ short-term memory-র মূল কৌশল এটাই; সপ্তাহ ১২-এ LangGraph checkpointer-এ state সংরক্ষণ; সপ্তাহ ১৫-এ multi-agent handoff-এ context সংক্ষেপ করা। আজ basic প্যাটার্নটা করে দেখা ভালো।

**যাচাই:** ১০ turn চ্যাট চালিয়ে দেখুন summarization কাজ করে কি না — সারাংশে মূল তথ্য আছে কি না, তারপরের প্রশ্নে মডেল সেই তথ্য ব্যবহার করতে পারে কি না।

**সোর্স:** [ID Stage 2 — conversation state] + [120D Day 4 — "Multi-Turn Memory"] + [ID Stage 5 — "Short-term memory" (precursor)]

---

### ৪.৪ History Limit Test

**কী শিখবেন:** Trim/summarization ঠিক আছে কি না, সেটা **test** দিয়ে প্রমাণ করা। Pure function (network ছাড়া) test করুন:
- `test_trim_keeps_system`: system message কখনো বাদ পড়ে না
- `test_trim_drops_oldest`: token বাজেট ছাড়ালে সবচেয়ে পুরোনো message বাদ পড়ে
- `test_trim_keeps_last_user`: শেষ user message সবসময় থাকে
- `test_token_budget_not_exceeded`: trim-এর পর মোট token ≤ বাজেট
- `test_summarize_replaces_old`: summarization-এর পর message সংখ্যা কমে, সারাংশ থাকে

**কেন:** সপ্তাহ ২-এ fixture/parametrize শিখেছেন — এখানে সেটা প্রয়োগ। সপ্তাহ ১৭-এ eval-এ "trajectory/state" যাচাই — একই ধরনের test-thinking। Mock API ছাড়া pure function test করা সপ্তাহ ৭-এর mocking-এর প্রস্তুতি।

**যাচাই:** উপরের ৫টা test লিখে `pytest` চালান — সব pass। API কল ছাড়াই test চলবে।

**সোর্স:** [120D Day 4 — "history limit test"] + [120D Day 7 — pytest practice]

---

## গুচ্ছ ৫ — .env ও Secrets (পুনঃপ্রয়োগ, নতুন শেখা নয়)

### ৫.১ আসল API Key নিরাপদে রাখা

**কী শিখবেন:** সপ্তাহ ১-এ `.env` + `python-dotenv` + `.gitignore` শিখেছেন — এখানে আসল key দিয়ে প্রয়োগ। `.env`:
```
OPENAI_API_KEY=sk-...
```
`.gitignore`-এ: `.env`, `*.db`, `__pycache__/`, `.venv/`। টিমের জন্য `.env.example` (key ছাড়া, শুধু কী কী লাগবে)। `load_dotenv()` প্রথমে কল করুন। key কখনো print/log করবেন না — log-এ শুধু "key loaded" বা masked form (`sk-...abc` এর শেষ ৪ অক্ষর)।

**কেন:** key leak হলে বিল আসবে এবং revoke করতে হবে। সপ্তাহ ১৮-এ "secrets management (Vault, never put secrets in prompts)" — এই অভ্যাসের পরিণত রূপ। সপ্তাহ ৩ থেকে প্রতি API call-এ cost logging শুরু — key যেন log-এ না পড়ে, সেটাও নিশ্চিত করুন।

**যাচাই:** `git status`-এ `.env` দেখা যায় না। `.env` না থাকলে meaningful error দেয় ("OPENAI_API_KEY missing — copy .env.example")।

**সোর্স:** [ID Stage 0 — "Python for real projects": .env] (পুনঃপ্রয়োগ) + [120D Day 3 — "Environment, Secrets ও LLM API"]

---

## সপ্তাহ ৩-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** একটা **CLI LLM Chat** — multi-turn, streaming, token/cost লগিং, retry সহ।

**কাঠামো:**
- `chat.py` — main loop: user input → messages-এ যোগ → API call (streaming) → assistant উত্তর messages-এ যোগ → print
- `llm_client.py` — API wrapper: retry/backoff, token counting, cost হিসাব, log লেখা
- `history.py` — `trim_history(history, max_tokens)` + `summarize_old(history)` (pure functions, testable)
- `config.py` — `.env` থেকে model, temperature, max_tokens, token budget
- `experiments/temperature_compare.py` — একই prompt temperature 0 / 0.7 / 1.2-এ চালিয়ে ফল সংরক্ষণ
- `experiments/token_count.py` — ইংরেজি vs বাংলা token সংখ্যা তুলনা
- `experiments/vision_demo.py` — (ঐচ্ছিক) একটা ছবি পাঠিয়ে বর্ণনা নেওয়া
- `metrics.md` — প্রতিটা API কলে: model, in_tok, out_tok, latency, cost
- `tests/test_history.py` — ৫টা pure-function test (উপরে ৪.৪)
- `README.md`, `demo.md`, `bugs.md`, `.env.example`, `.gitignore`

**কেন এই প্রজেক্ট:** সপ্তাহ ৩-এর প্রায় সব টপিক একসাথে প্রয়োগ করে — token counting, temperature তুলনা, chat messages, streaming, retry/backoff, cost logging, conversation state (trim + summarize)। ১২০ দিনের প্ল্যানের Day 3 practice (`.env` key, API call, token count, temperature তুলনা) + Day 4 practice (multi-turn chatbot, history limit test) দুটোই এতে কভার হয়। সপ্তাহ ৭-এর FastAPI streaming endpoint-এর সরল precursor।

**বোনাস (যদি সময় থাকে):** একটা ছোট `cost_report.py` — `metrics.md`/`costs.jsonl` পড়ে মোট/গড় cost, token, latency দেখাবে। সপ্তাহ ১৭-এর dashboard-এর বীজ।

---

## ৫টা রিচুয়াল — সপ্তাহ ৩-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/`-এ নতুন ফোল্ডার `week03-llm-chat/`।
- ভেতরে উপরের কাঠামো। `.env` কখনো commit নয়; `.env.example` commit করুন। `.gitignore`-এ `*.db`, `.env`, `__pycache__/`।
- **অন্তত একটা branch + PR** — PR description: "Week 3: LLM CLI chat with streaming, token/cost logging, history trim/summarize"।
- `week01-cli-tool/` আর `week02-oop-sql/` অক্ষত থাকবে।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান:**
1. `chat()`-এ assistant-এর উত্তর history-তে append করা সরিয়ে দিন — দেখুন দ্বিতীয় turn-এ মডেল আগের কথা ভুলে যায়।
2. `trim_history`-এ system message-কেও বাদ দেওয়ার সুযোগ রাখুন (বা `history[1:]`-এর বদলে `history` ব্যবহার করুন) — দেখুন system instruction হারিয়ে উত্তর বদলে যায়।

`bugs.md`:
```
## Bug 3 — [তারিখ]
কী ভেঙেছিল: assistant উত্তর history-তে যোগ হচ্ছিল না
কীভাবে ধরলাম: দ্বিতীয় প্রশ্নে মডেল আগের নাম মনে করতে পারছিল না; history print করে দেখলাম assistant role নেই
কীভাবে ঠিক করলাম: answer append করলাম
শিক্ষা: multi-turn-এ history-র প্রতিটা role অপরিহার্য; test দিয়ে ধরা যায়
```

**বাইসাপ্তাহিক (এই সপ্তাহে):** একটা open-source LLM SDK/রিপোতে (openai-python, litellm, tenacity) একটা ছোট issue/PR পড়ুন — retry/streaming সংক্রান্ত হলে ভালো। কোথায় কী বদলেছে ও কেন — এক প্যারা লিখে রাখুন।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (এখন আংশিক)
**সপ্তাহ ৮ থেকে official** — কিন্তু সপ্তাহ ৩ থেকে **cost logging বাধ্যতামূলক** (IND)। এই সপ্তাহে:
- একই prompt ১০ বার চালান (temperature 0.7) — প্রতিটার in/out token, latency, cost লগ করুন `metrics.md`-এ। দেখুন token সংখ্যা কি একই থাকে, latency কত varies, উত্তর কত ভিন্ন।
- baseline: গড় latency, গড় token, মোট cost — লিখে রাখুন। সপ্তাহ ৮-এ লোড টেস্টের তুলনার ভিত্তি।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**এই সপ্তাহে দ্বিতীয় cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric দিন: "correctness, error handling, retry logic, secret safety, testability — এই ৫-এ আমার `llm_client.py` ও `history.py` review করো, প্রতিটা comment-এ line number দাও, শুধু praise নয়" — তারপর প্রতিটা comment নিজে যাচাই করুন, কোনটা মানবেন/কেন, লিখে রাখুন।
- (খ) Reddit/GitHub-এ একটা PR-এ comment দিন (retry বা streaming নিয়ে)।
- (গ) একজন partner-এর সাথে swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note
`demo.md` (৩–৫ লাইন):
```
# Week 3 — LLM CLI Chat
কী করে: multi-turn chat, streaming, token/cost লগ, history trim/summarize
কীভাবে চালাবে: python chat.py  (আগে .env-এ OPENAI_API_KEY)
কী ভাঙা: summarization এখনো শুধু एकবার হয়, একাধিকবার হলে পুরোনো সারাংশ হারাতে পারে; vision demo optional
পরের ধাপ: Week 4-এ prompt engineering + structured output; Week 5-এ Pydantic validation
```
স্ক্রিন রেকর্ডিং এখনো নয় (সপ্তাহ ১০ থেকে)।

---

## সপ্তাহ ৩-এর exit gate

সপ্তাহ ৪-এ যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. Token কী, আর কেন বাংলা টেক্সট ইংরেজির চেয়ে বেশি token খায়?
2. Context window আর max output tokens-এর পার্থক্য কী? `input + max_output > context_window` হলে কী হয়?
3. `temperature=0` আর `temperature=1`-এ কী বদলায়? `top-p` কী নিয়ন্ত্রণ করে?
4. Chat API-তে system, user, assistant role-এর প্রতিটার কাজ কী? assistant role history-তে না রাখলে কী হয়?
5. Hallucination কেন হয় — কমপক্ষে ৩টা কারণ, প্রতিটার এক লাইনের সমাধান।
6. Pretraining, instruction tuning, RLHF — এক লাইনে পার্থক্য।
7. Streaming কীভাবে কাজ করে? `flush=True` না দিলে কী হয়?
8. 429 আর 400 — কোনটা retry করবেন, কোনটা নয়, কেন? Exponential backoff-এ jitter কেন দরকার?
9. Conversation history বাড়লে কী করবেন — দুটো কৌশল ও প্রতিটার একট। সমস্যা।
10. একটা request-এর cost কীভাবে হিসাব করবেন? Input আর output-এর দাম কি এক?
11. Multimodal input মানে কী — একটা উদাহরণ দিন।

**১১-এর মধ্যে ৯টা পারলে** সপ্তাহ ৪-এ যান। কম হলে — বিশেষ করে **প্রশ্ন ২, ৩, ৪, ৫, ৮** — আবার দেখে নিন, কারণ সপ্তাহ ৪-এ (prompt engineering/structured output), সপ্তাহ ৫-এ (Pydantic validation), সপ্তাহ ৬-এ (tool calling) এগুলো সরাসরি ফিরে আসবে।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Tokens, tokenizer, BPE, tiktoken | ID Stage 2 "How LLMs work" | 120D Day 3 |
| Embeddings (intuition) | ID Stage 2 "How LLMs work" | 120D Day 3 |
| Transformers, attention (concept) | ID Stage 2 "How LLMs work" | — |
| Next-token prediction | ID Stage 2 "How LLMs work" | — |
| Pretraining vs instruction tuning vs RLHF | ID Stage 2 "How LLMs work" | — |
| Hallucination কেন হয় | ID Stage 2 "How LLMs work" | ID Stage 3 "Reducing hallucination" (precursor) |
| Context window, max output | ID Stage 2 "Key settings" | — |
| Temperature, top-p | ID Stage 2 "Key settings" | 120D Day 3 practice |
| Stop sequences | ID Stage 2 "Key settings" | — |
| Chat messages (system/user/assistant) | ID Stage 2 "Calling LLM APIs" | 120D Day 3 |
| Streaming | ID Stage 2 "Calling LLM APIs" | ID Stage 1 FastAPI SSE (precursor) |
| Multimodal input (image/PDF/audio) | ID Stage 2 "Calling LLM APIs" | ID Stage 2 Q16 (precursor) |
| Token counting | ID Stage 2 "Calling LLM APIs" | 120D Day 3 |
| Cost estimation | ID Stage 2 "Calling LLM APIs" | ID Stage 14 (precursor), IND cost logging |
| Rate limits, retries, backoff | ID Stage 2 "Calling LLM APIs" | 120D Day 6.5 (precursor) |
| Messages list, role, multi-turn | ID Stage 2 | 120D Day 4 "Multi-Turn Memory" |
| Truncation, summarization | ID Stage 2 conversation state | 120D Day 4, ID Stage 5 (precursor) |
| History limit test | 120D Day 4 | 120D Day 7 pytest practice |
| .env/secrets পুনঃপ্রয়োগ | ID Stage 0 ".env" | 120D Day 3 "Environment, Secrets" |
| Cost logging প্রতি কলে | IND | ID Stage 14 (precursor) |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) token + context window + temperature-এর হিসাব ও intuition, (২) messages list ও conversation state (system কখনো বাদ নয়, assistant append করতে ভুলবেন না), (৩) 429/5xx retry with backoff + প্রতি কলে token/cost লগ। বাকি সব (embeddings, multimodal, summarization-এর গভীরতা, vision demo) সপ্তাহ ৪–৯-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ৫–৬-এর structured output ও tool calling-এর ভিত্তি।
