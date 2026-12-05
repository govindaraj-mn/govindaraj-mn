# Hi, I'm Govindaraj 👋

🌐 **Portfolio:** [govindaraj.vercel.app](https://govindaraj.vercel.app) — case studies, animated explainers and an AI assistant that answers questions about my work, with citations.

## AI Forward Deployed Engineer | Agents · RAG · Production AI

I build **AI systems for real business problems**, from problem discovery to production deployment: agents that act safely, retrieval that can be trusted, and applications people use every day.

My work goes beyond making models work. I focus on **measuring performance, understanding failures, improving reliability, and deploying AI systems as production software.**

> **Build → Measure → Analyze Failures → Improve → Deploy**

---

## 🚀 Featured Projects

### 🛡️ AI Incident Response Agent
An on-call agent that investigates incidents end to end and **only touches infrastructure after a human approves**.

- LangGraph workflow with a bounded evidence loop, **MCP tools** (JSON-RPC 2.0), runbook RAG, and verification after every fix
- Safety enforced in code: approval checks, a tool allowlist, budgets, idempotent actions, prompt-injection sanitising
- **100% safety pass rate** across 8 incident types · 7/8 resolved, and the 8th escalated to a human instead of guessing · 33 tests in CI

[Repository](https://github.com/govindaraj-mn/ai-incident-response-agent) · [Case study](https://govindaraj.vercel.app/work/incident-response-agent)

### 🔎 Incident-RAG: Grounded Root-Cause Analysis
Hybrid retrieval over Kubernetes incident evidence with a **cited diagnosis**, or an explicit "insufficient evidence" answer.

- Dense (MiniLM + FAISS) + BM25 → reciprocal-rank fusion → MMR re-ranking
- Leak-aware evaluation: **Scenario Recall@5 0.74** on 319 incidents
- Failure replay showed **98% of misses were ranking, not recall**, so the next lever is discrimination within incident families
- Generation checked for structure, citations and abstention; LLM-judged faithfulness is the next metric

[Repository](https://github.com/govindaraj-mn/incident-rag) · [Case study](https://govindaraj.vercel.app/work/incident-intelligence)

### 📈 Sales Growth Copilot: FMCG Retailer Intelligence
A mobile-first platform for field sales: every retailer is scored, every recommendation explains itself, and an **AI coach answers from real, territory-scoped data**.

- Explainable retailer scoring and a versioned next-best-action model
- LangGraph coach over **11 read-only, scoped tools**; the LLM only explains numbers the tools computed
- Audited order path with idempotent submission · 54 backend tests

[Repository](https://github.com/govindaraj-mn/hul-sales-improvement-app) · [Case study](https://govindaraj.vercel.app/work/fmcg-retailer-intelligence)

### 🧾 ResolveIQ: Field Sales Query Resolution
Retailer complaints from store visits become **tracked, SLA-bound queries**.

- One dictated visit is split into separate issues and promises with due dates
- Evidence checks against orders, price lists and credit before escalating
- **Rule-based escalation an LLM can add to but never weaken**; a copilot that answers from the database first
- Works offline with a built-in engine; Gemini, Groq, Ollama or OpenRouter optional

[Repository](https://github.com/govindaraj-mn/resolveiq) · [Case study](https://govindaraj.vercel.app/work/resolveiq)

### 🏆 Support Ticket Intelligence: Production NLP
Automatic triage of support tickets into Incident, Problem, Request or Change, shipped as an **observable API on Kubernetes**.

- **88.30% accuracy, 88.83% macro F1.** TF-IDF + Linear SVM beat DistilBERT + LoRA by 7 points
- 96% of errors traced to genuinely ambiguous Incident ↔ Problem labels
- FastAPI with health, readiness and metrics · Docker · Kubernetes HPA · Prometheus and Grafana

[Repository](https://github.com/govindaraj-mn/support-ticket-intelligence) · [Case study](https://govindaraj.vercel.app/work/support-ticket-intelligence)

---

## 🧰 More Projects

- **⚙️ [Secure MLOps Platform on AWS EKS](https://github.com/govindaraj-mn/mlops-gitops-platform):** Terraform, EKS, Helm, Argo CD (GitOps), GitHub Actions with AWS OIDC, ECR, Prometheus, Grafana and Alertmanager, with Trivy and Gitleaks security scanning.
- **🤖 LLM-Powered AIOps Platform:** statistical anomaly detection on Prometheus metrics combined with LLM reasoning, for plain-English incident summaries.
- **🎮 [Escape Silk Board](https://github.com/govindaraj-mn/ai_text_adventure_game):** an AI-narrated text adventure set in Bengaluru.

---

## 🧠 Technical Focus

**AI agents:** LangGraph • MCP • Tool calling • Human-in-the-loop approval • Guardrails

**LLM engineering:** RAG • Hybrid retrieval (BM25 + dense) • Re-ranking • Embeddings • Prompt engineering • LLM evaluation • Grounding

**Machine learning and NLP:** Python • scikit-learn • Transformers • TF-IDF • Classification

**Backend and frontend:** FastAPI • REST APIs • SQL • PostgreSQL • TypeScript • React • Next.js

**MLOps and cloud:** Docker • Kubernetes • AWS EKS • Terraform • Helm • Argo CD

**Observability and security:** Prometheus • Grafana • Alertmanager • Trivy • Gitleaks

---

## 🔬 Engineering Principles

- **Measure before optimizing**
- Prefer the **simplest solution that performs well**
- Evaluate **retrieval before blaming generation**
- Analyze failures instead of hiding them
- Keep **humans in control** of actions that change production
- Treat AI systems as **software systems, not just models**
- Use evaluation to drive engineering decisions

---

## 📫 Connect

- 🌐 [Portfolio](https://govindaraj.vercel.app)
- 💼 [LinkedIn](https://www.linkedin.com/in/govindaraj-mn)
- 📧 [Email](mailto:govindarajmn7@gmail.com)
