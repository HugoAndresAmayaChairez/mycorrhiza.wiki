# Commands and the showcase

*[Leer en español](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/Comandos-y-muestra)*

Operator commands (or a world with cheats on): plant a tree at any stage, grow one a step, plant a whole forest, find the nearest stand the mod adds to the world, and lay the whole mod out in front of you to look at and test it: chests with every item, every block on its own pad with a sign, every tree at every stage, and the birds.

## Syntax

They need operator permission (level 2, like /give) or a world with cheats. `/myco` is the same, shorter.

```
/mycorrhiza tree <especie> <etapa> [pos [variante]]
/mycorrhiza grow [pos]
/mycorrhiza forest <especie> <cuántos> [radio]
/mycorrhiza stand <nombre>
/mycorrhiza season [set <estación> [día] | day <día> | add <días> | pause | resume]
/mycorrhiza dimension hongos | invierno | volver
/mycorrhiza guia [todo | olvidar | fogata]
/mycorrhiza ajustes [<ajuste> [<valor>]]
/mycorrhiza compat
/mycorrhiza showcase [trees | blocks | items | birds | all | stop]
/mycorrhiza sap tree | fill | age …
/mycorrhiza mushrooms [soak <días>]
/mycorrhiza frogs
/mycorrhiza perf start [segundos] | stop | report
```

- `/mycorrhiza tree <especie> <etapa> [pos [variante]]`: plants a tree at the stage you say (4: an old giant; variant 1 makes the spruce a pine)
- `/mycorrhiza grow [pos]`: grows the tree there one step (a sprout, the trunk's base, its roots or a regrowing stump); with no position, the tree you look at, or the nearest within 8 blocks
- `/mycorrhiza forest <especie> <cuántos> [radio]`: plants a forest of that species around you
- `/mycorrhiza stand <nombre>`: tells where the nearest stand of that kind is
- `/mycorrhiza season [set <estación> [día] | day <día> | add <días> | pause | resume]`: tells the season and the day of the year, or changes them
- `/mycorrhiza dimension hongos | invierno | volver`: takes you to one of the lands, or back
- `/mycorrhiza guia [todo | olvidar | fogata]`: how many pages of the field guide you have; all of them, none, or the next campfire opens the portal again
- `/mycorrhiza ajustes [<ajuste> [<valor>]]`: shows the server's settings or changes one, like /gamerule
- `/mycorrhiza compat`: which known mods are installed and what Mycorrhiza does with each
- `/mycorrhiza showcase [trees | blocks | items | birds | all | stop]`: lays the whole mod out in front of you to look at and test *(for testing)*
- `/mycorrhiza sap tree | fill | age …`: what the tree there bleeds and its spiles (sap tree with no position: the one you look at) *(for testing)*
- `/mycorrhiza mushrooms [soak <días>]`: whether the mushrooms come out here with the rain of these days *(for testing)*
- `/mycorrhiza frogs`: whether the zone you stand in was looked at for frogs, and the frogs near *(for testing)*
- `/mycorrhiza perf start [segundos] | stop | report`: measures how long the mod takes on each thing *(for testing)*

**`/mycorrhiza showcase`** takes: `all`, `trees`, `blocks`, `items`, `plants`, `logs`, `woods`, `insects`, `habitats`, `birds`, `stop`.

**Species for `tree` and `forest`:** `oak`, `birch`, `spruce`, `pine`, `blue_stain_pine`, `acacia`, `cherry`, `dark_oak`, `red_poplar`, `orange_poplar`, `yellow_poplar`, `jungle`, `mangrove`, `cypress`, `willow`, `red_mushroom`, `brown_mushroom`, `azalea`, `cactus`, `barrel_cactus`, `sequoia`, `eucalyptus`, `rainbow_eucalyptus`, `mesquite`, `palo_verde`, `fever_tree`, `apple`, `cork_oak`, `purpleheart`, `guayacan`, `orange`, `lime`, `pale_oak`, `crimson_fungus`, `warped_fungus`, `giant_red_mushroom`, `giant_brown_mushroom`, `giant_indigo_milk_cap`, `giant_chanterelle`, `giant_caesars_mushroom`, `giant_shaggy_mane`, `palm`, `majagua`, `ebony`, `jacaranda`, `sumac`


*Every mechanic of this page is described in full in the [Spanish page](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/Comandos-y-muestra).*


## Local performance recording

The local host can use `/myco perf jfr 90` with commands enabled. Stop early with `/myco perf jfr stop`. The recording stays on your computer. Avoid running another JFR recording at the same time.
