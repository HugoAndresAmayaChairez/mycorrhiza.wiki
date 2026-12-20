# Compatibilidad con otros mods

*[Read in English](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/EN-Compatibility)*

Minecraft 26.3. **Probado** quiere decir que se jugó Mycorrhiza con ese mod puesto; no que se revisó cada cosa con él. **Esperado** quiere decir que se leyó cómo trabaja el otro mod, o se probó fuera del juego, pero todavía no se jugó con él. Todo lo probado hasta ahora fue en **Fabric** (Fabric Loader 0.19.5, Fabric API 0.161.0+26.3); en NeoForge todavía no se probó ningún otro mod. Si juegas con uno de ellos y algo se ve o se oye raro, cuéntalo en los reportes. En el juego, `/mycorrhiza compat` dice cuáles de estos mods encontró y qué hace Mycorrhiza con cada uno.

## Probados y funcionando

| Mod | Versión probada | Nota |
|---|---|---|
| Sodium | 0.9.2+mc26.3 | Las hojas de cada estación y los tintes de los biomas se dibujan bien con él. |
| Iris | 1.11.7+mc26.3 | Dibuja con OpenGL. Probado con Complementary Reimagined r5.9.3: las plantas y las hojas del mod toman los ids de shader de las plantas de vainilla a las que se parecen, así que el paquete las mece y las ilumina. Otros paquetes (BSL y demás) sin probar. |
| Lithium | 0.26.3+mc26.3 | |
| FerriteCore | 9.0.0 (Minecraft 26.3) | Recomendado: Mycorrhiza añade muchos estados de bloque y FerriteCore baja la memoria que usan. |
| ImmediatelyFast | 1.17.1+26.3 | |
| Entity Culling | 1.11.3 | Los pájaros que no se ven no se dibujan; sus cantos se siguen oyendo. |
| Flashback | 0.43.6 | Mycorrhiza añade a las repeticiones sus sonidos lejanos y la música del juego. Falta revisar a fondo que cada bicho salga en una repetición. |
| Sound Physics Remastered | 1.5.1+26.3 | Todavía no con los sonidos más nuevos. |

**C2ME** estuvo presente en la prueba de 90 segundos de Fabric 0.2.9 con 18 chunks de renderizado y simulación. Esa prueba no cubre todas las configuraciones.

## Problemas conocidos

| Mod | Nota |
|---|---|
| Distant Horizons | Sin probar. Mycorrhiza tiene un puente para él (árboles que crecieron lejos, colores de la estación a lo lejos). A lo lejos, las hojas no cambian de forma con las estaciones, y las hojas de abedul y de abeto de vainilla se quedan con su color de verano. |
| ModernFix | Sin probar. Su opción «dynamic resources» (apagada de fábrica) puede impedir que las hojas cambien de forma con las estaciones: déjala apagada. |
| Bobby | Sin probar. Los chunks que guarda de tu lado llegan sin los datos de la estación, así que se quedan con los colores del juego hasta que el servidor los manda otra vez. |
| JEI | Sin probar en el juego. Las estaciones de trabajo de Mycorrhiza salen con su complemento: remojar, la tabla de batir, el secadero, el banco del carpintero, la mesa del alfarero, la olla de barro, el mortero, sangrar árboles, quitar corteza, cepillar madera carbonizada; y páginas para lo que no tiene receta. |
| REI, EMI | Sin probar. Salen las recetas de la mesa de crafteo, el horno y el ahumador; las del taller (remojar, batir, secar) no. |
| Paquetes de shaders | La luz de los bichos solo se probó con Complementary Reimagined. |

## No compatibles

| Mod | Por qué |
|---|---|
| Serene Seasons, Fabric Seasons, Ecliptic Seasons | Mycorrhiza tiene sus propias estaciones (calendario, nieve y hielo, lluvia, hojas). Con dos mods de estaciones todo pasa dos veces. El registro avisa una vez. |
| TerraFirmaCraft | Su propio clima y su calendario, igual que arriba. |
| Dynamic Trees | Los dos rehacen los árboles del mundo. |
| Snow! Real Magic!, Snow Under Trees | Los dos ponen nieve sobre las plantas, como Mycorrhiza: se pelean por los mismos bloques. |

## Se espera que funcionen (sin probar)

- **Mod Menu** (Fabric): abre la pantalla de ajustes. En NeoForge está en Mods > Mycorrhiza > Config.
- **Windblown**, **Particle Rain**, **Wakes**, **Haze**, **Puddles & Floods**. Mycorrhiza le dice a Windblown cómo se mece cada planta.
- **Mods de biomas:** Terralith, TerraBlender, Biomes O' Plenty, Oh The Biomes We've Gone, Regions Unexplored, Biolith, Tectonic. Sus biomas se quedan donde ellos los ponen; los de Mycorrhiza solo toman parte de los biomas de vainilla que quedan.
- **Chunky** (generar de antemano), **ScalableLux**, **Voxy**, **Xaero's Minimap and World Map**, **JourneyMap**, **Jade** (con el complemento de Mycorrhiza: la tierra, el abono, el tiempo y la luz de un cultivo, y lo que lo detiene; la fase de una planta, la clase de una tierra de cultivo, su agua y su abono, quién vive en un nido), **WTHIT**.
- **Farmer's Delight:** el arroz se le deja a él. Mycorrhiza no tiene arroz propio (su arroz silvestre del norte es otra planta, silvestre, de las aguas bajas), así que no te dan dos arroces.
- Sodium e Iris en **NeoForge**.
