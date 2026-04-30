# 👋 Thaneesh Aadithya

## Senior Platform Engineer & SRE · DevOps Engineer · Cloud Infrastructure · 7 Years

> Building and operating the platform that 30+ engineering teams rely on to ship with confidence.

📍 Hyderabad / Bangalore, India &nbsp;|&nbsp; 🌐 Global Remote (UTC+4–UTC+8) &nbsp;|&nbsp; ✅ Open to Work

🔗 [LinkedIn](https://linkedin.com/in/thaneeshaadithya) &nbsp;·&nbsp; 📧 [thaneeshaadithya5@gmail.com](mailto:thaneeshaadithya5@gmail.com) &nbsp;·&nbsp; 🌐 [ThaneeshAadithya.github.io](https://ThaneeshAadithya.github.io)

---

## 👤 About Me

| | |
|---|---|
| 👤 **Name** | Thaneesh Aadithya |
| 💼 **Role** | Senior Platform Engineer & SRE · DevOps Engineer · Cloud Infrastructure |
| 📅 **Experience** | 7 Years |
| 📍 **Location** | Hyderabad / Bangalore, India |
| 🇮🇳 **India** | Hyderabad / Bangalore · Pan-India Remote |
| 🌐 **Global** | Remote-first companies — UTC+4–UTC+8 overlap |
| ✈️ **Visa** | USA · UK · Canada · Australia · EU |
| 🎯 **Open To** | Senior / Staff Platform Engineer · SRE · DevOps · Cloud Infrastructure |

I build and own the platform that **30+ engineering teams** rely on to ship safely — sustaining **99.9%+ uptime**, tripling deployment frequency, and cutting incident detection by **60%** through principled IaC, GitOps, SLO-based reliability engineering, and full-stack observability.

7 years of production experience on AWS EKS at Fortune-500 scale. Equally fluent in agile product-engineering culture and structured service-delivery models. Actively uses **GitHub Copilot, ChatGPT, and Claude** to accelerate IaC authoring, runbook drafting, and architecture documentation.

---

## 📊 Production Impact

| Metric | Result | How |
|---|---|---|
| 🟢 Platform Uptime | **99.9%+ over 24 months** | SLO-driven alerting + proactive autoscaling |
| 🚀 Deploy Frequency | **3× · ~60 releases/week** | GitHub Actions → Argo CD GitOps pipeline |
| 🔍 Incident Detection | **↓60% MTTD · ↓35% RCA time** | OTel Collector + trace-log correlation |
| 🏗️ Env Provisioning | **6 hours → 30 min (−92%)** | Terraform reusable module library |
| 🛡️ P1 Deploy Incidents | **Zero over 18 months** | Canary rollouts + Prometheus analysis gates |
| 🔒 Critical CVEs | **Zero for 12 months** | OPA Gatekeeper + Falco + Trivy in CI |
| ♻️ Toil Eliminated | **~8 hours/week** | Automated provisioning, rollbacks, rotation |
| 💰 Compute Savings | **~$120K/year** | Karpenter Spot-first + bin-packing |
| 👥 Teams Served | **30+ engineering teams** | Platform across 4 environments |

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| ☁️ **Cloud / AWS** | EC2, EKS, VPC, IAM, ALB/NLB, Auto Scaling, S3, RDS/Aurora, ECR, Route 53, Secrets Manager, CloudWatch, X-Ray, Cost Explorer · Azure (AKS) · GCP (GKE) |
| ☸️ **Kubernetes** | EKS, Helm, Karpenter, HPA, VPA, KEDA, RBAC, NetworkPolicies, Pod Security Standards, Admission Webhooks, Custom Controllers, OTel Operator |
| 🏗️ **IaC & Config Mgmt** | Terraform (modular, remote state, OPA policy-as-code, drift detection, Checkov) · Ansible · CloudFormation |
| 🔄 **CI/CD & GitOps** | GitHub Actions, GitLab CI, Jenkins (shared libraries) · Argo CD, Argo Rollouts (canary / blue-green) · PR-gated promotions, auto-rollback |
| 📊 **Observability** | OpenTelemetry (SDK, Operator, Collector) · Grafana LGTM (Loki · Mimir · Tempo) · Prometheus · AWS X-Ray · SLO dashboards |
| 🔐 **Security** | OPA Gatekeeper · Falco · Trivy · SAST/DAST in CI · Secrets Manager · IAM least-privilege · zero-trust · CIS benchmarks |
| 📈 **SRE Practices** | SLO/SLI · error budget management · toil reduction · incident command · chaos engineering · blameless postmortems |
| 🤖 **AI Tools** | GitHub Copilot · ChatGPT · Claude |
| 🧠 **AI/ML Infra** | GPU NodePools (Karpenter) · vLLM · KServe · MLflow · Kubeflow Pipelines · KEDA autoscaling · SageMaker |
| 💻 **Scripting & Tools** | Python, Bash/Shell, YAML, Go (basic), Linux, Git, Docker · JIRA · Confluence · ServiceNow |

---

## 🚀 Featured Projects

### 🏗️ [aws-eks-platform-blueprint](https://github.com/ThaneeshAadithya/aws-eks-platform-blueprint)
> Production-grade platform on EKS — Terraform + Helm + Argo CD

```
Architecture:
  Terraform modules  — VPC · EKS · RDS · IAM · ALB · ECR · Secrets Manager
  Karpenter          — Spot-first node autoscaling, bin-packing + consolidation
  HPA + KEDA         — Pod autoscaling on CPU, RPS, SQS queue depth
  Argo CD            — GitOps, App-of-Apps, sync windows, no manual kubectl
  Argo Rollouts      — Canary (5%→25%→50%→100%) + Blue-Green
  OPA Gatekeeper     — No :latest tags, resource limits required, probes required
  Falco              — Runtime security detection
  Multi-AZ           — dev / staging / prod with isolated Terraform state
```
✅ **Outcome:** 6h → 30min provisioning · 3× deploy frequency · Zero P1 deploy incidents

---

### 🔄 [gitops-cicd-pipeline](https://github.com/ThaneeshAadithya/gitops-cicd-pipeline)
> The pipeline behind 3× deployment frequency and 0 P1 incidents over 18 months

```
Flow:
  GitHub Actions → Trivy scan → ECR push → Helm values update
  → Argo CD detects drift → Argo Rollouts canary deploy
  → Prometheus analysis gates → auto-promote or auto-rollback

Features:
  Canary: 5% → 25% → 50% → 100% with success-rate + latency analysis
  Sync windows: prod deploys blocked outside business hours
  Auto-rollback triggered if error rate exceeds 1%
```
✅ **Outcome:** 3× deployment frequency · Zero deployment-caused P1 incidents

---

### 📊 [k8s-observability-stack](https://github.com/ThaneeshAadithya/k8s-observability-stack)
> Grafana LGTM + OpenTelemetry — SLO-based alerting, not threshold-based

```
Stack:
  Grafana LGTM    — Loki (logs) · Mimir (metrics) · Tempo (traces)
  Prometheus      — Scraping, recording rules, alert evaluation
  OTel Collector  — DaemonSet routing ~50M spans/day · auto-instrumentation
  AWS X-Ray       — Distributed tracing across all 30+ services

SLO burn-rate alerting:
  14.4× burn rate → immediate page  (budget exhausted in ~2 hours)
  6×   burn rate  → warning         (budget exhausted in ~5 days)

Correlation:
  Trace context injected into logs — single-click alert → trace → log RCA
```
✅ **Outcome:** MTTD ↓60% · RCA time ↓35% · Consistent same-shift P1 resolution

---

### 🔐 [aws-secrets-hardening](https://github.com/ThaneeshAadithya/aws-secrets-hardening)
> Zero hard-coded credentials — the pattern behind 12 months of zero critical CVEs

```
Patterns:
  AWS Secrets Manager + External Secrets Operator (ESO)
  IRSA           — IAM role per service account, least-privilege per workload
  Auto-rotation  — Zero manual secret management
  OPA Gatekeeper — Blocks any deployment with hardcoded credentials
  Falco          — Runtime detection of credential file access
  Checkov        — IaC scanning in CI, blocks non-compliant Terraform plans
```
✅ **Outcome:** Zero critical CVEs in production for 12 consecutive months

---

### 📦 [terraform-aws-modules](https://github.com/ThaneeshAadithya/terraform-aws-modules)
> The module library that cut environment provisioning from 6 hours to 30 minutes

```
Modules: vpc · eks · karpenter · rds · iam · alb · ecr · secrets-manager

Features:
  Remote state    — S3 + DynamoDB locking (zero state corruption)
  Multi-env       — dev / staging / prod with isolated state
  OPA enforcement — Policy-as-code on all Terraform plans
  Drift detection — Automated terraform plan in CI on every PR
  Checkov         — Security scanning on every module
```
✅ **Outcome:** 6h → 30min provisioning · Zero config drift · Adopted across 8 engineers

---

### 📋 [Incident-runbook](https://github.com/ThaneeshAadithya/Incident-runbook)
> Battle-tested SRE runbooks — cut repeat incidents by 40% in 6 months

```
Runbooks:
  EKS P1/P2       — Pod crash loops, node pressure, OOMKilled
  Terraform state — Safe force-unlock process (5-step checklist)
  Argo CD sync    — Image not found, hook errors, resource conflicts
  Karpenter nodes — Provisioning failures, EC2 quota limits
  DR / Multi-AZ   — Route 53 failover, RDS Multi-AZ validation

Framework:
  Blameless postmortem template · Severity matrix (P1/P2/P3)
  Escalation paths · On-call rotation design
```
✅ **Outcome:** MTTR < 30 minutes for all P1s · Repeat incidents ↓40%

---

### 🤖 [mlops-eks-platform](https://github.com/ThaneeshAadithya/mlops-eks-platform)
> AI/ML Platform on EKS — same GitOps, new failure modes

```
GPU Infrastructure:
  Karpenter GPU NodePool — g5 On-demand (inference) · p3 Spot (training)
  NVIDIA GPU Operator    — Auto driver install, time-slicing config
  S3 checkpoint recovery — Spot interruption safe training

LLM Serving (vLLM):
  Self-hosted LLM on GPU nodes
  KEDA autoscaling on pending request queue depth
  minReplicas: 2 for cold start management

Classical ML (KServe):
  sklearn · PyTorch · ONNX — scale-to-zero when idle
  MLflow — experiment tracking + model registry + S3 artifacts
  Kubeflow — train → evaluate → register → deploy pipeline

Observability:
  GPU memory utilization alerts (85% threshold)
  Token throughput · Cost per 1k tokens · Model drift monitoring
```

---

## 💭 How I Think About This Work

> *"The pipeline isn't the product. Confidence is."*

Engineers shipping 60× a week aren't brave — their platform made risk invisible. GitOps doesn't make deployments faster — it makes the consequences of a bad deployment **smaller, auditable, and recoverable**.

**SRE is a philosophy. Platform Engineering is a product discipline.**

- **SRE asks:** *"How do I eliminate the toil that keeps pulling engineers away from building?"*
- **Platform Engineering asks:** *"How do I build the product that 30 teams use to ship without needing infrastructure expertise?"*

The overlap is real. The north star is different.

---

## 💼 Experience

```
🏢  Target Corporation    Senior Platform Engineer & SRE       Mar 2023 – Present
🏢  Virtusa               Cloud Infrastructure Consultant      Jun 2022 – Feb 2023
🏢  Quest Global          DevOps Engineer                      Oct 2021 – May 2022
🏢  Tanama Software       Associate Systems Engineer           Oct 2019 – Sep 2021
```

---

## 🌍 Open To

| | Location | Roles |
|---|---|---|
| 📍 | India — Hyderabad / Bangalore / Remote | Senior / Staff Platform Engineer · SRE · DevOps · Cloud Infra |
| 🌐 | Global Remote (UTC+4–UTC+8) | Senior / Staff Platform Engineer · SRE |
| ✈️ | USA · UK · Canada · Australia · EU | Visa Sponsorship eligible |

---

## 📬 Let's Connect

If you're hiring for a Senior / Staff Platform Engineer, SRE, DevOps, or Cloud Infrastructure role — I'd love to connect.

🔗 [LinkedIn](https://linkedin.com/in/thaneeshaadithya) &nbsp;·&nbsp; 📧 [thaneeshaadithya5@gmail.com](mailto:thaneeshaadithya5@gmail.com) &nbsp;·&nbsp; 🌐 [ThaneeshAadithya.github.io](https://ThaneeshAadithya.github.io)

---

<div align="center">
<sub>References, architecture diagrams & case studies available on request</sub>
</div>
