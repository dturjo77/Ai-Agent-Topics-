# সপ্তাহ ২০ — বিস্তারিত প্ল্যান

**এই সপ্তাহের এক লাইনের লক্ষ্য:** সপ্তাহ ১৬-এর capstone আর সপ্তাহ ১৭–১৯-এর eval/observability/security/governance layer-কে **বাস্তব infrastructure-এ deploy করা** — Kubernetes, Helm, Terraform, CI/CD; serverless ও managed cloud agent platforms (AWS Bedrock/AgentCore, Azure OpenAI/Foundry, Google Vertex AI); on-premise deployment (vLLM, GPU sizing, quantization, OpenShift/Rancher); air-gapped + hybrid/multi-cloud + data residency; inference performance (batching, KV cache, speculative decoding) + load testing; edge/on-device; LLM gateway; scaling to a million users — অর্থাৎ InterviewDuniya **Stage 11 — Deployment** সম্পূর্ণ করা, **Level 3 (Production Agent Engineer)**-এর শেষ ধাপ।

টপিকগুলো গুচ্ছ করে দিলাম। প্রতিটার নিচে **কী শিখবেন → কেন → যাচাই → সোর্স**। সোর্স ট্যাগ: **[ID Stage 11]** = InterviewDuniya "Deployment: cloud, on-premise and hybrid", **[120D Day 30/45]** = Docker/deployment, **[ID Q36/Q39/Q40/Q46]** = specific guide questions, **[W7/W8/W17/W18/W19]** = পুনঃপ্রয়োগ/expand, **[IND]** = ইন্ডাস্ট্রি প্র্যাকটিস।

> **সপ্তাহ ১৯-এর সাথে সংযোগ:** W19-এ governance (EU AI Act classification — "bank/healthcare high-risk → data cannot leave"), cost (cost per successful task), reliability (SLOs, fallbacks, circuit breakers), capacity forecast (tokens/GPU) — সব আছে। W20-এ সেই সিদ্ধান্তগুলো **implement** — "cloud না on-prem?" → deployment; "GPU কত?" → sizing sheet; "SLO ৯৯.৯%?" → K8s autoscaling + blue-green; "data cannot leave EU?" → data residency + air-gapped। W19-এর capacity forecast → W20-এর GPU sizing sheet; W19-এর circuit breaker/fallback → W20-এর LLM gateway routing।
>
> **W19-এ gap ছিল:** Stage 11 (Deployment) — Level 3-এর অংশ হওয়া সত্ত্বেও W17–W19-এ **skip** হয়েছিল (W17 = Stage 9–10; W18 = Stage 12; W19 = Stage 13–14)। W20-এ এটাই পূরণ হচ্ছে — **Level 3 complete**।
>
> **সতর্কতা — সবচেয়ে ভারী infrastructure সপ্তাহ:** Stage 11 ≈ ৩৫ ঘণ্টা (Level 3-এর সবচেয়ে বড় stage)। **সময় বাজেট:** ৪০% K8s/Helm/CI-CD + deployment (code heavy); ৩০% on-prem/vLLM/GPU/quantization (hands-on); ২০% inference performance + load testing; ১০% air-gapped/hybrid/gateway/scaling (concept + ছোট demo)। সব করতে না পারলে priority: (১) **K8s deployment + Helm + CI/CD** (Stage 11 exit checklist), (২) **vLLM + open-weight model** (on-prem — Stage 11 exit checklist), (৩) **GPU sizing sheet + load-test report**। **Air-gapped full setup** — concept + ছোট demo suffice (production air-gapped — W21+ বা years-long expertise)।
>
> **W21-এর (Level 4 — Architecture) জন্য প্রস্তুতি:** W20-এর deployment সিদ্ধান্ত (cloud vs on-prem, GPU sizing, inference performance) → W21-এর "trade-off analysis + ADRs + reference architecture" — সরাসরি।

---

## গুচ্ছ ১ — Deployment Basics (Kubernetes, Helm, Terraform, CI/CD)

### ১.১ Kubernetes — Pods, Deployments, Services, Ingress, Autoscaling, Secrets

**কী শিখবেন:** **Kubernetes (K8s)** = container orchestration — "কোথায় কোন container চলবে, কত replica, কীভাবে traffic আসবে":
- **Pod:** smallest unit — ১+ container; ephemeral (restart-এ নতুন IP)।
- **Deployment:** Pod-এর desired state (replicas: 3) — rolling update, rollback।
- **Service:** stable IP/DNS — Pod-এর সামনে load balancer (ClusterIP/NodePort/LoadBalancer)।
- **Ingress:** HTTP routing — domain/path → Service (TLS termination)।
- **Horizontal Pod Autoscaler (HPA):** CPU/memory/custom metric → replica বাড়ে/কমে (W19-এর SLO + traffic)।
- **ConfigMap / Secret:** env/config — secret base64 (আসল encryption নয় — W18-এর Vault পুনঃপ্রয়োগ)।
- **Namespace:** logical isolation (dev/staging/prod; tenant-ভেদে)।
```yaml
# k8s/deployment.yaml — W16-এর app
apiVersion: apps/v1
kind: Deployment
metadata: {name: pka-app}
spec:
  replicas: 3
  selector: {matchLabels: {app: pka-app}}
  template:
    metadata: {labels: {app: pka-app}}
    spec:
      containers:
        - name: app
          image: ghcr.io/user/pka-app:1.0.0
          ports: [{containerPort: 8000}]
          envFrom:
            - secretRef: {name: pka-secrets}         # W18 Vault → K8s Secret (sync)
            - configMapRef: {name: pka-config}
          resources:
            requests: {cpu: "500m", memory: "512Mi"}
            limits: {cpu: "1", memory: "1Gi"}
          livenessProbe:
            httpGet: {path: /health, port: 8000}
          readinessProbe:
            httpGet: {path: /health, port: 8000}
---
apiVersion: v1
kind: Service
metadata: {name: pka-app}
spec:
  selector: {app: pka-app}
  ports: [{port: 80, targetPort: 8000}]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: pka-app, annotations: {"cert-manager.io/cluster-issuer": "letsencrypt"}}
spec:
  tls: [{hosts: [pka.example.com], secretName: pka-tls}]
  rules:
    - host: pka.example.com
      http:
        paths:
          - {path: /, pathType: Prefix, backend: {service: {name: pka-app, port: {number: 80}}}}
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: {name: pka-app}
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: pka-app}
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource: {name: cpu, target: {type: Utilization, averageUtilization: 70}}
```
**মূল ধারণা:**
- **livenessProbe vs readinessProbe:** liveness fail → container restart; readiness fail → traffic বন্ধ (অন্য replica থেকে)।
- **Rolling update:** নতুন version ধীরে ধীরে (maxSurge/maxUnavailable) — downtime ছাড়া।
- **Secret:** base64 = encoding, encryption নয় — **Sealed Secrets/External Secrets Operator** (Vault → K8s)।
- **StatefulSet** (DB/Redis/ChromaDB — persistent identity + volume) — Deployment-এর sibling।

**কেন:** ID Stage 11-এ **"Deployment basics: Kubernetes: pods, deployments, services, ingress, autoscaling, secrets"** — প্রথম বুলেট; Stage 11 exit checklist: *"CI/CD pipeline that deploys to staging and prod with Terraform and Helm"* — সরাসরি; W16-এর docker compose → W20-এর K8s (production-scale); W17-এর SLO + autoscaling।

**যাচাই:** minikube/kind-এ deployment চালান — ৩ replica; `kubectl get pods`; Service/Ingress → `/health` 200; replica ৩→৫ (scale); liveness fail (mock) → restart; readiness fail → traffic বন্ধ।

**সোর্স:** [ID Stage 11 — "Deployment basics: Kubernetes"] + [W16 compose পুনঃপ্রয়োগ]

---

### ১.২ Helm Charts

**কী শিখবেন:** **Helm** = K8s-এর package manager — templated YAML, values, versioning:
- **Chart:** templated manifests (deployment.yaml, service.yaml, values.yaml)।
- **Values:** 환경-ভেদে (dev/staging/prod) — replicas, image tag, resource limits।
- **Release:** installed chart-এর instance (নাম + namespace)।
- **Rollback:** `helm rollback <release> <revision>` — এক কমান্ডে।
```yaml
# chart/values.yaml
replicaCount: 3
image: {repository: ghcr.io/user/pka-app, tag: "1.0.0", pullPolicy: IfNotPresent}
resources:
  requests: {cpu: "500m", memory: "512Mi"}
  limits: {cpu: "1", memory: "1Gi"}
env:
  LLM_MODEL: "gpt-4o-mini-2024-07-18"
autoscaling: {enabled: true, minReplicas: 3, maxReplicas: 20, targetCPUUtilizationPercentage: 70}
ingress: {enabled: true, host: pka.example.com}

# chart/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: {{ .Release.Name }}}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources: {{- toYaml .Values.resources | nindent 12 }}
```
```bash
# dev
helm upgrade --install pka ./chart -n dev -f values-dev.yaml
# prod
helm upgrade --install pka ./chart -n prod -f values-prod.yaml
# rollback
helm rollback pka 1 -n prod
```
**কেন:** ID Stage 11: **"Deployment basics: Helm charts"** — সরাসরি; Stage 11 exit checklist — *"Terraform and Helm"*; একই chart → dev/staging/prod (values ভিন্ন)।

