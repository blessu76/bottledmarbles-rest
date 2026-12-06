---
title: Shaping the curve to level 300
summary: We kept the first 150 boards and tuned the next 150 using the length of the shortest solution.
date: 2026-12-06
time: 13:22
---
When we took the level list to 300, we kept the layouts of levels 1 through 150. For the next 150, we set a target move count for each board. More colors give you more to keep track of. The shortest solution gives us a second measure, even when two boards use the same number of colors.

To tune a candidate board, we swap two marbles in different bottles and run the solver again. We keep a swap if the new board is at least as close to the target. The later boards start with eight colors, then move to nine and ten.

We check averages in groups of ten. The shortest solutions average 26.3 moves in levels 151–160 and 35.7 in levels 291–300. Looking at groups lets us see the climb while leaving room for individual levels to vary.
