# Comandos y la muestra

*[Read in English](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/EN-Commands-and-Showcase)*

Comandos para operadores (o un mundo con trucos): plantar un árbol en la etapa que quieras, hacer crecer uno, sembrar un bosque, encontrar la arboleda más cercana y tender todo el mod frente a ti para verlo y probarlo.

## Comandos: /mycorrhiza y la muestra

Comandos de operador: `/mycorrhiza tree` (planta una especie en la etapa que digas), `grow` (hace crecer un brote, un árbol o un tocón), `forest`, `stand` (dónde está la arboleda más cercana) y `showcase`: tiende todo el mod en el suelo frente a ti para probarlo: cofres con cada objeto, cada bloque en su plataforma con letrero y cada árbol en cada etapa.

## Cómo se escriben

Necesitan permiso de operador (nivel 2, como /give) o un mundo con trucos. `/myco` es lo mismo, más corto.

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

- `/mycorrhiza tree <especie> <etapa> [pos [variante]]`: planta un árbol en la etapa que digas (4: un gigante viejo; la variante 1 hace del abeto un pino)
- `/mycorrhiza grow [pos]`: hace crecer un paso el árbol de ahí (un brote, la base del tronco, sus raíces o un tocón que rebrota); sin posición, el árbol que miras, o el más cercano a 8 bloques
- `/mycorrhiza forest <especie> <cuántos> [radio]`: planta un bosque de esa especie alrededor de ti
- `/mycorrhiza stand <nombre>`: dice dónde está la arboleda más cercana de esa clase
- `/mycorrhiza season [set <estación> [día] | day <día> | add <días> | pause | resume]`: dice la estación y el día del año, o los cambia
- `/mycorrhiza dimension hongos | invierno | volver`: te lleva a una de las tierras, o de vuelta
- `/mycorrhiza guia [todo | olvidar | fogata]`: cuántas páginas de la libreta tienes; todas, ninguna, o que la próxima fogata abra el portal otra vez
- `/mycorrhiza ajustes [<ajuste> [<valor>]]`: muestra los ajustes del servidor o cambia uno, como /gamerule
- `/mycorrhiza compat`: qué mods conocidos están instalados y qué hace Mycorrhiza con cada uno
- `/mycorrhiza showcase [trees | blocks | items | birds | all | stop]`: arma todo el mod frente a ti para verlo y probarlo *(para probar)*
- `/mycorrhiza sap tree | fill | age …`: lo que sangra el árbol de ahí y sus espitas (sap tree sin posición: el que miras) *(para probar)*
- `/mycorrhiza mushrooms [soak <días>]`: si los hongos salen aquí con la lluvia de estos días *(para probar)*
- `/mycorrhiza frogs`: si la zona donde estás ya se miró para poner ranas, y las ranas cerca *(para probar)*
- `/mycorrhiza perf start [segundos] | stop | report`: mide cuánto tarda el mod en cada cosa *(para probar)*

**`/mycorrhiza showcase`** acepta: `all`, `trees`, `blocks`, `items`, `plants`, `logs`, `woods`, `insects`, `habitats`, `birds`, `stop`.

**Especies para `tree` y `forest`:** `oak`, `birch`, `spruce`, `pine`, `blue_stain_pine`, `acacia`, `cherry`, `dark_oak`, `red_poplar`, `orange_poplar`, `yellow_poplar`, `jungle`, `mangrove`, `cypress`, `willow`, `red_mushroom`, `brown_mushroom`, `azalea`, `cactus`, `barrel_cactus`, `sequoia`, `eucalyptus`, `rainbow_eucalyptus`, `mesquite`, `palo_verde`, `fever_tree`, `apple`, `cork_oak`, `purpleheart`, `guayacan`, `orange`, `lime`, `pale_oak`, `crimson_fungus`, `warped_fungus`, `giant_red_mushroom`, `giant_brown_mushroom`, `giant_indigo_milk_cap`, `giant_chanterelle`, `giant_caesars_mushroom`, `giant_shaggy_mane`, `palm`, `majagua`, `ebony`, `jacaranda`, `sumac`

<details><summary>Nombres para <code>/mycorrhiza stand</code></summary>

