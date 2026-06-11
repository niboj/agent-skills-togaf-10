# Unité organisationnelle - Ministère

## 1. Identité

- ID: UO-MIN-001
- Nom: Ministère
- Description: Unité organisationnelle publique responsable d'un domaine de politique publique, de la gouvernance des services associés et de la coordination des ressources nécessaires à l'exécution de son mandat.
- Catégorie: Unité organisationnelle gouvernementale
- Source: Définition de travail pour démonstration, alignée sur le métamodèle TOGAF local.
- Propriétaire: À confirmer

## 2. Attributs spécifiques

- Aucun attribut spécifique additionnel n'est établi dans la référence locale de l'entité `Unité organisationnelle`.
- Le ministère doit être documenté comme une unité de ressources, d'objectifs et de mesures, et non comme un acteur individuel, un rôle ou une localisation.

## 3. Relations sortantes

- Ministère --Contains--> Acteur: Ministre, sous-ministre, directions générales, directions ou agents responsables, à confirmer selon le périmètre réel.
- Ministère --Decomposes--> Unité organisationnelle: directions générales, directions, bureaux régionaux ou unités de programme, à confirmer.
- Ministère --Delivers--> Capacité métier: capacités ministérielles liées à l'élaboration de politiques, à la prestation de services publics, à la conformité réglementaire ou à la gestion de programmes, à préciser.
- Ministère --Delivers--> Produit: services, programmes, autorisations, rapports ou publications offerts aux citoyens, entreprises ou partenaires publics, à préciser.
- Ministère --Enables--> Fonction: fonctions de planification, opération, contrôle, gestion des ressources et reddition de comptes, à confirmer.
- Ministère --Is motivated by--> Moteur: mandat légal, priorités gouvernementales, obligations réglementaires, attentes citoyennes ou contraintes budgétaires, à préciser.
- Ministère --Owns and governs--> Service métier: services métier placés sous sa responsabilité administrative ou réglementaire, à inventorier.
- Ministère --Participates in--> Cours d'action: stratégies, programmes de transformation, plans gouvernementaux ou initiatives interministérielles, à confirmer.

## 4. Relations entrantes

- Acteur --Belongs to--> Ministère: acteurs internes ou partenaires rattachés au ministère dans le périmètre d'architecture.
- Capacité métier --Is used by--> Ministère: capacités nécessaires à l'exécution du mandat ministériel.
- Service métier --Is owned and governed by--> Ministère: services dont le ministère assure la responsabilité, la gouvernance ou l'orientation.
- Cours d'action --Influences--> Ministère: orientations stratégiques, plans de transformation ou décisions gouvernementales qui modifient son fonctionnement.
- Moteur --Motivates--> Ministère: changements législatifs, politiques publiques, besoins des parties prenantes ou risques opérationnels qui justifient l'évolution de l'organisation.
- Fonction --Is owned by--> Ministère: fonctions administratives ou métier sous responsabilité ministérielle.
- Unité organisationnelle --Decomposes--> Ministère: gouvernement, portefeuille ministériel ou administration publique, selon le niveau de modélisation retenu.
- Produit --Is produced by--> Ministère: résultats, services ou livrables publics produits sous son autorité.

## 5. Traçabilité

- Décisions liées: À compléter avec les décisions de cadrage du périmètre ministériel.
- Exigences liées: À compléter avec les exigences de gouvernance, de conformité, de prestation de service et de reddition de comptes.
- Références TOGAF:
  - `skills/togaf-documenter-entite-unite-organisationnelle/references/entite.md`
  - `documentation/togaf_standard_architecture_content-clean-consolidated/02-2-togaf-content-framework-and-enterprise-metamodel.md`
  - `documentation/togaf_standard_architecture_content-clean-consolidated/03-3-architectural-artifacts.md`
  - `documentation/togaf_standard_architecture_development_method-clean-consolidated/04-4-phase-b-business-architecture.md`

## 6. Contrôles de complétude

- Le ministère est documenté comme une unité organisationnelle, distincte des acteurs qui y exercent un rôle.
- Les relations restent génériques tant qu'aucune source métier ne confirme les acteurs, capacités, services et produits précis.
- Les chemins de référence cités existent dans le dépôt.
- La fiche peut être déplacée vers `03-organisation/unites-organisationnelles/` si le dépôt cible adopte l'emplacement recommandé pour les unités organisationnelles.
