# Proposition de structure de stockage du contenu d'architecture (anglais version)

## Objectif

Structurer le contenu d'architecture en s'alignant sur les axes TOGAF les plus exploitables pour une organisation :

1. **livrables (deliverables) ADM** (vision, principes, feuille de route, etc.)
2. **référentiel d'architecture (architecture repository) TOGAF (chapitre 7)**
3. **Continuum d'entreprise (chapitre 6)**
4. **artefacts (artifacts) par phase ADM (chapitre 3.6)**

---

## 1) Arborescence recommandée (française, pragmatique et opérationnelle)

```text architecture/ 00-gouvernance (governance)/ principes/ principes-metier.md principes-architecture.md organisation/ modele-organisation-ea.md comite-architecture.md contrats/ contrat-architecture-<initiative>.md enonce-travail-architecture-<initiative>.md

01-strategie-et-vision/ vision-architecture/ vision-<initiative>.md objectifs-et-moteurs-metier/ objectifs-moteurs-<initiative>.md évaluation-capacites/ évaluation-capacites-<initiative>.md communication/ plan-communication-<initiative>.md

02-definition-architecture/ architecture-metier/ existant/ cible/ ecarts/ architecture-donnees/ existant/ cible/ ecarts/ architecture-applicative/ existant/ cible/ ecarts/ architecture-technologique/ existant/ cible/ ecarts/ document-definition-architecture/ dda-<initiative>-v<version>.md spécification-exigences (requirements)-architecture/ sea-<initiative>-v<version>.md

03-feuille-de-route-et-mise-en-oeuvre/ opportunites-et-solutions/ opportunites-solutions-<initiative>.md feuille-de-route-architecture/ feuille-route-<initiative>.md plan-migration-implementation/ plan-migration-<initiative>.md modele-gouvernance (governance)-implementation/ modele-gouvernance (governance)-implementation-<initiative>.md conformite/ évaluation-conformite-<initiative>.md gestion-du-changement/ demandes-de-changement/ analyses-impact-exigences (requirements)/

04-blocs-de-construction/ abb/ <domaine>/<abb-id>.md sbb/ <domaine>/<sbb-id>.md correspondances/ mapping-abb-vers-sbb.md

05-référentiel/ paysage-architecture/ stratégique/ segment/ capacité/ bibliotheque-reference/ patterns/ architectures-reference/ modeles/ bibliotheque-standards/ par-domaine/ par-cycle-de-vie/ par-classification/ referentiel-gouvernance (governance)/ décisions/ dérogations/ traces-audit/ referentiel-exigences (requirements)/ catalogue.md backlog/ tracabilite/ paysage-solutions/ actuel/ cible/

06-continuum-entreprise/ fondation/ systemes-communs/ industrie/ specifique-organisation/

07-referentiels-externes/ modeles-reference-externes.md standards-externes.md liens-validations-comite-architecture.md

99-modeles/ livrables (deliverables)/ artefacts (artifacts)/ journaux-decision/ ```

---

## 2) Principes de structuration

- **Séparer les contenus de pilotage** (`00-gouvernance (governance)`) des contenus de conception (`02-definition-architecture`) et d'exécution (`03-feuille-de-route-et-mise-en-oeuvre`).
- **Conservateur explicitant existant / cible / écarts** pour chaque domaine d'architecture (métier, données, applicatif, technologie).
- **Traçabilité obligatoire** : toute exigence (requirement) dans `référentiel-exigences (requirements)` pointe vers un livrable (deliverable), une décision de gouvernance (governance) et un jalon de feuille de route.
- **Réutilisation d'abord** : tout nouveau composant commence par recherche dans `05-referentiel/bibliotheque-reference` et `06-continuum-entreprise`.
- **Versionner les grands livrables (deliverables)** (`v1`, `v2`, etc.) et dater les décisions dans `referentiel-gouvernance (governance)`.

---

## 3) Métadonnées minimales pour chaque document

En-tête recommandé dans chaque fichier Markdown :

```yaml id : ADR-2026-001 titre : "Titre du document" statut : brouillon|approuve|obsolète propriétaire : "Equipe Architecture" domaine : métier|donnees|applicatif|technologie|gouvernance (governance) phase_adm : préliminaire|A|B|C|D|E|F|G|H|requirements initiative : "Programme X" version : "1.0" dernière_mise_a_jour : "2026-01-15" exigences_associées :
-EXIG-001
blocs_associes :
-ABB-CRM-01
- SBB-CRM-API-03
```

---

## 4) Cartographie directe TOGAF → dossiers

- **livrables (deliverables) TOGAF (chap. 4)** → `00`, `01`, `02`, `03`.
- **Building Blocks (chap. 5)** → `04-blocs-de-construction`.
- **Continuum d'entreprise (chap. 6)** → `06-continuum-entreprise`.
- **Référentiel d'architecture (chap. 7)** → `05-référentiel` + `07-référentiels-externes`.
- **artefacts (artifacts) par phase ADM (chap. 3.6)** → sous-dossiers `metier/donnees/applicatif/technologie` + liens de traçabilité.

---

## 5) Variante "simple" pour démarrer

Si vous voulez aller plus vite, commencez avec 5 dossiers :

```architecture du texte/ gouvernance (governance)/ définitions/ feuille-de-route/ référentiel/ modèles/ ```

Puis migrez progressivement vers la structure complète lorsque le volume documentaire augmente.

---

## 6) Vocabulaire bilingue

Le `mapping-concepts-anglais-francais.md` contient un tableau de correspondance entre les concepts TOGAF en anglais et les termes recommandés en français pour votre structure documentaire.
