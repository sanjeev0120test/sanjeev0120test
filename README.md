# Sanjeev Mishra

**Staff Engineer | Automation • Site Reliability Engineering • DevOps • AIOps • MLOps • Platform Engineering**

---

## About Me

I design and scale **large-scale, distributed, customer-facing systems** with a strong focus on:

- Reliability Engineering (SLO-driven systems)
- Application Reliability Engineering (service ownership, production readiness, resilient service design)
- Deep Observability (metrics, logs, traces)
- Cloud-Native and Multi-Cloud Architecture
- Platform Engineering (internal developer platforms, golden paths, self-service infrastructure)
- AIOps, GitOps and MLOps
- AI/LLM-driven Automation and Agentic Workflows
- AI Reliability Engineering (evaluation, guardrails, observability and cost control for LLM and agent systems)
- Software Supply Chain Security and Policy as Code

I build systems that:

- **Scale predictably under load**
- **Fail gracefully and recover automatically**
- **Expose rich observability signals**
- **Continuously improve through feedback loops**
- **Are secure by default and governed as code**
- **Give engineering teams fast, safe, self-service paths to production**

---

## Impact and Ownership

- Designed and scaled **high-throughput distributed systems** across SaaS, iPaaS, eCommerce, banking, healthcare and enterprise platforms
- Reduced MTTR via **observability-first debugging and alerting**
- Defined and enforced **SLOs, SLIs and error budgets**
- Tied release decisions to **error budget policy** and tracked delivery performance with **DORA metrics**
- Led **incident response, excellence and postmortems**
- Established **production readiness reviews, service ownership and on-call standards** for application teams
- Drove **incident reduction** through anomaly detection, alert quality and RCA loops
- Enabled **zero-downtime deployments** (canary, blue/green) and GitOps delivery
- Built **end-to-end automation frameworks**, developer tools, platform utilities and self-healing automation
- Built **internal developer platform capabilities** (golden paths, service templates, self-service infrastructure) that reduce cognitive load and lead time for product teams
- Introduced **AI-driven engineering workflows** (MCP, agents, AI-assisted RCA)
- Applied **evaluation gates, guardrails and tracing** to LLM and agent workflows before and after release
- Reduced **toil** through runbook automation and AI-assisted triage with human-in-the-loop controls
- Improved system resilience using **chaos engineering**
- Hardened the **software supply chain** with SBOMs, dependency automation, secret scanning and policy gates
- Optimized **cloud cost vs performance trade-offs**

---

## Core Expertise

### Linux and Systems Engineering

Linux Internals • Process and Memory Management • File Systems • System Calls  
Shell/Bash Scripting • System Debugging • Performance Tuning • Profiling  
Networking: TCP/IP • DNS • HTTP/S • TLS • HTTP/2 • HTTP/3 (QUIC)  
cgroups • Namespaces • systemd • Kernel Tuning (sysctl)  
Tracing and Diagnostics: eBPF • perf • strace • Flame Graphs  
Security Hardening • SSH • Permissions Model • SELinux

---

### Cloud and Infrastructure (AWS Primary)

**AWS:**  
EC2 • EKS • ECS • S3 • EBS • EFS • VPC • Subnets • NAT • ELB/ALB • Auto Scaling  
IAM • CloudWatch • X-Ray • Route53 • Lambda • DynamoDB • RDS • Aurora  
CloudFront • WAF • EventBridge • ElastiCache • OpenSearch • Amazon Bedrock • SageMaker  
SQS • SNS • Step Functions • KMS • Secrets Manager • Systems Manager • CloudTrail  
Organizations • Control Tower • GuardDuty • Security Hub • Fault Injection Service  
Amazon Bedrock AgentCore • Bedrock Guardrails • Graviton • Spot • Savings Plans

**Multi-Cloud:**  
GCP • Azure  
GKE • AKS • Vertex AI • Azure OpenAI

**Concepts:**  
High Availability • Fault Isolation • Multi-AZ Architecture • Disaster Recovery • Cost-aware Cloud Architecture  
Multi-Region Architecture • Cell-based Architecture • RTO and RPO Targets • Landing Zones  
AWS Well-Architected Framework • FinOps • Unit Economics

---

### DevOps and Platform Engineering

CI/CD: Jenkins • GitHub Actions • GitLab CI • Git  
GitOps: ArgoCD • Argo Rollouts • ApplicationSets  
Containers: Docker • Podman • containerd  
Orchestration: Kubernetes • Helm • KEDA • Karpenter  
Kubernetes Extensibility: Operators • Custom Resource Definitions • Crossplane • Cluster API  
Infrastructure as Code: Terraform • Pulumi • Ansible • OpenTofu  
Service Mesh: Istio • Ambient Mode • Kubernetes Gateway API  
Policy and Security: OPA • Kyverno • Trivy • SBOM  
Internal Developer Platforms: Backstage • Software Templates • Golden Paths • Service Catalog • Scorecards  
Platform as a Product • Self-service Infrastructure • Developer Experience • Platform APIs  
Ephemeral and Preview Environments • Multi-tenant Kubernetes • Fleet Management  
Release Engineering • Deployment Governance • Quality Gates  
Infrastructure Automation • Developer Tools • Platform Utilities • Self-healing Automation

