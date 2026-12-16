# সপ্তাহ ৬ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** মডেলকে আপনার কোডের function ডাকতে শেখানো (tool calling — schema, registry, argument validation, result message), আর সেই function call-গুলোকে একটা লুপে চালানো (ReAct: reason → act → observe) — যে লুপ নিজে থেকে থামে, খরচের সীমা মানে, আর প্রতিটা step structured log-এ রেখে দেয়।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 2]** = InterviewDuniya "Tool calling", **[ID Stage 4]** = "Tool design", "Reasoning patterns", **[120D Day 8/9]** = Day 8 (Tool Schema ও Registry), Day 9 (ReAct Loop), **[120D Day 6.5]** = Prompt Engineering ও Reliability, **[IND]** = রোডম্যাপে নেই, ইন্ডাস্ট্রি প্র্যাকটিস।

> **সপ্তাহ ৫-এর সাথে সংযোগ:** সপ্তাহ ৫-এর `ExpenseExtractor.extract(text)`-কে এই সপ্তাহে একটা **tool** বানাবেন (`extract_invoice`)। তারপর `get_time`, `calculate` মিলিয়ে ৩টা tool-এর agent loop — যেটা ১২০ দিনের প্ল্যানের **Project 1 (Multi-Tool CLI Assistant)**-এর কোর। সপ্তাহ ৬ শেষে গেট, তারপর Project 1 ফর্মালি শুরু।
>
> **ফ্রেমওয়ার্ক ছাড়া:** সব নিজে লিখবেন — SDK-র tool calling capability ব্যবহার করবেন (এটা API-র অংশ), কিন্তু registry, validation, loop সব আপনার কোড।

---

## গুচ্ছ ১ — Tool Calling Basics (মডেল → কোড → ফল → মডেল)

### ১.১ Tool Schema (JSON Schema for Tools)

**কী শিখবেন:** মডেলকে কোনো function চালাতে বলতে হলে আগে জানাতে হবে — **কোন function আছে, কী নাম, কী কাজ করে, কী কী argument নেয়**। এটাই tool schema — OpenAI/Anthropic/Gemini সবাই JSON schema ফরম্যাটে চায়:
```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_time",
            "description": "Return the current time in the given IANA timezone.",
            "parameters": {
                "type": "object",
                "properties": {
                    "timezone": {
                        "type": "string",
                        "description": "IANA timezone, e.g. 'Asia/Dhaka'",
                    }
                },
                "required": ["timezone"],
            },
        },
    }
]
```
**গুরুত্বপূর্ণ:** `description` আর প্রতিটা parameter-এর `description` মডেলের **একমাত্র দিশা** — ভালো description না দিলে মডেল ভুল tool ডাকবে বা ভুল argument দেবে (দেখুন গুচ্ছ ৩)। `parameters` হলো JSON Schema — `type`, `properties`, `required`, `enum`, `minimum`/`maximum` ইত্যাদি constraint দেওয়া যায়।

**কেন:** সপ্তাহ ৫-এ আপনি **output**-এর schema (Pydantic) শিখেছেন; এটা তার উল্টো দিক — **input**-এর schema মডেলকে জানানো। সপ্তাহ ৭-এ FastAPI-তে request/response schema (Pydantic) আবার আসবে; সপ্তাহ ১৪-এ MCP server-এ tool registration একই ধারণা। InterviewDuniya Stage 2-এর "Describing tools with a schema"।

**যাচাই:** `get_time`-এর schema লিখে মডেলকে পাঠান — মডেল কি `tool_calls`-এ `get_time` ডাকল, argument-এ `{"timezone": "Asia/Dhaka"}` এলো কি? `description` বদলে (যেমন অস্পষ্ট করে) দেখুন মডেল ভুল ডাকে কি না।

**সোর্স:** [ID Stage 2 — "Tool calling": Describing tools with a schema] + [120D Day 8 — "Tool Schema ও Registry"]

---

### ১.২ মডেল Tool বেছে নেয়, আপনার কোড চালায়, ফল ফেরে

**কী শিখবেন:** Tool calling-এর মূল চক্র — ৪ ধাপ:
1. **আপনি** messages + `tools` পাঠান।
2. **মডেল** সিদ্ধান্ত নেয় — হয় সাধারণ টেক্সট দেয় (শেষ), নয়তো `tool_calls` দেয়: `[{"id": "call_abc", "function": {"name": "get_time", "arguments": "{\"timezone\":\"Asia/Dhaka\"}"}}]`। **মনোযোগ:** মডেল function **চালায় না** — শুধু "এই function টা এই argument দিয়ে চালাও" বলে।
3. **আপনার কোড** function চালায়।
4. **আপনি** মডেলের কাছে ফল ফেরান — `{"role": "tool", "tool_call_id": "call_abc", "content": "<json>"}` — তারপর মডেল আবার ডাকেন, যাতে সে ফল দেখে পরের ধাপ ঠিক করে।

```python
# ধাপ ২ — মডেলের সিদ্ধান্ত
resp = client.chat.completions.create(
    model="gpt-4o-mini", messages=messages, tools=tools,
    tool_choice="auto", temperature=0,
)
msg = resp.choices[0].message

if msg.tool_calls:                       # ধাপ ৩ — আপনার কোড চালায়
    messages.append(msg)                 # assistant message (tool_calls সহ) history-তে
    for tc in msg.tool_calls:
        name = tc.function.name
        args = json.loads(tc.function.arguments)
        result = REGISTRY[name]["fn"](**args)
        messages.append({                # ধাপ ৪ — ফল ফেরত
            "role": "tool",
            "tool_call_id": tc.id,
            "content": json.dumps(result, ensure_ascii=False),
        })
    # মডেলকে আবার ডাকুন — সে ফল দেখে উত্তর/পরের tool ঠিক করবে
    resp2 = client.chat.completions.create(
        model="gpt-4o-mini", messages=messages, tools=tools,
    )
```

**সতর্কতা:** `msg` (assistant message, `tool_calls` সহ) **অবশ্যই** history-তে যোগ করতে হবে — না হলে মডেল জানে না কোন `tool_call_id`-র ফল আসছে; API error দেয়। `tc.id` আর `tool_call_id` মিলতে হবে।

**কেন:** এটাই agent-এর মূল কাঠামো — agent = LLM + tools + loop + goal। সপ্তাহ ৬-এর ReAct loop (গুচ্ছ ৪), সপ্তাহ ১২-এর LangGraph node/edge, সপ্তাহ ১৪-এর MCP server-এর handler — সব এই ৪-ধাপেরই generalization। এই চক্র না বুঝলে "মডেল কেন নিজে থেকে tool চালাল না" প্রশ্নে আটকে যাবেন (উত্তর: মডেল চালায় না — আপনি চালান)।

**যাচাই:** `get_time` tool সহ মডেলকে "এখন ঢাকায় কটা বাজে?" জিজ্ঞেস করুন। দেখুন — প্রথম response-এ `tool_calls` (টেক্সট নয়), আপনি function চালিয়ে `role: tool` message দিলেন, দ্বিতীয় response-এ মডেল সেই ফল ব্যবহার করে উত্তর দিল। `assistant` message history-তে না দিলে কী error আসে দেখুন।

**সোর্স:** [ID Stage 2 — "Tool calling": Model chooses a tool, your code runs it, the result goes back] + [120D Day 8]

---

### ১.৩ Parallel Tool Calls

