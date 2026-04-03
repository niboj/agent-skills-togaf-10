# 3.4 Vues d'architecture et points de vue d'architecture

## Développement de vues d'architecture dans ADM
## Objets architecturaux

point de vue de l'architecture, au moins implicitement, et que définir le point de vue de l'architecture de manière systématique (comme le recommande la norme ISO/IEC/IEEE 42010 : 2011) aidera à évaluer son efficacité ; c'est-à-dire, le point de vue de l'architecture couvre-t-il les préoccupations pertinentes des parties prenantes ?

Vues, outils et langues

Le besoin de vues d'architecture et le processus de développement de celles-ci à la suite de l'ADM sont expliqués ci-dessus. Cette section décrit les relations entre les vues d'architecture, les outils utilisés pour les développer et les analyser, ainsi qu'un langage standard permettant l'interopérabilité entre les outils.

## Aperçu

Afin d'atteindre les objectifs d'exhaustivité et d'intégrité d'une architecture, les vues d'architecture sont généralement développées, visualisées, communiquées et gérées à l'aide d'un outil.

Dans l’état actuel du marché, différents outils doivent normalement être utilisés pour développer et analyser différentes vues de l’architecture. Il est hautement souhaitable qu'une description d'architecture (architecture description) soit codée dans un langage standard, pour permettre une approche standard de la description de la sémantique de l'architecture et de sa réutilisation entre différents outils.

Un point de vue d'architecture est également normalement développé, visualisé, communiqué et géré à l'aide d'un outil, et il est également hautement souhaitable que des points de vue d'architecture standard (c'est-à-dire des modèles ou des schémas) soient développés, afin que différents outils traitant des mêmes vues puissent interopérer, que les éléments fondamentaux d'une architecture puissent être réutilisés et que la description de l'architecture puisse être partagée entre les outils.

Les questions relatives à l'évaluation des outils pour le travail d'architecture sont discutées en détail dans la norme TOGAF - Méthode de développement d'architecture.

## Vues d'architecture et points de vue d'architecture

## Exemple de vues d'architecture et de points de vue d'architecture

Pour illustrer les concepts de vues architecturales et de points de vue architecturaux, prenons l'exemple d'un système aéroportuaire très simple avec deux parties prenantes différentes : le pilote et le contrôleur aérien.

Une vue d'architecture peut être développée à partir du point de vue architectural du pilote, qui répond aux préoccupations du pilote. De même, une autre vision de l'architecture peut être développée du point de vue de l'architecture du contrôleur aérien. Aucune des deux vues de l'architecture ne décrit complètement le système dans son intégralité, car le point de vue architectural de chaque partie prenante contraint (et réduit) la façon dont chacun perçoit le système dans son ensemble.

Le point de vue architectural du pilote comprend certaines préoccupations qui ne sont pas pertinentes pour le contrôleur, telles que les passagers et le carburant, tandis que le point de vue architectural du contrôleur comprend certaines préoccupations non pertinentes pour le pilote, comme les autres avions.
## Il y a aussi
des éléments partagés entre les deux points de vue de l'architecture, tels que le modèle de communication entre le pilote et le contrôleur, et les informations vitales sur l'avion lui-même.

Un point de vue architectural est un modèle (ou une description) des informations contenues dans une vue. Dans

## Objets architecturaux
## Vues d'architecture et points de vue d'architecture

Dans notre exemple, un point de vue de l'architecture est la description de la façon dont le pilote voit le système, et l'autre point de vue de l'architecture est la façon dont le contrôleur voit le système.

Les pilotes décrivent le système de leur point de vue, en utilisant un modèle de leur position et de leur vecteur vers ou loin de la piste. Tous les pilotes utilisent ce modèle, et celui-ci utilise un langage spécifique qui est utilisé pour capturer les informations et alimenter le modèle.

Les contrôleurs décrivent le système différemment, en utilisant un modèle de l'espace aérien ainsi que les emplacements et les vecteurs des aéronefs dans l'espace aérien. Encore une fois, tous les contrôleurs utilisent un langage commun dérivé du modèle commun afin de capturer et de communiquer des informations pertinentes pour leur point de vue architectural.

Heureusement, lorsque les contrôleurs discutent avec les pilotes, ils utilisent un langage de communication commun. (En d’autres termes, les modèles représentant leurs points de vue architecturaux individuels se croisent partiellement.) Une partie de ce langage commun concerne la localisation et les vecteurs des aéronefs et est essentielle à la sécurité.

Ainsi, chaque point de vue architectural est essentiellement un modèle abstrait de la façon dont toutes les parties prenantes d’un type particulier – tous les pilotes ou tous les contrôleurs – perçoivent le système aéroportuaire.

Des outils existent pour aider les acteurs, notamment lorsqu'ils interagissent avec des modèles complexes tels que le modèle d'un espace aérien ou le modèle de vol aérien.

L'interface avec l'utilisateur humain d'un outil est généralement proche du modèle et du langage associés au point de vue de l'architecture. Les outils uniques du pilote sont les indicateurs de carburant, d’altitude, de vitesse et de localisation. L'outil principal du contrôleur est le radar. L'outil commun est une radio.

Pour résumer l'exemple ci-dessus, nous pouvons voir qu'une vue architecturale peut sous-définir le système du point de vue de la partie prenante, comme le pilote par rapport au contrôleur. Ce sous-ensemble peut être décrit par un modèle abstrait appelé point de vue architectural, tel qu'un modèle de vol aérien par rapport à un modèle d'espace aérien. Cette description de la vue architecture est documentée dans un langage partiellement spécialisé, tel que « langage pilote » versus « langage contrôleur ». Des outils sont utilisés pour assister les parties prenantes, et ils s'interfacent les uns avec les autres en termes de langage dérivé du point de vue de l'architecture (« langage-pilote » versus « langage-contrôleur »).

Lorsque les acteurs utilisent des outils communs, comme le contact radio entre pilote et contrôleur, un langage commun est essentiel.

## Vues d'architecture et points de vue d'architecture dans l'architecture d'entreprise

Mappons maintenant cet exemple à l’architecture d’entreprise. Considérons deux parties prenantes dans un nouveau petit système informatique : les utilisateurs et les développeurs.

Les utilisateurs du système ont un point de vue architectural qui reflète leurs préoccupations lorsqu'ils interagissent avec le système, et les développeurs du système ont un point de vue architectural différent. Il est peu probable que les vues d'architecture développées pour répondre à l'un ou l'autre des deux points de vue de l'architecture décrivent de manière exhaustive l'ensemble du système, car chaque perspective réduit la façon dont chacun voit le système.

Le point de vue de l'architecture de l'utilisateur comprend toutes les manières dont l'utilisateur interagit avec le système, sans voir aucun détail tel que les applications ou les systèmes de gestion de bases de données (SGBD).

Le point de vue de l'architecture du développeur est celui de la productivité et des outils, et n'inclut pas des éléments tels que les données réelles en direct et les connexions avec les consommateurs.

Cependant, certaines choses sont partagées, comme les descriptions des processus qui sont
