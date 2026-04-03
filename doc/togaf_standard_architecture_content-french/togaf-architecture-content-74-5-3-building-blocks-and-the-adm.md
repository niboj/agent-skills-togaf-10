# 5.3 Les éléments de base et l'ADM

## Les éléments de base et l'ADM
## Blocs de construction

## Les éléments de base et l'ADM

## Principes de base

Cette section se concentre sur l’utilisation des éléments de base dans l’ADM. Les considérations générales et les caractéristiques des éléments constitutifs sont décrites à la section 5.2.

## Éléments constitutifs de la conception architecturale

Une architecture est un ensemble de blocs de construction représentés dans un modèle architectural et une spécification de la manière dont ces blocs de construction sont connectés pour répondre aux exigences (requirements) globales de l'entreprise.

Les différents éléments constitutifs d'une architecture précisent la portée et l'approche qui seront utilisées pour résoudre un problème métier spécifique.

Certains principes généraux sous-tendent l’utilisation de blocs de construction dans la conception d’architectures spécifiques :

■Une architecture doit uniquement contenir des éléments de base pertinents pour le problème métier que l'architecture tente de résoudre.

■Les éléments constitutifs peuvent avoir des relations complexes les uns avec les autres

Un bloc de construction peut prendre en charge plusieurs blocs de construction ou peut prendre en charge partiellement un seul bloc de construction (par exemple, le service métier de « traitement des réclamations » serait pris en charge par de nombreuses entités de données et éventuellement par plusieurs composants d'application).

■Les éléments constitutifs doivent être conformes aux normes pertinentes à leur type, aux principes de l'entreprise et aux normes de l'entreprise.

## Conception de blocs de construction

Le processus d'identification des éléments constitutifs consiste à rechercher des ensembles de capacités ou d'actifs qui interagissent les uns avec les autres, puis à les rassembler ou à les différencier :

■Considérez trois classes de blocs de construction :

- Blocs de construction réutilisables, tels que les éléments hérités

- Des éléments de base devant faire l'objet de développement, comme de nouvelles applications

- Les blocs de construction devant faire l'objet d'un achat ; c'est-à-dire, commercial disponible sur étagère (COTS)
candidatures

■Utilisez le niveau d'intégration souhaité pour lier ou combiner des fonctions en blocs de construction ; par exemple, les éléments hérités pourraient être traités comme de grands éléments de base pour éviter de les diviser

Dans les premières étapes et lors des visites au plus haut niveau de l’entreprise, les éléments constitutifs restent souvent une définition large de l’intégration. C'est au cours de ces exercices que les définitions des services peuvent souvent être mieux visualisées. À mesure que les considérations de mise en œuvre sont abordées, des vues plus détaillées des éléments constitutifs peuvent souvent être utilisées pour aborder les décisions de mise en œuvre, se concentrer sur les décisions stratégiques critiques ou aider à évaluer la valeur et l'impact futur de la communauté et de la réutilisabilité.

## Blocs de construction
## Les éléments de base et l'ADM

## Processus de spécification des éléments de base dans l'ADM

Le processus de définition des éléments de base se déroule progressivement au fur et à mesure du suivi de l'ADM, principalement dans les phases A, B, C et D. Il s'agit d'un processus évolutif et itératif car, à mesure que la définition progresse, des informations détaillées sur la fonctionnalité requise, les contraintes imposées à l'architecture et la disponibilité des produits peuvent affecter le choix et le contenu des éléments de base.

Les phases et étapes clés de l'ADM au cours desquelles les éléments de base sont élaborés et spécifiés sont résumées dans la figure 5-1. Le travail principal de ces étapes consiste à identifier les ABB nécessaires pour atteindre les buts et objectifs commerciaux. L'ensemble sélectionné d'ABB est ensuite affiné au cours d'un processus itératif pour arriver à un ensemble de SBB qui peuvent être achetés dans le commerce ou développés sur mesure.

B. Architecture métier C. Architecture des données/applications D. Architecture technologique Étape 1 : Sélectionner les modèles de référence, les points de vue et les outils Étape 2 : Développer la description de l'architecture de base

A. Vision de l'architecture • Modèle de haut niveau des éléments de base candidats

Modèle de haut niveau de blocs de construction existants, réutilisant les définitions du référentiel d'architecture (architecture repository) là où elles sont disponibles

•

Étape 3 : Développer la description de l’architecture cible

## Développer une vue des éléments de base requis via le
création de catalogues, matrices et schémas de l'architecture
## Documentez entièrement chaque élément de base
## Documenter la justification des décisions fondamentales dans
document d'architecture Identifier les blocs de construction concernés, en les comparant à une bibliothèque de blocs de construction au sein de l'architecture.
## Référentiel et réutilisation le cas échéant
Si nécessaire, définir de nouveaux éléments de base Sélectionner des normes pour chaque élément de base, en réutilisant autant que possible les modèles de référence sélectionnés dans le document du continuum d'architecture (architecture continuum), la correspondance finale des éléments de base avec le
## Paysage architectural
À partir des éléments de base sélectionnés, identifiez ceux qui pourraient être réutilisés et publiez-les en tant que normes ou modèles de référence via le référentiel d'architecture (architecture repository).

•

A.
##Architecture
##Vision
H.
##Architecture
## Changement
## Gestion

• •

B.
## Affaires
##Architecture

•

• •

C.
## Informations
## Systèmes
## Architectures

G.
## Implémentation
## Gouvernance

## Exigences
## Gestion

•

•

Étape 4 : Effectuer une analyse des écarts

F.
## Migration
## Planification

D.
## Technologie
##Architecture

## Identifier les éléments constitutifs reportés
identifier les éléments de base éliminés
## Identifier de nouveaux éléments de base
## Identifier les lacunes et déterminer l'approche de réalisation
(par exemple, à développer ou à acquérir)

• • Je • •

E.
## Opportunités
et
##Solutions

Étape 5 : Définir les composants de la feuille de route candidate Étape 6 : Résoudre les impacts dans le paysage architectural Étape 7 : Examen formel par les parties prenantes Étape 8 : Finaliser l'architecture Étape 9 : Créer le document de définition de l'architecture

E. Opportunités et solutions • Associer les lacunes des éléments constitutifs aux lots de travaux qui combleront les lacunes.

© Le Groupe Ouvert

Figure 5-1 Phases/étapes clés de l'ADM au cours desquelles les éléments de base sont développés/spécifiés

## Blocs de construction
