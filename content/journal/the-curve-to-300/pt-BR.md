---
title: Como ajustamos a curva até a fase 300
summary: Mantivemos os primeiros 150 tabuleiros e ajustamos os 150 seguintes pela quantidade de movimentos da solução mais curta.
copy_review: iris 2026-11-27
date: 2026-12-06
time: 13:22
---
Quando ampliamos a lista para 300 fases, mantivemos a disposição das fases 1 a 150. Nas 150 seguintes, definimos uma meta de movimentos para cada tabuleiro. Mais cores trazem mais coisas para acompanhar. Medir a solução mais curta ajuda a comparar até tabuleiros com a mesma quantidade de cores.

Para ajustar um tabuleiro candidato, trocamos duas bolinhas de garrafas diferentes e rodamos de novo o programa que resolve o quebra-cabeça. Mantemos a troca se o novo tabuleiro ficar tão perto da meta quanto o anterior ou ainda mais perto. Os tabuleiros da segunda metade começam com oito cores e passam a nove e depois a dez.

Conferimos as médias em grupos de dez. As soluções mais curtas têm em média 26,3 movimentos nas fases 151–160 e 35,7 nas fases 291–300. Olhar por grupos mostra como a curva sobe, mesmo com variações entre as fases.
