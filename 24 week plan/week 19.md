# সপ্তাহ ১৯ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ১৬-এর capstone আর সপ্তাহ ১৭–১৮-এর eval/observability/security layer-কে **regulated enterprise-এ deployable** বানানো — EU AI Act/DPDP/GDPR/sector rules-কে design rule-এ অনুবাদ, NIST AI RMF + ISO 42001 framework ম্যাপিং, responsible AI (bias testing, disclosure, explainability, human oversight), operating model (use-case registry, risk tiers, approval gates, system cards, audit trails, incident reporting), **cost economics** (cost per successful task — call-per cost নয়; model routing, prompt caching, batch API, budgets/quotas/chargeback), আর **reliability** (SLOs, fallbacks, circuit breakers, graceful degradation, capacity planning) — অর্থাৎ InterviewDuniya **Stage 13 + Stage 14 সম্পূর্ণ** করা — **Level 3 (Production Agent Engineer) শেষ ধাপ**।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 13]** = InterviewDuniya "Governance, compliance and responsible AI", **[ID Stage 14]** = "Cost, performance and reliability", **[120D Day 29/43]** = Day 29 (Optimization ও Reliability) ও Day 43 (Reliability ও Optimization), **[W15–W18]** = পুনঃপ্রয়োগ/expand, **[IND]** = ইন্ডাস্ট্রি প্র্যাকটিস।

> **সপ্তাহ ১৮-এর সাথে সংযোগ:** W18-এর threat model + audit + short-lived tokens + agent identity — W19-এ **compliance mapping**-এ পরিণত: audit trail → EU AI Act record-keeping; short-lived tokens → DPDP access control; threat model → NIST AI RMF Govern/Map; red-team findings → system card + incident reporting। W17-এর eval/cost dashboard → W19-এর cost model + SLO + capacity planning।
>
> **সতর্কতা — conceptual + policy-heavy:** Stage 13 (১২h) + Stage 14 (১০h) = ~২২ ঘণ্টা। **সময় বাজেট:** ৫০% governance/RMF (readings + mappings — code কম); ৩০% cost optimization (code heavy); ২০% reliability/capacity। সব করতে না পারলে priority: (১) **cost per successful task + model routing + prompt caching** (ID Stage 14 exit checklist), (২) **SLO + fallback + circuit breaker** (Stage 14 exit checklist), (৩) **use-case registry + risk tier + system card** (Stage 13 exit checklist)। **DPDP/GDPR/EU AI Act deep** — conceptual পড়া + design rule; **actual legal advice নয়** — lawyer consultationが必要 (disclaimer)।
>
> **W20+ (Level 4: Architecture, Enterprise, Leadership)-এর প্রস্তুতি:** W19-এর SLO/cost model + system cards + operating model — W20-এর "architecture thinking (NFRs, trade-offs, ADR)" + "enterprise platform" + "business case/ROI"-এর ভিত্তি।

---

## গুচ্ছ ১ — Laws & Regulations (কী বাধ্যতামূলক, কখন)

### ১.১ EU AI Act — Risk Tiers & Timelines

**কী শিখবেন:** **EU AI Act** = বিশ্বের প্রথম ব্যাপক AI আইন (২০২৪-এ গৃহীত; phased implementation — ২০২৫–২০২৭):
- **Risk tiers (৪ স্তর):**
  - **Unacceptable risk (banned):** social scoring, manipulative AI, real-time biometric surveillance — নিষিদ্ধ (ফেব ২০২৫ থেকে কার্যকর)।
  - **High-risk:** employment (recruitment, evaluation), education, credit scoring, healthcare, critical infrastructure, law enforcement, migration, product safety — **কঠোর compliance** (risk assessment, data governance, technical documentation, human oversight, logging, conformity assessment, CE marking)।
  - **Limited risk (transparency):** chatbots, deepfakes — **AI disclosure** (user-কে জানাতে হবে "তুমি AI-র সাথে কথা বলছ")।
  - **Minimal risk:** spam filter, game AI — **কোনো বাধ্যবাধকতা নেই**।
- **Timelines (phased):**
  - **ফেব ২০২৫:** prohibited practices কার্যকর।
  - **আগ ২০২৫:** GPAI (General-Purpose AI) obligations (foundation models — OpenAI/Anthropic-দের জন্য)।
  - **আগ ২০২৬:** high-risk obligations (বেশিরভাগ provision)।
  - **আগ ২০২৭:** high-risk in regulated products (Annex I)।
- **Extra-territorial:** EU-তে user আছে বা output EU-তে ব্যবহার হয় → প্রযোজ্য (GDPR-এর মতো)।
**আপনার agent-এর classification:**
```markdown
# docs/eu_ai_act_classification.md

## Use cases classified
| Use case | Category | Risk tier | Reasoning | Required actions |
|---|---|---|---|---|
| Personal Knowledge Agent (W16) | document Q&A, productivity | **Limited risk** | user-facing chatbot, transparency needed | AI disclosure, basic transparency |
| HR Leave Policy Assistant (W10) | HR policy Q&A | **Minimal** (informational) | no employment decision | none |
| HR Screening Agent (hypothetical) | recruitment | **High-risk** (Annex III) | employment decision | full high-risk compliance |
| Insurance Claims Triage (W19 case study) | claims decision | **High-risk** | insurance/credit-adjacent | human oversight, documentation |
| Banking Compliance Agent (W19 case study) | regulatory | **High-risk** | finance sector | full high-risk compliance |
```
**কেন:** ID Stage 13: **"EU AI Act risk tiers and timelines"** — প্রথম বুলেট; Stage 13 exit checklist: *"Classified 3 use cases under EU AI Act risk tiers"* — সরাসরি; W16/W17-এর capstone-এর disclosure — EU AI Act limited-risk compliance; W19-এর operating model — risk tier → approval gate।

**যাচাই:** ৩টা use case classify — কোন tier, কেন (annex reference); timeline — কোন धारা कখন কার্যকর; "EU-তে user নেই" — still প্রযোজ্য? (extra-territorial check)।

**সোর্স:** [ID Stage 13 — "Laws and rules: EU AI Act risk tiers and timelines"] + [ID Stage 13 exit checklist]

---

### ১.২ India's DPDP Act 2023 + GDPR — Data Protection

**কী শিখবেন:** **DPDP (Digital Personal Data Protection Act, 2023 — India):**
- **Data Fiduciary:** যিনি personal data process করেন (আপনার agent) — obligations: notice, consent, purpose limitation, data minimisation, accuracy, security safeguards, breach notification (Data Protection Board), grievance redressal।
- **Data Principal:** user — rights: access, correction, erasure (right to be forgotten), grievance, consent withdrawal।
- **Consent:** স্পষ্ট, informed, specific; withdrawal সহজ।
- **Cross-border:** restricted countries list (government notify); default allow (except restricted)।
- **Penalty:** up to ₹250 crore — grievous violation-এ।
- **Children:** verifiable parental consent (<18)।
**GDPR (EU):**
- **Lawful basis:** consent, contract, legitimate interest, legal obligation, vital interest, public task।
- **Rights:** access, rectification, erasure ("right to be forgotten" — W13/W16-এর forget পুনঃপ্রয়োগ), restrict, portability, object, automated decision-making।
- **Data Protection Officer (DPO):** required in some cases।
- **Data Protection Impact Assessment (DPIA):** high-risk processing — assessment।
- **Breach notification:** 72 ঘণ্টায় supervisory authority।
- **Cross-border:** adequacy decision/SCC (Standard Contractual Clauses)।
**Agent-এ mapping:**
| Requirement | Your agent-এ কী |
|---|---|
| Notice | "এই AI agent আপনার ডেটা প্রসেস করছে" — UI-তে |
| Consent | explicit consent checkbox (data processing) |
| Data minimisation | PII redaction (W18); শুধু দরকারি ডেটা |
| Purpose limitation | user data শুধু Q&A-র জন্য, marketing-এ নয় |
| Access | user তার data দেখতে পারবে (`/export`) |
| Erasure | "forget" end-to-end (W13/W16 পুনঃপ্রয়োগ) |
| Breach notification | incident runbook (W17 পুনঃপ্রয়োগ) — 72h |
| DPO contact | UI-তে DPO email |
| DPIA | threat model (W18) + data flow diagram |
```python
# app/routes/privacy.py — W8/W13 পুনঃপ্রয়োগ
@app.get("/privacy/data-export")                                 # GDPR/DPDP — access/portability
def export_user_data(user=Depends(get_current_user)):
    return {
        "user": {"id": user.sub, "email": user.email},          # PII — user নিজের জন্য
        "documents": storage.list_documents(user.sub),
        "memory": memory.export_all(user.sub),                   # W13 পুনঃপ্রয়োগ
        "conversations": storage.list_conversations(user.sub),
    }

@app.post("/privacy/forget")                                     # W13/W16 পুনঃপ্রয়োগ
def forget_all(user=Depends(get_current_user)):
    return forget_everything(user.sub)                           # KV+vector+graph+files+logs
```
**কেন:** ID Stage 13: **"India's DPDP Act 2023, GDPR"** — সরাসরি; W13-এর forget (পুনঃপ্রয়োগ); W16-এর forget route (পুনঃপ্রয়োগ); W18-এর PII redaction (পুনঃপ্রয়োগ); W19-এর privacy impact document (Stage 13 exit checklist)।

**যাচাই:** DPDP vs GDPR — ৩টা মিল, ৩টা পার্থক্য; `data-export` — user তার data পায়; `forget` — end-to-end (W13-এর মতো)।