`thrush_nests`, `owl_hollows`, `owl_burrows`, `owl_barns`, `nightjar_homes`, `frogmouth_homes`, `mockingbird_nests`, `hummingbird_nests`, `nightingale_nests`, `sparrow_nests`, `dreys`, `leaf_nests`, `opossum_dens`, `bat_colonies`, `hedgehog_burrows`, `leafcutter_nests`, `termite_mounds`, `antlion_pits`, `paper_wasp_nests`, `glowworm_threads`, `cave_mushroom`, `tufa_moss`, `cave_maidenhair`, `cave_roots`, `glowworm_colonies`, `snottite`, `wall_spleenwort`, `polypody`, `polypody_rocks`, `tongue_fern`, `tongue_fern_rocks`, `wall_pennywort`, `ivy_leaved_toadflax`, `caper`, `northern_wild_rice`, `arrowhead`, `pickerelweed`, `purple_loosestrife`, `swamp_rose_mallow`, `river_lily`, `water_spinach`, `watercress`, `water_hyacinth`, `bog_bean`, `water_sedge`, `marsh_marigold`, `oleander`, `nardoo`, `duckweed`, `water_lettuce`, `blue_water_lily`, `glasswort`, `sea_lavender`, `cordgrass`, `saltwort`, `nipa_palm`, `beach_pea`, `sea_oats`, `yareta`, `mount_cook_lily`, `snow_lotus`, `blue_poppy`, `giant_lobelia`, `juniper`, `juniper_plains`, `juniper_hills`, `lavender`, `lavender_plains`, `gorse`, `gorse_plains`, `manzanita`, `manzanita_badlands`, `manzanita_dry`, `elder`, `elder_dark`, `holly`, `holly_forest`, `hydrangea`, `hydrangea_woods`, `hydrangea_banks`, `nz_flax`, `creosote_bush`, `creosote_bush_badlands`, `ocotillo`, `protea`, `tamarisk`, `lotus`, `yellow_iris`, `palmetto`, `palmetto_mangrove`, `mangrove_fern`, `buttonbush`, `undergrowth_forest`, `undergrowth_flower_forest`, `undergrowth_birch`, `undergrowth_dark`, `undergrowth_taiga`, `undergrowth_snowy_taiga`, `wood_rush`, `sasa`, `blue_grama`, `foxtail_barley`, `pampas_grass`, `zacatal_plains`, `zacatal_medium_grass`, `zacatal_little_bluestem`, `zacatal_ryegrass`, `zacatal_clover_grass`, `zacatal_switchgrass`, `zacatal_big_bluestem`, `zacatal_clover_grass_meadow`, `zacatal_ryegrass_meadow`, `zacatal_medium_grass_meadow`, `zacatal_little_bluestem_meadow`, `tanglehead`, `zacatal_sparse_jungle`, `zacatal_sparse_jungle_medium`, `zacatal_sparse_jungle_tanglehead`, `spinifex`, `rush`, `tussock`, `cotton_grass`, `cotton_grass_swap`, `jungle_carpet`, `jungle_carpet_bamboo`, `elephant_ear`, `elephant_ear_bamboo`, `elephant_ear_sparse`, `elephant_ear_swamp`, `heliconia`, `heliconia_bamboo`, `heliconia_sparse`, `croton`, `croton_sparse`, `fan_palm`, `fan_palm_bamboo`, `tree_fern`, `tree_fern_bamboo`, `tree_fern_sparse`, `dracaena`, `dracaena_bamboo`, `banana_plant`, `banana_plant_sparse`, `reed`, `horsetail`, `calla_lily`, `papyrus`, `beach_morning_glory`, `beach_grass`, `sargassum`, `bull_kelp`, `sea_holly`, `naupaka`, `pigface`, `sea_grape`, `sea_sparkle`, `scallop_shell`, `bull_kelp_drift`, `sargassum_drift`, `neptune_grass`, `sea_grapes`, `sea_lettuce`, `irish_moss`, `laver`, `coralline`, `hornwort`, `water_moss`, `vallisneria`, `river_weed`, `sword_fern`, `sword_fern_snow`, `sword_fern_swap`, `bracken`, `ostrich_fern`, `cinnamon_fern`, `water_fern`, `doradilla`, `map_lichen`, `firedot_lichen`, `tule_swamp`, `tule_shore`, `blackberry_patch`, `blueberry_patch`, `strawberry_patch`, `currant_patch`, `maize_patch`, `sorghum_patch`, `flax_patch`, `quinoa_patch`, `millet_patch`, `taro_patch`, `buckwheat_patch`, `watermelon_patch`, `muskmelon_patch`, `pumpkin_patch`, `maguey`, `wild_apple`, `wild_citrus`, `fever_trees`, `wild_rainbow_eucalyptus`, `wild_palo_verde`, `wild_sumac`, `sumac_clearings`, `majagua`, `jacarandas`, `tundra_shrubs`, `fallen_logs`, `puffball`, `glowcap_cave`, `loose_stones_rock`, `loose_stones_shore`, `loose_stones_floor`, `loose_stones_sand`, `loose_stones_cave`

</details>


## Grabación local de rendimiento

El anfitrión de una partida local con comandos puede usar `/myco perf jfr 90` y detener la captura antes con `/myco perf jfr stop`. Los datos se guardan en tu equipo. Evita tener otra grabación JFR activa al mismo tiempo.
