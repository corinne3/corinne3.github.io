---
title: Regulatory PDF Agent
tagline: An agent that fetches public standards, extracts normative rules (SHALL / MUST) and outputs a JSON catalogue for a rule engine.
context: Course capstone · Google 5-Day AI Agents Intensive
date: 2026-06-20
team: Solo
repo: https://github.com/corinne3/regulatory-pdf-agent
size: small
arch: [agents, human]
patterns: [Agent + tools, MCP server, Document AI, Security by design]
stack: [Python, pdfplumber, Gemini (Antigravity), MCP fetch server]
glance:
  - k: Problem
    v: Regulated industries track requirements scattered across hundreds of PDF standards. Manual extraction is slow and error-prone.
  - k: Architecture
    v: Orchestrator → fetch tool (allowed domains only) → rule-extraction skill (normative sentences, category, criticality) → save tool (asks the user first) → rules_output.json.
  - k: Key decisions
    v: Domain allowlist, confirmation gate before any write, no stored credentials.
  - k: Results
    v: Two NIST documents processed; sample output with 31 extracted rules.
  - k: Weak spot
    v: Keyword-based detection of normative sentences; section references not extracted.
  - k: In hindsight
    v: "Extract section references, and detect normative sentences with more than keywords."
---

## Context

Capstone project of the Google 5-Day AI Agents Intensive (June 2026). It demonstrates the course concepts: agent skills, MCP server, security, deployability.

## Architecture

```mermaid
flowchart TD
    Q["User query<br/>'Extract cybersecurity rules from NIST SP 800-82'"] --> O["Agent orchestrator"]
    O --> T1["fetch_pdf_text()<br/>allowed domains only"]
    T1 --> T2["extract_rules_from_text()<br/>SHALL / MUST / SHOULD"]
    T2 --> T3{"save_rules()<br/>user confirmation"}
    T3 --> OUT["rules_output.json<br/>id, source, text, category, criticality"]
```

## Trade-offs

| Decision | Why |
| --- | --- |
| Allowlist of official domains | The agent cannot fetch arbitrary content. |
| Human confirmation before writing | Read-only by default. |
| JSON catalogue as output | Ready to feed an automated compliance pipeline. |

## Limits

- Normative sentences detected by keywords; the section field is "Auto-extracted".
- Small demonstrator: two documents.

## Key points

- Agent with tools, skills and MCP, with security gates.
- The output format is designed for a downstream rule engine.
