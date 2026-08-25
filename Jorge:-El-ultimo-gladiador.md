# Jorge el Último Gladiador

## Inspiración

Nuestro videojuego estará inspirado en *Cuphead* en todo lo relacionado con la jugabilidad. Tomaremos como referencia su sistema de movimiento fluido, las mecánicas de combate, la estructura de niveles, el diseño de enemigos y el sistema de enfrentamientos contra jefes. Buscamos que el jugador tenga una experiencia dinámica y desafiante, donde la habilidad, los reflejos y el aprendizaje de patrones sean elementos fundamentales para progresar.

Por otro lado, la estética visual y la temática del juego estarán basadas en la época de los gladiadores y el Imperio Romano. Tanto los personajes principales como los enemigos utilizarán diseños inspirados en guerreros, armaduras, armas y escenarios característicos de ese período histórico. Asimismo, los jefes fueron ideados siguiendo esta misma línea artística, incorporando criaturas, campeones y figuras relacionadas con el mundo de los gladiadores, manteniendo una identidad visual coherente a lo largo de toda la experiencia.

De esta manera, el proyecto combina las mecánicas y el estilo de juego característicos de *Cuphead* con una ambientación original centrada en la temática de gladiadores, creando una propuesta propia que une acción intensa, combates contra jefes y una estética inspirada en la antigüedad.

## Organización

Para desarrollar nuestro videojuego, dividiremos el proyecto en tres etapas principales: diseño de mapas, diseño de personajes y programación del juego. De esta manera podremos avanzar de forma organizada y asegurarnos de que todos los aspectos del proyecto reciban la atención necesaria.

Durante la primera etapa nos enfocaremos en la creación de los mapas y escenarios. El trabajo se dividirá entre los integrantes del equipo, de modo que cada uno diseñe diferentes mapas o secciones del juego. Una vez finalizados, los iremos integrando al proyecto para verificar que mantengan una estética y una jugabilidad coherentes.

En la segunda etapa realizaremos el diseño de los personajes, enemigos, jefes y armas. Al igual que en la etapa anterior, las tareas se repartirán entre los integrantes para agilizar el proceso. Cada miembro podrá desarrollar distintos personajes o conjuntos de enemigos siguiendo la temática de gladiadores definida para el proyecto.

Finalmente, en la tercera etapa nos dedicaremos a la programación del videojuego. En esta fase implementaremos las mecánicas de movimiento, combate, comportamiento de enemigos, sistemas de jefes, interfaz y demás funcionalidades necesarias. El trabajo también se distribuirá entre los integrantes, asignando distintas funciones o sistemas a cada uno para luego integrarlos en una única versión del juego.

Durante todo el desarrollo compartiremos los avances mediante Google Drive, permitiendo que cada integrante acceda a los archivos actualizados y que el proyecto se construya de manera colaborativa. Esta metodología nos permitirá trabajar en paralelo, aprovechar mejor el tiempo y mantener una participación equilibrada de todos los miembros del equipo.

## 1. Introducción

### 1.1 Objetivo

El objetivo del trabajo final es diseñar y desarrollar un videojuego de acción y exploración en 2D llamado **Jorge el Último Gladiador**, ambientado en la Roma antigua. El juego combina mecánicas de plataformas, combate cuerpo a cuerpo, exploración estilo Metroidvania y progresión de personaje mediante un sistema de compra de armas y habilidades.

### 1.2 Alcance

**Máximo:**
* Un lugar central (la prisión) desde donde el jugador accede a todas las zonas y al mercado.
* 5 zonas explorables y un jefe final en cada una.
* Un sistema de compra de armas y mejoras con oro recolectado en los niveles.
* Cinco habilidades desbloqueables a lo largo de la aventura.
* 1 jefe con patrones de ataque diferentes, enfrentados en el Coliseo.

**Mínimo:**
* Un lugar central (la prisión) desde donde el jugador accede a todas las zonas y al mercado.
* 1 zona explorable con 2 niveles y un jefe final.
* Un sistema de compra de armas y mejoras con oro recolectado en los niveles.
* 2 habilidades desbloqueables a lo largo de la aventura.
* 1 jefe único con patrones de ataque diferentes.

## 2. Descripción de la propuesta

El desarrollo se realizará en etapas:

