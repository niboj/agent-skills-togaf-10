# Référence d'entité : Contrat

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Caractéristiques comportementales
- Service appelant
- Service appelé
- Caractéristiques de qualité de service
- Disponibilité
- Plages de service
- Pilotabilité
- Maintenabilité/serviciabilité
- Performance
- Exigences de réponse
- Fiabilité
- Qualité d'information requise
- Exigences de contrôle de contrat
- Exigences de contrôle de résultat
- Recouvrabilité
- Localisabilité

## Relations sortantes (source -> cible)
- Contrat --Governs, measures--> Service métier
- Contrat --Meets--> Qualité de service

## Relations entrantes (source -> cible)
- Service métier --Is governed and measured by--> Contrat
- Qualité de service --Applies to--> Contrat

## Emplacement de dépôt recommandé
- `04-services/contrats-de-service/`

## Gabarit de fiche
```md
# Contrat - <Nom>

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

