# সপ্তাহ ২২ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ২১-এর architecture pack (case study 6)-কে **enterprise-স্তরে** নেওয়া — ERP/CRM/ITSM সিস্টেম ইন্টিগ্রেশন, legacy systems (API/event/file/RPA last resort), enterprise identity (SSO/SCIM/RBAC/ABAC), data platforms (lakehouse, data contracts, text-to-SQL), **shared agent platform** (registry, MCP gateway, LLM gateway, central observability, golden paths, multi-tenancy, chargeback), আর **build vs buy** সিদ্ধান্তের কাঠামো — অর্থাৎ InterviewDuniya **Stage 16 — Enterprise integration and platform design** সম্পূর্ণ করা; **build = Case study 10: enterprise agent platform blueprint**।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 16]** = InterviewDuniya "Enterprise integration and platform design", **[W14–W21]** = পুনঃপ্রয়োগ/formalize, **[IND]** = ইন্ডাস্ট্রি প্র্যাকটিস (Microsoft Entra Agent ID, Okta, SAP, Salesforce, ServiceNow, Hohpe & Woolf, vendor docs)।

> **Stage 15 → Stage 16 transition:** W21-এ আপনি একক agent-এর architecture লিখেছেন (C4, ADR, RFC, 8-layer reference)। W22-এ প্রশ্ন বদলায় — *"একটা agent নয়, ৪০টা team ৪০টা agent বানাচ্ছে — কীভাবে এক platform-এ সবাইকে এক নিয়মে আনবেন?"* ID Stage 16-এর শিরোনাম: *"Real agents touch ERP, CRM, ticketing and identity systems, and large companies need one platform for many teams, not 40 one-off agents."*
>
> **W20-এর সাথে সংযোগ:** W20-এর K8s/vLLM/gateway deployment → W22-এ **shared platform** (multi-tenant, multi-team)। W20-এর LiteLLM gateway → W22-এর "shared LLM gateway"। W14-এর MCP server → W22-এর "shared MCP gateway"।
>
> **W18/W19-এর সাথে সংযোগ:** W18-এর agent identity/JWT/OAuth delegation → W22-এর enterprise identity (SSO/SCIM/RBAC/ABAC + Entra Agent ID)। W19-এর governance (use-case registry, approval gates, system card) → W22-এর **agent registry with owners and risk tiers** (enterprise-স্কেল)।
>
> **W21-এর সাথে সংযোগ:** W21-এর ৮-layer reference architecture → W22-এর **platform blueprint** (৪০ team-এর জন্য পুনর্ব্যবহারযোগ্য golden-path template)। W21-এর ADR discipline → W22-এর "build vs buy scorecard" (ADR-এর মতোই decision record)।
>
> **সতর্কতা — সবচেয়ে conceptual সপ্তাহগুলোর একটা:** Stage 16 ≈ ৩০ ঘণ্টা। **সময় বাজেট:** ৩০% enterprise systems (ERP/CRM/ITSM + legacy integration); ২৫% platform design (registry, gateways, golden paths, multi-tenant); ২৫% identity + data; ২০% build vs buy। সব করতে না পারলে priority: (১) **Platform blueprint** (Stage 16 exit checklist: ৪০ team scenario); (২) **Identity flow** (3 enterprise systems — Entra/Okta + SCIM + RBAC/ABAC); (৩) **Build vs buy scorecard** — বাকি সব (RPA deep, lakehouse deep, SAP/Salesforce API deep) W23+ বা years-long।
>
> **Case study 10 (Stage 16 build):** *"Enterprise agent platform: 40 teams building agents on different frameworks with no shared rules."* — এই সপ্তাহের প্র্যাকটিস প্রজেক্ট = **blueprint document** (code নয় — architecture + governance + blueprint)।
>
> **W23-এর (Business/strategy/leadership) জন্য প্রস্তুতি:** W22-এর platform blueprint + build vs buy + multi-tenant chargeback → W23-এর business case/ROI + discovery workshop + design review checklist।

---

## গুচ্ছ ১ — Enterprise Systems (কী কী সিস্টেম, কীভাবে ইন্টিগ্রেট)

### ১.১ ERP (SAP), CRM (Salesforce), ITSM (ServiceNow)

**কী শিখবেন:** **Enterprise-এর তিনটা প্রধান system** — agent-এর সবচেয়ে দামি ইন্টিগ্রেশন টার্গেট:
- **ERP (Enterprise Resource Planning) — SAP (S/4HANA):** finance, procurement, supply chain, inventory, HR। Agent-এ: invoice processing (W5/W16), vendor lookup, purchase order status, budget queries। API: SAP OData/REST, BAPI; SAP Business Accelerator Hub-এ স্ট্যান্ডার্ড API।
- **CRM — Salesforce:** customer, opportunity, support case, contract। Agent-এ: customer 360 view, case creation/update, opportunity summary, refund approval (W15-এর capped refund)। API: Salesforce REST/SOAP, Bulk API (বড় ডেটা), Platform Events (event-driven)।
- **ITSM — ServiceNow:** incident, change request, problem, knowledge base, CMDB (asset inventory)। Agent-এ: SRE triage (120D case study 4), incident summary, change approval, knowledge search। API: ServiceNow Table API, Flow Designer webhooks।
**Common patterns (সব enterprise system-এ):**
- **Read-heavy:** "customer X-এর status কী?", "incident Y-এর owner কে?" — retrieval/query।
- **Write-safe:** "case বানাও", "incident update করো" — approval (W15 পুনঃপ্রয়োগ) + idempotency (W15)।
- **Data shape:** structured fields + free-text description + attachments।
- **Auth:** OAuth2 client credentials (service account) / user delegation (W18 পুনঃপ্রয়োগ)।
- **Rate limits:** Salesforce API call limits, ServiceNow rate limits — backoff (W3) + caching (W8)।
- **Data sensitivity:** customer PII (CRM), financial (ERP), incident/security (ITSM) — policy/redaction (W18 পুনঃপ্রয়োগ)।
```python
# integrations/salesforce.py — W14-এর MCP server-এর মতো প্যাটার্ন
@mcp.tool()
def get_customer_360(email: str, user_token: str) -> dict:
    """Retrieve customer summary from Salesforce (CRM)."""
    user = verify_jwt(user_token)
    policy_check("crm:read", user)                    # W18 পুনঃপ্রয়োগ
    sf = salesforce_client(user)                      # delegated OAuth (W18)
    account = sf.query(f"SELECT Id, Name, Industry, AnnualRevenue "
                       f"FROM Account WHERE PersonEmail = '{email}'")  # parameterized
    cases = sf.query(f"SELECT Id, Subject, Status FROM Case "
                     f"WHERE AccountId = '{account['Id']}' ORDER BY CreatedDate DESC LIMIT 5")
    audit_log("crm_read", user=user.id, action="get_customer_360", account=account["Id"])
    return {"account": account, "recent_cases": cases}
```
**কেন:** ID Stage 16: **"Enterprise systems: ERP (SAP), CRM (Salesforce), IT service management (ServiceNow)"** — সরাসরি; W14-এর MCP server প্যাটার্ন (পুনঃপ্রয়োগ); W18-এর OAuth delegation (পুনঃপ্রয়োগ); 120D case study 4 (SRE triage — ServiceNow), case study 8 (insurance claims — ERP-লিঙ্কড), case study 9 (banking compliance — ERP/financial)।

**যাচাই:** ৩টা system — প্রতিটার ১টা read API + ১টা write API; auth flow (OAuth client credentials vs user delegation); rate limit + caching strategy; data sensitivity class (PII/financial/internal)।

**সোর্স:** [ID Stage 16 — "Enterprise systems: ERP, CRM, ITSM"] + [W14/W18 পুনঃপ্রয়োগ]

---

### ১.২ Legacy Systems — APIs, Events (Kafka), File Drops, RPA as Last Resort

**কী শিখবেন:** **Legacy integration-এর ধাপ** — "কীভাবে পুরোনো সিস্টেমের সাথে কথা বলবেন" — পছন্দের ক্রম:
1. **API (best):** REST/SOAP/GraphQL — system-এর নিজস্ব ইন্টারফেস। **সবচেয়ে ভালো** — typed, documented, supported।
2. **Events (Kafka/RabbitMQ — W8 পুনঃপ্রয়োগ):** legacy system event publish করে (e.g., order created, invoice posted) → agent subscribe। Real-time, decoupled।
3. **File drops (SFTP/CSV/XML):** legacy system file লিখে (nightly batch), agent পড়ে। **ধীর (batch) কিন্তু নির্ভরযোগ্য** —銀行/সরকারি সিস্টেমে common।
4. **RPA (last resort — W15 পুনঃপ্রয়োগ):** GUI automation (browser/desktop) — API নেই বলে "click করে" কাজ করা। **সবচেয়ে দুর্বল** — ভঙ্গুর (UI বদলায়), ধীর, captcha, নিরাপত্তা (credentials)।
**Decision tree (ID Stage 16):**
| Situation | Use |
|---|---|
| Official API আছে | API + MCP server (গুচ্ছ ২) |
| Real-time event দরকার | Kafka/RabbitMQ/queue event |
| Batch acceptable | File drop + worker (W8 পুনঃপ্রয়োগ) |
| API নেই, GUI-only | RPA (last resort) |
**Legacy data migration:**
- Legacy DB →新しい DB (ETL/ELT); change data capture (CDC — Debezium) — real-time sync।
- Legacy field names → semantic mapping (data contracts — গুচ্ছ ৪.২)।
**RPA-র ফাঁদ (ID Stage 16-এর সতর্কতা):**
- **ভঙ্গুর:** UI change → break; monitor/alert দরকার।
- **Credential:** RPA bot-এর credential — Vault (W18 পুনঃপ্রয়োগ); service account।
- **Audit:** প্রতিটা GUI action — log (W18 পুনঃপ্রয়োগ)।
- **Test:** RPA flow mock — W17-এর eval।