**Investigación:** se tomarán como referentes visuales y mecánicos a *Hollow Knight* (exploración y progresión), *Jump King* (estilo gráfico pixel art minimalista y legible) y *Cuphead* (mecánicas de los jefes). Se analizarán sus sistemas para extraer únicamente los elementos adaptables a un proyecto pequeño en JavaScript con Phaser 3.

**Módulos a desarrollar:**
* Motor de movimiento del personaje (caminar, saltar, esquivar, atacar, bloquear).
* IA básica de enemigos mediante máquinas de estado simple (patrullar, perseguir, atacar).
* Sistema de inventario y tienda para gestionar armas y recursos.
* Sistema de guardado local mediante localStorage.
* Pantallas de combate contra jefes con fases de ataque predefinidas.
* UI con barras de vida, contador de monedas y sellos obtenidos.

**Assets:** sprites pixel art propios de baja resolución (estilo *Jump King*), con paleta oscura inspirada en la Roma antigua.

## Habilidades del jugador

El protagonista comienza con habilidades básicas y desbloquea nuevas capacidades al derrotar a cada jefe en el Coliseo.

### Habilidades base (disponibles desde el inicio)

* **Ataque básico:** golpe con el arma equipada. Velocidad y daño varían según el arma seleccionada.
* **Salto simple:** salto estándar para atravesar plataformas.
* **Bloqueo:** el jugador levanta el escudo para bloquear los ataques de los enemigos y no recibir daño.

### Habilidades desbloqueables (se obtienen al derrotar a cada jefe)

* **Golpe cargado** — se desbloquea al derrotar al Jefe 1, El Bestiario. Mantener el botón de ataque acumula energía y libera un golpe que inflige el triple de daño y rompe la guardia de enemigos bloqueadores. Abre nuevas rutas en zonas anteriores donde había obstáculos destructibles que antes no podían romperse.
* **Esquive rápido** — se desbloquea al derrotar al Jefe 2, El Gigante Germano. El jugador realiza un dash veloz hacia adelante o atrás con medio segundo de invulnerabilidad. Permite esquivar ataques que el bloqueo no puede absorber y acceder a plataformas antes inalcanzables.
* **Doble salto** — se desbloquea al derrotar al Jefe 3, La Gladiadora Invicta. Permite realizar un segundo salto en el aire, ampliando significativamente las zonas explorables. Abre rutas ocultas en las Catacumbas y las Alcantarillas que requieren mayor altura para alcanzarse.
* **Grito de guerra** — se desbloquea al derrotar al Jefe 4, El Centurión de Hierro. Habilidad pasiva que aumenta el daño un 20% durante 10 segundos cuando la vida cae por debajo del 30%. Pensada especialmente para sobrevivir al combate final contra el Emperador Campeón, donde la presión es máxima.
* **Lanzamiento de lanza** — se desbloquea comprando la Lanza en el mercado y entrenando con el herrero en el hub. No está atada a ningún jefe, sino a la progresión económica del jugador. Puede obtenerse en cualquier momento del juego, siendo especialmente útil desde el Jefe 3 en adelante.

## Controles y mecánicas

### Esquema de controles

El juego se controlará mediante teclado y ratón, con el siguiente esquema:

| Acción | Tecla | Disponibilidad |
|---|---|---|
| Mover izquierda / derecha | A / D | Desde el inicio |
| Saltar | Espacio | Desde el inicio |
| Atacar | Click izquierdo | Desde el inicio |
| Golpe cargado | Mantener click izquierdo | Desde el inicio |
| Bloquear | Mantener click derecho | Desde el inicio |
| Esquive rápido (dash) | Shift | Tras derrotar al Gigante Germano |
| Grito de Guerra | G | Tras derrotar al Centurión de Hierro |
| Lanzamiento de lanza | F (con lanza equipada) | Tras comprar la Lanza en el mercado |
| Interactuar (NPCs, mercado, herrero) | E | Desde el inicio |
| Pausa | Esc | Desde el inicio |
| Inventario | Tab | Desde el inicio |

### Mecánicas de movimiento

