---
title: ATLAbot
tagline: Natural-language access to marine genomic data through MCP tools — and what two failures taught me about agent harnesses.
context: Hackathon · Ocean Hackathon 2026 (Brest), Roscoff Biological Station challenge
date: 2026-10-18
team: Team of 8; this repository is my local version
role: Diagnosed and fixed the team agent's context overflow with a new MCP tool; built a fully local CPU version comparing a direct REST client with MCP.
repo: https://github.com/corinne3/atlabot-local
linkedin: https://lnkd.in/p/ekK4CU8m
arch: [agents, grounded, local]
patterns: [Agent + tools, MCP server, Grounded generation, Small local LLM]
stack: [Python, MCP, api-mcp-server (Go), FastAPI, Albert API, Vue, Streamlit, Ollama, Qwen 2.5 3B, ATLASea API, WoRMS API]
glance:
  - k: Problem
    v: Researchers want to query marine genomic data (ATLASea) and taxonomy (WoRMS) in plain language.
  - k: Architecture
    v: Team — FastAPI + Albert (French sovereign LLM API) + an MCP server exposing the ATLASea API + Vue. Mine — Streamlit + Qwen2.5 3B on CPU, with a direct REST client and an MCP path side by side.
  - k: Key decisions
    v: Narrow, filtered MCP tools instead of "return everything". An empty response stops the pipeline before the LLM. JSON flattened before inference.
  - k: Results
    v: Context overflow fixed — 144,524 tokens (limit 128,000) down to 6 records with get_assembly_by_phylum. No more invented taxonomy on empty responses.
  - k: Weak spot
    v: Hackathon prototype, no tests or evaluation set; only two tools in the local version.
  - k: In hindsight
    v: "Write a small evaluation set and a few tests during the hackathon, not after."
---

## Context

Ocean Hackathon 2026, Brest session, 16–18 October 2026.
Challenge from the Roscoff Biological Station (Sorbonne University & CNRS): give researchers natural-language access to **ATLASea** (genomes of ~4,500 marine species) and to the **WoRMS** taxonomic register.

## Problem

ATLASea is a restricted API with sampling, extraction and sequencing status. WoRMS is a public REST reference.
An agent must pick the right tool, get the right amount of data, and never invent taxonomy.

## Architecture

```mermaid
flowchart TD
    subgraph Team["Team ATLAbot"]
      V["Vue front end"] --> FA["FastAPI backend"]
      FA --> AL["Albert<br/>(sovereign LLM API)"]
      AL --> MCPS["MCP server<br/>ATLASea tools"]
    end
    subgraph Local["My local version"]
      UI["Streamlit"] --> SW{"Access path"}
      SW --> PY["Direct REST client"]
      SW --> GO["MCP over stdio<br/>Go api-mcp-server"]
      PY --> G{"Empty / 204?"}
      GO --> G
      G -- yes --> STOP["Stop, no LLM call"]
      G -- no --> FL["Flatten JSON"] --> QW["Qwen2.5 3B<br/>Ollama, CPU"]
    end
    MCPS --> API[("ATLASea · WoRMS")]
    PY --> API
    GO --> API
```

## Results

**Too much data (team version).** "How many species have been sequenced in Finistère?" The agent called `get_assembly()`, which returned the whole database: 144,524 tokens for a 128,000-token window. We found a filtered endpoint in the Swagger and exposed it as a new MCP tool, `get_assembly_by_phylum`: Arthropoda returned 6 records, and the answer was correct.

**No data at all (local version).** A species name with a space was mis-encoded on the MCP path; WoRMS returned HTTP 204; the 3B model invented taxonomy (the European lobster as a reptile) and "translated" technical keys (AphiaID → "Nom Saisonnier"). Fixed in code: no LLM call on empty results, flattened `key: value` input, locked technical keys.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Narrow, filtered MCP tools | One generic "get everything" tool | The whole database overflowed the context window. |
| Stop the pipeline on empty / 204 responses | Let the model answer anyway | A small model fills the void with invented facts. |
| Flatten JSON into `key: value` lines | Raw JSON in the prompt | Less parsing load for a 3B model, fewer mistranslated keys. |
| Direct REST client next to the MCP path | MCP only | A baseline to isolate where errors come from (the encoding bug was on the MCP path). |
| Small local model on CPU | Cloud LLM only | Frugal, sovereign option for scientific tools. |

## Limits

- Hackathon prototype: no automated tests, no evaluation set.
- The team's code is not public; the local repository holds my version only.

## Key points

- "The weak point of an AI agent is rarely the model. It's the harness."
- MCP tools designed like a good API: narrow, filtered, aggregated.
- An empty response must stop the pipeline, not reach the model.
