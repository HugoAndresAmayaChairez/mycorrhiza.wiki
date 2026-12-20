# Más del mod

*[Mycorrhiza](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/Home)*

## El mar de arena: un bioma propio sin vida

En el centro de cada desierto (su 30 % más céntrico) sale el mar de arena (mycorrhiza:sand_sea), el primer bioma propio del mod: arena encima y arenisca debajo, y dunas de 3 a 9 bloques en filas largas, todas hacia el mismo lado, que bajan a nada en la orilla. No vive nada: ninguna planta, ningún animal, ningún monstruo, ni pirámides ni aldeas; sin música ni sonido ambiente; el cielo pálido y la neblina color arena. Tampoco entra la vida del mod: ni insectos aunque plantes algo, ni polillas en la antorcha, ni pájaros ni mamíferos en un nido o una caja, ni gorriones a las semillas, ni sonidos del campo, y el polvo de hueso no hace crecer nada en las tierras del mod. Abajo hay lo del desierto: cuevas, menas, geodas, fósiles, mazmorras, minas y cámaras de desafío. Sale como suplente de una parte del desierto de vanilla; Biolith ya no lo pone.

**Dónde la encuentras:** es un bioma suplente: sale en lugar de una parte del desierto de vanilla, sólo en su clima; Biolith ya no lo pone; las dunas son una pieza de su propia lista de generación, no de una etiqueta

<details><summary>Los números (para los curiosos)</summary>

- En cuántos bloques bajan las dunas a nada en la orilla del bioma (12). — **12**
- Qué parte de cada ola es la ladera larga, la que sube el viento (0.7); el resto es la corta y empinada. — **0.7**

</details>

## Seis biomas propios, cada especie en el suyo

Seis biomas nuevos, cada uno en lugar de un pedazo de su pariente de vanilla: el bosque de eucalipto (un cuarto de las sabanas), la dehesa de alcornoques (un tercio de las mesetas de sabana), el bosque de secuoyas con niebla espesa (dos quintos de las taigas de abetos antiguas), el pantano de cipreses de agua oscura (un tercio de los pantanos), la costa de palmas (las playas más cálidas) y el desierto sonorense de arena roja (tres décimos de los desiertos). El eucalipto, el alcornoque, la secuoya, el ciprés calvo, la palmera, el mezquite, los cactus del mod (saguaro, biznaga, nopal), la gobernadora, el ocotillo, el maguey y el spinifex salen solo en su bioma; los biomas de vanilla quedan como en vanilla (sabanas de acacias, pantanos de sauces, desiertos con el cactus de vanilla, badlands boscosas de robles). Cada bioma trae las plantas del mod de su pariente, sus mobs, música y estructuras, colores propios de cielo, horizonte, agua, pasto y hojas, y sus propios pájaros y mamíferos (uno de cada tipo). Además, el mar de arena tiene ahora debajo de su arena una capa gruesa de arenisca (12 a 16 bloques).

**Dónde la encuentras:** son biomas suplentes, como los otros del mod: salen en lugar de una parte de su pariente de vanilla, en manchas grandes y sólo en su clima; Biolith ya no los pone; sus árboles son piezas de su propia lista (<bioma>_trees, _palms, _cacti, _mesquites); sus plantas, las etiquetas has_ del mod con el bioma después de las de vanilla;

## Configuración: un archivo de ajustes y su pantalla en el juego

Cuatro grupos. Rendimiento: dibujar bichos (sí), cantidad de bichos (100 %, 25 a 200), distancia de los bichos (32 bloques, 8 a 32), hojas que caen (100 %, 0 a 200), motas de insectos (sí). Sonido: sonidos del campo (sí: el coro y las gotas), insectos (100 %, 0 a 150), aves (100 %, 0 a 100), animales (100 %, 0 a 100), tótems (100 %, 0 a 100), volumen del canto de pájaros (100 %, 0 a 150), alcance del sonido (64 bloques, 16 a 64); los cuatro de las familias también en Opciones > Música y sonidos. Mundo: niebla de los biomas (100 %, 0 a 100: la bruma de las secuoyas y del pantano de cipreses, de vuelta hacia la niebla normal; solo en el mundo normal). Juego, lo lee el servidor: tótems y altares (sí), duración de las ofrendas (100 %, 25 a 400), daño de los árboles que caen (sí), receta de papel de vainilla (no: el papel sale del taller). Cada ajuste se lee donde se usa, al momento: lo que cambias en la pantalla se nota sin salir. Un archivo que falta se escribe con los valores normales; un número fuera de rango se trae a su rango; nunca truena el juego. Los tres de los bichos se conectan con el paquete de bichos que estaba en vuelo; hasta entonces se guardan y no hacen nada.

**Dónde la encuentras:** nada se guarda en el mundo;

<details><summary>Los números (para los curiosos)</summary>

- Dónde empieza la niebla normal del juego, sin bioma que pida más (0 bloques): adonde va la niebla de un bioma con el ajuste en 0 %. — **0.0**
- Dónde la niebla normal del juego ya tapa todo (1024 bloques). — **1024.0**

</details>

## La música del juego va en los replays de Flashback: la misma canción en el mismo momento

Con Flashback (solo Fabric), mientras graba, la canción que toca el juego va al replay con su evento, el archivo exacto que el juego sorteó, su volumen, su tono, el desvanecido y el segundo del archivo en que va: al empezar, al acabarse, al cambiarla el juego o al desvanecerse, una vez por segundo mientras suena y entero al principio de cada trozo del replay. Va como una acción de Flashback; termina en «optional», así el replay se abre sin Mycorrhiza. En el replay el juego no pone canciones suyas: suena el archivo grabado desde su segundo (el archivo se decodifica hasta ahí y se tira, en el hilo de carga), con su volumen y su desvanecido bajo el control de Música; se para donde se paró, se pausa con el replay y con un congelado, vuelve a su segundo tras un salto en la línea de tiempo y, a 1×, cuando va un segundo desfasada (así la pausa del juego al grabar da el mismo salto). A otra velocidad suena a velocidad normal. Al exportar va en el sonido del video por el dispositivo loopback de Flashback, desde los primeros cuadros. Los tocadiscos ya iban (son paquetes del mundo). Ajuste flashback_music (Sonido, cliente, encendido).

**Dónde la encuentras:** nada en el mundo: la música va dentro del archivo del replay de Flashback;

<details><summary>Los números (para los curiosos)</summary>

- 1: la versión de los datos de la música en el replay; un replay con otra se salta. — **1**
- 20: cada cuántos ticks se vuelve a escribir el estado mientras suena una canción (un salto nunca cae más lejos de uno). — **20**
- 0.01: cuánto se mueve el desvanecido para escribirlo otra vez. — **0.01**
- 1.0: a 1×, cuántos segundos desfasada puede ir la canción antes de volver a ponerla en su segundo. — **1.0**
- 20: cada cuántos ticks se vuelve a intentar una canción que el motor de sonido no quiso empezar. — **20**
- 40: lo más que el decodificador adelanta el tick del replay mientras busca el segundo de la canción. — **40**

</details>

## Las estaciones: un año de cuatro estaciones, nieve y hielo que vienen y se van, lluvia por temporada, colores del año

Sobre los biomas de hoy (vanilla y los del mod), en el Mundo Normal: un calendario de cuatro estaciones de 16 días, cada una un mes: una vuelta de la luna que avanza con los días del mundo (dormir también lo avanza), guardado con el mundo; un mundo que ya existía empieza a mitad de la primavera. Llueve o nieva según la media del día en ese lugar y altura (lo que cae, lo que el cliente dibuja y oye, la nieve que se asienta y el hielo están de acuerdo). La nieve en el suelo y el hielo del agua quieta son lo que el día del año dice (en forma cerrada: se acumula con los días de helada y se derrite con los grados-día): al empezar a hacer tic un chunk se pone al día de una vez, antes de mandarlo, y mientras hace tic se mueve una capa a la vez con el tic del clima de vanilla. Es su propia nieve y su propio hielo (nieve de temporada, hielo de temporada): la nieve o el hielo de un jugador no se tocan. La lluvia del mundo sigue siendo la de vanilla; cae donde el clima del lugar y el mes la dejan (un campo de lluvia que se mueve con el viento), y la duración de sus rachas se alarga o acorta con el clima donde están los jugadores. Las hojas y el pasto cambian de color con el año (cliente); las de cada especie de árbol del mod, con su propio año. Los insectos, el canto y la cría de los pájaros, las ranas, las luciérnagas, los erizos (hibernan), las ardillas, los cultivos y los frutales (florecen en primavera, la fruta crece y madura en la temporada de crecimiento) siguen la temperatura del día. También en las tierras, cada una en su estación para siempre.

**Qué puedes hacer:**

- **/mycorrhiza season**: dice la estación, su día y el del año, la luna del día y el día del mes en que se llena (y aquí: la media de hoy, la lluvia del mes, la nieve que dice el día); en una tierra, la estación de esa tierra, que nunca cambia
- **/mycorrhiza season set <estación> [día]**: pone el calendario en ese día; la tierra alrededor se pone al día en unos segundos
- **/mycorrhiza season day <n> | add <n> | pause | resume**: el día del año, adelantar o atrasar, parar o seguir

**Dónde la encuentras:** en todo el Mundo Normal (no en el Nether ni el End); el mundo nuevo no pone nieve ni hielo al generarse: los pone el día al cargarse

**Bloques:** Hielo de temporada, Nieve de temporada.

## Las tierras: la de los hongos y la del invierno (las de las abejas, la cosecha y el verano, quitadas)