El personaje cuenta con un sistema de movimiento horizontal directo, sin aceleración gradual, priorizando la respuesta inmediata característica de los juegos de acción tipo *Cuphead*. El salto es de altura fija; al desbloquear el Doble Salto, el jugador puede ejecutar un segundo salto en el aire, lo que amplía el acceso a zonas previamente inalcanzables.

### Mecánicas de combate

* **Ataque básico:** golpe con el arma equipada. La velocidad y el daño varían según el arma (por ejemplo, la espada corta permite dos ataques por segundo, mientras que el Martillo de Arena es más lento pero de mayor impacto).
* **Golpe cargado:** se activa manteniendo presionado el botón de ataque. Inflige el triple de daño, rompe la guardia de enemigos bloqueadores y destruye obstáculos que antes eran indestructibles, habilitando rutas nuevas en zonas ya visitadas.
* **Bloqueo:** al mantener presionado el botón correspondiente, el jugador levanta el escudo y bloquea los ataques de los enemigos. No es efectivo contra ataques realizados por la espalda, lo que obliga a mantener consciencia espacial durante el combate. Este tendrá un recoil de 10 segundos entre cada uso.
* **Esquive rápido (dash):** desplazamiento veloz hacia adelante o atrás con 0.5 segundos de invulnerabilidad. Permite evitar ataques que el bloqueo no puede absorber y alcanzar plataformas inaccesibles de otra forma.
* **Lanzamiento de lanza:** ataque a distancia disponible una vez adquirida la lanza. No depende de derrotar a ningún jefe, sino del progreso económico del jugador. Una vez tirada la lanza, el jugador deberá esperar 30 segundos para volver a usarla.

## Armas disponibles en el mercado

El mercado clandestino se encuentra en el hub central (la prisión). El jugador compra armas con el oro obtenido en los niveles. Cada arma define el estilo de combate del personaje.

* **Espada corta (arma inicial):** velocidad alta, daño medio-bajo. Ideal para combates rápidos y encadenar golpes. Dos ataques por segundo. Recomendada para principiantes por su agilidad.
* **Puño de Jorge (combate cuerpo a cuerpo):** velocidad alta, daño bajo. Útil para aturdir enemigos rápidamente. No tiene alcance.
* **Espada larga — 150 monedas de oro:** velocidad media, daño medio. Equilibrio entre velocidad y potencia. Tiene mayor alcance horizontal que la espada corta. Es el arma más versátil del juego.
* **Lanza — 200 monedas de oro:** velocidad media-baja, daño alto, alcance muy largo. Permite atacar enemigos antes de que lleguen al jugador. Al desbloquear la habilidad de lanzamiento, se convierte en el arma más poderosa contra jefes lentos. Penaliza la movilidad en espacios cerrados.
* **Mazo — 280 monedas de oro:** velocidad baja, daño muy alto. Cada golpe aturde al enemigo durante un segundo. Ideal para jefes con mucha vida. Su lentitud lo hace arriesgado contra enemigos rápidos. Rompe escudos de un solo golpe.
* **Gladius imperial — 350 monedas de oro:** arma secreta del juego. Se desbloquea únicamente si el jugador explora completamente el Palacio Imperial antes del jefe final. Velocidad alta y daño alto. Combina lo mejor de la espada corta y la larga. Tiene una animación de ataque especial que inflige daño en área.

### Tabla de armas del jugador

| Arma | Daño | Velocidad | DPS aproximado |
|---|---|---|---|
| Puño de Jorge | 8 | 2,5 golpes/s | 20 DPS |
| Espada Corta (Inicial) | 15 | 2 golpes/s | 30 DPS |
| Espada Larga | 25 | 1,5 golpes/s | 37,5 DPS |
| Lanza | 35 | 1 golpe/s | 35 DPS |
| Lanzamiento de Lanza | 60 | 30 s de recarga | Ataque especial |
| Mazo | 50 | 0,8 golpes/s | 40 DPS |
| Gladius Imperial | 40 | 2 golpes/s | 80 DPS |

### Golpe cargado (x3 del daño del arma)

* Espada corta → 45
* Espada larga → 75
* Lanza → 105
* Mazo → 150
* Gladius → 120

## Zonas, enemigos y jefes

### Zona 1 – Las Catacumbas

