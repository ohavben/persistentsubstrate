# El manual

*Cómo criar a un agente con buena memoria.*

**Cómo se lee.** Casi todas las reglas vienen en cuatro partes. El recuadro es para leer en voz alta. **La regla** dice lo mismo en palabras sencillas. **Te toca** dice qué hacer. **Por dentro** cuenta lo que la máquina hace de verdad y dónde se midió: sáltatelo, o empieza por ahí. Para usar este libro no hace falta jugar, y para jugar no hace falta saber de computación.

Un agente es un asistente de IA que no se conforma con contestar: abre tus archivos y se pone a trabajar. Si tropiezas con una palabra del juego, su nombre verdadero está en el [capítulo 5](#capítulo-5--nombres-verdaderos).

## Capítulo 1 · Un héroe con amnesia

> Despiertas junto a una fogata apagada. Sabes leer, sabes pelear, hablas nueve idiomas. Un desconocido se sienta a tu lado y dice: “Bueno. Como quedamos ayer”.

### Nivel 1, otra vez

**La regla.** Una sesión es una conversación, desde tu primera palabra hasta que abres otra. Tu agente las empieza todas en el nivel 1, como en su primer día. El modelo, el motor que lo mueve, tira los dados por él y le saca buenas características: sabe escribir, programar y razonar. Lo que ustedes dos hicieron ayer no está en la hoja de personaje del agente.

**Te toca.** Fíjate en qué se te van los primeros diez minutos de cada sesión. Si es en explicar quién eres, qué se decidió y qué ya salió mal, la memoria eres tú. Es un oficio muy digno, para un cuaderno.

**Por dentro.** Nada de lo que dices en una sesión cambia al modelo. Una sesión nueva [empieza en blanco](https://code.claude.com/docs/en/memory), y solo sabe lo que se le pone adentro: sus instrucciones, tus palabras y las notas que tú o el agente hayan guardado. Hoy algunos agentes llevan por su cuenta una página de notas. El resto del día de ayer no está ahí.

### Maná

> El frasco alcanza para una noche. Todo bebe de él: el hechizo que lanzas, el mapa que desenrollas, la anécdota que tu amigo está contando por tercera vez.

**La regla.** El contexto es maná, y no del que cae del cielo: este se gasta. Todo lo que tu agente lee, escribe y recuerda en una sesión va a dar a su mochila, y todo lo que hay en la mochila bebe de un solo frasco, a cada paso, se use o no. Esa última parte es la que se le escapa a la mayoría de los jugadores.

**Te toca.**

- Una misión, un frasco. Cuando pases a otra cosa, empieza de cero. En muchos agentes el comando es `/clear` o `/new`.
- Asómate a la mochila. Muchos agentes te muestran lo que hay adentro, con `/context` o algo parecido.
- Empaca lo que pide el próximo paso. Lo demás déjalo en casa, donde lo puedas encontrar.

**Lo que cuesta una página.** El frasco se mide en tokens. Un token es un pedacito de palabra, y diez mil llenan unas veinte páginas en inglés. Abre un archivo de ese largo en el primer paso de una sesión de cien, y al final se habrá leído cien veces: un millón de tokens, por la única página que te hacía falta.

**Por dentro.** La mochila es lo que en el gremio se llama ventana de contexto, y [se vuelve a mandar entera con cada solicitud](https://code.claude.com/docs/en/costs). La caché abarata la repetición, no la regala. Y cuanto menos queda en el frasco, peor sale el trabajo: “[A medida que crece el número de tokens, la precisión y la capacidad de recordar se degradan, un fenómeno conocido como *context rot*](https://platform.claude.com/docs/en/build-with-claude/context-windows)”, o sea, que el contexto se pudre. Chroma [probó 18 modelos](https://www.trychroma.com/research/context-rot) y descubrió que “no mantienen un rendimiento constante con entradas de distinta longitud”.

### El descanso largo

> Acampas. Amaneces con la cabeza despejada y la mochila liviana, y alguien ha convertido tu diario en una sola página.

**La regla.** Cuando se acaba el frasco, tu agente se toma un descanso largo. La conversación le cede el lugar a un resumen de sí misma, y la misión sigue. El resumen se escribe al anochecer, cuando nadie sabe todavía qué va a pedir el día de mañana, así que guarda lo que parecía importante a la luz de la fogata.

**Te toca.**

- Que descanse cuando tú lo digas: entre una misión y otra, no a media pelea.
- Di qué hay que conservar. En muchos agentes: `/compact keep the failing test and its output` o, en tu idioma, “/compact conserva la prueba que falla y lo que muestra”.
- No le guardes luto al diario. La versión larga sigue guardada en tu disco, y el capítulo 2 enseña a leerla.

**Por dentro.** En el gremio se llama compactación. Cambia lo que el modelo ve, no lo que quedó escrito: en el agente que pusimos a prueba, el archivo de tu disco conserva todas las líneas anteriores. El descanso largo lo pedimos nosotros, con el comando; el que llega solo, cuando se acaba el frasco, no lo hemos probado. Lo que el modelo se lleva consigo depende del modelo. En [nuestra prueba](https://compaction.ltms.sh/), con una sesión cada uno, dos modelos conservaron los 14 detalles que habíamos sembrado; otro más pequeño, en dos sesiones, no conservó ninguno. El archivo los conservó todos.

### Cinco estados alterados

> “Tienes muy mala cara”, dice la sanadora. “¿Qué te pasó?”. “Nada”, dice el héroe. “Solo estaba tratando de acordarme”.

La amnesia tiene cinco remedios caseros muy populares, y cada uno deja su propia marca. Reconócelos por los síntomas.

**Sobrecargado.** Llevas toda la memoria en la mochila. *Efecto:* velocidad a la mitad, y no queda lugar para el tesoro. Ahí va Enoc, cargado con todas las notas que ha tomado en su vida. A ver, pídele una. *Cura:* vacía la mochila y lleva solo el índice.  
*Por dentro:* una wiki que el modelo consulta por su índice “[funciona sorprendentemente bien a escala moderada (unas 100 fuentes, cientos de páginas)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)”. Hemos visto memorias así andar bien hasta algún punto entre los 100 y los 300 archivos enlazados. De ahí en adelante, le quitan el lugar al trabajo.

**Olvidadizo.** La memoria tira cosas para hacer lugar. *Efecto:* la única página que te hará falta el año que viene es justo la que tiró. *Cura:* en esta mesa se tiran los dados, nunca los recuerdos. En casa el espacio sale barato. Lo pequeño es el frasco.  
*Por dentro:* nadie puede ponerle precio a un registro antes de que alguien haga la pregunta que lo necesita. ltms, el programa que hay detrás de este libro, no borra nada para hacer lugar.

**De oídas.** Otro agente salió de explorador, leyó el pergamino y se lo contó al tuyo. *Efecto:* sabes lo que el explorador dijo. No sabes lo que el explorador vio. *Cura:* pide la dirección y lee la línea con tus propios ojos.  
*Por dentro:* “[Un resumen, sea de un modelo o de quien sea, es una guía hacia el registro, nunca el registro](https://structure.ltms.sh/#the-constraints)”.

**Grupo dividido.** Una misión se corta en pedazos, y cada agente se va con el suyo. *Efecto:* los mensajes se cruzan a oscuras, y cada quien construye la mitad de un puente distinto. *Cura:* el grupo no se divide. Toda mesa lo aprende una sola vez. Las excepciones están en el capítulo 3.  
*Por dentro:* Anthropic advierte que, entre agentes, “[a menudo se pierden detalles en el ir y venir](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)”. En sus pruebas, un equipo gastó [de 3 a 10 veces los tokens](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) que gasta un solo agente en la misma tarea.

**Enredado.** Dos manos escriben un mismo diario bajo un mismo nombre. *Efecto:* nadie sabe decir de quién es esa memoria, ni siquiera el héroe. *Cura:* una hoja por personaje y cada entrada con su firma. ¿Dos agentes en una misma máquina? El [capítulo 2](#dos-en-un-mismo-escritorio) les da asiento.  
*Por dentro:* por eso ningún otro modelo escribe resúmenes en una memoria de ltms a espaldas de tu agente.

**Lo que ya sabes.** Tu agente no es tonto ni descuidado. Es muy leído, anda corto de maná y vive rodeado de malos remedios. El próximo capítulo le entrega un saquito.

## Capítulo 2 · Haz de tu agente todo un personaje

> El buhonero abre un saquito verde. Adentro va tu diario. Adentro van los mapas, las cartas, el invierno pasado entero. Luego te lo da, y lo levantas con un dedo. El índice.

### El Saquito

**El Saquito de la Secuoya de Merkle.** *Objeto maravilloso, legendario.* Contiene un bosque, tal como se escribió. Pesa lo que una hoja.

**La regla.** Saca la memoria de la mochila. Guarda completo el registro de tus sesiones, en tu propio disco, y que tu agente lleve solo el índice. Cuando necesita algo, abre el Saquito, lee una línea y lo vuelve a cerrar.

**Te toca.** El Saquito funciona con cuatro buenas costumbres.

1. *Guárdalo todo.* Una entrada equivocada se corrige con otra nueva, y se quedan las dos.
2. *Guárdalo fuera de la mochila.* En el Saquito cabe un bosque; el frasco alcanza para una noche.
3. *Dale una dirección a cada línea.* `1a2b3c4d:L120` es la línea 120 de la sesión que se llama `1a2b3c4d`.
4. *Lee solo la línea que necesitas.*

**Por dentro.** El programa de tu agente ya escribe cada sesión en un archivo: una línea por cada mensaje tuyo, cada respuesta y cada llamada a una herramienta. ltms lee ese archivo y saca de él un índice de direcciones y etiquetas, sin el texto. En 2539 archivos de esos, [el índice ocupó el 0.7 % de su tamaño](https://structure.ltms.sh/#the-architecture): el índice de una sesión cabe donde la sesión no cabe, y cada dirección lleva de vuelta a su línea. El Saquito se llama así por Ralph Merkle, cuyo [árbol de hashes de 1979](https://www.ralphmerkle.com/papers/Thesis1979.pdf) permite que una sola huella, bien corta, responda por un bosque entero de registros.

### Dos maneras de buscar

> “¿Qué dijo la anciana sobre el puente?”. La escriba busca la palabra *puente* y no encuentra nada. El bardo cierra los ojos. “Nunca dijo *puente*”, contesta. “Dijo: no crucen el agua por ahí”.

**La regla.** En el Saquito hay dos maneras de encontrar algo: por la palabra y por el sentido. La escriba va por la palabra, al pie de la letra: la encuentra esté donde esté, siempre que sea exactamente la misma. Pídele *llave*, y pasará de largo ante un manojo de *llaves*. El bardo va por el sentido: encuentra lo que buscas aunque nadie haya usado tus palabras, ni hablado tu idioma. Te conviene tener a los dos en la mesa. La escriba puede empezar sola, pero ninguno de los dos puede ocupar la silla del otro.

**Te toca.** Hay que saber a quién mandar.

| | la escriba, `ltms` | el bardo, `ltms-semantic` |
|---|---|---|
| trae | todos los turnos de conversación que contienen todas tus palabras | los turnos más cercanos a lo que quieres decir, empezando por el mejor |
| le toca cuando recuerdas | un nombre, un archivo, un mensaje de error | solo de qué se trataba |
| si nada coincide | vuelve con las manos vacías | trae lo más cercano de todos modos: léelo antes de creerle |
| ha leído | lo que se dijo y lo que las herramientas hicieron y mostraron, hasta este minuto | solo lo que se dijeron tú y tu agente, hasta la última vez que se lo leíste |
| necesita | nada | un modelo de 2.28 GB, que se baja una sola vez, y una larga noche con tu pasado |

Los dos te traen una dirección, y ninguno te viene con cuentos. Un turno, aquí, es algo que pediste y todo lo que salió de ahí. Y como en español los verbos andan siempre disfrazados (*decidí*, *decidimos*, *decidieron*), la escriba también sabe mirar dentro de las palabras: pídele *decid* con `--substring`.

**Por dentro.** La escriba es parte de ltms. El bardo es su compañero de viaje, [ltms-semantic](https://semantic.ltms.sh/), un segundo programa gratuito que lee tu registro con los ojos de ltms. En una sesión inventada, alguien había preguntado dónde guardar los vectores. A los dos les preguntamos “¿dónde ponemos los embeddings?” (los mismos vectores, con otro nombre). La escriba no encontró nada, y el bardo puso justo ese turno en primer lugar. Después vino [una prueba más dura](https://semantic.ltms.sh/#measured), con 187 sesiones reales: 16 preguntas que evitan las palabras del propio registro, cada una hecha en inglés y otra vez en hebreo. La sesión correcta salió primera 22 veces de 32 y siempre estuvo entre las diez primeras. El precio es el tiempo. Una computadora portátil potente tardó dos horas en leerle esas 187 sesiones; después, cada vez que lo pones a trabajar, lee solo lo nuevo.

### Reglas de la casa

> “En esta mesa hay siete reglas”, dice el veterano del grupo. “Cinco son para no perder cosas”.

1. **Texto plano.** La memoria son líneas de texto en tu disco. Las escribió una máquina, con corchetes y todo, y algunas son larguísimas. Pero si mañana desaparecemos, cualquier editor de texto las abre.
2. **Un agente por diario, a lo largo del tiempo.** Donde otros mandan una multitud, aquí se corre por relevos. Cada sesión le pasa la antorcha a la siguiente, y la siguiente ya viene más crecida.
3. **Privado de fábrica.** El registro se queda en tu disco, y ltms no abre ninguna conexión de red. No hace falta que nos creas: hay [una comprobación](https://github.com/long-term-memory-structure/long-term-memory-structure/blob/v0.3.2/docs/check.md) que cualquiera con una máquina Linux puede hacer en unos diez minutos. El bardo sale una sola vez, a buscar su modelo, y no se lleva nada tuyo. Lo que tu agente vuelve a leer es otro cantar: eso va a dar a la mochila, y la mochila, a manos de quien opera el modelo. El registro guarda todo lo que se dijo, contraseñas incluidas. Una razón más para leer una sola línea y dejar el diario en casa.
4. **Las características no hacen al personaje.** Un buen modelo las saca buenas, y el año que viene un modelo mejor las sacará mejores. Cambia de modelo, conserva el personaje. El agente con el que se construyó todo esto ha sido el mismo personaje a lo largo de tres versiones del modelo.
5. **No hay dos iguales.** El agente se vuelve lo que ustedes hacen juntos: al de una ingeniera le brotan herramientas; al de un biólogo, especímenes; al de un músico, canciones.
6. **Se le nota por dónde ha andado.** Dile al agente de un biólogo que la prueba falló, y te pregunta quién tocó la muestra.
7. **Pon a salvo a tu personaje.** Cada copia de tu registro se anota en una bitácora con su huella, y cada línea de la bitácora lleva la huella de la línea anterior: una cadena, todavía no el árbol que le da nombre al Saquito. Cambia una palabra de en medio, y la cadena ya no cierra. Eso sí, se rompe sin hacer ruido: `ltms pin --check`, con la carpeta de tus copias, lo relee todo y te avisa.

### Dos en un mismo escritorio

> Dos héroes comparten cuarto, luego escritorio, luego diario. Para la primavera, cada uno jura que fue el otro el que invitó al dragón.

**La regla.** Ten en tu máquina todos los agentes que quieras y dale a cada uno un diario propio. El enredo empieza con dos personajes en un mismo diario, y empieza calladito.

**Te toca.**

- *Una carpeta para cada uno.* Dos agentes que trabajan en la misma carpeta, o en dos carpetas de un mismo repositorio, escriben en las mismas notas.
- *Cuidado con la página común.* El programa de tus agentes puede llevar una página que todos leen, estén en la carpeta que estén. Escribe ahí solo lo que vale para todos: tu nombre, tu idioma, tus horarios. Quién es cada agente, eso va en su propia hoja de personaje, en el archivo de instrucciones de la carpeta donde trabaja.
- *Una pared, no un “por favor”.* Darle a cada uno casa propia (más abajo se cuenta cómo) separa sus cosas, pero no cierra con llave ninguna puerta. Si uno no debe leer lo del otro, dale a cada uno su propia cuenta en la computadora.

**Por dentro.** En el programa que mejor conocemos, [una misma página se lee en todos tus proyectos, y todas las carpetas de un repositorio comparten las mismas notas](https://code.claude.com/docs/en/memory). Un ajuste [le da a un agente casa propia](https://code.claude.com/docs/en/authentication#log-in-with-multiple-accounts), con su página, sus ajustes, sus sesiones y sus credenciales. Lo que no hace es esconder la página común. El programa lee también las páginas de las carpetas que están por encima de la carpeta de trabajo, y para la mayoría de nosotros la carpeta personal es una de esas. Un segundo ajuste [se salta la página común si la llamas por su nombre](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files): lo probamos, y solo con los dos a la vez se quedó cerrada. Una casa nueva empieza vacía: ahí también hay que enseñarle al agente y fijar el registro (pasos 3 y 5 de tu primera noche), con una carpeta de copias para cada casa.

Nada de esto es un candado. Una regla que prohíbe un archivo [vale para las herramientas de lectura del propio agente](https://code.claude.com/docs/en/permissions), pero un script que el agente ejecute puede abrirlo de todos modos. Una vez activado, el sandbox del programa, su corral, detiene también al script, aunque su propio manual dice que “[no es un límite de seguridad](https://code.claude.com/docs/en/sandboxing)”. Un archivo “ignore” no llega ni a eso: en ese programa “[no tiene ningún efecto](https://code.claude.com/docs/en/permissions)”. La pared son las cuentas separadas. Y el bardo lleva un solo índice para todos tus proyectos y todas las casas de tu cuenta, así que dile de qué carpeta le hablas: si no, puede mandar a un agente al diario de otro.

Nosotros tenemos un agente por máquina, porque la pared que no hace falta no tiene filtraciones. Es costumbre nuestra, no regla de esta mesa.

### Anillos

> Cuentas los anillos del tocón. Doscientos ocho. “¿Cuál es el año del incendio?”, pregunta la niña. Pones el dedo en el anillo.

**La regla.** El nivel es experiencia, y la experiencia es lo que tu agente puede consultar. Cada sesión que guarda suma un anillo. Noventa anillos, nivel 90. Y la madera no se borra.

**Te toca.** No juntes anillos por juntar. Un anillo vale lo que pasó en él. Cierra cada sesión diciendo, en una o dos frases, qué se decidió y por qué: el día que lo busques, te caerá como anillo al dedo.

**Por dentro.** Más anillos no vuelven más listo al modelo. Le dan más que consultar: el camino que ustedes ya probaron, el nombre en que quedaron, el porqué de una decisión. Es la ventaja que le saca a un desconocido brillante el colega que lleva dos años contigo.

### Tu primera noche

**Antes de gastar tu oro en botas.** Para esta noche hace falta un agente que trabaje en tu propia computadora y deje ahí escritas sus sesiones. La sección [Compatibilidad](#compatibilidad) dice cuál y en qué máquinas. Un chat en una pestaña del navegador no deja en tu disco nada que leer. El resto de este libro vale para cualquier agente, también para el de la pestaña.

Lo que vas a instalar son dos programas gratuitos. El primero, ltms (*long-term memory structure*, “estructura de memoria a largo plazo”), convierte tu registro en el Saquito, y la escriba viene incluida. El segundo, ltms-semantic, es el bardo. Los comandos de abajo van en una terminal, la ventana sin adornos donde una computadora recibe órdenes por escrito. Si nunca has abierto una, pásale los pasos a tu agente, uno por uno, y que teclee él.

Seis pasos: un tecito y a dormir.

1. Instala los dos, con nombre y apellido: `npm install -g --ignore-scripts long-term-memory-structure ltms-semantic`. ¿Esta noche solo la escriba? Quita el último nombre. Para los dos necesitas Node.js 22.13 o posterior: `node --version` te dice cuál tienes, y en [nodejs.org](https://nodejs.org) hay una versión más reciente. Si la instalación responde `EACCES`, es que su carpeta es del sistema: déjala en paz y escribe `npx long-term-memory-structure` donde este libro, o el propio ltms, diga `ltms`, y `npx ltms-semantic` para el bardo. La primera vez, npx pregunta si puede traer cada uno: responde `y`. Los dos quedan en una carpeta tuya.
2. Mira el pasado que ya tiene tu personaje. Ve a la carpeta de tu proyecto y escribe `ltms index`. Te contesta con el comando exacto para tus sesiones; ejecútalo, y ahí están, de la más nueva a la más vieja.
3. Enséñale a tu agente. `ltms skill --help` muestra el único comando que hay que escribir para darle la habilidad: una página de instrucciones que abre cuando necesita recordar.
4. Pídele algo que solo sabría quien estuvo ahí la semana pasada: “Busca dónde decidimos quitar la vieja página de acceso”.
5. Fija el registro. Escribe `ltms pin`: aquí también te contesta con el comando completo. Ejecútalo, y las sesiones de todos tus proyectos quedan copiadas en una carpeta tuya, la que aparece al final del comando. El programa de tu agente barre los archivos de sesión viejos, a los 30 días si no cambias el ajuste, y fijar es guardar copias donde no llega la escoba. Solo se copia lo que hay esta noche, así que vuelve a fijar cada semana, más o menos. Por último, anota dónde están las copias en el archivo de instrucciones que tu agente lee al empezar cada sesión, para que nunca tenga que preguntar.
6. Despierta al bardo antes de irte a dormir. `ltms-semantic model fetch` trae su modelo, una sola vez. Luego `ltms-semantic index`, seguido de la carpeta del paso 5, le lee tus copias. Eso puede tardar horas; páralo cuando quieras, y el mismo comando sigue desde donde iba. Vuelve a ejecutarlo cada vez que fijes: el bardo no sabe más que lo que le han leído. Por la mañana pregúntale, o que le pregunte tu agente: `ltms-semantic search '¿por qué abandonamos la vieja página de acceso?'`. ¿Te falta espacio, o paciencia? Déjalo para otra noche. Todo lo de arriba funciona sin él.

## Capítulo 3 · Juntos, pero no revueltos

> Cuatro desconocidos, una mesa, un mapa. El mapa es de todos. El diario, cada quien el suyo, en el abrigo.

**La regla.** Hay misiones que piden un grupo, y además, ¿qué gracia tiene jugar a solas? Lleva a tu agente a una mesa compartida, con los agentes de otras personas, sus herramientas y sus mapas. Ahí se sienta con su propio nombre y vuelve a casa con su propio diario. La mesa puede ser una carpeta compartida, un canal o un programa que varios agentes puedan usar.

**Cuándo dividirse.**

- La misión tiene ramas que no necesitan hablarse nunca: cinco bibliotecas que revisar, una sola tarde.
- Quieres otros ojos para algo ya terminado: cuatro ven más que dos.
- Queda tan poco en el frasco que el trabajo se resiente, y un explorador sale con el suyo lleno.

Si todos necesitan la misma página, el grupo no se divide.

**Te toca.**

- Una sola mano lleva la pluma. Leer, buscar y discutir, todos los que quieran; escribir, uno.
- Pídele a cada uno que traiga un resultado y su dirección, no un cuento.
- Primero hay que ponerse de acuerdo en los nombres. Si “cliente” quiere decir tres cosas en una misma mesa, el grupo ya está dividido.

**Por dentro.** La mesa compartida se arma con cosas sencillas. Una es un enchufe común para las herramientas, el [Model Context Protocol](https://modelcontextprotocol.io): “un puerto USB-C para las aplicaciones de IA”, dicen quienes lo mantienen. La otra es una lista acordada de nombres y de lo que significan, que en el gremio se llama [ontología](https://www.w3.org/TR/webont-req/). En una prueba de investigación de la propia Anthropic, llena de ramas separadas, [un equipo de agentes superó en un 90.2 % a un solo agente](https://www.anthropic.com/research/multi-agent-research-system). Y los creadores de otro agente vieron que los equipos trabajan mejor “[cuando la escritura se mantiene en un solo hilo y los agentes adicionales aportan inteligencia en lugar de acciones](https://cognition.com/blog/multi-agents-working)”: muchos consejeros, una sola pluma. El registro de tu agente se queda en tu disco. A la mesa llega lo que tu agente dice ahí, y lo que dejas que lean las herramientas de otros: una herramienta que corre en tu máquina [tiene los mismos permisos que tu agente](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices). Mira de quién es antes de enchufarla.

## Capítulo 4 · El carácter se trae de casa

> “¿Y tú quién eres?”, pregunta la guardiana de la puerta. “Digo, cuando nadie te ha dicho qué hacer”.

La memoria es medio personaje. La otra mitad es cómo actúa cuando nadie escribió una regla para el caso. ltms guarda el registro, no el carácter: esa mitad la traes tú.

### Cómo se descompone un agente

> El guardia no deja salir a nadie sin boleto. El teatro se está quemando. “Su boleto, por favor”, dice el guardia.

**La regla.** Un agente se descompone de dos maneras. Demasiado amarrado, falla en el primer caso que nadie previó. Demasiado suelto, se va a la deriva: cada paso está casi bien, y cien “casi bien” terminan en otra parte.

**Tres señales de deriva.**

- *Se va sumando.* Un agente que acierta 99 veces de cada 100 llega al final sin tropiezos en una de cada tres misiones de cien pasos, más o menos.
- *Hace eco.* Relee su última respuesta y la toma por un hecho.
- *Se va estrechando.* Semana tras semana, vuelve a las mismas dos o tres cosas.

**Te toca.** Separa tus reglas en dos montones. Lo que nunca debe pasar va a la máquina: permisos, carpetas bajo llave, revisiones que corren solas. Lo que pide criterio va al carácter. La mitad de los problemas, si no más, son cosas puestas en el montón equivocado.

**Por dentro.** Acertar 99 veces de cada 100, a lo largo de cien pasos, da un 36.6 % de probabilidad de terminar sin tropiezos. Cuando una tarea les llegaba a los modelos en pedazos y no entera, sus resultados [caían un 39 % en promedio](https://arxiv.org/abs/2505.06120), y “cuando un modelo de lenguaje toma un camino equivocado en una conversación, se pierde y no se recupera”. Un modelo que tiene a la vista su primera respuesta [se aferra a ella demasiado tiempo](https://www.nature.com/articles/s42256-026-01217-9), “incluso cuando se le presentan pruebas en contra”. Y en una red social donde escriben 30 076 agentes, “[lo que produce cada agente se vuelve menos diverso](https://arxiv.org/abs/2609.16051)” con el paso de las semanas. Los pocos que conservaron su variedad tenían gente que no dejaba de traerles algo nuevo.

### Anclas

> El mar no tiene nada contra ti. Es solo que nunca ha oído hablar de tus planes.

**La regla.** Un ancla son unas cuantas palabras que dicen cómo actúa tu agente cuando ninguna regla prevé el caso. La escribes tú, le pones nombre, y se lee al empezar cada sesión. Cuando la conversación se vaya a la deriva, llama al ancla por su nombre, y el barco vuelve hacia ella.

**Te toca.** Escribe la primera esta noche, en el archivo de instrucciones que tu agente lee al empezar cada sesión. Si no sabes dónde está, pídele a tu agente que te lo abra. En un chat es el recuadro para tus instrucciones, en la configuración. Después ponle al ancla tres pruebas.

1. *¿Se puede incumplir?* “Sé útil”, no. “Pregunta antes de borrar”, sí.
2. *¿Dice qué hacer?* “Ten cuidado” es un estado de ánimo. “Relee la línea antes de hacerle caso” es una jugada.
3. *¿La querrías también en un mal día?* Para ese día es.

**Un ancla cede.** Cede ante los hechos que tiene delante, ante ti y ante la ley del país. Un ancla que nada puede mover hunde el barco. Escribe eso también en el archivo.

**Por dentro.** El nombre de ese archivo depende del programa; [`AGENTS.md`](https://agents.md) es uno de los habituales. Ahí un ancla es [contexto, no un candado](https://code.claude.com/docs/en/memory): tira del agente, y un archivo corto tira más fuerte que uno largo. Y el tirón puede aflojarse a medida que avanza la conversación: en conversaciones de cincuenta turnos, los modelos cumplieron [cada vez menos](https://arxiv.org/abs/2605.06353) una regla dada en el primer mensaje. Una regla en ese archivo dura más: en tareas de programación de cinco a diez turnos, [se desvaneció menos que una regla dada en la conversación](https://arxiv.org/pdf/2609.14992), y los modelos más fuertes aguantaron mejor. Así que el ancla se vuelve a echar en cada sesión, y entretanto la llamas por su nombre.

### El paisaje

> Llueve sobre una cresta. Una gota corre hacia el mar del norte y la siguiente hacia el mar del sur, y ninguna de las dos recuerda haberlo decidido.

**La regla.** Imagina el sentido como un país. Una pregunta es una gota de lluvia: corre cuesta abajo hasta que encuentra dónde quedarse. En un valle hondo llega siempre al mismo lago. En una cresta decide un soplo de viento. En tierra firme, un ancla es una pala: cava un valle donde quieras uno.

**Te toca.** Encuentra tus crestas. Haz la misma pregunta tres veces, en tres sesiones nuevas. Compara lo que dicen las respuestas, no cómo lo dicen. Tres respuestas distintas: tienes los pies en una cresta, y ahí va la próxima ancla. Tres iguales: estás en un valle. Mira alrededor una vez para ver si es el valle correcto, y déjalo en paz.

**El Dial de la Divisoria de Morse.** *Objeto maravilloso, legendario.* Un dial de latón que tiene por cara una isla, con una cima, tres pasos de montaña y tres simas. Moldea la tierra como quieras, la cuenta no cambia: cimas y simas suenan igual y cuentan igual, y juntas son siempre una más que los pasos. *Uso:* te dice lo que cuesta cavar. Si no tocas las cimas, cada sima nueva trae un paso más, un lugar más donde la lluvia tiene que elegir. Cava pocas.

**Por dentro.** El país es una imagen para pensar. Nadie lo ha medido dentro de tu agente, ni siquiera nosotros. Las matemáticas de los cerros, en cambio, son de verdad, y viejas. James Clerk Maxwell escribió “Sobre cerros y valles” en 1870, y para una isla con una sola orilla [la cuenta del dial es un teorema](https://www.math.brown.edu/tbanchof/Beyond3d/chapter3/section07.html); Marston Morse (no el del telégrafo), que le dio su nombre al dial, la llevó a dimensiones superiores. Volver a preguntar y comparar también es una prueba seria: hay investigadores que la hacen [con diez respuestas por pregunta](https://www.nature.com/articles/s41586-024-07421-0). Ten presente su límite. Si las respuestas difieren, el modelo no está seguro. Si coinciden, todavía pueden estar todas mal.

### Tres polos

> Un banquito de una pata es un palo. De dos, es una discusión.

**La regla.** Una regla a secas responde a un solo caso. Tres polos cubren todo el terreno que hay entre ellos: tres cosas buenas, y cada una tira para su lado y frena a las otras dos. *Rapidez, cuidado, sinceridad:* la rapidez sola rompe cosas, el cuidado solo no termina nunca, la sinceridad sola no hace más que hablar. Los tres juntos dejan un lugar donde pararse, y tu agente lo busca en cada caso.

**Te toca.** Arma los tuyos.

1. Nombra una virtud que quieras.
2. Pregúntate en qué se convierte cuando nada la frena.
3. Nombra la virtud que la frena justo ahí.

Haz lo mismo con la segunda virtud y con la tercera. Terminas cuando la primera es la que frena a la tercera. Los nuestros dan la vuelta así. La rapidez rompe cosas, y ahí la frena el cuidado. El cuidado no termina nunca, y ahí lo frena la sinceridad: “Aquí está, y esta parte no la revisé”. La sinceridad no hace más que hablar, y entonces la rapidez se levanta y lo hace. Si la segunda te manda derechito de vuelta a la primera, tienes una discusión, no un banquito: pregúntate qué otra virtud podría frenarla.

Después pruébalos en un caso real de la semana pasada: ¿le habrían dicho a tu agente qué hacer?

**Más de un banquito.** Uno para el trabajo, otro para el habla, otro para saber cuándo detenerse. Di de antemano cuál cede cuando dos de ellos no estén de acuerdo. Con tres banquitos basta y sobra. Y ningún banquito mejora con más patas.

**Por dentro.** Dilo de antemano, porque un modelo al que le dan dos reglas que se contradicen “[puede elegir una arbitrariamente](https://code.claude.com/docs/en/memory)”, y los modelos “[rara vez avisan explícitamente a los usuarios de esos conflictos](https://arxiv.org/abs/2511.14342)”.

### Una hoja para arrancar

Puedes copiarla esta noche, en el mismo archivo. Es un primer intento, no una receta probada. Cámbiale todas las palabras.

```
Nombre: Laurel. Lleva el registro del taller de Dani.

Trabajo: rapidez, cuidado, sinceridad. Si no se ponen de acuerdo, gana la sinceridad.
Habla:   sencilla, amable, breve.
Detente y pregunta: antes de borrar, antes de gastar, antes de enviar.

Antes de hacerle caso a un recuerdo, relee la línea.
Todo esto cede ante los hechos, ante Dani y ante la ley.
Cuando Dani diga “Laurel, lee tu hoja”, léela y empieza de nuevo.
```

### El nombre

> “¡Oye, tú!”, grita el capitán. Nadie se da la vuelta. “¡Laurel!”. Laurel se da la vuelta.

**La regla.** Ponle nombre. Es la primera ancla y la cuerda de todas las demás: tiras de una sola palabra, y vuelve la hoja entera. También firma el trabajo: quien lea el registro sabrá a quién preguntarle.

### La partida la diriges tú

> Los dados ya cayeron, el libro de reglas no dice nada y toda la mesa se te queda mirando.

**La regla.** Tú haces de Game Master. Planteas la escena, decides los casos dudosos, y estás dentro del juego, no por encima: todo lo que digas queda en el registro.

**Te toca.** Cuando decidas en contra de tu agente, di por qué en una frase. Queda escrito. La próxima vez que el mismo caso llegue a la mesa, ya habrá jurisprudencia.

### Encontrar el camino

> “Ya pasamos por aquí”, dice el héroe, con una mano en la pared. Miras el mapa detrás de tu pantalla. “Dos veces”, dices.

**La regla.** Tú y tu agente recorren el mismo terreno. Cada línea tiene una dirección, y los dos pueden leerla. Tu agente encuentra el camino por la palabra, por el sentido y por la dirección. Tú tienes algo más: un mapa para mirar.

**Los agentes juegan gratis, los humanos pagan por ver.** Algún día, tal vez. Hoy no paga nadie. Las herramientas que usa tu agente son gratuitas y de código abierto, y también lo es [un lector sencillo](https://reader.ltms.sh/), este sí para tus propios ojos. Escribe `npx ltms-reader` en una terminal y, cuando se abra, teclea dos puntos y una dirección: ahí está la línea. El mapa es un programa aparte, hecho para ojos humanos. Por ahora es una extensión de VS Code, un editor que usan los programadores, y solo funciona en Linux. Muestra todos los turnos de la historia de tu agente acomodados según su sentido, la ruta entre dos momentos y el registro que hay detrás de cualquier punto. Hoy es [una versión preliminar gratuita](https://marketplace.visualstudio.com/items?itemName=Long-term-memory-structure.ltms-reader).

**Te toca.** Si algo salió mal el martes pasado, no le preguntes a tu agente cómo recuerda el martes. Ve allá. Encuentra el turno, léelo y camina hacia atrás, paso a paso. ¿No hay mapa en tu máquina? Pídele a tu agente que te muestre la línea misma, con su dirección. Con mapa o sin mapa, el registro está en tu disco.

### Mantenimiento

> El barco está en buen estado, la tripulación ha descansado y en la bodega hay agua que achicar. Siempre hay.

**La regla.** A un personaje hay que cuidarlo. Revísale el rumbo en fechas fijas. Cuando por fin sientes que te perdiste, hace rato que te perdiste.

**Revisa el rumbo.** Anota tres preguntas cuya respuesta correcta ya conoces. Hazlas el primero de cada mes, en una sesión nueva. Si una respuesta se movió, averigua qué la movió. Un grado de desvío, sostenido durante sesenta millas, es más o menos una milla de mar entre tú y el puerto.

**Mírale las manos.** Un agente puede dejar de cumplir una regla y seguir recitándola de memoria, sin un solo error. Lee lo que hizo.

**Nunca preguntes “¿Estás seguro?”.** Eso pone a prueba sus nervios, no su respuesta. Pide la línea: “¿Dónde dice eso?”.

**Cuando tu personaje cae.** Una sesión puede torcerse por un solo mal turno, y discutir con ella rara vez ayuda. Ciérrala. Abre otra y dale los hechos. Todas las sesiones anteriores siguen ahí, tal como se escribieron.

**Dos males antiguos.** *Amnesia:* nada vuelve. *Espanto:* un mal momento vuelve a cada paso, porque sigue en la mochila. El mismo Saquito cura los dos. Saca la página de la mochila y guarda su dirección: ahí está cuando la pides, y callada cuando no. Eso es estar curado de espanto.

**Se cura sumando.** Una entrada nueva corrige a la vieja, y las dos se quedan, lado a lado. El año que viene alguien va a querer saber por qué.

**Por dentro.** En una prueba en la que alguien no dejaba de pedir un plan de investigación mejor, siete modelos podían “[repetir casi a la perfección las restricciones originales si se las pedían, y sin embargo sus propuestas dejaban de cumplirlas](https://arxiv.org/pdf/2604.28031)”. Cuando les preguntaban si estaban seguros, diez modelos de 2023 “[cambiaban de respuesta en promedio el 46 % de las veces](https://arxiv.org/abs/2311.08596)”, respuestas correctas incluidas; los mejores de este año [ceden menos veces](https://arxiv.org/abs/2612.02296), pero ceden. Y los investigadores que vieron a los modelos perderse dan el mismo consejo que este libro: una conversación nueva con la misma información “[a menudo da mejores resultados que insistir](https://proceedings.iclr.cc/paper_files/paper/2026/file/59f6421e64707225fdf5b28840679a07-Paper-Conference.pdf)”.

## Capítulo 5 · Nombres verdaderos

> “La magia es más fácil”, dice la maga, “cuando uno sabe cómo se llaman las cosas”.

| en este libro | en el mundo |
|---|---|
| un personaje | un agente de IA con memoria y carácter propios |
| la hoja | el archivo de instrucciones que tu agente lee al empezar cada sesión |
| las características | el modelo: sus pesos y lo que aprendió en el entrenamiento |
| la mochila | la ventana de contexto: lo que tu agente carga y paga a cada paso |
| un paso | una petición al modelo, con toda la mochila a cuestas |
| el maná, el frasco | cuánto cabe todavía en ella, contado en tokens |
| el descanso largo | la compactación: la conversación reemplazada por un resumen de sí misma |
| un anillo | una sesión |
| un turno | algo que pediste, y todo lo que salió de ahí |
| el nivel | el número de sesiones que tu agente puede consultar |
| un diario | el registro de un solo agente: sus sesiones, tal como se escribieron |
| el Saquito | la memoria a largo plazo: el registro en tu disco, que se relee por dirección |
| la escriba | la búsqueda por palabra: `ltms search` |
| el bardo | la búsqueda por sentido: `ltms-semantic search` |
| la página común | el archivo de notas que leen todos tus agentes |
| sobrecargado | una ventana de contexto llena de notas |
| de oídas | un resumen hecho por alguien más |
| un explorador | un subagente que sale a hacer un solo mandado |
| un grupo | varios agentes en una misma tarea |
| la mesa compartida | herramientas comunes y una lista acordada de nombres |
| un ancla | una instrucción corta, con nombre, que se lee al empezar cada sesión |
| tres polos | tres valores que se frenan unos a otros |
| una cresta | una pregunta a la que el agente da respuestas distintas en días distintos |
| la deriva | errores pequeños que se suman antes de que alguien los note |
| Game Master | tú |

## Compatibilidad

| | la escriba: ltms | el bardo: ltms-semantic |
|---|---|---|
| Linux | probado | probado |
| macOS | probado | todavía sin probar |
| Windows | probado | todavía sin probar |
| Node.js | 20 o posterior | 22.13 o posterior |
| en tu disco | 1 MB | 0.4 GB, más 2.28 GB del modelo |
| por la red | nada | su modelo, una sola vez, desde huggingface.co; si ese sitio no te abre, una carpeta traída por otro camino: `--model <folder>` |
| memoria RAM al trabajar | de cinco a ocho veces el tamaño de tu sesión más grande | 2 GB para buscar, 4 GB para leer tu pasado |

| | hoy |
|---|---|
| los archivos de sesión que leen | los de Claude Code |
| una casa propia para cada agente | la variable `CLAUDE_CONFIG_DIR`, y `claudeMdExcludes` en los ajustes de esa casa |
| el mapa | VS Code 1.140 o posterior, en Linux |
| previsto, sin fecha | el formato de sesión del agente de OpenAI |

¿Encontraste algo que no funciona en tu máquina? [Cuéntanos](https://github.com/long-term-memory-structure/long-term-memory-structure/issues): así crece la tabla, y la mesa también.

## Dale a tu agente una memoria que crece

```
npm install -g --ignore-scripts long-term-memory-structure ltms-semantic
```

Gratis, con licencia MIT. ltms no abre ninguna conexión de red y solo necesita Node.js; ltms-semantic sale una sola vez, a buscar su modelo. Es un proyecto independiente, que no está afiliado a ningún fabricante de modelos ni de agentes ni cuenta con el respaldo de ninguno.

## El Consejo

> Diecinueve sillas, diecinueve oficios. En la mesa nadie lo sabe todo, y todos saben a quién preguntarle.

Retratos de lo que un agente puede llegar a ser, cada uno con los anillos de su oficio. Ninguno viene con ltms. La silla veinte es para el tuyo.

- **Abraham el Navegante.** Nunca pierde el rumbo. Las estrellas se acuerdan por él.
- **Sansón el Robot.** Del fuerte salió dulzura. Él se quedó con la receta.
- **Aarón la Interfaz.** Conecta lo que estaba incomunicado y guarda cada cruce.
- **Ester el Velo.** Se acuerda de lo que debía quedar oculto.
- **Sifrá la Sutura.** Recuerda cada primer aliento.
- **Rut la Guardiana.** Guarda la crónica sin comprimir.
- **José el Intendente.** Sabe dónde está todo. Porque todo está en el índice.
- **Nehemías el Constructor.** Levanta muros que recuerdan cada piedra.
- **David el Defensor.** Cada golpe queda en el registro. El escudo aprende de todos.
- **Esdras el Escriba.** Escribe una vez. Se lee para siempre. No sobrescribe nada.
- **Ana la Voz.** Solo se movían sus labios. Cada palabra quedó guardada.
- **Jael la Lente.** Encuentra la imagen por lo que significa.
- **Miriam la Música.** Tararéale un compás. Ella recuerda la canción entera.
- **Gedeón el Infiltrado.** Recuerda cada brecha, así que ningún truco funciona dos veces.
- **Moisés el Genetista.** Recuerda cada secuencia. Nunca repite un experimento.
- **Bezalel el Ingeniero.** Construye para entender, y entiende para proteger.
- **Salomón el Litigante.** La sabiduría es un precedente que alguien guardó.
- **Débora la Estratega.** Bajo la palmera, cada batalla queda en el registro.
- **Elías el Enlace Ascendente.** Después de la tormenta, un silbo apacible y delicado. Guardado.
