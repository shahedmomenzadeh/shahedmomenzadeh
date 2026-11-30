# 👋 Hi, I'm Shahed Momenzadeh

**AI & Machine Learning Engineer | Vision-Language & Agentic Systems | Computer Vision Researcher**

📍 Tehran, Iran · [GitHub](https://github.com/shahedmomenzadeh) · [LinkedIn](https://www.linkedin.com/in/shahed-momenzadeh/) · 📧 [m.shahed2001@gmail.com](mailto:m.shahed2001@gmail.com)

---

## 🧑‍💻 About Me

AI Engineer and Computer Vision Researcher pursuing a Master's in Electrical Engineering at K. N. Toosi University of Technology. I build end-to-end multimodal and agentic systems—spanning **Vision-Language Model (VLM) post-training & RL alignment (SFT / GRPO)**, **production document OCR pipelines**, **autonomous AI agents (MCP)**, and **surgical video understanding**.

---

## 🚀 Featured Projects

### 1. [Surgical-VLM](https://github.com/shahedmomenzadeh/Surgical-VLM) — *Vision-Language Model Post-Training, Alignment & Operative Reporting*
End-to-end research monorepo for fine-grained cataract surgery video understanding and automated clinical operative reporting (`Qwen3-VL-2B`).
- **4-Stage Progressive Training:** Multi-stage **SFT** (clip-level perception + long-horizon full-video coherence) followed by **GRPO** (Group Relative Policy Optimization) reinforcement learning with anti-forgetting replay.
- **Dataset & Evaluation:** Automated dataset curation pipeline, 989 clip-level + 15 full-video benchmarking suite with **LLM-as-a-Judge** grading, and a video-to-report pipeline with **YOLO** segmentation and causal memory.
- **Tech Stack:** `PyTorch` · `Transformers` · `TRL` · `PEFT (LoRA)` · `DeepSpeed` · `Liger-Kernel` · `FlashAttention` · `bitsandbytes` · `Weights & Biases` · `Gradio` · `uv`

### 2. [Persian OCR Pipeline](https://github.com/shahedmomenzadeh/persian-ocr) — *Local-First Modular RTL Document OCR*
Single-GPU (6 GB VRAM–safe) modular Persian (RTL) document OCR pipeline for scanned PDFs and images, exposed via CLI and FastAPI.
- **Hybrid Recognition & Layout:** Combines `PP-DocLayout_plus-L` layout analysis and `SLANet_plus` table structure parsing with pluggable CTC recognizers (`Bina-0.2-Rizeh`), region VLM (`Bina-0.4-Koochik` / `Nemotron-3.5-Parse`), and smart **hybrid CTC + VLM escalation** with cell-ink recovery.
- **RTL & 2-Phase Spellchecking:** Band-aware RTL reading-order reconstruction, Unicode/ZWNJ normalization, and a 2-phase spellchecker using visual-confusion weighted **Damerau-Levenshtein / SymSpell** + **5-gram KenLM** beam-search rescoring.
- **Tech Stack:** `PaddleOCR / PaddleX` · `Transformers` · `FastAPI` · `Uvicorn` · `Typer` · `PyPDFium2` · `OpenCV` · `KenLM` · `Pydantic` · `Docker`

### 3. [Neural-Agent](https://github.com/shahedmomenzadeh/Neural-Agent) — *Always-On Personal AI Assistant*
Minimal, containerized personal AI agent orchestrated with Docker Compose, supporting Telegram, local web UIs, persistent memory, and human-in-the-loop approvals.
- **Agentic Architecture:** SQLite-backed inbox/outbox worker with mid-turn steering, **two-tier model routing** (`FAST_MODEL` / `STRONG_MODEL`), cron scheduling (`croniter`), and nightly memory consolidation (`/dream`).
- **Security & Integrations:** **Model Context Protocol (MCP)** tool server, interactive Telegram Approve/Deny gates for risky commands, masked secret injection (`with-secrets`), and optional GitHub App workspace backups.
- **Tech Stack:** `Python` · `Docker Compose` · `MCP` · `SQLite` · `Telegram Bot API` · `OpenAI-Compatible APIs` · `PyJWT` · `croniter`

---

## 🛠️ Skills & Technologies

- **Languages & Frameworks:** `Python` · `PyTorch` · `FastAPI` · `Streamlit` · `Gradio` · `Typer` · `Pydantic`
- **LLM & VLM Post-Training:** `Transformers` · `TRL` · `PEFT / LoRA` · `GRPO / RL Alignment` · `SFT` · `DeepSpeed` · `Accelerate` · `Liger-Kernel` · `bitsandbytes` · `FlashAttention`
- **Agentic & RAG Systems:** `Model Context Protocol (MCP)` · `LangChain` · `LangGraph` · `FAISS` · `OpenAI-Compatible APIs` · `Tool Use & Scheduling`
- **Computer Vision & OCR:** `PaddleOCR / PaddleX` · `YOLO` · `OpenCV` · `PyPDFium2` · `Segmentation & Tracking` · `Table & Layout Parsing`
- **NLP & Post-Processing:** `KenLM` · `SymSpell` · `RTL Reading-Order Reconstruction` · `Unicode / ZWNJ Normalization`
- **Infra & Tooling:** `Docker` · `Docker Compose` · `SQLite` · `uv` · `Weights & Biases` · `Hugging Face Hub` · `Git / GitHub`

---

## 💼 Work Experience

**Computer Vision Researcher**  
_ARAS (Advanced Robotic and AI Solutions), Tehran, Iran_ · _Dec 2023 – Present_

- Developed a computer vision system for objective surgical skill assessment, including a curated dataset of 6,000+ annotated frames from cataract surgeries.
- Engineered segmentation and tracking algorithms to extract surgical tool trajectories with high accuracy.
- Co-developed an agentic RAG surgical training assistant, achieving a **Top 10 finish at the Sharif LLM Hackathon** out of 120 teams.

**Generative AI Bootcamp Mentor**  
_Daneshkar_ · _Nov 2025 – Jun 2026_

- Mentored bootcamp participants on Generative AI, LLMs, and building practical AI applications.

---

## 🎓 Education

**K. N. Toosi University of Technology**  
Master’s in Electrical Engineering · Tehran, Iran

---

## 🌐 Connect With Me

- [GitHub](https://github.com/shahedmomenzadeh)
- [LinkedIn](https://www.linkedin.com/in/shahed-momenzadeh/)
- 📧 [m.shahed2001@gmail.com](mailto:m.shahed2001@gmail.com)

---

> _“Driven by curiosity, I build intelligent systems to empower discovery and decision-making.”_

---

![Shahed's GitHub stats](https://github-readme-stats.vercel.app/api?username=shahedmomenzadeh&show_icons=true&hide_title=true)
