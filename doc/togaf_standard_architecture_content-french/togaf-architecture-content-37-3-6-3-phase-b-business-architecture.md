# 3.6.3 Phase B : Architecture d'entreprise

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Carte des capacités commerciales

Un diagramme qui montre les capacités commerciales dont une entreprise a besoin pour atteindre ses objectifs.

## Carte de la chaîne de valeur

Un diagramme représentant un ensemble de bout en bout d'activités à valeur ajoutée qui créent un résultat global pour un client, une partie prenante ou un utilisateur final.

Phase B : Architecture d’entreprise

Ce qui suit décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase B (Architecture métier) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

Catalogue Organisation/Acteur

L'objectif du catalogue Organisation/Acteur est de capturer une liste définitive de tous les participants qui interagissent avec l'informatique, y compris les utilisateurs et les propriétaires de systèmes informatiques.

Le catalogue Organisation/Acteur peut être référencé lors de l’élaboration des exigences (requirements) afin de tester son exhaustivité.

Par exemple, l'exhaustivité des exigences (requirements) d'une application qui dessert les clients peut être testée en vérifiant exactement quels types de clients doivent être pris en charge et s'il existe des exigences (requirements) ou des restrictions particulières pour les types d'utilisateurs.

Le catalogue Organisation/Acteur contient les entités de métamodèle (metamodel) suivantes :

■Unité organisationnelle

■Acteur

■Emplacement (peut être inclus dans ce catalogue si un catalogue d'emplacement indépendant n'est pas maintenu)

Catalogue Pilote/But/Objectif

Le but du catalogue Pilotes/But/Objectifs est de fournir une référence inter-organisationnelle sur la manière dont une organisation répond à ses moteurs en termes pratiques à travers des buts, des objectifs et (éventuellement) des mesures.

