# Shahed Momenzadeh

**AI Researcher · Master's Candidate**

Tehran, Iran

[![Resume](https://img.shields.io/badge/Resume-shahedmomenzadeh.github.io-1F4E79?style=flat-square)](https://shahedmomenzadeh.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shahed%20Momenzadeh-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shahed-momenzadeh/)
[![Email](https://img.shields.io/badge/Email-m.shahed2001%40gmail.com-555555?style=flat-square&logo=gmail&logoColor=white)](mailto:m.shahed2001@gmail.com)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

## About

AI Researcher and Master's Candidate specializing in Large Vision-Language Models (LVLMs), Generative and Agentic AI, and LLM inference optimization. My experience includes LLM post-training and alignment (SFT and GRPO), autonomous agent architectures, end-to-end computer vision and OCR pipelines, and multimodal medical data curation using PyTorch, Hugging Face, and LangChain.

## Selected Projects

### [Multimodal LVLM Alignment and Fine-Tuning](https://github.com/shahedmomenzadeh/Surgical-VLM)

A post-training pipeline for Qwen3-VL-2B-Instruct on surgical video datasets using 4-bit QLoRA. It combines supervised fine-tuning (SFT) for domain adaptation with Group Relative Policy Optimization (GRPO) to improve multimodal reasoning and procedural narration.

**Technologies:** Python, PyTorch, Hugging Face, LoRA/QLoRA, SFT, GRPO

### [Local Live Voice Agent](https://github.com/shahedmomenzadeh/local-live-voice)

A low-latency, self-hosted bilingual (Persian/English) live voice assistant with a WebRTC interface, multi-model ASR and neural TTS, selectable headless CLI and OpenAI-compatible LLM backends, coding and workspace agent tools, and a bundled Siftdog and SearXNG web-search MCP server.

**Technologies:** Python, FastAPI, WebRTC, Docker, PyTorch, Hugging Face, ASR, Neural TTS, MCP, Siftdog, SearXNG

### [Neural-Agent](https://github.com/shahedmomenzadeh/Neural-Agent)

A containerized personal AI agent built with Docker Compose, featuring an SQLite worker queue, an MCP server, two-tier LLM routing, persistent cross-session memory with nightly consolidation, cron scheduling, sandboxed execution with secret masking, and Telegram human-in-the-loop approvals.

**Technologies:** Python, Docker Compose, SQLite, MCP, OpenAI-compatible APIs, Telegram Bot API

### [Persian OCR and Document Intelligence Pipeline](https://github.com/shahedmomenzadeh/persian-ocr)

A Dockerized Persian OCR system supporting PDF and image ingestion, layout and table detection, text recognition, and custom RTL post-processing, including reading-order reconstruction, text normalization, and spellchecking. It is exposed through FastAPI, a CLI, and a web interface.

**Technologies:** Python, FastAPI, Docker, Computer Vision, Document Layout Analysis, NLP Post-Processing

### [Surgical Instrument Tracking and Kinematics](https://github.com/shahedmomenzadeh/tracker_dataset)

An end-to-end surgical video analysis pipeline covering frame preprocessing, YOLO-based object detection and segmentation, and multi-object tracking with kinematic feature extraction, including velocity, acceleration, and jerk.

**Technologies:** Python, OpenCV, PyTorch, YOLO, Computer Vision

## Experience

### Graduate Researcher (Master's Thesis)

**K. N. Toosi University of Technology** · 2024–Present

- Engineered an end-to-end surgical video curation pipeline integrating automated downloading, GPU-accelerated Whisper transcription, and medical accuracy refinement using specialized language models.
- Implemented gatekeeper networks to filter non-clinical content, multimodal analysis for surgical step and complication annotation, and fault-tolerant clip segmentation with auto-generated multiple-choice benchmarks.
- Adapted LVLMs using LoRA and 4-bit QLoRA in a two-stage SFT and GRPO pipeline with multiple-choice reward logic and custom mixed-modality patches.
- Built a dual-granularity benchmark for clip-level atomic tasks and full-video narration, using hybrid deterministic and LLM-as-a-Judge scoring.
- Implemented adaptive frame sampling and memory scheduling to manage resource constraints during long-video inference.

### Computer Vision Researcher

**ARAS (Advanced Robotic and AI Solutions)** · December 2023–Present

- Designed and developed a computer vision system to analyze surgical videos and provide objective, data-driven feedback on surgeon performance.
- Engineered a data curation pipeline producing a specialized dataset of more than 6,000 annotated frames from cataract surgeries.
- Implemented segmentation and multi-object tracking algorithms in PyTorch to extract surgical instrument motion trajectories.

### Generative AI Bootcamp Mentor

**Daneshkar** · December 2025–June 2026

- Mentored students in modern Generative AI workflows, prompt engineering, and LLM interaction strategies.
- Taught vector databases (FAISS and Chroma), RAG and Agentic RAG pipelines, external API tool calling, and coordinated multi-agent AI systems.
- Provided technical feedback, debugging support, and architectural guidance across hands-on capstone projects.

## Education

**K. N. Toosi University of Technology**  
Master of Science in Electrical Engineering · Expected September 2026

**Shiraz University of Technology**  
Bachelor of Science in Electrical Engineering · February 2024

## Technical Skills

- **Languages and Frameworks:** Python, PyTorch, OpenCV, Hugging Face, FastAPI, NumPy, SQLite, Docker, Shell, Git, Jupyter Notebook
- **Generative AI and LLMs:** LLMs, Large Vision-Language Models (LVLMs), Whisper, SFT, GRPO, LoRA/QLoRA, Prompt Engineering, Tool Calling
- **Inference and Deployment Optimization:** vLLM, Speculative Decoding, Continuous Batching, PagedAttention, KV Cache Management, Model Quantization
- **Agentic AI and Retrieval:** Autonomous AI Agents, MCP, RAG, Agentic RAG, Multi-Agent Systems, LangChain, LangGraph, Vector Databases (FAISS, Chroma)
- **Computer Vision and Document AI:** Object Detection (YOLO), Semantic and Instance Segmentation, Object Tracking, OCR and Layout Analysis, Pre/Post-Processing

## Contact

- [Resume](https://shahedmomenzadeh.github.io)
- [LinkedIn](https://www.linkedin.com/in/shahed-momenzadeh/)
- [m.shahed2001@gmail.com](mailto:m.shahed2001@gmail.com)
