# 3.6.4 Phase C : Architecture des données

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Diagramme d'événement commercial

L'objectif du diagramme d'événements métier est de décrire la relation entre les événements et le processus.

Certains événements - tels que l'arrivée de certaines informations (par exemple, le client soumet une commande client) ou un certain moment (par exemple, la fin du trimestre fiscal) - nécessitent que des travaux et certaines actions soient entrepris au sein de l'entreprise. Ceux-ci sont souvent appelés « événements commerciaux » ou simplement « événements » et sont considérés comme des déclencheurs d’un processus. Il est important de noter que l’événement doit déclencher un processus et générer une réponse ou un résultat commercial.

## Carte des capacités commerciales

Un diagramme qui montre les capacités commerciales dont une entreprise a besoin pour atteindre ses objectifs.

Les capacités métier peuvent être décomposées en sous-capacités.

## Carte de la chaîne de valeur

Un diagramme représentant un ensemble de bout en bout d'activités à valeur ajoutée qui créent un résultat global pour un client, une partie prenante ou un utilisateur final.

La cartographie de la chaîne de valeur comprend les entités de métamodèle (metamodel) suivantes :

■Capacité commerciale

■flux de valeur (value streams)

## Carte de l'organisation

Un diagramme montrant les relations entre les principales entités qui composent l'entreprise, ses partenaires et ses parties prenantes.

## Carte d'informations

Ensemble de concepts d’information et de leurs relations les uns avec les autres. Les concepts d’information reflètent en effet le vocabulaire des affaires ; par exemple, client, compte ou produit. La cartographie des informations dans l'architecture métier commence par la liste des éléments les plus importants pour l'entreprise ainsi que la manière dont ils sont décrits en termes commerciaux.

Phase C : Architecture des données

Ce qui suit décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase C (architecture de données) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

Catalogue d'entités de données/composants de données

Ce catalogue identifie et maintient une liste des données utilisées dans l'entreprise, reliant les entités de données aux composants de données montrant comment les entités de données sont structurées.

Son objectif est de :

■Identifier toutes les données utilisées dans l'entreprise

■Encourager une utilisation efficace des données

Le catalogue Entité de données/Composant de données contient les entités de métamodèle (metamodel) suivantes :

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■Entité de données

■Composant de données logiques

■Composant de données physiques

Matrice des entités de données/fonctions commerciales

L’objectif de la matrice Entité de données/Fonction commerciale est de décrire la relation entre les entités de données et les fonctions commerciales au sein de l’entreprise. Les fonctions métier sont prises en charge par des services métier avec des limites explicitement définies et seront prises en charge et réalisées par des processus métier. Le mappage de la relation Entité de Données-Fonction Métier permet d'effectuer les opérations suivantes :

■Attribuer la propriété des entités de données aux organisations

■ Comprendre les exigences (requirements) d'échange de données et d'informations des services métiers

■ Soutenir l'analyse des écarts et déterminer si des entités de données sont manquantes et doivent être créées

■ Définir l'application d'origine, l'application d'enregistrement et l'application de référence pour les entités de données

■Permettre le développement de programmes de gouvernance (governance) des données dans toute l'entreprise (établir un gestionnaire de données, développer des normes de données pertinentes pour la fonction commerciale, etc.)

La matrice Entité de données/Fonction métier affiche les entités et relations suivantes :

■Entité de données

■Fonction commerciale

■Relation de l'entité de données avec l'unité organisationnelle propriétaire

Application/Matrice de données

Le but de la matrice Application/Données est de décrire la relation entre les applications (c'est-à-dire les composants d'application) et les entités de données auxquelles elles accèdent et sont mises à jour.

Les applications créeront, liront, mettront à jour et supprimeront des entités de données spécifiques qui leur sont associées. Par exemple, une application de gestion de la relation client (CRM) créera, lira, mettra à jour et supprimera les informations sur l'entité client.

Les entités de données dans un environnement de package/services packagés peuvent être classées en données de base, données de référence, données transactionnelles, données de contenu et données historiques. Les applications qui fonctionnent sur les entités de données comprennent les applications transactionnelles, les applications de gestion de l'information et les applications d'entrepôt métier.

Le mappage de la relation Composant d'Application-Entité de Données est une étape importante car il permet d'effectuer les opérations suivantes :

■ Attribuer l'accès aux données à des applications spécifiques de l'organisation

■ Comprendre le degré de duplication des données au sein de différentes applications et l'ampleur du cycle de vie des données

■ Comprendre où les mêmes données sont mises à jour par différentes applications

## Objets architecturaux
## Artefacts architecturaux par phase ADM

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

La matrice Application/Données est un tableau bidimensionnel avec un composant d’application logique sur un axe et une entité de données sur l’autre axe.

## Diagramme de données conceptuelles

L'objectif principal du diagramme de données conceptuelles est de décrire les relations entre les entités de données critiques au sein de l'entreprise. Ce diagramme est développé pour répondre aux préoccupations des parties prenantes de l'entreprise.

Les techniques utilisées comprennent :

■Modèles de relations d'entité

■Diagrammes de classes UML simplifiés

## Diagramme de données logiques

L'objectif principal du diagramme de données logiques est de montrer des vues logiques des relations entre les entités de données critiques au sein de l'entreprise. Ce diagramme est développé pour répondre aux préoccupations de :

■Développeurs d'applications

■Concepteurs de bases de données

## Diagramme de diffusion des données

L'objectif du diagramme de diffusion des données est de montrer la relation entre l'entité de données, le service métier et les composants d'application. Le diagramme montre comment les entités logiques doivent être physiquement réalisées par les composants d'application. Cela permet de réaliser un dimensionnement efficace et d’affiner l’empreinte informatique. De plus, en attribuant une valeur commerciale aux données, il est possible d’obtenir une indication de la criticité commerciale des composants applicatifs.

De plus, le diagramme peut montrer la réplication des données et la propriété de l'application de la référence principale pour les données. Dans ce cas, il peut afficher deux copies et la relation maître-copie entre elles. Ce diagramme peut inclure des services ; c'est-à-dire que les services encapsulent les données et résident dans une application, ou les services qui résident sur une application et accèdent aux données encapsulées dans l'application.

## Diagramme de sécurité des données

Ce diagramme montre quelles données sont accessibles par quels rôles, unités d'organisation et applications. Il peut être représenté sous forme de diagramme ou présenté sous forme de matrice.

Son objectif est de :

■ Démontrer la conformité aux lois et réglementations sur la confidentialité des données

■Afficher les menaces de sécurité résultant de l'accès aux données

■Afficher quelles parties extérieures à l'organisation ont accès aux données

■Afficher les mesures de sécurité appliquées à l'accès aux données
