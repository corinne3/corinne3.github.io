---
layout: default
title: Tooling
permalink: /tooling/
---

<p class="back"><a href="{{ '/' | relative_url }}">← All projects</a> · <a href="{{ '/architectures/' | relative_url }}">Architecture map</a></p>

# Tooling

The tools I have used, grouped by what they are for, with the projects where they appear.
My rule ([TransfIA ADR-002](https://github.com/corinne3/transfia)): **code the core mechanism by hand first, then add the library next to it to compare.** So several pages show both a hand-written version and the framework version.

*Optional adapter* = written into the code as a switchable alternative to my own implementation. The results reported on the project pages come from my own implementation.

| Class | What it is for | Tools I used | Where |
| --- | --- | --- | --- |
| LLM APIs | Frontier models through an API | Claude Sonnet 5.5 and Haiku 5.5 (Anthropic), GPT-5.5 (OpenAI), Gemini Flash / Flash-Lite and Nano Banana (Google), fal.ai | [Historia](../projects/historia/), [TransfIA](../projects/transfia/), [SourcIA](../projects/sourcia/) |
| Local inference | Run open-weight models on a laptop or on-premise | Ollama (Qwen3, Qwen 2.5, Phi-4-mini, Llama 3.2, Qwen2.5-VL), llama.cpp / GGUF, Hugging Face Transformers | [Historia v2](../projects/historia-v2/), [Crisis Copilot](../projects/crisis-copilot/), [Quartier Flex](../projects/quartier-flex/), [KG](../projects/kg-maintenance/), [Moral Compass](../projects/llm-moral-compass/), [ATLAbot](../projects/atlabot/) |
| Serving & model gateway | Serve models to many users; switch models without rewriting callers | LiteLLM (local ↔ cloud by config); vLLM + LiteLLM in an on-premise design | [TransfIA](../projects/transfia/), [SourcIA](../projects/sourcia/), [Railway](../projects/railway-doc-coherence/) |
| Agent orchestration | Loops, graphs and multi-agent workflows | Hand-written loops and state machines; **LangGraph** (StateGraph, interrupt, SQLite checkpoints, run on real models; optional adapter in TransfIA); **LangChain** (structured output, retries, fallbacks) | [Historia v2](../projects/historia-v2/), [Historia](../projects/historia/), [Mucosal](../projects/mucosal-vaccine-copilot/), [TransfIA](../projects/transfia/), [AgriVision](../projects/agrivision/) |
| Tool protocol | Expose tools and data to agents | **MCP** servers; MCP fetch server | [TransfIA](../projects/transfia/), [SourcIA](../projects/sourcia/), [Mucosal](../projects/mucosal-vaccine-copilot/), [Regulatory agent](../projects/regulatory-pdf-agent/), [ATLAbot](../projects/atlabot/) |
| Structured output | Force valid, typed LLM output | Pydantic schemas, JSON-schema-constrained decoding (also with local models through Ollama); Outlines / BAML in a design | [Historia v2](../projects/historia-v2/), [Historia](../projects/historia/), [Quartier Flex](../projects/quartier-flex/), [Mucosal](../projects/mucosal-vaccine-copilot/), [Railway](../projects/railway-doc-coherence/) |
| Retrieval & RAG | Find the right passages | BM25 (hand-written), sentence-transformers (multilingual-e5), cross-encoder reranker, RRF fusion | [TransfIA](../projects/transfia/), [SourcIA](../projects/sourcia/), [Mucosal](../projects/mucosal-vaccine-copilot/), [De-escalation](../projects/deescalation-ai/) |
| Vector & graph stores | Store embeddings and relations | **Qdrant**; Neo4j (graph + vectors) in a design; NetworkX, rdflib / SPARQL, Cypher export | [TransfIA](../projects/transfia/), [KG](../projects/kg-maintenance/), [Railway](../projects/railway-doc-coherence/) |
| Document parsing | Turn PDFs into text and structure | PyMuPDF, pypdf, pdfplumber, **Docling** (optional adapter), OCR | [TransfIA](../projects/transfia/), [Railway](../projects/railway-doc-coherence/), [Regulatory agent](../projects/regulatory-pdf-agent/) |
| Observability | Trace calls, cost, latency, energy | **Langfuse** (Cloud, traces and eval scores), **OpenTelemetry + Arize Phoenix** (optional adapter), own step-tree traces, per-call cost tracking, CodeCarbon; Prometheus + Grafana in a design | [Historia v2](../projects/historia-v2/), [TransfIA](../projects/transfia/), [Historia](../projects/historia/), [Railway](../projects/railway-doc-coherence/) |
| Evaluation | Measure quality before and after changes | Own benchmark harness and CI gates, LLM-as-judge (with code checks that cap its scores), **Ragas** (optional adapter), conformal prediction, bootstrap CIs | [Historia v2](../projects/historia-v2/), [TransfIA](../projects/transfia/), [Mucosal](../projects/mucosal-vaccine-copilot/), [Historia](../projects/historia/), [De-escalation](../projects/deescalation-ai/) |
| Guardrails | Block bad input and unsupported output | In code: injection / PII / out-of-scope filters, sentence and quote verification, number guard, closed lists, pseudonymisation | [TransfIA](../projects/transfia/), [Crisis Copilot](../projects/crisis-copilot/), [SourcIA](../projects/sourcia/), [De-escalation](../projects/deescalation-ai/) |
| Fine-tuning | Adapt a model to a task | QLoRA with TRL (Colab), GGUF export; DistilCamemBERT fine-tuning; linear probes and activation steering | [TransfIA](../projects/transfia/), [De-escalation](../projects/deescalation-ai/), [Moral Compass](../projects/llm-moral-compass/) |
| Classic ML & optimisation | Prediction, statistics, decisions | scikit-learn, XGBoost, gradient boosting, SPC (EWMA, CUSUM, Hotelling's T²), SciPy (Hungarian, HiGHS), OR-Tools | [Crisis Copilot](../projects/crisis-copilot/), [Quartier Flex](../projects/quartier-flex/), [Plant](../projects/plant-lakehouse/), [Night Agitation](../projects/night-agitation/), [Veillance](../projects/veillance/) |
| Deep learning & RL | Neural models and agents that learn | PyTorch, PointNet, Stable-Baselines3 (PPO), Gymnasium, Q-learning | [Night Agitation](../projects/night-agitation/), [De-escalation](../projects/deescalation-ai/) |
| Vision & speech | See and hear | YOLOE (Ultralytics), DINOv2, Depth Anything V2, OpenCV, MediaPipe; Whisper / faster-whisper, Vosk, openSMILE; ElevenLabs (pre-generated offline voices) | [VisionAId](../projects/visionaid/), [Night Agitation](../projects/night-agitation/), [De-escalation](../projects/deescalation-ai/), [Veillance](../projects/veillance/) |
| Data platform & MLOps | Pipelines, tracking, governance | Databricks (Delta Lake, Unity Catalog, Lakeflow, MLflow, Genie, AI functions), PostgreSQL, Airtable, Make | [Plant](../projects/plant-lakehouse/), [Predict'Mob](../projects/predict-mob/), [AgriVision](../projects/agrivision/) |
| Apps & delivery | Interfaces, APIs, packaging, CI | Streamlit, FastAPI, React + Vite (PWA), Three.js, Jinja2, Docker / Compose (Historia v2), GitHub Actions, pytest, ruff, uv | most projects |
