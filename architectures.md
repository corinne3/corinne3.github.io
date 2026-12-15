---
layout: default
title: Architecture map
permalink: /architectures/
---

<p class="back"><a href="{{ '/' | relative_url }}">← All projects</a></p>

# Architecture map

All projects at a glance, classified by architecture pattern. A tick means the pattern is a real part of the design, not a mention.

## Recurring principles

Across very different domains, the same design choices come back:

1. **Deterministic first, AI where rules fall short.** The railway pipeline uses AI in 1 layer out of 6; Crisis Copilot's decision core has no AI; VisionAId has no LLM in the loop; in Veillance, ML perceives and a rules engine decides.
2. **LLM output is checked by code, not trusted.** Number guard (Crisis Copilot), verbatim-quote verification (Mucosal, SourcIA), sentence-level verification (TransfIA), raw quotes only (railway), closed lists (Night Agitation), code checks that cap an LLM judge's scores (Historia v2).
3. **Every AI component is compared with a no-AI baseline.** Crisis Copilot, Quartier Flex (optimiser vs LLM agent vs best rule), KG (rules vs LLM vs hybrid routing).
4. **Cost, latency and energy are measured, not estimated.** €1.45 per chapter on APIs vs €0 and 4× slower on a laptop CPU (Historia, Historia v2), mWh per decision (Quartier Flex), hardware sized by measurement (railway).
5. **A human decides what the system cannot.** Manager approval (Historia), accept / refuse / force (Crisis Copilot), escalation queue (railway), uncertainty routed to the clinician (De-escalation AI).
6. **One pattern, many domains.** Context-carrying data + a readable rule engine + traceability to the source: railway documents and vaccine-trial measurements use the same design.
7. **Local-first and sovereign by default.** Small open-weight models on a CPU laptop or on-premise; cloud only by configuration and for public data.

## Matrix

{% assign projects = site.projects | sort: "date" | reverse %}
<table class="matrix">
  <thead>
    <tr><th>Project</th><th>Date</th>{% for a in site.data.arch %}<th class="rot" title="{{ a.name }}">{{ a.short }}</th>{% endfor %}</tr>
  </thead>
  <tbody>
  {% for p in projects %}
    <tr><td><a href="{{ p.url | relative_url }}">{{ p.title }}</a></td><td>{{ p.date | date: "%Y-%m" }}</td>
    {% for a in site.data.arch %}<td class="c">{% if p.arch contains a.key %}✓{% endif %}</td>{% endfor %}</tr>
  {% endfor %}
  </tbody>
</table>

## By pattern

{% for a in site.data.arch %}
### {{ a.name }}

{{ a.desc }}

{% for p in projects %}{% if p.arch contains a.key %}- [{{ p.title }}]({{ p.url | relative_url }}) — {{ p.tagline }}
{% endif %}{% endfor %}
{% endfor %}