**কী শিখবেন:** মডেল একসাথে **একাধিক** tool ডাকতে পারে — `tool_calls` লিস্টে ২+ entry। যেমন "ঢাকায় এখন কটা বাজে আর ১২৫ × ৩৭ কত?" — মডেল `get_time` আর `calculate` দুটোই এক response-এ ডাকতে পারে (`parallel_tool_calls=True`, ডিফল্ট অনেক provider-এ)। **আপনার কোড:** লিস্টের প্রতিটা entry-র জন্য function চালান, প্রতিটার জন্য একটা `role: tool` message (সঠিক `tool_call_id` সহ) যোগ করুন — তারপর একবার মডেলকে ডাকুন (সব ফলের ওপর একসাথে সিদ্ধান্ত নেবে)।
```python
messages.append(msg)                              # assistant message (সব tool_calls সহ)
for tc in msg.tool_calls:                         # প্রতিটার জন্য
    args = json.loads(tc.function.arguments)
    result = REGISTRY[tc.function.name]["fn"](**args)
    messages.append({"role": "tool", "tool_call_id": tc.id,
                     "content": json.dumps(result)})
# একবার মডেল — সব ফল একসাথে
```
**সতর্কতা:** কোন `tool_call_id`-র ফল কোন message-এ — গুলিয়ে ফেলবেন না; মডেল মিলিয়ে দেখে। একটা fail করলে সেটার জন্যও `role: tool` message দিন — `{"error": "..."}` সহ (গুচ্ছ ৩.৩)।

**কেন:** সপ্তাহ ৭-এ async/parallel (asyncio.gather); সপ্তাহ ১১-এ multi-agent parallel; সপ্তাহ ১৪-এ A2A parallel tasks। আজ parallel tool call না বুঝলে "এক response-এ দুটো tool কেন" বিভ্রান্তি থাকবে। InterviewDuniya Stage 2-এ "Parallel tool calls" আলাদা বুলেট।

**যাচাই:** এমন প্রশ্ন করুন যেটা দুটো tool একসাথে দরকার ("ঢাকার সময় বলো আর ২+৩ কত?") — এক response-এ দুটো `tool_calls` আসে কি না; দুটোর ফলই সঠিকভাবে ফেরত গেল কি না। একটা tool-এর error দিলে অন্যটা ঠিক চলল কি না দেখুন।

**সোর্স:** [ID Stage 2 — "Tool calling": Parallel tool calls] + [120D Day 8]

---

### ১.৪ Result Message Format (role: tool, tool_call_id, content)

**কী শিখবেন:** Tool-এর ফল ফেরানোর message-এর ফরম্যাট:
```python
{"role": "tool", "tool_call_id": "call_abc123", "content": "{\"time\": \"2026-12-16T14:23:00+06:00\"}"}
```
- **`role: "tool"`** — মডেল বুঝবে এটা তারই ডাকা function-এর ফল।
- **`tool_call_id`** — মডেলের `tc.id`-র সাথে হুবহু মিল।
- **`content`** — সাধারণত **string** — structured ফল হলে `json.dumps(...)` করে string বানান (মডেল JSON string পড়ে বুঝবে)। ফল যত ছোট-স্পষ্ট, তত মডেলের পক্ষে ব্যবহার করা সহজ।
- **কত ফল দেবেন?** পুরো ডেটা নয়, যতটুকু দরকার — excess token খরচ, মডেল বিভ্রান্ত (দেখুন ৪.২-এ context window)।

**কেন:** এই message-টাই মডেলের "observation" — ReAct loop-এ reason → act → **observe**র "observe"। সপ্তাহ ৭-এ FastAPI SSE streaming-এ এই message history ধরে streaming; সপ্তাহ ১২-এ LangGraph state-এ একই messages। সপ্তাহ ১৭-এর eval-এ trajectory-র অংশ। ভুল `tool_call_id`/role হলে API error — এই ফাঁদে কম মানুষ পড়েন না।

**যাচাই:** `tool_call_id` ইচ্ছাকৃতভাবে ভুল দিন — API error দেখুন। `role: "tool"` ছাড়া (user হিসেবে ফল দিলে) কী হয় দেখুন। ফল string না দিয়ে dict দিলে API কী বলে দেখুন।

**সোর্স:** [ID Stage 2 — "Tool calling": the result goes back] + [120D Day 8 — "result message format"]

---

### ১.৫ Unknown Tool Handling

**কী শিখবেন:** মডেল মাঝে মাঝে **না-থাকা** tool ডাকতে পারে (hallucinated function name) বা ভুল নামে ডাকতে পারে (typo)। আপনার কোড:
```python
entry = REGISTRY.get(tc.function.name)
if not entry:
    messages.append({"role": "tool", "tool_call_id": tc.id,
                     "content": json.dumps({
                         "error": f"Unknown tool '{tc.function.name}'. "
                                  f"Available: {list(REGISTRY)}"})})
    continue   # loop চলবে — মডেল এই error দেখে সঠিক tool বেছে নেবে
```
**মূল কথা:** crash করবেন না; মডেলকে **error message ফেরত** দিন যাতে সে নিজে ঠিক করতে পারে ("available tools: get_time, calculate") — এটাই agent-দের "self-correct" ক্ষমতা। আর `REGISTRY`-তে `KeyError` না letting through — সবসময় check।

**কেন:** সপ্তাহ ১৭-এর eval-এ "tool choice" যাচাই — ভুল tool বেছে নেওয়া একটা failure case; এই error message-ই মডেলকে সেখানে help করে। সপ্তাহ ১৮-এর security — untrusted tool name/e.g., injection দিয়ে unauthorized tool ডাকার চেষ্টা; registry lookup (allowlist) দিয়ে প্রতিরোধ। সপ্তাহ ১৪-এ MCP server-এ unknown tool-এ একই error প্যাটার্ন।

**যাচাই:** ইচ্ছাকৃতভাবে একটা `fake_tool` نامে tool call তৈরি করুন (mock response দিয়ে) — আপনার loop crash না করে মডেলকে error ফেরত দেয় কি না; মডেল পরের step-এ সঠিক tool ডাকে কি না দেখুন।

**সোর্স:** [120D Day 8 — "Tool Schema ও Registry"] + [IND — robust dispatch]

---

## গুচ্ছ ২ — Tool Registry ও Argument Validation

### ২.১ Tool Registry Pattern

**কী শিখবেন:** Registry = একটা dict যেখানে প্রতিটা tool-এর **নাম → schema + function** ম্যাপ। Decorator দিয়ে সুন্দর:
```python
REGISTRY: dict[str, dict] = {}

def register_tool(name: str, description: str, parameters: dict):
    def decorator(fn):
        REGISTRY[name] = {
            "fn": fn,
            "schema": {"type": "function", "function": {
                "name": name, "description": description,
                "parameters": parameters,
            }},
        }
        return fn
    return decorator

@register_tool(
    name="get_time",
    description="Return current time in the given IANA timezone.",
    parameters={"type": "object",
                "properties": {"timezone": {"type": "string"}},
                "required": ["timezone"]},
)
def get_time(timezone: str) -> dict:
    ...
```
তারপর `tools = [entry["schema"] for entry in REGISTRY.values()]` — এক জায়গা থেকে schema-এর লিস্ট। নতুন tool যোগ করা = একটা decorator — লুপ/মডেল-কলে হাত দিতে হয় না।

