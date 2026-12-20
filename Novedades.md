# Novedades

*[Read in English](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/EN-Changelog)* · [Mycorrhiza](https://github.com/HugoAndresAmayaChairez/mycorrhiza/wiki/Home)

![Hábitats vivos](https://raw.githubusercontent.com/HugoAndresAmayaChairez/mycorrhiza/main/tienda/0.2.9-beta/es-0.png)

Sigue a una termita desde el termitero hasta un tronco caído. Busca el nido de una golondrina en la pared de un risco y vuelve al anochecer para ver cómo se pliegan los helechos. **Hábitats vivos** reúne esos encuentros en una actualización para Minecraft 26.3.

**Resumen** · 113 plantas con variantes, ocho que se pliegan de noche, nuevos nidos, recolección de insectos, despiece, ensambles de madera y un perfilador local. Las notas de desarrollo conservan diseños previos, incluidas las tiendas que se retiraron en la 0.2.2.

[Actualización ilustrada](https://github.com/HugoAndresAmayaChairez/mycorrhiza/blob/main/changelog/0.2.9-beta/es.md) · [Todas las revisiones](https://github.com/HugoAndresAmayaChairez/mycorrhiza/blob/main/NOVEDADES.md)

## 0.2.9-beta · Hábitats vivos

**Hábitats vivos · Al jugar**

- Las hojas conservan el color del bioma y la estación. Al dibujar hojas vecinas el cliente reutiliza la mezcla de color. Al explorar, el mod repite menos consultas de clima y reserva espacio para las ramas y copas de árboles grandes.
- En una partida local con comandos, el anfitrión puede usar `/myco perf jfr 90` para registrar 90 segundos o `/myco perf jfr stop` para terminar antes. El informe separa los ticks, los fotogramas, las pausas de Java y los intentos de soltar botín.

**Notas técnicas**

- Se reutilizan las fases discretas y la última transformación de color de cada hilo. El color base se vuelve a consultar. Las hojas fijadas con resina y las estaciones propias de una dimensión mantienen su cálculo.
- Las muestras de clima se comparten dentro de la tabla acotada de cada mundo e hilo cuando coinciden exactamente las coordenadas de la cuadrícula. Se sigue consultando el proveedor de biomas original. Las reservas para árboles conservan el orden de generación.
- El perfil opcional de Java omite los censos de objetos que fuerzan inspecciones de memoria. Requiere una JVM con JFR y no se inicia si ya hay otra grabación activa. Las llamadas de botín se observan sin modificar lo que sueltan los bloques.

## 0.2.8-beta (pruebas locales, sin publicar)

**Hábitats vivos · Al jugar**

- Al explorar, el mod hace menos trabajo al preparar las copas de los árboles y calcular las dunas. Conserva la forma de las copas, las flores y la distribución de la arena.
- Aves, mamíferos y reptiles consultan sus características más rápido. Los animales siguen aceptando los mismos refugios.

**Notas técnicas**

- Cada árbol reutiliza estados de hojas durante la planificación de su copa. El cálculo de las dunas reutiliza la dirección del viento en cada zona de 16 × 16 bloques y las posiciones relativas del muestreo circular.
- Las listas de especies se indexan por familia y variedad sin guardar entidades. La selección de refugios compara nombres completos sin dividir el texto en cada consulta. Se mantienen las alternativas para especies desconocidas.
- No se añaden estados de bloque, cambios al guardado, dependencias ni cambios en otros mods.

## 0.2.7-beta (pruebas locales, sin publicar)

**Hábitats vivos · Al jugar**

- En el perfil con estados bajo demanda, la madera y otros bloques compuestos ocupan menos memoria al cargar los recursos. Conservan la forma, la textura y los colores de cada pieza.

**Notas técnicas**

- Las piezas simples de modelos compuestos de Mycorrhiza comparten geometría y coordenadas de textura. Se reconstruyen al dibujarse por primera vez. El horneado inicial puede tardar más.
- Se conserva la representación original para diseños de datos desconocidos y para piezas de NeoForge con colores o normales personalizados. El ajuste de la JVM `-Dmycorrhiza.compactModels=false` desactiva solo esta optimización.

## 0.2.6-beta (pruebas locales, sin publicar)

**Hábitats vivos · Al jugar**

- Las ramas, la madera quemada y los troncos reutilizan formas de colisión. Los mundos conservan sus bloques, sus orientaciones y el comportamiento de las copas sólidas.
- Con los estados bajo demanda activos, el índice crece al explorar. El ajuste sigue siendo opcional.

**Notas técnicas**

- Las tablas grandes se reservan en páginas de 32 referencias. Al pedir una lista completa se libera el índice auxiliar. Las claves visuales de hasta 64 selectores se guardan en una máscara exacta.
- Se conservan los identificadores, propiedades y formatos de guardado y red. El diagnóstico opcional por familia cuenta estados y referencias sin generarlos. Los demás mods pueden adherirse por clase concreta.

## 0.2.5-beta (pruebas locales, sin publicar)

**Hábitats vivos · Al jugar**

- Los pastos, helechos, arbustos y plantas de orilla presentan variaciones de porte. En 113 tipos de planta hay al menos tres modelos distintos en alguna fase viva. Se conservan las formas que ya tenían más variantes. Los brotes pequeños aparecen junto a la mata adulta.
- El helecho águila, el de avestruz, el de canela, el espada, la hoja elegante, el pasto con trébol, la arveja de playa y el carpobroto recogen el follaje por la noche. Las plantas vecinas cambian poco a poco. La ocupación por insectos es independiente.
- La serpiente gira la cabeza gradualmente. El cuerpo y la cola siguen las esquinas más de cerca. Se comprueba la visibilidad antes de morder o lanzarse sobre una presa. Los geckos comprueban el espacio de todo el cuerpo al trepar.
- Si un ave recibe daño en mitad de una visita, da la vuelta desde donde está. Cuando se obstruye la entrada al nido, puede reintentar la aproximación desde fuera.

**Notas técnicas**

- Se hornean alternativas con la semilla de posición, sin guardar un número de variedad. Se añade la propiedad binaria open a ocho plantas durante todo el año. Solo se pliegan en verde y flor. El ciclo usa la hora del mundo, de 12600 a 23400 para la noche, y los ticks de planta. Una mata que cambia avisa a sus cuatro vecinas inmediatas en terreno cargado.
- Los apoyos de aves e insectos se recalculan por modelo y orientación. El generador puede repartirlos por bloques en varios procesos y reúne los resultados en el orden del registro.
- Se limita el giro de la serpiente a 18 grados por tick en movimiento continuo. El cliente comprueba articulaciones, enlaces e interpolación contra el terreno una vez por tick. En el simulador se prueban la trayectoria de la cabeza, las esquinas y el repliegue de las hojas. Queda la inspección visual en partida.

## 0.2.4-beta (pruebas locales, sin publicar)

**Hábitats vivos · Al jugar**

- La jaula de grillos tiene barrotes y pestillo. En el hotel se distinguen los tubos, la paja y las tablillas. Se ven las luciérnagas a través del frasco y la chispa en el agua. La vieira tiene forma de abanico.
- Hay tres formas de helecho águila, palma de abanico, llareta, naupaka, hortensia, copa de drácena y lobelia gigante en su etapa verde. La lobelia también cambia de postura al cerrar. Las copitas y los demás líquenes sobresalen del soporte.
- En flor, el cerezo muestra su copa rosa sin flores blancas suspendidas. Cambiaron las cortezas de manzano, cítrico, alcornoque, majagua y eucalipto. Las tablas de eucalipto son más cálidas.
- El tronco hueco de creativo mide un bloque de ancho. Las puertas de la muestra de maderas tienen las dos mitades.
- Si se obstruye la salida de un refugio cerrado, el animal espera. Las serpientes acortan la salida si hay una pared delante. Las aves tranquilas también muestran el recorrido de salida cuando hay un observador cerca.

**Notas técnicas**

- Las variantes se eligen por posición, sin añadir estados ni tareas periódicas. Infested indica ocupación por insectos. Se conservan la estacionalidad, las fases sin hojas y los dibujos del taller. El relieve de los líquenes se ancla a píxeles opacos a partir de cuatro píxeles de ancho.
- Se retira la capa adicional en cerezo y ramas, y las flores del resto se apoyan sobre caras expuestas al aire. El radio por defecto del tronco hueco pasa a ocho. Los que conservan su radio de origen siguen con ese tamaño.
- Al salir del refugio, el juego comprueba el volumen exterior del animal por tramos y evita cargar terreno. El nido conserva al ocupante si la boca está bloqueada en una salida normal. Falta confirmar la interpolación visual con el cliente.

## 0.2.3-beta (pruebas locales, sin publicar)

**Hábitats vivos · Al jugar**

- El golpeteo especial de la lluvia sobre hojas y el goteo posterior se oyen bajo la copa. Al subir por encima vuelve la lluvia normal. En bosques densos los insectos se escuchan un poco más de día.
- Al copiar un ensamble en creativo se toma la pieza a la que apunta el jugador más próximo que lo esté mirando.
- El centro local reúne las notas de cada revisión y los comandos para recorrer los hábitats.

**Notas técnicas**

- Se comparan las alturas de la columna con hojas y sin ellas. Las gotas en vuelo comprueban de nuevo la posición del oyente al caer. El goteo de cuevas sigue separado. La ganancia diurna de los insectos en bosque cerrado pasa de 0.85 a 0.96 sin aumentar el número de voces.
- El selector de piezas consulta las formas de la celda y resuelve el objeto de la especie para ramas acostadas. Se actualiza la tabla de puntos de apoyo de los nuevos modelos.

## 0.2.2-beta (pruebas locales, sin publicar)

**Hábitats vivos · Al jugar**

- Busca un termitero natural con tiempo seco. Dos obreras salen incluso de día. De noche pueden salir seis. Si hay un tronco caído a dos bloques y el camino está libre, parte de la colonia se dirige a él.
- Con `/myco showcase habitats` recorre un termitero con madera, una trampa de hormiga león, un avispero y la muestra de aves y mamíferos. En `/myco showcase insects` se ven los tres refugios y el muestrario de bloques de bichos. Los dos comandos cambian el terreno.
- El helecho águila tiene dos siluetas verdes con frondas jóvenes. El helecho espada y tres pastos varían de tamaño.
- Los generadores de bichos están juntos en su pestaña. Usa el del cangrejo sobre suelo firme y el del cangrejo de río en agua de hasta tres bloques de profundidad.
- Al retirar un muslo de pollo desaparece la pata. Las maderas se agrupan por pieza y el coco gigante pasa a cocina.
- Se retiraron las cinco tiendas de campaña. Conserva una copia de los mundos de prueba antes de cambiar de versión, porque los bloques y objetos de tienda pierden su registro.

**Notas técnicas**

- La ruta de las termitas se calcula al descubrir el refugio con hasta cuatro direcciones en terreno cargado. Se conserva la misma población, con las mismas capturas. Los termiteros decorativos siguen vacíos.
- Las variantes vegetales usan selección de modelo por posición y reutilizan texturas. El número de estados se mantiene.
- La segunda pasada de carne omitirá la gallina para evitar que la geometría aplanada del pie se dibuje en la cadera. NeoForge evita reutilizar la geometría entre ensambles de igual número de piezas.
- Los nuevos huevos usan el sistema de visitantes temporales y comprueban el suelo o el lecho. Se retiraron del registro y de las recetas las tiendas.

## 0.2.1-beta (pruebas locales, sin publicar)

**Hábitats vivos · Al jugar**

- Las golondrinas risqueras buscan paredes de roca o mampostería. Los avisperos necesitan un techo que toque el tallo. Los farolitos de los troncos ya no brotan en el bosque oscuro.
- El polipodio se agarra al tronco con un rizoma. La araña saltarina tiene ojos prominentes y la cabeza cerrada. El escarabajo de tierra tiene seis patas.
- Puedes combinar ramas en las esquinas y cuartos de tronco de maderas distintas. Rompe la pieza que miras para conservar las demás.
- Prueba `/myco showcase plants`, `logs`, `woods`, `insects` o `habitats` en un terreno de pruebas. Junto a un ave de muestra usa `/myco showcase animate look`.

**Notas técnicas**

- Para las uniones nuevas se comparten 14 estados. Las piezas y sus maderas se guardan en la celda compuesta. La geometría se calcula al editar o cargar.
- La generación y la colocación comprueban el soporte del nido. Se comprueba el bioma de destino del farolito también al propagarse. Se conservan los farolitos existentes.
- Las animaciones se solicitan al ave sin IA más próxima a ocho bloques o menos. Las acciones dependen de la especie.

## 0.2.0-beta (pruebas locales, sin publicar)

**Arreglos**

- Usa un reloj sobre un cuerpo para ver el peso y cuánto le queda en su estado actual. Con la mano principal vacía, el reloj en la otra mano permite examinarlo sin recogerlo ni bajarlo del gancho. El tiempo en el inventario cuenta a ritmo normal. El hielo empieza a conservarlo cuando lo colocas.
- Las garzas y las polillas se inclinan al girar. El ritmo del aleteo varía entre polillas. Las palomas ajustan las pausas y las reverencias a la duración del arrullo.
- Al obtener carne de una hormiga del nido o un ala de una luciérnaga del arbusto, queda un ejemplar menos, igual que al capturarlo vivo.
- La búsqueda de hogares de aves y luces para polillas se reparte entre varios ticks cuando falta tiempo. Las orugas buscan alimento y sitios para su capullo en terreno ya cargado.
- Agáchate y usa la mano vacía sobre un cuerpo colgado para bajarlo sin romper el gancho. Si necesita más espacio, aparece un aviso. Los cuerpos pesados se deslizan menos, los que flotan se mecen y los huesos colgados se agrupan junto al gancho.
- La lluvia cambia sobre metal y tela. Prueba a entrar bajo un techo de cobre o una tienda mientras llueve. Se han ajustado los sonidos pendientes al cambiar de mundo.
- Las palomas, el nínox boobook y el zumbador rufo varían ligeramente la voz de un individuo a otro y entre llamadas. El tipo de llamada, la alerta y la lluvia pueden modificar el tono o las pausas.
- Veinte modelos de aves ahora tienen dedos o palmas. Las palomas cabecean al andar y recogen las patas en vuelo. Las garzas y otras aves acuáticas despliegan las alas al frenar. Se ajustaron los ojos de seis aves y los picos del hornero, la golondrina y el tejedor.
- Los aleteos y varias llamadas de vuelo siguen al ave. Se corrigieron los turnos de canto, el silencio y la atenuación al atravesar paredes.
- Mejoraron los apoyos de la nutria, el ratón, el erizo, el tlacuache, los gecos y las lagartijas. Se corrigió la unión del cuello de las serpientes. Se retocaron 23 modelos de bichos y 16 iconos del inventario.
- Los cuerpos caen al romper el gancho, rebotan menos en el agua y necesitan espacio para colgarse. El gancho evita atraerlos a través de paredes.
- Al explorar se reutilizan más cálculos del clima y se evitan recorridos repetidos del terreno. Al soltar un bicho se comprueban primero los lugares más cercanos.
- Los cangrejos tienen ocho patas con volumen y dos ojos elevados sobre el caparazón. Se recuperaron las texturas de la termita, la hormiga león y la avispa de papel en los modelos 3D.
- Las lechuzas evitan comprobar rutas y nidos en terreno descargado y respetan las presas protegidas durante el vuelo. El búho pescador vuelve con el pez a su percha. Las polillas buscan luces y lugares de puesta en zonas disponibles.
- Al regresar enseguida de otra dimensión se recuperan los bichos soltados, las luciérnagas y la vida de la madera. En grupos muy numerosos se mantienen las capturas recientes.
- La tabla de alimentos incluye los cortes, las sopas, el caracol y los alimentos acuáticos. Se corrigieron los valores de los jarabes.
- El taller permite observar los modelos en paisaje, a distintas distancias y con varias iluminaciones. Se corrigieron los ejes de las animaciones, el reflejo de las alas y la elección de modelo y piel.

- Las aves esperan a que la zona del nido esté disponible antes de intentar entrar. Se agilizó la selección de los animales activos en grupos grandes. La comprobación de hielo y clima en las orillas evita pedir terreno pendiente de carga.
- Las garzas extienden las puntas de las alas, recogen el cuello y frenan al aterrizar. Se ajustaron los ojos de 16 especies, el parpadeo al dormir, las animaciones de búhos, martines pescadores y ruiseñores, el aspecto de seis polillas y los retratos de las lagartijas.
- Los huevos de grupo guardados en la primera beta conservan la selección de especie por bioma. Los bloques e inventarios antiguos del nopal se leen como madera, pencas o raíces actuales. Su forma puede cambiar.
- Al despiezar agachado se gasta un uso de la herramienta por pieza. Si se rompe puedes continuar con otra. El gancho da prioridad al cuerpo más cercano. Se retocaron el gancho, los cortes, las animaciones y la compatibilidad de la codorniz con otras cocinas.

**Insectos y bichos**

- En creativo hay 70 huevos generadores propios. Con la red sigues capturando ejemplares vivos que puedes soltar.
- Con un clic derecho sobre un insecto con cuchillo, hacha o espada recoges carne, quitina o un ala, según el insecto. La carne sirve de carnada, alimenta gallinas y se puede asar. Tres piezas de quitina dan polvo de hueso y dos alas dan tinte azul claro.

**Otros arreglos**

- El taller reconoce los 36 modelos de animales y separa las pieles de las polillas de las de sus orugas. Los visores de recetas ya muestran los nombres de los grupos de ingredientes nuevos, como los cortes de carne.

- Se corrigió un cierre al dibujar cuerpos de animales. Cada corte tiene su dibujo crudo y asado, y los cuerpos que llevas a mano se reconocen por las ataduras.
- Ahora puedes ajustar el volumen de las chicharras por separado y la población de insectos por especie y bioma. El sonido de los insectos sigue su posición y se atenúa al alejarte.
- Los leños que sumas con Shift ya no se parten por bloques: una H o cualquier figura continua queda de una pieza, y sólo se ve corteza donde un leño no toca nada. Un leño sumado se une sólo por sus lados; los demás del bloque quedan como estaban.
- La nieve de una estación ya no se ve dispareja: al cambiar la estación, la tierra que ves queda puesta mientras está la pantalla de la estación (antes unos chunks lejanos seguían cambiando después), y un hueco en la nieve se llena de una vez cuando le nieva, no capa por capa.
- El zacatón, el enebro, la yareta, el lirio de Mount Cook y el loto de nieve ya no nacen en las laderas nevadas ni en los picos escarpados: siguen en la arboleda, los picos pedregosos y las colinas ventosas. El loto de nieve pasa a la arboleda y a los picos pedregosos. Sólo en tierra nueva.
- Los cuerpos de los animales pesan lo que el animal de verdad (un cerdo 200 kg, una vaca 650, una gallina 2.5; la caza del mod según su especie), ya no según el tamaño de su modelo, que hacía a la cabra más pesada que la vaca. En la mano hasta 20 kg (aves y caza menor); con correa a pie hasta 300 (oveja, cabra, cerdo, llama, burro); una vaca, un hoglin, un caballo, una mula o un camello sólo desde una silla de montar.
- En un animal colgado, corta arriba para sacar una pierna y abajo para sacar una paleta. Los cuerpos pesados requieren una montura ensillada. Las tolvas recogen también los cuerpos que ya estaban en el suelo. Al golpear un cuerpo cuyo botín se reparte en tres cortes, recibes sólo lo que quedaba.

**Nuevo**
- Medio leño: con un hacha, en un leño pelado que está solo en una esquina de su bloque, cortas la mitad a la que apuntas y queda medio leño, para detalles. Al romperlo te devuelve su leño entero.
- Ramas cruzadas: usa una rama sobre el costado de una rama acostada del mismo árbol y las dos se cruzan en el mismo bloque, en el suelo, en una pared o en el techo. Al romperla sale una rama y la otra se queda.
- **Descuartizar:** un animal que matas deja su cuerpo en el suelo. Golpéalo y suelta su botín al momento, como siempre; o descuartízalo con clic derecho y un cuchillo, una espada o un hacha: cada clic corta la pata más cercana, que desaparece del cuerpo, y da piezas nuevas (pierna y paleta de cerdo, de res y de cordero, pierna y costillas de cabra, muslo de pollo, panceta, costillas de res) además de la carne de siempre, más comida que el botín vanilla. Agachado, todo de una vez. La caza menor del mod (paloma, pato, codorniz, ardilla, tlacuache, serpiente) da su carne entera de un corte, y un animal de otro mod reparte su botín en tres cortes. Los cuerpos pequeños se cargan en la mano; los demás se arrastran con una correa (una vaca, un hoglin, un caballo o un camello sólo desde una silla de montar). Nuevos: el cuchillo de pedernal y el gancho de carnicero, que cuelga bajo un bloque: un cuerpo colgado da huesos, una pieza más y dura el doble. Un cuerpo dura un día fresco, luego se oscurece y su carne se pudre, a los tres días quedan huesos y a los cinco nada; el frío lo conserva y el fuego lo asa. Las crías, las mascotas y lo que cae sobre una tolva no dejan cuerpo, y pasados 12 cuerpos juntos el botín cae como en vanilla, así las granjas no cambian. Se apaga en los ajustes («Cuerpos»).
- La nutria, las lagartijas, los gecos, las serpientes y el ratón de campo tienen ahora su modelo en Blockbench (en el taller de arte, como las aves): su forma y sus poses quietas (la nutria enroscada, flotando y comiendo; la lagartija tomando el sol, descansando y en la pared; el ratón royendo y sentado; la serpiente amenazando) se pueden retocar ahí. En el juego se ven y se mueven igual que antes.
- Los biomas fríos se dividen en dos: los siempre helados (las laderas nevadas, los picos helados y escarpados, los picos de hielo, el océano helado y el casquete de hielo) tienen nieve y hielo todo el año y ahí no nace ni crece ninguna planta; los fríos con una temporada cálida (la llanura y la taiga nevadas, la arboleda, la playa nevada, el río helado, la tundra húmeda y el desierto polar) pasan el otoño y el invierno bajo toda la nieve, con el agua congelada y el pasto escondido, y en primavera y verano se quedan sin nieve y salen el pasto y las flores.
- Algunos pájaros se van del frío: en el otoño y el invierno de un bioma frío los de verano (el pechiazul, el ruiseñor, el cuco y los demás) y los que dejan el agua helada (el ánade real, las garzas real y azulada, los martines pescadores común y norteño, el zorzal robín, la gaviota reidora, la tórtola huilota) se quedan guardados en su casa y vuelven en primavera. Ahí los pájaros sólo anidan en la temporada cálida, y en un bioma siempre helado ninguno anida. Los cuervos, los carboneros, los búhos y los pájaros carpinteros se quedan todo el año.
- Las flores de la majagua azul cambian de color con la hora, como las reales: abren amarillas en la mañana, se ponen naranjas a mediodía y rojas en la tarde y la noche; a la mañana siguiente caen y abren otras en otros lugares de la copa.
- El cerezo, la jacaranda y el palo verde llevan flores dibujadas que salen de su copa mientras está en flor en primavera, como las de la majagua: rosas que se vuelven blancas en el cerezo, campanas lilas en la jacaranda y florecitas amarillas en el palo verde.
- El hongo de repisa lanza: párate encima y se va doblando; a los cuatro segundos te avienta hacia donde apunta, y si saltas antes te avienta con la fuerza que lleve (la mitad a los dos segundos). Los objetos que caen encima esperan cargados hasta que una señal de redstone los lanza. Agachado no carga.
- El hongo de repisa también es repisa: pon encima una maceta, un farol o una vela y se queda plano con la cosa arriba; con hilo se queda fijo así aunque no tenga nada.
- Los troncos huecos se encuentran: muchos árboles secos del mundo son huecos (uno de cada tres de tronco grueso), con un hueco grande al pie, y al caer sus troncos gruesos quedan huecos (los leños y ramas no). Dentro de un tronco hueco caído se puede poner una maceta (y una planta en ella), un hongo o una flor; con la mano vacía se saca.
- Dale un insecto a un carpintero (larva, escarabajo, grillo o chapulín; acércate agachado con él en la mano): se lo come y te lleva, de árbol en árbol, al árbol hueco más cercano, esperándote en cada tronco. Los árboles huecos tienen también su hueco de carpintero.
- Bosques más tupidos: los helechos, los arbustos y las matas de bayas que están juntos cierran el hueco entre ellos con una mata más chica de la misma planta, así que una fila se ve como un matorral y no como plantas sueltas. También el helecho y los arbustos de vanilla. Se puede apagar en Rendimiento → «Matorrales».
- Plantas de pared: seis plantas que salen de la piedra, de los muros viejos y de la corteza, de varios continentes: el culantrillo menor en las juntas de la piedra, el polipodio en los troncos y rocas con musgo, el helecho lengua de Japón y China, el ombligo de Venus y la palomilla de muro en los muros viejos, y el alcaparro en las paredes de las tierras secas. Cada una con sus estaciones; el polvo de hueso pone otra en la misma pared. El culantrillo menor y el polipodio hacen el jarabe de culantrillo en la olla, el helecho lengua el té de cola de caballo, el ombligo y la palomilla van en la sopa verde, y del alcaparro en flor se cortan las alcaparras, que se comen.
- Colonias de murciélagos: en las bocas de cueva del mundo duermen murciélagos de verdad colgados del techo (de 4 a 8 por colonia). Al atardecer salen uno tras otro, vuelan al agua cercana (o al campo abierto) y cazan polillas, mosquitos, jejenes y efímeras; antes del amanecer regresan y se cuelgan otra vez. Con lluvia no salen. Si matas uno, la colonia tiene uno menos; una colonia de dos o más crece despacio. Sólo en tierra nueva.
- Guano: debajo de cada colonia se junta guano, una capa al día (dos con 6 murciélagos o más), hasta un bloque entero. Rómpelo o ráscalo con una pala: cada capa da un guano (el fertilizante de nitrógeno). Nueva receta: 3 guanos y 1 carbón vegetal hacen 1 pólvora.
- Bichos nuevos: la mantis religiosa en las flores (quieta, y de vez en cuando lanza las patas delanteras), el insecto palo tendido en las ramas delgadas de la selva (casi no se ve hasta que se mueve, de día y de noche), cucarachas de bosque sobre el mantillo y los troncos caídos de noche, sólo donde no llega la luz de una antorcha, la araña saltarina que brinca sobre troncos, tocones y piedras con sus ojos grandes, y escarabajos giradores que dan vueltas en el agua quieta junto a los nenúfares y se dispersan cuando te acercas. Cada uno se atrapa con la red o con la mano y es su propio objeto; las gallinas se los comen y van a la composta.
- Los renacuajos se atrapan: soltados en el agua son renacuajos de verdad que crecen hasta ser ranas. La mantis soltada en un cultivo, un arbusto de bayas, un brote o una flor se queda ahí cuidándolo y las plantas de alrededor crecen un poco más rápido; la cucaracha, el escarabajo girador y el renacuajo sirven de carnada en la caña de pescar. Pájaros, ranas, erizos y tlacuaches se comen a los nuevos bichos.
- **Aves que construyen su nido:** el hornero hace su horno de barro encima de una rama, un poste o una cerca; la golondrina común pega su taza de barro bajo un techo (también el de tu casa) y la golondrina risquera hace colonias de calabacitas de barro bajo los riscos; el tejedor cogullado cuelga colonias de bolas de pasto tejido en los árboles de la sabana y el tejedor republicano hace un pajar comunal bajo la copa de una acacia. Construyen sus nidos a la vista, rato a rato, en uno o dos días de juego; rotos dan bolas de arcilla, hilo o pasto seco, y con Toque de seda el nido mismo, que puedes poner para que una pareja lo tome.
- Polillas en la tierra del invierno: seis especies de todo el mundo que vuelan de noche hacia las antorchas y las lámparas, nunca atacan, ponen orugas en la madera de los ébanos y cuelgan sus capullos; el capullo vacío da hilo y sus escamas sirven para tinta luminosa y tinte gris claro.
- Escaleras de mano de cada madera (36): se sostienen solas, sin pared detrás; se apilan y se mezclan maderas en la misma columna. Con Shift sobre una escalera se agrega otra arriba de la columna si miras hacia arriba, o abajo si miras hacia abajo, como el andamio. Receta: seis palos alrededor de una tabla de la madera, salen tres.
- Tiendas de campaña de las cinco lanas con que nacen las ovejas (blanca, gris claro, gris, negra y café, según el clima de donde nacen): se duerme en ellas como en una cama y fijan el punto de reaparición. Receta: cinco lanas de un color y un palo.
- Jarrones a la medida en la mesa de alfarero: un jarrón y un bloque de terracota teñida o vidriada le dan ese cuerpo (16 colores y 16 vidriados); un fragmento y un material (cuarzo, hierro, oro, esmeralda, lapislázuli, diamante, amatista, redstone, cobre, netherita o resina) dan el fragmento con sus líneas incrustadas de ese color, como los adornos de armadura, y la tinta luminosa las hace brillar en la oscuridad. La rueda de la mesa gira cuando sacas una pieza.
- Las cuevas de azufre tienen luz propia: colonias grandes de hilos de gusano de luz que cuelgan del techo en líneas de hasta 8 bloques, con sus gusanos brillando arriba, y mocos de cueva (colonias de bacterias del azufre) que gotean del techo con una luz tenue.
- Los hilos de gusano de luz de las cuevas comunes cuelgan ahora en líneas de 1 a 4 bloques, y el hueso molido los alarga hasta 8.
- El bloque de azufre es un fertilizante: en la tierra de cultivo o en su cultivo la abona (fertilizante mineral, azufre), como el guano o la ceniza.
- Hogares de insectos nuevos: termiteros de tierra roja de dos o tres bloques en la sabana, las tierras baldías y la selva seca, con termitas que salen de noche alrededor de su base (se atrapan con la red o la mano); los troncos caídos cerca de un termitero se pudren tres veces más rápido. Al romperlo da arcilla y termitas (con toque de seda, el termitero).
- Hormigas león: hoyos en forma de embudo en la arena seca bajo árboles y salientes, con la larva al fondo; de día una hormiga cae de vez en cuando y ya no sale. La larva se saca con la mano, una pala o la red, y puesta en arena a la sombra cava su hoyo otra vez. Avisperos de papel colgados bajo ramas, hojas y aleros (también de tus techos): si los tocas salen avispas y pican un poco (nunca te matan; el humo de una fogata las calma); roto da papel. Termitas y larvas sirven de carnada y comida de gallina; carpinteros y equidnas comen termitas, el cenzontle avispas.
- Modo naturalista (ajuste del servidor, en Juego; de fábrica, vanilla): en «naturalista» los troncos y las ramas gruesas piden hacha, los palos salen de ramas, ramitas, leños y arbustos (no de tablones) y el pedernal se talla en una piedra para sacar lascas: con ellas, un cuchillo de pedernal (corta el pasto y a veces da hilo) y un hacha de pedernal. En «primitivo», además, los tablones salen sólo de leños, las losas y escaleras se arman con cuartos de tablón, la mesa de trabajo se hace con troncos y palos y las antorchas con resina u ocote (un leño de pino o de abeto). Con su página en el Libellus de Herbis.

## 0.1.6-beta (10 de diciembre de 2026)

**Arreglos**

- **Arreglo:** el zacatón y el enebro ya no crecen en la llanura nevada (Snowy Plains). El zacatón queda en la montaña (laderas nevadas, arboleda y colinas ventosas) y el enebro en los bosques fríos y la montaña. Solo en tierra nueva.
- Los troncos caídos del bosque que pelas, adelgazas o ahuecas tú quedan limpios: sin bichos en ese momento; la vida del tronco les llega con los días, como a un árbol talado.
- Las hormigas cortahojas que no encuentran un árbol ya no sacan hojas de la nada: dan su vuelta alrededor del hormiguero y regresan sin nada.
- Los modelos de los animales ya no tienen caras que parpadean: se acabaron las rayas que temblaban donde la cabeza, las alas, las patas o la cola se juntan con el cuerpo, y entre las piezas de la serpiente. Los picos de la paloma, la abubilla, la codorniz, la garza, la oropéndola, el cuco y el martín pescador ya no quedan separados de la cabeza por una rendija, ni las patas de atrás de la nutria de su cadera. Las formas y los dibujos no cambian.
- Los pájaros ya no se lastiman con los sombreros de los hongos gigantes: al subir y al bajar se paran encima en vez de atravesarlos, y ningún pájaro se ahoga dentro de un bloque.
- Las ardillas, los gecos y los demás animales que están en un árbol que talas ya no desaparecen cuando empieza a caer: se sueltan del tronco, saltan hacia un lado y huyen corriendo o volando. Los que estaban dentro de un nido del árbol salen y buscan otra casa, y los bichos de su corteza y de sus hojas se van volando a otra planta.
- Las flores de la majagua azul ya no son un dibujo pegado a las hojas: salen de la copa como piezas, con su cáliz verde, pétalos gruesos y la columna con la punta roja hacia afuera, en las caras de afuera de la copa (arriba y a los lados), y algunas son botones cerrados.
- Las flores del naranjo y del limonero se ven de lado y desde abajo: cuelgan de un tallito con su cáliz verde, pétalos blancos gruesos y estambres amarillos. La frutita verde que les sigue cuelga también de su tallito: la del naranjo más grande, la del limonero más oscura para que se vea sobre sus hojas claras.
- Los troncos huecos que pones tú (desde la mano, o los que la azuela hace de un tronco que pusiste acostado) ya no se caen cuando rompes lo que tocan: se quedan donde los pusiste, como cualquier bloque.
- A los troncos caídos que pones tú ya no les sale musgo ni hongos y ya no se pudren: se quedan como los pusiste. Sólo los del mundo (los del bosque y los de los árboles que caen) viven como madera muerta.
- Los troncos caídos que pone un comando (/setblock, /fill, /give) o una estructura ya no se llenan de bichos: cuentan como puestos por ti.
- Un tronco hueco que pusiste, roto con cualquier herramienta, da su tronco hueco tal como lo pusiste y nada más: ni hongos ni leños. Los del bosque dan lo de antes (con Toque de seda, su tronco hueco).
- En un tronco caído pelado ya entra la corteza de otro árbol: uno hueco se vuelve el tronco hueco de ese árbol, y uno macizo, un tronco de su madera acostado con esa corteza, como uno que pusiste y vestiste.
- Los árboles caídos pequeños ya no se llenan de bichos: un árbol talado tiene menos lugares con escarabajos, cochinillas y demás mientras más chico es (uno joven de tres piezas, sólo su tocón); los grandes, igual que antes. Los troncos caídos y los tocones del mundo que son cortos y delgados casi nunca tienen bichos; los largos y gruesos sí.
- Las aves ya no se lastiman con las espinas: ni el cactus, ni los arbustos de bayas, ni las zarzas y plantas con espinas del mod, ni las púas del erizo.
- Las flores de la majagua azul vuelven a ser dibujos planos, como las flores del suelo: hibiscos de frente, de tres cuartos, chicos y botones, en tarjetitas apenas despegadas de las hojas de afuera de la copa, algunas un poco giradas.
- Las orquídeas ya florecen: en la selva tienen flores en primavera, verano e invierno, y sólo hojas en otoño, tanto las que pones como las que crecen en los árboles. Antes se veían siempre sin flores.

**Nuevo**

- Taller de arte: todo lo que se ve del mod queda en una sola carpeta que se abre con Blockbench (dibujos, modelos y animaciones de los animales). Lo que se cambia a mano se nota solo, gana sobre lo generado y queda anotado. En el juego no cambia nada.
- **La azuela:** una herramienta nueva para ahuecar troncos: dos lingotes de hierro y un palo, como una azada de mango corto. Mantén el clic derecho unos dos segundos sobre un tronco caído de 12 píxeles o más, con o sin corteza: saltan astillas, queda hueco para siempre y suelta su corazón (un leño sin corteza y virutas). También ahueca un tronco que pusiste acostado. Se gasta como una herramienta de hierro, se repara con hierro y acepta Irrompibilidad, Reparación y Eficiencia (con Eficiencia tarda menos).
- **El hacha adelgaza los troncos caídos:** ya no los ahueca. Primero les quita la corteza, como antes; en uno pelado, cada hachazo lo adelgaza un pixel por lado hasta el ancho de una rama y suelta una viruta, y un leño sin corteza cuando el tronco pasa a dar menos madera. Romper un tronco caído con el hacha sigue dando sus leños.
- Orugas de ocho especies reales bajo las hojas de sus árboles: la blanca del majuelo en el manzano y el cerezo, el papilio del limonero en el naranjo y el limonero, el virrey en el sauce y los álamos, el morfo azul en la jungla y el palo morado, la lasiocampa del pino en los pinos y abetos, la polilla luna en el abedul y el zumaque, la polilla tusor en los robles y el emperador del eucalipto en los eucaliptos. Comen en primavera y verano, cuelgan como crisálida o capullo (algunas pasan así el invierno) y de ahí salen sus mariposas y polillas, cada una de su color. Se agarran con la mano o con la red; soltadas en una hoja de su árbol, crecen ahí hasta mariposa o polilla. El carbonero y la oropéndola se las comen.
- Los capullos de la polilla luna, la polilla tusor y el emperador del eucalipto dan hilo en la mesa de trabajo (el de la tusor, dos).
- Cada bicho que se ve distinto es su propio objeto, con su nombre y su dibujo: cada especie de grillo y de chapulín, la mosca de las flores, la carcoma, el escarabajo descortezador y el de tierra, la mariposa blanca, amarilla, anaranjada y azul, la polilla gris, verde y parda, cada cangrejo de río, cada cangrejo y cada pececillo. Al soltarlo sale el mismo bicho que atrapaste (una mariposa azul vuela azul).
- Los pececillos de los ríos se atrapan: con la red siempre, con la mano una vez de cada dos (los otros se escapan rápido); un golpe mata a uno. Cada uno es el pececillo de su lugar (piscardo, carpita cabezona, fúndulo, sardinita mexicana, tetra neón, pez cebra, puye o barbo): se come crudo, sirve de carnada para la caña de pescar y el gato se lo come.
- Las orugas, las crisálidas y los capullos se ven en 3D de cerca, como los demás insectos, cada especie con sus colores y sus marcas (los ojos falsos del papilio, los botones magenta de la polilla luna, la cresta de espinas del emperador del eucalipto, los pelos de la lasiocampa…). Las orugas se arrastran en una ola de la cola a la cabeza.
- Las arañas tienen sus ocho patas: la araña lobo del suelo camina moviéndolas por turnos, y la de la telaraña es ahora una araña de jardín con su cruz blanca.
- **Un huevo generador por especie:** cada especie de ave, mamífero, reptil y polilla tiene su propio huevo generador en el creativo (158 en total, por ejemplo «Huevo generador de cuervo grande» o «Huevo generador de lagartija roquera»), y saca esa especie en cualquier bioma: con la mano, desde un dispensador o en un generador de monstruos (siendo operador). Reemplazan al huevo que tenía cada animal, que sacaba la especie del bioma. El clic del medio sobre un animal da el huevo de su especie, y el huevo usado sobre un adulto da una cría solo si es de su especie. En la pestaña «Animales» van primero, las aves, seguidas de los mamíferos, los reptiles y las polillas. Cada huevo muestra de frente los rasgos de su especie.

## 0.1.5-beta (9 de diciembre de 2026)

**Arreglos**

- Las nutrias golpeadas bajo el agua huyen nadando y suben a respirar, en vez de quedarse congeladas; si golpeas a una cría, su madre huye con ella.
- Las ardillas ya no se quedan congeladas al saltar al agua. Las ardillas, los erizos y los tlacuaches flotan y nadan a la orilla más cercana (o a un tronco que la ardilla pueda trepar), y la ardilla ya no salta de un tronco al agua.
- La ardilla que huye llega hasta su tronco en lugar de quedarse a un paso. Nada de lo que hace dura para siempre, sus animaciones terminan y ya no se queda en el aire cuando le tapan la entrada de su nido.
- La nutria tranquila ya no se queda en el aire, y el erizo que no puede llegar a su casa se rinde después de un rato.
- Las serpientes se apoyan en los bloques: su cuerpo sube y baja los escalones, se detiene en las paredes, no cuelga de los bordes hondos, se enrosca sobre el suelo y nada en la superficie. Ya no se meten en el suelo ni se ahogan, y al morir no se voltean de lado.
- Las lagartijas, los gecos, las serpientes y los ratones de campo ya no se quedan trabados: el que está tranquilo cae hasta apoyarse, el aviso a un jugador termina después de un rato (o cuando el jugador se va), y la huida o la vuelta a casa terminan si el camino está cerrado.
- Las lagartijas, los gecos, los ratones de campo y las serpientes que caen al agua nadan a la orilla en lugar de hundirse.
- El brillo de los jarrones de un tótem ya no parpadea con paquetes de shaders. Sus caras encendidas se ven alumbradas, y el sahumador de un tótem que funciona da luz.
- La ardilla nada con la cabeza fuera del agua, su cola ya no le atraviesa la cabeza ni el cuerpo, rodea el tronco al trepar, salta de una copa a otra y huye antes y más lejos.
- El huevo generador usado sobre un animal adulto del mod da una cría de su especie. La cría del erizo y la de la nutria siguen a su madre, y la del pato y la de la codorniz entran a su nido.
- La punta de la madera de los árboles jóvenes entra en las hojas de arriba (se notaba en el ciprés calvo joven), y las hojas colgantes del eucalipto bajan en tira desde su racimo.
- Los escarabajos sobre troncos y tocones y la mosca posada ya se pueden aplastar.
- La cría de nutria ya no se ahoga al nadar: flota con la cabeza fuera, sola o detrás de su madre. La nutria aguanta un minuto bajo el agua. La codorniz, adulta o pollito, ya sale del agua volando en vez de hundirse.
- Las nutrias ya no se levantan y se vuelven a acostar sin parar, no se hunden boca arriba, y sus crías ya no caminan boca arriba.
- Los nopales echan raíces como los cactus: la arena bajo la primera penca se vuelve arena con raíces, y la tierra y la arena de abajo y de los lados se llenan de raíces.
- Pisar un grillo o un saltamontes de una planta deja la planta sin bichos un tiempo, como al atraparlo; antes volvía a salir a los tres segundos.
- Atrapar un insecto ya no suena a su canto ni a sus alas. El escarabajo, el grillo y los demás ya no suenan en la mano, y soltarlos, meterlos en la jaula o usarlos de cebo suena igual para todos, con un sonido suave. La planta deja de sonar en cuanto se atrapa su insecto.
- Las meliponas de un nido ya se atrapan siempre que se les apunta bien con la red; antes diez de cada catorce no se dejaban atrapar.
- Los gusanos de luz ya se pueden poner en el techo de una cueva aunque haya antorchas o bayas luminosas cerca, y brillan justo donde se pusieron.
- Los escarabajos ya se aplastan al pisarlos en el suelo, también los que sueltas de la mano, y los animales que caminan sobre los bichos del suelo también los aplastan.
- En el jardín pálido ya no hay insectos; sólo los que sueltes tú.
- Los subtítulos de los sonidos del mod se ven a toda la distancia a la que se oyen (aves, lobos y lo que se oye hasta 64 bloques), durante todo el sonido y con la flecha hacia el que suena; una voz que todavía no se oye ya no muestra el suyo.
- La madera quemada ya no queda a medias: el fuego la deja negra del todo o como estaba, y el tronco grueso de un árbol grande que se apagó se ve como antes. El clic del medio en cualquier madera carbonizada (también en la base del árbol) da el tronco carbonizado, no el de roble.
- Los hongos gigantes y los hongos del Nether ya no se tratan como árboles con hojas: las hormigas cortahojas no suben a cortar su sombrero, los pájaros no lo atraviesan volando ni hacen nido dentro de él, las ardillas no lo cruzan como si fuera follaje, el fuego no lo dora como a las hojas y la nieve se queda encima.

**Nuevo**

- **Helechos más frondosos:** el helecho y el helecho alto de Minecraft tienen dibujo nuevo, con la forma del helecho avestruz: el helecho es más grande (ocho frondas en vez de dos) y el helecho alto es un volante de frondas de dos bloques y cuarto. El helecho águila pasa de cuatro frondas a seis y sigue siendo el más ligero, como planta de lugares secos.
- **Hortensia redonda:** la hortensia es ahora una mata redonda con sus cabezas de flores repartidas alrededor; ya no es un cono de escalones con una flor en la punta.
- **Pasto alto y pasto de las pampas, de una pieza:** las hojas del bloque de arriba son las mismas que suben desde el de abajo, y cada espiga y cada penacho tiene su tallo desde la mata; nada queda flotando en la unión.
- **Pasto corto un poco más alto.**
- **Más pastos altos en el borde de la selva** (sparse jungle): en tierra nueva crecen ahí pasto alto, pasto mediano y manchones de zacate colorado, además del pasto corto y los helechos de siempre.
- Los bichos aplastados ya no se ponen rojos: se aplastan contra el suelo, les sale un chorrito de su color (verde, amarillo o café, según el bicho) y queda una manchita que se borra en unos segundos.
- Con la mano vacía, el bicho que no atrapas se aplasta en vez de escaparse: la mariposa, la mosca o la libélula se atrapa la mitad de las veces y la otra mitad se aplasta. A un enjambre de mosquitas o de mosquitos, la mano vacía le mata unas cuantas; con la red se sigue atrapando entero.
- Las lagartijas se ven mucho más seguido en sus biomas en un día de sol: hay más, salen con menos calor y te dejan acercarte más antes de huir.
- Huevos generadores redibujados: los del cuervo, la paloma, el pato, la cocaburra, el cuco, el martín pescador, la garza, el tucán, la oropéndola, la abubilla, la gaviota, la nutria, la lagartija, el geco, la serpiente y el ratón tienen dibujo nuevo: ya ninguno tiene ojos y cada uno muestra la forma de su animal, para reconocerlo de un vistazo en el inventario.
- Las nutrias nadan más rápido: más vivas cuando pasean, y al huir te ganan aunque nades con sprint.
- Las nutrias flotan boca arriba con el hocico fuera del agua, también en ríos que corren, y dos que flotan juntas se toman de la mano.
- Las nutrias bucean más y por más tiempo: bajan al fondo, lo recorren y salen en otro lado.
- Las nutrias ya no se quedan atoradas en la orilla: suben orillas de un bloque, pasan bajo los nenúfares y buscan otro lugar si no pueden salir.
- Los patos golpeados o muy asustados en el agua siempre salen volando, también en estanques chicos; los patitos se alejan remando rápido y la madre vuelve con ellos.
- Ya no parpadean las caras del patito ni de la nutria.
- La catarina se redibujó: ahora es la catarina de siete puntos, más chica y con el dibujo más fino: lomo redondeado rojo con sus puntos negros, cabeza negra con dos marcas claras, y abre sus tapas rojas para volar. De cerca, de lejos y en el inventario es la misma catarina.
- La uva de playa es toda verde en cualquier época del año; lo único rojo son los racimos que se cosechan, que cuelgan bajo las ramas de abajo (también en invierno). Al cosecharlos se van los racimos y nada más cambia. El racimo cosechado es del mismo rojo vino que en la planta.
- El copete de la codorniz de Gambel se redibujó: una pluma curva hacia adelante, en lugar del pixel que parecía un pico.
- Los árboles talados caen enteros, todo junto como un solo cuerpo: el tronco queda acostado en el suelo, sin hojas, y sus ramas gruesas siguen unidas a él como estaban en el árbol de pie, sólo que giradas; lo que da contra el suelo se rompe en objetos. Si cae al agua, flota. Todo baja en una sola caída y lo acostado ya no vuelve a caer: si cortas una rama de un árbol de pie, cae y se acuesta; si rompes una pieza de un árbol caído, lo que sólo ella sostenía se rompe en objetos donde está. Las ramas caídas se pudren con el tiempo, como el tronco. Los pájaros que salen de un árbol que cae se apartan y no se lastiman.
- Los insectos se ven el doble de lejos (64 bloques en vez de 32) y hay muchos más a media distancia. Al caminar ya no aparecen de golpe enfrente de ti: lo nuevo entra a lo lejos, y lo que aparece cerca sale de su planta, su tronco o el suelo poco a poco. Si tu computadora lo resiente, el ajuste «distancia de los bichos» sigue ahí (de 8 a 128; 32 es como antes).
- Menos insectos en el bosque y más vida donde toca: cada bioma tiene su número de bichos a la vista según lo que es, y cambia con la hora y la estación. Un prado en flor, un río o un pantano al atardecer zumban más que un bosque cerrado, cuya vida está en la hojarasca y los troncos; el desierto y la nieve son ralos. En un bosque se ven unos 110 a menos de 32 bloques en vez de unos 230. El ajuste «Cantidad de bichos» sigue multiplicándolo todo.
- Los enjambres de mosquitos son una nube suelta que respira: cada mosquito va y viene a saltos cortos con giros bruscos, la nube se mueve despacio, se abre cuando la atraviesas y se cierra detrás. De día se ven unos pocos; al atardecer se juntan todos.
- Un árbol recién talado no tiene bichos. Desde el segundo día llegan los escarabajos de corteza, y en los días siguientes los escarabajos de suelo, las cochinillas, las carcomas y los caracoles, cada uno en su propio trozo, también en las ramas del árbol caído, cada clase en la rama que le queda por su grosor (en las delgadas sólo escarabajos de corteza y caracoles): un roble entero llega a unos 18 a la vez (hasta unos 38 si adelantas el tiempo), un abeto a unos 9 a 20 y una secuoya gigante a unos 33 a 70 (cuanto más grande el árbol, más bichos, pero no en proporción), nunca cientos. Los troncos caídos que ya estaban en el mundo siguen como antes.
- Las nutrias ahora andan de día: nadan, bucean y salen a la orilla; a mediodía descansan un rato y de noche duermen en su madriguera o en la orilla, con sus crías al lado.
- Las nutrias nadan de verdad: reman en la superficie, ondulan bajo el agua, se doblan en los giros y suben nadando si aparecen bajo el agua.
- El nopal se rehízo: se planta la penca misma y crece penca por penca hasta una mata de 4 bloques de alto, tupida, con cada penca girada e inclinada a su modo; las de abajo se hacen leña. Crece más rápido con agua cerca y nada con frío. Cada penca lleva una flor o una tuna de pie en el centro de su borde, que se cosechan con la mano vacía. Un nopal cortado hasta la madera vuelve a brotar.
- Las aves y los reptiles entran y salen de su casa a la vista, en lugar de aparecer y desaparecer. Las aves aceleran, giran y frenan según su familia, y un ave se echa en su nido de copa.
- Los nidos tienen cuerpo: ya no se atraviesan. La bolsa de la oropéndola y los nidos de rama se asientan en su madera.
- Los nidos de suelo con huevos se pisan como los huevos de tortuga, y romper un nido a mano espanta a sus aves.
- El acebo y el tojo se redibujaron: el acebo es una mata densa y ladeada con pocas bayas, y el tojo un montículo bajo y espinoso que en primavera se cubre de flor amarilla.
- Ajuste experimental «Estados de bloque perezosos» (`lazy_block_states`), apagado por defecto, en la sección de rendimiento de la configuración del mod: el mod crea sus estados de bloque sólo cuando hacen falta, para arrancar más rápido y usar menos memoria. Funciona junto con Sodium, Lithium, FerriteCore e Iris. Es experimental: haz una copia de tu mundo antes de encenderlo.
- Los bichos se golpean: en supervivencia y en aventura, un clic izquierdo sobre un insecto, una araña, una cochinilla, un caracol o una lombriz lo aplasta. Se oye su crujido, deja unas migas de su color y no da nada; su lugar queda vacío y se vuelve a llenar con el tiempo, como cuando lo atrapas. A un enjambre, un golpe le quita unos pocos. Si no hay un bicho en la mira, el clic rompe el bloque como siempre.
- El clic derecho atrapa. La red toma cualquier bicho que tenga objeto y llega un bloque más lejos que la mano. Con la mano vacía se toman los que caminan, reposan o vuelan despacio (grillos, escarabajos, cigarras, luciérnagas, caracoles, cochinillas, arañas); los que vuelan rápido (moscas, mariposas, libélulas, mosquitos, meliponas) la mitad de las veces se escapan o se aplastan en el puño. Las abejas con aguijón siguen picando.
- Los bichos que se pueden soltar (los siete insectos de las plantas, las mariposas, las polillas, las libélulas, los enjambres, las luciérnagas, los gusanos de luz y los demás) también aparecen en la pestaña de huevos generadores del modo creativo, después de los huevos del juego. Cada uno sirve como su huevo generador: se usa sobre un bloque y suelta su bicho, y en creativo no se gasta.
- Las cochinillas de humedad, las arañas lobo, las arañas tejedoras y las meliponas ya se pueden atrapar, cada una con su propio objeto. Las gallinas se las comen.
- Las lagartijas y los gecos cazan insectos a la vista: la lagartija se acerca, se queda quieta mirándolo un momento, se lanza, lo atrapa con la boca y se queda quieta tragando. Comen unos pocos al día (seis a lo más), así que nunca dejan vacío su lugar. El geco caza de noche desde su pared, cerca de las luces.
- Los pájaros que comen insectos los cazan a la vista. El zorzal, el ruiseñor, el cenzontle, la codorniz y la gaviota reidora se quedan quietos mirándolo, se acercan a saltitos y lo picotean del suelo; el carbonero, el carricero, la oropéndola y el cuco revolotean hasta la hoja y vuelven; el colibrí, el gorrión, el chotacabras y la lechucita lo atrapan al vuelo y regresan a su lugar; el carpintero lo saca de un tronco caído y el pato lo toma del agua. Se ve cómo el insecto entra a su pico, y a veces se le escapa y se esconde en su planta un rato. Cada pájaro come seis insectos al día a lo más, así que nunca dejan vacío su lugar, y no cazan a través de una pared. El cuervo, la abubilla y la cocaburra también comen seis al día a lo más y sólo los que ven.
- Los 33 iconos de objetos que dibujó Doc201 pasan a la misma licencia que el resto del mod (CC BY 4.0), con crédito a él.
- Frascos de luciérnagas y de gusanos de luz: una botella de vidrio y tres luciérnagas (o tres gusanos de luz) atrapados hacen una luz que se pone en el suelo o se cuelga bajo un bloque, como un farol. Dentro, las luciérnagas se prenden y se apagan cada una a su tiempo; los gusanos de luz dan una luz azul verdosa y quieta, más baja. Agachado, un clic derecho con la mano vacía abre el frasco: los insectos salen libres y te queda la botella.
- El hotel de insectos, de tablones, tallos huecos (carrizo, bambú o caña de azúcar) y un leño: tres abejas silvestres entran y salen de sus tubos de día, alrededor se ven más mariposas, abejas, abejorros y sírfidos, y los cultivos, las bayas, los brotes y las flores chicas a 8 bloques crecen un tercio más rápido mientras sus abejas andan fuera. Varios hoteles juntos ayudan lo mismo que uno.
- La majagua azul tiene hojas nuevas, grandes y en forma de corazón, y sus flores de hibisco son ahora una capa aparte sobre las hojas: salen sólo cuando el árbol está en flor, de finales de primavera a fin de verano, amarillas al empezar y rojas al terminar, y fuera de la floración la copa es sólo hojas.
- El naranjo y el limonero dan su fruta por etapas en el mismo lugar: donde va a colgar la fruta sale primero la flor de azahar, luego una frutita verde y luego la fruta madura, que se cosecha como siempre. La hoja ya no se cubre de florecitas ni de frutitas pintadas.
- Troncos huecos en la mano: rompe un tronco caído hueco con Toque de seda y te lo llevas, o con un hacha quítale la corteza a un tronco caído grueso y luego sácale el corazón (salen un leño sin corteza y virutas). El tronco hueco que pones o ahuecas tú ya no se pudre ni se deshace, y sigue siendo casa para lagartijas, ratones y tlacuaches.

**Por dentro**

- Los árboles por dentro: primera parte de la renovación de los árboles. No cambia nada de lo que ves; los árboles talados y los huecos de los pájaros en los troncos se guardan de otra manera, y el mundo gasta menos tiempo en las raíces de los árboles.
- Los huecos de los pájaros carpinteros, carboneros, búhos, tucanes y cucaburras en los troncos se conservan igual al abrir un mundo de una versión anterior, con sus pájaros y sus huevos.
- El comando `/mycorrhiza grow` sin posición hace crecer el árbol que miras (o el más cercano, a 8 bloques), y `/mycorrhiza sap tree` sin posición habla del árbol que miras.

**Textos**

- Muchas correcciones pequeñas en nombres, descripciones y subtítulos en español y en inglés, en el juego y en el *Libellus de Herbis*.
- Portugués de Brasil: 20 nombres de especies corregidos, y más renglones revisados.
- Ruso, nuevo: todos los textos del juego y el *Libellus de Herbis* entero en ruso.
- Chino simplificado, nuevo: todos los textos del juego y el *Libellus de Herbis* entero en chino.
- En español, las cosas de Minecraft llevan el nombre que les da el Minecraft de cada país (en México: bol, hongo rojo, hongo café, panal de abejas, hojas secas, piedra labrada); tres hongos llevan su nombre más común (duraznillo, hongo azul y barbuda en México; rebozuelo y lactario índigo en los demás países).
- El fragmento de cerámica de fuego del mod se llama ahora de lumbre, para no confundirse con el de Minecraft.
- La ofrenda de abundancia de los tótems acepta mijo, quinoa y trigo sarraceno, como ya decía el libro; 19 plantas del libro tienen ya su nombre científico.

**Lo que se sabe y sigue igual**

- Casi todos los bichos atrapados vuelven a salir al volver a entrar al mundo.
- NeoForge se ha probado menos que Fabric.
- Las distancias de dibujado y de simulación altas pesan: si va lento, baja primero la distancia de simulación (12 o menos).
- Todavía no se ha probado con Distant Horizons, C2ME, Bobby ni ModernFix (deja apagado el «dynamic resources» de ModernFix).

## 0.1.0-beta (1 de diciembre de 2026)

La primera beta pública, para Minecraft 26.3 en Fabric y NeoForge (Java 25).

**Qué trae**

- 47 especies de árboles que crecen por etapas desde una semilla, caen cuando los talas y se pudren en musgo, hongos y troncos huecos.
- 26 biomas en cualquier mundo, cada uno en lugar de una parte de un bioma de vanilla de su clima, con estaciones, tierras y cultivos.
- Aves con su casa y su nido, ardillas, erizos, serpientes y más; insectos que se ven y se atrapan con una red.
- Tótems de jarrones, dos tierras detrás de portales y el *Libellus de Herbis*, la libreta que apunta lo que encuentras.
- El juego y la libreta en español y en inglés.

**Antes de jugar**

- Es una beta: haz una copia de tu mundo. Los árboles y los biomas nuevos salen sólo en los chunks nuevos.
- En Fabric hace falta Fabric API. En NeoForge no hace falta nada más.
- Se recomienda FerriteCore: el mod suma muchos estados de bloque y FerriteCore baja la memoria que usan.
- No lo uses con otro mod de estaciones, ni con TerraFirmaCraft ni Dynamic Trees.

**Lo que se sabía en esta versión**

- Casi todos los bichos atrapados vuelven a salir al volver a entrar al mundo. Las cochinillas de humedad y las arañas lobo no se pueden atrapar.
- NeoForge se ha probado menos que Fabric.
- Con paquetes de shaders, el brillo de los jarrones de un tótem puede parpadear. *(Arreglado en 0.1.5-beta.)*
- Las ardillas pueden quedarse congeladas al saltar al agua, y las serpientes pueden meterse en el suelo. *(Arreglado en 0.1.5-beta.)*
- Las distancias de dibujado y de simulación altas pesan: si va lento, baja primero la distancia de simulación (12 o menos).
- La traducción al portugués de Brasil todavía se está revisando.
- Todavía no se ha probado con Distant Horizons, C2ME, Bobby ni ModernFix (deja apagado el «dynamic resources» de ModernFix).
