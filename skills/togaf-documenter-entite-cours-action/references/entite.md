# Référence d'entité : Cours d'action

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Aucun attribut additionnel (attributs de base uniquement)

## Relations sortantes (source -> cible)
- Cours d'action --Influences--> Capacité métier
- Cours d'action --Influences--> Fonction
- Cours d'action --Influences--> Unité organisationnelle
- Cours d'action --Influences--> Produit
- Cours d'action --Influences--> Chaîne de valeur
- Cours d'action --Realizes--> But

## Relations entrantes (source -> cible)
- Capacité métier --Is influenced by--> Cours d'action
- Fonction --Is influenced by--> Cours d'action
- But --Is realized by--> Cours d'action
- Unité organisationnelle --Participates in--> Cours d'action
- Produit --Is produced by--> Cours d'action
- Chaîne de valeur --Is influenced by--> Cours d'action

## Emplacement de dépôt recommandé
- `01-strategie/cours-d-action/`

## Gabarit de fiche
```md
# Cours d'action - <Nom>

## 1. Identité
- ID:
- Nom:
- Description:
- Catégorie:
- Source:
- Propriétaire:

## 2. Attributs spécifiques
- ...

## 3. Relations sortantes
- ...

## 4. Relations entrantes
- ...

## 5. Traçabilité
- Décisions liées:
- Exigences liées:
- Références TOGAF:
```

## Sources documentaires de reference
- `documentation/togaf_standard_architecture_content-clean-consolidated/02-2-togaf-content-framework-and-enterprise-metamodel.md` pour le vocabulaire de l entite, ses attributs et les relations du metamodel.
- `documentation/togaf_standard_architecture_content-clean-consolidated/03-3-architectural-artifacts.md` pour les catalogues, matrices, diagrammes et artefacts TOGAF ou l entite apparait.
- `documentation/togaf_standard_architecture_development_method-clean-consolidated/04-4-phase-b-business-architecture.md` pour le contexte ADM principal ou l entite est typiquement analysee ou detaillee.

## Regle de transition documentaire
- `documentation/` est la source de verite du depot pour TOGAF.
- Les anciens chemins `doc/` et `docs/` ne doivent plus etre cites dans les skills TOGAF de ce depot.

