---
title: Railway Document Coherence
tagline: Automatic coherence checks across safety-critical railway signalling documents. Deterministic first, vision AI as a last resort, 100 % on-premise.
context: 'Professional project · private, for the French national railway operator'
date: 2026-09-16
team: AI technical lead and architect (me), 3 AI developers, business experts
arch: [rag, kg, graphrag, grounded, deterministic, eval, human, local]
patterns: [Layered deterministic pipeline, Document AI, Knowledge graph, GraphRAG, Grounded generation, Human in the loop, Sovereign / on-premise]
stack: [Python, PyMuPDF, OpenCV, OCR, open-weight vision LLMs, vLLM, LiteLLM, Outlines, FastAPI, React + Vite, PostgreSQL, Neo4j, Prometheus, Grafana, Docker]
glance:
  - k: Problem
    v: Thousands of technical drawings and tables (PDF, Excel, CAD exports) describe railway signalling installations. Checking that they agree with each other is manual, slow and safety-relevant.
  - k: Architecture
    v: A router classifies each document into one of 17 types. Six layers per type, from deterministic extraction to vision AI as a last resort, then a business-rule "harness" that validates, scores and escalates to a human.
  - k: Key decisions
    v: Sovereignty ladder (no AI → European open model → other open model on-premise → cloud API forbidden). Only 1 layer in 6 uses AI. Answers quote the source, never generated text. Size hardware by measurement, not estimation.
  - k: Results
    v: ~99 % of labels on the reference tabular set; 100 % on structured CAD exchange files. Rules added without recoding. Vision layer still to be benchmarked.
  - k: Weak spot
    v: Vision on raw CAD drawings is the weakest path (to be measured). Several document types not yet met in the data.
  - k: In hindsight
    v: "Benchmark the weakest path, raw CAD drawings, earlier."
---

> Professional project. The page is anonymised: no client system names, no people, no internal figures. No code or data is public.

## Context

A pre-industrialisation project for the French national railway operator, after a one-site proof of concept. I worked on it until September 2026.
I was the AI technical lead and architect, and the author of the architecture dossier (arc42-based, a living document revised at every milestone).

## Problem

Signalling installations are described by many "folios": tables, text documents and schematics, in many layouts and file formats.
They must be consistent with each other, version after version. Today, the check is manual.

The constraints are strong:

- **Safety-critical domain** (railway signalling standards): no invented answer is acceptable.
- **100 % on-premise, open source**, possibly air-gapped. No cloud API.
- **New document layouts and new business rules must not need new code.**

## Architecture

```mermaid
flowchart TD
    IN["Document received<br/>PDF or Excel"] --> L0["Layer 0 · Router<br/>twin detection (PDF wins),<br/>classification into 17 types"]
    L0 --> L1["Layer 1 · Native text extraction"]
    L1 --> L2["Layer 2 · Structured parsing<br/>anchors identify the template"]
    L2 --> L3["Layer 3 · Deterministic patterns<br/>colour, structure, PDF layers"]
    L3 --> L4["Layer 4 · Vision AI, last resort<br/>tiles with overlap, majority vote"]
    L4 --> L5{"Layer 5 · Harness<br/>business-rule validation<br/>+ reliability score"}
    L5 -- "fails" --> H["Human escalation<br/>reasoned queue"]
    L5 -- "passes" --> DB[("PostgreSQL<br/>value + source + bbox + confidence")]
    H --> LEARN["Learning loop<br/>validations update thresholds and examples"]
    LEARN -.-> L5
    DB --> RULES["Rule engine<br/>rules managed in a no-code portal"]
    DB --> KG[("Neo4j<br/>graph + vectors")]
    KG --> CHAT["Chatbot<br/>question router → graph or RAG<br/>raw quotes only"]
```

- **Layers 0 to 3 are 100 % deterministic.** Only layer 4 calls AI.
- **Context anchoring**: anchor positions identify the template (about two dozen layouts), then a relative offset reads the values. Robust to layout changes, unlike fixed coordinates.
- **Schematics converted to Mermaid at ingestion**, once. The chatbot answers from text, with no vision model kept in memory.
- **Question router**: relational questions go to the graph, free questions go to RAG, coherence questions go straight to the rule engine.
- **Traceability**: every value keeps file, page, bounding box and confidence; an audit log records who did what.
- **Model abstraction layer** (vLLM + LiteLLM): changing the model is a configuration change, not a rewrite.

## Tech stack

| Layer | Tools |
| --- | --- |
| Extraction | PyMuPDF, dedicated parsers for CAD exchange files, colour detection (HSV), PDF optional-content layers, OCR |
| Vision (last resort) | Open-weight vision LLMs on tiles, European models preferred |
| Structured output | Outlines (BAML as fallback) |
| Retrieval | GraphRAG with a query router, Neo4j (graph + vector index) |
| Backend / UI | FastAPI, React + Vite (static build) |
| Data | PostgreSQL + PostGIS |
| Serving | vLLM + LiteLLM, Docker (Kubernetes if the GPU is shared) |
| Observability | Prometheus, Grafana |

## Results

Measured on reference sets (summer 2026):

- **Tables (vector PDF)**: ~99 % of labels correct technically, ~99 % on business validation.
- **Structured CAD exchange files**: 100 % on the reference set.
- **Text documents**: every candidate change is either validated or sent to review; no silent exclusion.
- **Expected accuracy by document type** ranges from 95–100 % (vector tables) to 60–75 % (raw CAD drawings, to be measured).
- A new layout or a new rule = labelling in a spreadsheet or the portal, **no recoding**.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Deterministic layers first, vision AI last | One multimodal model reads everything | Accuracy, auditability, and far less GPU. |
| Sovereignty ladder; cloud APIs forbidden | A corporate cloud chatbot platform | Confidentiality and air-gap requirement: a hard constraint, not a preference. |
| Context anchoring | Fixed coordinates per template | Fixed coordinates fail as soon as the layout moves. |
| Always acquire both twins (PDF + Excel), PDF wins, gaps logged | Decide with a file hash | A real case showed different hashes for identical content. |
| Routed GraphRAG | RAG only / graph only | RAG is weak on relational questions; a graph alone is weak on free text. Routing avoids noise. |
| Raw quotes in answers | LLM-generated explanations | Safety documentation: no hallucination risk accepted. |
| React + Vite static build | Next.js | No server process needed, simpler on an air-gapped shared server. |
| Measure before buying hardware (Prometheus) | Size by estimation | Every purchase backed by a real measurement. |
| Measure the cost of a model change (replay the eval set, classify each gap, count dev days) | Switch on an impression of quality | A generalist multimodal model is not guaranteed to beat a specialised one on technical drawings. |

## Limits

- Raw CAD drawings (vision path) are the weakest point; their accuracy is still to be benchmarked.
- Mixed pages (a table and a schematic inside a text page) are not handled at intra-page level yet.
- Business labelling of narrative text is an open question.

## Key points

- "AI as a last resort": 5 of 6 layers deterministic, a business harness validates everything.
- Sovereign by design: open weights, on-premise, model abstraction layer.
- Every answer traceable to file, page and box; humans handle what the harness rejects.
- Decisions recorded as ADRs in a living arc42 dossier.
- The same pattern, applied to scientific data: [Mucosal Vaccine Copilot](../mucosal-vaccine-copilot/) — a rule engine decides what may be compared, every claim traced to its source.
