# Thaneesh Aadithya

**Senior Platform Engineer · SRE · Target Corporation**

I work on the platform team that other engineering teams build on top of — EKS clusters, deployment pipelines, observability stacks, and the reliability primitives that keep production stable. Most of what's here came from real problems I solved at work, then rebuilt cleanly so others can use it too.

---

## What I'm focused on right now

- Building multi-region DR that actually meets RTO/RPO targets, not just on paper
- Making SLO enforcement automatic rather than a quarterly spreadsheet exercise
- Cutting infra cost 30–40% without touching reliability (spot instances, right-sizing, S3 tiering)
- Writing Go admission webhooks to enforce security policy at admission time, not after the fact

---

## Tech I use daily

**Kubernetes & containers**
`EKS` `Karpenter` `Argo CD` `Argo Rollouts` `Helm` `KEDA` `HPA v2`

**Observability**
`Prometheus` `Grafana` `OpenTelemetry` `AWS X-Ray` `Alertmanager` `PagerDuty`

**Infrastructure**
`Terraform` `AWS` `GitHub Actions` `Secrets Manager` `IRSA` `KMS`

**Security**
`Falco` `OPA Gatekeeper` `Trivy` `kube-bench` `cert-manager` `PSA`

**Languages**
`Go` `Python` `Bash` `HCL`

---

## Repos

### Platform & Kubernetes

**[aws-eks-platform-blueprint](https://github.com/ThaneeshAadithya/aws-eks-platform-blueprint)**
Production-grade EKS cluster with Terraform, Karpenter, Argo CD, IRSA, multi-env Helm values, and Secrets Manager integration. The baseline I use for every new cluster.

**[karpenter-hpa-autoscaling](https://github.com/ThaneeshAadithya/karpenter-hpa-autoscaling)**
Karpenter NodePools (spot-general, spot-burst, on-demand-critical) layered with HPA v2 and KEDA. Includes k6 and Locust load test configs and a Grafana dashboard showing scale events.

**[k8s-admission-webhooks](https://github.com/ThaneeshAadithya/k8s-admission-webhooks)**
Go webhook server — mutating (sidecar injection, default resources, downward API env, imagePullPolicy enforcement) and validating (resource limits, approved registries, no-root, no-privileged). TLS via cert-manager, Prometheus metrics, 23 unit tests.

**[gitops-cicd-pipeline](https://github.com/ThaneeshAadithya/gitops-cicd-pipeline)**
GitHub Actions → Helm → Argo CD pipeline with blue-green and canary strategies, PR-gated promotions, and automated rollback.

---

### Security

**[eks-security-hardening](https://github.com/ThaneeshAadithya/eks-security-hardening)**
Defence in depth: Falco (10 custom rules for shell-in-container, token theft, crypto mining), OPA Gatekeeper, Trivy CI scanning, network policies with default-deny, Pod Security Admission, CIS benchmark with kube-bench, GuardDuty.

**[aws-secrets-hardening](https://github.com/ThaneeshAadithya/aws-secrets-hardening)**
Secrets Manager with IRSA, rotation Lambdas for RDS and API keys, OPA policy enforcing zero static credentials in pods.

---

### Reliability & Delivery

**[progressive-delivery-platform](https://github.com/ThaneeshAadithya/progressive-delivery-platform)**
Argo Rollouts with three strategies: canary (Prometheus success-rate + latency gates, auto-rollback), blue-green (manual promotion gate, smoke tests), A/B (header-based, `X-Variant: canary`). Helm chart that switches strategy via a single values flag.

**[multi-region-disaster-recovery](https://github.com/ThaneeshAadithya/multi-region-disaster-recovery)**
Active-passive DR across us-east-1 and us-west-2. RTO < 15 min, RPO < 5 min. Route53 health-check failover, RDS cross-region replica promotion script, S3 CRR with RTC, EKS standby at replica=0. Tested failover and failback runbooks.

**[slo-automation-platform](https://github.com/ThaneeshAadithya/slo-automation-platform)**
Define SLOs in YAML, auto-generate Prometheus recording rules and multi-window burn rate alerts (14.4×/6×/3×/1× — Google SRE Workbook approach), Grafana dashboards, weekly HTML reports, PagerDuty incident management.

**[incident-runbooks](https://github.com/ThaneeshAadithya/incident-runbooks)**
P0/P1/P2 runbooks for EKS, ALB, and RDS incidents. Blameless postmortem template, on-call checklists, severity classification, escalation matrix.

---

### Infrastructure as Code

**[terraform-aws-modules](https://github.com/ThaneeshAadithya/terraform-aws-modules)**
Reusable Terraform modules: VPC, EKS, RDS, IAM, ALB. Remote state with S3 + DynamoDB, OPA policy checks, multi-env structure.

**[terraform-testing-framework](https://github.com/ThaneeshAadithya/terraform-testing-framework)**
Terratest in Go — unit tests (plan-only, no AWS), integration tests (real deploy-verify-destroy), contract tests (module interface), E2E tests (full stack). Infracost cost policy on every PR.

**[aws-landing-zone-terraform](https://github.com/ThaneeshAadithya/aws-landing-zone-terraform)**
Multi-account landing zone: AWS Organizations, SCPs, centralized logging, GuardDuty, Security Hub, VPC flow logs, and account vending.

---

### Observability & Cost

**[k8s-observability-stack](https://github.com/ThaneeshAadithya/k8s-observability-stack)**
Prometheus + Grafana + OpenTelemetry + AWS X-Ray. SLO dashboards, composite alerts, runbooks wired to AlertManager.

**[platform-cost-optimization](https://github.com/ThaneeshAadithya/platform-cost-optimization)**
30–40% cost reduction playbook: Karpenter spot NodePools, VPA right-sizing reports, S3 Intelligent-Tiering automation, Savings Plan coverage analyser, AWS Budgets with anomaly detection, monthly HTML cost reports.

---

### Other

**[chaos-engineering-platform](https://github.com/ThaneeshAadithya/chaos-engineering-platform)**
Chaos Mesh experiments for pod failure, network partition, and CPU pressure. Steady-state hypothesis validation and automated rollback.

**[docker-multistage-builds](https://github.com/ThaneeshAadithya/docker-multistage-builds)**
Multi-stage Dockerfiles for Go, Python, and Node services. Distroless final images, non-root users, image scanning in CI, SBOM generation.

---

## How I think about platform work

A platform should make the right thing the easy thing. If developers have to fight infrastructure to deploy safely, the platform has failed. The repos here reflect that — security enforced at admission, cost managed automatically, SLOs generated from a YAML definition, DR tested on a schedule rather than during an incident.

Most of this code is opinionated because I've seen what happens when it isn't.

---

*[LinkedIn](https://www.linkedin.com/in/thaneesh-aadithya-7a27643b7/)*
