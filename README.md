# Thaneesh Aadithya

### Senior / Staff Platform Engineer & SRE
*Building the infrastructure that lets engineering teams ship with confidence*

**[LinkedIn](https://www.linkedin.com/in/thaneeshaadithya/)** | **[Email](mailto:thaneeshaadithya5@gmail.com)** | **[GitHub](https://github.com/ThaneeshAadithya)** | **[Website](https://ThaneeshAadithya.github.io)** | 📍 Hyderabad, India | ✅ Open to Senior / Staff roles

---

## 👋 About Me

```yaml
name:        Thaneesh Aadithya
role:        Senior / Staff Platform Engineer & SRE
experience:  7 years
location:    Hyderabad, India
open_to:     Senior / Staff Platform Engineer · SRE · Infrastructure Engineer
india:       Hyderabad / Bangalore — Senior / Staff roles
global:      Remote-first companies — UTC±5 overlap available
relocation:  USA · UK · Canada · Australia · EU — visa eligible
```

I build and own **Internal Developer Platforms** that 30+ engineering teams rely on to ship safely — without needing infrastructure expertise.

7 years of production experience on AWS EKS at Fortune-500 scale. Sustained **99.9%+ platform uptime**, tripled deployment frequency, and cut incident detection by 60% — through principled IaC, GitOps, SLO-based reliability engineering, and full-stack observability.

Currently expanding into **AI Platform Engineering** — GPU infrastructure, LLM serving, and MLOps pipelines on EKS.

---

## 📊 Production Impact

| Metric | Result | How |
|---|---|---|
| 🟢 Platform Uptime | **99.9%+** over 24 months | SLO-driven alerting + proactive autoscaling |
| 🚀 Deployment Frequency | **3× increase** | GitHub Actions → Argo CD GitOps pipeline |
| ⚡ Incident Detection | **~60% faster** | Error budget burn-rate alerting |
| 🏗️ Env Provisioning | **6 hours → 30 min** (−92%) | Terraform reusable module library |
| 🛡️ P1 Deploy Incidents | **Zero** over 18 months | Canary rollouts + Prometheus analysis gates |
| 🔒 Critical CVEs | **Zero** for 12 months | OPA Gatekeeper + Falco + Trivy in CI |
| ♻️ Toil Eliminated | **~8 hours/week** | Automated provisioning, rollbacks, rotation |
| 💰 Compute Cost | **~30% reduction** | Karpenter Spot-first + bin-packing |

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| **Cloud / AWS** | EC2, EKS, VPC, IAM, ALB/NLB, Auto Scaling, S3, RDS, Aurora, ECR, Route 53, Secrets Manager, CloudWatch, X-Ray |
| **Kubernetes** | EKS, Helm, Karpenter, HPA, VPA, KEDA, RBAC, NetworkPolicies, Pod Security Standards, Admission Webhooks |
| **IaC** | Terraform — modular design, remote state (S3 + DynamoDB), multi-env workspaces, OPA policy-as-code |
| **CI/CD & GitOps** | GitHub Actions, GitLab CI, Argo CD, Argo Rollouts (canary/blue-green), PR-gated promotions |
| **Observability** | Grafana LGTM (Loki · Mimir · Tempo), Prometheus, OpenTelemetry, AWS X-Ray, SLO dashboards |
| **Security** | OPA Gatekeeper, Falco, Trivy, SAST/DAST in CI, Secrets Manager, IAM least-privilege, zero-trust |
| **SRE Practices** | SLO/SLI definition, error budget management, toil reduction, incident command, blameless postmortems |
| **AI/ML (Learning)** | GPU NodePools (Karpenter), vLLM, KServe, MLflow, Kubeflow Pipelines, KEDA event-driven scaling |
| **Scripting** | Python, Bash/Shell, YAML, Go (basic), Linux, Git |

---

## 🚀 Featured Projects

### 🏗️ Platform Engineering — Production-grade patterns

---

### [`aws-eks-platform-blueprint`](https://github.com/ThaneeshAadithya/aws-eks-platform-blueprint)
> **The Internal Developer Platform I built and operate in production — open-sourced as a blueprint**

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

Outcome: 6h → 30min provisioning · 3× deploy frequency · Zero P1 deploy incidents
```

---

### [`gitops-cicd-pipeline`](https://github.com/ThaneeshAadithya/gitops-cicd-pipeline)
> **The pipeline behind 3× deployment frequency and 0 P1 incidents over 18 months**

```
Flow:
  GitHub Actions → Trivy scan → ECR push → Helm values update
  → Argo CD detects drift → Argo Rollouts canary deploy
  → Prometheus analysis gates → auto-promote or auto-rollback

Features:
  Canary: 5% → 25% → 50% → 100% with success-rate + latency analysis
  Sync windows: prod deploys blocked outside business hours
  PR-gated approvals required on all prod syncs
  Auto-rollback triggered if error rate exceeds 1%

Outcome: 3× deployment frequency · Zero deployment-caused P1 incidents
```

---

### [`k8s-observability-stack`](https://github.com/ThaneeshAadithya/k8s-observability-stack)
> **Grafana LGTM + OpenTelemetry — SLO-based alerting, not threshold-based**

```
Stack:
  Grafana LGTM    — Loki (logs) · Mimir (metrics) · Tempo (traces)
  Prometheus      — Scraping, recording rules, alert evaluation
  OpenTelemetry   — Tail sampling: 100% errors + slow traces, 1% normal
  AWS X-Ray       — Distributed tracing across all 30+ services

SLO burn-rate alerting:
  14.4× burn rate → immediate page  (budget exhausted in ~2 hours)
  6× burn rate    → warning         (budget exhausted in ~5 days)

Outcome: MTTD reduced ~60% · Consistent same-shift P1 resolution
```

---

### [`aws-secrets-hardening`](https://github.com/ThaneeshAadithya/aws-secrets-hardening)
> **Zero hard-coded credentials — the pattern behind 12 months of zero critical CVEs**

```
Patterns:
  AWS Secrets Manager + External Secrets Operator (ESO)
  IRSA             — IAM role per service account, least-privilege per workload
  Auto-rotation    — Zero manual secret management
  OPA Gatekeeper   — Blocks any deployment with hardcoded credentials
  Falco            — Runtime detection of credential file access

Outcome: Zero critical CVEs in production for 12 consecutive months
```

---

### [`terraform-aws-modules`](https://github.com/ThaneeshAadithya/terraform-aws-modules)
> **The module library that compressed environment provisioning from 6 hours to 30 minutes**

```
Modules: vpc · eks · karpenter · rds · iam · alb · ecr

Features:
  Remote state     — S3 + DynamoDB locking (zero state corruption)
  Multi-env        — dev / staging / prod with isolated state
  OPA enforcement  — Policy-as-code on all Terraform plans
  Drift detection  — Automated terraform plan in CI on every PR

Outcome: 6h → 30min provisioning · Zero configuration drift
```

---

### [`incident-runbooks`](https://github.com/ThaneeshAadithya/incident-runbooks)
> **Battle-tested SRE runbooks — cut repeat incidents by 40% in 6 months**

```
Runbooks:
  EKS P1/P2          — Pod crash loops, node pressure, OOMKilled
  Terraform state    — Safe force-unlock process (5-step checklist)
  Argo CD sync       — Image not found, hook errors, resource conflicts
  Karpenter nodes    — Provisioning failures, EC2 quota limits
  DR / Multi-AZ      — Route 53 failover, RDS Multi-AZ validation

Framework:
  Blameless postmortem template · Severity matrix (P1/P2/P3)
  Escalation paths · On-call rotation design

Outcome: MTTR under 30 minutes for all P1s · Repeat incidents −40%
```

---

### 🤖 AI Platform Engineering — Actively building

---

### [`mlops-eks-platform`](https://github.com/ThaneeshAadithya/mlops-eks-platform)
> **Extending the EKS platform for AI/ML workloads — same GitOps, new failure modes**

```
GPU Infrastructure:
  Karpenter GPU NodePool — g5 On-demand (inference) · p3 Spot (training)
  NVIDIA GPU Operator    — Auto driver install, time-slicing config
  S3 checkpoint recovery — Spot interruption safe training

LLM Serving (vLLM):
  Self-hosted Llama-3 on GPU nodes
  KEDA autoscaling on pending request queue depth
  Cold start management (3-5min weight loading) — minReplicas: 2

Classical ML (KServe):
  sklearn · PyTorch · ONNX — scale-to-zero when idle
  MLflow — experiment tracking + model registry + S3 artifacts
  Kubeflow — train → evaluate → register → deploy pipeline

Observability extensions:
  GPU memory utilization alerts (85% — OOM is silent in GPU)
  Token throughput · Cost per 1k tokens · Model drift monitoring

Key insight:
  LLMs = stateful, GPU-hungry services with unusual failure modes.
  Same platform thinking: Karpenter · KEDA · Argo CD · OpenTelemetry.
```

---

## 🎓 Certifications

| Certification | Issuer | Status |
|---|---|---|
| AWS Certified DevOps Engineer – Professional | Amazon Web Services | 🟡 In Progress |
| Certified Kubernetes Administrator (CKA) | CNCF / Linux Foundation | 🟡 In Progress |
| AWS Certified Solutions Architect – Associate | Amazon Web Services | 🟡 In Progress |
| Terraform Associate | HashiCorp | 🟡 In Progress |

---

## 💭 How I Think About This Work

> *"The pipeline isn't the product. Confidence is."*
>
> Engineers shipping 10× a day aren't brave. Their platform made risk invisible.
> GitOps doesn't make deployments faster — it makes the consequences of a bad deployment
> smaller, auditable, and recoverable. That's what tier-1 engineering culture actually looks like from the inside.

**SRE is a philosophy. Platform Engineering is a product discipline.**

- **SRE** asks: *"How do I eliminate the toil that keeps pulling engineers away from building?"*
- **Platform Engineering** asks: *"How do I build the internal product that 30 teams use to ship without needing infrastructure expertise?"*

The overlap is real. The north star is different.

---

## 🌍 Open To

| | Location | Roles | Availability |
|---|---|---|---|
| 📍 | **India** — Hyderabad / Bangalore | Senior / Staff Platform Engineer · SRE | Hybrid / On-site |
| 🌐 | **Global Remote** | Staff Platform Engineer · Staff SRE | UTC±5 overlap |
| ✈️ | **USA** | Staff Platform · Staff SRE | H-1B / L-1 Visa |
| ✈️ | **UK** | Staff Platform · Staff SRE | Skilled Worker Visa |
| ✈️ | **Canada** | Staff Platform · Staff SRE | Express Entry |
| ✈️ | **Australia** | Staff Platform · Staff SRE | 482 TSS Visa |
| ✈️ | **EU** — Germany · Netherlands · Ireland | Staff Platform · Staff SRE | EU Blue Card |

---

## 📬 Let's Connect

If you are **hiring** for a Staff Platform Engineer or SRE role, **building** an AI infrastructure team, or want to discuss platform engineering at scale — I'd love to connect.

📧 **[thaneeshaadithya5@gmail.com](mailto:thaneeshaadithya5@gmail.com)**
💼 **[linkedin.com/in/thaneesh-aadithya](https://www.linkedin.com/in/thaneeshaadithya/)**
🌐 **[ThaneeshAadithya.github.io](https://ThaneeshAadithya.github.io)**

---

*References and architecture samples available on request*
