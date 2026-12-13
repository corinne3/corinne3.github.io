---
layout: default
---

<section class="intro">
  <h1>AI architecture portfolio</h1>
  <p class="role">AI Solution Architect · Senior Data Scientist</p>
  <p>I design AI systems that can be trusted: deterministic where possible, AI where it adds value, every output checked and every choice measured.
  Each page shows the problem, the architecture, the stack, the results, and the trade-offs I would defend in a review.</p>
  <p class="awards">🏆 Jury Prize, Hack1robo 2026 (VisionAId) · 🏆 Participants' Choice Award, Aclimakathon 2026 (Quartier Flex)</p>
  <p><a href="{{ '/architectures/' | relative_url }}">→ Projects classified by architecture pattern</a> · <a href="{{ '/tooling/' | relative_url }}">→ Tools I have used, by class</a></p>
</section>

{% assign projects = site.projects | sort: "date" | reverse %}
<h2 class="section-title">Projects</h2>
<ul class="cards">
{% for p in projects %}{% unless p.size == "small" %}
  <li class="card">
    <a href="{{ p.url | relative_url }}">
      <span class="card-context">{{ p.context | split: "·" | first | strip }} · {{ p.date | date: "%b %Y" }}</span>
      {% if p.award %}<p class="award">🏆 {{ p.award | split: "," | first }}</p>{% endif %}
      <h2>{{ p.title }}</h2>
      <p>{{ p.tagline }}</p>
      <ul class="tags patterns">{% for t in p.patterns limit: 4 %}<li>{{ t }}</li>{% endfor %}</ul>
    </a>
  </li>
{% endunless %}{% endfor %}
</ul>

<h2 class="section-title">Earlier and smaller projects</h2>
<table>
  <thead><tr><th>Project</th><th>Context</th><th>Date</th><th>In one line</th></tr></thead>
  <tbody>
  {% for p in projects %}{% if p.size == "small" %}
    <tr><td><a href="{{ p.url | relative_url }}">{{ p.title }}</a></td><td>{{ p.context }}</td><td>{{ p.date | date: "%b %Y" }}</td><td>{{ p.tagline }}</td></tr>
  {% endif %}{% endfor %}
  </tbody>
</table>