**যাচাই:** এক chart — dev (replica 1) আর prod (replica 3) — `helm template` diferen; `helm rollback`।

**সোর্স:** [ID Stage 11 — "Helm charts"] + [ID Stage 11 exit checklist]

---

### ১.৩ CI/CD with GitHub Actions — Deploy to Staging & Prod

**কী শিখবেন:** W8/W17-এর GitHub Actions (test/eval) → **deploy**:
- **Pipeline:** PR → test + eval (W17) → build image → push (GHCR) → deploy staging → smoke test → manual approval (HITL — W15 পুনঃপ্রয়োগ) → deploy prod।
- **Secret:** GitHub Secrets → env; `kubeconfig` — GitHub Secrets → `~/.kube/config`।
- **Environment protection:** staging (auto), prod (manual approval — W12-এর autonomy level 2)।
```yaml
# .github/workflows/deploy.yml
name: deploy
on:
  push: {branches: [main]}
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "3.12"}
      - run: pip install -r requirements.txt
      - run: pytest tests/ --cov=app --cov-fail-under=70
      - run: python -m eval.run_subset --subset 40 --mock
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with: {registry: ghcr.io, username: ${{ github.actor }}, password: ${{ secrets.GITHUB_TOKEN }}}
      - uses: docker/build-push-action@v5
        with: {push: true, tags: "ghcr.io/${{ github.repository }}:${{ github.sha }}"}
  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - uses: azure/setup-helm@v4
      - run: echo "${{ secrets.KUBECONFIG_STAGING }}" | base64 -d > ~/.kube/config
      - run: helm upgrade --install pka ./chart -n staging --set image.tag=${{ github.sha }}
      - run: curl -f https://staging.pka.example.com/health
  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production                 # manual approval (GitHub environment protection)
    steps:
      - uses: actions/checkout@v4
      - uses: azure/setup-helm@v4
      - run: echo "${{ secrets.KUBECONFIG_PROD }}" | base64 -d > ~/.kube/config
      - run: helm upgrade --install pka ./chart -n prod --set image.tag=${{ github.sha }}
```
**কেন:** ID Stage 11 exit checklist — *"CI/CD pipeline that deploys to staging and prod with Terraform and Helm"* — সরাসরি; W8/W17-এর GitHub Actions (পুনঃপ্রয়োগ); W15-এর approval gate (পুনঃপ্রয়োগ — prod deploy)।

**যাচাই:** PR → test+eval → build → staging deploy (auto) → prod (manual approval) → rollback (`helm rollback`)। Secret leak নেই (log-এ masked — W18 পুনঃপ্রয়োগ)।

**সোর্স:** [ID Stage 11 — "Deployment basics: CI/CD with GitHub Actions"] + [W8/W17 পুনঃপ্রয়োগ]

---

### ১.৪ Infrastructure as Code — Terraform

**কী শিখবেন:** **Terraform** = infrastructure (K8s cluster, DB, buckets, IAM) declarative code-এ:
- **Provider:** AWS/GCP/Azure/K8s।
- **Resource:** cluster, node pool, RDS, VPC, IAM role।
- **State:** `.tfstate` — current infrastructure state (remote store + lock)।
- **Plan / Apply:** `terraform plan` (কী বদলাবে) → `terraform apply` (চালাও)।
```hcl
# infra/main.tf
provider "aws" {region = var.region}

module "eks" {                       # EKS cluster
  source          = "terraform-aws-modules/eks/aws"
  cluster_name    = "pka-prod"
  cluster_version = "1.30"
  vpc_id          = module.vpc.vpc_id
  subnet_ids      = module.vpc.private_subnets
  eks_managed_node_groups = {
    app = {instance_types = ["m6i.xlarge"], min_size = 3, max_size = 10, desired_size = 3}
  }
}

resource "aws_db_instance" "postgres" {
  engine            = "postgres"
  engine_version    = "16"
  instance_class    = "db.r6g.xlarge"
  allocated_storage = 100
  username          = var.db_username
  password          = var.db_password       # secret manager থেকে inject
  multi_az          = true                    # HA
}

resource "aws_s3_bucket" "docs" {bucket = "pka-docs-prod"}
```
**মূল ধারণা:**
- **State:** shared/remote (S3 + DynamoDB lock) — team-এ conflict নেই।
- **Module:** reusable (VPC/eks/db)।
- **Plan → Apply:** review → apply; `terraform destroy` সাবধান (destructive)।
- **drift:** actual infrastructure ≠ state → `plan` দেখাবে।

**কেন:** ID Stage 11: **"Infrastructure as code with Terraform"** — সরাসরি; Stage 11 exit checklist — *"with Terraform and Helm"*; W16-এর compose (dev) → W20-এর Terraform (production infrastructure)।

**যাচাই:** `terraform plan` → `apply` → EKS cluster + RDS + S3; `terraform plan` আবার — "no changes"; `destroy` — cleanup।

**সোর্স:** [ID Stage 11 — "Infrastructure as code with Terraform"] + [ID Stage 11 exit checklist]

---

### ১.৫ Dev/Staging/Prod + Blue-Green & Canary

**কী শিখবেন:** **Environment separation** (W17-এর canary পুনঃপ্রয়োগ):
- **Dev:** fast iteration — mock LLM, small DB।
- **Staging:** prod-এর mirror — real LLM, staging data; smoke test + eval।
- **Prod:** live users; protected (manual approval — W15)।
**Release patterns:**
- **Blue-green:** দুই environment (blue = বর্তমান, green = নতুন); switch traffic (DNS/Service); rollback = switch back।
- **Canary:** ৫%/২৫%/৫০%/১০০% traffic — W17-এর feature flag + auto-rollback (পুনঃপ্রয়োগ)।
- **Rolling:** K8s Deployment-এর default — ধীরে ধীরে replica replace।
```python
# deployment/blue_green.py (concept — K8s label switch)
# Traffic → Service selector: version=blue (প্রথমে)
# নতুন deployment: version=green → test → Service selector update → rollback = revert
```
**কেন:** ID Stage 11: **"Dev, staging and prod environments; blue-green and canary releases"** — সরাসরি; W17-এর canary/rollback (পুনঃপ্রয়োগ)।

**যাচাই:** ৩ environment — K8s namespace ভিন্ন; staging → prod deploy গেট (manual approval); canary ৫% → ১০০% (W17 পুনঃপ্রয়োগ)।

**সোর্স:** [ID Stage 11 — "Dev, staging and prod environments; blue-green and canary"] + [W15/W17 পুনঃপ্রয়োগ]

---

## গুচ্ছ ২ — Serverless + Managed Cloud Agent Platforms

### ২.১ Serverless Options (Lambda, Cloud Run, Azure Container Apps) — When Good/Poor for Agents

**কী শিখবেন:** **Serverless** = infrastructure ছাড়া function/container চালান — request-এ auto-scale:
- **AWS Lambda:** function; 15 মিনিট max; cold start; generous free tier।
- **Google Cloud Run:** container; request-driven; ৬০ মিনিট max; auto-scale to zero।
- **Azure Container Apps:** container; KEDA-based scaling; Dapr integration।
**কেন serverless agent-এর জন্য "good" বা "poor":**
- **Good:** stateless API endpoints (chat request), short tasks (< ৫ মিনিট), bursty traffic (auto-scale to zero — cost সাশ্রয়)।
- **Poor:** long-running agents (multi-step loop + queue — timeout), streaming (SSE — serverless timeout), heavy state (checkpointer DB), background worker (queue consumer), GPU (serverless GPU সীমিত)।
**Decision:**
- API/chat endpoint → Cloud Run/Lambda (সহজ)।
- Agent loop + tools + checkpointer → K8s (stateful, long-running)।
- Hybrid: serverless API + K8s worker (queues — W8 পুনঃপ্রয়োগ)।
```python
# Cloud Run example (container + auto-scale)
# Dockerfile — W16 পুনঃপ্রয়োগ
# deploy: gcloud run deploy pka-api --image gcr.io/proj/pka-api --region asia-south1 --allow-unauthenticated
```
**কেন:** ID Stage 11: **"Serverless options: AWS Lambda, Google Cloud Run, Azure Container Apps — Good for short tasks, poor for long-running agents"** — সরাসরি; W16-এর deployment — serverless নয় (long-running agent — W8 worker)।

**যাচাই:** এক লাইনে — "কখন serverless, কখন K8s?"; agent-এর কোন component serverless-এ চলে (API), কোনটা নয় (loop + worker)।

**সোর্স:** [ID Stage 11 — "Serverless options"] + [W8/W16 পুনঃপ্রয়োগ]

---

### ২.২ Cloud Managed Agent Platforms — AWS Bedrock & AgentCore, Azure OpenAI & Foundry, Google Vertex AI

