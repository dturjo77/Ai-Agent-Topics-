# 🎯 মার্জড রোডম্যাপ: AI Agent Architect × ১৬ সপ্তাহের প্রজেক্ট প্ল্যান

## কীভাবে এই প্ল্যান সাজানো হলো

- **মূল কাঠামো:** Architect রোডম্যাপের **১৮টি স্টেজ** (৪টি লেভেল) — এটাই আপনার মূল প্ল্যান।
- **ভেতরে বসানো:** ১২০ দিনের (১৬ সপ্তাহ) প্ল্যানের **প্রতিটি সপ্তাহ** সংশ্লিষ্ট স্টেজের অধীনে বসানো হয়েছে।
- **প্রজেক্ট:** ৩টি মূল প্রজেক্ট — কোন স্টেজের পরে, তা টেবিলে দেখা যাচ্ছে।
- **এক্সটেনশন:** ১৬ সপ্তাহে যেসব স্টেজ কভার হয় না (Stage 9–17), সেগুলো "এক্সটেনশন" হিসেবে চিহ্নিত — সাথে বাড়তি প্রজেক্ট আইডিয়া।
- **ট্র্যাকিং:** প্রতিটি `[ ]` বক্সে ক্লিক করলে টিক উঠবে (মার্কডাউন টাস্ক লিস্ট — GitHub/VS Code/Obsidian-এ কাজ করে)।

---

## 📊 মাস্টার ড্যাশবোর্ড

| লেভেল | স্টেজ | ১৬ সপ্তাহের ম্যাপিং | প্রজেক্ট | সম্পন্ন? |
|---|---|---|---|---|
| L1 | **Stage 0** — Starter pack | Week 1–2 | — | `[ ]` |
| L1 | **Stage 1** — Backend engineering | নির্দিষ্ট সপ্তাহ নেই (Project 3-এ ব্যবহৃত) | — | `[ ]` |
| L1 | **Stage 2** — LLM fundamentals | Week 3–6 | **Project 1** (W6–7) | `[ ]` |
| L1 | **Stage 3** — RAG | Week 8–11 | **Project 2** (W11–12) | `[ ]` |
| L2 | **Stage 4** — Agent fundamentals | Week 6–7 | — | `[ ]` |
| L2 | **Stage 5** — Memory & state | Week 4 (আংশিক) | — | `[ ]` |
| L2 | **Stage 6** — Agent frameworks | Week 12 | — | `[ ]` |
| L2 | **Stage 7** — Protocols (MCP/A2A) | Week 13–14 | — | `[ ]` |
| L2 | **Stage 8** — Multi-agent | Week 11 + 14 (আংশিক) | — | `[ ]` |
| L3 | **Stage 9** — Evaluation | এক্সটেনশন | Project 2-এ যোগ | `[ ]` |
| L3 | **Stage 10** — Observability | এক্সটেনশন | — | `[ ]` |
| L3 | **Stage 11** — Deployment | Project 3 (আংশিক) | — | `[ ]` |
| L3 | **Stage 12** — Security | Week 14 (আংশিক) | **Project 3** (W15–16) | `[ ]` |
| L3 | **Stage 13** — Governance | এক্সটেনশন | — | `[ ]` |
| L3 | **Stage 14** — Cost & reliability | এক্সটেনশন | — | `[ ]` |
| L4 | **Stage 15** — Architecture docs | এক্সটেনশন | — | `[ ]` |
| L4 | **Stage 16** — Enterprise integration | এক্সটেনশন | — | `[ ]` |
| L4 | **Stage 17** — Business & leadership | এক্সটেনশন | — | `[ ]` |

---

## 🔵 Level 1 — AI Builder

### Stage 0 — Starter pack (ঐচ্ছিক, ~৫০ ঘণ্টা)
**সপ্তাহ:** ১–২

- [ ] Python basics, OOP, exceptions, file/JSON
- [ ] Git + pytest
- [ ] **Stage 0 সম্পূর্ণ**

### Stage 1 — Backend engineering (~৩০ ঘণ্টা)
**সপ্তাহ:** নির্দিষ্ট সপ্তাহ নেই — Project 3-এর আগে self-study

- [ ] FastAPI + Pydantic
- [ ] Async, testing, auth, Docker
- [ ] **Stage 1 সম্পূর্ণ**

### Stage 2 — LLM fundamentals (~২৫ ঘণ্টা)
**সপ্তাহ:** ৩–৬

- [ ] Week 3: LLM internals (token, context window, temperature)
- [ ] Week 4: Conversation state
- [ ] Week 5: Structured output + Pydantic validation
- [ ] Week 6: Tool calling basics
- [ ] **Week 6 gate পাস** (কাগজে ৩টি প্রশ্ন)
- [ ] **Stage 2 সম্পূর্ণ**

