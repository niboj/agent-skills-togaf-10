# Cartographie des concepts TOGAF : anglais → français

Ce tableau propose une terminologie unifiée pour nommer les dossiers, fichiers et livrables (deliverables) d'architecture en français.

| Concept anglais | Terme français recommandé | Usage conseillé dans la structure |
|---|---|---|
| référentiel d'architecture (architecture repository) | référentiel d'architecture (architecture repository) | `05-référentiel/` |
| Paysage architectural | paysage d'architecture (architecture landscape) | `05-référentiel/paysage-architecture/` |
| Bibliothèque de référence | Bibliothèque de référence | `05-référentiel/bibliotheque-reference/` |
| Bibliothèque de normes | Bibliothèque de normes | `05-référentiel/bibliotheque-standards/` |
| Référentiel de gouvernance (governance) | Référentiel de gouvernance (governance) | `05-référentiel/référentiel-gouvernance (governance)/` |
| Référentiel des exigences (requirements) d'architecture | Référentiel des exigences (requirements) d'architecture | `05-référentiel/référentiel-exigences (requirements)/` |
| Paysage des solutions | Paysage des solutions | `05-référentiel/paysage-solutions/` |
| Référentiel d'entreprise | Référentiel d'entreprise | selon besoin (optionnel sous `05-referentiel/`) |
| Dépôts externes | Référentiels externes | `07-référentiels-externes/` |
| continuum d'entreprise (enterprise continuum) | continuum d'entreprise (enterprise continuum) | `06-continuum-entreprise/` |
| Continuum architectural | continuum d'architecture (architecture continuum) | sous `06-continuum-entreprise/` |
| continuum de solutions (solutions continuum) | continuum de solutions (solutions continuum) | sous `06-continuum-entreprise/` |
| livrable (deliverable) | Habitable | catégories `00` à `03` |
| artefact (artifact) | artefact (artifact) | `99-modeles/artefacts (artifacts)/` |
| Bloc de construction | Bloc de construction | `04-blocs-de-construction/` |
| Bloc de construction architectural (ABB) | bloc de construction d'architecture (architecture building block) | `04-blocs-de-construction/abb/` |
| Solution Building Block (CFF) | bloc de construction de solution (solution building block) | `04-blocs-de-construction/cff/` |
| Vision architecturale | Vision d'architecture | `01-stratégie-et-vision/vision-architecture/` |
| Principes d'architecture | Principes d'architecture | `00-gouvernance (governance)/principes/` |
| Principes commerciaux, objectifs commerciaux, moteurs commerciaux | Principes métier, objectifs métier, moteurs métier | `01-stratégie-et-vision/objectifs-et-moteurs-metier/` |
| Document de définition de l'architecture | Document de définition d'architecture | `02-définition-architecture/document-définition-architecture/` |
| Spécification des exigences (requirements) d'architecture | Spécification des exigences (requirements) d'architecture | `02-définition-architecture/spécification-exigences (requirements)-architecture/` |
| Feuille de route architecturale | Feuille de route d'architecture | `03-feuille-de-route-et-mise-en-oeuvre/feuille-de-route-architecture/` |
| Plan de mise en œuvre et de migration | Plan d'exécution et de migration | `03-feuille-de-route-et-mise-en-oeuvre/plan-migration-implementation/` |
| Modèle de gouvernance (governance) de mise en œuvre | Modèle de gouvernance (governance) de l'implémentation | `03-feuille-de-route-et-mise-en-oeuvre/modele-gouvernance (governance)-implementation/` |
| Évaluation de la conformité | Évaluation de conformité | `03-feuille-de-route-et-mise-en-oeuvre/conformite/` |
| Demande de changement | Demande de changement | `03-feuille-de-route-et-mise-en-oeuvre/gestion-du-changement/demandes-de-changement/` |
| Évaluation de l'impact des exigences (requirements) | Analyse d'impact des exigences (requirements) | `03-feuille-de-route-et-mise-en-oeuvre/gestion-du-changement/analyses-impact-exigences (requirements)/` |
| Énoncé des travaux d'architecture | Énoncé des travaux d'architecture | `00-gouvernance (governance)/contrats/` |
| Contrat d'Architecture | Contrat d'architecture | `00-gouvernance (governance)/contrats/` |
| Plan de communication | Plan de communication | `01-stratégie-et-vision/communication/` |
| Évaluation des capacités | Évaluation des capacités | `01-stratégie-et-vision/évaluation-capacités/` |
| Cadre d'architecture sur mesure | Cadre d'architecture adapté | `99-modeles/` ou dossier de méthode dédié |

## Notes d'utilisation

- Conserver les acronymes **ABB** et **SBB** pour rester compatibles avec la littérature TOGAF.
- Uniformiser les noms de dossiers en minuscules et avec des tirets (« kebab-case »).
- Garder les phases ADM (`A`, `B`, `C`, etc.) telles quelles dans les métadonnées pour faciliter la lecture croisée avec TOGAF.

## Entités du TOGAF Enterprise Metamodel : anglais → français

Source : section **2.4 Entités du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF**.

| Entité (anglais) | Terme français recommandé |
|---|---|
| Acteur | Acteur |
| Service de candidatures | Demande de service |
| Hypothèse | Hypothèses |
| Capacité commerciale | Capacité métier |
| Informations commerciales | Métier de l'information |
| Services aux entreprises | Métiers de services |
| Capacité | Capacités |
| Contrainte | Contrainte |
| Contrat | Contrat |
| Contrôle | Contrôle |
| Plan d'action | Ligne d'action |
| Entité de données | Entité de données |
| Chauffeur | Facteurs de motivation |
| Événement | Événement |
| Fonction | Fonction |
| Écart | Ecart |
| Objectif | Objectif stratégique |
| Localisation | Localisation |
| Composant d'application logique | Composant applicatif logique |
| Composant de données logiques | Composant de données logiques |
| Composant technologique logique | Composant technologique logique |
| Mesurer | Indicateur |
| Objectif | Objectif |
| Unité organisationnelle | Unité organisationnelle |
| Composant d'application physique | Composant applicatif physique |
| Composant de données physiques | Composant de données physiques |
| Composante de technologie physique | Composant technologique physique |
| Principe | Principe |
| Processus | Processus |
| Produit | Produit |
| exigence (requirement) | exigence (requirement) |
| Rôle | Rôle |
| Qualité des services | Qualité de service |
| Service technologique | Services technologiques |
| flux de valeur (value streams) | Chaîne de valeur |
| Lot de travaux | Lot de travaux |