**কী শিখবেন:** **Managed agent platform** = provider-এর সব-in-one service — "আপনি agent-এর business logic লিখুন, infrastructure provider সামলাবে":
- **AWS Bedrock + AgentCore:** Bedrock (multi-model — Claude/Llama/Titan); **AgentCore** (2025) — runtime (long-running agent), memory (session), identity, tool gateway (MCP), observability (traces) — AWS-managed।
- **Azure OpenAI + Microsoft Foundry Agent Service:** Azure OpenAI (GPT-4o ইত্যাদি); **Foundry Agent Service** — agent runtime, tools (function calling, code interpreter, file search), memory, observability — Azure-native।
- **Google Vertex AI + Gemini Enterprise Agent Platform:** Vertex AI (Gemini); Agent Platform — agent runtime, tool connectors, memory, evaluation, observability — GCP-native।
**কী দেয় (common across all):**
- **Runtime:** agent execution (long-running, HPA-like scaling)।
- **Memory:** session (thread) memory — checkpointer-এর managed version (W13/W14 পুনঃপ্রয়োগ)।
- **Identity:** agent identity (W18-এর agent-identity পুনঃপ্রয়োগ)।
- **Tool gateway:** MCP/tool connectors — managed (W14 পুনঃপ্রয়োগ)।
- **Observability:** built-in traces/dashboards (W17 পুনঃপ্রয়োগ)।
**Decision — managed platform vs self-hosted:**
- Managed = দ্রুত শুরু, ops কম, provider-lock-in, cost higher (per-token + platform fee)।
- Self-hosted (K8s + LangGraph + OTel) = control বেশি, cost কম (শুধু infra), ops বেশি।
```python
# AWS Bedrock AgentCore (concept)
# - create agent (container image)
# - configure memory (session store)
# - attach tools (MCP gateway / Lambda)
# - deploy → runtime endpoint
# - invoke: boto3 client → agent.invoke(prompt, session_id)
```
**কেন:** ID Stage 11: **"Cloud managed agent platforms"** — সরাসরি; Stage 11 exit checklist — *"Agent running on a managed cloud agent platform"*; W14-এর MCP gateway + W17-এর OTel + W18-এর identity — সব managed platform-এ built-in।

**যাচাই:** ৩টা platform — ১টা বেছে (কোনটা آزাদ/সহজ?); একই agent managed-এ deploy; "managed vs self-hosted" — ৩টা trade-off (ops/cost/control)।