**➡️ Project 1 (সপ্তাহ ৬–৭, ৪–৫ দিন)** — Stage 2 শেষে

- [ ] Project 1 সম্পূর্ণ
- [ ] README + ৫টি test + demo + `bugs.md`

### Stage 3 — RAG (~৩০ ঘণ্টা)
**সপ্তাহ:** ৮–১১

- [ ] Week 8: RAG basics (chunking, embedding)
- [ ] Week 9: Vector DB + basic RAG
- [ ] Week 10: Advanced RAG (hybrid, reranking)
- [ ] Week 11: Retrieval evaluation
- [ ] **Week 11 gate পাস**
- [ ] **Stage 3 সম্পূর্ণ**

**➡️ Project 2 (সপ্তাহ ১১–১২, ৪–৫ দিন)** — Stage 3 শেষে

- [ ] Project 2 সম্পূর্ণ
- [ ] Retrieval eval report + golden questions + demo

---

## 🟡 Level 2 — Agent Engineer

### Stage 4 — Agent fundamentals (~১৫ ঘণ্টা)
**সপ্তাহ:** ৭ (+ Week 6-এর tool calling)

- [ ] ReAct loop, reliability, retry, step log
- [ ] **Stage 4 সম্পূর্ণ**

### Stage 5 — Memory & state (~১২ ঘণ্টা)
**সপ্তাহ:** ৪ (আংশিক — conversation state)

- [ ] Short-term memory (Week 4)
- [ ] Long-term memory + checkpoints (এক্সটেনশন)
- [ ] **Stage 5 সম্পূর্ণ**

### Stage 6 — Agent frameworks (~২৫ ঘণ্টা)
**সপ্তাহ:** ১২ (LangGraph)

- [ ] LangGraph: graph/node/edge/state
- [ ] Checkpointer, conditional edge
- [ ] **Stage 6 সম্পূর্ণ**

### Stage 7 — Protocols (MCP, A2A, AG-UI) (~২০ ঘণ্টা)
**সপ্তাহ:** ১৩–১৪

- [ ] Week 13: MCP basics (tool/resource/prompt)
- [ ] Week 14: MCP hardening (allowlist, path restriction)
- [ ] A2A / AG-UI (এক্সটেনশন)
- [ ] **Stage 7 সম্পূর্ণ**

### Stage 8 — Multi-agent (~৩০ ঘণ্টা)
**সপ্তাহ:** ১১ + ১৪ (আংশিক)

- [ ] Supervisor/handoff (Week 11, 14)
- [ ] Multi-agent deeper (এক্সটেনশন)
- [ ] **Stage 8 সম্পূর্ণ**

---

## 🔴 Level 3 — Production Agent Engineer

### Stage 9 — Evaluation (~২০ ঘণ্টা) — এক্সটেনশন
- [ ] Eval suite, golden set, LLM judge
- [ ] CI-তে eval
- [ ] **Stage 9 সম্পূর্ণ**
- **প্রজেক্ট আইডিয়া:** Project 2-এ full eval suite যোগ করুন

### Stage 10 — Observability (~১৫ ঘণ্টা) — এক্সটেনশন
- [ ] Tracing, dashboards, alerts
- [ ] **Stage 10 সম্পূর্ণ**
- **প্রজেক্ট আইডিয়া:** Project 2 ও 3-এ tracing যোগ করুন

### Stage 11 — Deployment (~৩৫ ঘণ্টা) — আংশিক (Project 3)
- [ ] FastAPI + Docker (Project 3)
- [ ] Kubernetes + vLLM + on-prem (এক্সটেনশন)
- [ ] **Stage 11 সম্পূর্ণ**
- **প্রজেক্ট আইডিয়া:** Project 3 কে K8s + vLLM-এ deploy করুন

### Stage 12 — Security (~২০ ঘণ্টা)
**সপ্তাহ:** ১৪ (আংশিক) + Project 3

- [ ] MCP hardening (Week 14)
- [ ] Threat model + red team + guardrails (এক্সটেনশন)
- [ ] **Stage 12 সম্পূর্ণ**

**➡️ Project 3 (সপ্তাহ ১৫–১৬)** — Stage 12 শেষে

- [ ] Week 15: LangGraph migration + security layer
- [ ] Week 15: Eval suite (৩০+ test)
- [ ] Week 16: FastAPI + Docker
- [ ] Week 16: README + demo
- [ ] **Project 3 সম্পূর্ণ**

### Stage 13 — Governance (~১২ ঘণ্টা) — এক্সটেনশন
- [ ] EU AI Act, DPDP, NIST
- [ ] **Stage 13 সম্পূর্ণ**
- **প্রজেক্ট আইডিয়া:** Project 3-এর governance pack

