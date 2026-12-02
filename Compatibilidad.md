# Compatibilidad con otros mods

*[Read in English](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/EN-Compatibility)*

Mycorrhiza se probó con algunos mods de optimización y de sonido; los demás se revisaron leyendo cómo trabajan, pero todavía no en el juego. Si juegas con uno de los que faltan y algo se ve o se oye raro, cuéntalo en los reportes. El arroz se deja a Farmer's Delight: Mycorrhiza no tiene arroz propio (su arroz silvestre del norte es otra planta).

**Probados:** Sound Physics Remastered.  
**Por probar:** Sodium, Lithium, FerriteCore, C2ME, Iris, Windblown, Particle Rain, Wakes, Puddles & Floods, Haze, EntityCulling, ImmediatelyFast.

## Mod por mod

| Mod | Qué hace | Riesgo con Mycorrhiza | Estado | Versión para 26.3 (Fabric / NeoForge) | Notas |
|---|---|---|---|---|---|
| [Sodium](https://modrinth.com/mod/sodium) | redibuja el mundo | bajo | por probar | `mc26.3-0.9.2-fabric` / `mc26.3-0.9.2-neoforge` (estable; hay 0.9.3-beta.1) | Respeta los tintes, capas recortadas y modelos multiparte del juego. Los animales los dibuja el juego normal. |
| [Lithium](https://modrinth.com/mod/lithium) | física, caminos, ticks | medio (hojas) | por probar | `mc26.3-0.26.2-fabric` / `mc26.3-0.26.2-neoforge` | Lo demás del mod no choca. |
| [FerriteCore](https://modrinth.com/mod/ferrite-core) | memoria de los estados | ninguno | por probar | `9.0.0-fabric` / `9.0.0-neoforge` | — |
| [ModernFix](https://modrinth.com/mod/modernfix) | carga y memoria | — | no hay versión para 26.3 | ninguna para 26.x | No hay versión para 26.x. |
| [C2ME](https://modrinth.com/mod/c2me-fabric) | genera chunks en muchos hilos | bajo | por probar | `0.4.2-alpha.0.106+26.3` (solo Fabric, alpha) | Solo hay versiones de prueba (alpha), solo Fabric. |
| [Iris](https://modrinth.com/mod/iris) | luz y sombras | bajo | por probar | `1.11.7+26.3-fabric` / `1.11.7+26.3-neoforge` | El mod le da a cada planta suya el número de la planta de vanilla que parece: los paquetes (Complementary, BSL...) mecen sus pastos, flores, cultivos, hojas y algas como los de vanilla, y los hongos y líquenes que brillan brillan como el liquen brillante. Troncos, ramas, leños y nidos quedan quietos. Si el paquete ya nombra un bloque del mod, gana el paquete. |
| [Windblown](https://www.curseforge.com/minecraft/mc-mods/windblown) | las plantas se mecen sin sombreador | bajo | por probar | 26.3, Fabric y NeoForge (ver la página) | El mod le dice a Windblown cómo se mece cada planta suya: quietos las piedras, semillas, ramitas, hongos, cactus y la hojarasca; los arbustos de tres bloques y el kelp de una pieza; el heno y la cortina del sauce cuelgan. Con un paquete de Iris puesto, Windblown se aparta. |
| [Particle Rain](https://modrinth.com/mod/particle-rain) | lluvia, nieve y salpicaduras de partículas | bajo | por probar | 26.3, Fabric (ver la página) | Envuelve las mismas llamadas de la lluvia que el mod: el clip es del mod y el volumen de Particle Rain. No toca las gotas que caen de las hojas. |
| [Wakes](https://modrinth.com/mod/wakes) | estelas en el agua | ninguno | por probar | `0.7.3` (26.3, solo Fabric) | No toca nada de lo del mod. |
| [Puddles & Floods](https://modrinth.com/mod/puddles-floods) | charcos de adorno | bajo | por probar | 26.3 en la página; su código público llega a 26.2 | Pone un charco donde cae una gota: se suma a la gota del mod, nada se cancela. |
| [Haze](https://www.curseforge.com/minecraft/mc-mods/haze) | neblina de valle con su propio sombreador | ninguno | por probar | 26.3, Fabric y NeoForge (ver la página) | Dibuja su niebla aparte; no toca la niebla de bioma del mod ni las partículas. Con un paquete de Iris se apaga solo. |
| [EntityCulling](https://modrinth.com/mod/entityculling) | no dibuja lo que no ves | bajo | por probar | `1.11.3` (26.3, Fabric y NeoForge) | Ayuda mucho con 1 000 animales. Puede pausar animaciones de animales tapados: no se nota. |
| [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast) | dibuja la interfaz más rápido | ninguno | por probar | `1.17.1+26.3-fabric` / `1.17.1+26.3-neoforge` | — |
| [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered) | eco y paredes | ninguno | probado y aceptado | `fabric-1.5.2+26.3` / `neoforge-1.5.2+26.3` (beta) | Probado y aceptado; el mod ya le deja las paredes a él. |
| Embeddium | Sodium viejo para NeoForge | — | no hace falta | — | Ya no hace falta: Sodium tiene versión NeoForge. |

*«Riesgo» es lo que se espera de leer cómo trabaja cada mod, no una prueba.*