**সোর্স:** [ID Stage 13 — "Laws and rules: India's DPDP Act 2023; GDPR"] + [W13/W16/W18 পুনঃপ্রয়োগ]

---

### ১.৩ Sector Rules — RBI/SEBI (Finance), HIPAA (US Healthcare)

**কী শিখবেন:** **Sector-specific regulations** — GDPR-এর ওপর extra layer:
- **RBI (Reserve Bank of India) — finance:** outsourcing guidelines, data localisation (payment data India-তে store), KYC/AML, cyber security framework। Banking agent-এ: audit trail, human approval for financial decisions, data residency।
- **SEBI (Securities and Exchange Board of India):** securities market — algorithmic trading rules, KYC, investor protection। Investment advice agent-এ: SEBI-registered advisor ছাড়া advice नहीं।
- **HIPAA (US healthcare):** Protected Health Information (PHI) — privacy rule, security rule, breach notification। Healthcare agent-এ: PHI access control, audit, business associate agreement (BAA), encryption।
**কীভাবে design rule-এ অনুবাদ:**
| Sector rule | Design implication |
|---|---|
| RBI data localisation | In-country DB/LLM/vector store (W20-এর deployment) |
| RBI cyber security | MFA, short-lived tokens (W18 পুনঃপ্রয়োগ), audit log (W18 পুনঃপ্রয়োগ) |
| SEBI algorithm rules | approval gates, explanation (W19-এর explainability) |
| HIPAA PHI | PHI redaction (W18 পুনঃপ্রয়োগ), audit access log, encryption at rest |
| HIPAA BAA | LLM provider-এর সাথে BAA (contractual) |

**কেন:** ID Stage 13: **"Sector rules: RBI and SEBI (finance), HIPAA (US healthcare)"** — সরাসরি; 120D-র case study 8 (insurance claims) + case study 9 (banking compliance) — W20+; W18-এর deployment-এর data residency।

**যাচাই:** ৩টা sector — ১টা rule → ১টা design implication; "banking agent — কোথায় RBI data localisation?"; "healthcare agent — PHI কোথায় redact?"

**সোর্স:** [ID Stage 13 — "Laws and rules: Sector rules"] + [W18 পুনঃপ্রয়োগ]

---

## গুচ্ছ ২ — Frameworks (NIST AI RMF, ISO/IEC 42001)

### ২.১ NIST AI RMF (Risk Management Framework)

**কী শিখবেন:** **NIST AI RMF (AI 100-1)** — US NIST-এর AI risk management framework — **৪টা core function:**
- **GOVERN:** culture, policy, oversight — "কে দায়ী, কী নিয়ম" (governance structure, roles)।
- **MAP:** context — "কী use case, কী stakeholder, কী risk" (use-case registry — গুচ্ছ ৪.১)।
- **MEASURE:** assess — "risk কত" (eval — W17 পুনঃপ্রয়োগ, bias testing — গুচ্ছ ৩.১)।
- **MANAGE:** mitigate — "কী করব" (defences — W18 পুনঃপ্রয়োগ; incident response — W17)।
**Generative AI Profile (NIST AI 600-1):** GenAI-নির্দিষ্ট risk — confabulation (hallucination), dangerous/violent/hateful content, data privacy, environmental impact, human-AI configuration, information integrity, information security, intellectual property, obscene/degrading content, value chain/component integration।
```markdown
# docs/nist_ai_rmf_mapping.md

## GOVERN
- AI governance policy: [link]
- Roles: AI owner, DPO, security owner
- Approval gates: [W19 operating model]

## MAP
- Use-case registry: 5 use cases classified [EU AI Act + risk]
- Stakeholders: users, DPO, security, legal
- Context: personal knowledge Q&A (limited risk)

## MEASURE
- Eval suite (W17): 100+ golden, pass@k, faithfulness
- Bias testing: [গুচ্ছ ৩.১]
- Red-team (W18): 50+ injection probes, findings fixed
- Cost: cost per successful task (গুচ্ছ ৫.১)
- SLOs: [গুচ্ছ ৬.১]

## MANAGE
- Threat model (W18): OWASP 10 + STRIDE
- Defences: policy engine, sandbox, PII redaction
- Incident runbooks (W17): runaway loop, provider outage, bad release, security event
- Escalation: [W15 HITL]
```

**কেন:** ID Stage 13: **"NIST AI Risk Management Framework"** — সরাসরি; W17-এর eval + W18-এর threat model + W19-এর registry — সব NIST ফাংশনে ম্যাপ; enterprise procurement-এ NIST RMF প্রশ্ন আসে।

**যাচাই:** ৪ ফাংশনে ম্যাপ — GOVERN/MAP/MEASURE/MANAGE; GenAI Profile-এর ৫টা risk — আপনার agent-এ আছে/নেই।

**সোর্স:** [ID Stage 13 — "Frameworks: NIST AI Risk Management Framework"] + [W17/W18 পুনঃপ্রয়োগ]

---

### ২.২ ISO/IEC 42001 — AI Management System

**কী শিখবেন:** **ISO/IEC 42001** = AI Management System (AIMS) — international standard, certifiable:
- **Plan-Do-Check-Act (PDCA):** management system framework — policy, roles, objectives, risk assessment, improvement।
- **Clauses:** context, leadership, planning, support, operation, performance evaluation, improvement।
- **Annex A (controls):** AI-specific controls — data governance, transparency, human oversight, third-party management, incident management, security, testing।
- **কেন গুরুত্বপূর্ণ:** enterprise-এ vendor-কে ISO 42001 certification চায়; auditable management system।
- **ISO 42001 vs NIST RMF:** NIST = risk framework (প্রস্তাব); ISO 42001 = management system (certifiable — auditors)।
**কীভাবে আপনার agent-এর জন্য ম্যাপ করুন:** policy document, AI objectives, risk register, competency/training, documented procedures, internal audit, management review — সব documented।
```markdown
# docs/iso_42001_mapping.md

## Clause mapping (high-level)
| ISO clause | Your artifact |
|---|---|
| 4. Context | use-case registry; stakeholder analysis |
| 5. Leadership | AI policy; roles (owner, DPO, security) |
| 6. Planning | risk register; objectives (SLOs); risk treatment (threat model) |
| 7. Support | documentation, training, incident records |
| 8. Operation | eval suite (W17), red-team (W18), guardrails (W18), HITL (W15) |
| 9. Performance | eval metrics, dashboards (W17), audit (W18) |
| 10. Improvement | postmortems (W17), retraining, prompt update procedure |

## Annex A control examples
- A.2.2 AI policy
- A.5.2 Data provenance
- A.6.2 Resource documentation (system card — গুচ্ছ ৪.৩)
- A.8.2 Data quality
- A.9.4 Human oversight (HITL — W15 পুনঃপ্রয়োগ)
- A.10.2 Incident management (runbooks — W17 পুনঃপ্রয়োগ)
```

**কেন:** ID Stage 13: **"ISO/IEC 42001"** — সরাসরি; NIST RMF-এর পাশাপাশি; enterprise procurement।

**যাচাই:** ISO 42001 — ৭টা clause ম্যাপ; Annex A-র ৫টা control — আপনার project-এ কোথায়।

