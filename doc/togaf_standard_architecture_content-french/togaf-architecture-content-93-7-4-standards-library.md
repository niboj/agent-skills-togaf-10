# 7.4 Bibliothèque de normes

## Bibliothèque de référence
## Dépôt d'architecture

© Le Groupe Ouvert

## Figure 7-2 Continuum d'architecture

Le continuum d'architecture (architecture continuum), comme le montre la figure 7-2, peut être considéré comme un système de classification de bibliothèque de référence. En tant que tel, il illustre comment les architectures de référence peuvent être organisées à travers une gamme allant des architectures de base aux architectures spécifiques à l'industrie, en passant par une architecture spécifique à l'organisation.

Les besoins et les exigences (requirements) de l'entreprise sont abordés dans une abstraction décroissante de gauche à droite. L'architecte trouvera généralement davantage d'éléments architecturaux réutilisables vers la gauche de la plage. Lorsqu'aucun élément n'est trouvé, les exigences (requirements) relatives aux éléments manquants sont transmises à gauche de la plage pour incorporation.

A travers cet exercice il est important de garder à l’esprit les notions de niveaux et de cloisons. À différents niveaux de granularité, il peut exister des matériaux de référence appropriés au niveau, et les partitions au sein du paysage architectural peuvent utiliser différents matériaux de référence (voir la norme TOGAF - Application de l'ADM).

## Bibliothèque de normes

## Aperçu

La bibliothèque de normes fournit une zone de stockage contenant un ensemble de spécifications auxquelles les architectures doivent se conformer. L'établissement d'une bibliothèque de normes fournit une base sans ambiguïté pour la gouvernance (governance) de l'architecture car :

■Les normes sont facilement accessibles aux projets et les obligations du projet peuvent donc être comprises et planifiées.

■Les normes sont énoncées de manière claire et sans ambiguïté, afin que leur conformité puisse être évaluée objectivement

![Image extraite page 110](../togaf_standard_architecture_content/images/image-007.png)

![Image extraite page 110](../togaf_standard_architecture_content/images/image-008.png)

## Dépôt d'architecture
## Bibliothèque de normes

## Types de normes

Les normes se répartissent généralement en trois classes :

■Obligations légales et réglementaires : ces normes sont imposées par la loi et une entreprise doit donc s'y conformer ou faire face à de graves conséquences.

■Normes industrielles : ces normes sont établies par des organismes industriels, tels que The Open Group, et sont ensuite sélectionnées par l'entreprise pour adoption.

Les normes industrielles offrent un potentiel d’interopération et de partage entre les entreprises, mais échappent également au contrôle de l’entreprise et doivent donc être activement surveillées.

■Normes organisationnelles : ces normes sont définies au sein de l'organisation et sont basées sur les aspirations de l'entreprise (par exemple, sélection d'applications standards pour prendre en charge la consolidation du portefeuille)

Les normes organisationnelles exigent des processus permettant les exemptions et l’évolution des normes.

## Cycle de vie des normes

Les normes n’existent généralement pas pour toujours. Les nouvelles normes sont identifiées et gérées via un processus de cycle de vie.

Généralement, les normes passent par les étapes suivantes :

■Norme proposée : une norme potentielle a été identifiée pour l'organisation, mais n'a pas encore été évaluée pour son adoption.

■Norme provisoire (également connue sous le nom de norme d'essai) : une norme provisoire a été identifiée comme une norme potentielle pour l'organisation, mais n'a pas été essayée et testée à un niveau où sa valeur est pleinement comprise

Les projets souhaitant adopter des normes provisoires peuvent le faire, mais dans des conditions pilotes spécifiques, afin que la viabilité de la norme puisse être examinée plus en détail.

■Standard (également connu sous le nom de norme active) : une norme définit une solution grand public qui doit généralement être utilisée comme approche de choix.

■Norme de suppression progressive (également connue sous le nom de norme obsolète) : une norme de suppression progressive approche la fin de son cycle de vie utile.

Les projets qui réutilisent des composants existants peuvent généralement continuer à utiliser les normes de suppression progressive. Le déploiement de nouvelles instances de la norme de suppression progressive est généralement découragé.

■Norme retirée (également connue sous le nom de norme obsolète) : une norme retirée n'est plus acceptée comme valide dans le paysage.

Dans la plupart des cas, des mesures correctives devraient être prises pour retirer la norme retirée du paysage. Les activités de modification sur une norme retirée ne doivent être acceptées que dans le cadre d'un plan global de déclassement.

Toutes les normes doivent être révisées périodiquement pour garantir qu’elles se situent à la bonne étape de leur cycle de vie. Dans le cadre de la gestion du cycle de vie des normes, l'impact d'un changement de statut du cycle de vie doit être pris en compte afin de comprendre l'impact paysager d'un changement de norme et de planifier des actions appropriées pour y répondre.

## Bibliothèque de normes
## Dépôt d'architecture

## Classification des normes dans la bibliothèque de normes

Les normes de la bibliothèque de normes sont classées en fonction des éléments constitutifs du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF. Chaque entité de métamodèle (metamodel) peut potentiellement être associée à des normes (par exemple, service métier, composant technologique).

Les normes peuvent concerner des éléments de base « approuvés » (par exemple, une liste de composants technologiques standards) ou peuvent spécifier l'utilisation appropriée d'un élément de base (par exemple, des scénarios dans lesquels l'infrastructure de messagerie est appropriée, des normes de communication d'application sont définies).

Au niveau supérieur, les normes sont classées selon les domaines de l'architecture TOGAF, comprenant les domaines suivants :

■Normes commerciales :

- Capacités commerciales partagées standard

- Définitions standard des rôles et des acteurs

- Normes de sécurité et de gouvernance (governance) de l'activité des entreprises

■Normes de données :

- Codage standard et valeurs pour les données

- Structures standards et pour tapis pour données

- Normes d'origine et de propriété des données

- Restrictions sur la réplication et l'accès

■Normes d'application :

- Applications standards/partagées prenant en charge des fonctions métier spécifiques

- Normes de communication et d'interopérabilité des applications

- Normes d'accès, de présentation et de style

■Normes technologiques ;

- Produits matériels standards

- Produits logiciels standards

- Normes pour le développement de logiciels
