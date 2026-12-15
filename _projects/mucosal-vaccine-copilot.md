---
title: Mucosal Vaccine Copilot
tagline: Evidence-traced design support for intranasal vaccine trials. A rule engine refuses to compare what cannot be compared.
context: 'Personal project · learning project on a Da Vinci HackLab 2026 track'
date: 2026-10-04
team: Solo
repo: https://github.com/corinne3/mucosal-vaccine-copilot
linkedin: https://lnkd.in/p/eTnfQMSz
arch: [agents, rag, kg, grounded, deterministic, eval, local]
patterns: [Rule engine, Grounded generation, Hybrid RAG, Knowledge graph, Agent + tools, Evaluation harness, MCP server, Local-first (CPU)]
stack: [Python, Pydantic, BM25, embeddings, RRF, Ollama, Qwen 2.5, Qwen2.5-VL, nomic-embed-text, MCP, Streamlit, Docker, GitHub Actions]
glance:
  - k: Problem
    v: Two antibody numbers are comparable only if produced the same way. Charts that mix them lie — confidently and invisibly.
  - k: Architecture
    v: Every measurement carries its full context; a rule engine decides what may be compared; the dashboard cannot draw non-comparable series on one axis. Text side — hybrid retrieval, structured extraction, verbatim-quote verification, agent with one self-critique round.
  - k: Key decisions
    v: Every recommendation points to a verbatim quote; unfound quotes are dropped; the rest is labelled ASSUMPTION. Every AI step has a deterministic fallback.
  - k: Results
    v: 199 tests; 8 gating eval metrics that fail CI; BM25-only fallback recall@5 0.86 on the gold set. Real case — 6 consortia, 38 measurement contexts checked pairwise.
  - k: Weak spot
    v: 7 citable studies, 17 gold queries. Author is not an immunologist — domain questions surfaced, not answered.
  - k: In hindsight
    v: "Involve an immunologist early, and grow the gold set beyond 17 queries."
  - k: Next
    v: 90-day validation roadmap with domain experts (in the repo).
---

## Context

Personal learning project on a Da Vinci HackLab 2026 track. Built on public literature and synthetic data only.
It produces candidate measurement options for review by experts. It is not clinical advice.

**Same architecture pattern as my [railway document coherence](../railway-doc-coherence/) work**, moved to a scientific domain. There, the question was whether two railway documents contradict each other; here, whether two antibody measurements can be compared at all. Same answer: make the context explicit, make the rules readable, refuse to merge what cannot be merged, never assert what you cannot trace.

## Problem

A nasal IgA value from a lavage and one from an absorptive strip are not on the same scale. Serum IgG and nasal IgA are not on the same scale at all.
Put them on one axis and the chart lies. Trial designers need sampling strategies grounded in evidence, with the gaps made visible.

## Architecture

```mermaid
flowchart LR
    SC["Trial scenario"] --> PA["Parse<br/>schema-constrained LLM<br/>or keyword parser"]
    PA --> PR["Propose options"]
    PR --> RT["Retrieve evidence<br/>BM25 + embeddings, RRF"]
    RT --> CR["Self-critique<br/>(revise once)"]
    CR --> REP["Report<br/>evidence-backed or ASSUMPTION"]
    PAP["Papers"] --> EX["Structured extraction<br/>+ verbatim-quote verification"]
    EX --> KB[("Evidence base<br/>+ knowledge graph")]
    KB --> RT
    M["Measurements<br/>+ full context"] --> RE{"Comparability<br/>rule engine"}
    RE --> DASH["Dashboard<br/>never one axis for<br/>non-comparable series"]
    MCP["MCP server"] -.same engines.-> RE
```

Extras: Bayesian D-optimal sampling days, subject-level bootstrap, figure digitisation by a vision model (flagged approximate), eval harness in CI.

## Results

- 199 tests; CI runs lint, tests, evals, demo and an evidence-integrity gate.
- 8 gating metrics with thresholds that fail the build.
- Without an LLM, BM25-only retrieval: recall@3 0.77, recall@5 0.86 on the gold set.
- Real case: 6 ongoing consortia, 38 measurement contexts, every pair run through the engine. Finding: five of the ten fields the engine needs are missing from the published table, so no pair can be fully "comparable".

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Rule engine for comparability | Let the LLM judge | Readable, testable rules; refusing is a feature. |
| Verbatim-quote verification | Trust extracted claims | Hallucination hides in single-word meaning flips. |
| Deterministic fallback for every AI step | LLM on the critical path | A 3B model on a CPU in a train is not a dependency you want. |
| Offline pack (wheelhouse, papers, models) | Online at runtime | Works with the wifi off. |
| Eval thresholds that fail CI | Report metrics only | Quality as a gate, not a dashboard. |

## Limits

- Seed evidence base: 7 citable studies, 40 verified findings.
- Retrieval gold set: 17 hand-judged queries.
- The author is a software/AI architect, not an immunologist.

## Key points

- Context-carrying data + rule engine = no misleading charts.
- Every claim traced to a verbatim quote, or labelled ASSUMPTION.
- AI is optional: deterministic fallbacks everywhere.
- Same pattern as the railway document coherence work: context + readable rules + traceability.