**সতর্কতা:** Registry একটা **mutable global** — সপ্তাহ ২-এর শিক্ষা মনে করুন (class-level mutable attr bug)। ছোট স্ক্রিপ্টে global ঠিক আছে, কিন্তু বড় প্রজেক্টে registry-কে class/instance-এ রাখুন বা explicit pass করুন (injection-friendly)। সপ্তাহ ১৪-এ MCP server-এ একই registry ধারণা, তবে server scope-এ।

**কেন:** সপ্তাহ ৬-এর ReAct loop (গুচ্ছ ৪) এই registry-ই ব্যবহার করবে; সপ্তাহ ৭-এ FastAPI endpoint-এ registry inject; সপ্তাহ ১৪-এ MCP server-এ tool registration; সপ্তাহ ১৬-এ enterprise platform-এ shared tool gateway। এই প্যাটার্নটা না থাকলে "নতুন tool যোগ করলেই সব জায়গায় বদলাতে হবে" — maintenance দুঃস্বপ্ন।

**যাচাই:** ৩টা tool register করুন (`get_time`, `calculate`, `read_file` বা `extract_invoice`)। `tools = [...]` লিস্ট স্বয়ংক্রিয়ভাবে তৈরি হয় কি না দেখুন। একটা decorator-ভুলে (description বাদ দিয়ে) দেখুন মডেল সেই tool কম ডাকে কি না।

**সোর্স:** [120D Day 8 — "Tool Schema ও Registry"] + [ID Stage 4 — "Tool design"]

---

### ২.২ Argument Validation

**কী শিখবেন:** মডেলের দেওয়া `arguments` কখনো ভুল হতে পারে — ভুল টাইপ (`"5"` বনাম `5`), missing required field, বাড়তি field, সীমার বাইরে (`quantity: -1`)। **Pydantic দিয়ে validate করুন** — সপ্তাহ ৪-এর মডেল এখানে **input**-এর জন্য:
```python
from pydantic import BaseModel, Field, ValidationError

class CalculateArgs(BaseModel):
    expression: str = Field(min_length=1, max_length=200)

class GetTimeArgs(BaseModel):
    timezone: str = Field(min_length=1)

ARG_MODELS = {"calculate": CalculateArgs, "get_time": GetTimeArgs}

# loop-এ:
try:
    args_model = ARG_MODELS[name].model_validate_json(tc.function.arguments)
    result = REGISTRY[name]["fn"](**args_model.model_dump())
except ValidationError as e:
    result = {"error": f"Invalid arguments: {e.errors()}"}   # মডেলকে ফেরত
```
**মূল কথা:** ভুল argument-এ crash নয় — **validation error মডেলকে ফেরত**, যাতে সে ঠিক argument দিয়ে আবার চেষ্টা করে। `arguments` string (JSON) — `json.loads` নয়, সরাসরি `model_validate_json`।

**কেন:** সপ্তাহ ৫-এর retry/repair প্যাটার্নের ভাই — সেখানে output JSON ভাঙলে মডেলকে ফেরত; এখানে **tool argument** ভুল হলে মডেলকে ফেরত। সপ্তাহ ১৭-এর eval-এ "tool arguments" যাচাই (ID Stage 9-এ "Tool choice and arguments")। সপ্তাহ ১৮-এ security — malicious argument (path traversal, huge values) validation-এ ধরা।

**যাচাই:** mock tool call-এ ভুল argument দিন (`{"timezone": 123}`, `{}` missing required, `{"timezone": "Asia/Dhaka", "extra": "x"}`)। দেখুন — ValidationError মডেলকে ফেরত যায়; মডেল পরের step-এ সঠিক argument দেয় কি না।

**সোর্স:** [120D Day 8 — "argument validation"] + [ID Stage 2 — "Validating with Pydantic" (পুনঃপ্রয়োগ)] + [ID Stage 9 — "Tool choice and arguments" (precursor)]

---

### ২.৩ Tool Name & Description Design (schema-র বাইরের কাজ)

**কী শিখবেন:** Schema формально ঠিক থাকলেও মডেল ভুল tool বাছতে পারে — কারণ **description/name** খারাপ। নিয়ম:
- **Name:** ছোট, verb-প্রধান, স্পষ্ট (`get_time`, `calculate`, `search_notes` — `tool1`, `helper` নয়)।
- **Description:** এক বাক্যে — **কী করে + কখন ব্যবহার করবে**। "Calculate the arithmetic result of an expression" (ভালো) নয় "A calculator" (অস্পষ্ট)।
- **Parameter description:** প্রতিটার জন্য — কী মানে + উদাহরণ (`"IANA timezone, e.g. 'Asia/Dhaka'"`)।
- **সীমা লিখুন:** "expression: basic arithmetic only (+,-,*,/)" — নইলে মডেল Python expression পাঠাতে পারে (বিপদ — গুচ্ছ ৩.৪)।

**কেন:** InterviewDuniya-র Stage 4 exit checklist-এ সরাসরি: *"Rewrote one badly described tool and showed fewer errors"*। সপ্তাহ ১১-এর context engineering-এ "কোন tool-এর description কতটা context নেয়"; সপ্তাহ ১৪-এ MCP server-এ tool description-ই client-এর মডেলের দিশা। আজ থেকে description-কে **API documentation**-এর মতো লিখুন।

**যাচাই:** একটা tool-এর description ইচ্ছাকৃতভাবে অস্পষ্ট করুন — ১০টা প্রশ্নে চালিয়ে দেখুন ভুল tool-নির্বাচনের হার কত বাড়ে। তারপর ভালো description দিয়ে হার কমল কি না — `metrics.md`-এ লিখুন (ID Stage 4 exit checklist)।

**সোর্স:** [ID Stage 4 — "Tool design": Clear names and descriptions] + [120D Day 8]

---

## গুচ্ছ ৩ — Tool Design Principles

### ৩.১ Small, Focused Tools with Validated Inputs

**কী শিখবেন:** একটা tool = একটা কাজ। `do_everything(action: str, ...)` নয় — `get_time(timezone)`, `calculate(expression)`, `read_file(path)` আলাদা। কারণ: (ক) মডেল সহজে সঠিকটা বাছে, (খ) argument schema ছোট ও স্পষ্ট, (গ) failure isolate করা সহজ, (ঘ) permission আলাদা করা যায় (read vs write — ৩.৪)। **Validated inputs:** প্রতিটা tool-এর argument Pydantic দিয়ে validate (গুচ্ছ ২.২)।

**কেন:** সপ্তাহ ১৪-এ MCP server-এ "small, focused tools" — protocol-এর মূল নীতি; সপ্তাহ ১৫-এ multi-agent-এ "subtasks need different tools or permissions" — tool تقسibolna হয় agent বিভাজনের ভিত্তি। সপ্তাহ ১৮-এ least privilege — ছোট tool মানে ছোট blast radius।

**যাচাই:** একটা "মেগা tool" ডিজাইন করুন (`handle_request(action: str, payload: dict)`) আর তার ভাঙা রূপ (৩টা আলাদা tool) — মডেল কোনটায় কম ভুল করে দেখুন। argument schema কোনটা বেশি কার্যকরী — ব্যাখ্যা করুন।

**সোর্স:** [ID Stage 4 — "Tool design": Small, focused tools with validated inputs] + [120D Day 8]

---

### ৩.২ Helpful Error Messages the Model Can Act On