**Guardia Corrupto**
* Vida: 70 HP
* Daño: Espadazo 12 / Golpe fuerte 18
* Aspecto: ex soldado imperial con armadura oxidada y casco abollado.
* Comportamiento: patrulla un pasillo corto y ataca con espada al ver al jugador.
* Habilidad: bloquea ocasionalmente con su escudo, hay que atacarlo cuando lo baja.

**Criatura de las Sombras**
* Vida: 45 HP
* Daño: Arañazo 15 / Ataque sorpresa 20
* Aspecto: figura encorvada y esquelética, casi invisible en la oscuridad.
* Comportamiento: espera quieta en zonas sin luz y ataca por sorpresa al acercarse el jugador.
* Habilidad: solo se la ve cerca de antorchas; obliga a avanzar con cuidado en tramos oscuros.

**Jefe 1 – El Bestiario**
* Fase 1 — Vida: 250 HP — Daño: Látigo 18 / León 22
* Fase 2 — Vida restante: 250 HP — Daño: Red (inmoviliza) / León enfurecido 30 / Látigo rápido 25
* Vida total: 500 HP
* Un hombre de mediana edad con látigo y armadura ligera que combate junto a un león. En la primera fase ataca con el látigo desde distancia media y ordena al león a embestir. En la segunda fase (al 50% de vida) suelta al león completamente y se retira a los bordes para lanzar redes que inmovilizan al jugador.
* Debilidad: el jugador puede aturdir al león con el Golpe Cargado, lo que distrae al Bestiario y lo deja expuesto.

### Zona 2 – Las Alcantarillas

**Contrabandista Armado**
* Vida: 90 HP
* Daño: Cuchillo 18 / Combo 24
* Aspecto: hombre con capucha y un cuchillo curvo.
* Comportamiento: ataca en grupos de 2 o 3, rodeando al jugador; puede lanzar un objeto a distancia para interrumpir.
* Habilidad: ninguna especial; su peligro está en venir acompañado.

**Rata Gigante**
* Vida: 60 HP
* Daño: Mordida 14 / Embestida 18
* Aspecto: roedor grande, pelaje oscuro y mojado.
* Comportamiento: se mueve en manada y embiste en línea recta; puede atravesar charcos y corrientes sin reducir velocidad.
* Habilidad: salto corto para morder, poco daño individual pero ataca en cantidad.

**Jefe 2 – Gigante Germano**
* Fase 1 — Vida: 350 HP — Daño: Cadena 30 / Onda expansiva 35
* Fase 2 — Vida: 250 HP — Daño: Puñetazo 38 / Salto 42
* Vida total: 600 HP
* Un prisionero de guerra de dos metros de altura con cadenas como armas. Ataque lento pero de daño altísimo. En la primera fase barre el suelo con las cadenas y salta para crear ondas de choque. En la segunda fase (al 40% de vida) rompe sus propias cadenas y lucha con los puños, volviéndose más rápido pero perdiendo alcance.
* Debilidad: sus ataques de cadena tienen un tiempo de recuperación largo. La Lanza permite atacar desde fuera de su rango.

### Zona 3 – Escuela de Gladiadores

**Gladiador en entrenamiento**
* Vida: 120 HP
* Daño: Espada 22 / Contraataque 28
* Aspecto: combatiente joven con armadura ligera y espada de entrenamiento.
* Comportamiento: bloquea y contraataca si el jugador ataca de forma repetitiva.

**Entrenador Veterano**
* Vida: 160 HP
* Daño: Espada larga 26 / Látigo 20
* Aspecto: hombre mayor con cicatrices, látigo y espada larga.
* Comportamiento: se mantiene a distancia y da órdenes a los enemigos cercanos.
* Habilidad (Liderazgo Marcial): si está vivo, aumenta un 20% la velocidad de los enemigos cercanos.

**Jefa 3 – Gladiadora Invicta**
* Fase 1 — Vida: 400 HP — Daño: Combo de 3 golpes (10+10+20 = 40 total)
* Fase 2 — Vida: 300 HP — Daño: Combo rápido (15+15+20 = 50 total)
* Vida total: 700 HP
* La jefa más rápida del juego. Combate con dos espadas cortas y está constantemente en movimiento. En la primera fase encadena combos de tres golpes y contraataca si el jugador bloquea. En la segunda fase (al 35% de vida) activa una habilidad especial de velocidad que la hace casi imposible de seguir visualmente.
* Debilidad: sus contraataques tienen un patrón predecible. El Esquive Rápido es casi obligatorio para sobrevivir a su segunda fase.

