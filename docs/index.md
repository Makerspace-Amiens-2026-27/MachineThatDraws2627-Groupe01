---
layout: home
nav_order: 1
title: Accueil
permalink: /
---

<div class="mtd-hero" markdown="1">

<span class="mtd-badge">Projet Pré-Ingénieur · UniLaSalle Amiens</span>

# Machines That Draws

Concevoir et fabriquer un traceur cartésien capable de reproduire fidèlement une image numérique sur papier, piloté directement depuis un navigateur web sans aucun logiciel à installer.

[Ouvrir l'interface de pilotage](controle.md){: .btn .btn-primary .fs-5 .mb-2 .mr-2 }
[Dépôt GitHub]({{ site.gh_edit_repository }}){: .btn .fs-5 .mb-2 .mr-2 }
[CAO sur Onshape](https://cad.onshape.com/){: .btn .fs-5 .mb-2 }

</div>

<div class="mtd-grid-3" markdown="1">

<div class="mtd-card" markdown="1">
### Architecture cartésienne
Portique X/Y à courroies et levée du stylo par servomoteur, conçu pour être imprimé au MakerSpace.
</div>

<div class="mtd-card" markdown="1">
### 100 % Web (Web Serial)
Import d'image, vectorisation, simulation du tracé et envoi G-Code en direct vers la carte sous GRBL.
</div>

<div class="mtd-card" markdown="1">
### Jalons S1 → S2
Validation d'un POC fonctionnel au semestre 1, puis montée en précision vers des dessins complexes (portraits) au S2.
</div>

</div>

<div class="mtd-spotlight" markdown="1">

## Pilotage direct depuis la documentation

Pas besoin d'installer Inkscape ou un logiciel d'envoi G-Code : notre page de contrôle intégrée convertit une image (`PNG`/`JPG`), affiche un aperçu animé du parcours et dialogue directement en USB avec la machine.

[Tester l'interface et le simulateur →](controle.md){: .btn .btn-primary .mt-2 }

</div>

## Explorer la documentation

<div class="mtd-grid-2" markdown="1">

<div class="mtd-card" markdown="1">
### [Objectifs du projet](objectifs.md)
Contexte, public cible et besoins auxquels la machine doit répondre.
</div>

<div class="mtd-card" markdown="1">
### [Études, CdCF et choix techniques](etudes.md)
Cahier des charges hiérarchisé, recherche de l'existant, diagrammes FAST et arbitrages.
</div>

<div class="mtd-card" markdown="1">
### [Tests et résultats](tests.md)
Protocoles de pré-faisabilité (mécanique, électronique, logiciel) et mesures relevées.
</div>

<div class="mtd-card" markdown="1">
### [Journaux de bord](journal/)
Suivi séance par séance de l'avancement de chaque membre de l'équipe.
</div>

</div>

## Le projet en 3D

<div class="mtd-placeholder">
  <strong>Modèle 3D en cours de finalisation</strong>
  L'assemblage complet du portique cartésien (.glb exporté depuis Onshape) sera intégré ici dès la validation des premières pièces imprimées.
</div>

<!-- À décommenter une fois le fichier .glb exporté dans docs/assets/models/ :
{% include model3d.html src="assets/models/machine.glb" alt="Modèle 3D de la machine à dessiner" %}
-->

## Poster & vidéo de présentation

<div class="mtd-grid-2">
  <div class="mtd-placeholder">
    <strong>Poster du projet</strong>
    À venir pour la Journée des Projets (S2).
  </div>
  <div class="mtd-placeholder">
    <strong>Vidéo de démonstration (1 min 30)</strong>
    À venir une fois le prototype assemblé et fonctionnel.
  </div>
</div>

<!-- À décommenter quand le poster et la vidéo seront prêts (affichés côte à côte) :
<div class="mtd-grid-2">
  <div>
    <img src="assets/images/poster.jpg" alt="Poster du projet" style="width: 100%; border-radius: 8px; border: 1px solid #dce5ef;">
  </div>
  <div>
    <video src="assets/images/presentation.mp4" controls title="Présentation du projet" style="width: 100%; border-radius: 8px; border: 1px solid #dce5ef;"></video>
  </div>
</div>
-->

Bloc équipe
## L'équipe

| Membre | Pôle | Journal de bord |
| :--- | :--- | :--- |
| Nathan Baronick | À compléter | [Voir le journal](journal/Nathabn_BARONICK/) |
| Timothé Lejosne | À compléter | [Voir le journal](journal/Timothe_LEJOSNE/) |
| Archibald Rozie | À compléter | [Voir le journal](journal/archibald/) |
| Lylian Coelho | À compléter | [Voir le journal](journal/Lylian_COELHO/) |
| Romain Magnier | À compléter | [Voir le journal](journal/romain/) |
-->