**কেন:** ID Stage 16: **"Legacy systems via APIs, events (Kafka), file drops, RPA as a last resort"** — সরাসরি; W8-এর Kafka/RabbitMQ (পুনঃপ্রয়োগ); W15-এর browser agent (RPA-র cousin — পুনঃপ্রয়োগ); 120D case study 10-এর enterprise platform — legacy integration।

**যাচাই:** ৪টা পথ (API/event/file/RPA) — প্রতিটার pros/cons; "কখন RPA-র দরকার?" — ৩টা scenario; "কেন RPA last resort?" — ৩টা যুক্তি।

**সোর্স:** [ID Stage 16 — "Legacy systems via APIs, events, file drops, RPA"] + [W8/W15 পুনঃপ্রয়োগ]

---

### ১.৩ Wrapping Enterprise Systems as MCP Servers

**কী শিখবেন:** **Enterprise integration pattern (W14 পুনঃপ্রয়োগ + expand):** প্রতিটা enterprise system-কে **MCP server** হিসেবে wrap — এক standard интерфейс:
- **SAP MCP server:** SAP APIs → MCP tools (vendor lookup, PO status, invoice retrieve)।
- **Salesforce MCP server:** Salesforce APIs → MCP tools (customer 360, case update)।
- **ServiceNow MCP server:** Table API → MCP tools (incident query, change request)।
**কীভাবে wrap করবেন — layered design:**
```
MCP server (interface layer) — W14 প্যাটার্ন
    → Auth adapter (OAuth client credentials / delegated — W18)
    → Rate limiter (per-system — W3/W8)
    → Cache (Redis — W8)
    → Retry/backoff (W3)
    → Policy check (W18 — OPA)
    → Audit (W18)
    → API client (SAP/Salesforce/ServiceNow)
```
**Design details:**
- **Tools vs resources (W14):** read query → resource (read-only); write action → tool (approval-gated — W15)।
- **Description:** প্রতিটা tool-এর স্পষ্ট description (W6 পুনঃপ্রয়োগ) — ERP field-এর অর্থ ("KUNNR = Customer ID" — SAP jargon)।
- **Idempotency:** write tool — idempotency key (W15 পুনঃপ্রয়োগ) — "একই PO দুইবার create নয়"।
- **Error mapping:** SAP error code → mডেল-বোধগম্য message (W6 পুনঃপ্রয়োগ)।
- **Rate limit awareness:** Salesforce daily API call limit — cache + batching (W19 পুনঃপ্রয়োগ)।
- **Pagination:** বড় query — cursor-based pagination (MCP response-এ `next_cursor`)।
```python
# mcp_server/sap_server.py — W14 পুনঃপ্রয়োগ
@mcp.tool()
def get_vendor(vendor_id: str, user_token: str) -> dict:
    """Look up a vendor in SAP S/4HANA by vendor ID (LIFNR).
    
    Args:
        vendor_id: SAP vendor number (e.g., 'V-12345')
        user_token: JWT from authenticated session
    """
    user = verify_jwt(user_token)
    policy_check("erp:vendor:read", user)                # W18 পুনঃপ্রয়োগ
    cached = redis.get(f"vendor:{vendor_id}")            # W8 পুনঃপ্রয়োগ
    if cached:
        return json.loads(cached)
    resp = sap_client.get(f"/API_BUSINESS_PARTNER/A_BusinessPartner('{vendor_id}')")
    data = {k: resp[k] for k in ["BusinessPartner", "BusinessPartnerFullName",
                                   "Industry", "PaymentTerms"]}
    redis.set(f"vendor:{vendor_id}", json.dumps(data), ex=600)   # 10 min TTL
    audit_log("sap_vendor_read", user=user.id, vendor_id=vendor_id)
    return data
```
**কেন:** ID Stage 16: **"Wrapping enterprise systems as MCP servers"** — সরাসরি; W14-এর MCP server (পুনঃপ্রয়োগ); W18-এর policy/audit (পুনঃপ্রয়োগ); 120D case study 10 — "shared tool (MCP) gateway"।

**যাচাই:** ৩টা enterprise system → ৩টা MCP server (SAP/Salesforce/ServiceNow); প্রতিটায় auth/policy/cache/audit; "tools vs resources — কোনটা কী?"; idempotency key + error mapping।

**সোর্স:** [ID Stage 16 — "Wrapping enterprise systems as MCP servers"] + [W14/W18 পুনঃপ্রয়োগ]

---

## গুচ্ছ ২ — Enterprise Identity (SSO, SCIM, RBAC/ABAC)

### ২.১ Single Sign-On (SSO) with Entra ID or Okta

**কী শিখবেন:** **SSO** = enterprise identity provider (IdP) দিয়ে authentication — user একবার login, সব app-এ access:
- **Entra ID (formerly Azure AD):** Microsoft-এর IdP — Microsoft 365/Teams-এর সাথে integrated; enterprise-এ সবচেয়ে common (Microsoft shop-এ)।
- **Okta:** identity-as-a-service — multi-cloud; enterprise-এ common।
- **Auth flow:** user → app → redirect to IdP → login → IdP issues token → app validate → access (OAuth2/OIDC — W8/W18 পুনঃপ্রয়োগ)।
- **Group/Role from IdP:** IdP-তে user groups (`finance-team`, `hr-admins`) → app-এ map → RBAC (গুচ্ছ ২.৩)।
- **MFA:** IdP-তে enforce — app-এর দায়িত্ব নয় (enterprise security posture)।
**OIDC (OpenID Connect) — OAuth2-র ওপর identity layer (W8/W18 পুনঃপ্রয়োগ):**
```
user → app → IdP authorize endpoint
       → user login (MFA)
       → IdP redirect with authorization_code
       → app exchanges code for tokens (access + id_token)
       → app validates id_token (JWT — W8/W18)
       → app knows user identity, email, groups
```
**App-side implementation (W8-এর JWT পুনঃপ্রয়োগ — different source):**
```python
# app/auth/sso.py — Entra ID (Azure AD)
from msal import ConfidentialClientApplication

app = ConfidentialClientApplication(
    client_id=settings.ENTRA_CLIENT_ID,
    authority=f"https://login.microsoftonline.com/{settings.ENTRA_TENANT_ID}",
    client_credential=settings.ENTRA_CLIENT_SECRET,
)

@app.get("/auth/login")
def login():
    return RedirectResponse(app.get_authorization_request_url(scopes=["openid", "profile", "email"]))

@app.get("/auth/callback")
def callback(code: str):
    result = app.acquire_token_by_authorization_code(
        code, scopes=["openid", "profile", "email", "User.Read"]
    )
    # validate id_token (JWT — W18 পুনঃপ্রয়োগ)
    claims = decode_jwt(result["id_token"])
    # issue own session JWT (short-lived — W18 পুনঃপ্রয়োগ)
    session_token = issue_session_token(sub=claims["oid"], groups=claims["groups"])
    return {"access_token": session_token}
```
**Enterprise-specific:**
- **Tenant isolation:** `tid` (tenant ID) — multi-tenant app? tenant check।
- **Conditional Access (Entra):** location/device-based policy — IdP-তে enforce।
- **Group→role mapping:** `finance-admins` → `agent.role: finance_admin`।
- **Guest users:** B2B — external guest access (কম scope)।

**কেন:** ID Stage 16: **"Enterprise identity: Single sign-on with Entra ID or Okta"** — সরাসরি; W8-এর OAuth2 concepts (পুনঃপ্রয়োগ); W18-এর OAuth delegation (পুনঃপ্রয়োগ); enterprise-এ "আপনার agent কি SSO দেয়?" — প্রথম procurement প্রশ্ন।

**যাচাই:** SSO flow (Entra বা Okta) — user → IdP → token → app; group → role mapping; tenant isolation; MFA inherits from IdP।

**সোর্স:** [ID Stage 16 — "Enterprise identity: SSO with Entra ID or Okta"] + [W8/W18 পুনঃপ্রয়োগ]

---

### ২.২ SCIM — User Sync (Users/Groups auto-provisioning)

