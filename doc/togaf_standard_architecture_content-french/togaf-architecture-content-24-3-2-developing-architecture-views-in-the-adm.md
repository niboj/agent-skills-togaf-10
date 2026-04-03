# 3.2 Développement de vues d'architecture dans l'ADM

##Concepts de base
## Objets architecturaux

Figure 3-2 Exemple de vue d'architecture - Les domaines métier du groupe ouvert

## Développement de vues d'architecture dans ADM

## Directives générales

Le choix des vues architecturales particulières à développer est l’une des décisions clés que l’architecte doit prendre.

L'architecte a la responsabilité de garantir l'exhaustivité (l'adéquation à l'usage) de l'architecture, en termes de réponse adéquate à toutes les préoccupations pertinentes de ses parties prenantes ; et l'intégrité de l'architecture, en termes de connexion de tous les différents points de vue les uns aux autres, de réconciliation de manière satisfaisante des préoccupations contradictoires des différentes parties prenantes et de démonstration des compromis effectués ce faisant (entre sécurité et performance, par exemple).

Le choix doit être limité par des considérations pratiques et par le principe d’adéquation à l’objectif (c’est-à-dire que l’architecture doit être développée uniquement jusqu’au point où elle est adaptée à l’objectif, et non réitérée à l’infini comme un exercice académique).

Comme expliqué dans la norme TOGAF - Méthode de développement d'architecture, le développement de vues d'architecture est un processus itératif. La progression typique va du métier à la technologie, en utilisant une technique telle que les scénarios commerciaux (voir le Guide de la série TOGAF® : Business

![Image extraite page 44](../togaf_standard_architecture_content/images/image-004.jpeg)

## Objets architecturaux
## Développement de vues d'architecture dans ADM

Scénarios ios) pour identifier correctement toutes les préoccupations pertinentes ; et depuis une vue d'ensemble de haut niveau jusqu'à des détails de niveau inférieur, en se référant continuellement aux préoccupations et aux exigences (requirements) des parties prenantes tout au long du processus.

De plus, chacune de ces progressions doit être réalisée pour deux environnements distincts : l'environnement existant (appelé référence dans l'ADM) et l'environnement cible. L'architecte doit développer des vues architecturales pertinentes de l'architecture de base et de l'architecture cible. Cela fournit le contexte de l'analyse des écarts à la fin des phases B, C et D de l'ADM, qui établit les éléments de l'architecture de base à reporter et les éléments à ajouter, supprimer ou remplacer.

L'ensemble de ce processus est expliqué dans la norme TOGAF - Techniques ADM.

## Processus de création de vues d'architecture

Comme mentionné ci-dessus, le cadre TOGAF encourage mais n'impose pas l'utilisation de la norme ISO/IEC/IEEE 42010 : 2011. La description suivante couvre donc à la fois la situation dans laquelle la norme ISO/IEC/IEEE 42010 : 2011 a été adoptée et celle où elle ne l'a pas été.

La norme ISO/IEC/IEEE 42010 : 2011 elle-même ne nécessite aucun processus spécifique pour développer des points de vue architecturaux ou créer des vues à partir de ceux-ci. Lorsque la norme ISO/IEC/IEEE 42010 : 2011 a été adoptée et est devenue une pratique bien établie au sein d'une organisation, il sera souvent possible de créer les vues requises pour une architecture particulière en suivant ces étapes :

1. Référez-vous à une bibliothèque existante de points de vue sur l'architecture

2. Sélectionnez les points de vue de l'architecture appropriés (en fonction des parties prenantes et des préoccupations
qui doivent être couverts par des vues)

3. Générez des vues du système en utilisant les points de vue d'architecture sélectionnés comme modèles

Cette approche devrait apporter les avantages suivants :

■Moins de travail pour les architectes (car les points de vue architecturaux sont déjà définis et donc les vues peuvent être créées plus rapidement)

■Meilleure lisibilité pour les parties prenantes (car les points de vue de l'architecture sont déjà familiers)

■Une plus grande confiance dans la validité des points de vue (car leurs points de vue sur l'architecture ont un historique connu)

Cependant, des situations peuvent toujours survenir dans lesquelles une vue d'architecture est nécessaire pour laquelle aucun point de vue d'architecture approprié n'a été prédéfini. Bien entendu, c'est également le cas lorsqu'une organisation n'a pas encore intégré la norme ISO/IEC/IEEE 42010 : 2011 dans sa pratique en matière d'architecture et établi une bibliothèque de points de vue sur l'architecture.

Dans chaque cas, l'architecte peut choisir de développer un nouveau point de vue architectural qui couvrira le besoin exceptionnel, puis de générer une vue architecturale à partir de celui-ci. (Il s'agit d'une pratique recommandée par ISO/IEC/IEEE 42010 : 2011.) Alternativement, une approche plus pragmatique peut être tout aussi efficace : l'architecte peut créer une vue d'architecture ad hoc pour un système spécifique et déterminer ultérieurement si une forme généralisée du point de vue d'architecture implicite doit être définie explicitement et enregistrée dans une bibliothèque, afin de pouvoir être réutilisée. (C’est une façon d’établir dans un premier temps une bibliothèque de points de vue sur l’architecture.)

Quel que soit le contexte, l'architecte doit être conscient que chaque vue architecturale a une
