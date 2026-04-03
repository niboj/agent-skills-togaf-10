# 5.3.1 Principes de base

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