**কী শিখবেন:** **SCIM (System for Cross-domain Identity Management)** — standard protocol — IdP থেকে users/groups **auto-sync** (create/update/deactivate):
- **কেন:** enterprise-এ নতুন employee আসলে HR system → IdP → SCIM → app-এ auto-create (manual invite নয়); employee ছাড়লে → auto-deactivate (access revoked)।
- **SCIM endpoints (app-provided):** `/Users`, `/Groups` — CRUD (create/update/delete/patch)।
- **Entra/Okta → SCIM:** IdP provisioning connector — app-এর SCIM endpoint-এ request।
- **Enterprise-scale:** ১০,০০০ user — manual invite অসম্ভব; SCIM বাধ্যতামূলক।
```python
# app/scim/users.py — SCIM 2.0 endpoint (W7 পুনঃপ্রয়োগ)
@app.post("/scim/v2/Users")                               # IdP → create user
def scim_create_user(req: SCIMUser, auth=Depends(verify_scim_token)):
    # auth: SCIM bearer token (IdP-issued, long-lived — Vault W18 পুনঃপ্রয়োগ)
    user = db.create_user(
        external_id=req.externalId,
        email=req.userName,
        display_name=req.displayName,
        groups=req.groups,
    )
    audit_log("scim_user_created", user=req.userName)
    return SCIMUserResource(user)

@app.delete("/scim/v2/Users/{user_id}")                  # IdP → deactivate
def scim_deactivate_user(user_id: str, auth=Depends(verify_scim_token)):
    db.deactivate_user(user_id)
    # invalidate active sessions/tokens (W18 পুনঃপ্রয়োগ)
    revoke_user_tokens(user_id)
    audit_log("scim_user_deactivated", user_id=user_id)
    return Response(status_code=204)

@app.patch("/scim/v2/Users/{user_id}")                   # IdP → update (group change)
def scim_patch_user(user_id: str, patch: SCIMPatch, auth=Depends(verify_scim_token)):
    if patch.op == "replace" and patch.path == "active":
        if patch.value == False:
            db.deactivate_user(user_id)
    # group change → role update (RBAC)
    sync_groups_to_roles(user_id, db.get_user_groups(user_id))
    return SCIMUserResource(db.get_user(user_id))
```
**কেন:** ID Stage 16: **"Enterprise identity: SCIM user sync"** — সরাসরি; W8-এর API পুনঃপ্রয়োগ; W18-এর token revocation (পুনঃপ্রয়োগ); enterprise-এ SCIM ছাড়া onboarding/offboarding ফাঁক — security hole।

**যাচাই:** SCIM endpoints — `/Users` create/update/deactivate; IdP connector (Entra/Okta) → app sync; "employee leaves → access revoked" — deactivation flow; SCIM token — Vault-এ।

**সোর্স:** [ID Stage 16 — "Enterprise identity: SCIM user sync"] + [W8/W18 পুনঃপ্রয়োগ]

---

### ২.৩ RBAC vs ABAC — Role-based vs Attribute-based Access Control

**কী শিখবেন:** **Access control model** — কে কী করতে পারবে:
- **RBAC (Role-Based):** **role** → permissions — `hr_admin`, `finance_analyst`, `employee`।
  - **সহজ:** role assign → permission।
  - **সীমাবদ্ধতা:** स्थिर (context-free) — "hr_admin একইসঙ্গে সব department-এর" — সূক্ষ্ম নিয়ন্ত্রণ কঠিন।
- **ABAC (Attribute-Based):** **attributes** (user, resource, environment) → policy।
  - **সূক্ষ্ম:** "hr_admin, শুধু নিজের department-এর, শুধু business hours-এ, শুধু Asia region-এ"।
  - **শক্তিশালী কিন্তু জটিল** — policy engine (OPA — W18 পুনঃপ্রয়োগ)।
**Agent-এ প্রয়োগ:**
- **RBAC:** role → allowed tools (W14-এর per-agent allowlist — পুনঃপ্রয়োগ)।
- **ABAC:** attribute → policy — "user.department = resource.department", "user.clearance ≥ resource.classification"।
- **Hybrid (common):** RBAC base + ABAC refinement।
```rego
# policies/rbac_abac.rego — OPA (W18 পুনঃপ্রয়োগ)
package auth

# RBAC — role-based tool access
role_permissions := {
    "employee":      {"search_notes", "read_file"},
    "finance_analyst": {"search_notes", "read_file", "query_erp", "create_report"},
    "hr_admin":      {"search_notes", "read_file", "hr:read", "hr:write"},
    "admin":         {"*"},
}

# ABAC — attribute-based refinement
allow {
    # RBAC base
    perm := role_permissions[input.user.role]
    allowed := perm[_] == input.tool

    # ABAC: user must have required clearance
    input.user.clearance >= input.resource.classification

    # ABAC: department match (for hr/finance tools)
    input.tool == startswith("hr:")
    input.user.department == input.resource.department

    # ABAC: business hours only for writes
    time.now_ns() >= start_of_business_hours
    time.now_ns() < end_of_business_hours
}
```
**কেন:** ID Stage 16: **"Enterprise identity: Role-based and attribute-based access"** — সরাসরি; W14-এর allowlist (পুনঃপ্রয়োগ); W18-এর OPA (পুনঃপ্রয়োগ); enterprise-এ "who can access what" — সবচেয়ে audit-sensitive।

**যাচাই:** RBAC — role → tools; ABAC — department match, clearance, business hours; hybrid policy — OPA-তে; "employee A-র data employee B দেখতে পাবে না" — attribute-based।

**সোর্স:** [ID Stage 16 — "Enterprise identity: Role-based and attribute-based access"] + [W14/W18 পুনঃপ্রয়োগ]

---

### ২.৪ Entra Agent ID / Okta Agent Identity (W18 পুনঃপ্রয়োগ — expand)

**কী শিখবেন:** **Enterprise-এ agent identity** — W18-এর per-agent service account + OAuth delegation → enterprise IdP-এ:
- **Microsoft Entra Agent ID (2025):** agents-কে Entra-তে first-class identity — service principal + permissions + audit; user-এর মতোই identity lifecycle।
- **Okta AI Agent Identity:** one agent এক或多个 resource-এ access — dynamic access policy।
- **কী দেয়:** agent-এর নিজের identity (user নয়); delegated (user-এর হয়ে); audit (agent是谁); conditional access (enterprise policy)।
**Use cases:**
- Agent "HR Assistant" — Entra-তে registered; permission: read hr-documents (ABAC)।
- Agent acting on behalf of user Rahim — delegated token (sub: rahim, act: hr-agent)।
- Conditional access — "hr-agent can access HR DB only from corporate network"।

**কেন:** ID Stage 16: agent identity in enterprise; W18-এর agent identity (পুনঃপ্রয়োগ); W19-এর governance (system card, registry)।

**যাচাই:** agent identity — service principal (Entra/Okta); permission scope; conditional access; audit trail (agent是谁)।

