---
title: Cómo trazamos la curva hasta el nivel 300
summary: Conservamos los primeros 150 tableros y ajustamos los 150 siguientes según la longitud de la solución más corta.
copy_review: iris 2026-11-27
date: 2026-12-06
time: 13:22
---
Al ampliar la lista a 300 niveles, conservamos la disposición de los niveles 1 a 150. Para los 150 siguientes fijamos un objetivo de movimientos para cada tablero. Cuantos más colores hay, más cosas hay que seguir. La solución más corta nos da otra medida, incluso entre tableros con el mismo número de colores.

Para ajustar un tablero candidato, intercambiamos dos canicas de botellas distintas y volvemos a ejecutar el programa que lo resuelve. Conservamos el cambio si el nuevo tablero queda igual de cerca del objetivo o se acerca más. Los tableros de la segunda mitad empiezan con ocho colores y luego pasan a nueve y a diez.

Comprobamos los promedios en grupos de diez. Las soluciones más cortas tienen un promedio de 26,3 movimientos en los niveles 151–160 y de 35,7 en los niveles 291–300. Agruparlos nos permite ver la subida aunque los niveles individuales varíen.
