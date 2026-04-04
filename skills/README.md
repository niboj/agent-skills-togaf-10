# Skills TOGAF

Ce dossier contient les skills du depot pour produire, structurer ou verifier des artefacts TOGAF.

## Source de verite documentaire

Pour les skills TOGAF de ce depot :

- `documentation/` est la source de verite pour les contenus TOGAF consolides ;
- les anciens chemins `doc/` et `docs/` ne doivent plus etre utilises dans les skills TOGAF ;
- chaque skill TOGAF doit s appuyer sur son `references/entite.md` et sur des fichiers explicites sous `documentation/`.

## Structure minimale

Chaque skill reside dans un dossier dedie:

```text
skills/
  nom-du-skill/
    SKILL.md
    references/
      ...
```

## Attentes de redaction

- Le `name` doit rester stable, explicite et aligne sur le nom du dossier.
- La `description` doit decrire quand utiliser le skill, pas seulement son theme.
- Le corps du `SKILL.md` doit guider l execution avec des etapes concretes et des controles qualite.
- Les references doivent contenir le detail source; le `SKILL.md` doit en extraire les consignes utiles a l activation et a l execution.
- Chaque `references/entite.md` doit inclure des `Sources documentaires de reference` explicites sous `documentation/`.
- La tracabilite demandee par le `SKILL.md` doit renvoyer au minimum vers `references/entite.md` et vers un ou plusieurs fichiers TOGAF pertinents sous `documentation/`.
- Les relations, attributs et artefacts mentionnes dans une skill doivent rester coherents avec le metamodel et les artefacts TOGAF consolides du depot.

## Gabarit recommande

Un skill de ce depot devrait couvrir au minimum:

1. But
2. Quand utiliser
3. Entrees attendues
4. Procedure
5. Controles qualite
6. Sortie attendue
7. Cas limites ou points d attention

## Motif de reference recommande

Pour les skills `togaf-documenter-entite-*`, le motif cible est le suivant :

- `references/entite.md` comme reference locale immediate ;
- `documentation/togaf_standard_architecture_content-clean-consolidated/02-2-togaf-content-framework-and-enterprise-metamodel.md` pour le vocabulaire, les attributs et les relations du metamodel ;
- `documentation/togaf_standard_architecture_content-clean-consolidated/03-3-architectural-artifacts.md` pour les catalogues, matrices et diagrammes ;
- un fichier ADM sous `documentation/togaf_standard_architecture_development_method-clean-consolidated/` adapte au domaine de l entite.

## Famille ADM

Le depot contient aussi une famille de skills `togaf-adm-*` orientee execution et automatisation de l ADM avec Codex :

- `togaf-adm-orchestrer-cycle`
- `togaf-adm-preparer-capacite`
- `togaf-adm-definir-vision`
- `togaf-adm-architecture-metier`
- `togaf-adm-architecture-donnees`
- `togaf-adm-architecture-applicative`
- `togaf-adm-architecture-technologique`
- `togaf-adm-opportunites-solutions`
- `togaf-adm-planifier-migration`
- `togaf-adm-gouverner-implementation`
- `togaf-adm-gerer-changement-architecture`
- `togaf-adm-gerer-exigences`

Ces skills sont concues pour etre utilisees ensemble :

- `togaf-adm-orchestrer-cycle` choisit la bonne phase et maintient la coherence du cycle ;
- les skills de phase produisent ou structurent les livrables de chaque phase ;
- `togaf-adm-gerer-exigences` traverse l ensemble du cycle et doit etre mobilisee des qu une exigence nouvelle ou changee apparait.

Le depot contient egalement une famille fine `togaf-adm-*` qui decoupe l ADM par intention operative selon la convention `togaf-adm-[phase-ou-commun]-[verbe]-[objet]`.

- Les skills `togaf-adm-[phase-ou-commun]-[verbe]-[objet]` servent quand il faut executer un sous-travail precis de l ADM, comme cadrer une demande, documenter une architecture existante, analyser des ecarts, preparer une revue ou rediger un plan.
- Chaque skill `togaf-adm-[phase-ou-commun]-[verbe]-[objet]` doit s appuyer sur `references/phase.md`, citer explicitement ses sources sous `documentation/togaf_standard_architecture_development_method-clean-consolidated/` et signaler si sa couverture est directe ou partielle.
- Les skills `togaf-adm-*` de phase restent utiles comme point d entree large ou comme orchestration ; les skills `togaf-adm-[phase-ou-commun]-[verbe]-[objet]` sont preferables des que la demande utilisateur est plus fine et actionnable.
- Les gabarits communs ADM vivent sous `gabarits/` et les exemples d utilisation sous `exemples/togaf-adm/`.
