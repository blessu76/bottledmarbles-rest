---
title: Dessiner la courbe jusqu’au niveau 300
summary: Nous avons gardé les 150 premiers plateaux et ajusté les 150 suivants d’après la longueur de leur solution la plus courte.
copy_review: iris 2026-11-27
date: 2026-12-06
time: 13:22
---
En portant la liste à 300 niveaux, nous avons conservé la disposition des niveaux 1 à 150. Pour chacun des 150 suivants, nous avons fixé un nombre de coups à viser. Chaque couleur supplémentaire ajoute un élément à surveiller. La solution la plus courte nous donne un autre repère pour comparer des plateaux qui ont autant de couleurs.

Pour ajuster un plateau candidat, nous échangeons deux billes de bouteilles différentes et relançons le programme qui résout le puzzle. Nous gardons l’échange si le nouveau plateau reste au moins aussi proche de l’objectif. Dans la seconde moitié, on commence avec huit couleurs, puis on passe à neuf et à dix.

Nous vérifions les moyennes par groupes de dix. Les solutions les plus courtes font en moyenne 26,3 coups aux niveaux 151 à 160, puis 35,7 aux niveaux 291 à 300. Le regroupement permet de voir la progression malgré les variations d’un niveau à l’autre.