**কী শিখবেন:** Tool fail করলে মডেলকে **actionable** error দিন — শুধু "error" নয়:
- **খারাপ:** `{"error": "failed"}` — মডেল কী করবে জানে না, একই call repeat করে।
- **ভালো:** `{"error": "File not found: 'notes.txt'. Available files: ['notes.md', 'todo.txt']"}` — মডেল পরের step-এ সঠিক path বাছে।
- **আরও ভালো:** `{"error": "timezone 'Dhaka' invalid. Use IANA format, e.g. 'Asia/Dhaka'."}` — মডেল ফরম্যাট ঠিক করে।

```python
try:
    result = fn(**args)
except FileNotFoundError as e:
    result = {"error": f"File not found: {args.get('path')}. "
                       f"Available: {list_files()}"}
except ValueError as e:
    result = {"error": f"Invalid input: {e}. Expected format: ..."}
```
**নিয়ম:** error message-এ (ক) কী ভুল, (খ) কী করা যেতে পারে/কী প্রত্যাশিত — দুটোই। Internal stack trace মডেলকে দেবেন না (token নষ্ট, বিভ্রান্ত; log-এ রাখুন)।

**কেন:** সপ্তাহ ১৭-এর eval-এ "retry after error" — ভালো error message মানে মডেল নিজেই repair করে, bad case কমে। সপ্তাহ ১৮-এ "prompt injection through error messages" — untrusted error text-এ instruction থাকতে পারে, সাবধান। সপ্তাহ ১৫-এ durable execution — retry-যোগ্য vs non-retry-যোগ্য error আলাদা করা (custom exception, সপ্তাহ ২-এর শিক্ষা)।

**যাচাই:** `read_file` tool-এ ভুল path দিন — error message-এ কি available files আছে? মডেল পরের step-এ সঠিক path বাছে কি না দেখুন। খারাপ error ("failed") দিয়ে তুলনা করুন — মডেল loop-এ আটকে থাকে কি না।

**সোর্স:** [ID Stage 4 — "Tool design": Helpful error messages the model can act on] + [120D Day 8]

---

### ৩.৩ Read vs Write Separation, Safe Retry

**কী শিখবেন:** Tool-কে দুই ভাগে ভাগ করুন:
- **Read tools:** ডেটা পড়ে, কিছু বদলায় না — `get_time`, `read_file`, `search_notes`। **নিরাপদে retry করা যায়** — একই call দুইবার করলেও ক্ষতি নেই (idempotent)।
- **Write tools:** কিছু বদলায় — `write_file`, `send_email`, `delete_note`। **retry বিপজ্জনক** — "email পাঠাও" দুইবার চালালে দুই email যায়।

**নিয়ম:**
- Write tool-এর নাম/description-এ স্পষ্ট করুন এটা write (মডেল সাবধান থাকবে)।
- Write tool **idempotent** বানানোর চেষ্টা করুন — `write_file(path, content)` (একই content দুইবার লেখা = একই ফল) ভালো; `append_to_file` নয়।
- Write tool-এ **human approval** (সপ্তাহ ১৫-এর HITL)-এর প্রস্তুতি — loop-এ write call এলে "confirm?" জিজ্ঞেস করার hook রাখুন।
- Retry logic: read tool → স্বয়ংক্রিয় retry ঠিক; write tool → retry করার আগে state যাচাই ("আগেই কি লেখা হয়ে গেছে?")।

```python
READ_TOOLS = {"get_time", "calculate", "read_file", "extract_invoice"}
WRITE_TOOLS = {"write_file", "delete_file"}

if tc.function.name in WRITE_TOOLS:
    if not confirm_with_user(tc):                    # সপ্তাহ ১৫-এ পূর্ণ HITL
        result = {"error": "User declined this write action."}
    else:
        result = execute(tc)
else:
    result = execute(tc)                              # read — নিরাপদ
```

**কেন:** InterviewDuniya Stage 4 exit checklist-এ *"Separate read tools from write tools; make writes safe to retry"*। সপ্তাহ ১৫-এর HITL ডিজাইন (approval points, escalation); সপ্তাহ ১৮-এর "least-privilege tools; approval for irreversible actions"; সপ্তাহ ১৫-এর durable execution (idempotent steps)। সপ্তাহ ৬-এ এই separation না করলে সপ্তাহ ১৫-এ "কোথায় approval বসাব" প্রশ্নের উত্তর থাকবে না।

**যাচাই:** আপনার ৩টা tool-কে read/write-এ ভাগ করুন। একটা write tool-এ approval hook বসান — mock user "না" বললে loop কী করে? read tool retry-যোগ্য আর write non-retry-যোগ্য — কোডে এটা কীভাবে আলাদা হলো, ব্যাখ্যা করুন।

**সোর্স:** [ID Stage 4 — "Tool design": Separate read tools from write tools; make writes safe to retry] + [ID Stage 15 — HITL (precursor)] + [ID Stage 18/12 — approval for irreversible (precursor)]

---

## গুচ্ছ ৪ — ReAct Loop (Agent-এর মূল ইঞ্জিন)

### ৪.১ ReAct: reason → act → observe (repeat)

**কী শিখবেন:** ReAct = **Reasoning + Acting** — মডেল চিন্তা করে (reason), tool ডাকে (act), ফল দেখে (observe), আবার চিন্তা করে — যতক্ষণ না উত্তর দেয় বা থামার শর্ত পূরণ হয়। এটাই "agent loop":
```python
def run_agent(task: str, max_steps: int = 8, max_cost: float = 0.10):
    messages = [
        {"role": "system", "content": AGENT_SYSTEM_PROMPT},
        {"role": "user", "content": task},
    ]
    total_cost = 0.0
    trace = []                                        # structured log (গুচ্ছ ৫.৩)
    for step in range(max_steps):
        resp = client.chat.completions.create(
            model=MODEL, messages=messages,
            tools=[e["schema"] for e in REGISTRY.values()],
            tool_choice="auto", temperature=0,
        )
        total_cost += compute_cost(resp)              # W3-এর cost হিসাব
        if total_cost > max_cost:
            raise RuntimeError(f"cost {total_cost:.4f} > {max_cost}")
        msg = resp.choices[0].message
        trace.append({"step": step, "type": "llm", "tool_calls": msg.tool_calls})

        if not msg.tool_calls:                        # stop condition: উত্তর দিয়ে দিয়েছে
            return msg.content, trace

        messages.append(msg)                          # assistant message (tool_calls সহ)
        for tc in msg.tool_calls:
            result = dispatch(tc)                     # name lookup + validate + run + error handle
            messages.append({"role": "tool", "tool_call_id": tc.id,
                             "content": json.dumps(result, ensure_ascii=False)})
            trace.append({"step": step, "type": "tool",
                          "name": tc.function.name, "result": result})
    raise RuntimeError(f"max_steps ({max_steps}) exceeded")
```
**মনে রাখুন:** loop-এর "চিন্তা" মডেলের ভেতরে ঘটে (hidden reasoning) — আপনি শুধু তার action (tool call) আর observation (tool result) দেখেন। `temperature=0` determinism-এ সাহায্য করে; তবে reasoning-মডেল হলে ভিন্ন হিসাব।