### Zona 4 – Túneles del Coliseo

**Guardia de Élite**
* Vida: 180 HP
* Daño: Espada 30 / Escudazo 20
* Aspecto: armadura pesada, casco con cresta roja, escudo grande.
* Comportamiento: avanza en formación con el escudo en alto, ignorando ataques frontales.
* Habilidad: solo recibe daño por los costados o la espalda.

**Bestia Escapada**
* Vida: 160 HP
* Daño: Zarpazo 28 / Embestida 35
* Aspecto: león o tigre famélico, con un collar de hierro roto.
* Comportamiento: se mueve errático y embiste en línea recta de vez en cuando.
* Habilidad: la embestida puede empujar al jugador hacia trampas de la zona.

**Jefe 4 – Centurión de Hierro**
* Fase 1 — Vida: 500 HP — Daño: Jabalina 35 / Espadazo 32
* Fase 2 — Vida: 400 HP — Daño: Combo 40 / Soldados 20 cada uno
* Vida total: 900 HP
* El jefe más resistente del juego. Lleva escudo grande que bloquea ataques frontales y solo recibe daño desde atrás o con el Golpe Cargado. En la primera fase avanza lentamente y lanza jabalinas desde distancia. En la segunda fase (al 45% de vida) llama a dos soldados que lo flanquean.
* Debilidad: el Martillo rompe su escudo de un solo golpe y el Golpe Cargado desde atrás inflige daño doble.

### Zona 5 – Palacio Imperial

**Guardia Pretoriano**
* Vida: 220 HP
* Daño: Estocada 35 / Barrido 40 / Golpe de área 45
* Los pretorianos son la élite personal del Emperador, entrenados para eliminar cualquier amenaza sin dudar.
* Comportamiento: combate agresivo e impredecible, combina ataques de lanza a distancia y barridos cercanos, sin puntos débiles claros.

**Jefe Final – Emperador Campeón**
* Fase 1 — Vida: 600 HP — Daño: Lanza 38 / Escudo 25
* Fase 2 — Vida: 600 HP — Daño: Espada ritual 45 / Combo 55 / Ataque especial 60
* Vida total: 1200 HP
* Combate en dos fases separadas por una cinemática breve. Primera fase: usa armadura completa, lanza y escudo; sus ataques son lentos pero su defensa es máxima. Segunda fase: se quita la armadura, empuña el gladius imbuido por el ritual y se vuelve mucho más rápido, con ataques que generan daño por área.
* Debilidad fase 1: los laterales. Debilidad fase 2: tiene momentos de sobre-extensión tras los ataques especiales donde queda completamente expuesto durante un segundo.

## Recompensas por nivel

**Zona 1**
* Nivel 1 → 50 monedas
* Nivel 2 → 70 monedas
* Jefe → 120 monedas
* Total Zona 1: 240 monedas — con esto el jugador puede comprar la Espada Larga (150) o ahorrar para la Lanza.

**Zona 2**
* Nivel 1 → 80 / Nivel 2 → 90 / Nivel 3 → 100 / Jefe → 150
* Total: 420 monedas — Acumulado: 660 monedas. Ya puede comprar cualquier arma excepto el Gladius (que requiere exploración).

**Zona 3**
* Nivel 1 → 110 / Nivel 2 → 120 / Nivel 3 → 130 / Jefe → 180
* Total: 540 monedas — Acumulado: 1200 monedas.

**Zona 4**
* Nivel 1 → 140 / Nivel 2 → 150 / Nivel 3 → 160 / Jefe → 220
* Total: 670 monedas — Acumulado: 1870 monedas.

**Zona 5**
* Nivel 1 → 180 / Nivel 2 → 200 / Jefe Final → 300
* Total: 680 monedas.

## Zonas y escenarios

**Lugar central — La Prisión:** punto de partida y retorno entre misiones. Es un pasillo subterráneo con celdas de piedra, antorchas en las paredes y una puerta central bloqueada que representa la libertad. Aquí se encuentran el mercado clandestino, el herrero (para mejorar armas con materiales) y los cinco accesos a cada zona. Los NPCs son esclavos y contrabandistas que ofrecen información y comercio.

