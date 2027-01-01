# Hi, I'm Siddardha Shayini 👋
 
**AI/ML Engineer** · building **safe, local-first AI systems** · creator of **Actentra**, **TAEL**, **OlaiEdge**, **HERM4AI** and **StrataSLM** · applied AI that holds up under real-world constraints, on devices never meant to run AI.
 
📍 Hyderabad, India &nbsp;|&nbsp; 🟢 Open to AI/ML and software engineering roles
 
[![Portfolio](https://img.shields.io/badge/Portfolio-siddardhashayini.github.io-DD9152)](https://siddardhashayini.github.io/SiddardhaShayini/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/siddardha-shayini/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-SiddardhaShayini-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/SiddardhaShayini)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Profile-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?hl=en&user=eQvxPZIAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--6909--073X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0002-6909-073X)
 
---
 
### 🧠 About Me
 
* 💼 **Role:** AI/ML Engineer specializing in Agentic AI, AI agent security, Generative AI, LLM fine-tuning, agent memory, Computer Vision, and edge/local LLM inference.
* 🔬 **Focus:** Local-first, privacy-preserving AI: deterministic security boundaries for agent tool calls, fine-tuning small models (QLoRA), serving them as GGUF on CPU-only hardware, and wrapping them in reliable agent runtimes (tool calling, persistent memory, context management).
* 🛠️ **Currently building:** [**Actentra — Deterministic AI Agent Security Layer**](https://github.com/SiddardhaShayini/Actentra).
* 🏅 **Recognition:** OlaiEdge is indexed in the [XERJ Corpus Hub](https://hub.xerj.org/contributors/SiddardhaShayini), an open-source reference library for AI coding agents.
* 🎓 **Education:** B.Tech, Computer Science & Engineering (AI & ML), Vignan Institute of Technology and Science, Hyderabad (2022–2026).
* 👀 **Interests:** Applied AI, Agentic AI, AI agent security, Local LLMs, NLP, Computer Vision, MLOps.
---
 
### 🚀 Featured Projects
 
| Project | What it is | Stack |
|---|---|---|
| 🛡️ **[Actentra — Deterministic AI Agent Security Layer](https://github.com/SiddardhaShayini/Actentra)** *(actively developing · Open Source)* | Local-first, in-process Python execution boundary for AI agents (**not an OS sandbox**). Enforces deny-overrides YAML policies, exact-action hash-bound approvals, durable principal taint and budgets, and verified postconditions. Includes scoped filesystem/HTTP/SQLite executors, framework and MCP adapters, secret and identity controls, crash-resilient lifecycle management, and SHA-256 hash-chained receipts in SQLite WAL. Zero LLMs in the enforcement path. *Intelligence proposes. Actentra decides.* | Python, YAML policies, SQLite WAL, MCP, agent-framework adapters |
| 🧠 **[TAEL — Task-Adaptive Efficient Language AI](https://github.com/SiddardhaShayini/TAEL)** *(Open Source · dual-licensed)* | Local-first, privacy-first offline desktop AI assistant designed for consumer hardware. Keeps chat, documents, embeddings and inference on-device, with no cloud APIs or background services. Combines local GGUF inference, user-controlled memory, hybrid RAG, document understanding/OCR and human-verified prompt enhancement. | Tauri v2, React, TypeScript, Rust, Python, llama.cpp, SQLite + sqlite-vec |
| ⚡ **[OlaiEdge](https://github.com/SiddardhaShayini/OlaiEdge)** *(formerly FastAgent · Open Source, MIT)* | Headless, drop-in local LLM runtime (SDK + background daemon) for desktop apps. Cuts steady-state prompt latency from **~3,500 ms to ~73 ms** on a CPU-only, 8 GB machine with **zero OOM failures** in long tool loops. Adds a RAM-budget enforcer, process watchdog, multi-tab slot cache, and offline signed licensing; **26 tests**. **Indexed in the [XERJ Corpus Hub](https://hub.xerj.org/contributors/SiddardhaShayini).** [Paper](https://doi.org/10.5281/zenodo.22918273) | Python, llama.cpp, LCP slot caching, 8-bit KV-cache quantization, GBNF, Electron/Tauri/Flutter SDKs |
| 🧠 **[HERM4AI](https://github.com/SiddardhaShayini/HERM4AI)** *(Open Source, MIT)* | Human-like Evolving & Reasoning Memory for AI: a model-free cognitive memory architecture for LLM agents (valid-time store, 7-slot working memory, associative knowledge graph, sleep-phase consolidation, ACT-R arbitration, Q-MIA provenance). Shows flat vector RAG suffers temporal inversion (41.7% obsolete retrievals), dual collapse (9.0% top-1 at 10k passages), and prompt poisoning (33–40% hallucination); HERM4AI reaches **100% on 7 benchmark suites at <2 ms CPU latency**; **36 tests**. [Paper](https://zenodo.org/records/23978209) | Python, SQLite, Knowledge Graphs, ACT-R |
| 🐾 **[WildGuardAI](https://github.com/SiddardhaShayini/WildGuardAI-Real-Time-Wildlife-Conflict-Prediction)** *(IEEE Xplore, 2026)* | Real-time wildlife-conflict prediction from camera feeds with GPS-based alerts for forest officers and villagers. | YOLOv12n, BoT-SORT, Kalman Filter, Flask, SQLite |
 
**More projects:**
* 🛠️ [TAEL-Agent](https://github.com/SiddardhaShayini/TAEL_Agent) · [🤗 Model](https://huggingface.co/SiddardhaShayini/TAEL_Agent): separate local autonomous SWE agent built on QLoRA-fine-tuned IBM Granite 3.1 2B, with sandboxed tools, persistent memory, context management and a VS Code extension; passed 8/8 benchmark domains.
* 🧱 [StrataSLM](https://github.com/SiddardhaShayini/StrataSLM): featherweight, deterministic local AI runtime and bi-temporal cognitive memory engine for 8 GB, CPU-only laptops (prefix-canonical caching, 6-phase injection-safe agent state machine, CoALA 4-tier memory with hybrid RRF retrieval, 3-stage resource governor).
* 🧓 [JivanMitra](https://github.com/SiddardhaShayini/JivanMitra---Offline-First-Intelligent-AI-Assistant-using-RAG-Agents): offline-first, voice-enabled, multilingual AI companion for elders in India (LangChain, RAG, agentic AI).
* 🪶 [Hearthwren](https://github.com/SiddardhaShayini/Hearthwren) *(in development)*: local-first, CPU-only AI coding agent.
* 🌍 [Terrascope AI](https://terrascope-ai.pages.dev/) *(live)*: zero-paid-API platform scoring any city or coordinate across 16 socio-environmental dimensions and 5 personas, using rule-based scoring over Open-Meteo, OpenStreetMap Overpass, and Wikipedia data. Deployed on Cloudflare Pages.
* 🔒 [Personal AI Agent](https://github.com/SiddardhaShayini/Personal-AI-Agent): local-first, privacy-focused assistant (Ollama, LanceDB).
* 📚 [Offline Deep Research Agent](https://github.com/SiddardhaShayini/Offline-Deep-Research-Agent-using-Ollama-Mistral-and-LangChain): reasons over documents entirely offline (Ollama, Mistral, LangChain).
* 🧑‍💼 [TalentRank AI](https://github.com/SiddardhaShayini/TalentRank-AI) ([live demo](https://talent-rank-ai-mocha.vercel.app/)): AI-assisted recruiting platform with JWT auth, AI candidate ranking, and analytics (React 18, Vite, Express, SQLite).
Full list in the [portfolio archive](https://siddardhashayini.github.io/SiddardhaShayini/#archive).
 
---
 
### 📄 Research
 
* **Beyond Flat Vector Retrieval: Mitigating the Dual Collapse and In-Context Prompt Poisoning of RAG via Structured Valid-Time Cognitive Architectures** (HERM4AI) — Zenodo, 2026 · [Read the paper](https://zenodo.org/records/23978209)
* **Hardware-Adaptive Inference Orchestration: Zero-Overhead Local LLM Agents on Resource-Constrained Edge Devices** (OlaiEdge) — Zenodo, 2026 · [Read the paper](https://doi.org/10.5281/zenodo.22918273)
* **Wild Guard AI: Real-Time Wildlife Conflict Prediction** — IEEE Xplore, ICICI 2026 · [View on IEEE Xplore](https://ieeexplore.ieee.org/author/626245326465493)
---
 
### 🏆 Open-Source Recognition
 
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/SiddardhaShayini/badge.svg)](https://hub.xerj.org/contributors/SiddardhaShayini)
 
**XERJ Corpus Hub Contributor.** OlaiEdge is indexed in the XERJ Corpus Hub, an open-source reference library that helps AI coding agents discover and reuse existing engineering implementations. The repository is publicly attributed to its creator and pinned to a stable, MIT-licensed commit snapshot, so agents retrieve relevant implementation passages with source and license information.
 
| Attribute | Details |
|---|---|
| **Project** | OlaiEdge |
| **Platform** | XERJ Corpus Hub |
| **Status** | Published |
| **License** | MIT |
| **Pinned commit** | [`b8351919f2`](https://github.com/SiddardhaShayini/OlaiEdge/commit/b8351919f2) |
| **Snapshot date** | October 25, 2026 |
| **Indexed** | 33 selected files · 5,536 lines |
 
[Contributor profile](https://hub.xerj.org/contributors/SiddardhaShayini) · [OlaiEdge repository](https://github.com/SiddardhaShayini/OlaiEdge) · [Indexed commit](https://github.com/SiddardhaShayini/OlaiEdge/commit/b8351919f2) · [Explore XERJ](https://github.com/xerj-org/xerj)
 
---
 
### 🤝 Open Source
 
* **Actentra**, **TAEL**, **OlaiEdge**, **HERM4AI** and **StrataSLM:** Creator and maintainer. TAEL is the offline desktop assistant; TAEL is dual-licensed under Apache 2.0 and a commercial-use license; OlaiEdge is indexed in the [XERJ Corpus Hub](https://hub.xerj.org/contributors/SiddardhaShayini).
* **[OpenAgentHQ/openagent-eval](https://github.com/OpenAgentHQ/openagent-eval):** Added a `SafetyMetric` using `NLIJudge`, with a lightweight regex fallback, registry/export support, and unit tests ([PR #403 merged](https://github.com/OpenAgentHQ/openagent-eval/pull/403)).
* **[sklearn-genetic-opt](https://github.com/rodrigo-arenas/Sklearn-genetic-opt):** Contributor. Documented parallel processing with `n_jobs` in `GASearchCV` ([PR #178 merged](https://github.com/rodrigo-arenas/Sklearn-genetic-opt/pull/178), resolving Issue #152).
---
 
### 🛠️ Tech Stack & Skills
 
| Area | Tools |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, Java, C, C++, Rust, SQL |
| **AI/ML & Vision** | LLMs, Agentic AI, IBM Watson AI models, LLM Fine-Tuning (QLoRA/LoRA), RAG, Hybrid Retrieval (BM25 + Vector, RRF), Document Understanding, OCR, NLP, Computer Vision, scikit-learn, TensorFlow, YOLOv12n, BoT-SORT, Kalman Filter, Vector Embeddings, Knowledge Graphs, Bi-Temporal Memory |
| **LLM & Agent Systems** | Ollama, llama.cpp, GGUF, KV-Cache Quantization, Prompt Caching, Grammar-Constrained Decoding (GBNF), Tool Calling, Function Calling, Persistent Agent Memory, ReAct, Deterministic Agent Runtimes, OpenAI-Compatible APIs |
| **AI Agent Security** | Policy-as-Code (YAML), Prompt-Injection Defense, Taint Tracking, Least-Privilege Execution, Human-in-the-Loop Approvals, Tamper-Evident Audit Logs, Model Context Protocol (MCP), SSRF Defense, Ed25519 Signing, Fail-Closed Design |
| **Frameworks & Tools** | IBM Cloud, IBM BoB, Cloud Computing, Tauri v2, React, Tailwind CSS, PyMuPDF, Tesseract OCR, FastAPI, Flask, LangChain, LangGraph, N8N, Node.js, Streamlit, LanceDB, ChromaDB, SQLite (WAL / FTS5 / sqlite-vec), ONNX Runtime, asyncio, Typer, pytest / Hypothesis, Ruff / Mypy, GitHub Actions, uv, Hugging Face, Git/GitHub, VS Code Extension Development, REST APIs |
 
---
 
### 🏅 Certifications & Training
 
* Oracle Certified Foundations Associate: Agentic AI
* Accenture LearnVantage: Certification Program in Applied Generative AI and Agentic AI Certification
* Deep Research with LangGraph (LangChain Academy)
* Hugging Face Agents Course
* Databricks Fundamentals (Databricks Academy)
* TCS iON NQT (IT): Qualified
---
 
### 📫 Get in Touch
 
Open to AI/ML engineering and software roles: [LinkedIn](https://www.linkedin.com/in/siddardha-shayini/) · [Email](mailto:siddardhashayini3@gmail.com) · [Portfolio](https://siddardhashayini.github.io/SiddardhaShayini/)
 
---
 
### ⚡ Fun Fact
 
I enjoy turning **complex AI ideas into simple, usable systems**, especially for people in low-resource settings and for devices that were never meant to run AI.
 