---

### Observability and SRE

Metrics • Logs • Traces (3 pillars)  
Continuous Profiling • Events • Real User Monitoring • Synthetic Monitoring  
Prometheus • Grafana • OpenTelemetry • Alertmanager  
OpenTelemetry Collector • Grafana Loki • Tempo • Mimir • Thanos • Jaeger • Pyroscope  
Splunk • New Relic • Datadog  
SLI • SLO • SLA • Error Budgets  
Error Budget Policies • Multi-window Multi-burn-rate Alerting • SLOs as Code (OpenSLO, Sloth)  
Golden Signals • RED Method • USE Method • Critical User Journeys  
Alerting Strategy • Noise Reduction  
Incident Management • PagerDuty • Incident Response • RCA  
Incident Command • Blameless Postmortems • Runbooks • On-call Health • Toil Reduction  
Application SRE: Production Readiness Reviews • Service Ownership • Dependency Mapping • Release Safety  
Distributed Tracing • Observability Engineering • Anomaly Detection  
eBPF-based Observability • Telemetry Pipelines • Sampling Strategy • Cardinality and Cost Control

---

### Reliability, Performance and Chaos Engineering

Performance Testing: JMeter • k6 • Gatling  
Chaos Engineering: LitmusChaos • AWS Fault Injection Service  
Failure Injection • Resiliency Testing  
GameDays • Disaster Recovery Drills • Steady-state Hypotheses  
Resilience Patterns: Timeouts • Retries with Backoff and Jitter • Circuit Breakers • Bulkheads  
Rate Limiting • Load Shedding • Backpressure • Graceful Degradation • Idempotency  
Load Testing • Stress Testing  
Soak Testing • Performance Budgets • Latency Percentiles (p95, p99)  
Capacity Planning • Bottleneck Analysis • Autoscaling Strategy • Headroom Modeling

---

### AI, AIOps, MLOps and LLM Systems

Agentic AI • Multi-Agent Systems • Multi-Model Workflows  
Agent Protocols: MCP • Agent2Agent (A2A) • Tool Calling • Structured Outputs  
Agent Engineering: Context Engineering • Agent Memory • Planning and Orchestration • Human-in-the-loop Approvals  
Cursor • MCP (Model Context Protocol) • Claude Code • GitHub Copilot • AI Coding Agents  
Prompt Engineering • LLM Evaluation • LLMOps  
Evals: Offline and Online Evaluation • LLM-as-a-Judge • Golden Datasets • Eval Gates in CI • Ragas • DeepEval • promptfoo  
AI Debugging • AI-assisted Root Cause Analysis  
Agentic SRE: AI-driven Triage • Alert Correlation • Guardrailed Auto-remediation  
AIOps • MLOps • Generative AI • AI Infrastructure  
Model Serving and Inference: vLLM • KServe • Ray Serve • NVIDIA Triton  
GPU Platforms: NVIDIA GPU Operator • Kubernetes Dynamic Resource Allocation • Gateway API Inference Extension • Inference Autoscaling  
AI Gateways: Model Routing • Fallbacks • Rate Limits • Token Budgets • Semantic Caching • LiteLLM  
RAG • Vector Databases • Semantic Search • Qdrant  
Hybrid Search • Reranking • Embeddings • Chunking Strategies • pgvector  
PyTorch • NumPy • Prophet • Hyperparameters • ML Models  
Fine-tuning and Optimization: LoRA • PEFT • Distillation • Quantization  
Feature Stores: Feast • S3 • Redis • Tecton  
Experimentation and Delivery: MLflow • DVC • Kubeflow • Model Deployment  
Model Registry • Shadow and Canary Model Releases • Model Rollback  
Ollama • Hugging Face • Apache Airflow  
Drift Detection: Alibi Detect • NannyML  
LLaMA • LangChain • LangGraph  
LLM Workflow Observability • Response-level Tracing for AI Workflows  
LLM Observability: OpenTelemetry GenAI Semantic Conventions • Langfuse • Arize Phoenix • LangSmith  
AI SLOs: Time to First Token • Tokens per Second • Quality Scores • Groundedness • Cost per Request  
AI Guardrails and Security: OWASP Top 10 for LLM Applications • Prompt Injection Defense • PII Redaction • Least-privilege Tool Access  
AI Governance: NIST AI RMF • ISO/IEC 42001 • EU AI Act Readiness • Model Cards • AI Bill of Materials  
AI FinOps: Token Cost Attribution • Prompt Caching • Model Right-sizing

---

### Programming and Backend Engineering

Languages:  
Python • Java • JavaScript • TypeScript • Node.js • Groovy • Go

Core Concepts:  
Data Structures • Algorithms • OOP • Design Patterns • Concurrency • Testing Strategy