**সোর্স:** [ID Stage 11 — "Cloud managed agent platforms"] + [ID Stage 11 exit checklist] + [W14/W17/W18 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৩ — On-Premise Deployment (self-host)

> **মূল কথা (ID Stage 11):** *"Architects decide where agents and models run. Many enterprises (banks, government, healthcare) cannot send data to public APIs, so on-premise skills are essential."*

### ৩.১ Why On-Premise — Data Cannot Leave, Regulation, Cost at Scale, Latency

**কী শিখবেন:** **কেন on-prem:**
- **Data cannot leave:** bank/government/healthcare — regulatory (RBI data localisation — W19 পুনঃপ্রয়োগ; HIPAA; EU AI Act + GDPR) — public LLM API-তে data পাঠানো নিষিদ্ধ।
- **Regulation:** RBI/SEBI/HIPAA (W19 পুনঃপ্রয়োগ) — audit, data residency, sovereign cloud।
- **Cost at scale:** ১০M+ request/day — cloud API $ → GPU capex amortized (break-even — W19-এর capacity forecast পুনঃপ্রয়োগ)।
- **Latency:** on-prem — internal network (৫০ms) vs API (৩০০–৮০০ms); real-time voice/agent-এ أهمية।
- **Reliability:** provider down → নিজের server; no rate limit (নিজের GPU সীমা)।
- **Control:** model version pinning (W17 পুনঃপ্রয়োগ), custom fine-tune (W4 পুনঃপ্রয়োগ)।
```python
# deployment/decision.py — cloud vs on-prem decision (W19 capacity পুনঃপ্রয়োগ)
def decide_deployment(requirements: dict) -> dict:
    """requirements = {
        "data_classification": "public"|"pii"|"regulated",
        "monthly_tokens": int,
        "p95_latency_target_ms": int,
        "monthly_budget_usd": float,
    }"""
    if requirements["data_classification"] == "regulated":
        return {"decision": "on_prem", "reason": "regulatory — data cannot leave"}
    # cost break-even (rough)
    cloud_cost = requirements["monthly_tokens"] / 1_000_000 * 2.50
    on_prem_cost = 2500  # rough GPU + ops (1×A100-month)
    if cloud_cost > on_prem_cost * 1.5:
        return {"decision": "on_prem", "reason": f"cost break-even: cloud ${cloud_cost:.0f} vs on-prem ${on_prem_cost}"}
    return {"decision": "cloud_managed", "reason": "ops burden lower"}
```
**কেন:** ID Stage 11: **"On-premise deployment: Why: data cannot leave, regulation, cost at scale, latency"** — সরাসরি; W19-এর EU AI Act/DPDP/GDPR (পুনঃপ্রয়োগ); W19-এর capacity forecast (পুনঃপ্রয়োগ)।

**যাচাই:** ৪টা কারণ — ১টা example each; "একটা bank agent — on-prem?" — decision + reason।

**সোর্স:** [ID Stage 11 — "On-premise deployment: Why"] + [W19 পুনঃপ্রয়োগ]

---

### ৩.২ Self-Hosting Open-Weight Models — Inference Servers (vLLM, SGLang, TGI, NVIDIA NIM/Triton, Ollama)

**কী শিখবেন:** **Inference server** = open-weight model চালানোর engine — high-throughput, GPU-optimized:
- **vLLM:** সবচেয়ে জনপ্রিয় — **PagedAttention** (KV cache efficient), **continuous batching** (নতুন request আসলে চলমান batch-এ যোগ), tensor parallelism (multi-GPU), OpenAI-compatible API।
- **SGLang:** দ্রুত, structured generation (JSON/grammar) ভালো।
- **TGI (Hugging Face Text Generation Inference):** production-ready — HF ecosystem।
- **NVIDIA NIM / Triton:** NVIDIA-র optimized serving — enterprise।
- **Ollama:** dev-friendly — এক 명령ে model চালান; production-এ নয় (dev/লোকাল practice)।
**vLLM example:**
```bash
# vLLM serve — OpenAI-compatible API
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --host 0.0.0.0 --port 8000 \
  --tensor-parallel-size 1 \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.90

# OpenAI-compatible client — W3/W16 পুনঃপ্রয়োগ
# base_url=http://localhost:8000/v1 — API key dummy
```
```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="not-needed")
resp = client.chat.completions.create(
    model="Qwen/Qwen2.5-7B-Instruct",
    messages=[{"role": "user", "content": "বার্ষিক ছুটির নিয়ম কী?"}],
)
```
**মূল ধারণা:**
- **PagedAttention:** KV cache page-এ ভাগ — memory waste কম (GPU memory-র ৫০% বাঁচে)।
- **Continuous batching:** এক batch শেষ হওয়ার আগেই নতুন request যোগ — throughput ৫–২০×।
- **Tensor parallelism:** বড় model একাধিক GPU-তে (70B → 2–4×A100)।
- **OpenAI-compatible API:** W3/W16-এর কোড অপরিবর্তিত (শুধু base_url বদল) — framework-agnostic (W14-এর "staying portable" পুনঃপ্রয়োগ)।
```python
# K8s deployment — vLLM + open-weight
# k8s/vllm-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: vllm-qwen}
spec:
  replicas: 1
  template:
    spec:
      nodeSelector: {"nvidia.com/gpu": "true"}
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest
          args: ["--model", "Qwen/Qwen2.5-7B-Instruct",
                 "--tensor-parallel-size", "1",
                 "--max-model-len", "8192"]
          resources:
            limits: {nvidia.com/gpu: "1"}
          ports: [{containerPort: 8000}]
```
**কেন:** ID Stage 11: **"Inference servers: vLLM, SGLang, TGI, NVIDIA NIM and Triton, Ollama for development"** — সরাসরি; Stage 11 exit checklist — *"Same agent on Kubernetes using a vLLM-served open-weight model, with no external API calls"*; W3/W16-এর OpenAI client (পুনঃপ্রয়োগ)।

**যাচাই:** vLLM + Qwen 2.5 7B (একটা GPU/ rented GPU বা локально Ollama) — `/v1/chat/completions` কাজ করে; W16-এর agent code শুধু base_url বদলে চলে; "no external API call" — network monitor/allowlist (W18 পুনঃপ্রয়োগ)।

**সোর্স:** [ID Stage 11 — "Self-hosting open-weight models: Inference servers"] + [ID Stage 11 exit checklist]

---

### ৩.৩ GPUs — VRAM, Common Cards, Estimating Memory

**কী শিখবেন:** **GPU sizing sheet** (Stage 11 exit checklist: *"GPU sizing sheet for a 70B model at your expected user load"*):
- **VRAM needed:** `(model params × bytes per param) + KV cache + overhead (20%)`
- **Bytes per param:** FP16 = 2 bytes; INT8 = 1; INT4 = 0.5।
- **KV cache:** `2 × layers × heads × head_dim × seq_len × batch × bytes` (প্রতি token; model-specific)।
- **Common GPUs:** L40S (48GB), A100 (40/80GB), H100 (80GB), H200 (141GB)।
**Calculation (70B model):**
| Precision | Model memory | KV cache (rough) | Total | GPUs needed (80GB) |
|---|---|---|---|---|
| FP16 | 70B × 2 = 140GB | ~10GB | ~165GB | 3× A100 80GB (TP=3) |
| INT8 | 70B × 1 = 70GB | ~10GB | ~85GB | 2× A100 80GB |
| INT4 | 70B × 0.5 = 35GB | ~10GB | ~50GB | 1× A100 80GB / H100 |
**KV cache (example — 7B, 32 layers, 32 heads, 128 dim, 8k context):**
- `2 × 32 × 32 × 128 × 8192 × 2 bytes ≈ 4.3GB` per sequence (FP16)।
- **Batch 32:** `4.3 × 32 ≈ 138GB` — huge! (এই জন্যই PagedAttention/batching memory-efficient)।
```python
def gpu_sizing_sheet(model_params_b: float, precision: str = "fp16",
                     context_len: int = 4096, batch_size: int = 8,
                     target_qps: float = 2.0,
                     throughput_per_gpu_qps: float = 5.0) -> dict:
    """GPU sizing sheet — rough estimate."""
    bytes_per = {"fp16": 2, "int8": 1, "int4": 0.5}[precision]
    model_gb = model_params_b * 1e9 * bytes_per / 1e9
    # KV cache (approximate — model-specific formula varies)
    # assume 7B: 32 layers, 32 heads, 128 dim → 4.3GB per seq @ 8k, FP16
    kv_per_seq_gb = (model_params_b / 7) * 2 * (context_len / 8192) * 4.3 * (2 if precision == "fp16" else 1)
    kv_gb = kv_per_seq_gb * batch_size
    overhead = 1.2
    total_gb = (model_gb + kv_gb) * overhead
    gpus_80gb = math.ceil(total_gb / 80)
    # throughput scaling — batch/GPUs
    est_qps_per_gpu = throughput_per_gpu_qps
    gpus_for_qps = math.ceil(target_qps / est_qps_per_gpu)
    return {
        "model": f"{model_params_b}B {precision}",
        "model_gb": round(model_gb, 1),
        "kv_cache_gb": round(kv_gb, 1),
        "total_gb": round(total_gb, 1),
        "gpus_80gb_min": gpus_80gb,
        "gpus_for_target_qps": gpus_for_qps,
        "gpus_total": max(gpus_80gb, gpus_for_qps) * 2,  # 2× for HA
    }

print(gpu_sizing_sheet(70, "int8", context_len=8192, batch_size=8, target_qps=10))
# → ~85GB total, 2×A100 80GB minimum, ×2 HA = 4×A100 80GB
```
**কেন:** ID Stage 11: **"GPUs: VRAM, common cards (L40S, A100, H100), estimating memory (parameters x bytes + KV cache)"** — সরাসরি; Stage 11 exit checklist — *"GPU sizing sheet for a 70B model"*; W19-এর capacity forecast (পুনঃপ্রয়োগ)।

**যাচাই:** 70B মডেল — FP16/INT8/INT4 — GPU সংখ্যা; KV cache calc; ৮k context × batch 8 — GPU عدد; HA — ×২।

**সোর্স:** [ID Stage 11 — "GPUs: VRAM, estimating memory"] + [ID Stage 11 exit checklist] + [W19 capacity পুনঃপ্রয়োগ]

---

### ৩.৪ Quantization (FP8, INT8, INT4, AWQ, GPTQ, GGUF) — Quality Trade-off

**কী শিখবেন:** **Quantization** = model weight কম bit-এ — memory কম, দ্রুত, quality (সামান্য) কম:
- **FP16 (baseline):** 2 bytes — full precision।
- **FP8:** 1 byte — Hopper/H100 GPU-তে; quality 거의 same; NVIDIA-র পছন্দ।
- **INT8:** 1 byte — عمومی; quality সামান্য কম।
- **INT4:** 0.5 byte — 2× memory সাশ্রয়; quality заметно কম (বিশেষত reasoning)।
- **AWQ (Activation-aware Weight Quantization):** INT4 method — 중요 channel রক্ষা; quality ভালো।
- **GPTQ:** INT4/INT8 method — post-training; জনপ্রিয়।
- **GGUF:** llama.cpp-এর format — CPU/Apple Silicon-এ চলে (dev/লোকাল — W15-এর Ollama পুনঃপ্রয়োগ)।
**Quality trade-off (rough):**
| Precision | VRAM | Quality vs FP16 | Use case |
|---|---|---|---|
| FP16 | 100% | baseline | quality-critical |
| FP8 | 50% | ~99% | production-friendly |
| INT8 | 50% | ~97–98% | common |
| INT4/AWQ | 25% | ~95% (task-dependent) | memory-bound |
```python
# vLLM quantization
# vllm serve Qwen/Qwen2.5-7B-Instruct-AWQ --quantization awq
# evaluate — W17-এর eval পুনঃপ্রয়োগ
def eval_quantized_vs_baseline(golden_set, baseline_results, quantized_results):
    """W17-এর eval — quantized model quality drop measurable."""
    base_success = compute_success_rate(baseline_results)
    quant_success = compute_success_rate(quantized_results)
    return {
        "baseline": base_success,
        "quantized": quant_success,
        "delta": quant_success - base_success,
        "within_tolerance": abs(quant_success - base_success) < 0.03,  # 3% tolerance
    }
```
**কেন:** ID Stage 11: **"Quantization (FP8, INT8, INT4, AWQ, GPTQ, GGUF) and its quality trade-off"** — সরাসরি; W17-এর eval (পুনঃপ্রয়োগ — quantized model quality); Stage 11 exit checklist — GPU sizing (quantized)।

**যাচাই:** 70B INT8/INT4 — GPU সংখ্যা কমে; W17-এর eval — quality delta; "FP8 vs INT4 — কখন কোনটা"।

**সোর্স:** [ID Stage 11 — "Quantization and its quality trade-off"] + [W17/W15 পুনঃপ্রয়োগ]

---

### ৩.৫ On-Premise Kubernetes (OpenShift, Rancher, NVIDIA GPU Operator) + Self-Hosted Vector DB/Observability

**কী শিখবেন:** **Enterprise K8s distribution** (bare-metal on-prem):
- **OpenShift (Red Hat):** enterprise K8s — security-hardened, SCC (Security Context Constraints), UI; regulated industries-এ জনপ্রিয়।
- **Rancher (SUSE):** multi-cluster K8s management — 여러 cluster এক জায়গায়।
- **NVIDIA GPU Operator:** K8s-এ GPU scheduling — device plugin, driver, monitoring — GPU-এর Pod-এ `nvidia.com/gpu: 1` resource।
**Self-hosted supporting services:**
- **Vector DB:** **Milvus** (W9/W10 পুনঃপ্রয়োগ — self-hosted; ChromaDB production-এ সীমিত); Qdrant (self-hosted)।
- **Observability:** **Langfuse** (W17 পুনঃপ্রয়োগ — self-hosted); Prometheus + Grafana; OTel collector।
- **LLM gateway:** LiteLLM proxy (W4 পুনঃপ্রয়োগ — self-hosted)।
```yaml
# NVIDIA GPU Operator (K8s)
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: vllm
      resources:
        limits: {nvidia.com/gpu: "1"}     # GPU Operator schedule করে
```
**কেন:** ID Stage 11: **"On-premise Kubernetes: OpenShift, Rancher, NVIDIA GPU Operator; Self-hosted vector DB and observability (Milvus, Langfuse)"** — সরাসরি; W9/W10 (Milvus/CromaDB পুনঃপ্রয়োগ), W17 (Langfuse পুনঃপ্রয়োগ)।

**যাচাই:** GPU Operator — Pod-এ GPU resource; Langfuse self-hosted — traces (W17 পুনঃপ্রয়োগ); Milvus self-hosted — ChromaDB-র migration।

**সোর্স:** [ID Stage 11 — "On-premise Kubernetes; Self-hosted vector DB and observability"] + [W9/W17 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৪ — Air-Gapped, Hybrid/Multi-Cloud, Data Residency

### ৪.১ Air-Gapped Environments (no internet access)

**কী শিখবেন:** **Air-gapped** = সম্পূর্ণ নেটওয়ার্ক-bিচ্ছিন্ন (bank/military/সরকার):
- **Internal model registry:** model weights/container image — internal registry (Harbor/Artifactory) থেকে।
- **Internal container registry:** Docker image pull — internal registry; `imagePullPolicy: IfNotPresent`।
- **No external API calls:** OpenAI/Anthropic API **নিষিদ্ধ** — সব on-prem (vLLM + open-weight)।
- **Offline patching:** security patch — air-gapped transfer (USB/diode — signed); predictable cadence।
- **Dependency mirror:** pip/npm packages — internal mirror (Nexus/Artifactory)।
**Checklist:**
```markdown
# docs/air_gapped_checklist.md
- [ ] Model weights — internal registry; no public download
- [ ] Container images — internal registry (Harbor); signed
- [ ] Python packages — internal PyPI mirror (Nexus/Artifactory)
- [ ] No external API calls — network egress blocklist (W18 পুনঃপ্রয়োগ)
- [ ] DNS/NTP — internal only
- [ ] Certificates — internal CA
- [ ] Updates — signed transfer; documented process
- [ ] Monitoring — internal Prometheus/Grafana/Langfuse
```
**কেন:** ID Stage 11: **"Air-gapped environments: No internet access at all; Internal model and container registries; No external API calls; Offline patching and updates"** — সরাসরি; W18-এর egress blocklist (পুনঃপ্রয়োগ); W19-এর regulated industry (পুনঃপ্রয়োগ)।

**যাচাই:** Mock air-gapped — network egress block → API call fail; internal registry থেকে image; checklist।

**সোর্স:** [ID Stage 11 — "Air-gapped environments"] + [W18 পুনঃপ্রয়োগ]

---

### ৪.২ Hybrid & Multi-Cloud + Data Residency

**কী শিখবেন:** **Hybrid** = sensitive on-prem + rest cloud:
- **Data classification → routing:** PII/regulated → on-prem (vLLM); public/general → cloud (GPT-4o)।
- **LLM gateway routing by sensitivity** (W4-এর gateway পুনঃপ্রয়োগ): `classification="regulated"` → on-prem; `"public"` → cloud।
- **Multi-cloud:** AWS + GCP (vendor redundancy — W19-এর fallback পুনঃপ্রয়োগ); data residency-ভেদে ভিন্ন region।
**Data residency:**
- **India DPDP Act (W19 পুনঃপ্রয়োগ):** payment/financial data India-তে (RBI data localisation)।
- **EU (GDPR):** EU user data EU region-এ (adequacy/SCC — W19 পুনঃপ্রয়োগ)।
- **Implementation:** data store region-pinned; LLM provider region-pinned (e.g., Azure OpenAI EU region); cross-region replication নয়।
```python
# hybrid/llm_router.py — W4 পুনঃপ্রয়োগ + W18 পুনঃপ্রয়োগ
def route_llm_by_sensitivity(data_class: str, prompt: str) -> dict:
    if data_class == "regulated":
        return call_vllm_onprem(prompt, model="Qwen2.5-7B")     # on-prem
    if data_class == "pii":
        # PII → redact (W18 পুনঃপ্রয়োগ) → cloud
        redacted, _ = redact_pii(prompt)
        return call_cloud_llm(redacted, model="gpt-4o-mini")
    return call_cloud_llm(prompt, model="gpt-4o-mini")          # public

# data residency — region pinning
RESIDENCY = {
    "eu_user": {"cloud_region": "eu-central-1", "db_region": "eu-central-1"},
    "india_user": {"cloud_region": "ap-south-1", "db_region": "ap-south-1"},
}
```
**কেন:** ID Stage 11: **"Hybrid and multi-cloud: Sensitive data on-premise, the rest in cloud; LLM gateway routing by data sensitivity; Data residency (India DPDP Act, EU)"** — সরাসরি; W4-এর gateway (পুনঃপ্রয়োগ); W19-এর DPDP/GDPR (পুনঃপ্রয়োগ)।

**যাচাই:** regulated data → on-prem (network log); PII redact → cloud; region pinning — EU user → EU region।

**সোর্স:** [ID Stage 11 — "Hybrid and multi-cloud"] + [W4/W18/W19 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৫ — Inference Performance + Load Testing

### ৫.১ Batching, KV Cache, Streaming

**কী শিখবেন:** **Inference performance** — throughput (tokens/sec) + latency (ms):
- **Batching:** একাধিক request একসাথে — GPU utilization বাড়ে (throughput ×); **continuous batching** (vLLM) — নতুন request চলমান batch-এ যোগ।
- **KV cache:** attention-এর key/value — পুনরায় compute নয়; memory দরকার (সাইজিং — গুচ্ছ ৩.৩ পুনঃপ্রয়োগ); **prefix cache** — একই system prompt — reuse (W19-এর prompt caching পুনঃপ্রয়োগ)।
- **Streaming:** token-by-token — user-perceived latency কম (W7/W14 পুনঃপ্রয়োগ) — throughput-এ পরিবর্তন নয়।
**মাপ:**
- **TTFT (time to first token):** streaming-এ প্রথম token কত দ্রুত — real-time voice/chat-এ critical।
- **TPOT (time per output token):** token-to-token।
- **Throughput:** tokens/sec per GPU (batch-এর সাথে বাড়ে)।
**Optimization:**
- Batch বাড়ান — throughput বাড়ে, latency বাড়ে (trade-off)।
- `--gpu-memory-utilization` vLLM — KV cache-র জন্য memory allot (০.৯ = ৯০%)।
- Quantization (গুচ্ছ ৩.৪ পুনঃপ্রয়োগ) — memory কম, দ্রুত।

**কেন:** ID Stage 11: **"Inference performance: Batching, KV cache, streaming"** — সরাসরি; Stage 11 exit checklist — *"Load-test report with p95 latency and tokens per second"*; W7/W14-এর streaming (পুনঃপ্রয়োগ); W19-এর latency SLO।

**যাচাই:** vLLM — batch ১ vs ৮ — throughput; TTFT/TPOT; streaming vs non-streaming।

**সোর্স:** [ID Stage 11 — "Inference performance: Batching, KV cache, streaming"] + [ID Stage 11 exit checklist]

---

### ৫.২ Prompt Caching & Speculative Decoding

**কী শিখবেন:** **Advanced optimization:**
- **Prompt caching (W19 পুনঃপ্রয়োগ — server-side):** vLLM prefix cache — একই system prompt/prompt prefix → KV cache reuse → TTFT কম, throughput বাড়ে। (`--enable-prefix-caching` vLLM-এ default)।
- **Speculative decoding:** ছোট "draft" model দিয়ে چند token predict → বড় model verify → accept/reject — **2–3× দ্রুত** (quality অপরিবর্তিত; stochastic accept)।
- **Throughput vs latency:** batch বড় → throughput ↑, latency ↑; real-time → batch ছোট; batch API → throughput maximize।
**কেন:** ID Stage 11: **"Prompt caching and speculative decoding; Throughput vs latency"** — সরাসরি; W19-এর prompt caching (পুনঃপ্রয়োগ); W7-এর latency।

**যাচাই:** vLLM prefix caching — একই prompt ২ বার — TTFT কম; speculative decoding (vLLM-এ `--speculative-model`) — throughput।

**সোর্স:** [ID Stage 11 — "Prompt caching and speculative decoding; Throughput vs latency"] + [W19 পুনঃপ্রয়োগ]

---

### ৫.৩ Load Testing (Locust, k6)

**কী শিখবেন:** **Load testing** — production-এর আগে চাপে পরীক্ষা:
- **Locust:** Python-based — `locustfile.py` — scenario, user count, ramp-up; web UI + CLI।
- **k6:** Go-based — JS script; tinggi throughput; cloud option।
- **Metrics:** RPS (requests/sec), p50/p95/p99 latency, error rate, throughput (tokens/sec), TTFT।
- **Scenario:** normal load, spike (sudden 10×), soak (৮ ঘণ্টা), stress (break point)।
```python
# load_test/locustfile.py
from locust import HttpUser, task, between

class AgentUser(HttpUser):
    wait_time = between(1, 3)

    def on_start(self):
        # login → JWT (W8 পুনঃপ্রয়োগ)
        r = self.client.post("/auth/login", json={"username": "user", "password": "pass"})
        self.token = r.json()["access_token"]
        self.headers = {"Authorization": f"Bearer {self.token}"}

    @task(3)
    def query(self):
        self.client.post("/chat", json={"message": "বার্ষিক ছুটি কত দিন?"},
                         headers=self.headers, timeout=30)

    @task(1)
    def stream(self):
        with self.client.post("/chat/stream", json={"message": "ছুটি কত দিন?"},
                              headers=self.headers, stream=True) as resp:
            for line in resp.iter_lines():
                pass
```
```bash
# run
locust -f locustfile.py --host=https://staging.pka.example.com \
  --users 100 --spawn-rate 10 --run-time 5m --headless
```
**Stage 11 exit checklist: *"Load-test report with p95 latency and tokens per second"*** — সরাসরি।
**Report (`load_test/report.md`):**
```
Users: 100 → 500 → 1000
RPS: 25 → 120 → 230
p50: 500ms → 800ms → 1500ms
p95: 1.2s → 2.5s → 4.8s
Error rate: 0% → 0.1% → 1.2% (429 rate limit)
Tokens/sec: 1200 → 5000 → 8000
Bottleneck: vLLM batch limit → add GPU / scale replicas
```
**কেন:** ID Stage 11: **"Load testing with Locust or k6"** — সরাসরি; Stage 11 exit checklist — *"Load-test report with p95 latency and tokens per second"*; W17-এর dashboard (পুনঃপ্রয়োগ)।

**যাচাই:** Locust ১০০ user → RPS/p95/tokens-sec; bottleneck identify; GPU/replica scale → improvement।

**সোর্স:** [ID Stage 11 — "Load testing with Locust or k6"] + [ID Stage 11 exit checklist] + [W17 পুনঃপ্রয়োগ]

---

## গুচ্ছ ৬ — Edge/On-Device + LLM Gateway + Scaling

### ৬.১ Edge & On-Device (small models on laptops/phones)

**কী শিখবেন:** **Edge/on-device** = LLM device-এ (লaptop/phone) — network ছাড়া:
- **Small model:** 1B–8B (Llama 3.2 1B/3B, Qwen 2.5 1.5B/3B, Gemma 2 2B/9B, Phi-3 mini)।
- **Runtime:** llama.cpp (GGUF — CPU/Metal/CUDA), Ollama (dev), MLX (Apple), ONNX Runtime।
- **কখন:** privacy (data device ছাড়ে না), offline (airplane/remote), latency (no network round-trip), cost (no API fee)।
- **কখন নয়:** complex reasoning (গুণমান কম), big context, multimodal-heavy।
- **Example:** phone-এ offline note search/summarization; laptop-এ coding assistant (Continue/Cursor локально)।
```python
# on-device — Ollama (W15 পুনঃপ্রয়োগ)
# ollama run qwen2.5:3b
# localhost:11434 — OpenAI-compatible API-র মতোই (W3/W16 পুনঃপ্রয়োগ)
```
**কেন:** ID Stage 11: **"Edge and on-device: Small models on laptops and phones, when they fit"** — সরাসরি; W15-এর локальный Ollama (পুনঃপ্রয়োগ)।

**যাচাই:** ৩B 모ডেল lokal — latency; "edge-এ ৭B বনাম cloud 70B — কখন কোনটা?"।

**সোর্স:** [ID Stage 11 — "Edge and on-device"] + [W15 পুনঃপ্রয়োগ]

---

### ৬.২ LLM Gateway (deep — Q36)

**কী শিখবেন:** W4-এর gateway (LiteLLM/OpenRouter) → W19-এর routing by sensitivity → W20-এর **production LLM gateway**:
- **Central point:** সব LLM call → gateway → provider (OpenAI/Anthropic/Bedrock/vLLM on-prem)।
- **কী দেয়:** provider routing (cost/sensitivity/latency), fallback (W19 পুনঃপ্রয়োগ), retry (W3 পুনঃপ্রয়োগ), rate limit (W8 পুনঃপ্রয়োগ), cost tracking (W17 পুনঃপ্রয়োগ), caching (W19 পুনঃপ্রয়োগ), PII redaction (W18 পুনঃপ্রয়োগ), audit (W18 পুনঃপ্রয়োগ)।
- **Implementation:** LiteLLM proxy (self-host) বা cloud gateway (Bedrock/Portkey)।
**Gateway routing rules:**
```yaml
# litellm-config.yaml — W4/W19 পুনঃপ্রয়োগ
model_list:
  - model_name: "fast"            # cheap
    litellm_params: {model: "openai/gpt-4o-mini-2024-07-18", api_key: "env:OPENAI_API_KEY"}
  - model_name: "quality"         # expensive
    litellm_params: {model: "openai/gpt-4o-2024-08-06"}
  - model_name: "onprem-qwen"     # regulated data
    litellm_params: {model: "openai/Qwen2.5-7B", api_base: "http://vllm:8000/v1"}

router_settings:
  routing_strategy: "latency-based"
  fallbacks: [{"fast": ["quality"]}, {"quality": ["fast"]}]
  retry_policy: {max_retries: 3, backoff: "exponential"}
  enable_pre_call_checks: true    # rate limit / budget
```
```python
# gateway call — W4/W16 পুনঃপ্রয়োগ
from litellm import completion
resp = completion(
    model="fast",                                  # routing decision
    messages=messages,
    metadata={"user_id": user.id, "data_class": "public"},
)
# gateway: cost tracking, fallback, retry, audit — all automatic
```
**কেন:** ID Stage 11 Q36 — **"The LLM gateway"** — সরাসরি; W4-এর gateway (পুনঃপ্রয়োগ); W19-এর cost/reliability (পুনঃপ্রয়োগ); W18-এর PII/audit (পুনঃপ্রয়োগ)।

**যাচাই:** LiteLLM proxy — ৩ model (fast/quality/on-prem); routing (data_class → on-prem); fallback (fast down → quality); cost tracking।

**সোর্স:** [ID Stage 11 Q36 — "The LLM gateway"] + [W4/W17/W18/W19 পুনঃপ্রয়োগ]

---

### ৬.৩ Scaling to a Million Users (Q46)

**কী শিখবেন:** **Scaling** — ১M user → bottleneck কোথায়:
- **API layer:** HPA (K8s — গুচ্ছ ১.১ পুনঃপ্রয়োগ) + load balancer + CDN (static)।
- **LLM layer:** rate limit (W8 পুনঃপ্রয়োগ); batching (vLLM — গুচ্ছ ৫.১ পুনঃপ্রয়োগ); model routing (W19 পুনঃপ্রয়োগ); GPU pool।
- **DB:** read replica, connection pool, partitioning (Postgres — W8 পুনঃপ্রয়োগ)।
- **Vector DB:** Milvus/Qdrant (cluster); HNSW index (W9/W10 পুনঃপ্রয়োগ)।
- **Cache:** Redis cluster (W8 পুনঃপ্রয়োগ); prompt caching (W19 পুনঃপ্রয়োগ)।
- **Queue:** Kafka/RabbitMQ (W8 পুনঃপ্রয়োগ) — ingestion/background।
- **Cost:** per-user budget/chargeback (W19 পুনঃপ্রয়োগ)。
- **Multi-tenant:** namespace/isolation (K8s); per-tenant quota।
**Estimate (rough):**
- ১M DAU → ৫M request/day → ৫৮ RPS avg, ২০০ peak।
- Tokens: ৫M × ৩k = ১৫B/day → cloud cost; on-prem GPU।
**Bottleneck क्रम:** API → LLM → DB → Vector DB।
```python
# scaling/estimate.py
def scaling_estimate(dau: int, requests_per_user_day: int = 5,
                     tokens_per_request: int = 3000,
                     peak_multiplier: float = 4.0) -> dict:
    daily_req = dau * requests_per_user_day
    avg_rps = daily_req / 86400
    peak_rps = avg_rps * peak_multiplier
    daily_tokens = daily_req * tokens_per_request
    return {
        "daily_requests": daily_req,
        "avg_rps": round(avg_rps, 1),
        "peak_rps": round(peak_rps, 1),
        "daily_tokens_billions": round(daily_tokens / 1e9, 2),
        "monthly_tokens_billions": round(daily_tokens * 30 / 1e9, 2),
    }
```
**কেন:** ID Stage 11 Q46 — **"Scaling to a million users"** — সরাসরি; W8-এর queues/Redis, W9/W10-এর vector DB, W17-এর dashboards, W19-এর cost/budgets — সব scaling-এ।

**যাচাই:** ১M DAU — RPS/tokens estimate; bottleneck (API/LLM/DB/vector); scale plan (HPA/GPU/read replica)।

**সোর্স:** [ID Stage 11 Q46 — "Scaling to a million users"] + [W8/W9/W10/W17/W19 পুনঃপ্রয়োগ]

---

## সপ্তাহ ২০-এর প্র্যাকটিস প্রজেক্ট

**যা বানাবেন:** **Deploy the Same Agent Twice** — Stage 11 build: *"Deploy the same agent twice: on a managed cloud platform, and on Kubernetes with an open-weight model served by vLLM (a rented GPU, or Ollama locally for practice)."*

**কাঠামো:**
```
week20-deployment/
├── k8s/
│   ├── base/
│   │   ├── deployment.yaml         # app
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   ├── hpa.yaml
│   │   ├── postgres-statefulset.yaml
│   │   ├── redis-statefulset.yaml
│   │   └── chroma-statefulset.yaml
│   ├── vllm/
│   │   └── vllm-qwen.yaml          # vLLM + Qwen 2.5 7B (GPU)
│   ├── overlays/                   # Kustomize (Helm-এর বিকল্প — ছোট)
│   └── helm/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-dev.yaml
│       ├── values-prod.yaml
│       └── templates/
├── terraform/
│   ├── main.tf                     # EKS + RDS + S3 (cloud)
│   ├── variables.tf
│   └── outputs.tf
├── ci/
│   └── .github/workflows/deploy.yml # test → build → staging → prod (manual approval)
├── cloud_managed/
│   ├── bedrock_agentcore.md        # deployment notes (concept + steps)
│   ├── azure_foundry.md
│   └── vertex_ai.md
├── onprem/
│   ├── vllm_setup.sh               # vLLM serve Qwen 2.5
│   ├── ollama_local.md             # dev/локально practice
│   ├── gpu_sizing_sheet.py         # 70B model — FP16/INT8/INT4
│   ├── gpu_sizing_sheet.md         # output
│   ├── quantization_eval.py        # W17 eval — FP16 vs INT8 vs INT4
│   └── self_hosted/
│       ├── milvus.md
│       └── langfuse.md
├── air_gapped/
│   └── checklist.md                # W19/W18 পুনঃপ্রয়োগ
├── hybrid/
│   ├── llm_router.py               # data sensitivity → on-prem/cloud
│   └── residency.md                # DPDP/GDPR region pin
├── gateway/
│   ├── litellm-config.yaml         # fast/quality/on-prem
│   └── gateway_demo.py             # routing + fallback + cost
├── load_test/
│   ├── locustfile.py               # 100 → 1000 users
│   ├── report.md                   # p95, tokens/sec, bottleneck
│   └── k6_script.js                # (ঐচ্ছিক)
├── capacity/
│   ├── forecast.py                 # W19 পুনঃপ্রয়োগ — 6 month
│   └── scaling_1m_users.md         # Q46
├── edge/
│   └── on_device.md                # small model — локально
├── tests/
│   ├── test_gpu_sizing.py          # 70B INT8/INT4 GPU count
│   ├── test_quantization.py        # eval delta
│   ├── test_gateway.py             # routing + fallback + cost
│   ├── test_scaling.py             # 1M DAU estimate
│   └── test_hybrid_routing.py      # sensitivity → on-prem
├── docs/
│   ├── deployment-architecture.mmd # cloud + on-prem + hybrid
│   ├── cloud_vs_onprem.md          # Stage 11 exit: written comparison
│   └── adr/
│       ├── adr-001-k8s-over-serverless.md
│       ├── adr-002-vllm-over-other.md
│       ├── adr-003-cloud-managed-for-public.md
│       └── adr-004-onprem-for-regulated.md
├── demo.md
├── bugs.md
├── README.md
├── requirements.txt
├── .env.example
└── .gitignore
```

**কেন এই প্রজেক্ট (portfolio value):**

1. **InterviewDuniya Stage 11 exit checklist — সব ৬টা টিক:**
   - *"CI/CD pipeline that deploys to staging and prod with Terraform and Helm"* ✓ (`terraform/` + `k8s/helm/` + `ci/deploy.yml`)
   - *"Agent running on a managed cloud agent platform"* ✓ (`cloud_managed/` — Bedrock/Foundry/Vertex)
   - *"Same agent on Kubernetes using a vLLM-served open-weight model, with no external API calls"* ✓ (`k8s/vllm/` + `onprem/vllm_setup.sh` — base_url → local vLLM; egress block)
   - *"GPU sizing sheet for a 70B model at your expected user load"* ✓ (`gpu_sizing_sheet.md`)
   - *"Load-test report with p95 latency and tokens per second"* ✓ (`load_test/report.md`)
   - *"Written cloud vs on-premise comparison of cost and trade-offs"* ✓ (`docs/cloud_vs_onprem.md`)
2. **120D Day 30/45 "Docker"** — পুনঃপ্রয়োগ + expand (K8s/Helm/Terraform)।
3. **W19-এর capacity forecast + cost model** — W20-এর GPU sizing sheet + cloud vs on-prem।
4. **W16-এর capstone** — একই agent 두 deployment (cloud + on-prem)।
5. **Demo:** `helm template` diff (dev vs prod); K8s deploy — ৩ replica; vLLM local (Qwen 2.5) — agent চলে; GPU sizing sheet; Locust load test; LiteLLM gateway routing; ১M user scaling — ৫ মিনিট।

**বোনাস (ঐচ্ছিক):**
- **AWS Bedrock AgentCore live** — ১টা agent deploy (managed) — Stage 11 exit checklist-এর "managed cloud agent platform"
- **k6 script** — Locust-এর সাথে তুলনা
- **Milvus deployment** — ChromaDB → Milvus migration (W9/W10 পুনঃপ্রয়োগ)
- **Ollama локально** — vLLM ছাড়া ভিন্ন demo (dev/local)

---

## ৫টা রিচুয়াল — সপ্তাহ ২০-এ কীভাবে ফলো করবেন

### রিচুয়াল ১ — ক্রমবর্ধমান রিপো
- `week20-deployment/` — উপরের কাঠামো।
- **অন্তত একটা branch + PR** — PR description: "Week 20: Stage 11 deployment — K8s + Helm + Terraform + CI/CD (staging/prod); managed cloud platform; on-prem vLLM + Qwen 2.5; GPU sizing 70B; quantization eval; air-gapped + hybrid + residency; inference performance; load test; LLM gateway; 1M-user scaling"।
- `week01`–`week19` অক্ষত।
- README-এ **Mermaid diagram**: `user → Ingress → K8s (API + worker) → LLM gateway (LiteLLM) → {cloud managed | on-prem vLLM}; Postgres + Redis + ChromaDB/Milvus; OTel → Langfuse; Terraform → AWS/GCP; CI → GHCR → Helm (staging → prod)`।

### রিচুয়াল ২ — সাপ্তাহিক bug injection
**এই সপ্তাহে ২টা bug ঢোকান (দুটোই deployment/inference-এর বাস্তব ফাঁদ):**
1. **vLLM `--max-model-len` কম:** context window ৮k, `--max-model-len 2048` — W16-এর RAG-এ retrieved chunks + history > ২০৪৮ → truncation/error। Logs-এ "context length exceeded"।
2. **HPA targetCPUUtilization সীমা বাড়তি বা limits না দেওয়া:** `limits` নেই → Pod OOM → crash loop (K8s)। বা HPA ৭০% CPU → traffic spike-এ scale ধীরে — latency SLO (W19 পুনঃপ্রয়োগ) ভাঙে।

`bugs.md`:
```
## Bug 35 — [তারিখ]
কী ভেঙেছিল: vLLM --max-model-len 2048 — RAG prompt (chunks + history + system) > 2048 → truncation/error
কীভাবে ধরলাম: agent query → 400 "context length exceeded"; trace-এ input_tokens > 2048
কীভাবে ঠিক করলাম: --max-model-len 8192 (W16-এর context window-এর সাথে মিলিয়ে)
শিক্ষা: self-hosted-এ context window সীমা নিজে manage; W3/W19-এর context budget পুনঃপ্রয়োগ

## Bug 36 — [তারিখ]
কী ভেঙেছিল: K8s Deployment-এ resources.limits নেই — Pod OOM Killed (CrashLoopBackOff)
কীভাবে ধরলাম: load test — 100 user → Pod restart; kubectl describe pod — OOMKilled; replicas টিকে না
কীভাবে ঠিক করলাম: resources.limits (cpu/memory) + HPA tuning
শিক্ষা: K8s-এ limits/requests обязательны; OOM → crash loop; W19-এর SLO ভেঙে যায়
```

**বাইসাপ্তাহিক:** vLLM documentation (PagedAttention + continuous batching + OpenAI-compatible API) + Kubernetes official tutorial (deployment/service/ingress/HPA) + Helm getting started।

### রিচুয়াল ৩ — ১০x/১০০x টেস্ট (**official চলছে**)
- **Locust load test:** ১০০ → ৫০০ → ১০০০ users; RPS/p50/p95/p99/tokens-sec/error rate — `load_test/report.md`।
- **vLLM throughput:** batch ১ vs ৮ vs ৩২ — tokens/sec; TTFT; GPU utilization।
- **Quantization eval:** ৭০B FP16 vs INT8 vs INT4 — GPU عدد + W17-এর eval quality delta।
- **Gateway:** ১০০ call — routing distribution (fast/quality/on-prem); fallback rate; cost saved (W19 পুনঃপ্রয়োগ)।
- **Scaling:** ১M DAU — RPS/tokens estimate; bottleneck identify।

### রিচুয়াল ৪ — বাহ্যিক কোড রিভিউ
**আঠারো নম্বর cycle।** যেকোনো একটা:
- (ক) AI-কে strict rubric: "K8s manifests (probes, resources, HPA, secret handling), Helm chart correctness (values per env, rollback), Terraform (state, modules, secret handling), CI/CD (test → build → staging → prod manual approval), vLLM deployment (GPU, context length, quantization), GPU sizing sheet (70B — arithmetic honest), load test (realistic, bottleneck), gateway (routing + fallback + cost), hybrid routing (sensitivity — on-prem/cloud), air-gapped checklist, cloud vs on-prem comparison honest — এই ৯-এ `week20-deployment/` review করো; line number সহ; শুধু praise নয়" — তারপর যাচাই।
- (খ) Reddit/GitHub-এ PR/issue comment (K8s/vLLM/deployment নিয়ে)।
- (গ) partner swap review।

### রিচুয়াল ৫ — সাপ্তাহিক demo note + ২-মিনিটের demo video (বাধ্যতামূলক)
`demo.md` (৩–৫ লাইন):
```
# Week 20 — Deployment: Cloud, On-Premise, Hybrid (Stage 11 — Level 3 COMPLETE)
কী করে: K8s + Helm + Terraform + CI/CD (staging → prod manual approval); managed cloud (Bedrock/Foundry/Vertex concept); on-prem vLLM + Qwen 2.5; GPU sizing sheet 70B (FP16/INT8/INT4); quantization eval; air-gapped checklist; hybrid LLM gateway routing by sensitivity; data residency (DPDP/GDPR); batching + KV cache + speculative decoding; Locust load test; LLM gateway (LiteLLM); 1M-user scaling
কীভাবে চালাবে: helm upgrade --install pka ./k8s/helm -n prod ; kubectl get pods ; python onprem/gpu_sizing_sheet.py ; locust -f load_test/locustfile.py --headless -u 500 ; cat docs/cloud_vs_onprem.md
কী ভাঙা: managed platform live deployment — একটাতে (Bedrock/Foundry/Vertex) enough; air-gapped — concept + checklist (production air-gapped — years of expertise); GPU sizing — rough estimate (model-specific KV cache formula varies); Locust — staging-এ (real GPU vLLM ছাড়া mock)
পরের ধাপ: Week 21 — Level 4 begins: Architecture thinking (NFRs, trade-offs, C4 diagrams, ADRs, reference architecture, enterprise integration, platform design, business case/ROI, leadership)
```
**২ মিনিটের demo video:** Helm template (dev vs prod) → K8s deploy (replica 3 + HPA) → vLLM local (Qwen 2.5) → agent works (no external API) → GPU sizing sheet → Locust load test → LiteLLM gateway routing → cloud vs on-prem comparison।

---

## সপ্তাহ ২০-এর exit gate

সপ্তাহ ২১-এ (Level 4: Architecture) যাওয়ার আগে **কোড না দেখে** উত্তর দিতে পারলে তবেই এগোবেন:

1. K8s — Pod vs Deployment vs Service vs Ingress — এক লাইনে; livenessProbe vs readinessProbe?
2. HPA — কোন metric-এ scale? `limits`/`requests` না দিলে কী হয়?
3. Helm — chart/values/release; dev vs prod (values ভিন্ন); rollback?
4. Terraform — plan vs apply; state; `destroy` কেন সাবধান?
5. CI/CD — staging → prod manual approval কেন? W15-এর approval পুনঃপ্রয়োগ?
6. Serverless — agent-এ কখন good (API), কখন poor (long loop)? ৩টা উদাহরণ।
7. Managed agent platform — Bedrock/Foundry/Vertex — কী দেয় (runtime/memory/identity/tool gateway/observability)?
8. On-premise — ৪টা কারণ (data/regulation/cost/latency); W19-এর কোন rule-এর সাথে মেলে?
9. vLLM — PagedAttention + continuous batching + OpenAI-compatible API — ৩টা লাভ; W16-এর agent code কেন অপরিবর্তিত?
10. GPU sizing — 70B INT8 = কত GB? কত× A100 80GB? KV cache কী?
11. Quantization — FP8 vs INT8 vs INT4 — quality trade-off; eval দিয়ে কীভাবে প্রমাণ?
12. Air-gapped — ৪টা চ্যালেঞ্জ (model/image/packages/patching); egress blocklist (W18 পুনঃপ্রয়োগ)?
13. Hybrid — regulated data → on-prem; PII → redact → cloud; region pinning (DPDP/GDPR)?
14. Inference performance — batching (throughput↑ latency↑), KV cache, TTFT/TPOT, speculative decoding?
15. Load test — Locust — p95 latency, tokens/sec, bottleneck (vLLM GPU vs API)?
16. LLM gateway — routing (fast/quality/on-prem), fallback, cost tracking, PII redaction, audit — W4/W18/W19 পুনঃপ্রয়োগ?
17. Scaling 1M users — ১M DAU → RPS/tokens estimate; bottleneck (API/LLM/DB/vector)?
18. Edge/on-device — small model (1–8B), llama.cpp/Ollama — কখন edge, কখন cloud?

**১৮-এর মধ্যে ১২টা পারলে** সপ্তাহ ২১-এ যান। কম হলে — বিশেষত **প্রশ্ন ৯, ১০, ১৩, ১৬** — আবার দেখে নিন, কারণ W21-এর architecture (trade-off — cloud vs on-prem — ৮/১৩), enterprise deployment (gateway — ১৬), capacity/GPU sizing (১০) — সরাসরি এর ওপর দাঁড়ানো।

---

## টপিক → সোর্স এক নজরে

| টপিক | মূল সোর্স | দ্বিতীয় সোর্স |
|---|---|---|
| K8s — pods/deployments/services/ingress/HPA/secrets | ID Stage 11 "Deployment basics: Kubernetes" | W16 compose পুনঃপ্রয়োগ |
| Helm charts | ID Stage 11 "Deployment basics: Helm charts" | ID Stage 11 exit checklist |
| CI/CD GitHub Actions (deploy staging/prod) | ID Stage 11 "Deployment basics: CI/CD" | W8/W17 পুনঃপ্রয়োগ, ID Stage 11 exit checklist |
| Terraform (IaC) | ID Stage 11 "Deployment basics: Terraform" | ID Stage 11 exit checklist |
| Dev/staging/prod + blue-green + canary | ID Stage 11 "Deployment basics: environments" | W15/W17 পুনঃপ্রয়োগ |
| Serverless (Lambda/Cloud Run/Container Apps) | ID Stage 11 "Serverless options" | W8/W16 পুনঃপ্রয়োগ |
| Managed cloud agent platforms (Bedrock/Foundry/Vertex) | ID Stage 11 "Cloud managed agent platforms" | ID Stage 11 exit checklist |
| On-premise — why | ID Stage 11 "On-premise deployment: Why" | W19 পুনঃপ্রয়োগ |
| vLLM/SGLang/TGI/NIM/Ollama | ID Stage 11 "Inference servers" | ID Stage 11 exit checklist |
| GPUs — VRAM, cards, sizing | ID Stage 11 "GPUs: estimating memory" | ID Stage 11 exit checklist, W19 capacity পুনঃপ্রয়োগ |
| Quantization | ID Stage 11 "Quantization and quality trade-off" | W17 eval পুনঃপ্রয়োগ |
| On-premise K8s (OpenShift/Rancher/GPU Operator) + self-hosted vector DB/observability | ID Stage 11 "On-premise Kubernetes; self-hosted vector DB and observability" | W9/W17 পুনঃপ্রয়োগ |
| Air-gapped environments | ID Stage 11 "Air-gapped environments" | W18 পুনঃপ্রয়োগ |
| Hybrid/multi-cloud + data residency (DPDP/EU) | ID Stage 11 "Hybrid and multi-cloud" | W4/W18/W19 পুনঃপ্রয়োগ |
| Inference performance (batching/KV cache/streaming) | ID Stage 11 "Inference performance" | ID Stage 11 exit checklist |
| Prompt caching + speculative decoding | ID Stage 11 "Prompt caching and speculative decoding" | W19 পুনঃপ্রয়োগ |
| Load testing (Locust/k6) | ID Stage 11 "Load testing" | ID Stage 11 exit checklist, W17 পুনঃপ্রয়োগ |
| Edge/on-device | ID Stage 11 "Edge and on-device" | W15 পুনঃপ্রয়োগ |
| LLM gateway | ID Stage 11 Q36 "The LLM gateway" | W4/W17/W18/W19 পুনঃপ্রয়োগ |
| Scaling to a million users | ID Stage 11 Q46 "Scaling to a million users" | W8/W9/W10/W17/W19 পুনঃপ্রয়োগ |

---

**শেষ কথা:** এই সপ্তাহে সব না পারলেও চলবে, কিন্তু **তিনটা জিনিস পাকা হতে হবে** — (১) **K8s + Helm + Terraform + CI/CD** — ৩ replica + HPA + probes + secrets; chart একই, dev/prod values ভিন্ন; CI → staging auto → prod manual approval; rollback; (২) **on-prem vLLM + open-weight model** — Qwen 2.5 7B (local/rented GPU) — W16-এর agent code শুধু base_url বদলে চলে, no external API call; **GPU sizing sheet 70B** (FP16/INT8/INT4 — arithmetic honest: params × bytes + KV cache + overhead); quantization eval (W17 পুনঃপ্রয়োগ); (৩) **Cloud vs on-prem decision + gateway** — data sensitivity → on-prem/cloud (W19 DPDP/GDPR); LiteLLM gateway — routing + fallback + cost; Locust load test — p95 latency + tokens/sec + bottleneck; ১M user scaling estimate। বাকি সব (managed platform live deployment — 하나 enough, air-gapped production, GPU sizing точный KV cache, Ollama локально) W21-এ (Level 4 — Architecture) বা years-long practice-এ টেনে নেওয়া যাবে — কিন্তু ওই তিনটা **Level 3-এর শেষ ধাপ**: W21-এর architecture (NFR/trade-off — ১/৩), enterprise platform (gateway — ৩), business case (cost comparison — ৩) — সব।

**Level 3 (Production Agent Engineer) — ১৭/১৮/১৯/২০ সপ্তাহ — এখন **সম্পূর্ণ**।** আপনি এখন production-grade agent বানাতে, evaluate করতে, secure করতে, govern করতে, cost optimize করতে, reliable রাখতে, আর **deploy করতে (cloud/on-prem/hybrid)** জানেন। **W21 থেকে Level 4 (Agent Architect)** — architecture thinking (NFR/trade-off/ADR/C4/reference architecture), enterprise integration, platform design, business case/ROI, leadership।