**Zona 1 — Las Catacumbas:** red de túneles y cámaras funerarias ubicadas en las profundidades bajo la ciudad. Paredes de piedra con inscripciones latinas, ataúdes rotos, esqueletos y agua estancada. La iluminación es escasa: solo antorchas dispersas y grietas en el techo que dejan pasar luz débil. Los enemigos son guardias imperiales corruptos que vigilan los tesoros ocultos y criaturas que habitan la oscuridad. El jefe de esta zona es El Bestiario, un domador que combate junto a un león encadenado. Contiene la habilidad Golpe Cargado como recompensa oculta.

**Zona 2 — Las Alcantarillas:** sistema de drenaje bajo Roma, convertido en red de contrabando y mercado negro. Plataformas sobre canales de agua corriente, puentes de madera podrida y cámaras llenas de cajones y mercancía ilegal. La ambientación es húmeda con tonos verdes y grises. Los enemigos son contrabandistas armados, ratas gigantes y mercenarios a sueldo. El jefe es El Gigante Germano, un prisionero de guerra de enorme tamaño que pelea con una cadena y bolas de hierro.

**Zona 3 — La Escuela de Gladiadores:** instalación subterránea donde se entrena a los combatientes antes de subir a la arena. Salas de práctica con maniquíes, armeros, vestuarios y un patio central. La iluminación es más clara que en otras zonas. Los enemigos son gladiadores rivales en entrenamiento y entrenadores que atacan al intruso. El jefe es La Gladiadora Invicta, una luchadora ágil que nunca ha perdido un combate, especializada en ataques rápidos y contraataques. Aquí se desbloquea el Esquive Rápido.

**Zona 4 — Los Túneles del Coliseo:** pasajes subterráneos directamente bajo la arena del Coliseo. Jaulas de bestias exóticas (leones, tigres, osos), mecanismos de elevadores y trampas que activan las plataformas de la arena. La ambientación mezcla piedra romana con maquinaria de madera y hierro. Los enemigos son guardias de élite, animales escapados y técnicos del Coliseo armados. El jefe es El Centurión de Hierro, un soldado completamente cubierto de armadura que usa escudo y gladius, con patrones de ataque basados en formaciones militares romanas. Aquí se desbloquea el Doble Salto.

**Zona 5 — El Palacio Imperial:** área final, accesible sólo después de derrotar los cuatro jefes anteriores. Pasillos de mármol blanco, columnas doradas, murales y estatuas de emperadores. La zona más iluminada del juego, lo que contrasta con la oscuridad acumulada de las anteriores. Los enemigos son la guardia pretoriana, los más duros del juego. Aquí el jugador descubre los documentos que confirman la conspiración del ritual. El jefe final es El Emperador Campeón, que pelea en dos fases: primero con armadura completa y lanza, luego sin armadura pero con una espada mágica imbuida por el ritual.

Todos los combates contra jefes ocurren en la arena del Coliseo: un escenario horizontal amplio con plataformas de altura variable, público en las gradas y efectos de luz de antorcha. El escenario cambia visualmente para cada combate (decorados diferentes, condiciones de iluminación distintas), pero la estructura del terreno es similar para mantener consistencia jugable.

## HUD (Interfaz del juego)

### Zona superior (información del enemigo y estado general)
* **Barra del Jefe (centro):** barra de progreso clásica que indica la vitalidad restante del enemigo principal de esa sala (ej. "JEFE DEL PALACIO: 85% SALUD"). Su gran tamaño y ubicación central superior subrayan la importancia del combate.
* **Contador de vidas (derecha):** representado por tres corazones. Indica los "intentos" o vidas totales que le quedan al jugador antes de perder la partida.
* **Botón "TAB":** indicador de interfaz o atajo de teclado.
* **Contador de economía (debajo de los corazones):** indica el oro recolectado junto a una moneda con un emblema. Es el rastreador de recursos que el jugador ha recolectado para comprar mejoras o ítems.

### Zona lateral derecha (menús y atajos)
* **Ícono de cofre:** funciona como el botón de acceso al Inventario. Al interactuar con él, el jugador puede ver sus objetos, pociones, armaduras o armas guardadas.