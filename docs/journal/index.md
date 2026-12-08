---
layout: default
title: Journal de bord
nav_order: 8
has_children: true
has_toc: false
---

# Journal de bord

Suivi régulier de l'avancement du projet, séance par séance et par membre de l'équipe.

## Journaux individuels

{% assign membres = site.pages | where: "parent", "Journal de bord" | sort: "title" %}

<div class="mtd-grid-2">
{% for membre in membres %}
{% assign seances = site.pages | where: "parent", membre.title | sort: "title" %}
{% assign derniere = seances | last %}
<div class="mtd-card mtd-card-wrap">
  <a class="mtd-card-link" href="{{ membre.url | relative_url }}">
    <span class="mtd-card-meta">
      <span class="mtd-card-title">{{ membre.title }}</span>
      <span class="mtd-badge">{{ seances.size }} {% if seances.size > 1 %}séances{% else %}séance{% endif %}</span>
    </span>
    {% if derniere %}
    <span class="mtd-card-sub">Dernière : {{ derniere.title }}</span>
    {% else %}
    <span class="mtd-card-sub">Aucune séance enregistrée pour le moment.</span>
    {% endif %}
  </a>
</div>
{% endfor %}
</div>

## Dernières séances de l'équipe

{% assign toutes_seances = site.pages | where: "grand_parent", "Journal de bord" | sort: "title" | reverse %}

{% if toutes_seances.size > 0 %}
<div class="mtd-log-list">
{% for seance in toutes_seances limit: 5 %}
<a class="mtd-log-item" href="{{ seance.url | relative_url }}">
  <span class="mtd-log-title">{{ seance.title }}</span>
  <span class="mtd-log-author">{{ seance.parent }}</span>
</a>
{% endfor %}
</div>
{% else %}
<div class="mtd-placeholder">
  <strong>Aucune séance publiée</strong>
  Les entrées de l'équipe s'afficheront ici automatiquement.
</div>
{% endif %}