Dimensiones pequeñas, cada una con su tierra, su cielo y sus biomas. Quedan dos: la de los hongos y la del invierno («Invierno lo voy a dejar porque me gustó mucho el concepto y ya tiene cosas»); La tierra de los hongos: un atardecer que no se acaba y poca luz de cielo (9), llanos de micelio con champiñocas, un bosque de hongos gigantes donde están los hongos enormes de vainilla (en el mundo normal los reemplazaron los árboles-hongo del mod) junto a los del mod, y una ciénaga de lodo y musgo con troncos caídos; los hongos chicos del mod salen ahí. Su propio reloj parado a la hora del atardecer y tiempo fijo (como el End), el sol bajo al poniente, el cielo cálido (rosado arriba, ámbar en el horizonte); ahí la cama sirve a cualquier hora y es una siesta. La tierra del invierno: siempre de noche bajo la luna llena y siempre tormenta de nieve, sin vida. Se entra por un portal construido y despertado con un rito (portales_con_rito: el marco de hielo azul del invierno, el estanque de los hongos) o con /mycorrhiza dimension; en cada tierra, el portal de regreso te lleva a donde estabas. Sin monstruos de la oscuridad. Ninguna cama pone el punto de aparición. Cada una vive una estación para siempre. Se prueba en un mundo nuevo (los mundos de prueba viejos no se conservan).

**Qué puedes hacer:**

- **entrar a un portal despertado (el del invierno o el de los hongos), fuera de las tierras**: te lleva a su tierra, a la misma x y z: al portal de regreso de esa tierra más cercano (a 32 bloques o menos), o al suelo firme y seco más cercano con un portal de regreso nuevo, ya encendido y sin jarrones (un marco de hielo azul de 2 × 3 donde llegas parado adentro, o un estanque con su anillo de micelio y 8 hongos, a tu lado), o a una plataforma de 5 × 5 si sólo hay agua
- **entrar a un portal de regreso dentro de una de las tierras**: te regresa al portal por el que entraste (dentro del marco; junto al estanque, nunca en él), o cerca de donde estabas si ya no está; si no se sabe, al punto de aparición del mundo
- **/mycorrhiza dimension hongos o invierno**: lo mismo que el portal de esa tierra (para probar); de una tierra a otra se guarda el lugar de donde viniste primero
- **/mycorrhiza dimension volver**: dentro de una tierra, te regresa a donde estabas

**Dónde la encuentras:** Cada tierra es una dimensión del mod, de 256 bloques de alto desde 0, con su propio reloj parado (atardecer en los hongos, medianoche en el invierno) y su propio cielo, niebla y luz; su terreno es un ruido barato de lomas (sin acuíferos ni vetas), su suelo una regla propia, sus biomas por un clima propio.

**Bloques:** Portal de los hongos, Portal del invierno.

<details><summary>Los números (para los curiosos)</summary>

- 32: un portal de la tierra a tantos bloques (o menos) de donde llegarías es adonde llegas. — **32**
- 16: hasta cuántos bloques alrededor se busca suelo firme y seco antes de hacer una plataforma. — **16**
- 80: ticks después de un viaje por el comando antes de que un portal te lleve otra vez (4 segundos); por un portal, la espera de vanilla (no te lleva otra vez mientras sigas dentro). — **80**
- 256: cuántos portales de regreso recuerda cada tierra (se olvida el más viejo; el portal se queda). — **256**
- La hora del día a la que se queda para siempre la tierra de los hongos (12 450: el sol unos cinco grados sobre el horizonte, como en vanilla a esa hora). — **12450**

</details>

## El puente con otros mods: Distant Horizons, la generación en varios hilos, los biomas de otros mods, las estaciones y el dibujo

Mycorrhiza reconoce 28 mods populares de generación, chunks, dibujo y biomas (por su id en Fabric y en NeoForge, sin depender de ninguno) y al arrancar dice en el registro qué hace con cada uno que encuentre; /mycorrhiza compat lo dice en el juego. Distant Horizons: los árboles que crecen sin nadie cerca (al ponerse al día) se le vuelven a dar por su API, su terreno lejano toma los colores de las estaciones (con el clima que mandó el servidor, o deducido del bioma donde nunca se visitó) y se vuelve a pintar cada 4 días del año; el verde de las hojas de nuestras especies a lo lejos sale del bioma que da su terreno. Mycorrhiza no hace el mapa del mundo: los biomas de otros mods (por Biolith o TerraBlender: Biomes O' Plenty, Oh The Biomes We've Gone, Regions Unexplored) y los de Terralith quedan como su mod los pone; los de Mycorrhiza sólo toman parte de los de vanilla (biomas suplentes). Los otros mods de estaciones (Serene Seasons, Fabric Seasons, Ecliptic Seasons, TerraFirmaCraft) no son compatibles con Mycorrhiza: ya no hay puente ni ajuste, las estaciones de Mycorrhiza no se apagan por ellos, /mycorrhiza compat dice «no compatible con Mycorrhiza» y el registro avisa una vez al arrancar (sin declarar un conflicto en el cargador). Las formas de las hojas por estación se pueden apagar para un renderizador o shaders que las dibujen mal. La generación (los biomas suplentes y los árboles) es segura con muchos hilos a la vez (C2ME, Chunky, Distant Horizons).

<details><summary>Los números (para los curiosos)</summary>

- Tics sin que crezca nada en un chunk antes de dárselo otra vez a Distant Horizons (mientras se pone al día crece un paso por tic). — **100**
- Chunks que se le dan a Distant Horizons en un tic, como mucho. — **4**
- Chunks que pueden esperar en una dimensión; los demás se actualizan cuando se guardan. — **4096**
- La continentalidad que se supone para la tierra lejana cuyo clima se deduce del bioma (tierra adentro, ni costa ni centro de continente). — **0.3**

</details>

## Cada tierra con su estación: hongos al final del otoño, invierno en invierno

Cada tierra vive una estación para siempre, y corre ahí todo lo de las estaciones, no sólo las hojas: lo que crecen los cultivos y la fruta, el calor y la helada, la lluvia y la nieve, los insectos, el canto y la cría de los pájaros, las ranas y las luciérnagas, la savia de las espitas, la hojarasca y /mycorrhiza season. Es el calendario del mundo pausado en el día de esa tierra (allá el día no se mueve; en el mundo normal el calendario sigue), con un clima propio igual en toda la tierra: un lugar templado y húmedo en el que se detuvo el año, así el manzano tiene su frío de invierno para dar y la lima su año sin helada. Las hojas se ven en un día propio de cada estación: al final del otoño, los abedules pelados y los robles soltando hojas. El pasto de las tierras guarda sus colores. Hay cinco, y una tierra nueva toma la suya sólo con ponerla en una. Con el ajuste «Estaciones» apagado, las tierras tampoco tienen. La tierra del invierno vive el invierno; y cada tierra tiene además su clima propio. Ya no están la de las abejas (primavera), la de la cosecha (otoño) ni la del verano: sus etiquetas quedan vacías, y la tabla de estaciones sigue para una tierra que se ponga en una.

**Qué puedes hacer:**

- **/mycorrhiza season, dentro de una tierra**: dice la tierra, su estación y su día (de la estación y del año), que nunca cambia, y el tiempo de ahí
- **/mycorrhiza season set, day, add, pause o resume, dentro de una tierra**: no se puede: el calendario del mundo se mueve desde el mundo normal

## La tierra del invierno y el clima propio de cada tierra

Una tierra nueva, la del invierno: siempre invierno, siempre de noche (su reloj detenido a medianoche), siempre una tormenta de nieve con truenos (los rayos caen también en la nieve, se ven y se oyen, sin fuego ni daño) y una luna llena fija a 60° que se ve a través de la tormenta; bosque nevado de coníferas, tundra nevada y lagos helados; lobos, conejos, cabras y osos polares; sin insectos. Y un clima propio, como dato: en la de los hongos siempre llueve (su propia lluvia, en toda la tierra); en la del invierno siempre hay tormenta de nieve. Las tierras que siguen el tiempo del mundo ya no cuentan sus turnos. Ya no está la del verano (quitada con la de las abejas y la de la cosecha), y nadie madura todo ni está en plena flor: esas dos etiquetas de clima quedan vacías, por si una tierra las vuelve a usar.

**Qué puedes hacer:**

- **/mycorrhiza dimension invierno**: te lleva a esa tierra (como a la de los hongos)
- **pisar o clic derecho en el portal del invierno**: lo mismo que el otro bloque de portal

