# 3.1.1 Exemple simple d'un point de vue architectural et d'une vue architecturale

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