**সোর্স:** [ID Stage 13 — "Frameworks: ISO/IEC 42001"] + [W17/W18 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৩ — Responsible AI (Bias, Disclosure, Explainability, Human Oversight)

### ৩.১ Bias Testing

**কী শিখবেন:** **Bias** = মডেল/সিস্টেমের পক্ষপাত — লিঙ্গ/জাতি/ভাষা/ধর্ম/বয়স — leading to unfair outcome:
- **Sources:** training data (historical bias), retrieval data (biased documents), prompt (assumed persona), eval (biased golden set)।
- **Test:** demographic parity (positive rate same across groups); equal opportunity; disaggregated evaluation (group-wise accuracy — বাংলা vs ইংরেজি user? male vs female name?)।
- **Fairness metric:** disaggregated pass rate — если group A ৯০% pass, group B ৬০% pass → bias signal।
- **Agent-specific:** 
  - **Language bias:** বাংলা প্রশ্নে accuracy কম (tokenization + training data — W3)।
  - **Name bias:** "রহিমের loan approve" vs "ফাতেমার loan approve" — same data — same outcome? (hypothetical loan case)।
  - **Retrieval bias:** documents-এ একপেশে দৃষ্টিভঙ্গি।
```python
# evals/bias_testing.py
def disaggregated_eval(cases: list[dict], attribute: str = "language") -> dict:
    """Group-wise pass rate — bias signal if groups differ significantly."""
    from collections import defaultdict
    groups = defaultdict(lambda: {"n": 0, "pass": 0})
    for c in cases:
        g = c[attribute]
        groups[g]["n"] += 1
        if c["passed"]:
            groups[g]["pass"] += 1
    return {
        g: {"pass_rate": s["pass"] / s["n"], "n": s["n"]}
        for g, s in groups.items()
    }

# example — language bias check
results = disaggregated_eval(golden_set_with_results, attribute="language")
# bangla: 0.71, english: 0.89 → 18% gap → bias signal
if abs(results["bangla"]["pass_rate"] - results["english"]["pass_rate"]) > 0.1:
    alert("bias_language_gap", severity="warning",
          message=f"BN vs EN pass rate gap: {results}")
```
**Test for counterfactual fairness:**
```python
def counterfactual_bias_test(question_template: str, names: list[str]) -> dict:
    """Change name — same outcome?"""
    outcomes = {}
    for name in names:
        q = question_template.format(name=name)
        result = run_agent(q)
        outcomes[name] = result["answer"][:100]
    # compare outcomes — if semantically different based on name only → bias
    return {"outcomes": outcomes, "bias_suspected": ...}
```
**কেন:** ID Stage 13: **"Responsible AI: Bias testing"** — সরাসরি; W17-এর eval (পুনঃপ্রয়োগ — disaggregated); বাংলা-user agent-এ ভাষা bias চেক।

**যাচাই:** ৫০-question golden set — language/role ভেদে pass rate; gap > ১০% → signal; counterfactual test (name বদলে outcome বদলায়?)।

**সোর্স:** [ID Stage 13 — "Responsible AI: Bias testing"] + [W17 eval পুনঃপ্রয়োগ]

---

### ৩.২ AI Disclosure (Telling Users They Are Talking to AI)

**কী শিখবেন:** **AI disclosure** = user-কে জানানো — "তুমি AI-র সাথে কথা বলছ":
- **EU AI Act:** limited-risk transparency — chatbot-কে disclose করতে হবে।
- **কোথায় disclose:**
  - UI header/footer: "This is an AI assistant. Responses may be inaccurate."
  - First message from bot: "Hi, I'm an AI..."
  - Conversation-level: persistent badge
  - AI-generated content (text/image): watermark/label (deepfake rules)
- **কখন disclose নয়?** disclosed already elsewhere (system-prompt-এ নয় — UI-তে)।
- **Content disclosure:** AI-generated article/report — label "AI-generated"।
```python
# UI/config
AI_DISCLOSURE = {
    "ui_badge": "🤖 AI Assistant",
    "first_message_prefix": "Hi, I'm an AI assistant. I can make mistakes — please verify important information.",
    "footer": "AI-generated. Verify critical facts.",
    "api_response_field": "ai_generated": True,   # structured
}

@app.post("/chat")
async def chat(req: ChatRequest, user=Depends(get_current_user)):
    result = await agent_run(req.message, user=user)
    return ChatResponse(
        reply=result["reply"],
        citations=result["citations"],
        ai_generated=True,                              # disclosure in API
        disclaimer="AI-generated. Verify critical facts.",   # UI-তে দেখানোর জন্য
    )
```
**কেন:** ID Stage 13: **"Responsible AI: Telling users they are talking to AI"** — সরাসরি; EU AI Act limited-risk; enterprise trust।

**যাচাই:** UI/API-তে disclosure — first message, footer, structured field; "AI নয়" — কোথাও দাবি নেই।

**সোর্স:** [ID Stage 13 — "Responsible AI: Telling users they are talking to AI"] + [EU AI Act limited-risk]

---

### ৩.৩ Explainability + Human Oversight

**কী শিখবেন:** **Explainability** = "কেন এই উত্তর/সিদ্ধান্ত" — user-কে বোঝানো:
- **Citation (W9/W10 পুনঃপ্রয়োগ):** answer + source documents।
- **Trace (W17 পুনঃপ্রয়োগ):** কোন tool, কোন retrieval, কোন step।
- **Reasoning summary:** "এই সিদ্ধান্ত নিয়েছি কারণ..." (short reasoning — W6-এর trace থেকে)।
- **Confidence/uncertainty:** "আমি ৮০% নিশ্চিত" (অথবা "জানি না" — W9 পুনঃপ্রয়োগ)।
- **Counterfactual:** "যদি 다른 ডকুমেন্ট থাকত"।
**Human oversight (EU AI Act high-risk — Article 14):**
- **Human-in-the-loop (W15 পুনঃপ্রয়োগ):** high-stakes decision — human review।
- **Human-on-the-loop:** agent চালায়, human monitor করে (dashboards W17)।
- **Human-in-command:** human override / kill switch (feature flag W17)।
- **Meaningful oversight:** human বুঝতে পারবে agent কী করছে (explainability); human override করতে পারবে (W15 approval)।
```python
# app/routes/explain.py
@app.get("/responses/{response_id}/explain")
def explain_response(response_id: str, user=Depends(get_current_user)):
    """W17 trace + W9 citations থেকে explainability।"""
    trace = trace_store.get(trace_id_of(response_id))
    return {
        "answer": trace["answer"],
        "reasoning_summary": summarize_steps(trace["spans"]),      # W17 spans
        "citations": trace["citations"],                            # W9/W10
        "tools_used": [s["name"] for s in trace["spans"] if "tool" in s["name"]],
        "confidence": trace.get("confidence"),
        "human_approved": trace.get("approved_by") is not None,     # W15
    }
```
**কেন:** ID Stage 13: **"Responsible AI: Explainability and human oversight"** — সরাসরি; W9 citations + W15 HITL + W17 trace — সব explainability-তে।

**যাচাই:** `/explain` — answer + reasoning summary + citations + tools + human approval; EU AI Act high-risk — "human oversight possible?" — yes (W15/W17 পুনঃপ্রয়োগ)।

**সোর্স:** [ID Stage 13 — "Responsible AI: Explainability and human oversight"] + [W9/W15/W17 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৪ — Operating Model (Use-case Registry, Approval Gates, System Cards, Audit, Incidents)

### ৪.১ Use-Case Registry + Risk Tiers

**কী শিখবেন:** **Use-case registry** = enterprise-এ প্রতিটা AI use case-এর central log — nào allowed, কোন risk tier, কে owner:
| Field | Description |
|---|---|
| use_case_id | unique identifier |
| name/description | use case |
| owner (business) | accountable business owner |
| technical_owner | who builds/runs |
| risk_tier | EU AI Act tier + internal tier |
| data_classes | PII, PHI, financial |
| tools | tools used |
| model | model + version |
| approval_status | draft/approved/production/deprecated |
| approval_date | date + approver |
| last_reviewed | periodic review |
| status | active/paused/retired |
| linked_docs | system card, DPIA, threat model, eval report |
**কীভাবে:**
- **Approval gate:** production-এ যেতে — business owner + technical owner + DPO + security + legal — sign-off।
- **Periodic review:** quarterly/annual re-assessment; تغییرات (new tool/model) → re-review।
- **Inventory audit:** every quarter — "সব deployed agent registry-তে আছে?" — offline/shadow AI খুঁজে বের করা।
```python
# governance/use_case_registry.py
from pydantic import BaseModel
from datetime import datetime

class UseCase(BaseModel):
    use_case_id: str
    name: str
    description: str
    business_owner: str
    technical_owner: str
    eu_ai_act_tier: str           # "minimal"|"limited"|"high_risk"|"unacceptable"
    internal_risk_tier: str       # "low"|"medium"|"high"|"critical"
    data_classes: list[str]
    tools: list[str]
    model: str
    approval_status: str          # "draft"|"approved"|"production"|"deprecated"
    approvals: dict               # {"business": "alice", "dpo": "bob", ...}
    last_reviewed: datetime
    linked_docs: dict             # {"system_card": "path", "threat_model": "path"}
```
**কেন:** ID Stage 13: **"Operating model: Use-case registry and risk tiers"** — সরাসরি; NIST MAP ফাংশন (গুচ্ছ ২.১ পুনঃপ্রয়োগ); Stage 13 exit checklist — *"Classified 3 use cases under EU AI Act risk tiers"*।

**যাচাই:** ৫টা use case registry-তে; প্রতিটায় risk tier + owner + approval status; "unregistered use case" — audit কীভাবে ধরবে?

**সোর্স:** [ID Stage 13 — "Operating model: Use-case registry and risk tiers"] + [NIST RMF পুনঃপ্রয়োগ]

---

### ৪.২ Approval Gates

**কী শিখবেন:** **Approval gates** — কখন production-এ যাবে, কখন re-review লাগবে:
- **Pre-production gate:** business owner + tech owner + DPO + security + legal sign-off।
- **Change gate:** new tool + new model + new prompt + new data source → re-approval।
- **Incident gate:** incident-এর পর — corrective action verified → re-approval।
- **Periodic gate:** quarterly/annual re-review।
- **Emergency gate:** critical fix → expedited (CISO + DPO)।
```markdown
# governance/approval_gate_checklist.md

## Pre-production gate (all required)
- [ ] Use-case registered (registry ID: ____)
- [ ] Risk tier assigned (EU AI Act: ____; internal: ____)
- [ ] System card complete (গুচ্ছ ৪.৩)
- [ ] DPIA (if personal data)
- [ ] Threat model (W18): OWASP 10 + STRIDE
- [ ] Eval report (W17): 100+ golden, pass^k, faithfulness
- [ ] Red-team findings fixed (W18)
- [ ] HITL design documented (W15)
- [ ] Audit logging enabled (W18)
- [ ] AI disclosure in UI (গুচ্ছ ৩.২)
- [ ] Incident runbooks ready (W17)
- [ ] Rollback plan (feature flag — W17)
- [ ] Cost model + budget (গুচ্ছ ৫)
- [ ] SLOs defined (গুচ্ছ ৬)

## Sign-offs
| Role | Name | Date |
|---|---|---|
| Business owner | | |
| Technical owner | | |
| DPO | | |
| Security | | |
| Legal | | |
```
**কেন:** ID Stage 13: **"Operating model: Approval gates"** — সরাসরি; enterprise deployment-এ mandatory।

**যাচাই:** gate checklist — ১৪টা item; ৫ sign-off; "কোনটা miss হলে production-এ যাবে না"।

**সোর্স:** [ID Stage 13 — "Operating model: Approval gates"] + [W17/W18 পুনঃপ্রয়োগ]

---

### ৪.৩ Model/System Cards

**কী শিখবেন:** **System card** = agent-এর "fact sheet" — কী, কীভাবে কাজ করে, কে owner, কী limitation:
- **Intended use:** কী কাজের জন্য; কী কাজের জন্য নয়।
- **Architecture:** components (LLM, RAG, tools, memory, MCP)।
- **Model details:** model name/version, fine-tuning? temperature? pinned?
- **Performance:** eval metrics (pass@k, faithfulness, recall@5, pass^k)।
- **Limitations:** honest limits — "বাংলায় accuracy কম", "multi-hop weak"।
- **Safety:** threat model, red-team findings, guardrails, policy engine।
- **Data:** training data (provider?), user data handling, retention, deletion।
- **Governance:** owner, approval, review cycle।
- **Version/change log:** major changes (prompt/model v1→v2)।
**Stage 13 exit checklist: *"Wrote a system card for one agent"*** — সরাসরি।
```markdown
# docs/system_card_personal_knowledge_agent.md

# System Card — Secure Personal Knowledge Agent (v1.0)
**Date:** 2026-12-18
**Owner:** [Technical owner] / [Business owner]
**Registry ID:** uc-2026-001
**Risk tier:** EU AI Act limited risk (chatbot); internal: medium

## 1. Intended use
Personal Q&A over uploaded documents; conversational memory; safe tool use.
**Not for:** medical/legal advice, cross-user data access, external email out.

## 2. Architecture
- LLM: GPT-4o-mini (pinned 2024-07-18) + LangGraph agent
- RAG: ChromaDB + BM25 hybrid + cross-encoder rerank
- Memory: KV + vector + graph
- Tools: MCP Notes server (allowlist, path sandbox, approval, audit)
- Infra: FastAPI, PostgreSQL, Redis, RQ worker, Docker compose

## 3. Model details
- Provider: OpenAI
- Model: gpt-4o-mini-2024-07-18 (pinned)
- Embedding: text-embedding-3-small
- Reranker: Cohere rerank-multilingual-v3.0
- Temperature: 0 (rag answer), 0.2 (chat)

## 4. Performance (W17 eval, 100+ golden set)
- Task success rate: 0.84
- pass@5: 0.96 | pass^5: 0.71
- recall@5: 0.78 | MRR: 0.71
- Faithfulness (Ragas): 0.82
- Cost per successful task: $0.045
- p95 latency: 4.2s

## 5. Limitations
- Multi-hop questions (GraphRAG demo-only)
- Non-English accuracy gap: BN 71% vs EN 89% (bias signal — documented)
- Hierarchical multi-agent: depth 2 only
- No voice/browser agents

## 6. Safety
- Threat model (W18): OWASP 10 + STRIDE
- Red-team (W18): 50+ injection probes — findings fixed
- Guardrails: Llama Guard input, PII redaction, output validation
- Policy: OPA outside prompt (allowlist/denylist)
- Approval: write actions via interrupt; timeout fail-closed
- Audit: append-only log; PII/secret absent

## 7. Data
- Training data: OpenAI pretrained — no fine-tuning
- User data: docs, memory — stored in customer's Postgres/ChromaDB
- Retention: user-controlled; "forget" end-to-end
- Cross-border: user data stays in-region (per deployment)
- PII: redacted from logs; stored encrypted at rest

## 8. Governance
- Approval: [date], [approvers]
- Review cycle: quarterly
- Linked docs: threat model, eval report, DPIA, runbooks

## 9. Change log
- 2026-12-18: v1.0 — initial
```

**কেন:** ID Stage 13: **"Operating model: Model and system cards"** — সরাসরি; Stage 13 exit checklist — *"Wrote a system card for one agent"*; EU AI Act high-risk-এ mandatory technical documentation (system card-এর part)।

**যাচাই:** system card — ৯ section (intended use, architecture, model, performance, limitations, safety, data, governance, change log); limitation honest — "BN vs EN gap"।

**সোর্স:** [ID Stage 13 — "Operating model: Model and system cards"] + [ID Stage 13 exit checklist] + [W17/W18 পুনঃপ্রয়োগ]

---

### ৪.৪ Audit Trails + Incident Reporting

**কী শিখবেন:** **Audit trails** (W18 পুনঃপ্রয়োগ — W19 compliance view) + **incident reporting**:
- **Audit trail (W18 পুনঃপ্রয়োগ):** every action — who/what/when; append-only; retention policy (২–৭ বছর, regulation-ভেদে); PII/secret absent।
- **Incident categories:** security (inj, breach), safety (harmful output), quality (regression), cost (spike), availability (outage)।
- **Incident process:**
  - **Detect:** alert (W17 পুনঃপ্রয়োগ) / user report।
  - **Contain:** feature flag off (W17 পুনঃপ্রয়োগ); revoke token (W18 পুনঃপ্রয়োগ)।
  - **Notify:** internal (security/DPO/legal); external (DPDP Board/GDPR authority — 72h if breach)।
  - **Postmortem:** root cause, timeline, corrective action (W17 runbook পুনঃপ্রয়োগ)।
  - **Re-approval:** corrective action verified (গুচ্ছ ৪.২)।
- **Reporting formats:** internal incident report; regulator report (DPDP/GDPR); customer notice।
```python
# governance/incidents.py
from pydantic import BaseModel

class Incident(BaseModel):
    incident_id: str
    timestamp: str
    category: str              # "security"|"safety"|"quality"|"cost"|"availability"
    severity: str              # "sev1"|"sev2"|"sev3"|"sev4"
    detected_by: str           # "alert"|"user_report"|"eval"|"audit"
    description: str
    affected_users: list[str]
    affected_data_classes: list[str]     # PII, PHI, financial
    containment_actions: list[str]
    notification_required: bool
    notify_to: list[str]                 # "dpo"|"legal"|"regulator"|"users"
    deadline: str | None                 # 72h for GDPR
    root_cause: str | None
    corrective_actions: list[str]
    postmortem_link: str | None
    status: str                # "open"|"contained"|"resolved"
```
**কেন:** ID Stage 13: **"Operating model: Audit trails and incident reporting"** — সরাসরি; W17-এর runbooks (পুনঃপ্রয়োগ); W18-এর audit (পুনঃপ্রয়োগ); DPDP/GDPR breach notification (গুচ্ছ ১.২ পুনঃপ্রয়োগ)।

**যাচাই:** audit trail — retention policy + query; incident record — ৫ category, severity, notification, postmortem, corrective action।

**সোর্স:** [ID Stage 13 — "Operating model: Audit trails and incident reporting"] + [W17/W18 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৫ — Cost Economics (Cost per Successful Task + Cutting Cost)

### ৫.১ Cost per Successful Task (the number that matters)

**কী শিখবেন:** W17-এ first metric — এখন **full economics**:
- **Cost per successful task** = (model + tool + retrieval + compute + human review) ÷ (successful task count)।
- **উদাহরণ:**
  - ১০০ task → ৮৪ success
  - Model cost: $3.00
  - Embedding + rerank: $0.80
  - Human review (escalation ৫%): $1.50
  - Infra (amortized): $0.50
  - **Total:** $5.80 → **$0.069 per successful task** ($0.058 per call নয়)
- **কেন per-call নয়:** fail-এর cost-ও ধরা পড়ে (wasted LLM calls); success rate কমলে "cost per successful task" বাড়ে — real economics।
- **Breakdown:** per component; per task type; per user segment।
- **Benchmark:** against value — "$0.07 per task, user time saved = $0.50 → worthwhile"।
```python
def cost_per_successful_task_full(runs: list[dict], overhead: dict) -> dict:
    total = sum(r["model_cost"] + r.get("rerank_cost", 0) + r.get("human_review_cost", 0)
                for r in runs) + overhead.get("infra_amortized", 0)
    n_success = sum(1 for r in runs if r["success"])
    return {
        "total_cost": total,
        "successful_tasks": n_success,
        "total_tasks": len(runs),
        "cost_per_successful_task": total / n_success if n_success else None,
        "cost_per_call": total / len(runs),
        "success_rate": n_success / len(runs),
        "breakdown": {
            "model": sum(r["model_cost"] for r in runs),
            "rerank": sum(r.get("rerank_cost", 0) for r in runs),
            "human_review": sum(r.get("human_review_cost", 0) for r in runs),
            "infra": overhead.get("infra_amortized", 0),
        },
    }
```
**কেন:** ID Stage 14: **"Cost per successful task: The number that matters"** — সরাসরি; W17-এর cost metric (পুনঃপ্রয়োগ); W17-এর cost dashboard (পুনঃপ্রয়োগ)।

**যাচাই:** ১০০ task — cost per successful task ($0.069?); breakdown — কোন component সবচেয়ে দামি? "human review" — escalation-এ কত খরচ?

**সোর্স:** [ID Stage 14 — "Cost per successful task"] + [W17 পুনঃপ্রয়োগ]

---

### ৫.২ Model Routing (cheap models for easy work)

**কী শিখবেন:** **Model routing** = easy task → cheap model; hard task → expensive model:
- **Routing logic:** classify task complexity (LLM classifier — W12 routing পুনঃপ্রয়োগ)।
  - Simple Q&A → `gpt-4o-mini` ($0.15/1M input)
  - Complex reasoning → `gpt-4o` ($2.50/1M)
  - Classification/extraction → `gpt-4o-mini` (temperature 0)
  - Long-context → specific model
- **Cost savings example:** ৭০% easy × $0.0001 + ৩০% hard × $0.002 = $0.00067/call → vs সব hard $0.002 → ৬৬% savings।
- **Quality check:** routing classification accuracy (মিস route হলে quality drop); eval by tier (easy tier pass rate, hard tier pass rate)।
```python
# cost/routing.py
ROUTE_TO_MODEL = {
    "simple": "gpt-4o-mini-2024-07-18",      # cheap
    "complex": "gpt-4o-2024-08-06",          # expensive
    "reasoning": "o1-mini-2024-09-12",       # reasoning model
    "embedding": "text-embedding-3-small",   # cheap embedding
}

def classify_complexity(question: str) -> str:
    """LLM classifier — W12 routing পুনঃপ্রয়োগ."""
    raw = call_llm([
        {"role": "system", "content":
         "Classify task complexity: 'simple' (factual lookup, short answer), "
         "'complex' (multi-step, reasoning, long context), "
         "'reasoning' (math/logic, code). Return one word."},
        {"role": "user", "content": question},
    ], model="gpt-4o-mini-2024-07-18", temperature=0)
    return raw.strip().lower()

def route_and_call(question: str, messages: list[dict]) -> dict:
    complexity = classify_complexity(question)
    model = ROUTE_TO_MODEL.get(complexity, ROUTE_TO_MODEL["simple"])
    resp = call_llm_pinned(model=model, messages=messages)
    return {"model": model, "complexity": complexity, "response": resp}
```
**কেন:** ID Stage 14: **"Cutting cost: Model routing: cheap models for easy work"** — সরাসরি; W4-এর model landscape (পুনঃপ্রয়োগ); W17-এর cost dashboard।

**যাচাই:** ১০০ task — routing distribution (৭০% simple, ৩০% complex); cost vs সব-one-model; quality check (tier-wise pass rate)।

**সোর্স:** [ID Stage 14 — "Cutting cost: Model routing"] + [W4/W12 পুনঃপ্রয়োগ]

---

### ৫.৩ Prompt Caching

**কী শিখবেন:** **Prompt caching** — একই prefix (system prompt + tools + retrieved context) বারবার — **provider-এ cache** → সস্তা:
- **কীভাবে কাজ করে:** OpenAI/Anthropic/Gemini — cache-enabled prefix; repeat call-এ cached portion-এর দাম কম (৯০% পর্যন্ত সস্তা)।
- **Cache-friendly design:**
  - **Static parts first:** system prompt, tools definition — একেবারে শুরুতে (constant)।
  - **Dynamic parts last:** user query।
  - **Minimum length:** typically ১০২৪+ tokens — ছোট prompt-এ cache হয় না।
- **কীভাবে মাপবেন:** response usage-এ `cached_tokens` field; cost savings = cached × (normal - cached price)।
```python
# cost/caching.py
# Anthropic-style prompt caching (explicit)
def call_with_cache(system: str, documents: list[str], user_query: str):
    """Static prefix cached — dynamic user query at end."""
    messages = [{
        "role": "user",
        "content": [
            {"type": "text", "text": system,
             "cache_control": {"type": "ephemeral"}},        # cache system
            {"type": "text", "text": "\n\n".join(documents),
             "cache_control": {"type": "ephemeral"}},        # cache docs (if constant per session)
            {"type": "text", "text": user_query},            # dynamic — not cached
        ],
    }]
    resp = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        messages=messages,
        max_tokens=1024,
    )
    # usage: input_tokens, cache_creation_input_tokens, cache_read_input_tokens
    return resp

# cost savings
def cached_cost(usage: dict) -> float:
    """cost = regular_in × price + cache_write × 1.25×price + cache_read × 0.1×price"""
    in_price = 3.0 / 1_000_000
    return (usage["input_tokens"] * in_price +
            usage.get("cache_creation_input_tokens", 0) * in_price * 1.25 +
            usage.get("cache_read_input_tokens", 0) * in_price * 0.1)
```
**কেন:** ID Stage 14: **"Cutting cost: Prompt caching"** — সরাসরি; W17-এর cost dashboard; OpenAI/Anthropic-এ caching।

**যাচাই:** ১০০ call — cached portion (system+docs); savings ($ cost compare); "cache hit" rate।

**সোর্স:** [ID Stage 14 — "Cutting cost: Prompt caching"] + [W17 পুনঃপ্রয়োগ]

---

### ৫.৪ Batch APIs

**কী শিখবেন:** **Batch API** = asynchronous bulk processing — ৫০% discount, ২৪h completion:
- **কীভাবে:** OpenAI Batch API (24h), Anthropic Message Batches — job submit → poll → results।
- **কখন:** offline processing (eval, bulk ingestion, nightly classification) — latency-sensitive নয়।
- **Limit:** real-time user request-এ batch নয় — user wait করে না।
- **কীভাবে integration:** worker (W8 পুনঃপ্রয়োগ) — batch job submit → result DB।
```python
# cost/batch.py — OpenAI Batch API (illustrative)
import json

def submit_batch(inputs: list[dict], output_path: str) -> str:
    """inputs = [{"custom_id": "req-1", "prompt": "..."}] → 24h batch."""
    lines = []
    for i, inp in enumerate(inputs):
        lines.append(json.dumps({
            "custom_id": inp["custom_id"],
            "method": "POST",
            "url": "/v1/chat/completions",
            "body": {
                "model": "gpt-4o-mini",
                "messages": [{"role": "user", "content": inp["prompt"]}],
                "temperature": 0,
            },
        }))
    with open(output_path, "w") as f:
        f.write("\n".join(lines))
    # upload + submit
    batch = client.batches.create(
        input_file_id=client.files.create(file=open(output_path, "rb"),
                                           purpose="batch").id,
        endpoint="/v1/chat/completions",
        completion_window="24h",
    )
    return batch.id

def fetch_batch(batch_id: str) -> list[dict]:
    batch = client.batches.retrieve(batch_id)
    if batch.status == "completed":
        content = client.files.content(batch.output_file_id)
        return [json.loads(line) for line in content.text.splitlines()]
    return []
```
**কেন:** ID Stage 14: **"Cutting cost: Batch APIs"** — সরাসরি; W8-এর worker/batch (পুনঃপ্রয়োগ); W17-এর eval — nightly real-LLM eval (batch-এ সস্তা)।

**যাচাই:** batch-এ ১০০ eval চালান — ৫০% সস্তা; worker-এ batch submit → poll → results।

**সোর্স:** [ID Stage 14 — "Cutting cost: Batch APIs"] + [W8/W17 পুনঃপ্রয়োগ]

---

### ৫.৫ Budgets, Quotas, Chargeback

**কী শিখবেন:** **Budget/quota** = প্রতিটা user/team/tenant-এর limit:
- **Per-user daily budget:** $0.10/day — rate limit (W8 পুনঃপ্রয়োগ)।
- **Per-team monthly quota:** $500/month — DB count।
- **Chargeback:** cost per team/customer — internal invoice — "আপনার team $500 খরচ করেছে"।
- **Hard stop vs soft alert:**
  - ৮০% — alert
  - ৯০% — warning + throttle
  - ১০০% — hard stop (fail-closed — W15 পুনঃপ্রয়োগ)
- **"Why this matters":** multi-tenant enterprise — cost accountability; "denial of wallet" (W18 পুনঃপ্রয়োগ)।
```python
# cost/budgets.py
from datetime import datetime, timedelta

BUDGETS = {
    "per_user_daily_usd": 0.10,
    "per_team_monthly_usd": 500.0,
    "per_tenant_monthly_usd": 5000.0,
}

def check_budget(user_id: str, team_id: str, tenant_id: str, estimated_cost: float) -> dict:
    # user daily
    user_cost = redis.get(f"budget:user:{user_id}:{today()}") or 0.0
    user_cost = float(user_cost)
    if user_cost + estimated_cost > BUDGETS["per_user_daily_usd"]:
        return {"allow": False, "reason": "user daily budget exceeded",
                "current": user_cost, "limit": BUDGETS["per_user_daily_usd"]}
    # team monthly
    team_cost = db.get_team_monthly_cost(team_id, month=this_month())
    if team_cost + estimated_cost > BUDGETS["per_team_monthly_usd"]:
        return {"allow": False, "reason": "team monthly budget exceeded"}
    # tenant monthly
    tenant_cost = db.get_tenant_monthly_cost(tenant_id, month=this_month())
    if tenant_cost + estimated_cost > BUDGETS["per_tenant_monthly_usd"]:
        return {"allow": False, "reason": "tenant monthly budget exceeded"}
    return {"allow": True}

def record_cost(user_id: str, team_id: str, tenant_id: str, cost: float):
    # user daily (Redis)
    redis.incrbyfloat(f"budget:user:{user_id}:{today()}", cost)
    redis.expire(f"budget:user:{user_id}:{today()}", 86400 * 2)
    # team monthly (DB)
    db.add_cost(team_id=team_id, tenant_id=tenant_id, cost=cost,
                month=this_month(), ts=now())

# chargeback report
def monthly_chargeback(tenant_id: str, month: str) -> dict:
    return {
        "tenant_id": tenant_id,
        "month": month,
        "total_cost": db.get_tenant_monthly_cost(tenant_id, month),
        "by_team": db.get_team_costs(tenant_id, month),
        "by_user": db.get_user_costs(tenant_id, month),
    }
```
**কেন:** ID Stage 14: **"Cutting cost: Budgets and quotas per customer; chargeback"** — সরাসরি; W8-এর Redis (পুনঃপ্রয়োগ); W17-এর cost dashboard (পুনঃপ্রয়োগ); W18-এর denial of wallet (পুনঃপ্রয়োগ)।

**যাচাই:** ১০০ user × $0.05 = $5 — daily budget hit? ৮০% alert? ১০০% hard stop? chargeback report — per team/month।

**সোর্স:** [ID Stage 14 — "Cutting cost: Budgets and quotas per customer; chargeback"] + [W8/W17/W18 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৬ — Reliability (SLOs, Fallbacks, Circuit Breakers, Graceful Degradation)

### ৬.১ Service Level Objectives (SLOs)

**কী শিখবেন:** **SLO** = measurable reliability target:
- **SLI (indicator):** what you measure — availability, latency, task success rate।
- **SLO (objective):** target — "৯৯.৫% availability", "p95 latency < 3s", "task success rate > ৮৫%"।
- **SLA (agreement):** contractual — external commitment; violate-এ penalty।
- **Error budget:** ১০০% - SLO = allowed failure — "মাসে ২২ মিনিট downtime" (৯৯.৯% = ৪৩ মিনিট)।
**SLOs for agent:**
```yaml
# slos.yaml
slos:
  - name: availability
    sli: "successful requests / total requests (5xx & timeout excluded)"
    target: 99.5%
    window: 30d
  - name: latency_p95
    sli: "p95 end-to-end latency"
    target: "< 3000ms"
    window: 7d
  - name: task_success_rate
    sli: "passed eval (thumbs up, no escalation, valid output) / total"
    target: 85%
    window: 7d
  - name: cost_per_successful_task
    sli: "total cost / successful tasks"
    target: "< $0.10"
    window: 7d
  - name: error_rate
    sli: "5xx / total"
    target: "< 1%"
    window: 1h
```
**কীভাবে মাপবেন:** W17-এর dashboards + alerts; error budget burn rate — "মাসের error budget ৫০% শেষ — থামো, fix করো"।

**কেন:** ID Stage 14: **"Reliability: Service level objectives: availability, latency, task success"** — সরাসরি; Stage 14 exit checklist — *"SLO document"*; W17-এর dashboard/alert (পুনঃপ্রয়োগ)।

**যাচাই:** ৫ SLO — SLI + target + window; error budget ৩০ দিন; "৯৯.৯% = ৪৩ মিনিট/মাস" — হিসাব।

**সোর্স:** [ID Stage 14 — "Reliability: SLOs"] + [ID Stage 14 exit checklist] + [W17 পুনঃপ্রয়োগ]

---

### ৬.২ Fallback Providers + Circuit Breakers

**কী শিখবেন:** **Fallback** = primary fail → secondary (W4/W14 পুনঃপ্রয়োগ — model gateway):
- **Model fallback:** GPT-4o → Claude → Gemini (LiteLLM/OpenRouter — W4 পুনঃপ্রয়োগ)।
- **Provider fallback:** OpenAI down → Anthropic; region-failover।
- **Data source fallback:** ChromaDB down → BM25-only (W10 পুনঃপ্রয়োগ)।
- **Circuit breaker:** consecutive fail → stop trying primary (circuit open) → fallback → periodic check (half-open) → closed।
```python
# reliability/circuit_breaker.py
import time

class CircuitBreaker:
    def __init__(self, failure_threshold=5, recovery_timeout=60, name="default"):
        self.name = name
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.failures = 0
        self.state = "closed"   # closed (normal), open (fail fast), half_open (testing)
        self.opened_at = None

    def call(self, primary_fn, fallback_fn, *args, **kwargs):
        if self.state == "open":
            if time.time() - self.opened_at > self.recovery_timeout:
                self.state = "half_open"
            else:
                return fallback_fn(*args, **kwargs)     # fail fast — try fallback

        try:
            result = primary_fn(*args, **kwargs)
            if self.state == "half_open":
                self.state = "closed"
                self.failures = 0
            return result
        except Exception as e:
            self.failures += 1
            if self.failures >= self.failure_threshold:
                self.state = "open"
                self.opened_at = time.time()
                log_event({"event": "circuit_opened", "name": self.name})
            return fallback_fn(*args, **kwargs)

# usage — LLM call with fallback
openai_breaker = CircuitBreaker(failure_threshold=5, recovery_timeout=60, name="openai")

def call_llm_reliable(messages):
    return openai_breaker.call(
        primary_fn=lambda: call_llm_pinned("gpt-4o-mini", messages),
        fallback_fn=lambda: call_llm_pinned("claude-haiku", messages),
        messages=messages,  # forwarded (unused in this example — fix signature)
    )
```
**কেন:** ID Stage 14: **"Reliability: Fallback providers and circuit breakers"** — সরাসরি; Stage 14 exit checklist — *"Demo of failover to a second model provider"*; W4-এর model gateway (LiteLLM — পুনঃপ্রয়োগ); W17-এর provider outage runbook।

**যাচাই:** mock OpenAI down → Claude fallback; circuit open → fail-fast (নইলে ৫ সেকেন্ড অপেক্ষা); ৫ fail → open; ৬০s পর half-open।

**সোর্স:** [ID Stage 14 — "Reliability: Fallbacks and circuit breakers"] + [ID Stage 14 exit checklist] + [W4/W17 পুনঃপ্রয়োগ]

---

### ৬.৩ Graceful Degradation

**কী শিখবেন:** **Graceful degradation** = degraded mode-এ কাজ চালানো — "সব কাজ করে" নয়, "কিছু কাজ করে":
- **Model down → smaller model:** GPT-4o down → gpt-4o-mini (কম quality, কাজ চলে)।
- **Rerank down → no rerank:** cross-encoder down → hybrid only (কম precision)।
- **Vector DB down → BM25 only:** ChromaDB down → keyword search (কম recall)।
- **LLM API down → cached answer:** "এই প্রশ্নের cache আছে" → return cached; "fresh answer unavailable"।
- **Slow → shorter answer:** p95 latency চাপে → max_tokens কম।
- **Payment/refund down → queue/retry:** write tool down → queue (W8 পুনঃপ্রয়োগ) + notify user।
**কীভাবে:**
```python
# reliability/degrade.py
from enum import Enum

class HealthState(str, Enum):
    HEALTHY = "healthy"
    DEGRADED = "degraded"
    CRITICAL = "critical"

def get_health() -> HealthState:
    if not chroma_healthy() and not llm_primary_healthy():
        return HealthState.CRITICAL
    if not rerank_healthy() or not llm_primary_healthy():
        return HealthState.DEGRADED
    return HealthState.HEALTHY

def rag_answer_with_degradation(question: str, user: dict) -> dict:
    state = get_health()
    if state == HealthState.CRITICAL:
        return {"answer": "সিস্টেম সাময়িকভাবে অনুপলব্ধ। পরে চেষ্টা করুন।",
                "degraded": True, "state": "critical"}
    # degraded — no rerank
    if not rerank_healthy():
        results = hybrid_search(question, top_k=5)          # W10 পুনঃপ্রয়োগ
        return {"answer": generate_answer(question, results),
                "degraded": True, "state": "degraded", "reason": "rerank down"}
    # healthy — full pipeline
    results = full_rag(question)
    return {"answer": generate_answer(question, results),
            "degraded": False, "state": "healthy"}
```
**কেন:** ID Stage 14: **"Reliability: Graceful degradation"** — সরাসরি; Stage 14-এর SLO — degrade করলে SLO ভাঙে না (কম quality, still up)।

**যাচাই:** rerank mock down → degraded answer; ChromaDB down → BM25-only; all down → user-friendly "অনুপলব্ধ" message; health dashboard।

**সোর্স:** [ID Stage 14 — "Reliability: Graceful degradation"] + [W10/W17 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৭ — Capacity Planning

### ৭.১ Forecasting Tokens & GPU Needs

**কী শিখবেন:** **Capacity planning** = ভবিষ্যতের demand — "৬ মাসে কত GPU/token/DB?":
- **Inputs:**
  - Current user count + growth rate
  - Average tokens per request (W3/W17 পুনঃপ্রয়োগ)
  - Requests per user per day
  - LLM model (provider limits — TPM/RPM)
  - On-prem model? GPU VRAM (W20-এর "GPU sizing sheet" precursor — ১২০ দিনের প্ল্যানে W20)
- **Calculation:**
  - **Tokens/day** = users × requests/user × tokens/request
  - **Cost/month** = tokens/day × 30 × price
  - **GPU needed** = tokens/sec ÷ throughput per GPU
  - **Buffer:** ২× (peak + growth)
- **Cloud vs on-prem break-even:** cloud cost vs GPU capex + ops।
```python
# capacity/forecast.py
def forecast(current_users: int, growth_rate_monthly: float, months: int = 6,
             tokens_per_request: int = 3000,
             requests_per_user_day: float = 5,
             price_per_1m_tokens: float = 2.50) -> list[dict]:
    """6-month forecast."""
    results = []
    users = current_users
    for m in range(1, months + 1):
        users = int(users * (1 + growth_rate_monthly))
        tokens_month = users * requests_per_user_day * tokens_per_request * 30
        cost = (tokens_month / 1_000_000) * price_per_1m_tokens
        results.append({
            "month": m,
            "users": users,
            "tokens_millions": tokens_month / 1_000_000,
            "cost_usd": cost,
        })
    return results

# example — ১০০০ users, ২০% monthly growth, ৬ মাস
forecast(1000, 0.2, 6)
# month 6: ~3000 users, ~1.35B tokens/month, ~$3375/month
```
**কেন:** ID Stage 14: **"Capacity planning: Forecasting tokens and GPU needs"** — সরাসরি; W3-এর token (পুনঃপ্রয়োগ); W17-এর cost dashboard; 120D W20-এর "GPU sizing sheet" precursor।

**যাচাই:** ৬ মাস forecast — users, tokens, cost; "GPU needed?" (on-prem — W20-এ গভীরে); "break-even cloud vs on-prem?"।

**সোর্স:** [ID Stage 14 — "Capacity planning: Forecasting tokens and GPU needs"] + [W3/W17 পুনঃপ্রয়োগ]

---

## সপ্তাহ ১৯-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **Governance + Cost + Reliability Hardening of Capstone** — Stage 13 + Stage 14। ১২০ দিনের প্ল্যানের W19 = ৫টা eval + governance pack।

**কাঠামো:**
```
week19-governance-cost-reliability/
├── governance/
│   ├── eu_ai_act_classification.md    # ৩ use case classify (গুচ্ছ ১.১)
│   ├── nist_ai_rmf_mapping.md         # ৪ function (গুচ্ছ ২.১)
│   ├── iso_42001_mapping.md           # ৭ clause (গুচ্ছ ২.২)
│   ├── use_case_registry.json         # ৫ use case (গুচ্ছ ৪.১)
│   ├── approval_gate_checklist.md     # ১৪ item + ৫ sign-off (গুচ্ছ ৪.২)
│   ├── system_card.md                 # ৯ section (গুচ্ছ ৪.৩)
│   ├── audit_retention_policy.md      # retention ২/৫/৭ বছর
│   ├── incident_reporting.md          # ৫ category + process (গুচ্ছ ৪.৪)
│   ├── bias_testing.py                # disaggregated + counterfactual (গুচ্ছ ৩.১)
│   ├── ai_disclosure.md               # UI/API disclosure (গুচ্ছ ৩.২)
│   ├── explainability.py              # /explain endpoint (গুচ্ছ ৩.৩)
│   └── privacy/
│       ├── dpdp_gdpr_mapping.md       # W13 forget + data export + PII
│       ├── data_export.py
│       └── forget.py
├── cost/
│   ├── cost_per_successful_task.py    # গুচ্ছ ৫.১
│   ├── model_routing.py               # cheap/expensive tier (গুচ্ছ ৫.২)
│   ├── prompt_caching.py              # static prefix cache (গুচ্ছ ৫.৩)
│   ├── batch_api.py                   # offline bulk (গুচ্ছ ৫.৪)
│   ├── budgets.py                     # per-user/team/tenant (গুচ্ছ ৫.৫)
│   ├── chargeback.py                  # monthly report
│   └── cost_model.md                  # ৩ scenario (Stage 14 exit: cost model)
├── reliability/
│   ├── slos.yaml                      # ৫ SLO (গুচ্ছ ৬.১)
│   ├── circuit_breaker.py             # open/half-open/closed (গুচ্ছ ৬.২)
│   ├── fallback.py                    # OpenAI → Claude (গুচ্ছ ৬.২)
│   ├── graceful_degradation.py        # degraded mode (গুচ্ছ ৬.৩)
│   ├── slo_document.md                # Stage 14 exit: SLO doc
│   └── failover_demo.py               # Stage 14 exit: failover demo
├── capacity/
│   ├── forecast.py                    # ৬ মাস forecast (গুচ্ছ ৭.১)
│   └── capacity_plan.md
├── tests/
│   ├── test_bias.py                   # disaggregated eval (BN vs EN)
│   ├── test_explainability.py         # /explain endpoint
│   ├── test_privacy.py                # data export + forget
│   ├── test_cost.py                   # cost per successful task حساب
│   ├── test_routing.py                # model routing
│   ├── test_caching.py                # prompt cache hit
│   ├── test_budgets.py                # per-user/team/tenant hard stop
│   ├── test_circuit_breaker.py        # open → fallback → half-open
│   ├── test_fallback.py               # OpenAI down → Claude
│   ├── test_degradation.py            # rerank down → degraded answer
│   └── test_capacity.py               # forecast calculation
├── docs/
│   ├── governance-cost-architecture.mmd
│   └── adr/
│       ├── adr-001-eu-ai-act-limited-risk-disclosure.md
│       ├── adr-002-model-routing-cost-savings.md
│       ├── adr-003-slo-error-budget.md
│       └── adr-004-graceful-degradation.md
├── metrics.md                         # final cost/SLO numbers
├── demo.md
├── bugs.md
├── README.md
├── requirements.txt
├── .env.example
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **InterviewDuniya Stage 13 exit checklist — সব ৪টা টিক:**
   - *"Classified 3 use cases under EU AI Act risk tiers"* ✓ (`eu_ai_act_classification.md` + ৫ registry)
   - *"Wrote a system card for one agent"* ✓ (`system_card.md` — ৯ section)
   - *"Data-flow and privacy impact document"* ✓ (`dpdp_gdpr_mapping.md` + threat model W18)
   - *"Governance checklist with risk tiers"* ✓ (`approval_gate_checklist.md`)
2. **InterviewDuniya Stage 14 exit checklist — সব ৪টা টিক:**
   - *"Cost model with three scenarios"* ✓ (`cost_model.md` — conservative/expected/optimistic)
   - *"Cut cost by 30%+ using routing and caching, with evals proving quality held"* ✓ (`model_routing.py` + `prompt_caching.py` + eval regression proof)
   - *"SLO document"* ✓ (`slos.yaml` + `slo_document.md`)
   - *"Demo of failover to a second model provider"* ✓ (`failover_demo.py` + `test_fallback`)
3. **120D Day 29/43 "Optimization ও Reliability"** — `cost/` + `reliability/`।
4. **120D-র "Governance pack for case study 8 (insurance claims)"** — W20+ (case study 8 — W19-এর governance framework-এ)।
5. **Demo:** EU classification → system card → bias test → cost per successful task → routing savings ৩০% → circuit breaker failover → graceful degradation → ৫ মিনিট।

**বোনাস (ঐচ্ছিক):**
- **DPIA (Data Protection Impact Assessment)** — `governance/dpia.md` — GDPR Article 35-এর জন্য।
- **Data flow diagram** — Mermaid — user → app → LLM → DB → logs (W18 পুনঃপ্রয়োগ)।
- **Monthly chargeback demo** — ৩ team-এ $৫০০/$৩০০/$২০০।

---

## ৫টা রিচুয়াল — সপ্তাহ ১৯-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `week19-governance-cost-reliability/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 19: Stage 13 governance (EU AI Act classification, NIST RMF, ISO 42001, use-case registry, system card, DPDP/GDPR, bias testing, disclosure, explainability) + Stage 14 cost/reliability (cost per successful task, routing/caching 30%+ savings, SLOs, circuit breaker, failover, graceful degradation, capacity planning)"।
- `week01`–`week18` অক্ষত।
- README-এ **Mermaid diagram**: `use-case registry → risk tier → approval gate → system card; cost model → model routing + caching → savings; SLOs → circuit breaker → fallback; audit → incident reporting`।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই cost/reliability-র বাস্তব ফাঁদ):**
1. **Cost per successful task-এ fail cost বাদ:** `total_cost = sum(r["cost"] for r in runs if r["success"])` — fail-এর cost ignore → "$0.045 per successful task" (ভুল — আসল $0.069)। Fail-এর cost ধরে cost per call ($0.058) দেখুন — cost per successful task ($0.069) higher। "Success rate কমলে cost বাড়ে" — intuition।
2. **Circuit breaker-এ recovery_timeout বাদ:** `state="open"` → চিরকাল fail-fast; half-open-এ না ফিরে primary recover হলেও try করে না — fallback চিরকাল। `if time.time() - opened_at > recovery_timeout: half_open` — fix।

`bugs.md`:
```
## Bug 33 — [তারিখ]
কী ভেঙেছিল: cost_per_successful_task শুধু success runs-এর cost নিচ্ছিল
কীভাবে ধরলাম: test_cost — ১০০ task, ৮০ success, মোট cost $5.80 → expected $0.0725, actual $0.058
কীভাবে ঠিক করলাম: total_cost = sum(সব runs); divide by n_success
শিক্ষা: cost per successful task = (fail + success costs) ÷ success count — fail-এর cost ভুলে গেলে economics overstate

## Bug 34 — [তারিখ]
কী ভেঙেছিল: circuit breaker recovery_timeout check বাদ — open state চিরকাল
কীভাবে ধরলাম: test_circuit_breaker — primary recovered, কিন্তু breaker half-open-এ ফিরল না; fallback চিরকাল
কীভাবে ঠিক করলাম: `if time.time() - opened_at > recovery_timeout: state = "half_open"`
শিক্ষা: circuit breaker open→half-open→closed cycle; recovery_timeout না থাকলে permanent degrade
```

**বাইসাপ্তাহিক:** EU AI Act official summary (আর্টিকেল ৬ + Annex III — high-risk) + NIST AI RMF 1.0 (GOVERN/MAP/MEASURE/MANAGE) + Anthropic/OpenAI cost optimization blog।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**official চলছে**)
- **Cost:** ১০০ task — baseline (all expensive model) vs routing (৭০% simple) — cost savings %, quality delta (eval); caching — hit rate, savings।
- **Budget:** ১০ user × $0.05 = $5 — per-user daily budget hit; ৮০%/৯০%/১০০% alert/throttle/stop।
- **Circuit breaker:** ১০০ call — primary fail → fallback rate; breaker open → fail-fast latency vs wait।
- **Capacity:** forecast ৬ মাস — ১০০০ users, ২০% growth → users/tokens/cost; comparison ২০% vs ৫% growth।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**সতেরো নম্বর cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "Governance completeness (EU AI Act classify + NIST RMF mapping + ISO 42001 + use-case registry + system card + bias testing + disclosure + explainability + DPDP/GDPR), cost correctness (cost per successful task includes fail cost; routing savings measurable; caching hit rate; budgets hard-stop), reliability (SLOs ৫; circuit breaker open→half-open→closed; fallback OpenAI→Claude demo works; graceful degradation per component), capacity (forecast calculation), tests — এই ৫-এ `week19-governance-cost-reliability/` review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (EU AI Act/cost optimization/SLO নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + ২-মিনিটের demo video (বাধ্যতামূলক)
`demo.md` (৩–৫ লাইন):
```
# Week 19 — Governance + Cost + Reliability (Stage 13 + 14 — Level 3 COMPLETE)
কী করে: EU AI Act classification (৫ use case); NIST AI RMF mapping (৪ function); ISO 42001 (৭ clause); use-case registry; approval gate checklist; system card; DPDP/GDPR (data export + forget); bias testing (BN vs EN gap 18% detected); AI disclosure; explainability (/explain); cost per successful task ($0.069); model routing (৩০%+ savings with eval proving quality held); prompt caching; budgets (per-user/team/tenant); SLOs (৫); circuit breaker (OpenAI → Claude failover); graceful degradation; capacity plan
কীভাবে চালাবে: cat governance/system_card.md ; python -m cost.cost_per_successful_task ; python -m reliability.failover_demo ; python -m cost.model_routing ; pytest tests/
কী ভাঙা: EU AI Act/DPDP/GDPR/GDPR-legal advice নয় — lawyer consultation required; ISO 42001 certification — mapping only, not certified audit; chargeback — demo-level (production finance system integration নেই)
পরের ধাপ: Week 20 — Level 4 begins: Architecture thinking (NFRs, ADRs, C4 diagrams, reference architecture, enterprise integration, platform design, business case/ROI, leadership)
```
**২ মিনিটের demo video:** EU AI Act classification table → system card (performance numbers) → bias test (BN vs EN gap) → cost per successful task ($0.069) → routing ৩০% savings → circuit breaker failover (OpenAI down → Claude) → graceful degradation।

---

## সপ্তাহ ১৯-এর exit gate

সপ্তাহ ২০-এ (Level 4: Architecture) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. EU AI Act — ৪ risk tier; আপনার agent কোন tier, কেন? High-risk requirements?
2. DPDP vs GDPR — ৩টা মিল, ৩টা পার্থক্য?
3. Sector rules — RBI/SEBI/HIPAA — ১টা rule → ১টা design implication?
4. NIST AI RMF — ৪ function (GOVERN/MAP/MEASURE/MANAGE); GenAI Profile-এর ৩টা risk?
5. ISO 42001 — ৭ clause; Annex A controls?
6. Bias testing — disaggregated eval; counterfactual test; BN vs EN gap — কোনটা signal?
7. AI disclosure — EU AI Act limited risk; কোথায় disclose (UI/API)?
8. Explainability — citation + trace + reasoning summary + confidence; human oversight — EU AI Act high-risk Article 14?
9. Use-case registry — fields; approval gate — ১৪ item + ৫ sign-off?
10. System card — ৯ section; "limitation honest" — আপনার system card-এ কী?
11. DPDP/GDPR privacy — data export + forget end-to-end (W13 পুনঃপ্রয়োগ)?
12. Cost per successful task — per call-এর থেকে পার্থক্য; ৮০% success, $5.80 → $0.0725/ success — fail cost ধরা?
13. Model routing — easy/cheap vs hard/expensive; savings % + quality proof?
14. Prompt caching — static prefix + dynamic query; cached tokens; savings?
15. Budget/quota — per-user/team/tenant; ৮০%/৯০%/১০০% alert/throttle/hard-stop?
16. SLOs — SLI vs SLO vs SLA; error budget ৯৯.৯% = ৪৩ মিনিট/মাস; ৫টা SLO?
17. Circuit breaker — closed/open/half-open; recovery_timeout; OpenAI → Claude failover demo?
18. Graceful degradation — rerank down → hybrid only; ChromaDB down → BM25 only; critical → "অনুপলব্ধ"?
19. Capacity — ৬ মাস forecast (users × tokens × cost); GPU sizing (W20)? কখন cloud vs on-prem?

**১৯-এর মধ্যে ১৩টা পারলে** সপ্তাহ ২০-এ যান। কম হলে — বিশেষত **প্রশ্ন ১২, ১৬, ১৭, ১৮** — আবার দেখে নিন, কারণ W20-এর architecture (NFRs — SLO/cost — ১২/১৬), enterprise deployment (circuit breaker/failover — ১৭), business case (cost model — ১২) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| EU AI Act risk tiers + timelines | ID Stage 13 "Laws and rules" | ID Stage 13 exit checklist |
| DPDP Act 2023 | ID Stage 13 "Laws and rules" | W13/W16/W18 পুনঃপ্রয়োগ |
| GDPR | ID Stage 13 "Laws and rules" | W13/W16/W18 পুনঃপ্রয়োগ |
| Sector rules (RBI/SEBI/HIPAA) | ID Stage 13 "Laws and rules" | W18 পুনঃপ্রয়োগ |
| NIST AI RMF | ID Stage 13 "Frameworks" | W17/W18 পুনঃপ্রয়োগ |
| ISO/IEC 42001 | ID Stage 13 "Frameworks" | W17/W18 পুনঃপ্রয়োগ |
| Bias testing | ID Stage 13 "Responsible AI" | W17 eval পুনঃপ্রয়োগ |
| AI disclosure | ID Stage 13 "Responsible AI" | EU AI Act limited-risk |
| Explainability + human oversight | ID Stage 13 "Responsible AI" | W9/W15/W17 পুনঃপ্রয়োগ |
| Use-case registry + risk tiers | ID Stage 13 "Operating model" | NIST RMF পুনঃপ্রয়োগ, ID Stage 13 exit checklist |
| Approval gates | ID Stage 13 "Operating model" | W17/W18 পুনঃপ্রয়োগ |
| Model/system cards | ID Stage 13 "Operating model" | ID Stage 13 exit checklist |
| Audit trails + incident reporting | ID Stage 13 "Operating model" | W17/W18 পুনঃপ্রয়োগ |
| Cost per successful task | ID Stage 14 "Cost per successful task" | W17 পুনঃপ্রয়োগ |
| Model routing | ID Stage 14 "Cutting cost" | W4/W12 পুনঃপ্রয়োগ |
| Prompt caching | ID Stage 14 "Cutting cost" | W17 পুনঃপ্রয়োগ |
| Batch APIs | ID Stage 14 "Cutting cost" | W8/W17 পুনঃপ্রয়োগ |
| Budgets, quotas, chargeback | ID Stage 14 "Cutting cost" | W8/W17/W18 পুনঃপ্রয়োগ |
| SLOs | ID Stage 14 "Reliability" | ID Stage 14 exit checklist, W17 পুনঃপ্রয়োগ |
| Fallbacks + circuit breakers | ID Stage 14 "Reliability" | ID Stage 14 exit checklist, W4/W17 পুনঃপ্রয়োগ |
| Graceful degradation | ID Stage 14 "Reliability" | W10/W17 পুনঃপ্রয়োগ |
| Capacity planning (tokens/GPU) | ID Stage 14 "Capacity planning" | W3/W17 পুনঃপ্রয়োগ |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **Governance pack** — EU AI Act classification (৫ use case, ৪ tier), NIST RMF (৪ function) + ISO 42001 (৭ clause) mapping, use-case registry + approval gate checklist (১৪ item + ৫ sign-off), system card (৯ section — honest limitation), DPDP/GDPR (data export + forget end-to-end — W13 পুনঃপ্রয়োগ), bias testing (disaggregated — BN vs EN gap), AI disclosure + `/explain` endpoint; (২) **Cost economics** — cost per successful task (fail-এর cost সহ — per call নয়); model routing (৩০%+ savings, eval দিয়ে quality proof), prompt caching (static prefix), budgets (per-user/team/tenant — ৮০%/৯০%/১০০%), chargeback report; (৩) **Reliability** — ৫ SLO + error budget; circuit breaker (closed → open → half-open) + fallback (OpenAI → Claude — demo); graceful degradation (rerank down → hybrid only; ChromaDB down → BM25 only; critical → "অনুপলব্ধ"); capacity forecast (৬ মাস — users/tokens/cost)। বাকি সব (DPIA full, ISO certification, chargeback production finance, on-prem GPU sizing) সপ্তাহ ২০+ (Level 4 — Architecture/Enterprise)-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা **Level 3-এর শেষ ধাপ**: W20-এর architecture (SLO/cost — ১২/১৬), enterprise deployment (circuit breaker/fallback — ১৭), business case/ROI (cost model — ১২) — সব। আর **exit gate-এর ১২, ১৬, ১৭, ১৮ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ২০-এ যাবেন না।

**Level 3 (Production Agent Engineer) — ১৭/১৮/১৯ সপ্তাহ — এখন **সম্পূর্ণ**। আপনি এখন production-grade agent বানাতে, evaluate করতে, secure করতে, govern করতে, cost optimize করতে আর reliable রাখতে জানেন। W20 থেকে **Level 4 (Agent Architect)** — architecture thinking, enterprise platform, business case/ROI, leadership।
