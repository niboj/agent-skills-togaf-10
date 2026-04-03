# 3.6.6 Phase D : Architecture technologique

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Schéma de génie logiciel

Le diagramme de génie logiciel divise les applications en packages, modules, services et opérations du point de vue du développement.

Il permet une analyse d’impact plus détaillée lors de la planification des étapes de migration et de l’analyse des opportunités et des solutions.

Il est idéal pour les équipes de développement d'applications et les équipes de gestion d'applications lorsqu'elles gèrent des environnements de développement complexes.

## Diagramme de migration d'applications

Le diagramme de migration d'application identifie la migration d'application de la ligne de base vers les composants d'application cible. Il permet une estimation plus précise des coûts de migration en montrant précisément quelles applications et interfaces doivent être cartographiées entre les étapes de migration.

Il identifierait les applications temporaires, les zones de préparation et l'infrastructure requise pour prendre en charge les migrations (par exemple, environnements d'exécution parallèle, etc.).

## Diagramme de distribution de logiciels

Le diagramme de distribution de logiciels montre comment les logiciels d'application sont structurés et distribués dans l'ensemble du parc. Il est utile dans les projets de mise à niveau de systèmes ou de consolidation d’applications.

Ce diagramme montre comment les applications physiques sont réparties sur la technologie physique et l'emplacement de cette technologie.

Cela permet d'avoir une vision claire de la façon dont le logiciel est hébergé, mais permet également au personnel des opérations gérées de comprendre comment ce logiciel d'application est maintenu une fois installé.

Phase D : Architecture technologique

La section suivante décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase D (Architecture technologique) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

## Catalogue des normes technologiques

Le catalogue des normes technologiques documente les normes convenues pour la technologie dans l'ensemble de l'entreprise, couvrant les technologies et les versions, les cycles de vie technologiques et les cycles d'actualisation de la technologie.

Selon l'organisation, cela peut également inclure des informations sur les normes spécifiques à l'emplacement ou au domaine d'activité.

Ce catalogue fournit un aperçu des technologies standard d'entreprise qui sont ou peuvent être déployées et permet également d'identifier les écarts au sein de l'entreprise.

Le catalogue Technology Standards contient les entités de métamodèle (metamodel) suivantes :

■Service technologique

■ Composant technologique logique

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■Composante de technologie physique

Si des normes technologiques sont actuellement en place, appliquez-les au catalogue du portefeuille technologique pour obtenir une vue de base de la conformité aux normes technologiques.

## Catalogue du portefeuille technologique

L'objectif de ce catalogue est d'identifier et de maintenir une liste de toutes les technologies utilisées dans l'entreprise, y compris le matériel, les logiciels d'infrastructure et les logiciels d'application. Un portefeuille technologique convenu prend en charge la gestion du cycle de vie des produits et versions technologiques et constitue également la base de la définition des normes technologiques.

Le catalogue du portefeuille technologique fournit une base sur laquelle baser les matrices et diagrammes restants. C'est généralement le point de départ de la phase d'architecture technologique.

Les registres et référentiels technologiques contribuent également à ce catalogue du point de vue de la référence et de la cible.

Les technologies du catalogue doivent être classées par rapport à la taxonomie définie utilisée dans l'entreprise, telle que le TOGAF TRM - voir le Guide de la série TOGAF® : Le modèle de référence technique (TRM) TOGAF® - adapté si nécessaire pour s'adapter à la classification des produits technologiques utilisés.

Le catalogue du portefeuille technologique contient les entités de métamodèle (metamodel) suivantes :

■Service technologique

■ Composant technologique logique

■Composante de technologie physique

Matrice des applications/technologies

La matrice Application/Technologie documente la cartographie des applications par rapport à la plate-forme technologique.

Cette matrice doit être alignée et compléter un ou plusieurs diagrammes de décomposition de plate-forme.

La matrice Application/Technologie montre :

■Composants d'application logiques/physiques

■Services, composants technologiques logiques et composants technologiques physiques

■Le composant technologique physique réalise les relations entre les composants d'application physique

## Diagramme des environnements et des emplacements

Le diagramme Environnements et emplacements décrit quels emplacements hébergent quelles applications, identifie quelles technologies et/ou applications sont utilisées à quels emplacements, et enfin identifie les emplacements à partir desquels les utilisateurs professionnels interagissent généralement avec les applications.

Ce diagramme doit également montrer l'existence et l'emplacement des différents environnements de déploiement, y compris les environnements de non-production, tels que le développement et la pré-production.

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Diagramme de décomposition de la plate-forme

Le diagramme de décomposition de la plate-forme décrit la plate-forme technologique qui prend en charge les opérations de l'architecture des systèmes d'information. Le diagramme couvre tous les aspects de la plate-forme d'infrastructure et donne un aperçu de la plate-forme technologique de l'entreprise. Le diagramme peut être étendu pour mapper la plate-forme technologique aux composants d'application appropriés dans un domaine fonctionnel ou de processus spécifique. Ce diagramme peut montrer des détails de spécifications, tels que les versions du produit, le nombre de processeurs, etc. ou peut simplement être un « graphique visuel » informel fournissant un aperçu de l'environnement technique.

