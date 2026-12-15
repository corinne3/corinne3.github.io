---
title: Historia
tagline: A multi-agent pipeline that writes, illustrates and reviews a weekly printed letter where a 6-year-old is the hero.
context: 'Hackathon (1 day) · Hypersphere "AI Agents for Good", G2M Solutions challenge'
date: 2026-12-12
team: 4 people
repo: https://github.com/corinne3/hackathon-TSH
arch: [agents, grounded, eval, human]
patterns: [Multi-agent workflow, LLM-as-judge, Human in the loop, Cost tracking]
stack: [Python 3.12, Claude Sonnet 5.5, Claude Haiku 5.5, GPT-5.5, Nano Banana, Seedream 4.5, Gemini Flash, fal.ai, Pydantic, spaCy, Jinja2, Streamlit, uv]
glance:
  - k: Problem
    v: Generate the next illustrated chapter of a child's serial story, at the right reading level, safe for children.
  - k: Architecture
    v: 5 agents in a plain Python loop. Writer and reviewer from different model families. Targeted retries, max 3 rounds. Human approval at the end.
  - k: Key decisions
    v: Data contract first (Pydantic). Readability measured in code, not by the LLM. Reference sheets for consistent characters. Cheap model for scenes.
  - k: Results
    v: One real chapter = €1.45, 12 min, 35 AI calls, reviewer score 4.12/5 in 1 round.
  - k: Weak spot
    v: Measured on one chapter only. No eval set yet, so the real failure rate is unknown.
  - k: In hindsight
    v: "Build an eval set and calibrate the reviewer before measuring on more chapters."
  - k: Next
    v: "Done in Historia v2: LangGraph, Langfuse tracing, fallbacks, an eval set, local models."
---

## Context

Hypersphere Hackathon "AI Agents for Good", Toulouse, December 12, 2026.
Challenge set by G2M Solutions. One day, a team of four.

## Problem

Some children aged 6 to 11 don't like reading.
The idea: every week, the child gets a printed A4 letter.
The child is the hero of the story, and the child decides what happens next.

The system must produce the next chapter, text and illustrations, from the child's choice and feedback.
The text must match the child's reading level. The characters must look the same from one image to the next.
And nothing reaches a child without a human check.

## Architecture

A plain Python loop chains five agents. No orchestration framework.

```mermaid
flowchart TD
    IN["Child's choice + feedback (QR code form)<br/>+ story bible (JSON)"] --> P
    P["Story planner<br/>Claude Sonnet 5.5"] --> W["Writer<br/>Claude Sonnet 5.5"]
    W --> L["Reading-level adapter<br/>Claude Haiku 5.5<br/><i>+ readability measured in code</i>"]
    L --> I["Illustrator<br/>Nano Banana sheets + Seedream 4.5 scenes<br/><i>+ resemblance check, Gemini Flash</i>"]
    I --> R{"Reviewer<br/>GPT-5.5<br/>6 weighted criteria"}
    R -- "below threshold, under 3 rounds:<br/>only the targeted agent redoes its part" --> W
    R -- "passed, or 3 rounds failed" --> H["Manager approves<br/>in the back office"]
    H --> OUT["A4 letter + QR code<br/>Jinja2 HTML / PDF"]
```

- **Shared data contract.** One Pydantic schema for story, chapter and review (`src/storyletter/models.py`).
- **Storage.** JSON files per story: `story.json`, one file per chapter, the illustrations.
- **Traceability.** Every round is kept with its score, the reviewer's remarks, the time and the cost of each call.

<figure>
  <img src="{{ '/assets/img/historia/letter.jpg' | relative_url }}" alt="Top of a generated A4 letter: title, recap, dialogue and an illustration of Léo, Tom and the cat">
  <figcaption>Top of a real generated letter (chapter 4, in French).</figcaption>
</figure>

## Tech stack

| Layer | Tools |
| --- | --- |
| Text agents | Claude Sonnet 5.5 (planner, writer), Claude Haiku 5.5 (reading-level adapter) |
| Reviewer | GPT-5.5 (OpenAI) |
| Images | Nano Banana for character sheets, Seedream 4.5 Edit for scenes, Gemini Flash for resemblance checks, all through fal.ai. Gemini API as fallback. |
| Readability | spaCy (`fr_core_news_sm`), pyphen, Manulex word frequencies |
| Data | Pydantic models, JSON files |
| Output | Jinja2 HTML letter, WeasyPrint PDF, QR code |
| Apps | Streamlit (demo screen and feedback form), a back office in the Python standard library |
| Tooling | Python 3.12, uv, pytest |