**কেন:** সপ্তাহ ৭-এ FastAPI-তে এই loop streaming-সহ; সপ্তাহ ১২-এ LangGraph-এ এই loop graph/node/edge-এ রূপান্তর; সপ্তাহ ১৪-এ MCP server থেকে tool আসবে; সপ্তাহ ১৫-এ multi-agent-এ একাধিক এমন loop। InterviewDuniya Stage 4 "The agent loop" — "Think, act (call a tool), observe, repeat" + "Stop conditions, maximum steps, cost limits"।

**যাচাই:** "এখন ঢাকার সময় বলো, তারপর ২+৩ কত — দুটো একসাথে বলো" — agent দুটো tool ডাকল, ফল দেখে উত্তর দিল, loop থামল। `trace` প্রিন্ট করে দেখুন প্রতিটা step। মডেল যেন ভুল tool না ডাকে — description ঠিক আছে কি না যাচাই।

**সোর্স:** [ID Stage 4 — "The agent loop"] + [120D Day 9 — "ReAct Loop"]

---

### ৪.২ Stop Conditions, Max Steps, Cost Limits

**কী শিখবেন:** loop থামানোর শর্ত — তিন স্তরে:
1. **Natural stop:** মডেল `tool_calls` ছাড়া টেক্সট দিল — কাজ শেষ। এটা loop-এর স্বাভাবিক exit।
2. **Hard stop — `max_steps`:** মডেল যদি বারবার একই tool ডাকে / ঘুরপাক খায় — এটা **runaway loop**; ৮–১৫ step-এ থামান। `max_steps` exceed = error + trace log (কী হয়েছিল)।
3. **Cost limit — `max_cost`:** প্রতিটা step-এর token × দাম যোগ করুন; সীমা ছাড়ালে থামান। "denial of wallet" (সপ্তাহ ১৮) আর "runaway loop cost blowup" (সপ্তাহ ১৫) — দুটোরই প্রথম প্রতিরোধ এটা।

**বাড়তি সুরক্ষা:**
- **Same-tool-same-args detection:** মডেল একই `(name, args)` দুইবারের বেশি ডাকলে — warn/stop (সাধারণত stuck)।
- **Wall-clock timeout:** পুরো loop-এ একটা সময়সীমা (যেমন ৬০s)।
- **Step-level timeout:** একটা tool execution-এ সময়সীমা (গুচ্ছ ৫.১)।
- **সব exit-এ trace:** natural/step-limit/cost-limit — কোন কারণে থামল, কত cost, কত step — log-এ।

```python
seen = set()
...
key = (tc.function.name, tc.function.arguments)
if key in seen:
    repeat_count += 1
    if repeat_count > 2:
        raise RuntimeError(f"Stuck: same tool call repeated: {key}")
seen.add(key)
```

**কেন:** InterviewDuniya Stage 4 exit checklist-এ *"Agent loop with 3 tools, maximum steps and a cost cap, no framework"*। সপ্তাহ ১৫-এর "Loop guard that stops a runaway agent" — সরাসরি এই প্যাটার্ন; সপ্তাহ ১৭-এর alert "runaway loops"; সপ্তাহ ১৯-এর reliability (SLO, circuit breaker)। সপ্তাহ ৬-এ এই শর্ত না বসালে সপ্তাহ ১৫-এ "agent infinite loop-এ বিল ১০x" ঘটবে — আর সেটা production-এ অপরাধ।

**যাচাই:** ইচ্ছাকৃতভাবে একটা "impossible" task দিন (যে tool দিয়ে সমাধান হয় না) — দেখুন `max_steps`-এ থামল কি না, trace-এ কী ঘটল লেখা আছে কি না। mock LLM দিয়ে একই call বারবার করান — repeat detection কাজ করে কি না দেখুন। `max_cost` ছোট করে (যেমন 0.001) দেখুন cost-limit trigger হয় কি না।

**সোর্স:** [ID Stage 4 — "The agent loop": Stop conditions, maximum steps, cost limits] + [120D Day 9] + [ID Stage 15 — loop guard (precursor)]

---

### ৪.৩ ReAct vs Plan-and-Execute (এক নজরে)

**কী শিখবেন:** ReAct-এর বিকল্প প্যাটার্ন:
- **ReAct:** step-by-step — প্রতিটা act-এর পর observe করে পরের act ঠিক করে। লচিল, simple; কিন্তু long-horizon কাজে দিশা হারাতে পারে, বেশি step নিতে পারে।
- **Plan-and-Execute:** প্রথমে মডেল একটা **plan** বানায় (৩–৫ ধাপ), তারপর plan ধরে ধরে step চালায়; মাঝে দরকার হলে plan রিভাইজ। বড় কাজে efficient, কিন্তু "plan quality" একটা বড় দুর্বলতা।
- **Hybrid:** plan প্রথমে, প্রতিটা step-এ ReAct-এর মতো observe-ভিত্তিক সমন্বয় — প্রায়ই ব্যবহৃত।

**এখানে শুধু ধারণা** — বাস্তবায়ন সপ্তাহ ১২-এ LangGraph-এ (planning node + execute nodes)। সপ্তাহ ১২-এর আগে দুটোর পার্থক্য জানা থাকলে graph ডিজাইন সহজ।

**কেন:** InterviewDuniya Stage 4 "Reasoning patterns" — ReAct, Plan-and-Execute, Reflection। সপ্তাহ ১২-এর LangGraph-এ conditional routing; সপ্তাহ ১৫-এর multi-agent-এ supervisor (plan-and-execute)-র মতো। Interview-এ "ReAct আর Plan-and-Execute-এর পার্থক্য" কমন প্রশ্ন।

**যাচাই:** একটা ৩-ধাপের কাজ ("সময় বলো, তারপর ২+৩ কত, তারপর দুটোর ফল একসাথে বলো") — ReAct-এ করান, তারপর "প্রথমে plan লেখো তারপর execute করো" instruct করুন। দুটোর step সংখ্যা ও success তুলনা করুন।

**সোর্স:** [ID Stage 4 — "Reasoning patterns"] + [120D Day 9]

---

### ৪.৪ Reflection (Self-Critique) — এক নজরে

**কী শিখবেন:** **Reflection** = মডেল নিজের ফল দেখে সমালোচনা করে (critique) তারপর ঠিক করে:
- **Simple:** final answer দেওয়ার আগে মডেলকে "তোমার উত্তর যাচাই করো — সঠিক/সম্পূর্ণ কি না" — এক callback।
- **Loop:** মডেল answer → critique → revise → আবার critique → ... (max ২–৩ বার)। সপ্তাহ ১৫-এ "self-correction & guardrails"।
**সতর্কতা:** reflection নিজেও token খরচ — সহজ কাজে নয়; deterministic verification (code checks) থাকলে সেটা ভালো (সপ্তাহ ১৭-এর evals)।

**কেন:** সপ্তাহ ১৫-এর "self-correction" (output validation, retry with feedback, reflection loop); সপ্তাহ ১৭-এর eval-এ "pass@k vs pass^k"; সপ্তাহ ১৯-এর "reasoning models" — extended thinking-এ ভেতরে reflection-এর মতো কাজ করে। সপ্তাহ ৬-এ ধারণা পরিষ্কার হলে সপ্তাহ ১৫-এ বাস্তবায়ন সহজ।

**যাচাই:** একটা নির্ভুলতা-নির্ভর কাজে ("৫টা সংখ্যার যোগফল") reflection সহ/ছাড়া তুলনা করুন — নির্ভুলতা বাড়ল কি, token কত বাড়ল? লাভ খরচের যোগ্য কি না — নিজের ডেটায় দেখুন।

