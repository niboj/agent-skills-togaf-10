# 3.4.1 Exemple de vues d'architecture et de points de vue d'architecture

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