## Results

One real chapter (Léo, chapter 4), text and images, measured end to end:

| Choice | Reviewer score | Rounds | AI calls | Duration | Cost |
| --- | --- | --- | --- | --- | --- |
| Option 1 | 4.12 / 5 | 1 | 35 | 12 min 28 s | €1.45 |
| Option 2 | 4.75 / 5 | — | 34 | 10 min 42 s | €1.42 |

- A working demo at the end of the day: from the child's choice to a printable letter.
- 38 automated tests (pytest).
- Code handed over to G2M Solutions under the MIT license.

## Trade-offs

| Decision | Alternative we rejected | Why |
| --- | --- | --- |
| One shared Pydantic contract for story, chapter and review, agreed first | Each block defines its own format | Four blocks were built in parallel and plugged together without rework. |
| Sonnet for planning and writing, Haiku for the reading-level rewrite | One model for everything | Creativity where it matters; a small, fast, cheap model for rewriting. |
| Reviewer from another family (GPT-5.5) | Claude reviews Claude | A model tends to approve its own style. |
| Weighted rubric: 6 criteria scored 1–5, pass at 4 with none below 3 | A single overall score | Desire to read and consistency count double; a weak criterion cannot hide behind the average. |
| Each remark names one agent; only that agent redoes its part, max 3 rounds | Rerun the whole chain | Cheaper and faster. |
| Sentence length, syllables and rare words computed in Python (spaCy, pyphen, Manulex) | Ask the LLM to judge readability | LLMs are bad at counting. The adapter and the reviewer work from real numbers. |
| Character sheets drawn once; scenes drawn from them; Gemini Flash checks resemblance; redraw below 0.82 | Prompt-only consistency | Characters drift between images. Only the drifting image is redrawn. |
| Scenes with Seedream 4.5 (about 4× cheaper) | Nano Banana Pro for every image | Images are the biggest cost. |
| Manager approves every chapter; after 3 failed rounds it goes to the manager, never to the child | Fully automatic sending | Content for children. |
| JSON files per story | A database | Easy to read, debug and hand over after one day. A database comes with scale. |
| A plain Python loop | An orchestration framework (e.g. LangGraph) | One linear chain with one retry path: a loop is enough and easy to read. |

## Target architecture for production (proposal, not built)

What we would change to run this for thousands of children:

- **Jobs, not a loop in a process.** A queue and workers per agent, so images are generated in parallel and a failure retries one step.
- **A database** for stories, chapters, reviews and approvals, with an audit trail.
- **Tracing** of every agent call (prompt, model, tokens, cost, latency), linked to the chapter.
- **An eval set** run on every prompt or model change, with the failure rate as a release gate.
- **Fallback models** for each text agent, as we already have for images.
- **Safety layer for minors**: content moderation, provider terms that allow minors, GDPR.

## Limits

- **Measured on one chapter only.** The cost and duration figures come from a single real chapter. There is no eval set yet, so the real failure rate is unknown.
- **The reviewer is not calibrated.** Its rubric has not been compared with scores from teachers or parents.
- **Slow.** 10 to 12 minutes per chapter, mostly images, generated one after the other. Fine for a weekly letter, not for an interactive product.
- **No text-model fallback.** Images have one (fal.ai, then Gemini API). Text agents do not.
- **Not ready for minors in production.** Content filtering, moderation, GDPR, and the terms of providers that require adult users still need work.
- **Manulex is non-commercial.** It would need to be replaced, for example with Lexique 3.83.

## Next steps

[Historia v2](../historia-v2/) rebuilds the text agents with LangGraph, LangChain and Langfuse, on local models.

- An eval set of about 100 chapters, to measure the real failure rate.
- Tracing on every agent call.
- A fallback for each text model.
- Images generated in parallel, to cut the duration.
- Calibrate the reviewer on chapters scored by adults.

## Key points

- Five agents, one shared Pydantic contract, a plain Python loop.
- Cross-family review (Claude writes, GPT-5.5 judges) with targeted retries, max 3 rounds.
- Deterministic readability measures feed the LLMs.
- Character consistency: reference sheets + resemblance check + selective redraw.
- Cost tracked per call: €1.45 and 12 minutes for one real chapter.
- Human approval before anything reaches a child.
- Takeaway: the model choice mattered less than the data contract and the measurements.