**সোর্স:** [ID Stage 4 — "Reasoning patterns": Reflection and self-critique] + [ID Stage 15 — self-correction (precursor)]

---

## গুচ্ছ ৫ — Reliability in the Loop

> **নোট:** API-level retry/backoff সপ্তাহ ৩-এ শিখেছেন। এখানে **loop-level** reliability — tool execution, per-step timeout, structured log — যেটা সপ্তাহ ৩-এর বাইরে।

### ৫.১ Timeout (Per-Step)

**কী শিখবেন:** একটা slow tool পুরো loop আটকে রাখতে পারে ("file read" hanging NFS, "calculate" infinite loop, API slow)। প্রতিটা tool execution-এ **timeout**:
- Python: `signal.alarm` (Unix), বা `concurrent.futures` + `result(timeout=...)`, বা `asyncio.wait_for` (async হলে — সপ্তাহ ৭)।
- simplest: `with ThreadPoolExecutor() as ex: fut = ex.submit(fn, **args); result = fut.result(timeout=5)`।
```python
from concurrent.futures import ThreadPoolExecutor, TimeoutError as FutureTimeout

def execute_tool(fn, args, timeout=5):
    with ThreadPoolExecutor(max_workers=1) as ex:
        fut = ex.submit(fn, **args)
        try:
            return fut.result(timeout=timeout)
        except FutureTimeout:
            return {"error": f"Tool timed out after {timeout}s"}
```
**মনে রাখুন:** timeout = **সীমা**; функция থেমে যাবে না — সেটা "abandon" (ThreadPoolExecutor `shutdown(wait=False)`)। আসল ধীর কাজের জন্য সপ্তাহ ৭-এর async/background worker।

**কেন:** InterviewDuniya Stage 4 — "Timeout" (implicit in agent loop); Stage 1-এর async "Timeouts and cancellation"; Stage 15-এর durable execution; Stage 16-এর inference performance। সপ্তাহ ৭-এ FastAPI-তে async timeout; সপ্তাহ ১২-এ LangGraph node timeout। সপ্তাহ ৬-এ per-step timeout না দিলে সপ্তাহ ১৫-এ "agent stuck" event-এ runbook নেই।

**যাচাই:** mock slow tool (sleep 10s) বানিয়ে 2s timeout বসান — loop কি 2s-এ error পেয়ে পরের step-এ যায়? timeout-এ error message-এ কী আছে (মডেল কিছু করতে পারে)?

**সোর্স:** [ID Stage 4 — "The agent loop" (timeout implicit)] + [ID Stage 1 — "Async: Timeouts and cancellation" (precursor)] + [120D Day 6.5]

---

### ৫.২ Exponential Backoff (Loop-এ প্রিঃপ্রয়োগ)

**কী শিখবেন:** সপ্তাহ ৩-এ API call-এর retry/backoff শিখেছেন। এখানে সেটা **loop-এর ভেতরে** প্রয়োগ:
- **LLM call retry** (সপ্তাহ ৩-এর wrapper): 429/5xx → backoff; 400/401 → না।
- **Tool execution retry:** read tool → retry (backoff); write tool → state যাচাইর পর (গুচ্ছ ৩.৩)।
- **Fallback:** provider/মডেল down → বিকল্প মডেলে (সপ্তাহ ৪-এর gateway); tool down → fallback tool বা "এই কাজ এখন করা যাচ্ছে না" response।
- **Step retry নয় — whole-step পুনরাবৃত্তি সাবধান:** loop-এ একটা step-এর mid-এ crash করলে পুরো loop আবার? না — checkpoint থেকে (সপ্তাহ ১২-এর LangGraph checkpointer; সপ্তাহ ১৫-এর durable execution)। সপ্তাহ ৬-এ শুধু awareness।

**কেন:** সপ্তাহ ১৫-এর durable execution (Temporal/LangGraph persistence, retries, idempotent steps); সপ্তাহ ১৭-এর reliability (fallbacks, circuit breakers, graceful degradation); সপ্তাহ ১৯-এর SLO। সপ্তাহ ৬-এ loop-এ retry-এর "কোথায় বসাতে হবে" না জানলে সপ্তাহ ৭-এ FastAPI background worker-এ আটকে যাবেন।

**যাচাই:** mock LLM-এ প্রথম call-এ 500, দ্বিতীয় call-এ 200 — backoff-এর পর success হয় কি না। read tool fail → retry হয়, write tool fail → retry না হয়ে error ফেরত (approval) — দুটো আলাদা হয় কি না দেখুন।

**সোর্স:** [120D Day 6.5 — timeout/backoff/logging] + [ID Stage 14 — "Reliability" (precursor)] + [ID Stage 15 — durable execution (precursor)]

---

### ৫.৩ Structured Logging (Loop-এর প্রতিটা Step)

**কী শিখবেন:** `print` নয় — **structured log** (JSON lines) যাতে প্রতিটা step parsable:
```python
import json, logging, time

logger = logging.getLogger("agent")
handler = logging.FileHandler("agent_trace.jsonl")
logger.addHandler(handler)
logger.setLevel(logging.INFO)

def log_event(event: dict):
    event["ts"] = time.time()
    logger.info(json.dumps(event, ensure_ascii=False))

# loop-এ:
log_event({"event": "llm_call", "step": step, "in_tok": ..., "out_tok": ...,
           "cost": ..., "latency_ms": ...})
log_event({"event": "tool_call", "step": step, "name": tc.function.name,
           "args": args, "latency_ms": ..., "result_summary": str(result)[:200]})
log_event({"event": "stop", "reason": "natural"|"max_steps"|"cost_limit",
           "total_steps": step, "total_cost": total_cost})
```
**কেন structured (plain text নয়):** প্রতিটা step ফিল্টার/aggregate করা যায় (`jq`, pandas) — "কোন tool সবচেয়ে বেশি fail করে", "গড় latency কত", "কোন step-এ cost বাড়ল"। সপ্তাহ ৭-এর observability, সপ্তাহ ১৭-এর traces/spans (OpenTelemetry), সপ্তাহ ১১-এর dashboards — সব structured log-এর ওপর দাঁড়ানো। **সতর্কতা:** log-এ secrets/PII যেন না পড়ে (সপ্তাহ ১-এর `.env` শিক্ষা); tool result-এ sensitive ডেটা থাকলে truncate/mask।

**কেন:** InterviewDuniya Stage 10-এর "Tracing: Traces and spans" — সপ্তাহ ৬-এর JSONL log-ই trace-এর সরল precursor; Stage 9-এর eval-এ "trajectory" — এই log থেকেই trajectory পড়া হয়। সপ্তাহ ১১-এর "Incident response: runaway agent loop" — এই log ছাড়া কী ঘটল বোঝা যায় না।

**যাচাই:** ৩টা task চালিয়ে `agent_trace.jsonl` দেখুন — প্রতিটা step-এর event আছে; `jq` দিয়ে filter করুন (`jq 'select(.event=="tool_call")'`); cost/latency aggregate করুন। secret/PII log-এ নেই — যাচাই করুন।

**সোর্স:** [120D Day 6.5 — structured logging] + [ID Stage 10 — "Tracing" (precursor)] + [ID Stage 9 — "trajectory" (precursor)]

---

## সপ্তাহ ৬-এর প্র্যাকটিস প্রজেক্ট (Project 1-এর কোর)

