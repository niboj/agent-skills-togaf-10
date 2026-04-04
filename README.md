# agent-skills-togaf-10

Depot de travail pour concevoir, maintenir, valider et faire evoluer des Agent Skills reutilisables autour de TOGAF, en s appuyant sur un gabarit de bibliotheque de skills et sur une base documentaire TOGAF consolidee.

## Objectif

Ce depot combine deux finalites :

- une bibliotheque de skills TOGAF pour documenter des entites, artefacts et relations d architecture ;
- un socle de travail pour creer, revoir et faire evoluer des skills de maniere coherente et portable.

Il fournit :

- des skills TOGAF prêtes a etre enrichies ou realignees ;
- un ensemble de skills `skill-*` dediees a la creation et a la maintenance de skills ;
- des gabarits pour `SKILL.md`, les revues et les evaluations ;
- des references partagees pour le nommage, les descriptions, les scripts et la compatibilite ;
- des utilitaires non interactifs ;
- des exemples derives d artefacts realistes ;
- une documentation TOGAF consolidee sous `documentation/`.

## Structure du depot

```text
.
|-- AGENTS.MD
|-- README.md
|-- documentation/
|   |-- guide-redaction-skills.md
|   |-- togaf_standard_architecture_content-clean-consolidated/
|   `-- togaf_standard_architecture_development_method-clean-consolidated/
|-- evaluations/
|   `-- evals.json
|-- exemples/
|   |-- skills-derivees/
|   `-- sources-brutes/
|-- references/
|   |-- agent-skills-spec-summary.md
|   |-- description-conventions.md
|   |-- naming-conventions.md
|   |-- platform-compatibility-matrix.md
|   |-- reference-structure-conventions.md
|   `-- script-decision-matrix.md
|-- skills/
|   |-- skill-*/
|   `-- togaf-documenter-entite-*/
|-- gabarits/
|   |-- skill-minimale/
|   |-- skill-avancee/
|   |-- evals.json
|   |-- platform-compatibility.md
|   |-- reference-index.md
|   `-- review-checklist.md
`-- utilitaires/
    |-- check_all_skills.py
    |-- check_skill.py
    |-- init_skill.py
    |-- install_codex_skills.py
    `-- install_opencode_skills.py
```

## Role des repertoires

- `skills/` : la bibliotheque de skills du depot, incluant les skills TOGAF et les skills de redaction de skills.
- `documentation/` : la documentation du depot et les sources TOGAF consolidees utilisees comme base normative.
- `gabarits/` : les gabarits reutilisables pour demarrer une skill, une revue ou une evaluation.
- `references/` : les conventions partagees au niveau du depot.
- `utilitaires/` : les scripts d aide non interactifs.
- `exemples/` : des artefacts sources et des sorties derivees utilises comme materiau d apprentissage ou de test.
- `evaluations/` : des cas de test partages au niveau du depot.

## Deux familles de skills

### Skills TOGAF

Les skills `togaf-documenter-entite-*` servent a produire des fiches d architecture TOGAF tracables en Markdown, avec :

- attributs de base ;
- attributs specifiques ;
- relations entrantes et sortantes ;
- tracabilite ;
- chemin de depot recommande.

### Skills de creation de skills

Les skills `skill-*` aident a faire evoluer la bibliotheque elle-meme :

- `skill-definir-perimetre`
- `skill-rediger-instructions`
- `skill-optimiser-description`
- `skill-structurer-ressources`
- `skill-construire-gabarits`
- `skill-construire-evaluations`
- `skill-reviser`
- `skill-documenter-compatibilite`
- `skill-normaliser-style`
- `skill-depuis-artefact`
- `skill-exemple`

## Workflow recommande

1. Partir d une source TOGAF, d un artefact reel ou d un besoin recurrent.
2. Utiliser les skills `skill-*` pour cadrer, rediger, revoir et valider les skills.
3. Utiliser les skills TOGAF pour produire ou normaliser les fiches d entites.
4. Verifier la coherence entre `SKILL.md`, `references/` et les evaluations.
5. Realigner les skills sur les sources `documentation/` quand la base documentaire evolue.

## Validation

Utiliser d abord les verifications legeres :

```bash
python3 utilitaires/check_skill.py skills/skill-optimiser-description
```

Puis verifier l ensemble :

```bash
python3 utilitaires/check_all_skills.py
```

## Conventions generales

- Les descriptions doivent dire quand utiliser la skill.
- Les skills portables devraient rester redigees en anglais sauf besoin local explicite.
- Le detail normatif ou contextuel doit vivre dans `references/` ou `documentation/`, pas gonfler `SKILL.md` inutilement.
- Les scripts doivent rester non interactifs.
- Les relations TOGAF doivent etre justifiees par la source ou marquees comme hypotheses.
