# Hi, I'm Govindaraj 👋

🌐 **Portfolio:** [govindaraj.vercel.app](https://govindaraj.vercel.app) — case studies, animated explainers and an AI assistant that answers questions about my work, with citations.

## AI Engineer | RAG & LLM Applications | NLP | MLOps | Production AI Systems

I build **production-oriented AI systems** across LLM applications, Retrieval-Augmented Generation (RAG), NLP, evaluation, and MLOps.

My work goes beyond making models work — I focus on **measuring performance, understanding failures, improving reliability, and deploying AI systems as production software.**

> **Build → Measure → Analyze Failures → Improve → Deploy**

---

## 🚀 Featured Projects

### 🔎 RAG-Based Incident Intelligence Assistant

End-to-end **Retrieval-Augmented Generation system** for retrieving and reasoning over incident knowledge.

**Pipeline:**
Ingest → Chunk → Embed → Retrieve → Generate → Evaluate

**Key engineering work:**

- Citation-grounded incident responses
- Retrieval quality evaluation
- Faithfulness / groundedness evaluation
- Retrieval failure analysis
- Benchmark-driven evaluation
- Evidence-aware response generation
- Production-oriented RAG architecture

**Key learning:**
A reliable RAG system requires evaluating the **retrieval layer and evidence quality**, not simply measuring whether the LLM produces a plausible answer.

---

### 🤖 LLM-Powered AIOps Platform

AI-assisted incident analysis platform combining **statistical anomaly detection with LLM-powered reasoning and explanations**.

**Key capabilities:**

- Prometheus metric ingestion
- Statistical anomaly detection
- Incident analysis
- LLM-assisted investigation
- Plain-English incident summaries
- AI-assisted operational workflows

The project shows how traditional monitoring and statistical detection can be combined with LLMs to make operational data easier to investigate and understand.

---

### ⚙️ Secure MLOps Platform on AWS EKS

Production-oriented MLOps infrastructure designed around **reproducible infrastructure, GitOps deployment, observability, and security**.

**Stack:**

- AWS EKS
- Terraform
- Kubernetes
- Helm
- ArgoCD
- Prometheus
- Grafana
- Alertmanager
- Trivy
- Gitleaks

**Key engineering work:**

- Infrastructure-as-code with Terraform
- GitOps-based deployment with ArgoCD
- Environment-specific Helm configuration
- Kubernetes-based ML workload deployment
- Monitoring and alerting
- Container and secret security scanning
- Reproducible infrastructure

---

## 🏆 Production NLP — Support Ticket Intelligence

Production-oriented NLP classification system for automated support-ticket triage.

**Classification:**
Incident, Problem, Request, Change

**Champion Model:**
**TF-IDF + Linear SVM**

**Benchmark Result:**
**88.30% accuracy | 88.83% macro F1**

A key engineering finding: the lightweight **TF-IDF + Linear SVM** approach outperformed the evaluated **DistilBERT + LoRA** approach on the benchmark dataset.

The project includes:

- Feature engineering
- Multiple model comparisons
- Hyperparameter tuning
- Error and failure analysis
- FastAPI inference API
- Docker containerization
- Kubernetes deployment
- Prometheus / Grafana observability
- Automated testing

**Key learning:**
More complex models do not automatically produce better results. On this dataset, a lightweight classical NLP approach provided the best combination of **performance, simplicity, speed, and deployability.**

---

## 🧠 Technical Focus

### AI / Machine Learning

Python • NLP • Scikit-learn • Transformers • TF-IDF • Classification

### LLM Engineering

LLMs • RAG • Embeddings • Vector Search • Prompt Engineering • LLM Evaluation • Grounding • Agentic Workflows

### Backend & Data

FastAPI • REST APIs • Pandas • NumPy • SQL

### MLOps & Cloud

Docker • Kubernetes • AWS • EKS • Terraform • Helm • ArgoCD

### Observability & Security

Prometheus • Grafana • Alertmanager • Trivy • Gitleaks

---

## 🔬 Engineering Principles

- **Measure before optimizing**
- Prefer the **simplest solution that performs well**
- Evaluate **retrieval before blaming generation**
- Analyze failures instead of hiding them
- Prioritize **grounded and reliable AI outputs**
- Design systems for reproducibility and deployment
- Treat AI systems as **software systems, not just models**
- Use evaluation to drive engineering decisions

---

## 🎯 What I Build

My work sits at the intersection of:

**AI/ML → LLMs → RAG → Agentic Systems → MLOps → Production Engineering**

I am particularly interested in building AI systems that are **measurable, reliable, observable, and deployable** rather than treating AI as a standalone model or API call.

---

## 📫 Connect

- 💼 [LinkedIn](https://www.linkedin.com/in/govindaraj-mn)
- 📧 [Email](mailto:govindarajmn7@gmail.com)

---

⭐ Explore the repositories below for implementations, experiments, evaluations, and engineering decisions behind these projects.