### Stage 14 — Cost & reliability (~১০ ঘণ্টা) — এক্সটেনশন
- [ ] Cost model, routing, caching
- [ ] **Stage 14 সম্পূর্ণ**
- **প্রজেক্ট আইডিয়া:** Project 3-এর cost ৩০% কমান

---

## 🟣 Level 4 — Agent Architect

### Stage 15 — Architecture thinking (~১৫ ঘণ্টা) — এক্সটেনশন
- [ ] C4 diagrams, ADRs, design docs
- [ ] **Stage 15 সম্পূর্ণ**
- **প্রজেক্ট আইডিয়া:** Project 3-এর C4 + ১০টি ADR

### Stage 16 — Enterprise integration (~১৫ ঘণ্টা) — এক্সটেনশন
- [ ] Enterprise systems, identity, platform
- [ ] **Stage 16 সম্পূর্ণ**
- **প্রজেক্ট আইডিয়া:** Enterprise agent platform blueprint

### Stage 17 — Business & leadership (~১৫ ঘণ্টা) — এক্সটেনশন
- [ ] Discovery, ROI, stakeholders
- [ ] **Stage 17 সম্পূর্ণ**
- **প্রজেক্ট আইডিয়া:** ১০ মিনিটের executive presentation

---

## 📅 সাপ্তাহিক ট্র্যাকিং টেবিল (উইকলি চেকলিস্ট)

| সপ্তাহ | মূল কাজ | স্টেজ | সম্পন্ন? |
|---|---|---|---|
| ১ | Python + Git + pytest | Stage 0 | `[ ]` |
| ২ | OOP + JSON + tests | Stage 0 | `[ ]` |
| ৩ | LLM internals | Stage 2 | `[ ]` |
| ৪ | Conversation state | Stage 2/5 | `[ ]` |
| ৫ | Structured output | Stage 2 | `[ ]` |
| ৬ | Tool calling + gate | Stage 2/4 | `[ ]` |
| ৬–৭ | **Project 1** | after Stage 2 | `[ ]` |
| ৭ | ReAct loop | Stage 4 | `[ ]` |
| ৮ | RAG basics | Stage 3 | `[ ]` |
| ৯ | Vector DB + RAG | Stage 3 | `[ ]` |
| ১০ | Advanced RAG | Stage 3 | `[ ]` |
| ১১ | Retrieval eval | Stage 3/8 | `[ ]` |
| ১১–১২ | **Project 2** | after Stage 3 | `[ ]` |
| ১২ | LangGraph | Stage 6 | `[ ]` |
| ১৩ | MCP basics | Stage 7 | `[ ]` |
| ১৪ | MCP hardening | Stage 7/8/12 | `[ ]` |
| ১৫–১৬ | **Project 3** | after Stage 12 | `[ ]` |
| ১৭+ | Stages 9–17 (এক্সটেনশন) | L3/L4 | `[ ]` |

---

## 🧩 প্রজেক্ট প্লেসমেন্ট সারাংশ

| প্রজেক্ট | কখন | কোন স্টেজের পরে | কী যুক্ত হবে |
|---|---|---|---|
| **Project 1** | Week 6–7 | Stage 2 | Multi-tool CLI, tests, `bugs.md` |
| **Project 2** | Week 11–12 | Stage 3 | RAG + citation + eval report |
| **Project 3** | Week 15–16 | Stage 12 | Secure agent + FastAPI + Docker |
| Extension 1 | Week 17+ | Stage 9 | Project 2-এ eval suite |
| Extension 2 | Week 17+ | Stage 10 | Tracing + dashboards |
| Extension 3 | Week 18+ | Stage 11 | K8s + vLLM deployment |
| Extension 4 | Week 18+ | Stage 13 | Governance pack |
| Extension 5 | Week 19+ | Stage 14 | Cost model + ৩০% reduction |
| Extension 6 | Week 19+ | Stage 15 | C4 + ADRs |
| Extension 7 | Week 20+ | Stage 16 | Platform blueprint |
| Extension 8 | Week 20+ | Stage 17 | Business case + presentation |

---

## ✅ দ্রুত রিভিউ

- **১৬ সপ্তাহে কভার হবে:** Stage 0–8 + Stage 12-এর আংশিক।
- **Project 1, 2, 3** যথাক্রমে Stage 2, 3, 12-এর পরে।
- **Stage 9–17** ১৬ সপ্তাহের পরে এক্সটেনশন — প্রতিটির জন্য একটি প্রজেক্ট আইডিয়া দেওয়া আছে।
- প্রতিটি `[ ]` ক্লিক করে ট্র্যাক করুন — সবুজ টিক দেখলে বুঝবেন এগোচ্ছেন।

> 💡 **টিপ:** এই পুরো markdown ফাইলটা GitHub-এ push করুন বা Obsidian/VS Code-এ খুলুন — তখন চেকবক্সগুলো সত্যিকারের ক্লিকেবল হবে এবং টিকমার্ক persist করবে।
