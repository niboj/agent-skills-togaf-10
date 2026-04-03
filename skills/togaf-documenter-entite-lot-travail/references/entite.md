# Référence d'entité : Lot de travail

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Catégorie (work package/work stream/projet/programme/portfolio)
- Capacité livrée

## Relations sortantes (source -> cible)
- Lot de travail --Delivers--> Capacité

## Relations entrantes (source -> cible)
- Capacité --Is delivered by--> Lot de travail

## Emplacement de dépôt recommandé
- `08-gouvernance-exigences/lots-de-travail/`

## Gabarit de fiche
```md
# Lot de travail - <Nom>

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