Backend and APIs:  
REST • OpenAPI • Microservices Architecture  
gRPC • GraphQL • AsyncAPI • Event-driven Architecture • Webhooks  
API Design: Versioning • Idempotency Keys • Pagination • Rate Limiting • Backward Compatibility

Scripting:  
Bash • Shell • Python Automation

---

### Data, Messaging and Storage

Streaming and Messaging:  
Apache Kafka • RabbitMQ  
Amazon SQS • SNS • Kinesis • Kafka Connect • Schema Registry  
Event-driven Patterns: Transactional Outbox • Change Data Capture • Dead-letter Queues • Exactly-once Semantics

Databases and Storage:  
MongoDB • Snowflake • PostgreSQL • MySQL • Microsoft SQL Server  
Redis • DynamoDB • OpenSearch  
Vector Stores: Qdrant • pgvector • OpenSearch Vector Search  
Replication • Sharding • Backup and Point-in-time Recovery • Schema Migrations • Data Retention

---

### Networking and Distributed Systems

Distributed Systems • System Design • Microservices  
Consistency Models • Consensus (Raft) • Partitioning • Caching Strategy  
Load Balancing • Service Mesh  
DNS • TCP/IP • Subnetting  
Kubernetes Networking: CNI • Cilium • NetworkPolicies • Gateway API • Ingress  
VPC Architecture • Network Security  
Transit Gateway • PrivateLink • mTLS • Zero Trust Networking • CDN and Edge

---

### Security and Best Practices

IAM • OWASP • Secure Coding  
Secrets Management • Identity and Access Control  
Workload Identity: EKS Pod Identity • IRSA • SPIFFE/SPIRE • OIDC Federation for CI/CD  
Secrets Tooling: HashiCorp Vault • AWS Secrets Manager • External Secrets Operator  
OPA • Kyverno • Trivy • SBOM  
Supply Chain Security: SLSA • Sigstore/Cosign • Artifact Attestations • OpenSSF Scorecard • Dependabot  
Application Security: SAST • DAST • SCA • Secret Scanning (Gitleaks) • IaC Scanning  
Runtime Security: Falco • Pod Security Standards • CIS Benchmarks  
AI Security: Agent Permission Boundaries • Sandboxed Tool Execution • Model and Data Supply Chain Integrity  
Zero Trust • Least Privilege • Compliance as Code (SOC 2, ISO 27001)

---

### Software Delivery and Engineering Practices

DevOps • CI/CD • GitOps  
Trunk-based Development • Feature Flags (OpenFeature) • Ephemeral Environments  
Release Engineering • Canary Deployments • Blue/Green Deployments  
Progressive Delivery • Rollback Readiness  
Automated Canary Analysis • Rollback on SLO Burn • Change Risk Assessment  
DORA Metrics • Value Stream Management • Developer Productivity (SPACE, DevEx)  
Conventional Commits • Semantic Versioning • Automated Release Notes  
Agile • Scrum • Coaching and Mentoring  
Technical Leadership • Architecture Decision Records • RFC-driven Design • Cross-team Alignment

---

### Observability-Driven Engineering

Log Analysis • Performance Metrics  
Root Cause Analysis • Production Debugging  
Monitoring Strategy • Customer-impact Visibility  
Critical User Journey SLOs • Business KPI to SLI Mapping  
Observability as Code: Dashboards, Alerts and SLOs in Version Control  
Observability for AI Workloads: Token Usage • Latency • Quality and Cost Signals  
Telemetry Governance: Sampling • Retention • Cardinality Budgets

---

## Engineering Principles

- **Design for failure, not only success**
- **Observability is a first-class feature**
- **SLOs and error budgets drive engineering decisions**
- **Automate everything repeatable**
- **Optimize for customer experience, reliability, simplicity and debuggability**
- **Treat the platform as a product and developers as its customers**
- **Ship small, reversible changes through progressive delivery**
- **Secure by default, compliant by design**
- **Measure what matters: SLOs for reliability, DORA for delivery, unit cost for efficiency**
- **AI systems are production systems: evaluated, observed, governed and cost-controlled**
- **Learn blamelessly from every incident**

---

## Current Focus

- AI-powered **self-healing systems**
- **LLM observability and reliability engineering**
- **Response-level tracing for AI workflows**
- **AIOps and MLOps for production automation**
- **Cost-efficient cloud architecture at scale**
- **Agentic SRE**: AI agents for triage, RCA and human-approved remediation
- **Evaluation-driven delivery** for LLM and agent systems
- **Internal developer platforms and golden paths** for cloud-native and AI workloads
- **GPU and LLM inference platform reliability** on Kubernetes
- **Software supply chain security and policy as code**

---

## Connect With Me

Bengaluru, India  
Phone: 9958093381  
Email: sanjeev901115@gmail.com  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sanjeev%20Mishra-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/sanjeev0120)  
[![GitHub](https://img.shields.io/badge/GitHub-sanjeev0120test-black?style=for-the-badge&logo=github)](https://github.com/sanjeev0120test)

---
