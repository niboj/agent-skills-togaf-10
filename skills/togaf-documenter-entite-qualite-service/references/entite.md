# Référence d'entité : Qualité de service

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Aucun attribut additionnel explicite dans la table; utiliser les attributs de base TOGAF.

## Relations sortantes (source -> cible)
- Qualité de service --Applies to--> Contrat

## Relations entrantes (source -> cible)
- Service métier --Meets--> Qualité de service
- Contrat --Meets--> Qualité de service

## Emplacement de dépôt recommandé
- `04-services/qualite-de-service/`

## Gabarit de fiche
```md
# Qualité de service - <Nom>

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
