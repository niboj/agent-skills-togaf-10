# 3.6.5 Phase C : Architecture des applications

## Artefacts architecturaux par phase ADM
## Objets architecturaux

## Diagramme de migration de données

Ce diagramme montre comment les données sont extraites de la ligne de base ou des emplacements sources et chargées dans les emplacements cibles. Il peut montrer où les données sont transformées et/ou nettoyées en cours de route. Dans la phase C de l’ADM, le diagramme sera probablement présenté à un niveau général. Plus tard, il peut être élaboré pour montrer quels éléments de données sources correspondent à quels éléments de données cibles.

## Diagramme du cycle de vie des données

Le diagramme du cycle de vie des données est un élément essentiel de la gestion des données métier tout au long de leur cycle de vie, depuis la conception jusqu'à leur élimination dans les contraintes du processus métier.

Les données sont considérées comme une entité à part entière, découplée des processus et activités métiers. Chaque changement d'état est représenté sur le diagramme qui peut inclure l'événement ou les règles qui déclenchent ce changement d'état.

La séparation des données du processus permet d'identifier les exigences (requirements) communes en matière de données, ce qui permet de réaliser plus efficacement le partage des ressources.

Phase C : Architecture des applications

Ce qui suit décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase C (architecture d'application) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

## Catalogue du portefeuille d'applications

Le but de ce catalogue est d'identifier et de maintenir une liste de toutes les applications de l'entreprise. Cette liste aide à définir la portée horizontale des initiatives de changement qui peuvent avoir un impact sur des types particuliers d'applications. Un portefeuille d'applications convenu permet de définir et de régir un ensemble standard d'applications.

Le catalogue Application Por tfolio fournit une base sur laquelle baser les matrices et diagrammes restants. C'est généralement le point de départ de la phase d'architecture d'application.

Le catalogue du portefeuille d'applications contient les entités de métamodèle (metamodel) suivantes :

■Service d'applications

■Composant d'application logique

■Composant d'application physique

## Catalogue d'interfaces

L'objectif du catalogue d'interfaces est de définir et de documenter les interfaces entre les applications afin de permettre de définir le plus tôt possible les dépendances globales entre les applications.

Les applications créeront, liront, mettront à jour et supprimeront des données dans d'autres applications ; ceci sera réalisé par une sorte d'interface, que ce soit via un fichier batch chargé périodiquement, une connexion directe à la base de données d'une autre application, ou via une forme d'API ou de service Web.

Le mappage de la relation entité Composant d'Application-Composant d'Application est une étape importante car il permet d'effectuer les opérations suivantes :

## Objets architecturaux
## Artefacts architecturaux par phase ADM

■Comprendre le degré d'interaction entre les applications, en identifiant celles qui sont centrales en termes de dépendances avec d'autres applications

■Comprendre le nombre et les types d'interfaces entre les applications

■Comprendre le degré de duplication des interfaces entre applications

■Identifier le potentiel de simplification des interfaces lors de la prise en compte de l'application cible
## Portefeuille

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

Le catalogue d'interface contient les entités de métamodèle (metamodel) suivantes :

■Composant d'application logique

■Composant d'application physique

■L'application communique avec la relation d'application

Matrice application/organisation

Le but de cette matrice est de décrire la relation entre les applications et les unités organisationnelles au sein de l'entreprise.

Les opérations commerciales sont exécutées par des unités organisationnelles. Certaines des opérations et services exécutés par ces unités organisationnelles seront pris en charge par des applications. Le mappage de la relation Composant Applicatif-Unité Organisationnelle est une étape importante car il permet d'effectuer les opérations suivantes :

■ Attribuer l'utilisation des applications aux unités d'organisation qui effectuent des opérations commerciales.

■ Comprendre les exigences (requirements) de support applicatif des services et processus métier exécutés par une unité organisationnelle

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

■Définir l'ensemble d'applications utilisé par une unité d'organisation particulière

La matrice Application/Organisation est un tableau bidimensionnel avec le composant d’application logique/physique sur un axe et l’unité d’organisation sur l’autre axe.

La relation entre ces deux entités est un composite d'un certain nombre de relations de métamodèle (metamodel) qui doivent être validées :

■Services propres aux unités organisationnelles

■Les acteurs appartenant aux unités organisationnelles utilisent les services

■Les services sont réalisés par des composants d'application logiques/physiques

## Artefacts architecturaux par phase ADM
## Objets architecturaux

Matrice rôle/application

L'objectif de la matrice Rôle/Application est de décrire la relation entre les applications et les rôles métier qui les utilisent au sein de l'entreprise.

Les personnes dans une organisation interagissent avec les applications. Au cours de cette interaction, ces personnes assument un rôle spécifique pour accomplir une tâche ; par exemple, acheteur de produits.

Le mappage de la relation Composant d'Application-Rôle est une étape importante car il permet d'effectuer les opérations suivantes :

■ Attribuer l'utilisation des applications aux rôles spécifiques de l'organisation

■ Comprendre les exigences (requirements) de sécurité des applications des services et processus métier prenant en charge la fonction, et vérifier qu'elles sont conformes à la politique actuelle.

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

■Définir l'ensemble d'applications utilisé par un rôle métier particulier ; essentiel dans toute évolution vers l’informatique basée sur les rôles

La matrice Rôle/Application est un tableau bidimensionnel avec le composant d'application logique sur un axe et le rôle sur l'autre axe.

Matrice application/fonction

L'objectif de la matrice Application/Fonction est de décrire la relation entre les applications et les fonctions métier au sein de l'entreprise.

Les fonctions commerciales sont exécutées par des unités organisationnelles. Certaines fonctions et services commerciaux seront pris en charge par des applications. Le mappage de la relation Composant Applicatif-Fonction est une étape importante car il permet d'effectuer les opérations suivantes :

■ Attribuer l'utilisation des applications aux fonctions métier qu'elles prennent en charge

■Comprendre les exigences (requirements) de support applicatif des services et processus métier exécutés

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

■Définir l'ensemble d'applications utilisé par une fonction métier particulière

La matrice Application/Fonction est un tableau bidimensionnel avec le composant d’application logique sur un axe et la fonction sur l’autre axe.

La relation entre ces deux entités est un composite d'un certain nombre de relations de métamodèle (metamodel) qui doivent être validées :

■La fonction est délimitée par Service

■Les services sont réalisés par des composants d'application logiques/physiques

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Matrice d'interaction avec les applications

L'objectif de la matrice d'interaction avec les applications est de décrire les relations de communication entre les applications.

La cartographie des interactions applicatives montre sous forme matricielle l'équivalent du Catalogue d'Interfaces ou d'un diagramme de Communication d'Application.

La matrice d'interaction avec l'application est un tableau bidimensionnel avec le service d'application, le composant d'application logique et le composant d'application physique sur les lignes et les colonnes du tableau.

Les relations décrites par cette matrice comprennent :

■Application Service consomme Application Service

■Le composant d'application logique communique avec le composant d'application logique

■Le composant d'application physique communique avec le composant d'application physique

## Schéma de communication des applications

L’objectif du diagramme de communication d’application est de décrire tous les modèles et mappages liés à la communication entre les applications dans l’entité métamodèle (metamodel).

Il montre les composants de l'application et les interfaces entre les composants.
## Les interfaces peuvent être
associés aux entités de données, le cas échéant. Les applications peuvent être associées à des services commerciaux, le cas échéant.
## La communication doit être logique et ne doit montrer que
technologie intermédiaire lorsqu’elle est pertinente sur le plan architectural.

## Diagramme d'emplacement de l'application et de l'utilisateur

Le diagramme Application et emplacement de l’utilisateur montre la répartition géographique des applications. Il peut être utilisé pour montrer où les applications sont utilisées par l'utilisateur final ; la distribution de l'endroit où l'application hôte est exécutée et/ou livrée dans des scénarios de client léger ; la répartition des endroits où les applications sont développées, testées et publiées ; etc

L’analyse peut révéler des opportunités de rationalisation, ainsi que des duplications et/ou des lacunes.

L'objectif de ce diagramme est de décrire clairement les emplacements commerciaux à partir desquels les utilisateurs professionnels interagissent généralement avec les applications, mais également l'emplacement d'hébergement de l'infrastructure applicative.

Le schéma permet :

■Identification du nombre d'instances de package nécessaires pour prendre en charge suffisamment la population d'utilisateurs qui peut être répartie géographiquement

■Estimation du nombre et du type de licences utilisateurs du package ou autre logiciel

■Estimation du niveau de support nécessaire aux utilisateurs et de la localisation du centre de support

■Sélection des outils de gestion du système, de la structure et du système de gestion requis pour prendre en charge les utilisateurs/clients/partenaires de l'entreprise à la fois localement et à distance.

■Une planification appropriée des composantes technologiques de l'entreprise, à savoir le dimensionnement des serveurs et la bande passante du réseau, etc.

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■ Considérations relatives aux performances lors de la mise en œuvre de solutions d'architecture d'application et technologique

Les utilisateurs interagissent généralement avec les applications de diverses manières ; par exemple :

■Pour soutenir les opérations de l'entreprise au quotidien

■Participer à l'exécution d'un processus métier

■Pour accéder à l'information (recherche, lecture)

■Pour développer l'application

■Pour administrer et maintenir l'application

## Diagramme de cas d'utilisation de l'application

Un diagramme de cas d'utilisation d'application affiche les relations entre les consommateurs et les fournisseurs de services d'application. Les services d'application sont consommés par des acteurs ou d'autres services d'application et le diagramme de cas d'utilisation de l'application fournit une richesse supplémentaire dans la description des fonctionnalités de l'application en illustrant comment et quand cette fonctionnalité est utilisée.

L'objectif du diagramme de cas d'utilisation d'application est d'aider à décrire et à valider l'interaction entre les acteurs et leurs rôles avec les applications. Au fur et à mesure que l’architecture progresse, le cas d’utilisation peut évoluer des informations fonctionnelles pour inclure des détails de réalisation technique.

Les cas d'utilisation d'applications peuvent également être réutilisés dans des travaux de conception de systèmes plus détaillés.

## Diagramme de gérabilité d'entreprise

Le diagramme Enterprise Manageability montre comment une ou plusieurs applications interagissent avec les composants applicatifs et technologiques qui prennent en charge la gestion opérationnelle d'une solution.

Ce diagramme est en réalité un filtre sur le diagramme de communication d'application, spécifiquement pour les logiciels de gestion d'entreprise.

L'analyse peut révéler des doublons, des lacunes et des opportunités dans le fonctionnement de la gestion des services informatiques d'une organisation.

Diagramme de réalisation de processus/application

L'objectif du diagramme Processus/Réalisation d'application est de décrire clairement la séquence d'événements lorsque plusieurs applications sont impliquées dans l'exécution d'un processus métier.

Il améliore le diagramme de communication d'application en l'augmentant avec toutes les contraintes de séquençage et les points de transfert entre le traitement par lots et en temps réel.

Il permettrait d'identifier les séquences complexes qui pourraient être simplifiées et d'identifier les points de rationalisation possibles dans l'architecture afin de fournir des informations plus opportunes aux utilisateurs professionnels. Il peut également identifier des améliorations de l'efficacité des processus susceptibles de réduire le trafic d'interaction entre les applications.