La publication d'une répartition définitive des facteurs, buts et objectifs permet aux initiatives de changement au sein de l'entreprise d'identifier les synergies au sein de l'organisation (par exemple, plusieurs organisations tentant d'atteindre des objectifs similaires), ce qui permet à son tour d'identifier les parties prenantes et d'aligner ou de consolider les initiatives de changement associées.

Le catalogue Pilote/Goal/Objectif contient les entités de métamodèle (metamodel) suivantes :

■Unité organisationnelle

■ Chauffeur

■Objectif

■Objectif

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■Mesure (peut éventuellement être incluse)

## Catalogue de rôles

L'objectif du catalogue de rôles est de fournir une liste de tous les niveaux ou zones d'autorisation au sein d'une entreprise. Souvent, la sécurité ou le comportement des applications est défini par rapport à des concepts d'autorisation compris localement qui créent des conséquences complexes et inattendues lorsqu'ils sont combinés sur le bureau de l'utilisateur.

Si les rôles sont définis, compris et alignés dans les organisations et les applications, cela permet une expérience utilisateur plus transparente et des applications généralement plus sécurisées, car les administrateurs n'ont pas besoin de recourir à des solutions de contournement pour permettre aux utilisateurs d'effectuer leur travail.

En plus de prendre en charge la définition de la sécurité pour l'entreprise, le catalogue de rôles constitue également un élément clé pour identifier les impacts de la gestion des changements organisationnels, définir les fonctions professionnelles et exécuter la formation des utilisateurs finaux.

Comme chaque rôle implique l'accès à un certain nombre de fonctions commerciales, si l'une de ces fonctions commerciales est affectée, une gestion du changement sera nécessaire, les responsabilités organisationnelles devront peut-être être redéfinies et un recyclage peut être nécessaire.

Le catalogue de rôles contient les entités de métamodèle (metamodel) suivantes :

■Rôle

Catalogue de services/fonctions métiers

L'objectif du catalogue de services/fonctions métier est de fournir une décomposition fonctionnelle sous une forme qui peut être filtrée, signalée et interrogée, en complément des diagrammes graphiques de décomposition fonctionnelle.

Le catalogue de services/fonctions métier peut être utilisé pour identifier les capacités d'une organisation et pour comprendre le niveau de gouvernance (governance) appliqué aux fonctions d'une organisation. Cette décomposition fonctionnelle peut être utilisée pour identifier les nouvelles capacités requises pour prendre en charge le changement métier ou peut être utilisée pour déterminer la portée des initiatives de changement, des applications ou des composants technologiques.

Le catalogue de services/fonctions métier contient les entités de métamodèle (metamodel) suivantes :

■Unité organisationnelle

■Fonction commerciale

■Services aux entreprises

■Service d'application (peut éventuellement être inclus ici)

## Catalogue d'emplacement

Le catalogue d'emplacements fournit une liste de tous les emplacements où une entreprise mène des opérations commerciales ou héberge des actifs architecturalement pertinents, tels que des centres de données ou des équipements informatiques d'utilisateur final.

Le maintien d'une liste définitive d'emplacements permet aux initiatives de changement de définir rapidement une portée d'emplacement et de tester son exhaustivité lors de l'évaluation des paysages actuels ou des solutions cibles proposées. Par exemple, un projet de mise à niveau des systèmes d'exploitation de bureau devra identifier tous les emplacements où les systèmes d'exploitation de bureau sont déployés.

De même, lorsque de nouveaux systèmes sont mis en œuvre, un diagramme des emplacements est essentiel pour

## Objets architecturaux
## Artefacts architecturaux par phase ADM

développer des stratégies de déploiement appropriées qui comprennent à la fois l'emplacement des utilisateurs et des applications et identifier les problèmes liés à l'emplacement, tels que l'internationalisation, la localisation, les impacts du fuseau horaire sur la disponibilité, les impacts de la distance sur la latence, les impacts du réseau sur la bande passante et l'accès.

Le catalogue d'emplacements contient les entités de métamodèle (metamodel) suivantes :

■Emplacement

Processus/Événement/Contrôle/Catalogue de produits

Le catalogue Processus/Événement/Contrôle/Produit fournit une hiérarchie de processus, d'événements qui déclenchent des processus, de sorties de processus et de contrôles appliqués à l'exécution de processus. Ce catalogue fournit un complément à tous les diagrammes de flux de processus créés et permet à une entreprise de filtrer, de créer des rapports et d'interroger plusieurs organisations et processus afin d'identifier la portée, les points communs ou l'impact.

## Pour
Par exemple, le catalogue Processus/Événement/Contrôle/Produit permet à une entreprise de visualiser les relations entre les processus et les sous-processus afin d'identifier la chaîne complète des impacts résultant de la modification d'un processus de haut niveau.

Le catalogue Process/Event/Control/Product contient les entités de métamodèle (metamodel) suivantes :

■Processus

■Événement

■Contrôle

■Produit

Catalogue Contrat/Mesure

Le catalogue Contrats/Mesures fournit une liste de tous les contrats de services convenus et des mesures attachées à ces contrats. Il s'agit de la liste principale des niveaux de service convenus dans l'ensemble de l'entreprise.

Le catalogue Contrat/Mesure contient les entités de métamodèle (metamodel) suivantes :

■Services aux entreprises

■Service d'application (en option)

■Contrat

■Mesurer

## Catalogue de capacités commerciales

Une liste de capacités qu'une entreprise peut posséder pour atteindre des objectifs spécifiques.

## Catalogue de flux de valeur

Une liste d'ensembles de bout en bout d'activités à valeur ajoutée qui créent un résultat global pour un client, une partie prenante ou un utilisateur final.

## Artefacts architecturaux par phase ADM
## Objets architecturaux

## Catalogue des étapes de la chaîne de valeur

Une liste des collections de bout en bout des différentes étapes des activités à valeur ajoutée qui créent un résultat global pour le client, la partie prenante ou l'utilisateur final.

Le catalogue Value Stream Stages comprend les entités de métamodèle (metamodel) suivantes :

■Capacité commerciale

■flux de valeur (value streams)

## Catalogue de glossaires métier

Ce catalogue contient le nom et la description sans ambiguïté de tous les éléments contenus dans ou interagissant avec l'architecture d'entreprise.

Les informations facultatives pourraient inclure des synonymes d’entreprise d’éléments, des abréviations/acronymes et des relations avec d’autres éléments. Ce catalogue fournit la sémantique à utiliser par tous les analystes (par exemple, métier, information et système) pour leurs produits d'architecture, y compris les modèles d'information/données, et évolue tout au long de l'ADM.

## Matrice d'interaction commerciale

Le but de cette matrice est de décrire les interactions relationnelles entre les organisations et les fonctions commerciales au sein de l'entreprise.

Comprendre l'interaction commerciale d'une entreprise est important car cela permet de mettre en évidence la chaîne de valeur et les dépendances entre les organisations.

La matrice Interaction métier affiche les entités et relations de métamodèle (metamodel) suivantes :

■Organisation

■Fonction commerciale

■Services aux entreprises

■Business Service communique avec les relations de Business Service

■Business Service dépend des relations de Business Service

Matrice acteur/rôle

Le but de cette matrice est de montrer quels acteurs remplissent quels rôles, en soutenant la définition des exigences (requirements) en matière de sécurité et de compétences.

Comprendre les relations acteur-rôle est un outil clé pour la définition des besoins de formation, les paramètres de sécurité des utilisateurs et la gestion du changement organisationnel.

La matrice Acteur/Rôle affiche les entités et relations de métamodèle (metamodel) suivantes :

■Acteur

■Rôle

■L'acteur exécute les relations de rôle

## Objets architecturaux
## Artefacts architecturaux par phase ADM

Matrice de chaîne de valeur/capacité

Le but de cette matrice est de montrer les capacités requises pour prendre en charge chaque étape d'une chaîne de valeur.

Matrice de stratégie/capacité

Le but de cette matrice est de montrer les capacités requises pour soutenir des déclarations de stratégie spécifiques.

Matrice de capacité/organisation

Le but de cette matrice est de montrer les éléments d'organisation qui mettent en œuvre chaque capacité. La matrice Capacité/Organisation comprend les entités de métamodèle (metamodel) suivantes :

■Capacité commerciale

■flux de valeur (value streams)

■Unité organisationnelle

## Diagramme de l'empreinte commerciale

Un diagramme d'empreinte commerciale décrit les liens entre les objectifs commerciaux, les unités organisationnelles, les fonctions commerciales et les services, et mappe ces fonctions aux composants techniques fournissant la capacité requise.

Un diagramme Business Footprint fournit une traçabilité claire entre un composant technique et l'objectif commercial qu'il satisfait, tout en démontrant également l'appropriation des services identifiés.

Un diagramme d'empreinte commerciale démontre uniquement les faits clés liant les fonctions de l'unité organisationnelle à la fourniture de services et est utilisé comme plate-forme de communication pour les parties prenantes de niveau supérieur (CxO).

Diagramme de services/informations aux entreprises

Le diagramme Service métier/Informations montre les informations nécessaires pour prendre en charge un ou plusieurs services métier. Le diagramme Service métier/Informations montre quelles données sont consommées ou produites par un service métier et peut également montrer la source des informations.

Le diagramme Service Métier/Information montre une première représentation des informations présentes dans l'architecture et constitue donc une base d'élaboration et d'affinement au sein de la Phase C (Architecture des Données).

## Diagramme de décomposition fonctionnelle

Le but du diagramme de décomposition fonctionnelle est de montrer sur une seule page les capacités d'une organisation qui sont pertinentes pour la prise en compte d'une architecture. En examinant les capacités d’une organisation d’un point de vue fonctionnel, il est possible de développer rapidement des modèles de ce que fait l’organisation sans se laisser entraîner dans un long débat sur la manière dont l’organisation le fait.

Une fois qu'un diagramme de décomposition fonctionnelle de base a été développé, il devient possible de superposer des cartes thermiques sur ce diagramme pour montrer la portée et les décisions. Par exemple, les capacités à mettre en œuvre dans les différentes phases d'un programme de changement.

## Artefacts architecturaux par phase ADM
## Objets architecturaux

## Diagramme du cycle de vie du produit

Ce diagramme montre les transitions d'état possibles d'un produit commercial, depuis sa création ou sa réception jusqu'à sa vente, son élimination ou sa destruction.

Le produit peut être un produit de toute nature (physique, logiciel ou service).

Diagramme de but/objectif/service métier

Le but d’un diagramme But/Objectif/Service métier est de définir les manières dont un service métier contribue à la réalisation d’une vision ou d’une stratégie commerciale.

Les services métiers sont associés aux moteurs, buts, objectifs et mesures qu'ils prennent en charge, permettant à l'entreprise de comprendre quels services métiers contribuent à des aspects similaires de la performance commerciale. Le diagramme But/Objectif/Service métier fournit également des informations qualitatives sur ce qui constitue des performances élevées pour un service métier particulier.

## Diagramme de cas d'utilisation métier

Un diagramme de cas d'utilisation métier affiche les relations entre les consommateurs et les fournisseurs de services métier. Les services métiers sont consommés par des acteurs ou d'autres services métiers et le diagramme de cas d'utilisation métier apporte une richesse supplémentaire dans la description des capacités métiers en illustrant comment et quand ces capacités sont utilisées.

L'objectif du diagramme de cas d'utilisation métier est d'aider à décrire et à valider l'interaction entre les acteurs et leurs rôles dans les processus et les fonctions. Au fur et à mesure que l'architecture progresse, le cas d'utilisation peut évoluer du niveau métier pour inclure les détails des données, des applications et de la technologie. Les cas d'utilisation d'architecture commerciale peuvent également être réutilisés dans les travaux de conception de systèmes.

## Diagramme de décomposition de l'organisation

Un diagramme de décomposition organisationnelle décrit les liens entre l'acteur, les rôles et l'emplacement au sein d'un arbre organisationnel.

Une carte organisationnelle doit fournir une chaîne de commandement des propriétaires et des décideurs de l'organisation. Bien que le diagramme de décomposition de l'organisation n'ait pas pour but de lier l'objectif à l'organisation, il devrait être possible de relier intuitivement les objectifs aux parties prenantes à partir du diagramme de décomposition de l'organisation.

## Diagramme de flux de processus

L'objectif du diagramme de flux de processus est de décrire tous les modèles et mappages liés à l'entité du métamodèle (metamodel) de processus.

Les diagrammes de flux de processus montrent un flux séquentiel de contrôle entre les activités et peuvent utiliser des techniques de couloir pour représenter la propriété et la réalisation des étapes du processus. Par exemple, l'application qui prend en charge une étape de processus peut être affichée sous forme de couloir.

En plus d'afficher une séquence d'activités, les flux de processus peuvent également être utilisés pour détailler les contrôles qui s'appliquent à un processus, les événements qui déclenchent ou résultent de l'achèvement d'un processus, ainsi que les produits générés par l'exécution du processus.

Les diagrammes de flux de processus sont utiles pour élaborer l'architecture avec des spécialistes du sujet, car ils permettent au spécialiste de décrire « comment le travail est effectué » pour une fonction particulière. Grâce à ce processus, chaque étape du processus peut devenir une fonction plus fine et peut ensuite être élaborée à son tour comme un processus.
