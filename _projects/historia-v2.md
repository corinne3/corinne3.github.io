---
title: Historia v2
tagline: The Historia agents rebuilt with LangGraph, LangChain and Langfuse, on open-weight models and a laptop CPU, to see what we lose.
context: 'Personal follow-up of the Historia hackathon project'
date: 2026-12-15
team: Solo
repo: https://github.com/corinne3/historia-v2
linkedin: https://lnkd.in/p/evARPRUF
arch: [agents, grounded, eval, human, local]
patterns: [Multi-agent workflow, LLM-as-judge, Human in the loop, Local-first (CPU), Cost tracking]
stack: [Python 3.12, LangGraph, LangChain, Langfuse, Ollama, Qwen3 4B, Llama 3.2 3B, Pydantic, SQLite, Docker, uv, pytest]
glance:
  - k: Problem
    v: Historia v1 was a plain Python loop over paid APIs, measured on one chapter. Can standard frameworks and free local models do the same job on an 8 GB laptop?
  - k: Architecture
    v: A LangGraph graph (planner → writer → adapter → reviewer → human), a review loop of 2 corrections max, a human pause that survives a restart, fallbacks per provider, every call traced in Langfuse.
  - k: Key decisions
    v: Same graph for local and API models (one config file). Code checks cap the reviewer's scores. Langfuse Cloud instead of self-hosted on 8 GB.
  - k: Results
    v: "6 local chapters: 0 crash, about 40 min and €0 per chapter. On the first 5, the 3B reviewer passed 80 %; none reached the target length."
  - k: Weak spot
    v: 6 chapters of one hero. The API profile and the same-judge comparison were not run.
  - k: In hindsight
    v: "Run the API profile and the same-judge comparison before drawing conclusions."
  - k: Next
    v: Run the API profile on the same 24 requests, re-score all chapters with one judge.
---

## Context

[Historia](../historia/) was built in one day at a hackathon, as a plain Python loop over Claude, GPT and image APIs.
v2 asks what standard tools bring, and what free local models cost in quality.
Same prompts, same data contract, same review rubric. Text only.

## Architecture

```mermaid
flowchart LR
    load --> planner --> writer --> adapter --> reviewer
    reviewer -. "fails: back to the agent at fault" .-> planner
    reviewer -.-> writer & adapter
    reviewer -- "passes, or out of rounds" --> human(["human review<br/>(LangGraph interrupt)"])
    human -- revise --> writer
    human -- "approve / reject" --> save
```

- **LangGraph** holds the state, the review loop and the human pause. The state is saved in SQLite after each step.
- **LangChain** gives one interface for Ollama, Anthropic and OpenAI: structured output, one retry on malformed JSON, then the next model in the list.
- **Code checks** run before the reviewer: length, repeated sentences, grouped illustrations, unknown names. Each fault caps the matching score.
- **Langfuse** traces every call (tokens, latency, cost) and stores the evaluation scores.

<figure>
  <video controls muted playsinline preload="none" width="540" poster="{{ '/assets/img/historia-v2/poster.png' | relative_url }}" src="{{ '/assets/video/historia-v2.mp4' | relative_url }}"></video>
  <figcaption>The project in 50 seconds (no sound, captions in the video).</figcaption>
</figure>

## Tech stack

| Layer | Tools |
| --- | --- |
| Orchestration | LangGraph (StateGraph, interrupt, SQLite checkpointer) |
| Model interface | LangChain: `with_structured_output`, `with_retry`, `with_fallbacks` |
| Local models | Ollama: Qwen3 4B (planner, writer, adapter), Llama 3.2 3B (reviewer) |
| API profile | Claude Sonnet 5.5 and Haiku 5.5, GPT-5.5 (written, not run) |
| Tracing and scores | Langfuse Cloud |
| Packaging | uv, Docker image and Compose file (app + Ollama) for a server |
| Tests | pytest, 16 tests on fake models |

## Results

Intel Core i5-1155G7, 8 GB of RAM, no GPU. The first 5 chapters of the evaluation set (CP level); a 6th, run after the length check was added, passed at 4.12/5 in 28 minutes.

| Crashed | Passed by the local reviewer | At the target length | Rounds | Minutes per chapter | Cost |
| --- | --- | --- | --- | --- | --- |
| 0 % | 80 % | 0 % | 1.4 | 44 | €0 |

For reference, v1 on APIs: 12 minutes and €1.45 per chapter, images included, on one chapter.
About 40 minutes is fine for a letter sent once a week and written overnight; it would not be for a chat.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| LangGraph | The v1 loop; CrewAI | A fixed, auditable order of steps for content sent to children (CrewAI is built for agents that talk freely). A human pause that survives a restart; a crashed step restarts alone. |
| No LlamaIndex | LlamaIndex for context | It is built for retrieval over documents; the whole story fits in the prompt. |
| LangChain for model calls | One SDK per provider | Local and API profiles differ by one config file. |
| Code checks cap the reviewer | Trust the LLM judge | The 3B reviewer gave 5/5 everywhere to a chapter with four visible faults. |
| Langfuse Cloud (free tier) | Self-hosted Langfuse | Self-hosting needs about 16 GB; the laptop has 8, mostly used. |
| Review-only model unloaded after each call | Keep both models loaded | Two models in 8 GB swapped to disk: 2.7 → 0.2 tokens per second. |

## Limits

- 6 chapters of one hero and one grade: no statistics.
- The API profile and the same-judge re-scoring are written but were not run.
- No illustrations in v2.
- Local generation: about 2 to 3 tokens per second on this CPU.

## Key points

- LangGraph for state, loops and human-in-the-loop; LangChain for one model interface with fallbacks; Langfuse for traces and scores.
- Test the judge before you trust it: a small model should not judge what code can measure.
- On a small laptop, memory decides the speed, not the processor.
- Results stated with their limits: 6 chapters, local profile only.