**সোর্স:** [ID Stage 16 — "Enterprise identity"] + [W18/W19 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৩ — Data Platforms (lakehouse, data contracts, text-to-SQL)

### ৩.১ Lakehouses — Databricks, Snowflake

**কী শিখবেন:** **Lakehouse** = data lake + warehouse — structured + unstructured ডেটা এক জায়গায়:
- **Databricks:** Spark-based — Delta Lake; ML-native (Unity Catalog, MLflow)।
- **Snowflake:** cloud data warehouse — Snowpark (Python/SQL)।
- **কখন:** enterprise-এ massive data (PB-scale), multiple sources, BI/analytics, ML pipelines — agent-এর "data foundation"।
- **Agent-এর ভূমিকা:** lakehouse-এর ডেটা query (via SQL) — "গত quarter-এর sales trend কী?" → agent SQL চালায় → উত্তর।
- **Integration:** agent → SQL gateway (Databricks SQL Warehouse, Snowflake) → query → result → LLM synthesize।
```python
# integrations/lakehouse.py
def query_databricks(sql: str, user: dict) -> dict:
    # user-এর permission (Unity Catalog RBAC — ABAC পুনঃপ্রয়োগ)
    if not user_has_lakehouse_access(user, sql):
        raise PermissionError("lakehouse access denied")
    # parameterized query (W2/W18 পুনঃপ্রয়োগ)
    result = databricks_client.execute(sql)
    return {"rows": result.rows, "schema": result.schema}
```
**কেন:** ID Stage 16: **"Data platforms: Lakehouses (Databricks, Snowflake)"** — সরাসরি; W18-এর ABAC (পুনঃপ্রয়োগ); enterprise-এ "আমাদের ডেটা কোথায়" — lakehouse।

**যাচাই:** ২টা lakehouse — পার্থক্য; agent-এর query path (SQL gateway → result → LLM); access control — Unity Catalog RBAC।

**সোর্স:** [ID Stage 16 — "Data platforms: Lakehouses"] + [W18 পুনঃপ্রয়োগ]

---

### ৩.২ Data Contracts — Formal Data Interface

**কী শিখবেন:** **Data contract** = producer-consumer-এর মধ্যে formal agreement — ডেটার schema, semantics, SLA:
- **কী থাকে:** schema (fields, types), semantics (প্রতিটা field-এর অর্থ), freshness SLA ("5 min lag"), quality guarantees, ownership, breaking-change policy।
- **কেন:** upstream system (data producer) schema বদলালে downstream (agent) ভাঙে — data contract আগেই বলে দেয় "breaking change version bump"।
- **Format:** YAML/JSON (dbt contract — W22 পুনঃপ্রয়োগ)।
- **Agent-এ:** enterprise systems (SAP/Salesforce) থেকে আসা ডেটা — contract-এ definition; agent semantic layer।
```yaml
# data_contracts/customer.yaml
name: customer
version: 2.1.0
owner: crm-team@company.com
sla:
  freshness: "5 minutes"
  availability: "99.9%"
schema:
  customer_id: {type: string, description: "Salesforce AccountId"}
  email: {type: string, format: email, pii: true}
  industry: {type: string, enum: [retail, healthcare, finance, tech, other]}
  annual_revenue_usd: {type: number, min: 0}
  status: {type: string, enum: [active, churned, prospect]}
breaking_changes:
  - version: 2.0.0
    change: "renamed 'revenue' → 'annual_revenue_usd'"
    migration_guide: "docs/migration/v2.0.0.md"
```
**কেন:** ID Stage 16: **"Data platforms: Data contracts"** — সরাসরি; W14-এর "staying portable" (পুনঃপ্রয়োগ); W21-এর RFC (schema contract)।

**যাচাই:** ১টা data contract — schema + semantics + SLA + breaking change policy; "field rename হলে agent কী করবে?" — contract-এ version bump + migration।

**সোর্স:** [ID Stage 16 — "Data platforms: Data contracts"] + [W21 RFC পুনঃপ্রয়োগ]

---

### ৩.৩ Safe Text-to-SQL Over a Semantic Layer

**কী শিখবেন:** **Text-to-SQL** = natural language → SQL query → run → answer। **LLM SQL-এর বিপদ:**
- **Hallucinated SQL:** ভুল table/column — "customer" ≠ "accounts"।
- **Injection:** user input → SQL injection (W2 পুনঃপ্রয়োগ)।
- **Permission bypass:** "সব user-এর salary দেখাও" — ABAC bypass।
- **Cost explosion:** unbounded JOIN — slow query, expensive।
- **Wrong logic:** correct SQL, wrong semantics (SUM vs AVG)।
**Safe pattern — semantic layer (बीच-এ abstraction):**
- **Semantic model:** metric definitions, allowed dimensions, business logic — curated metadata (e.g., "annual_revenue = sum of closed-won opportunities")।
- **LLM reads semantic layer** (not raw DB schema) — curates query intent।
- **LLM generates SQL from semantic model** — bounded to allowed tables/dimensions।
- **Policy check** — user permission (row-level security, W10/W18 পুনঃপ্রয়োগ)।
- **Dry-run / EXPLAIN** — query plan check ("full table scan on 10M rows — reject")।
- **Row limit + timeout** — max 1000 rows, 30s।
```python
# integrations/text_to_sql.py
SEMANTIC_LAYER = {
    "metrics": {
        "annual_revenue": "SUM(opportunities.amount) WHERE status='closed_won' AND year = CURRENT_YEAR",
        "active_customers": "COUNT(accounts) WHERE status='active'",
    },
    "dimensions": {"industry", "region", "quarter"},
    "allowed_tables": ["accounts", "opportunities", "customers"],   # NO salary/ssn tables
}

def safe_text_to_sql(question: str, user: dict) -> dict:
    # 1) LLM generates SQL from semantic layer
    sql_raw = call_llm([
        {"role": "system", "content":
         f"Generate SQL only from this semantic model: {SEMANTIC_LAYER}. "
         f"Return JSON: {{\"sql\": str, \"tables\": [str]}}"},
        {"role": "user", "content": question},
    ], json_mode=True, temperature=0)
    plan = json.loads(sql_raw)
    # 2) allowlist — tables must be in allowed_tables
    if not set(plan["tables"]).issubset(SEMANTIC_LAYER["allowed_tables"]):
        raise PermissionError(f"Table not allowed: {plan['tables']}")
    # 3) ABAC — user's permission (W18 পুনঃপ্রয়োগ)
    if not user_has_lakehouse_access(user, plan["sql"]):
        raise PermissionError("User not permitted")
    # 4) parameterized execution (never string-concat)
    # 5) EXPLAIN — check query plan (no full-scan huge table)
    explain = db.execute_explain(plan["sql"])
    if explain["estimated_rows"] > 1_000_000:
        raise ValueError("Query too expensive — add filters")
    # 6) limit + timeout
    result = db.execute(plan["sql"], row_limit=1000, timeout=30)
    return {"sql": plan["sql"], "rows": result.rows, "row_count": len(result.rows)}
```
**কেন:** ID Stage 16: **"Data platforms: Safe text-to-SQL over a semantic layer"** — সরাসরি; W2-এর parameterized query (পুনঃপ্রয়োগ); W18-এর ABAC/policy (পুনঃপ্রয়োগ); W17-এর eval (SQL correctness); enterprise BI-তে common — সবচেয়ে risk-heavy।

**যাচাই:** semantic layer — metrics/dimensions/allowed_tables; LLM → SQL; allowlist check; ABAC; EXPLAIN cost check; row limit; "salary দেখাও" — deny।

**সোর্স:** [ID Stage 16 — "Safe text-to-SQL over a semantic layer"] + [W2/W18 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৪ — Agent Platform Design (Stage 16-এর قلب)

### ৪.১ Agent Registry with Owners and Risk Tiers

**কী শিখবেন:** **Enterprise agent registry** = W19-এর use-case registry-এর agent-версия:
- **কী থাকে:** `agent_id`, name, description, **owner** (business + technical), **risk_tier** (EU AI Act + internal — W19 পুনঃপ্রয়োগ), framework, model, **tools** (which MCP servers), **data_classes**, **endpoint**, **health/status**, **linked docs** (system card, threat model, eval report, ADR)।
- **কেন:** ৪০ team = ৪০ agent — inventory না থাকলে "shadow AI" (অনিয়ন্ত্রিত)।
- **কী করে:** registry-তে register না করলে production endpoint deploy নয় (gateway enforcement — গুচ্ছ ৪.২); periodic audit — "সব live agent registry-তে আছে?"।
```python
# platform/agent_registry.py
from pydantic import BaseModel
from datetime import datetime

class AgentRecord(BaseModel):
    agent_id: str
    name: str
    description: str
    business_owner: str
    technical_owner: str
    team: str
    risk_tier: str                       # "minimal"|"limited"|"high"|"critical"
    eu_ai_act_tier: str
    framework: str                       # "langgraph"|"crewai"|"custom"
    model: str
    tools: list[str]                     # MCP servers, internal tools
    data_classes: list[str]              # ["pii", "financial", "hr"]
    endpoint_url: str
    status: str                          # "dev"|"staging"|"production"|"deprecated"
    linked_docs: dict                    # {"system_card": path, "threat_model": path, "eval_report": path}
    created_at: datetime
    last_reviewed: datetime

REGISTRY = {}                             # or DB

def register_agent(rec: AgentRecord):
    # required docs by risk tier
    required = docs_required_for(rec.risk_tier)
    missing = [d for d in required if d not in rec.linked_docs]
    if missing:
        raise ValueError(f"Missing required docs for risk tier {rec.risk_tier}: {missing}")
    REGISTRY[rec.agent_id] = rec
    audit_log("agent_registered", agent_id=rec.agent_id, owner=rec.technical_owner)

def docs_required_for(tier: str) -> list[str]:
    return {
        "minimal":   [],
        "limited":   ["system_card", "eval_report"],
        "high":      ["system_card", "eval_report", "threat_model", "dpia"],
        "critical":  ["system_card", "eval_report", "threat_model", "dpia", "approval_gate"],
    }[tier]
```
**কেন:** ID Stage 16: **"Agent platform design: Agent registry with owners and risk tiers"** — সরাসরি; W19-এর use-case registry (পুনঃপ্রয়োগ); W19-এর approval gate (পুনঃপ্রয়োগ); enterprise-এ "৪০ team" — registry ছাড়া অসম্ভব।

**যাচাই:** ৪০ agent-এর registry — owner + risk tier + linked docs; "দোকানে registration ছাড়া production deploy নয়?" — gateway enforcement; "risk tier → required docs"।

**সোর্স:** [ID Stage 16 — "Agent platform design: Agent registry with owners and risk tiers"] + [W19 পুনঃপ্রয়োগ]

---

### ৪.২ Shared Tool (MCP) Gateway + LLM Gateway

**কী শিখবেন:** **Shared gateways** — platform-এর central control point:
- **Shared MCP gateway:** ৪০ team-এর সব agent → এক gateway → shared MCP servers (SAP/Salesforce/ServiceNow/Notes/KB)। **সুবিধা:** central policy, audit, rate limit, caching — team-গুলো নিজে প্রতিটা integration বানায় না (গোল্ডেন পাথ — গুচ্ছ ৪.৪)।
- **Shared LLM gateway (W20 LiteLLM পুনঃপ্রয়োগ):** central routing — fast/quality/on-prem (W19 পুনঃপ্রয়োগ); cost tracking per team (chargeback — গুচ্ছ ৪.৬); fallback (W19 পুনঃপ্রয়োগ); PII redaction (W18 পুনঃপ্রয়োগ); audit (W18 পুনঃপ্রয়োগ)।
**Gateway architecture (ID Stage 16):**
```
Agent (team A) ─┐
Agent (team B) ─┼─→ MCP Gateway (central) ─→ SAP/Salesforce/ServiceNow/... (backend systems)
Agent (team C) ─┘      │
                       ├─ Auth (agent identity — W18 পুনঃপ্রয়োগ)
                       ├─ Policy (OPA — W18 পুনঃপ্রয়োগ)
                       ├─ Rate limit (per agent/team — W8 পুনঃপ্রয়োগ)
                       ├─ Cache (Redis — W8 পুনঃপ্রয়োগ)
                       ├─ Audit (every tool call — W18 পুনঃপ্রয়োগ)
                       └─ Versioning (MCP server v1/v2 — pinned)
```
**Gateway কী enforce করে:**
- **Registration check:** unregistered agent → 403।
- **Allowlist:** agent X → tools `[search_notes, query_erp]` (W14 পুনঃপ্রয়োগ)।
- **Rate limit:** team A → 10 req/min।
- **Cost cap:** team A → $500/month।
- **Audit:** সব call log।
**LLM gateway (W20 পুনঃপ্রয়োগ):**
- Model routing (fast/quality/on-prem — W19 পুনঃপ্রয়োগ)।
- Fallback (W19 পুনঃপ্রয়োগ)।
- Cost tracking per team (chargeback — গুচ্ছ ৪.৬)।
- Prompt caching (W19 পুনঃপ্রয়োগ)।
- PII redaction (W18 পুনঃপ্রয়োগ)।

**কেন:** ID Stage 16: **"Agent platform design: Shared tool (MCP) gateway and LLM gateway"** — সরাসরি; W14-এর MCP server (পুনঃপ্রয়োগ); W20-এর LiteLLM gateway (পুনঃপ্রয়োগ); W18-এর policy/audit (পুনঃপ্রয়োগ); 120D case study 10 — "shared tool gateway"।

**যাচাই:** ২টা gateway — MCP + LLM; প্রতিটার enforce (auth/allowlist/rate/cost/audit); "নতুন team onboard — কী কী কনফিগ?"; "unregistered agent → 403"।

**সোর্স:** [ID Stage 16 — "Agent platform design: Shared tool (MCP) gateway and LLM gateway"] + [W14/W18/W19/W20 পুনঃপ্রয়োগ]

---

### ৪.৩ Central Observability & Eval Service

**কী শিখবেন:** **Central observability** (W17 পুনঃপ্রয়োগ — এখন platform-wide):
- **Shared OTel collector:** সব agent → traces → Langfuse/Grafana/Tempo (W17 পুনঃপ্রয়োগ)।
- **Central dashboards:** per-team cost/latency/errors (W17 পুনঃপ্রয়োগ); per-tenant view (W19 পুনঃপ্রয়োগ)।
- **Cross-team alerts:** cost spike, error rate, quality drop (W17 পুনঃপ্রয়োগ)।
- **Incident coordination:** per-team vs platform-wide (W17-এর runbook পুনঃপ্রয়োগ)।
**Central eval service:**
- **Shared golden sets** (W17 পুনঃপ্রয়োগ) — domain-ভেদে; W10/W11-এর RAG eval; W17-এর 100+ golden — team-shared।
- **Shared LLM-as-judge** (W17 পুনঃপ্রয়োগ) — calibrated।
- **Eval CI/CD:** প্রতি team-এর PR → eval; regression block (W17 পুনঃপ্রয়োগ)।
- **Eval leaderboard:** team-wise success rate — transparency।
- **Drift detection:** eval score drop → alert (W17 পুনঃপ্রয়োগ)।
**কেন:** ID Stage 16: **"Agent platform design: Central observability and eval service"** — সরাসরি; W17-এর সব পুনঃপ্রয়োগ; enterprise-এ "৪০ team — কে কী করছে?" — central view।

**যাচাই:** central OTel — সব agent traces এক জায়গায়; per-team dashboard; eval service — shared golden + CI; "team X-এর success rate কমে গেছে?" — alert।

**সোর্স:** [ID Stage 16 — "Agent platform design: Central observability and eval service"] + [W17/W19 পুনঃপ্রয়োগ]

---

### ৪.৪ Golden-Path Templates

**কী শিখবেন:** **Golden path** = platform-এর "recommended starter template" — ৮০% use case-এর জন্য কাজ করে:
- **কী থাকে:** starter repo — W6-এর loop + W14-এর LangGraph + W18-এর policy + W17-এর eval + W20-এর deployment; প্রি-সেট config; CI/CD pipeline; observability wired; security baseline।
- **কেন:** ৪০ team — প্রতিটা team ট্রেনিং চাকা পুনরাবৃত্তি না করে; দ্রুত development; consistency (policy/security/eval একই)।
- **"Paved road":** default easy (golden path), deviation allowed with justification (ADR — W21 পুনঃপ্রয়োগ)।
- **কী নয়:** "one size fits all" নয় — complex use case-এ deviate (e.g., custom framework)।
```python
# platform/golden_path/README.md (conceptual — actual template repo)
"""
# Agent Golden Path Starter

## What you get
- LangGraph agent (W14) with tool registry (W6)
- Shared MCP gateway integration (W22)
- Shared LLM gateway (W20) — fast/quality/on-prem
- OTel tracing (W17) — auto-export to Langfuse
- Eval suite (W17) — golden set + CI regression block
- Policy engine (W18) — OPA-based, RBAC/ABAC
- Approval flow (W15) — HITL for write actions
- Docker compose (W8) + K8s Helm chart (W20)
- GitHub Actions CI/CD (W8/W17/W20)
- Audit logging (W18)
- JWT auth + agent identity (W8/W18)
- System card template (W19)

## How to start (3 commands)
1. `git clone internal/golden-path-agent my-agent`
2. Edit `agent.yaml` — name, owner, risk tier, tools, model
3. `make up` — local dev + tests + eval (mock LLM)

## When to deviate
- You need a non-LangGraph framework (get ADR approval — W21)
- Custom deployment (extra approvals)
- New tools (add to registry + MCP gateway)
"""
```
**কেন:** ID Stage 16: **"Agent platform design: Golden-path templates"** — সরাসরি; W16/W20-এর starter repo (পুনঃপ্রয়োগ); enterprise-এ "platform team" — golden path + support।

**যাচাই:** golden path template — ৮টা компонент; "নতুন team onboard — কত দিন?" (আদর্শ: ১ সপ্তাহ); "deviation — কে approve করে?" — ADR।

**সোর্স:** [ID Stage 16 — "Agent platform design: Golden-path templates"] + [W16/W20 পুনঃপ্রয়োগ]

---

### ৪.৫ Multi-Tenancy

**কী শিখবেন:** **Multi-tenancy** = এক platform-এ অনেক team/org/customer — isolated:
- **Tenant isolation levels:**
  - **Shared (pooled):** এক DB/vector store — `tenant_id` filter (W10 পুনঃপ্রয়োগ); سস্তা, কিন্তু leak ঝুঁকি।
  - **Isolated (siloed):** tenant-প্রতি DB/namespace; দামি, কিন্তু সম্পূর্ণ isolation।
  - **Hybrid:** shared для low-risk + siloed для high-risk (enterprise-এ common)।
- **Data isolation:** retrieval filter (W10 পুনঃপ্রয়োগ); DB RLS (row-level security); namespace/DB-প্রতি।
- **Resource isolation:** rate limit per tenant (W8 পুনঃপ্রয়োগ); budget per tenant (W19 পুনঃপ্রয়োগ); GPU allocation।
- **Cost allocation:** chargeback per tenant (গুচ্ছ ৪.৬)।
```python
# platform/tenancy.py
def get_tenant_context(user: dict) -> dict:
    return {
        "tenant_id": user.tenant_id,
        "isolation_level": TENANT_CONFIG[user.tenant_id]["isolation"],  # "shared"|"isolated"
        "rate_limit": TENANT_CONFIG[user.tenant_id]["rate_limit"],
        "budget_monthly": TENANT_CONFIG[user.tenant_id]["budget"],
    }

def get_vector_store(tenant_id: str):
    level = TENANT_CONFIG[tenant_id]["isolation"]
    if level == "isolated":
        return ChromaClient(tenant_id=tenant_id)              # tenant-specific collection
    else:
        return ChromaClient(shared=True, filter={"tenant_id": tenant_id})  # shared + filter
```
**কেন:** ID Stage 16: **"Agent platform design: multi-tenancy"** — সরাসরি; W8-এর Redis/rate limit (পুনঃপ্রয়োগ); W10/W18-এর access filter (পুনঃপ্রয়োগ); W19-এর chargeback (পুনঃপ্রয়োগ); enterprise-এ "different departments different data" — mandatory।

**যাচাই:** ৩টা tenant — shared vs isolated; data isolation (tenant_id filter / separate DB); rate limit per tenant; budget per tenant।

**সোর্স:** [ID Stage 16 — "Agent platform design: multi-tenancy"] + [W8/W10/W18/W19 পুনঃপ্রয়োগ]

---

### ৪.৬ Chargeback (Enterprise-Scale)

**কী শিখবেন:** **Chargeback** (W19 পুনঃপ্রয়োগ — enterprise-scale):
- **Per team:** team X $500/month — internal invoice।
- **Per tenant:** tenant Y $5,000/month।
- **Per agent:** agent Z $200/month — cost attribution।
- **Line items:** LLM cost (model/tokens), tool call cost (MCP gateway call), infra cost (share), human review cost।
- **Reports:** monthly dashboard per team; surprise avoidance — alerts (W17 পুনঃপ্রয়োগ)।
- **Budget enforcement:** hard stop at 100% (W19 পুনঃপ্রয়োগ)।
```python
# platform/chargeback.py
def monthly_chargeback(tenant_id: str, month: str) -> dict:
    costs = db.query_costs(tenant_id, month)
    return {
        "tenant_id": tenant_id,
        "month": month,
        "total_usd": costs["total"],
        "by_team": costs["by_team"],          # {"finance": 500, "hr": 200, ...}
        "by_agent": costs["by_agent"],        # {"hr-assistant": 120, ...}
        "breakdown": {
            "llm_tokens": costs["llm_cost"],
            "tool_calls": costs["tool_cost"],
            "infra_share": costs["infra"],
            "human_review": costs["human_review"],
        },
    }
```
**কেন:** ID Stage 16: **"Agent platform design: chargeback"** — সরাসরি; W19-এর cost/chargeback (পুনঃপ্রয়োগ); enterprise-এ "cost transparency" — finance-এর চাহিদা।

**যাচাই:** per team/tenant/agent — chargeback; line items; hard stop; "surprise bill" prevention।

**সোর্স:** [ID Stage 16 — "Agent platform design: chargeback"] + [W19 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৫ — Build vs Buy

### ৫.১ SaaS Agents — Copilot Studio, Agentforce, ServiceNow

**কী শিখবেন:** **SaaS agent** = vendor-এর বানানো agent platform — "কাস্টম build নয়, কিনে নিন":
- **Microsoft Copilot Studio:** Microsoft ecosystem — Teams/Dynamics/Power Platform; low-code agent builder; Azure OpenAI-backed।
- **Salesforce Agentforce:** Salesforce CRM-এর built-in agent — customer service/sales automation; Salesforce data native।
- **ServiceNow AI Agents:** ITSM-এর built-in agent — incident/change/knowledge automation; ServiceNow data native।
- **কী দেয়:** quick start (দিন), vendor maintain, pre-built connectors (Salesforce/SAP/ServiceNow-এর নিজস্ব), enterprise-grade security/compliance (vendor-এর responsibility)।
- **কী দেয় না:** customization সীমিত; vendor lock-in; data vendor-এর প্ল্যাটফর্মে; pricing per user/conversation/outcome।
**কখন buy:** standard use case (CRM support, ITSM triage), দ্রুত time-to-value, vendor ecosystem-এ ইতিমধ্যেই আছেন।
**কখন build:** custom domain (M&A due diligence — W21), sensitive data residency, deep integration multiple systems, differentiation।

**কেন:** ID Stage 16: **"Build vs buy: SaaS agents: Copilot Studio, Agentforce, ServiceNow"** — সরাসরি; W20-এর cloud vs on-prem decision (পুনঃপ্রয়োগ); 120D case study 10 — "৪০ team" — build না buy?

**যাচাই:** ৩টা SaaS platform — কী দেয়; "কখন buy, কখন build"; "আপনার case study 6 — build না buy?" — decision।

**সোর্স:** [ID Stage 16 — "Build vs buy: SaaS agents"] + [W20 পুনঃপ্রয়োগ]

---

### ৫.২ Evaluation Criteria + Vendor RFP Questions

**কী শিখবেন:** **Evaluation criteria** — build vs buy scorecard (W21-এর trade-off analysis পুনঃপ্রয়োগ):
- **Functional fit:** use case coverage (80%?)।
- **Integration:** existing systems (SAP/Salesforce/ServiceNow) — native connectors? API quality?
- **Security & compliance:** SOC 2, ISO 27001, EU AI Act, DPDP/GDPR, data residency, audit।
- **Model flexibility:** own model? BYO LLM? model pinning (W17 পুনঃপ্রয়োগ)?
- **Cost:** per-user, per-conversation, per-outcome; minimum commitment; overage।
- **Customization:** prompt/model/tool extensibility; custom MCP tools?
- **Eval/observability:** built-in eval (W17 পুনঃপ্রয়োগ)? traces (W17)? export?
- **Support/SLA:** uptime SLA, support tier, response time।
- **Exit/lock-in:** data export, portability, contract exit cost।
**RFP questions (vendor-কে জিজ্ঞেস):**
```markdown
# vendor_rfp_questions.md

## Security & compliance
1. SOC 2 / ISO 27001 / ISO 42001 certified?
2. EU AI Act tier? Who is the "provider" under the Act?
3. Data residency options (EU, India)? Sub-processors list?
4. Prompt/data retention policy? Training on our data?
5. Audit log — what's logged, retention, export?
6. Threat model / red-team reports available under NDA?
7. Prompt injection mitigations? MCP/tool security?

## Integration
8. Native connectors for SAP/Salesforce/ServiceNow?
9. MCP support? Custom tool registration?
10. API quality — rate limits, SLAs, sandbox?

## Model & customization
11. Which models? BYO model? Model pinning?
12. Prompt versioning? A/B testing?
13. Custom tools/code execution? Sandbox?
14. Memory — per-user? retention control?

## Eval & observability
15. Built-in eval? Custom golden sets?
16. Traces — OTel compatible? Export?
17. Cost tracking per team/user?
18. Dashboards and alerts?

## Pricing & exit
19. Pricing model (per user/conv/outcome)? Minimum commitment?
20. Overage? True-up?
21. Data export format? Exit assistance?
22. Contract termination — what happens to data?
```
**কেন:** ID Stage 16: **"Build vs buy: Evaluation criteria, vendor RFP questions"** — সরাসরি; W21-এর trade-off/scoring (পুনঃপ্রয়োগ); W18-এর security (পুনঃপ্রয়োগ); W19-এর compliance (পুনঃপ্রয়োগ)।

**যাচাই:** ৯টা criteria; ২২টা RFP question; "vendor-কে কী জিজ্ঞেস করবেন" — security/compliance/eval/exit।

**সোর্স:** [ID Stage 16 — "Build vs buy: Evaluation criteria, vendor RFP questions"] + [W21/W18/W19 পুনঃপ্রয়োগ]

---

### ৫.৩ Exit Costs & Lock-In

**কী শিখবেন:** **Lock-in** = vendor-এর প্ল্যাটফর্মে আটকে যাওয়া:
- **Types:**
  - **Data lock-in:** data export format, ease।
  - **Prompt/model lock-in:** vendor-specific prompt format — 다른 vendor-এ migrate কঠিন।
  - **Integration lock-in:** vendor-specific connectors — নিজে rebuild করতে হয়।
  - **Workflow lock-in:** vendor's orchestration — move কঠিন।
  - **Skill lock-in:** team শুধু vendor-এর platform জানে।
- **Mitigation:**
  - **Export data** — নিয়মিত, structured।
  - **Portable prompts** — vendor-neutral (MCP, OpenTelemetry)।
  - **Keep business logic outside** (W14/W21 পুনঃপ্রয়োগ)।
  - **Escape hatch:** own model gateway (W20 পুনঃপ্রয়োগ) — vendor change সহজ।
  - **Contract:** exit clause, data retention, migration assistance।
- **Exit cost estimate:** data export + re-implementation + retraining + downtime।
**Build vs buy decision framework:**
| Factor | Weight | Buy (Copilot/Agentforce) | Build (own platform) |
|---|---|---|---|
| Time-to-value | 20% | 5 | 2 |
| Cost (TCO 3y) | 20% | 3 | 4 |
| Customization | 15% | 2 | 5 |
| Security/compliance | 15% | 5 | 4 (own control) |
| Integration | 10% | 4 | 4 |
| Eval/observability | 10% | 3 | 5 |
| Lock-in/exit | 10% | 2 | 5 |
| **Total** | 100% | **3.55** | **3.95** |
→ **Build wins** for case study 6 (compliance + customization crítico)।

**কেন:** ID Stage 16: **"Build vs buy: Exit costs and lock-in"** — সরাসরি; W14-এর "staying portable" (পুনঃপ্রয়োগ); W21-এর trade-off matrix (পুনঃপ্রয়োগ)।

**যাচাই:** ৫টা lock-in type; ৫টা mitigation; "৩ বছরে vendor বদলানোর খরচ?" — estimate; decision matrix।

**সোর্স:** [ID Stage 16 — "Build vs buy: Exit costs and lock-in"] + [W14/W21 পুনঃপ্রয়োগ]

---

## সপ্তাহ ২২-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **Case Study 10 — Enterprise Agent Platform Blueprint** (Stage 16 build: *"Enterprise agent platform blueprint"*) — "৪০ team different frameworks, no shared rules" — blueprint document (code নয়, architecture + governance + templates)।

**কাঠামো:**
```
agent-learning-journey/week22-enterprise-platform-blueprint/
├── README.md                          # blueprint overview + navigation
├── 01-context/
│   ├── current-state.md               # 40 teams, no rules — problem
│   └── goals-non-goals.md             # what platform achieves (measurable)
├── 02-enterprise-systems/
│   ├── erp-sap.md                     # SAP integration plan
│   ├── crm-salesforce.md
│   ├── itsm-servicenow.md
│   ├── legacy-integration.md          # API → event → file → RPA decision tree
│   └── mcp-servers.md                 # wrapping plan (layered)
├── 03-identity/
│   ├── sso-entra-okta.md              # SSO flow
│   ├── scim.md                        # user sync
│   ├── rbac-abac.md                   # access model
│   └── agent-identity.md              # Entra Agent ID / Okta
├── 04-data-platform/
│   ├── lakehouse.md                   # Databricks/Snowflake choice
│   ├── data-contracts.md              # schema/SLA/breaking-change
│   └── safe-text-to-sql.md            # semantic layer + guardrails
├── 05-platform/
│   ├── agent-registry.md              # registry + risk tiers
│   ├── mcp-gateway.md                 # shared MCP gateway design
│   ├── llm-gateway.md                 # shared LLM gateway (W20 পুনঃপ্রয়োগ)
│   ├── observability-eval.md          # central OTel + eval service
│   ├── golden-path.md                 # template design
│   ├── multi-tenancy.md               # shared/isolated/hybrid
│   └── chargeback.md                  # per-team/agent/tenant
├── 06-build-vs-buy/
│   ├── saas-agents.md                 # Copilot Studio/Agentforce/ServiceNow
│   ├── evaluation-criteria.md         # 9 criteria
│   ├── vendor-rfp-questions.md        # 22 questions
│   ├── exit-costs-lock-in.md          # mitigation
│   └── build-vs-buy-decision.md       # scoring matrix (W21 পুনঃপ্রয়োগ)
├── 07-architecture/
│   ├── platform-c4-context.mmd        # platform C4
│   ├── platform-c4-container.mmd      # gateways, registry, eval service
│   └── 8-layer-reference.mmd          # W21 পুনঃপ্রয়োগ
├── 08-governance/
│   ├── use-case-registry.md           # W19 পুনঃপ্রয়োগ
│   ├── approval-gate.md               # W19 পুনঃপ্রয়োগ
│   ├── eu-ai-act.md                   # W19 পুনঃপ্রয়োগ
│   └── dpdp-gdpr.md                   # W19 পুনঃপ্রয়োগ
├── 09-migration/
│   ├── 40-teams-migration-plan.md     # phased rollout
│   └── onboarding-checklist.md        # new team
├── 10-adr/
│   ├── adr-028-shared-mcp-gateway.md
│   ├── adr-029-agent-registry-mandatory.md
│   ├── adr-030-multi-tenancy-hybrid.md
│   ├── adr-031-build-not-buy.md
│   └── adr-032-...                    # ৫ম
├── 11-cost/
│   └── platform-cost-model.md         # ৪০ team — cost projection
└── 12-frameworks/
    └── enterprise-patterns.md         # EIP (W21 পুনঃপ্রয়োগ) — aggregator, wire tap, claim check
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **ID Stage 16 exit checklist — সব ৩টা টিক:**
   - *"Integration design for an agent touching 3 enterprise systems, including identity flow"* ✓ (`02-enterprise-systems/` + `03-identity/`)
   - *"Platform blueprint for multiple teams"* ✓ (`05-platform/` + `07-architecture/` + `09-migration/`)
   - *"Build vs buy scorecard for a real use case"* ✓ (`06-build-vs-buy/` + scoring matrix)
2. **ID Stage 16 build:** *"Case study 10: enterprise agent platform blueprint"* — হুবহু এই প্রজেক্টের description।
3. **W14–W21-এর সব জ্ঞান:** MCP server (W14), policy (W18), governance (W19), gateway (W20), ADR (W21) — সব platform-এ consolidate।
4. **W23-এর (Business/strategy/leadership) জন্য প্রস্তুতি:** platform blueprint → business case/ROI (W23); build vs buy → "does this need an agent?" test (W23); migration plan → discovery workshop (W23)。
5. **Demo:** ৫ মিনিট — 40-team problem → enterprise systems → identity flow → platform gates → golden path → build vs buy scorecard → migration plan → ৬ months rollout।

**বোনাস (ঐচ্ছিক):**
- **Structurizr workspace** — platform C4 model formal (W21 পুনঃপ্রয়োগ)
- **RFP sending sample** — ১টা vendor-কে (Copilot Studio) mock RFP পাঠানো + evaluation
- **Golden path starter repo** — 실제 skeleton (`git clone ... make up`)

---

## ৫টা রিচুয়াল — সপ্তাহ ২২-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `week22-enterprise-platform-blueprint/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 22: Stage 16 — enterprise agent platform blueprint (40 teams), enterprise systems integration (SAP/Salesforce/ServiceNow + legacy), SSO/SCIM/RBAC/ABAC, lakehouse + data contracts + safe text-to-SQL, shared MCP/LLM gateway, agent registry, golden path, multi-tenancy, build vs buy scorecard"।
- `week01`–`week21` অক্ষত।
- **Cumulative ADR index** (W21 থেকে) — W22-এর ৫টা ADR যোগ; মোট ~৩০।

### রিচুয়াল ২ — সাপ্তাহিক "blueprint bug" injection (adapted)
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই enterprise platform-এর বাস্তব ফাঁদ):**
1. **Agent registry-তে docs required tier-ভেদে ভুল:** `high` tier-এ `dpia` ও `threat_model` বাদ — high-risk agent deploy হলো docs ছাড়া (governance hole)। Fix — `docs_required_for("high")` = system_card + eval + threat_model + dpia।
2. **MCP gateway-তে unregistered agent allow:** Registry check বাদ — unregistered agent → tools call; policy/audit bypass। Fix — gateway-এ registration check বাধ্যতামূলক (403 if not registered)।

`bugs.md`:
```
## Bug 39 — [তারিখ]
কী ভেঙেছিল: docs_required_for("high") — threat_model + dpia বাদ
কীভাবে ধরলাম: high-risk agent (case study 8 claims) deploy হলো threat_model ছাড়া; compliance review-এ ধরা
কীভাবে ঠিক করলাম: high tier → [system_card, eval_report, threat_model, dpia]; gateway enforcement
শিক্ষা: risk tier → required docs matrix; automatic gate (gateway) না থাকলে human process slip করে

## Bug 40 — [তারিখ]
কী ভেঙেছিল: MCP gateway-তে registration check নেই — unregistered agent tools call করল
কীভাবে ধরলাম: test_unregistered_agent — rogue agent → SAP tool call succeeded; audit-এ registration নেই
কীভাবে ঠিক করলাম: gateway middleware: registry lookup → 403 if not registered
শিক্ষা: "shadow AI" prevention = gateway enforcement; registration mandatory
```

**বাইসাপ্তাহিক:** SAP Business Accelerator Hub + Salesforce API docs + ServiceNow Table API docs (skim — API surface বোঝার জন্য); Microsoft Entra Agent ID + Okta AI Agent Identity blog posts।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**adapted — scale estimation**)
**এই সপ্তাহে load test নয় — "platform scale estimation" (৪০ team)**:
- ৪০ team × average 2 agent = ৮০ agent; per agent 1000 requests/day → ৮০,০০০ req/day → ~1 req/sec avg; peak 10× = 10 RPS।
- MCP gateway calls: 80 agents × 1000 × 3 tools = 240,000 tool calls/day; peak 30 RPS।
- LLM calls: 80 × 1000 = 80,000/day → cost estimate (W19 পুনঃপ্রয়োগ) — $X/month।
- Eval runs: 80 agents × 100 golden × 1/day = 8000 evals/day — eval service capacity।
- **Bottleneck:** MCP gateway (per-backend rate limit — SAP/Salesforce), LLM gateway (provider limit — W19 পুনঃপ্রয়োগ)।
- **`docs/platform-scale-estimate.md`** — ৪০ team → RPS/cost/bottleneck।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ (**adapted — blueprint peer review**)
**বিশ নম্বর cycle।** যেকোনো একটা:
- (ক) **AI strict reviewer** — blueprint-এর উপর: "Review this enterprise platform blueprint against: enterprise systems coverage (SAP/Salesforce/ServiceNow + legacy path), identity completeness (SSO/SCIM/RBAC/ABAC + agent identity), platform design (registry, gateways, observability, golden path, multi-tenancy, chargeback), build vs buy scorecard (criteria + RFP + exit), migration plan (phased 40 teams), risk/governance (EU AI Act, DPDP), cost model — 7 sections. Be strict. Cite line numbers. Blocking vs non-blocking." — `docs/blueprint-review.md`-এ record।
- (খ) **মানুষ peer** — senior architect/engineering manager-কে blueprint পাঠান।
- (গ) **W21-এর architecture pack checklist** (পুনঃপ্রয়োগ)।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + ২-মিনিটের demo video (বাধ্যতামূলক)
`demo.md` (৩–৫ লাইন):
```
# Week 22 — Enterprise Agent Platform Blueprint (Stage 16)
কী করে: case study 10 — 40-team platform blueprint; enterprise systems integration (SAP/Salesforce/ServiceNow + legacy API→event→file→RPA); identity (SSO/SCIM/RBAC/ABAC + agent identity); data platform (lakehouse, data contracts, safe text-to-SQL); platform (agent registry, shared MCP/LLM gateway, observability/eval service, golden path, multi-tenancy, chargeback); build vs buy scorecard (Copilot Studio/Agentforce/ServiceNow vs build); migration plan (40 teams phased); ADR-028..032
কীভাবে চালাবে: cat 05-platform/golden-path.md ; cat 06-build-vs-buy/build-vs-buy-decision.md ; cat 09-migration/40-teams-migration-plan.md ; cat 07-architecture/platform-c4-container.mmd
কী ভাঙা: blueprint document (code নয়); golden path template — skeleton only (actual starter repo W23+); RFP — mock vendor evaluation (real vendor engagement নয়); SAP/Salesforce/ServiceNow API — documented, not implemented
পরের ধাপ: Week 23 — Business, strategy and leadership (discovery workshops, process mapping, use-case prioritisation, business case/ROI, stakeholder communication, design review checklist, delivery/adoption, leading teams)
```
**২ মিনিটের demo video:** 40-team problem → enterprise systems diagram → identity flow → shared MCP/LLM gateway → golden path → build vs buy scorecard → migration phases → ৬ months।

---

## সপ্তাহ ২২-এর exit gate

সপ্তাহ ২৩-এ (Business/strategy/leadership) যাওয়ার আগে **কাগজে/ডকুমেন্ট না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. **ERP/CRM/ITSM** — ৩টা system-এর ১টা করে enterprise agent use case; API type?
2. **Legacy integration** — API/event/file/RPA — পছন্দের ক্রম; "কেন RPA last resort?" (৩ যুক্তি)।
3. **MCP wrapping** — enterprise system → MCP server layered design (auth/policy/cache/audit/rate limit); tools vs resources?
4. **SSO** — OAuth2/OIDC flow (user → IdP → token → app); Entra vs Okta; group→role mapping।
5. **SCIM** — `/Users` create/update/deactivate; "employee leaves → access revoked" flow; SCIM token in Vault।
6. **RBAC vs ABAC** — পার্থক্য; hybrid policy (OPA); "employee A-র data employee B দেখবে না" — attribute-based।
7. **Entra Agent ID / Okta Agent Identity** — agent identity as first-class; delegated (user + agent) — W18 পুনঃপ্রয়োগ।
8. **Lakehouse** — Databricks vs Snowflake; agent query path (SQL gateway → result → LLM)।
9. **Data contract** — schema + semantics + SLA + breaking-change; "field rename" — version bump।
10. **Safe text-to-SQL** — semantic layer (metrics/dimensions/allowed_tables); LLM → SQL → allowlist → ABAC → EXPLAIN → row limit; "salary দেখাও" — deny।
11. **Agent registry** — fields; risk tier → required docs; gateway enforcement (unregistered → 403)।
12. **Shared MCP gateway** — ৪০ team → gateway → enterprise systems; enforce (auth/allowlist/rate/cost/audit)。
13. **Shared LLM gateway** — model routing (fast/quality/on-prem); fallback; cost tracking per team; PII redaction।
14. **Central observability + eval** — OTel traces (W17 পুনঃপ্রয়োগ); shared golden set; CI regression block; drift alert。
15. **Golden path** — starter repo (৮ component); "paved road"; deviation → ADR।
16. **Multi-tenancy** — shared/isolated/hybrid; data isolation (filter/DB); rate limit per tenant; chargeback।
17. **Chargeback** — per team/agent/tenant; line items (LLM/tool/infra/human); hard stop at 100%।
18. **Build vs buy** — SaaS agents (Copilot Studio/Agentforce/ServiceNow); ৯টা evaluation criteria; ২২টা RFP questions।
19. **Lock-in** — ৫টা type (data/prompt/integration/workflow/skill); ৫টা mitigation (portable/OTel/MCP/escape hatch)।
20. **৪০ team migration** — phased plan (pilot → 25% → 50% → 100%); onboarding checklist (new team)।

**২০-এর মধ্যে ১৩টা পারলে** সপ্তাহ ২৩-এ যান। কম হলে — বিশেষত **প্রশ্ন ৬, ১১, ১২, ১৭, ১৮** — আবার দেখে নিন, কারণ W23-এর business case (cost/ROI — ১৭), "does this need an agent?" (build vs buy — ১৮), enterprise platform blueprint (registry/gateway — ১১/১২) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| ERP (SAP), CRM (Salesforce), ITSM (ServiceNow) | ID Stage 16 "Enterprise systems" | W14/W18 পুনঃপ্রয়োগ |
| Legacy — APIs, events (Kafka), file drops, RPA last resort | ID Stage 16 "Legacy systems via..." | W8/W15 পুনঃপ্রয়োগ |
| Wrapping enterprise systems as MCP servers | ID Stage 16 "Wrapping enterprise systems as MCP servers" | W14/W18 পুনঃপ্রয়োগ |
| SSO (Entra ID / Okta) | ID Stage 16 "Enterprise identity: SSO" | W8/W18 পুনঃপ্রয়োগ |
| SCIM user sync | ID Stage 16 "Enterprise identity: SCIM user sync" | W8/W18 পুনঃপ্রয়োগ |
| RBAC vs ABAC | ID Stage 16 "Enterprise identity: Role-based and attribute-based" | W14/W18 পুনঃপ্রয়োগ |
| Agent identity (Entra Agent ID / Okta) | ID Stage 16 "Enterprise identity" | W18/W19 পুনঃপ্রয়োগ |
| Lakehouses (Databricks, Snowflake) | ID Stage 16 "Data platforms: Lakehouses" | W18 পুনঃপ্রয়োগ |
| Data contracts | ID Stage 16 "Data platforms: Data contracts" | W21 RFC পুনঃপ্রয়োগ |
| Safe text-to-SQL over semantic layer | ID Stage 16 "Data platforms: Safe text-to-SQL" | W2/W18 পুনঃপ্রয়োগ |
| Agent registry (owners + risk tiers) | ID Stage 16 "Agent platform design: Agent registry" | W19 পুনঃপ্রয়োগ, ID Stage 16 exit checklist |
| Shared tool (MCP) gateway | ID Stage 16 "Agent platform design: Shared tool gateway" | W14/W18 পুনঃপ্রয়োগ |
| Shared LLM gateway | ID Stage 16 "Agent platform design: LLM gateway" | W20 পুনঃপ্রয়োগ |
| Central observability + eval service | ID Stage 16 "Agent platform design: Central observability and eval service" | W17/W19 পুনঃপ্রয়োগ |
| Golden-path templates | ID Stage 16 "Agent platform design: Golden-path templates" | W16/W20 পুনঃপ্রয়োগ |
| Multi-tenancy | ID Stage 16 "Agent platform design: multi-tenancy" | W8/W10/W18/W19 পুনঃপ্রয়োগ |
| Chargeback | ID Stage 16 "Agent platform design: chargeback" | W19 পুনঃপ্রয়োগ |
| SaaS agents (Copilot Studio, Agentforce, ServiceNow) | ID Stage 16 "Build vs buy: SaaS agents" | W20 পুনঃপ্রয়োগ |
| Evaluation criteria + vendor RFP questions | ID Stage 16 "Build vs buy: Evaluation criteria, vendor RFP questions" | W21/W18/W19 পুনঃপ্রয়োগ |
| Exit costs and lock-in | ID Stage 16 "Build vs buy: Exit costs and lock-in" | W14/W21 পুনঃপ্রয়োগ |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **Enterprise integration design** — ERP/CRM/ITSM + legacy (API → event → file → RPA last resort); MCP server layered wrap (auth/policy/cache/audit/rate limit); identity flow (SSO Entra/Okta + SCIM sync + RBAC/ABAC hybrid + agent identity) — Stage 16 exit checklist "3 systems including identity flow"; (২) **Platform blueprint (40 teams)** — agent registry (owner + risk tier → required docs; gateway enforcement); shared MCP gateway + shared LLM gateway (W14/W20 পুনঃপ্রয়োগ); central observability/eval (W17 পুনঃপ্রয়োগ); golden path template (৮ component); multi-tenancy (shared/isolated/hybrid); chargeback (per team/agent/tenant; hard stop) — Stage 16 exit checklist "platform blueprint for multiple teams"; (৩) **Build vs buy scorecard** — SaaS agents (Copilot Studio/Agentforce/ServiceNow); ৯ criteria + ২২ RFP questions + exit/lock-in (৫ type + mitigation); weighted scoring matrix → decision (case study 6: build) — Stage 16 exit checklist "build vs buy scorecard for a real use case"। বাকি সব (RPA deep, lakehouse deep, SAP/Salesforce API deep, real vendor engagement) W23+ বা years-long — কিন্তু ওই তিনটা **Level 4-এর foundation**: W23-এর business case/ROI (platform blueprint → ROI — ২), "does this need an agent?" (build vs buy — ৩), W24-এর final showcase (enterprise blueprint — ২) — সব। আর **exit gate-এর ৬, ১১, ১২, ১৭, ১৮ নম্বর প্রশ্ন** — কাগজে লিখতে না পারলে সপ্তাহ ২৩-এ যাবেন না।

**Level 4 (Agent Architect) — W21 (Architecture thinking) + W22 (Enterprise integration & platform design) — এখন completed Stage 15 + 16। W23 (Business, strategy, leadership) + W24 (final showcase) — বাকি দুটো সপ্তাহ Level 4 সম্পূর্ণ করবে।**