**যা বানাবেন:** **Multi-Tool CLI Assistant** — ৩টা tool (`get_time`, `calculate`, `extract_invoice` — সপ্তাহ ৫-এর extractor), নিজে লেখা registry + validation + ReAct loop + stop/cost control + structured log। একই task-এর একটা **fixed workflow** সংস্করণের সাথে তুলনা।

**কাঠামো:**
```
agent-learning-journey/week06-tool-agent/
├── main.py                   # CLI: python main.py "ঢাকার সময় বলো আর ২+৩ কত"
├── agent/
│   ├── registry.py           # register_tool decorator + REGISTRY
│   ├── tools.py              # @register_tool: get_time, calculate, extract_invoice
│   ├── arg_models.py         # Pydantic: GetTimeArgs, CalculateArgs, ExtractInvoiceArgs
│   ├── loop.py               # run_agent(): ReAct loop + max_steps + max_cost + repeat guard
│   ├── dispatch.py           # name lookup + validate + execute (with timeout) + error handle
│   ├── reliability.py        # execute_tool_with_timeout, retry wrapper (W3 থেকে)
│   └── logging_utils.py      # structured JSONL log
├── workflows/
│   └── fixed_workflow.py     # একই task — prompt chaining, tool ছাড়া/নিয়ম-ভিত্তিক (তুলনার জন্য)
├── prompts/
│   └── agent_system_v1.txt   # system prompt: role, কখন tool, কখন উত্তর
├── experiments/
│   ├── bad_tool_description.py   # description বদলে ভুল tool-নির্বাচন দেখানো
│   ├── runaway_loop.py           # mock LLM একই call বারবার → max_steps/repeat guard
│   └── compare_workflow.py       # agent vs fixed workflow — success/cost/latency
├── tests/
│   ├── test_registry.py      # registration, schema generation
│   ├── test_validation.py    # ভুল argument → error
│   ├── test_loop.py          # mock LLM — natural stop, max_steps, cost_limit, unknown tool, repeat
│   └── test_dispatch.py      # timeout, unknown tool, validation error
├── agent_trace.jsonl         # structured log (রান থেকে)
├── metrics.md                # cost/latency/steps per run
├── bugs.md
├── demo.md
├── README.md
├── requirements.txt
├── .env.example
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **সব সপ্তাহ একসাথে:** W2 (class, custom exception, SQLite থেকে `extract_invoice`), W3 (LLM API, retry, cost log), W4 (Pydantic validation, retry/repair, prompt), W5 (expense tracker → tool) — সব একজায়গায়।
2. **১২০ দিনের Project 1-এর কোর:** 120D-র "Multi-Tool CLI Assistant (time, calculator, file read—৩টি tool)" — এই সপ্তাহের প্রজেক্টই সেটা (এখানে `file read`-এর জায়গায় `extract_invoice`, আপনার কন্টেক্সটে বেশি মূল্যবান)। সপ্তাহ ৭-এ FastAPI-তে expose করবেন।
3. **InterviewDuniya Stage 4 exit checklist-এর দুইটা সরাসরি টিক:**
   - *"Agent loop with 3 tools, maximum steps and a cost cap, no framework"* ✓
   - *"Same task built as a fixed workflow, compared on success, cost and latency"* ✓ (`workflows/fixed_workflow.py` + `experiments/compare_workflow.py`)
   - *"Rewrote one badly described tool and showed fewer errors"* ✓ (`experiments/bad_tool_description.py`)
4. **Demo সহজ:** "ঢাকার সময় বলো আর ২+৩ কত" → trace-এ ২টা tool call → উত্তর। ৩ মিনিটের ডেমোতে সব।

**বোনাস (ঐচ্ছিক):**
- `write_file` tool যোগ (write vs read separation — approval hook সহ)
- `trace_report.py` — `agent_trace.jsonl` পড়ে step/cost/latency aggregate
- `fixed_workflow.py`-তে prompt chaining (deterministic) দিয়ে একই task — তুলনা

---

## ৫টা রিচুয়াল — সপ্তাহ ৬-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `agent-learning-journey/week06-tool-agent/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 6: Multi-tool agent (registry, validation, ReAct loop, stop/cost guards, structured log) + fixed-workflow comparison"।
- `week01`–`week05` অক্ষত।
- README-এ **loop diagram** (Mermaid): `LLM → tool_calls? → (yes) dispatch → tool message → LLM → ... → (no) answer`।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান:**
1. **`assistant` message history-তে না দেওয়া:** loop-এ `messages.append(msg)` লাইন সরিয়ে দিন — দেখুন API error ("tool message without preceding tool_calls") বা মডেল confused। `bugs.md`-এ ধরুন।
2. **`max_steps`/`max_cost` সরিয়ে দেওয়া:** mock LLM দিয়ে একই call বারবার করান — দেখুন infinite loop; আরেকবার repeat guard সহ চালান — দেখুন ৩য় repeat-এ থামে।

`bugs.md`:
```
## Bug 7 — [তারিখ]
কী ভেঙেছিল: loop-এ assistant message (tool_calls সহ) history-তে যোগ হচ্ছিল না
কীভাবে ধরলাম: API error "messages with role 'tool' must be a response to a preceding message with 'tool_calls'"
কীভাবে ঠিক করলাম: msg = resp.choices[0].message; messages.append(msg) — tool message-এর আগে
শিক্ষা: tool-calling-এ assistant message অপরিহার্য — শুধু ফল (tool message) যথেষ্ট নয়

## Bug 8 — [তারিখ]
কী ভেঙেছিল: repeat detection/max_steps guard বাদ — runaway loop
কীভাবে ধরলাম: mock LLM একই call ৫ বার; step count ৮-এ hit; cost 0.15 (limit 0.10)
কীভাবে ঠিক করলাম: max_steps=8, max_cost=0.10, (name,args) repeat-count>2 → raise
শিক্ষা: agent loop-এ guard ছাড়া "denial of wallet" / stuck — production-এ অপরাধ
```

**বাইসাপ্তাহিক:** একটা open-source agent রিপোতে (openai-agents-python, litellm, pydantic-ai, langgraph) tool registry/loop সংক্রান্ত issue/PR পড়ুন — কীভাবে error/guard handle করে। এক প্যারা লিখে রাখুন।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (এখন আংশিক)
**সপ্তাহ ৮ থেকে official** — কিন্তু cost logging W3 থেকে চলছে। এই সপ্তাহে:
- একই task ১০ বার চালান → `agent_trace.jsonl` থেকে aggregate: গড় step, গড় cost, گড় latency, max cost, کতবার max_steps hit।
- ১০০ বারের জন্য: ভিন্ন ১০টা task × ১০ বার → মোট cost, retry-হার, tool failure rate। baseline লিখুন।
- fixed workflow-এর সাথে তুলনা: success/cost/latency — `metrics.md`-এ টেবিল।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**পঞ্চম cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "correctness, tool schema clarity, argument validation, stop/cost guards, read/write separation, error message quality, secret/PII in logs — এই ৭-এ আমার `agent/` কোড review করো; প্রতিটা comment-এ line number; শুধু praise নয়" — তারপর প্রতিটা comment যাচাই করুন।
- (খ) Reddit/GitHub-এ একটা PR/issue-এ comment (tool calling/agent loop নিয়ে)।
- (গ) partner-এর সাথে swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note
`demo.md` (৩–৫ লাইন):
```
# Week 6 — Multi-Tool Agent (Project 1 core)
কী করে: ৩টা tool (get_time, calculate, extract_invoice); ReAct loop (reason→act→observe), max_steps/cost/repeat guard; structured JSONL trace
কীভাবে চালাবে: python main.py "ঢাকার সময় বলো আর ২+৩ কত" ; trace: agent_trace.jsonl
কী ভাঙা: parallel tool call এক response-এ কাজ করে; nested task (agent ভেতরে agent) নেই; write tool এখনো শুধু hook (approval UI সপ্তাহ ১৫)
পরের ধাপ: Week 7-এ FastAPI + SSE streaming (loop-কে HTTP-তে expose); Week 12-এ LangGraph (loop→graph)
```
স্ক্রিন রেকর্ডিং এখনো নয় (সপ্তাহ ১০ থেকে)।