**Dónde la encuentras:** las etiquetas greenhouse/* están vacías.

**Bloques:** Portal del invierno.

## Hongos gigantes en la tierra de los hongos

Los gigantes: cada uno un hongo del mod crecido enorme, un tallo redondo con un bulbo al pie y un sombrero macizo, la piel por fuera y los poros (la cara de dentro del bloque) por debajo y dentro de la cúpula. El matamoscas rojo, una cúpula con el borde caído, manchas blancas y un anillo en el tallo (29 a 41 de alto, 21 a 27 de ancho); el parasol café, plano con un botón y el borde caído (23 a 33 de alto, 23 a 29 de ancho); el lactario índigo, hundido en medio con el borde enrollado (19 a 26, 17 a 23); el rebozuelo, un embudo dorado de borde ondulado con sus pliegues debajo (16 a 24, 15 a 21); y medianos del rojo, el café y el rebozuelo. Rojo y café de bloques de vanilla; el índigo y el rebozuelo de dos bloques nuevos de hongo enorme (como los de vanilla: con hacha; con toque de seda el bloque, si no 0 a 2 hongos pequeños). Un gigante sale sólo donde todo él cabe, y no más lejos de 14 bloques de su pie. La tierra de los hongos tiene cuatro biomas: Bosque de hongos gigantes, Llanos de micelio, Ciénaga de los hongos y Arboleda de hongos de colores (nueva: rebozuelos e índigos), con el suelo mojado de la lluvia (musgo, helechos, colas de caballo, lúzulas).

**Qué puedes hacer:**

- **romper un bloque de rebozuelo o de lactario índigo**: con toque de seda el bloque; si no, 0 a 2 rebozuelos o lactarios índigo pequeños (como los bloques de vanilla)
- **el botón central del ratón sobre uno de esos bloques**: da el bloque

**Bloques:** Bloque de barbuda, Bloque de duraznillo, Bloque de hongo azul, Bloque de yemita, Tallo de yemita.

## Peligros de las tierras: frío, rayos, ventisca, esporas y lodo

Sin monstruos: sólo el clima y el lugar, cada cosa como la enseña Minecraft. Invierno: fuera del alcance de un fuego te congelas poco a poco, como en la nieve polvo (escarcha en la pantalla, lentitud y, congelado del todo, medio corazón cada 2 segundos): unos 14 segundos sin abrigo, el doble con una pieza de cuero, nada con dos; una fogata, un horno, fuego o lava encendidos a 3 bloques te protegen. A cielo abierto, cada unos 15 minutos, cae un rayo de verdad a menos de 10 bloques del jugador (quema y lastima; un pararrayos a 128 bloques se lo lleva); La ventisca corta la vista a unos 40 bloques en una pared gris azulada, como la nieve a la luz de la luna; el cielo y la luna no cambian (lo dibuja el juego de cada uno, con su ajuste); sólo bajo el cielo abierto, como la niebla de la lluvia de Minecraft: en una cueva o dentro de una casa no hay ventisca. Hongos: bajo el sombrero de un hongo gigante (8 bloques o más sobre la cabeza) se suelta de vez en cuando una nube de esporas de su color que baja en 5 segundos; si te alcanza, Náusea 8 segundos y un momento de Ceguera; el lodo de la ciénaga frena mientras caminas en él. Todo detrás del ajuste «Peligros de las tierras» (encendido); Cada peligro está en la libreta de campo, en la página de su tierra («Peligros»). Ya no están el calor del verano, las abejas que pican ni los cuervos de la cosecha: se fueron con sus tierras.

**Qué puedes hacer:**

- **quedarse en la tierra del invierno sin cuero y lejos de un fuego**: te congelas poco a poco, como en la nieve polvo
- **estar a cielo abierto en la tormenta del invierno**: de vez en cuando cae un rayo cerca (un pararrayos lo atrae)
- **pararse bajo el sombrero de un hongo gigante**: de vez en cuando baja una nube de esporas: Náusea y un momento de Ceguera
- **caminar sobre el lodo de la tierra de los hongos**: vas más lento

**Dónde la encuentras:** nada se guarda en el mundo: el frío o la nube de cada jugador se pierden al cerrar el juego

<details><summary>Los números (para los curiosos)</summary>

- Tics que tarda en congelarse del todo un jugador sin abrigo (vanilla en la nieve polvo: 140). — **280**
- Piezas de cuero que quitan el frío del todo; con menos, cada una lo hace más lento. — **2**
- A cuántos bloques un fuego encendido calienta. — **3**
- Rayo cerca de un jugador a cielo abierto: una oportunidad en tantas por segundo (900: un cuarto de hora). — **900**
- A cuántos bloques del jugador cae, como mucho. — **10**
- Hasta dónde se ve en la ventisca, en bloques. — **40.0**
- Altura mínima del sombrero sobre el jugador para que suelte esporas. — **8**
- Bajo un sombrero, una nube se suelta un segundo de cada tantos. — **12**
- Lo que tarda la nube en bajar al suelo, en tics. — **100**
- El rojo de la niebla de la ventisca, de 0 a 1. — **0.34**
- El verde de la niebla de la ventisca, de 0 a 1. — **0.38**
- El azul de la niebla de la ventisca, de 0 a 1. — **0.46**

</details>

## El menú de sonido: un control por familia en Opciones > Música y sonidos

El hueco 19 de la auditoría: los números del sonido esperaban un menú en Opciones > Música y sonidos que nunca se hizo. Debajo de los controles del juego, un título Mycorrhiza y cuatro controles como los del juego, dos por renglón: Insectos (0 a 150 %), Aves, Animales y Tótems (0 a 100 %), 100 % de inicio; en Fabric y en NeoForge. Cada sonido del mod está en una sola familia, por su nombre: Insectos (el coro, los ruiditos de los bichos entre las plantas cerca de ti, las alas, las hormigas cortadoras, el salto del chapulín, un insecto en la mano o en su jaula), Aves (las 22 aves y el coro de pajaritos de día, que además conserva su propio control), Animales (los que no son aves y las ranas y renacuajos de las charcas), Tótems; sin control propio, sólo los del juego: las gotas y la lluvia del campo, la olla de barro, el molcajete. Cada control va además del control del juego al que pertenece el sonido (Criaturas amistosas, Ambiente, Bloques). Los sonidos de vainilla no se tocan.

**Dónde la encuentras:** nada se guarda en el mundo;

## Los ajustes del mod con un comando de admin: /mycorrhiza ajustes

Sin nada: la lista de los ajustes que lee el servidor, por grupo como en el archivo (Juego (servidor), Compatibilidad), cada uno «clave = valor Nombre»; al pasar el cursor, qué hace, su rango, su valor normal y cuándo se nota; con clic, el comando para cambiarlo queda escrito en el chat. Al final, aparte, los de cada jugador (Rendimiento, Sonido, Mundo y la mitad de Compatibilidad) por sus claves, cada una con su descripción al pasar el cursor. En un mundo propio (un jugador, o el anfitrión de un mundo abierto en LAN: el juego y su servidor son uno, con un solo archivo) su dueño también los cambia con el comando, sólo para su juego, como la pantalla (Tab los ofrece y la lista deja hacer clic en ellos); en un servidor dedicado, para otro jugador de una LAN o desde un bloque de comandos se rechazan en rojo, porque viven en el juego de cada quien, y se dice dónde se cambian. /mycorrhiza ajustes <ajuste>: su valor, su descripción, de cuánto a cuánto va, su valor normal, cuándo se nota. «normal» lo regresa a su valor normal. Se avisa a los demás op y al registro del servidor, como /gamerule. Ninguno pide reiniciar. Se notan sólo en lo que viene: población de pájaros y ranas en las charcas (tierra nueva), receta de papel de vainilla (/reload), duración de las ofrendas (las que vengan). Llegan a los jugadores conectados en el siguiente tic: las estaciones y su duración y, desde la segunda revisión, los peligros de las tierras: la niebla de la ventisca la dibuja el juego de cada jugador y leía su propio archivo, así que en un servidor apagarlos no la quitaba; ahora el servidor manda su valor y la niebla lo sigue. Ningún otro ajuste del servidor se lee en el juego de los jugadores. La descripción de «Duración de la estación» ya no dice 25 días. El archivo dice ahora arriba que también se cambian con /mycorrhiza ajustes.

**Dónde la encuentras:** nada se guarda en el mundo;

## La tierra del invierno sin vida y sus ébanos muertos de madera negra

En la tierra del invierno ya no vive nada: sus tres biomas no tienen animales de vanilla (sus listas están vacías) y están en mycorrhiza:lifeless (ni insectos, aves ni mamíferos del mod, ni el coro del campo, ni el polvo de hueso del mod); no crece ninguna planta ni árbol vivo; su suelo es tierra, tierra gruesa y piedra bajo la nieve, sin pasto ni podzol; la tundra ya no tiene grava encima (si una cueva quedaba debajo, caía sobre la nieve). Quedan la nieve, los picos de hielo junto a los lagos, las piedras sueltas de la tundra y los ébanos muertos. El ébano es el ébano de Ceilán (Diospyros ebenum, de Sri Lanka y el sur de la India): una especie del mod que sólo existe muerta, en esa tierra, uno por chunk en el bosque, menos en la tundra y los lagos; tronco negro, ramas largas, laterales y ramitas, ninguna hoja, en tres formas (entero, roto, en horqueta); se hace en su última etapa y no crece más, nada sale a su pie, el polvo de hueso no le hace nada, talado no rebrota, no deja semillas. Su madera es negra, la familia completa de las maderas del mod: tronco (con corteza y sin ella), leño, rama, corteza y los tablones de ébano (negros con su veta, cerca de #2c2825: el color que ninguna madera tenía) con sus nueve piezas, la puerta de Kandy con tachuelas de latón; arde despacio, como el roble oscuro. Sólo la tierra nueva: lo ya explorado conserva lo que tenía. Un ébano no crece en ninguna etapa, tampoco al ponerse al día cuando vuelve un jugador (tree/Away). La madera caída se queda como cayó donde nada vive, y una trampa de caja no atrapa nada allí. En el mapa el ébano y su madera se ven negros.

**Qué puedes hacer:**

- **ir a la tierra del invierno, a un lugar nuevo**: nieve, tierra y piedra, ébanos negros sin hojas y hielo: nada vivo
- **talar un ébano con el hacha**: troncos, leños y ramas de ébano, negros
- **un tronco de ébano en la mesa de trabajo**: 4 tablones de ébano, negros, y con ellos sus nueve piezas
- **polvo de hueso al pie de un ébano**: nada: está muerto

**Bloques:** Base de ébano, Botón de ébano, Escaleras de ébano, Leño de ébano, Leño de ébano sin corteza, Losa de ébano, Placa de presión de ébano, Puerta de valla de ébano, Puerta de ébano, Rama de ébano, Raíces de ébano, Raíz superficial de ébano, Tablones de ébano, Tocón de ébano, Trampilla de ébano, Tronco adelgazado de ébano, Tronco caído de ébano, Tronco de ébano, Tronco de ébano, Tronco de ébano, Tronco de ébano, Tronco de ébano sin corteza, Valla de ébano.

## Las estaciones por fases: cada bioma cambia de golpe al amanecer, con su aspecto de una tabla

De 2026. En el Overworld la estación del mundo (primavera, verano, otoño, invierno) cambia de golpe en el amanecer del primer día de la siguiente (durmiendo la última noche se despierta en la nueva). Cada chunk guarda la estación a la que se puso: uno nuevo o guardado en otra estación se pone a la de hoy entero, en una pasada, al empezar a hacer tic y antes de mandarse al jugador; al cambiar la estación los chunks cargados se ponen al día por tandas, los más cercanos a los jugadores primero (8 ms por tic como mínimo). Hasta su pasada un chunk sigue mostrando su estación: los tics al azar de sus hojas y el tic del clima de sus columnas van por ella. Los colores del cliente son los del medio de la estación, iguales toda ella; el follaje se seca sólo donde la tabla dice seco; el pasto va por su columna «pasto». Un cambio de la tabla, del tope de nieve, de «árboles pelones en invierno» o apagar las estaciones vuelve a poner todos los chunks. Los ríos y las orillas: un río, una playa o una costa de piedra toma el aspecto de la tierra por donde pasa, el del bioma más cercano (hasta 32 bloques; no otro río, ni el mar, ni una cueva), y si no hay tierra tan cerca, el de su zona de clima; la playa y la costa de piedra sin el hielo. Así un río en la selva, la sabana o el desierto ya no se congela ni se nieva, y las hojas sobre él y el pasto de junto tienen los colores de su orilla; en la taiga y los fríos se sigue congelando. El río congelado y la playa nevada siguen nevados. Donde la tabla dice hojas secas, los árboles que tiran todas sus hojas en la temporada seca quedan sin hojas, y les vuelven cuando la tabla dice verde; la acacia (semiperenne), el mezquite (las tira con el frío) y los demás sólo se secan.

## Los biomas de Mycorrhiza como suplentes de los de vanilla, en cualquier mundo (sin mapa propio)

La tierra, los ríos, los mares y el lugar de cada bioma son los de vanilla, o los del mod de generación que tenga el jugador (Terralith, Tectonic, Biomes O' Plenty por TerraBlender…). Los 26 biomas de tierra del mod salen en cualquier mundo como suplentes: donde la fuente de biomas del Mundo Normal contesta un bioma de vanilla de la tabla (su padre: llanura, bosque, sabana, desierto, taiga, jungla, playa, pantano, llanura nevada…), un ruido suave y torcido, propio de cada bioma del mod y de la semilla, decide si ese lugar es el del mod: manchas grandes de bordes naturales (unos 1 000 bloques de onda), y sólo si el clima del lugar (las 30 zonas de Mycorrhiza, de los mismos campos que leen las estaciones, a nivel del mar) es uno de los suyos, con un margen de 64 bloques para no dejar tiras delgadas. Medido con la fuente de biomas real de vanilla en 8 semillas: los del mod son el 22 % de la tierra y cada padre de vanilla conserva casi la mitad de lo suyo o más (las llanuras y los bosques, tres cuartas partes). Los biomas de otros mods, el mar, los ríos y las cuevas nunca se tocan; un mundo plano, de un solo bioma, el Nether, el End y las tierras tampoco. /locate biome, los mapas de explorador, Nature's Compass y las estructuras ven los suplentes (se envuelven los resolvedores que la fuente da y los que piden el chunk y las estructuras). Las estaciones van por bioma (su tabla tiene los 26) y el clima de la nieve, la lluvia y los colores sale de los campos de clima del mundo, igual que antes. Los mundos hechos con el mapa de Mycorrhiza abren; sus chunks nuevos siguen la regla nueva (con costuras); Biolith ya no pone biomas de Mycorrhiza.

**Dónde la encuentras:** nada guardado: es una función de la semilla y del lugar;

## Los portales de las tierras: un marco de hielo azul y un estanque de hongos, despertados con un rito

El del invierno es un marco de hielo azul (la etiqueta mycorrhiza:winter_portal_frame, para cambiarlo por el hielo nuevo de vanilla) con la forma y el tamaño de un portal del Nether: por dentro de 2 × 3 a 21 × 21, parado a lo largo de x o de z, las esquinas no hacen falta, adentro sólo aire. El de los hongos es un estanque de 2 × 2 de agua (de fuente) con un anillo de 12 bloques sólidos alrededor al mismo nivel: sobre las 8 orillas un hongo (mycorrhiza:portal_mushrooms: el champiñón rojo y el café, los hongos carmesí y distorsionado y los hongos chicos del mod que se paran en el suelo) y sobre las 4 esquinas los jarrones. El rito es el mismo para los dos: tiras la llave de la tierra dentro del marco o al agua, y se revisa en orden: la forma, que estén los jarrones (jarrones de vanilla: 2 a 2 bloques o menos del borde de afuera del marco y a la altura de su fila de abajo ± 1; los 4 de las esquinas del anillo) con su fragmento y lo que tienen (4 o más de mycorrhiza:portal_offerings/<tierra>: lotos de nieve para el invierno, esporas de hongo para los hongos). Si algo falla sale humo donde falta (una bocanada grande y una chica) y no se gasta nada. Si todo está, los jarrones tiemblan 2 segundos, cada vez más seguido y más fuerte, y se rompen como cuando les pega una flecha, con su sonido, pero sin soltar nada: los fragmentos y las ofrendas se pierden. Entonces se gasta la llave y el portal se llena, suena y echa copos o esporas. Si mientras tiemblan se quita algo (un bloque del marco, un hongo, un jarrón, la llave), se para, sale humo y no se gasta nada. Al despertar el del invierno cae nieve alrededor y, a 6 bloques del pie del marco, el agua de la superficie se hiela y el suelo natural (mycorrhiza:winter_rite_snow_ground: tierra, pasto, arena, grava, bloque de nieve; nunca tablones ni ladrillos) se cubre con una capa de nieve; las plantas se quedan. Al despertar el de los hongos crece en cada esquina un hongo igual al de la orilla de junto: el anillo queda de doce; los de las esquinas son de adorno. El portal del invierno es delgado como el del Nether y se apaga si cambia un bloque de su marco; el de los hongos es una superficie como la del End y vuelve a ser agua si se rompe un hongo de las orillas o el anillo (los de las esquinas no). Los jarrones no son ancla.

**Qué puedes hacer:**

- **tirar la llave del invierno dentro de un marco de hielo azul con 2 jarrones, cada uno con un fragmento de hielo y su ofrenda**: los jarrones tiemblan 2 segundos y se rompen sin soltar nada; el marco se llena del portal del invierno, cae nieve, el agua cercana se hiela y el suelo natural se cubre de nieve; se gasta la llave
- **tirar la llave de los hongos al agua de un estanque de 2 × 2 con su anillo, sus 8 hongos y 4 jarrones, cada uno con un fragmento de hongo y su ofrenda**: los jarrones tiemblan 2 segundos y se rompen sin soltar nada; el agua se vuelve el portal de los hongos y en cada esquina crece un hongo; se gasta la llave
- **tirar la llave con algo faltante (un bloque, un hongo, un jarrón, el fragmento de un jarrón, la ofrenda)**: sale humo donde falta (de la primera revisión que falla: la forma, los jarrones y sus fragmentos, lo que tienen); no se gasta nada
- **quitar algo mientras los jarrones tiemblan (un bloque del marco, un hongo, un jarrón, la llave)**: se para; sale humo donde falta; no se gasta nada
- **romper o cambiar un bloque del marco / un hongo de las orillas o un bloque del anillo**: el portal del invierno se apaga entero / el de los hongos vuelve a ser agua en un segundo (los hongos de las esquinas son de adorno)

**Dónde la encuentras:** Nada en la generación del mundo: los portales los construye el jugador; en cada tierra, la primera llegada construye el portal de regreso.

**Objetos:** <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/crimson_spores.png" width="32" height="32" alt="Esporas carmesíes" title="Esporas carmesíes"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_shaggy_mane_spores.png" width="32" height="32" alt="Esporas de barbuda gigante" title="Esporas de barbuda gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_chanterelle_spores.png" width="32" height="32" alt="Esporas de duraznillo gigante" title="Esporas de duraznillo gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_indigo_milk_cap_spores.png" width="32" height="32" alt="Esporas de hongo azul gigante" title="Esporas de hongo azul gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/brown_mushroom_spores.png" width="32" height="32" alt="Esporas de hongo café" title="Esporas de hongo café"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_brown_mushroom_spores.png" width="32" height="32" alt="Esporas de hongo café gigante" title="Esporas de hongo café gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/red_mushroom_spores.png" width="32" height="32" alt="Esporas de hongo rojo" title="Esporas de hongo rojo"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_red_mushroom_spores.png" width="32" height="32" alt="Esporas de matamoscas gigante" title="Esporas de matamoscas gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_caesars_mushroom_spores.png" width="32" height="32" alt="Esporas de yemita gigante" title="Esporas de yemita gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/warped_spores.png" width="32" height="32" alt="Esporas distorsionadas" title="Esporas distorsionadas"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/snow_lotus.png" width="32" height="32" alt="Loto de nieve" title="Loto de nieve">

<details><summary>Los números (para los curiosos)</summary>

- 4: cuántas de la ofrenda debe tener cada jarrón (las dos tierras). — **4**
- 2: a cuántos bloques (de lado) del borde de afuera del marco del invierno pueden estar sus jarrones. — **2**
- 1: cuántos bloques más arriba o más abajo de la fila de abajo del marco pueden estar sus jarrones. — **1**
- 20: ticks entre dos humos de la misma llave (una llave que resbala no echa humo en cada bloque). — **20**
- 2: el marco más angosto (por dentro), como el del Nether. — **2**
- 21: el más ancho. — **21**
- 3: el más bajo. — **3**
- 21: el más alto. — **21**
- 10: la luz del portal del invierno. — **10**
- 10: la luz del portal de los hongos. — **10**
- 20: cada cuántos ticks cada bloque del portal de los hongos mira si su estanque sigue entero. — **20**
- 40: cuántos ticks tiemblan los jarrones antes de romperse (2 segundos). — **40**
- 6: a cuántos bloques del pie del marco del invierno se hiela el agua y nieva el suelo natural. — **6**

</details>

## El pasto con las estaciones: dorado en otoño, se seca hasta la raíz en invierno y vuelve en primavera donde estaba

De 2026. El color del pasto (el bloque de pasto, el pasto y los helechos, todo lo que toma el color de pasto del bioma) va por la columna «pasto» de la tabla de estaciones: verde (el del bioma) en primavera y verano, dorado en otoño, seco en la temporada seca y dormido en un invierno de verdad (hacia grass_dormant, al 85 %). Donde la tabla dice «dormido» (el invierno de templado, pantano, río, montaña, cerezo, frío, nevado y estepa), el pasto silvestre al aire libre se seca hasta la raíz: en la pasada de la estación de cada chunk (la misma de las hojas y la nieve) cada planta de la etiqueta mycorrhiza:seasonal_grasses que esté arriba de su columna o debajo de las copas se cambia por su raíz, y la nieve la cubre como cubre las plantas (una capa). En primavera la raíz devuelve su planta, entera si cabe (si no, la chica del pasto alto y del helecho grande de vanilla; nada de las altas del mod). Así sólo vuelve donde había: un pasto sin plantas se queda sin plantas, lo que el jugador quitó no vuelve, lo que pone encima de una raíz (un bloque, agua, un árbol) se queda, la azada o la pala en ese suelo la borran, y cubierta de nieve se rompe como nieve (con pala, una bola de nieve). El pasto bajo un techo, en una cueva o en un invernadero no se seca. Un chunk que no estaba cargado se pone a su estación al volver (su sello dice en cuál quedó). La tierra sin invierno (selva, desierto, sabana, lo mediterráneo, el mar) y las tierras con estación propia guardan su pasto. Un tic al azar de una raíz la despierta sólo si su estación ya no la tiene dormida (estaciones apagadas, la planta fuera de la etiqueta, un techo encima).

**Dónde la encuentras:** Nada en la generación del mundo (un chunk nuevo en invierno nace con su pasto dormido, en su primera pasada).

**Bloques:** Planta dormida.

<details><summary>Los números (para los curiosos)</summary>

- Qué tanto va el pasto hacia el dorado del otoño, grass_autumn (0,75). — **0.75**
- Qué tanto va el pasto hacia la paja del invierno, grass_dormant (0,85). — **0.85**

</details>

## La pantalla del cambio de estación: escarcha, flores, bruma u hojas cubren la vista con el nombre de la estación mientras cambia la tierra

Cuando cambia la estación que ve el jugador (en el Overworld, con las estaciones por fases), su vista se cubre: en invierno la escarcha entra desde las orillas, en primavera flores rosas y blancas en manchones, en verano una bruma dorada que sube desde abajo, en otoño hojas que caen y se apilan desde abajo; una cuadrícula de unos cuarenta cuadritos de ancho, cada uno de un tono al azar, sin textura. En medio, grande, el nombre de la estación y una línea debajo («Invierno», «El frío cae sobre la tierra»), de los archivos de idioma. Despierto, el cambio del amanecer se ve venir por el reloj y la cubierta empieza segundo y medio antes; dormido, sube con el oscurecer de la cama y, si se salta la noche, se despierta detrás de ella. Cubierta, se queda al menos un segundo y luego hasta que la tierra cercana se asienta (pocas secciones cerca de la cámara marcadas para dibujarse otra vez y la cola del juego corta, ocho tics seguidos), seis segundos como máximo; después se despeja en poco más de un segundo. No sale al entrar a un mundo, ni al teletransportarse o volver de otra dimensión en la misma estación; al volver de otra dimensión en otra estación sale corta (un segundo y medio). Sólo la pantalla del jugador: el servidor no hace ni manda nada; sin sonido; nada en el chat. Encima de la barra de objetos y del oscurecer de la cama, debajo del chat.

<details><summary>Los números (para los curiosos)</summary>

- Los tics que la cubierta empieza antes de un cambio que se ve venir por el reloj (30: segundo y medio). — **30**
- Los tics en que se cubre la vista tras un cambio que no se vio venir, un comando (8). — **8**
- Lo menos que se queda cubierta (20 tics: un segundo, para leer el título). — **20**
- Lo más que se queda cubierta esperando a que la tierra se asiente (120 tics: seis segundos). — **120**
- Los tics en que se despeja (24). — **24**

</details>

## El clima de cada planta: unas duermen en invierno, otras mueren de helada; y la maceta templada

De 2026. Cada planta del juego y del mod tiene una clase de clima, por la especie real: cinco etiquetas de bloque que se editan a mano. Resistente (hardy): el frío no le hace nada. Dormida: en un invierno de verdad se seca hasta su raíz y en primavera vuelve donde estaba, joven, entera si cabe, una cama de flores con las mismas flores. Tierna (tender): la helada la mata y no vuelve; deja un arbusto seco de vanilla donde puede haber uno (en el agua o en una parcela, nada); de un árbol joven sólo muere el arbolito, las semillas en el suelo aguantan. Los de clima fresco esperan el invierno quietos, como ya hacían. Bajo techo, en cuevas o metida en el agua no le pasa nada. Ninguna planta tierna nace sola donde hay invierno (lo revisa la prueba): las tiernas sólo mueren cuando el jugador se las lleva al norte. La maceta templada (mycorrhiza:warm_planter): se hace en la mesa de alfarero con 4 bolas de arcilla y un carbón o carbón vegetal, se pone en el piso y encima va cualquier planta (cualquier planta del suelo puede estar en ella); la planta que está en ella nunca se duerme, nunca muere de helada y crece todo el año como en su mejor clima (los cultivos a su paso entero, la temporada de crecer nunca se acaba, las guías nunca se hielan). Un cultivo en ella crece además como en una tierra de cultivo mojada: la cuenta de vainilla no la contaba como tierra de cultivo y el trigo tardaba unos 10 días; ahora unos 2,8.

**Dónde la encuentras:** Nada en la generación del mundo; la pasada de la estación de cada chunk seca o mata las plantas al aire libre en un invierno de verdad.

**Bloques:** Maceta templada.

<details><summary>Los números (para los curiosos)</summary>

- La base de CropWarmth desde la que un cultivo muere en un invierno de verdad (7: los de clima cálido). — **7.0**
- Las bolas de arcilla que pide la maceta templada en la mesa de alfarero, con un carbón (4). — **4**

</details>

## Las macetas de temporada: la planta encima se queda con una sola apariencia de su año

De 2026. La maceta se hace en la mesa de alfarero con 4 bolas de arcilla y el fragmento (se gasta); sale ya hecha, sin horno. Son parientes de la maceta templada: cualquier planta del suelo puede estar encima y nunca se duerme, nunca muere de helada y crece como en su mejor clima. Quitada y sembrada en otro lado, la planta vuelve a tomar la fase de su lugar.

**Dónde la encuentras:** Nada en la generación del mundo.

**Bloques:** Maceta florida, Maceta invernal, Maceta otoñal, Maceta verde.

<details><summary>Los números (para los curiosos)</summary>

- Las bolas de arcilla que pide una maceta de temporada en la mesa de alfarero, con su fragmento (4). — **4**

</details>

## Los templos de la jungla, las chozas del pantano y las pirámides del desierto se asientan en el suelo, no en las copas

De 2026. Para entonces los chunks de al lado ya pueden haber metido sus árboles encima. Las copas de Mycorrhiza son ramas y ramitas de madera (cuentan en ese mapa, como los troncos) y mucho más anchas que las de vanilla: la copa de un vecino sobre media huella subía el templo 5 o 6 bloques sobre su suelo, con el piso de piedra hasta 13 bloques en el aire. Cada columna se lee bajo los árboles: desde lo alto del mapa hacia abajo, a través de madera y hojas (de cualquier árbol), hasta el primer bloque que no es de un árbol. Donde no hay árbol encima no cambia nada (un bloque leído). Lo que vanilla deja en una ladera empinada (una esquina del templo en el aire unos bloques) sigue igual: es de vanilla.

**Dónde la encuentras:** Sólo mundo nuevo: los templos ya puestos no se mueven.

## Las macetas chicas de temporada: la maceta de siempre con el grabado del fragmento, su planta en una sola apariencia

De 2026. Cuatro, una por fase: mycorrhiza:small_flowering_pot «Maceta chica florida» (en flor), small_green_pot «Maceta chica verde», small_autumn_pot «Maceta chica otoñal» (seca), small_winter_pot «Maceta chica invernal» (pelona). Del tamaño y la forma de la maceta de vanilla (su modelo es hijo de minecraft:block/flower_pot, por referencia), con el grabado del fragmento hecho chico en el costado. Se hacen en la mesa de alfarero con una maceta y el fragmento de flor, sol, tierra o hielo, o con 1 bola de arcilla y el fragmento. Clic derecho con una planta la pone (se gasta una; la estadística de flores en maceta), con la mano vacía se saca. La planta se guarda en una entidad de bloque (no en los estados: cuatro estados en total) y se dibuja en la malla del chunk en los dos cargadores: su modelo en la fase de la maceta, a tres cuartos de su tamaño y 4 píxeles arriba, como las flores en maceta de vanilla; las de vanilla dibujadas por su fase la toman de una vista del chunk donde la planta está sobre la maceta grande de la misma temporada; el tinte, el de la planta. Como la maceta de vanilla: se rompe al toque, el pistón la revienta, no lleva agua ni da luz ni señal al comparador; el clic del medio da la planta (o la maceta vacía); rota suelta la maceta y su planta (por su botín: en creativo, nada). La planta no está en el mundo: nunca se duerme, nunca muere de helada, no crece.

**Dónde la encuentras:** Nada en la generación del mundo.

**Objetos:** <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/small_flowering_pot.png" width="32" height="32" alt="Maceta chica florida" title="Maceta chica florida"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/small_winter_pot.png" width="32" height="32" alt="Maceta chica invernal" title="Maceta chica invernal"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/small_autumn_pot.png" width="32" height="32" alt="Maceta chica otoñal" title="Maceta chica otoñal"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/small_green_pot.png" width="32" height="32" alt="Maceta chica verde" title="Maceta chica verde">

<details><summary>Los números (para los curiosos)</summary>

- Las bolas de arcilla que pide una maceta chica de temporada en la mesa de alfarero, con su fragmento (1); una maceta y el fragmento también. — **1**
- Lo que se achica la planta en la maceta chica (0.75, como las flores en maceta de vanilla). — **0.75**
- Lo que se sube la planta en la maceta chica (0.25: 4 píxeles, sobre su tierra). — **0.25**

</details>

## Subtítulos de los sonidos que se oyen de lejos: mientras se oyen, a la distancia que se oyen

Lo que fallaba era el cuadro de subtítulos del juego con los sonidos que el mod lleva lejos. Uno: el juego guarda una línea por texto y la deja con el alcance del primer sonido que la mostró; con textos compartidos a alcances distintos (el grillo de la jaula a 48 bloques y el coro de grillos sin límite; los llamados de carpinteros a 56 y 64; cualquier sonido a otro volumen) la línea se quedaba corta o salía donde ya no se oía. Cada lugar desde donde se oye un texto guarda su propio alcance: la línea se ve si estás dentro del alcance de alguno de sus lugares recientes, y la flecha apunta al más reciente (de dos igual de recientes, al más cercano: en un coro, el grillo de al lado y no el lejano). Dos: el juego avisa a los subtítulos al empezar un sonido y luego sólo a sus bucles; un aullido de 13 s, un ronroneo de chotacabras de 8 o un ululato se apagaban a los 3 s. Un sonido del mod que sigue sonando vuelve a avisar cada 10 tics mientras se oye (su línea dura lo que el sonido y la flecha sigue al ave que se mueve). Tres: las voces del mod sin la atenuación del juego (el coro de insectos, las alas, las ranas) empiezan calladas; ya no muestran subtítulo mientras están por debajo de 0.001 de volumen. Lo del juego que el mod lleva más lejos (una vaca, una abeja) avisa con su alcance de lejos también cuando el juego lo avisa de nuevo; lo demás del juego, igual (un zombi hasta 16 bloques).

**Qué puedes hacer:**

- **oír de lejos un ave, un lobo o un sonido del mod con los subtítulos encendidos**: su subtítulo se ve mientras se oye, a la distancia que se oye (hasta 64 bloques), con la flecha hacia el que suena
- **oír un aullido, un ronroneo o un canto largo**: la línea dura todo el sonido, no sólo 3 segundos, y su flecha sigue al ave que vuela
- **estar donde no se oye un insecto**: no sale su subtítulo

**Dónde la encuentras:** No guarda nada en el mundo.

<details><summary>Los números (para los curiosos)</summary>

- Cada cuántos tics un sonido del mod que sigue sonando vuelve a avisar a los subtítulos (10, como los bucles del juego). — **10**
- Desde qué volumen una voz del mod sin la atenuación del juego cuenta como oída (0.001). — **0.001**

</details>

## La azuela ahueca, el hacha adelgaza: trabajar los troncos caídos

Se gasta como una herramienta de hierro (250 usos), se repara con hierro en el yunque y acepta Irrompibilidad, Reparación y Eficiencia (etiquetas minecraft:enchantable/durability y minecraft:enchantable/mining). Con el clic derecho sostenido dos segundos sobre un tronco que se puede ahuecar saltan astillas de la madera y se oyen golpes; al terminar el tronco queda hueco, sin musgo arriba y sin bichos por ahora: uno caído del mundo queda guardado, uno que puso el jugador queda suyo, como lo puso (entrada troncos_del_jugador), y la azuela pierde un uso. Se ahueca: un tronco caído de 12 px de ancho o más, con su corteza o pelado (suelta su corazón: un leño sin corteza de su madera y 3 virutas); y un tronco que el jugador puso acostado (el bloque de tronco entero o uno adelgazado hasta 12 px), con su propia corteza o pelado, que pasa a ser el tronco caído hueco de su madera, del mismo ancho, y no suelta nada. No se ahueca: uno más delgado, uno ya hueco, uno de pie, uno con la corteza de otro árbol, uno carbonizado, ni los troncos de vanilla que pone el mundo (aldeas). Si el jugador aparta la vista o suelta el botón, se detiene y el tronco queda como estaba. Eficiencia acorta el clic sostenido 5 ticks por nivel. El hacha ya no ahueca: en un tronco caído pelado cada hachazo lo adelgaza un pixel por lado hasta 4 px (el ancho de una rama), con el sonido de pelar, su desgaste y su descanso; cada hachazo suelta una viruta, y el que hace que el tronco dé menos madera al romperlo (de 14 a 12 px: de tronco a leños; de 10 a 8 px: de dos leños a uno) suelta además un leño sin corteza. Un tronco hueco no se adelgaza; el tallo de un hongo del Nether no suelta virutas. Las piezas del árbol en pie ya se adelgazaban con el hacha: sin cambio.

**Qué puedes hacer:**

- **azuela, clic derecho sostenido dos segundos en un tronco caído de 12 px o más, con o sin corteza**: astillas y golpes mientras dura; queda hueco y guardado, sin musgo arriba; salen un leño sin corteza y 3 virutas; la azuela pierde un uso
- **azuela, lo mismo en un tronco puesto acostado (entero, o adelgazado hasta 12 px), con su corteza o pelado**: queda el tronco caído hueco de su madera, del mismo ancho, guardado; no sale nada
- **azuela en un tronco de menos de 12 px, ya hueco, de pie, con corteza de otro árbol o carbonizado**: nada
- **apartar la vista o soltar el botón a medio ahuecar**: se detiene; el tronco queda como estaba
- **hacha en un tronco caído pelado**: lo adelgaza un pixel por lado cada hachazo, hasta 4 px; una viruta cada hachazo y un leño sin corteza al pasar de 14 a 12 px y de 10 a 8 px; ya no lo ahueca
- **Eficiencia en la azuela**: el clic sostenido dura 5 ticks menos por nivel

**Objetos:** <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/adze.png" width="32" height="32" alt="Azuela" title="Azuela"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_shaggy_mane_hollow_log.png" width="32" height="32" alt="Tallo hueco de barbuda gigante" title="Tallo hueco de barbuda gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_chanterelle_hollow_log.png" width="32" height="32" alt="Tallo hueco de duraznillo gigante" title="Tallo hueco de duraznillo gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_indigo_milk_cap_hollow_log.png" width="32" height="32" alt="Tallo hueco de hongo azul gigante" title="Tallo hueco de hongo azul gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_brown_mushroom_hollow_log.png" width="32" height="32" alt="Tallo hueco de hongo café gigante" title="Tallo hueco de hongo café gigante"> <sub>Tallo hueco de hongo carmesí</sub> <sub>Tallo hueco de hongo distorsionado</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_red_mushroom_hollow_log.png" width="32" height="32" alt="Tallo hueco de matamoscas gigante" title="Tallo hueco de matamoscas gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_caesars_mushroom_hollow_log.png" width="32" height="32" alt="Tallo hueco de yemita gigante" title="Tallo hueco de yemita gigante"> <sub>Tronco hueco de abedul</sub> <sub>Tronco hueco de abeto</sub> <sub>Tronco hueco de acacia</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/cork_oak_hollow_log.png" width="32" height="32" alt="Tronco hueco de alcornoque" title="Tronco hueco de alcornoque"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/azalea_hollow_log.png" width="32" height="32" alt="Tronco hueco de azalea" title="Tronco hueco de azalea"> <sub>Tronco hueco de cerezo</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/cypress_hollow_log.png" width="32" height="32" alt="Tronco hueco de ciprés calvo" title="Tronco hueco de ciprés calvo"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/eucalyptus_hollow_log.png" width="32" height="32" alt="Tronco hueco de eucalipto" title="Tronco hueco de eucalipto"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/rainbow_eucalyptus_hollow_log.png" width="32" height="32" alt="Tronco hueco de eucalipto arcoíris" title="Tronco hueco de eucalipto arcoíris"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/guayacan_hollow_log.png" width="32" height="32" alt="Tronco hueco de guayacán" title="Tronco hueco de guayacán"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/jacaranda_hollow_log.png" width="32" height="32" alt="Tronco hueco de jacaranda" title="Tronco hueco de jacaranda"> <sub>Tronco hueco de jungla</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/lime_hollow_log.png" width="32" height="32" alt="Tronco hueco de limonero" title="Tronco hueco de limonero"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/majagua_hollow_log.png" width="32" height="32" alt="Tronco hueco de majagua azul" title="Tronco hueco de majagua azul"> <sub>Tronco hueco de mangle</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/apple_hollow_log.png" width="32" height="32" alt="Tronco hueco de manzano" title="Tronco hueco de manzano"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/mesquite_hollow_log.png" width="32" height="32" alt="Tronco hueco de mezquite" title="Tronco hueco de mezquite"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/orange_hollow_log.png" width="32" height="32" alt="Tronco hueco de naranjo" title="Tronco hueco de naranjo"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/palm_hollow_log.png" width="32" height="32" alt="Tronco hueco de palmera" title="Tronco hueco de palmera"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/purpleheart_hollow_log.png" width="32" height="32" alt="Tronco hueco de palo morado" title="Tronco hueco de palo morado"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/palo_verde_hollow_log.png" width="32" height="32" alt="Tronco hueco de palo verde" title="Tronco hueco de palo verde"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/pine_hollow_log.png" width="32" height="32" alt="Tronco hueco de pino" title="Tronco hueco de pino"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/blue_stain_pine_hollow_log.png" width="32" height="32" alt="Tronco hueco de pino azulado" title="Tronco hueco de pino azulado"> <sub>Tronco hueco de roble</sub> <sub>Tronco hueco de roble oscuro</sub> <sub>Tronco hueco de roble pálido</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/willow_hollow_log.png" width="32" height="32" alt="Tronco hueco de sauce llorón" title="Tronco hueco de sauce llorón"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/sequoia_hollow_log.png" width="32" height="32" alt="Tronco hueco de secuoya gigante" title="Tronco hueco de secuoya gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/sumac_hollow_log.png" width="32" height="32" alt="Tronco hueco de zumaque" title="Tronco hueco de zumaque"> <sub>Tronco hueco de álamo amarillo</sub> <sub>Tronco hueco de álamo naranja</sub> <sub>y 4 más</sub>

<details><summary>Los números (para los curiosos)</summary>

- Los usos de la azuela: 250, los de una herramienta de hierro. — **250**
- Qué tan buena es para encantar: 14, la del hierro. — **14**
- Cuántos ticks se sostiene el clic derecho para ahuecar: 40 (dos segundos). — **40**
- Cuántos ticks menos por cada nivel de Eficiencia: 5. — **5**
- Lo más delgado que el hacha deja un tronco caído: medio ancho 2 (4 px, una rama). — **2**
- Las virutas de cada hachazo que adelgaza un tronco caído: 1 (0: sólo los leños). — **1**

</details>

## Los biomas fríos: siempre helados, o fríos con una temporada cálida; la nieve pareja y los pájaros que se van del frío

La nieve dispareja entre chunks y que se iba llenando poco a poco; y que las aves migratorias se vayan del frío. Cada bioma tiene una clase por su fila de la tabla de las estaciones, por cuántas de sus estaciones ponen nieve: en las cuatro, siempre helado (el tipo nuevo «helado»: los picos de hielo, los picos helados y escarpados, las laderas nevadas, el océano helado y el profundo, el casquete de hielo; un bioma de otro mod de temperatura -0,6 o menos); en dos o tres, frío con temporada cálida (el tipo «nevado», rehecho: la llanura y la taiga nevadas, la arboleda, la playa nevada, el río helado, la tundra húmeda y el desierto polar; otro mod con c:is_snowy o hasta 0,15); en una, templado; en ninguna, cálido. Siempre helado: nieve hasta el tope, hielo y el pasto dormido todo el año; no nace ninguna planta (las listas de biomas del zacatón, el enebro, la yareta, el lirio de Mount Cook y el loto de nieve los dejan fuera; el loto pasa a la arboleda y los picos pedregosos), el polvo de hueso no pone ninguna en los suelos del mod, y ningún pájaro anida. Frío con temporada cálida: otoño e invierno bajo toda la nieve, con el agua congelada, los árboles de hoja caduca pelados y el pasto dormido; primavera y verano sin nieve ni hielo, el pasto, el zacatón y las flores fuera; los pájaros anidan sólo en primavera y verano. La nieve: después de un cambio de estación, durante 100 tics (5 s, bajo la pantalla de la estación) la ola que pone los chunks cargados toma 20 ms por tic en vez de 8 (SeasonWave), y donde las estaciones van por fases un hueco en la nieve se llena de una vez cuando le nieva. Los pájaros: en el otoño y el invierno de un bioma frío (todo el año en uno siempre helado), por el lugar de su casa, se quedan guardados en ella las aves de verano y las que dejan el agua helada y la nieve; en un bioma templado éstas pasan el invierno. Las residentes (cuervos, urracas, carboneros, búhos, pájaros carpinteros, cotorras) nunca se van.

<details><summary>Los números (para los curiosos)</summary>

- Lo que la ola de las estaciones puede tardar por tic justo después de un cambio de estación. — **20000000**
- Cuántos tics después de un cambio va la ola a ese paso (100: 5 segundos, bajo la pantalla de la estación, que dura 6 como mucho). — **100**

</details>

## El carpintero te lleva al árbol hueco

Dale un insecto con la mano a un carpintero (una larva, un escarabajo, un grillo o un chapulín: la etiqueta mycorrhiza:woodpecker_food; acércate agachado con el insecto en la mano y no se espanta): se lo come (un corazón) y, si hay un árbol hueco cerca (un hueco grande en un tronco, a 64 bloques o menos), te lleva a él: vuela de árbol en árbol hacia allá, a lo más doce bloques cada vuelo, y en cada tronco te espera hasta que llegas a diez bloques. En el árbol hueco se queda y busca comida como siempre. Al jugador que guía no le tiene miedo. Se rinde a los tres minutos, si te quedas a más de 40 bloques, en su tarde, con lluvia o si otro jugador lo espanta. Si no hay árbol hueco cerca, sólo se come el insecto.

**Qué puedes hacer:**

- **insecto en la mano (larva, escarabajo, grillo, chapulín)**: se lo come y te lleva al árbol hueco más cercano

<details><summary>Los números (para los curiosos)</summary>

- Qué tan lejos busca el árbol hueco (64 bloques). — **64**
- Cuánto dura la guía antes de rendirse (3600 ticks: tres minutos). — **3600**

</details>

## Las colonias de murciélagos y su guano: salen al atardecer a cazar sobre el agua y vuelven al amanecer

Una colonia es un lugar: el techo de roca de una boca de cueva. Al generar terreno nuevo, en las colinas y los bosques (nunca en tierras heladas), uno de cada tres chunks busca una boca de cueva (aire bajo la piedra a no más de 28 bloques de la superficie, el cielo abierto a 8 bloques o menos en línea recta, un techo a dos bloques o más) y pone en su suelo de 1 a 3 capas de guano del mundo. Con el primer turno al azar de ese guano se funda la colonia del techo que tiene encima, con 4 a 8 murciélagos (nunca a menos de 32 bloques de otra); el guano que pone un comando o el jugador no funda nada. Los murciélagos son los de vainilla, de verdad (se pueden golpear, matar, oír), pero sólo existen mientras un jugador está a menos de 48 bloques; si no, la colonia es sólo su número (no se guardan con el chunk; nunca más de 48 en un mundo). De día cuelgan del techo, la cabeza contra la roca. Al atardecer salen uno tras otro por la salida de la cueva, vuelan al agua cercana (o al campo abierto si no hay) y cazan en zigzag: van tras las polillas, los mosquitos, los jejenes y las efímeras del mod y se las comen. Con lluvia no salen. Un murciélago matado es uno menos; una colonia de dos o más tiene uno más un día de cada tres, hasta 8. Bajo la colonia se junta guano: una capa al día (dos con 6 murciélagos o más), hasta 8 capas, y luego se derrama a los lados; un chunk que no estuvo cargado cuenta 8 días cuando mucho. La capa de guano se rompe con cualquier herramienta y da un guano por capa; una pala la raspa de capa en capa (un guano, la pala se gasta). El guano es el fertilizante de nitrógeno de siempre (ver «fertilidad»), y ahora 3 guanos y 1 carbón vegetal hacen 1 pólvora.

**Qué puedes hacer:**

- **cualquier herramienta o la mano, romper la capa de guano**: un guano por capa
- **pala, clic derecho en la capa de guano**: le quita una capa y sale un guano; la pala pierde un uso
- **matar un murciélago de la colonia**: la colonia tiene uno menos (crece otra vez despacio)

**Dónde la encuentras:** En las bocas de cueva de las colinas y los bosques (etiqueta has_bat_colonies; no en tierras heladas), uno de cada tres chunks, hasta 12 intentos por chunk; sólo en terreno nuevo.

**Objetos:** <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/guano.png" width="32" height="32" alt="Guano" title="Guano">

<details><summary>Los números (para los curiosos)</summary>

- Cada cuántos ticks un mundo revisa sus colonias: 20 (un segundo). — **20**
- Los murciélagos más que tiene una colonia: 8. — **8**
- Los murciélagos menos con que se funda una colonia: 4. — **4**
- Los murciélagos más con que se funda una colonia: 8. — **8**
- Ninguna colonia se funda a menos de estos bloques de otra: 32. — **32**
- Los murciélagos de una colonia están en el mundo mientras un jugador está a menos de estos bloques de ella: 48. — **48**
- Se quitan del mundo (quedan sólo como número) cuando ningún jugador está a menos de estos bloques: 96. — **96**
- Los murciélagos de colonia vivos a la vez en un mundo, como mucho: 48. — **48**
- La hora del reloj (0 a 23 999) en que empiezan a salir: 12 600 (al ponerse el sol). — **12600**
- La hora en que ya todos cazan: 13 800. — **13800**
- La hora en que vuelven a la colonia: 22 500. — **22500**
- La hora en que todos cuelgan otra vez: 23 600. — **23600**
- Al atardecer sale un murciélago más cada segundo una vez de estas: 2 (uno cada dos segundos, más o menos). — **2**
- El agua (o el campo abierto) donde cazan, a menos de estos bloques de la colonia: 40. — **40**
- Un murciélago que caza busca un insecto un segundo de cada tantos: 2. — **2**
- Los bloques alrededor en que busca el insecto: 6. — **6**
- A cuántos bloques del insecto se lo come: 1,5. — **1.5**
- Una colonia de dos murciélagos o más tiene uno más un día de cada tantos: 3. — **3**
- Una colonia de estos murciélagos o más deja dos capas de guano al día (si no, una): 6. — **6**
- Los días que se cuentan de una vez para una colonia cuyo chunk no estaba cargado: 8 (no más guano que el de 8 días). — **8**
- Hasta cuántos bloques sobre el guano se busca el techo de la colonia: 16. — **16**
- Hasta cuántos bloques bajo la colonia se busca el suelo donde cae su guano: 24. — **24**
- Hasta cuántos bloques alrededor de la colonia se busca la salida (el primer bloque que ve el cielo): 12. — **12**
- A cuántos bloques de su lugar se cuelga un murciélago que vuelve: 1,5. — **1.5**
- Hasta cuántos bloques bajo la superficie el mundo busca bocas de cueva para el guano: 28. — **28**
- La boca: el cielo abierto a no más de estos bloques, en línea recta de aire: 8. — **8**
- Hasta cuántos bloques hacia abajo se busca el suelo de la boca: 6. — **6**

</details>

## Modo naturalista: empezar con palitos y pedernal

Un ajuste del servidor (naturalist_mode, grupo Juego; vanilla de fábrica) con tres modos. Vanilla (0): como siempre. Naturalista (1): los troncos (etiqueta minecraft:logs, de vanilla y de otros mods) y las piezas del árbol de radio 3 o más (las que dan leños o troncos: ramas gruesas, troncos gruesos, troncos y ramas caídas) no avanzan al romperlos sin algo de la etiqueta minecraft:axes en la mano principal (el progreso es 0, en el cliente y en el servidor); las ramas de radio 1 y 2 (las que dan palos), las raíces, los cactus, las hojas y todo lo demás se rompe como siempre; un jugador en creativo nunca se detiene. La receta de vanilla de palos de tablones (minecraft:stick) desaparece: los palos salen de ramas, ramitas caídas, leños, juncos y arbustos (recetas del mod que ya había). Tallar: clic derecho con un pedernal en una piedra de la etiqueta mycorrhiza:knapping_stones (piedra, roca, pizarra, arenisca, las piedras sueltas del mod) suena a piedra y suelta esquirlas; uno de cada tres golpes gasta el pedernal y da una lasca de pedernal (al inventario, o al suelo si no cabe). La lasca sobre un palo es el cuchillo de pedernal; lasca e hilo (etiqueta mycorrhiza:net_string: hilo o fibra de lino) sobre un palo, el hacha de pedernal (minecraft:axes; 80 usos, velocidad 3, se repara con pedernal, Irrompibilidad y Eficiencia). El cuchillo (80 usos, también daña como una espada pequeña) con clic derecho en un pasto de la etiqueta mycorrhiza:knife_grasses lo corta y uno de cada dos cortes suelta un hilo; gasta un uso. Primitivo (2): todo lo anterior y además se ocultan los tablones de troncos (de vanilla y del mod: los tablones salen sólo de leños), las losas y escaleras de tablones de las 36 maderas, la mesa de trabajo y la antorcha de vanilla; aparecen el cuarto de tablón de cada madera (un tablón da 4; 4 cuartos en cuadro un tablón, 2 lado a lado una losa, 3 en escalón una escalera; arde como un palo pequeño, salvo las maderas del Nether), la mesa de dos troncos sobre dos palos y la antorcha de ocote (un leño de pino, abeto o pino azulado, con o sin corteza, sobre un palo: 2 antorchas); la antorcha de resina de pino sigue. Las recetas de otros mods nunca se tocan. Las recetas cambian con /reload o al abrir el mundo; la regla de la mano al momento (el servidor avisa a los clientes con el mensaje del clima, tipo 4). Los objetos existen en todos los modos; sólo sus recetas dependen del modo. Página «Modo naturalista» en el taller del Libellus de Herbis (se abre con un pedernal).

**Qué puedes hacer:**

- **la mano (o un cuchillo, un palo) en un tronco, modo naturalista o primitivo**: no avanza: hace falta un hacha
- **un pedernal en una piedra dura**: esquirlas y sonido de piedra; uno de cada tres golpes gasta el pedernal y da una lasca
- **el cuchillo de pedernal en el pasto**: lo corta; uno de cada dos cortes suelta un hilo
- **un tablón en la mesa, modo primitivo**: 4 cuartos de tablón; con ellos losas, escaleras y tablones

**Objetos:** <sub>Cuarto de tablón carmesí</sub> <sub>Cuarto de tablón de abedul</sub> <sub>Cuarto de tablón de abeto</sub> <sub>Cuarto de tablón de acacia</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/cork_oak_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de alcornoque" title="Cuarto de tablón de alcornoque"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/azalea_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de azalea" title="Cuarto de tablón de azalea"> <sub>Cuarto de tablón de cerezo</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/cypress_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de ciprés calvo" title="Cuarto de tablón de ciprés calvo"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/eucalyptus_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de eucalipto" title="Cuarto de tablón de eucalipto"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/rainbow_eucalyptus_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de eucalipto arcoíris" title="Cuarto de tablón de eucalipto arcoíris"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/guayacan_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de guayacán" title="Cuarto de tablón de guayacán"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/giant_mushroom_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de hongo gigante" title="Cuarto de tablón de hongo gigante"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/jacaranda_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de jacaranda" title="Cuarto de tablón de jacaranda"> <sub>Cuarto de tablón de jungla</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/lime_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de limonero" title="Cuarto de tablón de limonero"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/elfwood_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de madera de elfo" title="Cuarto de tablón de madera de elfo"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/majagua_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de majagua azul" title="Cuarto de tablón de majagua azul"> <sub>Cuarto de tablón de mangle</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/apple_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de manzano" title="Cuarto de tablón de manzano"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/mesquite_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de mezquite" title="Cuarto de tablón de mezquite"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/citrus_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de naranjo" title="Cuarto de tablón de naranjo"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/palm_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de palmera" title="Cuarto de tablón de palmera"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/purpleheart_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de palo morado" title="Cuarto de tablón de palo morado"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/palo_verde_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de palo verde" title="Cuarto de tablón de palo verde"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/pine_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de pino" title="Cuarto de tablón de pino"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/blue_stain_pine_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de pino azulado" title="Cuarto de tablón de pino azulado"> <sub>Cuarto de tablón de roble</sub> <sub>Cuarto de tablón de roble oscuro</sub> <sub>Cuarto de tablón de roble pálido</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/willow_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de sauce" title="Cuarto de tablón de sauce"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/sequoia_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de secuoya" title="Cuarto de tablón de secuoya"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/sumac_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de zumaque" title="Cuarto de tablón de zumaque"> <sub>Cuarto de tablón de álamo</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/fever_tree_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de árbol de la fiebre" title="Cuarto de tablón de árbol de la fiebre"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/ebony_quarter_plank.png" width="32" height="32" alt="Cuarto de tablón de ébano" title="Cuarto de tablón de ébano"> <sub>Cuarto de tablón distorsionado</sub> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/flint_knife.png" width="32" height="32" alt="Cuchillo de pedernal" title="Cuchillo de pedernal"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/flax_fiber.png" width="32" height="32" alt="Fibra de lino" title="Fibra de lino"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/flint_hatchet.png" width="32" height="32" alt="Hacha de pedernal" title="Hacha de pedernal"> <img src="https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/wiki/images/items/flint_flake.png" width="32" height="32" alt="Lasca de pedernal" title="Lasca de pedernal">

<details><summary>Los números (para los curiosos)</summary>

- Desde qué radio una pieza del árbol pide hacha: 3 (las que dan leños o troncos; las de 1 y 2 dan palos y se rompen a mano). — **3**
- Uno de cada cuántos golpes de pedernal da una lasca (y gasta el pedernal): 3. — **3**
- Uno de cada cuántos cortes de pasto con el cuchillo da hilo: 2. — **2**

</details>
