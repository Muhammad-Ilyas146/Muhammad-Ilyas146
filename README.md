## Hi, I'm Muhammad Ilyas 👋

**AI Engineer** building LLM systems that run in production: structured extraction, RAG, agents that take real actions, and browser automation, served through **Python / FastAPI** on **Docker** and **AWS**.

- 🧑‍💻 2 years at CognitoSoft (Lahore): Associate AI/ML Engineer → AI Solutions Engineer, taking client projects from requirements to deployed systems
- 🎯 Looking for roles as **AI Engineer**, **Forward Deployed Engineer**, or **Python / FastAPI Backend Engineer**
- 🎓 BS Computer Science, Namal University (full merit scholarship). Final-year project with industry partner Sybrid: text storyboards → animated video with Stable Diffusion and ControlNet
- 📫 [LinkedIn](https://www.linkedin.com/in/dev-muhammad-ilyas) · muhammadilyas3590@gmail.com

---

### 🔧 Featured projects

Every project ships with tests, CI, and an evaluation whose numbers are in its README, including what didn't work.

| Project | What it does | Measured result |
|---|---|---|
| **[support-agent](https://github.com/Muhammad-Ilyas146/support-agent)** | Customer-support agent that files claims, issues refunds and reschedules deliveries through tools. Business rules and authorization enforced in code, human approval for large refunds, full audit trail. Also an **MCP server**: any MCP client (Claude Desktop, Cursor) gets the same guardrails. | 24/24 scenarios with code guardrails vs 16/24 with the prompt alone, which paid an unapproved $180 refund and leaked another customer's address |
| **[portal-rpa](https://github.com/Muhammad-Ilyas146/portal-rpa)** | Playwright bot that files invoices into a supplier portal with no API, exactly once: check-before-submit, retries, re-login, pop-up handling, traces on failure. | 0 duplicates vs 15 for a naive script when the portal errors after saving; 32/32 filed on a "bad day" |
| **[research-orchestrator](https://github.com/Muhammad-Ilyas146/research-orchestrator)** | LangGraph planner, researcher, analyst, writer and critic write reports where every sentence cites a source. Citations checked in code, human approval of the plan with `interrupt()`, checkpoints so crashed jobs resume. | Measured against a single LLM call on 8 topics: 98% vs 89% of sentences cited, but no gain in accuracy (89% vs 93% supported) at 3× the calls |
| **[grounded-qa](https://github.com/Muhammad-Ilyas146/grounded-qa)** | RAG over company documents with citations and "I don't know" refusals. BM25, dense and hybrid retrieval compared on 49 hand-written questions. | 98% retrieval hit@3 (dense); 98% answer accuracy, all unanswerable questions refused |
| **[DocExtract API](https://github.com/Muhammad-Ilyas146/docextract)** | Invoice PDFs → validated JSON. LLM extraction with schema validation and self-correcting retries, plus business-rule checks that flag totals that don't add up. | Field-level accuracy evaluation; feeds portal-rpa |

<sub>Stack across these: FastAPI · Pydantic · LangGraph · MCP · Playwright · OpenAI / Gemini APIs (tool calling, JSON output) · fastembed · PostgreSQL · SQLite · Docker · GitHub Actions</sub>

Also: **[animgen](https://github.com/Muhammad-Ilyas146/animgen)** (storyboard-to-animation with Stable Diffusion).

---

### 🧰 Tech I work with

**LLMs & AI:** LangGraph · LangChain · RAG · tool-calling agents · LLM evaluation · Qdrant / FAISS / Chroma · Hugging Face · LoRA/QLoRA fine-tuning · vLLM · Ollama · OpenAI / Gemini APIs
**Backend:** Python · FastAPI · Pydantic · SQLAlchemy · PostgreSQL · REST · WebSockets · JWT/OAuth
**Automation:** Playwright · RPA for portals without APIs
**ML & CV:** PyTorch · scikit-learn · YOLO · OpenCV · ONNX Runtime
**Infra:** Docker · AWS (incl. Bedrock) · GitHub Actions · Linux
