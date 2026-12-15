---
title: SourcIA
tagline: From thousands of agricultural R&D documents to about 50 relevant, recent, justified sources — then a training course linked to the diploma framework.
context: Hackathon · SAED – Tech'Élevage AI Challenge 2026, challenge 1
date: 2026-11-09
team: Team challenge; this tool is my contribution
repo: https://github.com/corinne3/sourcia
linkedin: https://lnkd.in/p/exKXvAmN
arch: [rag, grounded, eval, human, local]
patterns: [Hybrid RAG, Grounded generation, Document AI, Human in the loop, Local-first (CPU), MCP server]
stack: [Python, Ollama, Qwen 2.5, Gemini Flash-Lite, LiteLLM, multilingual-e5, BM25, reranker, MCP, Moodle GIFT, NotebookLM]
glance:
  - k: Problem
    v: Trainers must find, among thousands of R&D documents, the ~50 that fit a course request — and prove why each one fits.
  - k: Architecture
    v: 9 modules — request (7 criteria) → collection → extraction → qualification (one evidence-backed fact sheet per document) → hybrid search → selection funnel → outputs (web page, exports, API, MCP) → course generation → diploma framework.
  - k: Key decisions
    v: No value without evidence found in the document. "Not found" rather than invented. Private documents never sent to an online model (lock in code, tested).
  - k: Results
    v: Search recall on test requests — titles 0.88, hybrid 1.00 (4 requests only). Real documents — 6/6 PDFs downloaded, 0.08 s per fact sheet.
  - k: Weak spot
    v: Small evaluation. The word-level check rejected many correct paraphrases from Gemini, which needed a meaning check.
  - k: In hindsight
    v: "Use a meaning-level check from the start: the word-level check rejected correct paraphrases."
  - k: Next
    v: Calibrate the selection score weights; evaluate against references provided by the trainers.
---

## Context

SAED – Tech'Élevage AI Challenge 2026, challenge 1 (agricultural vocational training).
Built on the same technical base as [TransfIA](../transfia/): local or cloud models by configuration, hybrid search, traces, evaluation.

## Problem

From **thousands of documents** to **about 50 relevant, recent and justified sources**, ready to load into NotebookLM or any other tool — or to build the course directly, linked to the diploma's skills framework.

## Architecture

```mermaid
flowchart LR
    M0["M0 Request<br/>7 business criteria"] --> M1["M1 Collect<br/>sites, catalogues, private folders<br/>robots.txt, 1 req/s"]
    M1 --> M2["M2 Extract"]
    M2 --> M3["M3 Qualify<br/>one fact sheet per document<br/>every value with its evidence"]
    M3 --> M4["M4 Search<br/>words + meaning + synonyms<br/>+ reranker"]
    M4 --> M5["M5 Select<br/>funnel → ~50 justified,<br/>diverse documents"]
    M5 --> M6["M6 Outputs<br/>trainer web page, exports,<br/>API, MCP server"]
    M5 --> M7["M7 Course<br/>plan, sourced key points,<br/>quizzes (Moodle), glossary"]
    M8["M8 Diploma framework<br/>skills, versions,<br/>teacher validation"] --> M7
```

- **Exchange format between modules** (the team contract): `documents.jsonl` and `fiches.jsonl`.
- **Four configurations**: fast (no model), local (Qwen 2.5 3B), cloud (Gemini Flash-Lite, public documents only), test.

## Tech stack

| Layer | Tools |
| --- | --- |
| Models | Ollama (Qwen 2.5 1.5B / 3B), Gemini Flash-Lite via LiteLLM |
| Embeddings | multilingual-e5-small, or hashing (no model) |
| Search | keywords + embeddings + business synonyms + reranker |
| Outputs | web page, md / csv / txt / json / zip, API, MCP server, Moodle GIFT |

## Results

- Search: recall on titles 0.88, hybrid **1.00** (4 test requests — small).
- Real documents: 6/6 PDFs downloaded, 70 passages, 0.08 s per fact sheet; organisation found 4 times out of 6.
- Course generation (Gemini): 18 s, 8 calls, no model failure.
- Every problem and fix is logged in a test journal (e.g. a department name matched inside another one, publication year taken for results year).

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Reject any value whose evidence is not in the document | Trust the extraction | "Not found" is better than an invented value. |
| Justification built from the fact sheet and the passage | LLM-written justification | It cannot invent. |
| Hard lock: private documents never go to an online model | Configuration only | Tested in code. |
| Export to NotebookLM **and** an in-house course builder | One path only | The team's proposal, plus a controlled path where every point is checked against its source. |
| Meaning check (before/after, higher/lower) in addition to word overlap | Word-level check only | Gemini paraphrases; correct sentences were wrongly removed. |

## Limits

- Evaluation sets are small.
- Selection score weights still to calibrate.
- Collected documents keep their own licences (e.g. CC BY-NC-SA).

## Key points

- Evidence-first extraction: every value has a quote; otherwise "not found".
- Funnel from thousands to ~50 justified sources.
- Privacy lock in code; local by default, cloud by configuration for public documents.
- Same base as TransfIA, new business domain.