Le diagramme doit montrer clairement les applications d'entreprise. La plate-forme technologique pour chaque domaine d'application peut en outre être décomposée comme suit :

■Matériel :

- Composants technologiques logiques (avec attributs)

- Composants technologiques physiques (avec attributs)

■Logiciel :

- Composants technologiques logiques (avec attributs)

- Composants technologiques physiques (avec attributs)

En fonction de la portée du travail sur l'architecture d'entreprise, des informations technologiques multiplateformes supplémentaires (par exemple, les communications, les télécommunications et les informations vidéo) peuvent être traitées.

## Diagramme de traitement

Le diagramme de traitement se concentre sur les unités de code/configuration déployables et sur la manière dont celles-ci sont déployées sur la plate-forme technologique. Une unité de déploiement représente le regroupement de fonctionnalités métier, de services ou de composants d'application. Le diagramme de traitement aborde les éléments suivants :

■Quel ensemble de composants d'application doit être regroupé pour former une unité de déploiement

■Comment une unité de déploiement se connecte/interagit avec une autre (LAN, WAN et protocoles applicables)

■Comment la configuration des applications et les modèles d'utilisation génèrent des exigences (requirements) de charge ou de capacité pour différents composants technologiques

L'organisation et le regroupement des unités de déploiement dépendent des problèmes de séparation des couches de présentation, de logique métier et de stockage de données, ainsi que des exigences (requirements) de niveau de service des composants. Par exemple, l'unité de déploiement de la couche de présentation est regroupée selon les éléments suivants :

■ Composants d'application qui fournissent une interface utilisateur ou des fonctions d'accès utilisateur

■Composants d'application différenciés par emplacement et rôles d'utilisateur

Il existe plusieurs considérations pour déterminer la manière dont les composants d’application sont regroupés. Chaque unité de déploiement est composée de sous-unités, telles que :

■Installation : partie qui contient le code exécutable ou la configuration du package (dans le cas des packages)

■Exécution : composant d'application avec son état associé au moment de l'exécution

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■Persistance : données qui représentent l'état persistant du composant d'application

Enfin, ces unités de déploiement sont déployées sur des composants technologiques dédiés ou partagés (poste de travail, serveur web, serveur d'applications ou serveur de base de données, etc.). Il est important de noter que le traitement technologique peut influencer et avoir des implications sur la définition et la granularité des services.

Schéma informatique/matériel en réseau

En commençant par la transformation des mainframes en systèmes client-serveur et plus tard avec l’avènement du commerce électronique et du J2EE, les grandes entreprises se sont principalement tournées vers un environnement informatique distribué fortement basé sur le réseau, avec des pare-feux et des zones démilitarisées. Actuellement, la plupart des applications disposent d'une interface Web et, en examinant l'architecture de déploiement de ces applications, il est très courant de trouver trois couches distinctes dans le paysage réseau : à savoir une couche de présentation Web, une couche de logique métier ou d'application et une couche de stockage de données back-end. Il est courant que les applications soient déployées et hébergées dans un environnement d'infrastructure partagé et commun.

Il devient donc extrêmement critique de documenter le mappage entre les applications logiques et les composants technologiques (par exemple, le serveur) qui prennent en charge l'application à la fois dans les environnements de développement et de production. L'objectif de ce diagramme est de montrer la vue logique « tel que déployé » des composants d'application logiques dans un environnement informatique de réseau distribué. Le diagramme est utile pour les raisons suivantes :

■Permettre de comprendre quelle application est déployée à quel endroit dans l'environnement informatique en réseau distribué

■Établir l'autorisation, la sécurité et l'accès à ces composants technologiques

■ Comprendre l'architecture technologique qui prend en charge les applications lors de la résolution des problèmes et du dépannage.

■ Isoler les problèmes de performances rencontrés par les applications, déterminer s'ils sont liés au code de l'application ou à la plate-forme technologique, et effectuer la mise à niveau nécessaire vers des composants technologiques physiques spécifiques

■Identifier les domaines d'optimisation au fur et à mesure que de nouvelles technologies sont disponibles, ce qui permettra à terme de réduire les coûts.

■Permettre l'audit des applications/technologies et prouver la conformité aux normes technologiques de l'entreprise

■ Servir d'outil important pour introduire des changements dans l'architecture technologique, soutenant ainsi une gestion efficace du changement.

■Établir la traçabilité et modifier l'adresse du point final de l'application tout en déplaçant l'application d'un environnement partagé vers un environnement dédié ou vice versa

La portée du diagramme peut être définie de manière appropriée pour couvrir une application spécifique, une fonction métier ou l'ensemble de l'entreprise. S’il est choisi pour être développé au niveau de l’entreprise, le paysage informatique en réseau peut également être décrit d’une manière indépendante des applications.
