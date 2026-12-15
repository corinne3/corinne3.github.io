---
title: TransfIA
tagline: From livestock research to sourced teaching content. An open-source, measured, CPU-only AI system where the guardrails are the product.
context: Personal project
date: 2026-10-31
team: Solo
repo: https://github.com/corinne3/transfia
linkedin: https://lnkd.in/p/e_sbkWZJ
arch: [agents, rag, kg, graphrag, grounded, eval, local]
patterns: [Hybrid RAG, Knowledge graph, GraphRAG, Grounded generation, Agent + tools, Multi-agent workflow, Fine-tuning, Evaluation harness, Local-first (CPU)]
stack: [Python, Ollama, Qwen 2.5, Gemini Flash-Lite, LiteLLM, BM25, embeddings, cross-encoder, GraphRAG, MCP, QLoRA, GGUF, OpenTelemetry, React, pytest]
glance:
  - k: Problem
    v: Turn open-access scientific articles into cited answers and teaching material (quizzes, fact sheets, glossaries) for agricultural education, without hallucinations.
  - k: Architecture
    v: Hexagonal (ports & adapters). Collect → ingest → hybrid search + reranking → RAG with sentence-level verification; GraphRAG; agent with MCP tools; writer → reviewer → simplifier workflow; QLoRA quiz model. Same code local or on Google Cloud.
  - k: Key decisions
    v: Guardrails in code (subject anchoring, per-sentence verification, blocking, citations built by code). One benchmark command for every model.
  - k: Results
    v: 0 hallucinations on out-of-corpus questions for all 3 models. Faithfulness 1.00 (Qwen 1.5B local) vs 0.96 (Gemini Flash-Lite). The 3B model completed 3/3 agent tasks, the 1.5B 0/3.
  - k: Weak spot
    v: Small samples (10–17 questions) — trends, not statistical proof.
  - k: In hindsight
    v: "Use a meaning-level verifier from the start, and build larger evaluation sets."
  - k: Next
    v: Larger evaluation set; re-tune the word-level verifier for paraphrasing models.
---

## Context

Personal open-source project, built to implement end to end the key concepts of today's AI — and **measure every choice**.
Designed and measured by me, coded with AI assistance.

## Problem

Agricultural teachers need up-to-date, sourced content from research.
The source: articles from the INRAE journal *Productions Animales* (CC BY 4.0).
The output: cited answers and teaching material, safe to use with learners.
Constraint: run on a laptop with no GPU and 8 GB of RAM, fully offline — and the same code on the cloud.

## Architecture

```mermaid
flowchart LR
    C["Collect<br/>licences checked"] --> I["Ingest<br/>parse, clean, chunk"]
    I --> S["Hybrid search<br/>BM25 + embeddings (RRF)<br/>+ cross-encoder rerank"]
    I --> KG["Knowledge graph<br/>entities, communities"]
    Q["Question"] --> G1["Input guard<br/>injection, PII, out-of-scope"]
    G1 --> S
    S --> A["RAG answer"]
    KG --> A
    A --> V["Sentence-level verification<br/>block unsupported answers<br/>citations built by code"]
    S --> GEN["Generator<br/>quizzes, fact sheets, glossaries<br/>structured output + repair loop"]
    GEN --> WF["Editorial workflow<br/>writer → reviewer → simplifier"]
    AG["Agent<br/>ReAct, plan-and-execute,<br/>MCP server, memory, fallback"] --> S
    subgraph Ports["Model port (LiteLLM)"]
      L["Ollama local"]
      CL["Gemini (config/gcp.yaml)"]
    end
```

- **Hexagonal architecture**: switch from local Qwen to Gemini with one config file.
- **Traces**: OpenTelemetry step tree.
- **Fine-tuned quiz model**: QLoRA (1.18 % of parameters), distillation, GGUF export.

## Tech stack

| Feature | Concepts |
| --- | --- |
| Search | BM25, embeddings, hybrid (RRF), cross-encoder reranking |
| Sourced Q&A | RAG, query cleaning, subject anchoring, verification, blocking |
| Knowledge graph | entities, communities, GraphRAG (local and global) |
| Generator | structured outputs, consistency checks, repair loop |
| Assistant | tool calling, ReAct, plan-and-execute, MCP server, memory, fallback |
| Editorial workshop | multi-agent state machine, rule-based reviewer |
| Specialised model | QLoRA, distillation, GGUF, prompt contract |
| Evaluation | metrics, refusal confusion matrix, LLM judges, human agreement, benchmark |
| Frugality | sizing, routing, cache, energy per request |

~150 tests, no network or model needed.

## Results

| Metric | Qwen 2.5 1.5B (local) | Qwen 2.5 3B (local) | Gemini 3.1 Flash-Lite (cloud) |
| --- | --- | --- | --- |
| Answer faithfulness | **1.00** | 0.94 | 0.96 |
| Hallucinations on out-of-corpus questions | **0** | **0** | **0** |
| Wrongful refusals | 0 | 0 | 0 |
| Agent tasks completed without fallback | 0 / 3 | **3 / 3** | — |
| Correct quiz questions kept | 3 / 9 | **7 / 9** | — |
| Median answer latency | 23.8 s | — | **8.6 s** |

Qwen3 4B did not fit: on 8 GB of RAM a single call took more than 15 minutes.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Guardrails in code (anchoring, verification, blocking) | Instructions in the prompt | "An instruction is not a control": the small agent answered from memory despite the prompt. |
| Content checks after schema validation | Trust valid JSON | "Valid is not correct": a schema-perfect quiz marked the wrong answer. |
| Ports & adapters | Code tied to one provider | Local and cloud with the same code; re-benchmark on each change. |
| Small local model by default | Bigger model | Bigger bought capability (tools, quizzes), not truthfulness. |
| Check model licences | Pick the best score | Qwen 2.5 3B is non-commercial; 1.5B and Qwen3 4B are Apache 2.0. |

## Limits

- Small evaluation samples (10–17 questions including out-of-corpus ones).
- The word-level verifier flags correct sentences when Gemini paraphrases.
- Documentation and UI mostly in French.

## Key points

- Five lessons: bigger ≠ more faithful; valid ≠ correct; instruction ≠ control; re-evaluate on every model change; hardware and licences decide.
- Full modern stack on a CPU laptop, cloud by configuration.
- Every choice benchmarked with the same command.
