---
description: Rechercher et comparer des salles de mariage selon tes critères
agent: wedding-planner
---

Lis d'abord `brief.md` et `salles.md`.

Critères ou demande pour cette recherche de salle :
$ARGUMENTS

Procède ainsi :
1. Mets à jour `brief.md` si de nouveaux critères sont mentionnés.
2. Si des informations indispensables manquent (au minimum : zone géographique et nombre approximatif d'invités), pose 2 à 4 questions courtes avant de lancer la recherche.
3. Sinon, effectue des recherches web pour trouver 4 à 6 salles réelles correspondant aux critères.
4. Mets à jour `salles.md`, synchronise `docs/index.html` (et `comparatif-salles.html`), puis **pousse systématiquement en prod** (`git add`, `git commit`, `git push origin main`).
5. Présente un résumé clair des meilleures pistes et propose la suite.