---

## সপ্তাহ ৬-এর গেট (১২০ দিনের প্ল্যান অনুযায়ী — কঠিন)

**প্রজেক্ট ১ শুরু করার আগে / সপ্তাহ ৭-এ যাওয়ার আগে**, কোড না দেখে কাগজে লিখতে পারবেন:

1. **Tool result কীভাবে মডেলের কাছে ফেরে?** — `role: tool` message, `tool_call_id` ম্যাচ, `content` string (structured ফল JSON-encoded), assistant message (`tool_calls` সহ) আগে history-তে, তারপর মডেল আবার ডাকা।
2. **JSON schema কেন দরকার?** — মডেলকে জানায় কোন function আছে/কী argument নেয় (input schema); argument validation ও মডেলের সঠিক tool-নির্বাচনের ভিত্তি।
3. **Context window শেষ হলে কী হয়?** — API error/truncation; ট্রান্সক্রিপ্টের পুরোনো অংশ বাদ দিতে হবে (truncation/summarization — W3) বা tool result সংক্ষেপ করতে হবে; loop-এ বড় tool 결과 context খায়।

**এই ৩টার একটা না পারলে সপ্তাহ ৭-এ যাবেন না** — সপ্তাহ ১২-এর LangGraph, সপ্তাহ ১৪-এর MCP — সব এর ওপর দাঁড়ানো।

### বিস্তৃত exit gate

1. Tool calling-এর ৪ ধাপ কী? কোন ধাপে মডেল কোন ধাপে আপনার কোড?
2. `assistant` message (`tool_calls` সহ) history-তে না দিলে কী হয়?
3. `tool_call_id` ভুল হলে কী? `role: tool` ছাড়া ফল দিলে?
4. Parallel tool call-এ প্রতিটার জন্য কী কী message লাগে?
5. Unknown tool-এ কী করবেন — crash নয় কেন?
6. Tool registry-র সুবিধা কী? নতুন tool যোগ করতে কী লাগে?
7. Argument validation-এ Pydantic — ভুল argument-এ crash নয় কেন? মডেলকে error ফেরত দিলে কী লাভ?
8. ভালো tool description-এর বৈশিষ্ট্য কী? খারাপ description-এর ফল?
9. Read vs write tool-এর পার্থক্য? Write tool retry-এর সমস্যা কী? Approval কোথায় বসাবেন?
10. Helpful error message-এর দুটো উপাদান কী?
11. ReAct loop-এর ৩টা stop condition? `max_steps` আর `max_cost` ছাড়া কী হতে পারে?
12. Same-tool-same-args repeat detection কেন দরকার?
13. Per-step timeout কীভাবে দেবেন? Timeout-এ মডেলকে কী ফেরত দেবেন?
14. Structured logging (JSONL) কেন — plain print-এর চেয়ে কী লাভ? log-এ কী থাকা যাবে না?
15. ReAct vs Plan-and-Execute — এক লাইনে পার্থক্য? Reflection-এর লাভ ও খরচ?

**১৫-এর মধ্যে ১১টা পারলে** সপ্তাহ ৭-এ যান। কম হলে — বিশেষত **প্রশ্ন ১, ২, ৫, ৭, ১১** — আবার দেখে নিন, কারণ সপ্তাহ ৭-এর FastAPI + SSE streaming-এ (loop-কে HTTP-তে), সপ্তাহ ১২-এর LangGraph-এ (loop→graph/node/edge) এগুলো সরাসরি ফিরে আসবে।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| Tool schema (JSON schema) | ID Stage 2 "Tool calling" | 120D Day 8 "Tool Schema ও Registry" |
| Model picks → code runs → result back | ID Stage 2 "Tool calling" | 120D Day 8 |
| Parallel tool calls | ID Stage 2 "Tool calling" | 120D Day 8 |
| Result message format (role: tool) | ID Stage 2 "Tool calling" | 120D Day 8 |
| Unknown tool handling | 120D Day 8 | IND robust dispatch |
| Tool registry (decorator pattern) | 120D Day 8 | ID Stage 4 "Tool design" |
| Argument validation (Pydantic) | 120D Day 8 | ID Stage 2 Pydantic (পুনঃপ্রয়োগ), ID Stage 9 "Tool arguments" (precursor) |
| Tool name/description design | ID Stage 4 "Tool design" | 120D Day 8, ID Stage 4 exit checklist |
| Small, focused tools | ID Stage 4 "Tool design" | ID Stage 14 MCP (precursor), ID Stage 15 multi-agent (precursor) |
| Helpful error messages | ID Stage 4 "Tool design" | ID Stage 15 durable execution (precursor) |
| Read vs write separation, safe retry | ID Stage 4 "Tool design" | ID Stage 15 HITL (precursor), ID Stage 18 approval (precursor) |
| ReAct loop (think→act→observe) | ID Stage 4 "The agent loop" | 120D Day 9 "ReAct Loop" |
| Stop conditions, max_steps, cost limits | ID Stage 4 "The agent loop" | 120D Day 9, ID Stage 15 loop guard (precursor) |
| Plan-and-Execute vs ReAct | ID Stage 4 "Reasoning patterns" | 120D Day 9 |
| Reflection | ID Stage 4 "Reasoning patterns" | ID Stage 15 self-correction (precursor) |
| Per-step timeout | ID Stage 4 (implicit) | ID Stage 1 async timeouts (precursor), 120D Day 6.5 |
| Loop-level retry/backoff, fallback | 120D Day 6.5 | ID Stage 14 reliability (precursor), ID Stage 15 durable execution (precursor) |
| Structured logging (JSONL) | 120D Day 6.5 | ID Stage 10 tracing (precursor), ID Stage 9 trajectory (precursor) |
| Fixed workflow comparison | ID Stage 4 exit checklist | IND |
| Cost logging per step | W3 থেকে (পুনঃপ্রয়োগ) | ID Stage 14 (precursor) |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) tool calling-এর ৪ ধাপ (schema → model picks → code runs → result back via `role: tool` + `tool_call_id` + assistant message), (২) registry + Pydantic argument validation + unknown/ভুল argument-এ মডেলকে actionable error ফেরত, (৩) ReAct loop + ৩টা stop guard (natural/max_steps/max_cost + repeat) + structured trace। বাকি সব (plan-and-execute, reflection, fallback, async timeout) সপ্তাহ ৭–১৫-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা সপ্তাহ ৭-এর FastAPI streaming, সপ্তাহ ১২-এর LangGraph, সপ্তাহ ১৪-এর MCP server-এর ভিত্তি। আর **গেটের ৩টা প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ৭-এ যাবেন না।
