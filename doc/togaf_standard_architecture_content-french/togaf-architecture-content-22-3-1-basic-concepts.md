# 3.1 Concepts de base

Ce chapitre aborde les concepts entourant les artefacts (artifacts) d'architecture, puis décrit les artefacts (artifacts) qu'il est recommandé de créer pour chaque phase au sein d'ADM.

##Concepts de base

Les artefacts (artifacts) architecturaux sont créés afin de décrire un système, une solution ou un état de l'entreprise. Les concepts abordés dans cette section ont été adaptés de définitions plus formelles contenues dans les normes ISO/IEC/IEEE 42010 : 2011 et ISO/IEC/IEEE 15288 : 2015. Ils sont illustrés dans la Figure 3-1.

L'« environnement » d'un système est le contexte qui détermine le cadre et les circonstances de toutes les influences sur un système. L’environnement d’un système comprend les influences développementales, technologiques, commerciales, opérationnelles, organisationnelles, politiques, économiques, juridiques, réglementaires, écologiques et sociales.

Un « système » est une combinaison d'éléments en interaction organisés pour atteindre un ou plusieurs objectifs déclarés.

L'« architecture » d'un système est constituée des concepts ou propriétés fondamentaux d'un système dans son environnement, incarnés dans ses éléments, ses relations et dans les principes de sa conception et de son évolution.

Une « description architecturale » est un produit de travail utilisé pour exprimer une architecture ; une collection de vues et de modèles d'architecture qui documentent ensemble l'architecture.

Les « parties prenantes » sont des individus, des équipes, des organisations ou des catégories de ceux-ci, ayant un intérêt dans un système.

Les « préoccupations » sont des intérêts dans un système pertinents pour une ou plusieurs de ses parties prenantes. Les préoccupations peuvent porter sur n'importe quel aspect du fonctionnement, du développement ou de l'exploitation du système, y compris des considérations telles que les performances, la fiabilité, la sécurité, la distribution et l'évolutivité, et peuvent déterminer l'acceptabilité du système.

Une « vue architecturale » est une représentation d'un système du point de vue d'un ensemble de préoccupations connexes. Il se compose d'un ou plusieurs modèles d'architecture du système.

Un « modèle d'architecture » est une représentation d'un sujet d'intérêt. Un modèle fournit une représentation à plus petite échelle, simplifiée et/ou abstraite du sujet.

En capturant ou en représentant la conception d'une architecture système, l'architecte créera généralement un ou plusieurs modèles d'architecture, éventuellement en utilisant différents outils. Une vue d'architecture comprendra des parties sélectionnées d'un ou plusieurs modèles, choisies de manière à démontrer à une partie prenante ou à un groupe de parties prenantes particulier que leurs préoccupations sont prises en compte de manière adéquate dans la conception de l'architecture du système.

##Concepts de base
## Objets architecturaux

## Système-de-
## Intérêt

expositions

##Architecture



exprime

a des intérêts dans

1..*

##Architecture
## Description

identifie

## Partie prenante

1..*

1..*

a

1..*

1..*

## Préoccupation

1..*

1..*

cadres

1..*

1..*

1..*

1..*

##Architecture
## Point de vue

##Architecture
## Vue

gouverne



1..* 1..*

1..*

1..*

##Architecture
## Modèle

gouverne

## Type de modèle



1..*

## Figure 3-1 Concepts architecturaux de base

Un « point de vue architectural » est une spécification des conventions pour un type particulier de point de vue architectural. Cela peut également être appelé définition ou schéma pour ce type de vue architecturale. Il établit les conventions pour construire, interpréter et utiliser une vue architecturale pour répondre à une préoccupation spécifique (ou à un ensemble de préoccupations) concernant un système d'intérêt.

Un « Model Kind » établit des conventions pour un type de modélisation.

Un point de vue d'architecture fait référence à un ou plusieurs types de modèles ; une vue d'architecture intègre un ou plusieurs modèles.

Une « bibliothèque de points de vue » est une collection de spécifications de points de vue architecturaux contenues dans la partie Bibliothèque de référence du référentiel d'architecture (architecture repository).

■Une vue d'architecture est ce que vous voyez ; un point de vue architectural est l'endroit d'où vous regardez - le point de vue ou la perspective qui détermine ce que vous voyez

## Objets architecturaux
##Concepts de base

■Les points de vue architecturaux sont génériques et peuvent être stockés dans des bibliothèques pour être réutilisés ; une vue d'architecture est toujours spécifique à l'architecture pour laquelle elle est créée

■Chaque vue d'architecture est associée à un point de vue d'architecture qui la décrit, au moins implicitement.

ISO/IEC/IEEE 42010 : 2011 encourage les architectes à définir explicitement les points de vue de l'architecture. Faire cette distinction entre le contenu et le schéma d'une vue peut sembler au premier abord être une surcharge inutile, mais cela fournit un mécanisme permettant de réutiliser les points de vue de l'architecture dans différentes architectures.

En résumé, les vues d’architecture sont donc des représentations de l’architecture globale en termes significatifs pour les parties prenantes. Ils permettent à l'architecture d'être communiquée et comprise par les parties prenantes, afin qu'elles puissent vérifier que le système répondra à leurs préoccupations.

Les préoccupations sont souvent liées aux exigences (requirements). Une préoccupation peut être un type d’exigence (requirement) générale, telle que la disponibilité. Elle peut conduire à la définition de plusieurs exigences (requirements) particulières. Il peut s'agir d'un intérêt lié à un objectif d'une partie prenante. L'identification des préoccupations permet de garantir que les intérêts des parties prenantes sont pris en compte et que les exigences (requirements) sont identifiées. Associer les préoccupations aux types d'artefacts (artifacts) généraux aide les architectes à sélectionner et à développer des artefacts (artifacts) particuliers à présenter aux parties prenantes.

Exemple simple d'un point de vue architectural et d'une vue architecturale

Pour de nombreuses architectures, un point de vue architectural utile est celui des domaines métier, qui peut être illustré par un exemple tiré de The Open Group lui-même.

Le point de vue architecture est spécifié comme suit :

##Architecture
## Élément de point de vue
## Description
## Parties prenantes
Directoire, Directeur Général
## Préoccupations
Affichez les relations de haut niveau entre les sites géographiques et les fonctions commerciales aux États-Unis et au Royaume-Uni.
## Technique de modélisation
Diagramme de boîtes imbriquées. Boîtes extérieures = emplacements ; boîtes intérieures = fonctions commerciales. Sémantique de l'imbrication = fonctions exécutées dans les emplacements.

La vue architecturale correspondante de The Open Group (en 2017) est illustrée à la figure 3-2.

### Tableau 1 (page 43)

| Élément de point de vue architectural | Descriptif |
| --- | --- |
| Parties prenantes | Directoire, Directeur Général |
| Préoccupations | Affichez les relations de haut niveau entre les sites géographiques et les fonctions commerciales aux États-Unis et au Royaume-Uni. |
| Technique de modélisation | Diagramme de boîtes imbriquées. Boîtes extérieures = emplacements ; boîtes intérieures = fonctions commerciales. Sémantique de l'imbrication = fonctions exécutées dans les emplacements. |
