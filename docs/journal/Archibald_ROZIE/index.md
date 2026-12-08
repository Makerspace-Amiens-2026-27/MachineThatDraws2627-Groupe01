---
layout: default
title: Archibald ROZIE
parent: Journal de bord
has_children: true
has_toc: false
pole: "À définir"
---

{% assign seances = site.pages | where: "parent", page.title | sort: "title" | reverse %}

<div class="mtd-hero">
  <span class="mtd-badge">{{ seances.size }} {% if seances.size > 1 %}séances enregistrées{% else %}séance enregistrée{% endif %}</span>
  <h1>{{ page.title }}</h1>
  <p>Journal de bord individuel — suivi des séances de travail, recherches, conception et tests réalisés sur le projet <strong>Machines That Draws</strong>.</p>
</div>

## Historique des séances

{% if seances.size > 0 %}
<div class="mtd-log-list">
{% for seance in seances %}
<a class="mtd-log-item" href="{{ seance.url | relative_url }}">
  <span class="mtd-log-title">{{ seance.title }}</span>
  <span class="mtd-log-author">Lire →</span>
</a>
{% endfor %}
</div>
{% else %}
<div class="mtd-placeholder">
  <strong>Aucune séance pour le moment</strong>
  Les comptes rendus apparaîtront ici automatiquement dès qu'une fiche sera ajoutée dans ce dossier.
</div>
{% endif %}
