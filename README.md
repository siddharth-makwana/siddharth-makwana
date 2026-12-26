# Siddharth Makwana

### AI Engineer | RAG, LLM agents, voice AI & evals

Final-year Computer Engineering student at NMIMS (B.Tech, 2027) who builds and measures LLM applications: RAG pipelines, tool-calling agents and voice interfaces, with evals behind them and full-stack skills to ship them.

**Available:** internship now, full-time from mid-2027.

## Currently

- Software Engineer at **Ocean Wave Web** (Miami, US SaaS team, remote), working on MERN products, LLM/RAG pipelines and voice AI
- Building and managing client projects across payments, authentication and AI tooling, including **Dawn Littleton Music** (React, TypeScript, Supabase)
- Design & Creative Lead at **GDG On Campus** and **SANGAM**, NMIMS

## Selected Projects

**[ApexFlow](https://github.com/siddharth-makwana/ApexFlow)** (Python, Flask, React, ChromaDB, MongoDB, Docker)
Agentic RAG copilot that answers from company documents and live MongoDB data, with sources attached. Hybrid dense + BM25 retrieval with a cross-encoder rerank, per-user access filtering inside the retrieval step, ten switchable retrieval strategies, a model registry that falls back across Groq, Gemini and local Ollama models, voice mode, and a CI retrieval-regression gate. [Demo video](https://github.com/siddharth-makwana/ApexFlow/blob/main/docs/media/apexflow-walkthrough.mp4).

**[Vaiu](https://github.com/siddharth-makwana/Vaiu)** (Python, FastAPI, LangGraph, React/TypeScript, Qwen2.5 + LoRA, MLX, Twilio)
Voice agent for restaurant bookings in English and Hindi, through a browser voice form or a phone call. A LangGraph state machine with Pydantic-checked tool calls and a confirm-before-booking step enforced in code. Rules read each message first, then Groq (cloud) or my LoRA-fine-tuned Qwen2.5-1.5B on Apple MLX (offline) fills the gaps, and any detail the user did not clearly say is read back before booking. A CI gate runs 68 simulated conversations on every push and fails on any wrong booking.

**[MCP Defence Comparison](https://github.com/siddharth-makwana/mcp-defence-comparison)** (Python, MCP SDK, PostgreSQL, Docker)
Security evals for a tool-calling agent on an 8-tool MCP server. Three defences are added one at a time; the first two (restricted database roles with argument validation, and tool-description pinning) cut attack success from 15 of 36 to 2 of 36 held-out cases with no normal task blocked (gemini-3.5-flash-lite, one run per case).

**[DriftSentry](https://github.com/siddharth-makwana/DriftSentry)** (Python, scikit-learn)
Pre-registered study of when a fraud-detection model should retrain: 18 retraining triggers compared on PaySim (simulated drift) and IEEE-CIS (real drift). Each experiment's protocol was committed before its results, and the repo includes the raw results, reproduction commands and the paper.

**[EdgeControl](https://github.com/siddharth-makwana/EdgeControl)** (Swift, macOS)
Menu bar app that turns the edges of a Mac trackpad into controls: slide for volume, brightness and keyboard light, swipe to skip tracks, double-tap a corner to run an action. Reads raw touches through a private Apple framework and classifies gestures in a pure engine with a built-in self-test.

**[RenewX](https://github.com/siddharth-makwana/RenewX)** (Node.js, Express, MongoDB, JWT)
Peer-to-peer renewable-energy marketplace where producers list solar, wind and biogas units and consumers and investors transact. Three roles (producer, consumer, investor) enforced by role-restricted API routes behind JWT authentication.

**Private work** (no public repository)
- **Dawn Littleton Music**: client site with a streaming player, role-based auth and an admin CMS (React 18, TypeScript, Supabase).

## Tech

- **AI / LLM:** LangChain, LangGraph, MCP, Ollama, Hugging Face, LoRA fine-tuning (PEFT), MLX, Groq, ChromaDB, FAISS, Twilio voice
- **Languages:** Python, TypeScript, JavaScript, Java, C++, SQL, Swift
- **Frontend:** React, Next.js, Tailwind CSS
- **Backend and data:** Node.js, Express, Flask, FastAPI, MongoDB, PostgreSQL, SQLite, Supabase, Firebase
- **Tools:** Git, GitHub Actions, Docker, pytest, Vercel, Stripe
- **Concepts:** REST API design, JWT/RBAC auth, agentic AI and tool calling, RAG, vector databases, hybrid retrieval (semantic + BM25)

## Certifications

- Google Cybersecurity Professional Certificate
- Prompt Engineering and ChatGPT Advanced Data Analysis (Vanderbilt)
- GIAC Fundamentals of Information Security

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/siddharth-singh-makwana-726a3b216)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:siddharthsingh.makwana293@nmims.in)
