---
title: AgriVision
tagline: A pipeline that turns agricultural research articles into enriched training scenarios and presentation slides.
context: Hackathon · Agreen "Défi Tech élevage" 2025
date: 2025-11-19
team: Team project
role: Slide generation (Marp) from the enriched content.
repo: https://github.com/corinne3/Agrivision
size: small
arch: [data]
patterns: [Structured generation, Workflow automation, API]
stack: [Python, FastAPI, OpenAI API, Make, Airtable, Marp, Docker, Render]
glance:
  - k: Problem
    v: Training content in agriculture lags behind research. Teachers need new findings mapped to their course sequences.
  - k: Architecture
    v: Automated watch (Make) → AI summaries → Airtable → FastAPI service → scenario enrichment + Marp slide generation.
  - k: Key decisions
    v: Asynchronous tasks with status and logs; one endpoint for the full pipeline; Docker deployment.
  - k: Weak spot
    v: No grounding checks on the generated content.
  - k: In hindsight
    v: "Check generated content against its source from day one, as my later projects do."
---

## Context

Hackathon Agreen "Défi Tech élevage" 2025. Team project. My part: the slide generation from enriched content (Marp).

## Architecture

```mermaid
flowchart TD
    A["Automated technical watch"] --> B["Make platform"]
    B --> C["AI summary of articles"]
    C --> D[("Airtable<br/>article base")]
    D --> E["FastAPI service"]
    E --> F["Scenario enrichment"]
    E --> G["Marp slide generation"]
    F --> H["Enriched training scenarios"]
    G --> I["Presentation slides"]
```

## Tech stack

FastAPI with background tasks, OpenAI API, Make, Airtable, Marp, Docker, Render.

## Limits

- Generated content is not checked against its source. My later projects ([TransfIA](../transfia/), [SourcIA](../sourcia/)) address exactly this, with evidence checks in code.

## Key points

- First end-to-end "research → teaching content" pipeline; the starting point of TransfIA and SourcIA.
