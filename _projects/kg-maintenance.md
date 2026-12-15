---
title: Where Enterprise Knowledge Graphs Break
tagline: Aircraft maintenance and HR on one knowledge graph stack — making the classic pitfalls visible and measurable, and showing which fixes work.
context: Personal project
date: 2026-11-07
team: Solo
repo: https://github.com/corinne3/kg-maintenance
linkedin: https://lnkd.in/p/eG7uJrct
demo: https://corinne3.github.io/kg-maintenance/
arch: [agents, rag, kg, graphrag, grounded, eval, local]
patterns: [Knowledge graph, GraphRAG, Agent + tools, Access control, Local-first (CPU)]
stack: [Python, pandas, NetworkX, rdflib, SPARQL, Cypher, Neo4j / FalkorDB export, Ollama, Llama 3.2 3B, Streamlit]
glance:
  - k: Problem
    v: Knowledge graphs built from enterprise data break in predictable ways (synonyms, hubs, garbage nodes, privacy, time). Show them on real data, with numbers.
  - k: Architecture
    v: Source data → domain mapping → facts (triple + provenance + validity + sensitivity) → NetworkX graph, Cypher export, RDF/SPARQL. Assistant compares classic RAG, naive GraphRAG and schema-guided GraphRAG. Agent with access-controlled tools.
  - k: Key decisions
    v: Every fact keeps its source text. Schema-guided queries instead of blind multi-hop traversal. Validity dates and sensitivity on edges. k-anonymity in the query layer.
  - k: Results
    v: Naive 3-hop GraphRAG returns 61 % of the graph. Hybrid extraction 15/19 vs dictionary 10, LLM 12. Hybrid agent routing 15/16 correct in 0.9 s.
  - k: Weak spot
    v: No global synthesis (community summaries) and no incremental updates at scale. Reference annotations made by an LLM, not an expert.
  - k: In hindsight
    v: "Have an expert annotate the reference set, and freeze the routing rules before looking at test questions."
  - k: Next
    v: Community summaries; incremental updates.
---

## Context

Personal project. Two domains, one generic core:

- **Maintenance**: real FAA *Service Difficulty Reports* (2025), ATA chapter 29 (hydraulic power), 514 reports.
- **HR**: the real ESCO skills taxonomy (European Commission) and a **synthetic** aerospace company of 161 employees.

The goal is not a demo that works. It is to make visible and measurable the problems teams meet when they build knowledge graphs from enterprise data.

## Architecture

```mermaid
flowchart LR
    SRC["FAA reports · ESCO ·<br/>synthetic HR"] --> MAP["Domain mapping<br/>dictionary + local LLM (hybrid)"]
    MAP --> F["FACTS<br/>triple + provenance<br/>+ validity + sensitivity"]
    F --> NX["NetworkX graph → analysis"]
    F --> CY["CSV + Cypher → Neo4j / FalkorDB"]
    F --> RDF["Turtle → SPARQL (rdflib)"]
    NX --> AS["Assistant<br/>classic RAG vs naive GraphRAG<br/>vs schema-guided GraphRAG"]
    NX --> AG["Agent<br/>plan → check args vs ontology<br/>→ check role rights → run tools<br/>→ escalate · trace"]
```

- `kgcore/` is generic; each domain adds its ontology, dictionaries and mapping. Adding HR reused the core plus one module.
- **Explorer** published on GitHub Pages; sensitive edges (salary band, long absence) are excluded.

## Results

| Pitfall | Measured |
| --- | --- |
| Entity resolution | `PartName` says "PUMP" in 117 reports; from that field 0 engine-driven pumps, from free text 147. The same pump written 15 ways. |
| LLM extraction | 19 reference cases: dictionary 10, local LLM 12, **hybrid 15**. The LLM puts a part type outside the schema in 12 % of answers. |
| Hubs | Naive 3-hop GraphRAG returns **61 %** of the graph. |
| Ontology gaps | Without the "A320 family" hierarchy: 24 reports; with it: 51. |
| Property graph vs RDF | Same answers; RDF needs ~10× more triples for provenance. |
| Garbage nodes (HR) | Two sites connected only by "Excel" and "communication"; remove them: 12 islands. |
| Transitivity bias | 72 % of naive mobility suggestions share no skill with the target job; schema-guided: 0 %. |
| Inference attack | 13 of 30 teams have < 5 people: a team average reveals 27 individuals → k-anonymity rule. |
| Time | Without validity dates, 4 employees get two managers; 12 expired certifications still counted. |

Agent routing on 16 questions:

| Routing | Correct | Time per question (CPU) |
| --- | ---: | ---: |
| Rules only | 13 | 0.0 s |
| LLM only (Llama 3.2 3B) | 14 | 10.5 s |
| **Hybrid** (rules first) | **15** | 0.9 s |

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Schema-guided retrieval | Blind N-hop traversal | Hubs pull most of the graph into the context. |
| Hybrid extraction (dictionary + LLM) | LLM only | Better score, and the LLM alone drifts outside the schema. |
| Provenance on every fact | Bare triples | The remedy to extraction errors: every fact can be checked. |
| Property graph as working model, RDF as export | RDF only | Same answers, ~10× fewer triples. |
| Access control + k-anonymity in the query layer | Hide sensitive edges only | Aggregates can still reveal individuals. |
| Hybrid routing for the agent | LLM routing only | Better accuracy and ~10× faster. |

## Limits

- No global synthesis (community summaries) and no incremental updates at scale.
- Reference annotations made by a large LLM, not by a maintenance expert.
- The routing rules were written while looking at the first 13 questions.

## Key points

- A catalogue of knowledge-graph pitfalls, each with a number and a fix.
- Provenance, validity and sensitivity as first-class edge attributes.
- Schema-guided GraphRAG > naive GraphRAG; hybrid > pure LLM.
- Privacy by query design (role checks, k-anonymity).
