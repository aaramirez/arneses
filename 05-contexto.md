---
titulo: "El motor de contexto y la compactación"
curso: "Cómo construir un arnés"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/arneses/05-contexto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El motor de contexto y la compactación

*El modelo no recuerda nada entre una llamada y la siguiente: en cada turno ve solo lo que el arnés le pone delante. Elegir eso, dentro de un presupuesto fijo, y resumir sin perder el hilo cuando la ventana se llena, es el trabajo del motor de contexto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/05-contexto.html.

## Ensamblar el contexto: instrucciones, herramientas, memoria e historia

Un modelo de lenguaje no tiene memoria entre llamadas. Cada vez que el bucle lo invoca (capítulo 2), le manda un paquete de texto completo, y el modelo responde mirando **solo** ese paquete. Si algo no está ahí, para el modelo no existe: ni la conversación de hace cinco minutos, ni la regla del proyecto, ni el resultado de la herramienta que corrió hace tres turnos.

Ese paquete es el **contexto** (*context*), y cabe en una **ventana de contexto** (*context window*) de tamaño fijo, medida en **tokens** (*tokens*, los fragmentos de palabra con que el modelo cuenta y con que se cobra). La pieza del arnés que decide qué entra en cada turno es el **motor de contexto** (*context engine*). Responde una sola pregunta: ¿qué debería saber el modelo ahora?

> **Imagínalo así.** Piensa en un médico de guardia que recibe a un paciente que no conoce. No lee los 400 folios de la historia clínica: alguien le arma una carpeta con el motivo de consulta, las alergias, la medicación actual, los últimos análisis y un resumen de lo anterior. Si la carpeta omite la alergia a la penicilina, el médico más brillante del hospital se equivoca. El motor de contexto es quien arma esa carpeta, cada vez, con un límite de páginas.

En casi todos los arneses, el contexto de un turno se arma con las mismas capas, en un orden parecido:

1. **Instrucciones del sistema** (*system prompt*): quién es el agente, su tarea y su tono. Cambian poco.
2. **Definiciones de herramientas** (*tool definitions*): el nombre, la descripción y el esquema de cada herramienta que el agente puede usar en este turno (capítulo 3). Pesan más de lo que parece: veinte herramientas con buenos esquemas ocupan miles de tokens.
3. **Contexto del proyecto y memoria**: archivos de reglas como `AGENTS.md` o `CLAUDE.md`, hechos que el agente guardó de tareas anteriores (capítulo 14) y documentos recuperados para esta tarea.
4. **Historia de la sesión**: los mensajes anteriores, con las llamadas a herramientas y sus resultados. Es la capa que más crece.
5. **El pedido actual**: lo último que dijo la persona o el evento que activó al agente.

Por debajo de todo queda un espacio que no se llena: la **reserva para la respuesta** (*output reserve*), los tokens que el modelo necesita para contestar.

*Diagrama: **La anatomía del contexto de un turno.** Cada franja es una capa, de arriba abajo en el orden en que el motor la arma, con una altura que sugiere lo que suele ocupar. A la derecha, de dónde viene cada capa: su procedencia. Las capas de arriba son estables y se pueden guardar en caché; la historia crece turno a turno; la reserva para la respuesta, abajo, nunca se ocupa.* ([ver el diagrama](https://aaramirez.github.io/arneses/05-contexto.html#05-diagrama-1))

El motor no copia todo lo que existe. **Selecciona** (qué entra), **ordena** (qué va primero), **compone** (en qué formato) y **anota la procedencia** (*provenance*) de cada bloque: de dónde salió. Esa anotación parece un detalle, pero es lo que permite contestar después, cuando el agente se equivoca, la pregunta «¿por qué el modelo creía esto?».

Una distinción importante: el motor decide qué es **relevante**, no qué está **permitido**. Si un documento contiene datos que este usuario no puede ver, no es el motor quien lo filtra por buena voluntad, sino las políticas (capítulo 7) y el gobierno de datos (capítulo 11). Mezclar las dos decisiones en el mismo código es la forma más rápida de que un día se cuele un dato porque «era muy relevante».

## El presupuesto de contexto

La ventana tiene un tamaño fijo, que depende del modelo: de decenas de miles a más de un millón de tokens. Pero que quepa no quiere decir que convenga. Tres razones hacen del contexto un **presupuesto** (*budget*) que se administra:

- **Costo.** Cada token de entrada se paga en cada turno. Un agente que arrastra 150.000 tokens de historia en un bucle de 30 turnos paga esa historia 30 veces. La caché de prompts del capítulo 4 abarata las capas estables, no la historia que cambia.
- **Latencia.** Más tokens de entrada, más tiempo hasta el primer token de respuesta.
- **Calidad.** Los modelos atienden peor lo que está enterrado en medio de un contexto muy largo. Con el contexto lleno de ruido (resultados de herramientas que ya no importan, intentos fallidos), el modelo se distrae, repite pasos o sigue un dato viejo. A ese deterioro se le llama a veces **podredumbre del contexto** (*context rot*).

Por eso el arnés fija un presupuesto por debajo del máximo del modelo, y lo reparte. Un reparto típico reserva una parte fija para instrucciones y herramientas, un tope para memoria y documentos, y deja el resto para la historia, siempre con la reserva para la respuesta intacta.

> **En la práctica.** La idea de tratar el contexto como un recurso escaso tiene nombre en la industria: **ingeniería de contexto** (*context engineering*). La práctica se resume en buscar el conjunto más pequeño de tokens que hace probable el resultado correcto. Sale más a cuenta sacar del contexto una herramienta que el agente no va a usar en esta tarea que escribir instrucciones más largas pidiéndole que no la use.

Cuando todo no cabe, el motor decide con una **prioridad** por capa. Las instrucciones del sistema y el pedido actual no se recortan nunca; los resultados viejos de herramientas son lo primero que se va. Pruébalo: arma el contexto de un agente de soporte con un presupuesto que tú eliges.

> **Laboratorio interactivo: Arma el contexto con un presupuesto**
>
> Mueve el presupuesto y enciende o apaga los bloques candidatos. El motor los mete en orden de prioridad hasta que se acaba el espacio; lo que no cabe queda fuera, con su procedencia anotada. Mira qué pregunta del cliente deja de poder contestarse cuando un bloque se queda afuera.
>
> Se usa en la página: https://aaramirez.github.io/arneses/05-contexto.html#05-lab-1

## Compactar: umbrales, qué se resume y dónde se corta

En una sesión larga, tarde o temprano la historia invade la reserva. Entonces el motor **compacta** (*compaction*): reemplaza parte de la historia por algo más corto. Hacerlo bien tiene tres decisiones: cuándo, qué y dónde cortar.

> **Imagínalo así.** Es como el acta de una reunión de seis horas. Nadie relee la transcripción completa al día siguiente: se lee el acta, con los acuerdos, los pendientes y quién hace qué. Pero la última media hora, donde se discutía el punto que sigue abierto, se conserva palabra por palabra, porque ahí cualquier matiz importa.

**Cuándo.** Con un **umbral** (*threshold*). El diseño más común define dos números: la reserva (cuántos tokens deben quedar libres para la respuesta) y cuánta historia reciente se conserva literal. La compactación se dispara cuando la historia invade la reserva, no antes. Muchos agentes de código lo hacen solos al llegar a un porcentaje de la ventana, y además dejan que la persona lo pida a mano con un comando.

**Qué.** En dos fases, de la más barata a la más cara:

1. **Recorte sin modelo** (*truncation*). Los resultados de herramientas enormes, como un listado de 5.000 líneas o un JSON gigante, se cortan a un tamaño máximo y se marcan: `[recortado: 4.870 líneas omitidas]`. No cuesta una llamada al modelo y muchas veces alcanza.
2. **Resumen** (*summarization*). Si el recorte no basta, la parte antigua de la historia se reemplaza por un resumen que escribe el modelo. Aquí está el riesgo: un resumen libre pierde justo lo que no parecía importante. Por eso el arnés exige un **resumen estructurado**, con campos fijos: objetivo, restricciones, progreso, decisiones tomadas, próximos pasos, datos críticos y archivos tocados. El modelo propone el texto; la forma la fija el contrato, y un validador la comprueba antes de aceptar el resumen.

**Dónde cortar.** La historia se divide en una región antigua (se resume) y una región reciente (se conserva literal). El **punto de corte seguro** (*safe cut point*) nunca cae entre una llamada a herramienta y su resultado: separarlos dejaría al modelo con un resultado huérfano o con una llamada sin respuesta, y varios proveedores rechazan directamente un mensaje así.

*Diagrama: **El flujo de una compactación.** El bucle pide el contexto del turno; el motor mide y ve que la historia invade la reserva. Primero recorta los resultados grandes, sin modelo. Si no alcanza, elige el punto de corte seguro y le pide al modelo un resumen de la región antigua con la forma del contrato. El validador revisa los campos; la sesión guarda el resumen como un bloque nuevo, sin borrar los mensajes originales, y el motor arma el contexto con resumen más región reciente. Cada paso publica un evento.* ([ver el diagrama](https://aaramirez.github.io/arneses/05-contexto.html#05-diagrama-2))

Observa un detalle del diagrama: la sesión **no borra** los mensajes originales. El resumen reemplaza la historia en lo que ve el modelo, no en lo que guarda el arnés. Si mañana alguien audita la ejecución, o si el resumen resulta malo, los mensajes completos siguen ahí.

En código, la política de compactación es un dato de configuración, no algo que decide el modelo:

```
interface PoliticaDeCompactacion {
  reservaTokens: number;          // libres para la respuesta
  conservarRecientesTokens: number; // historia que se deja literal
  maxCaracteresResultado: number; // fase 1: recorte de resultados
}

interface ResumenCompactado {
  objetivo: string;
  restricciones: string[];
  progreso: string[];
  decisiones: string[];
  proximosPasos: string[];
  datosCriticos: string[];
  archivosTocados: string[];
  primerMensajeConservado: string; // dónde empieza la región literal
  procedencia: "compactacion";
}

function compactar(historia: Mensaje[], p: PoliticaDeCompactacion, presupuesto: number) {
  let h = recortarResultados(historia, p.maxCaracteresResultado); // fase 1
  if (tokens(h) + p.reservaTokens <= presupuesto) return { historia: h, resumen: null };
  const corte = corteSeguro(h, p.conservarRecientesTokens); // no separa llamada y resultado
  const resumen = validarResumen(pedirResumen(h.slice(0, corte))); // fase 2
  // la sesión guarda los originales: el resumen solo cambia lo que ve el modelo
  return { historia: h.slice(corte), resumen };
}
```

Ahora mira la ventana llenarse turno a turno. Cada mensaje trae un dato que la tarea necesitará más adelante.

> **Laboratorio interactivo: La ventana que se llena: qué se compacta en cada umbral y qué se pierde**
>
> Avanza los turnos de una sesión de soporte y mira crecer la historia. Mueve la reserva, la historia reciente que se conserva y el tamaño máximo de un resultado, y elige entre resumen libre y resumen estructurado. La lista de abajo dice qué datos sigue sabiendo el modelo y cuáles se perdieron en cada compactación.
>
> Se usa en la página: https://aaramirez.github.io/arneses/05-contexto.html#05-lab-2

### Práctica (en el navegador): Cuenta los tokens de tu propio contexto

Vas a medir cuánto pesa un contexto real con un contador de tokens público y gratuito. Abre https://tiktokenizer.vercel.app (no pide registro).

1. Pega un párrafo de este capítulo en español y anota cuántos tokens cuenta. Pega el mismo texto traducido al inglés (cualquier traductor sirve) y compara.
2. Pega una definición de herramienta en JSON, por ejemplo la de `leer_archivo` con su esquema del capítulo 3, y anota cuántos tokens ocupa una sola herramienta.
3. Multiplica: si un agente tiene 25 herramientas parecidas, ¿cuántos tokens se van en definiciones antes de que la persona escriba nada?
4. Pega un resultado típico de herramienta, como la salida de un listado de archivos largo, y compara su peso con el de una pregunta del usuario.

**Qué observar:** el español suele usar más tokens que el inglés para el mismo texto, y las herramientas y los resultados pesan mucho más que las frases de la conversación. Los números cambian según el tokenizador (cada familia de modelos tiene el suyo), pero la proporción entre capas se mantiene, y es la que justifica el presupuesto y el recorte de resultados.

## Sesiones en árbol: bifurcar y volver

Una sesión no tiene por qué ser una línea recta. A veces el agente toma un camino que no sirve: intentó arreglar un error reescribiendo medio módulo y lo empeoró. Lo natural es volver a un punto anterior y probar otra cosa. Si el arnés guarda la sesión como una lista, volver significa borrar. Si la guarda como un **árbol** (*session tree*), volver significa abrir una rama nueva desde un **punto de control** (*checkpoint*), y la rama abandonada sigue existiendo.

> **Imagínalo así.** Es el historial de un documento compartido con versiones. Vuelves a la versión del martes y sigues escribiendo desde ahí, pero la del miércoles no desaparece: si mañana descubres que tenía un párrafo bueno, lo recuperas. Lo que no haces es pegar el miércoles completo en el texto nuevo; como mucho, una nota que dice qué se intentó.

Hay dos operaciones que conviene no confundir:

- **Navegar dentro de la misma sesión**: la sesión sigue desde un punto anterior. El arnés guarda un **resumen de la rama abandonada** (*branch summary*), con la misma forma estructurada de la compactación, y lo pone en el contexto de la rama nueva. Así el modelo sabe qué se intentó y por qué no funcionó, sin cargar todos los mensajes de ese intento.
- **Bifurcar en una sesión nueva** (*fork*): se crea otra sesión que comparte la historia hasta el punto de control y desde ahí es independiente. Sirve para explorar dos enfoques en paralelo o para que otra persona continúe sin tocar la sesión original.

*Diagrama: **Una sesión en árbol.** Los círculos son puntos de control y el tronco es la historia compartida. En el punto 3 la sesión se ramificó: la rama A (punteada) fue un intento que no sirvió y quedó guardada; la rama B continúa desde el mismo punto y lleva en su contexto el resumen de la rama A, el recuadro naranja. Abajo, una bifurcación a una sesión nueva, que copia el tronco y sigue por su cuenta.* ([ver el diagrama](https://aaramirez.github.io/arneses/05-contexto.html#05-diagrama-3))

Varios arneses del mercado ya trabajan así. Los agentes de código suelen dejar retomar una sesión anterior y bifurcarla en otra; algunos, como el agente de terminal Pi (https://github.com/earendil-works/pi), muestran la sesión como un árbol navegable y resumen la rama que se deja. Los SDK con persistencia, como LangGraph, guardan un punto de control por paso y permiten reanudar desde cualquiera.

> **Laboratorio interactivo: Bifurca una sesión y compara las dos ramas**
>
> Elige el punto de control desde donde vuelves y la instrucción nueva. Compara lo que ve el modelo en la rama original y en la rama nueva, con y sin el resumen de la rama abandonada. Fíjate en qué error repite la rama nueva cuando no lleva el resumen.
>
> Se usa en la página: https://aaramirez.github.io/arneses/05-contexto.html#05-lab-3

## Contexto por proyecto y por agente

No todo el contexto nace en la conversación. Una parte se carga de archivos, según dónde trabaja el agente y qué agente es. El patrón más extendido son los **archivos de instrucciones** (*instruction files*) en el repositorio: `AGENTS.md`, un formato abierto que leen varios agentes de código (https://agents.md), o `CLAUDE.md` en Claude Code. Se cargan en capas, de lo general a lo particular:

1. **Global del usuario**: preferencias que valen en todos los proyectos.
2. **Del proyecto**: cómo se compila, cómo se corren las pruebas, qué convenciones se siguen.
3. **De la carpeta**: reglas de un subsistema, que solo se cargan cuando el agente trabaja ahí.
4. **Del agente**: las instrucciones de un subagente especializado (capítulo 13), que no hereda todo lo anterior sino lo que su configuración dice.

*Diagrama: **Las capas del contexto por proyecto y por agente.** De arriba abajo, de lo más general a lo más específico. Cada capa se suma a la anterior y, si se contradicen, gana la más específica. A la derecha, el subagente: recibe solo las capas que su configuración pide, más su propio encargo, y no la historia completa del agente que lo llamó.* ([ver el diagrama](https://aaramirez.github.io/arneses/05-contexto.html#05-diagrama-4))

Dos reglas de diseño evitan sorpresas. La primera: el arnés registra **qué archivos de instrucciones cargó** en cada turno, como cualquier otro bloque con procedencia. La segunda: estos archivos son **contexto, no política**. Si `AGENTS.md` dice «no toques la carpeta `prod/`», eso es una sugerencia para el modelo; la regla que lo impide vive en el motor de políticas. Es el mismo principio del capítulo 1: los controles no viven en el prompt.

### Práctica (en la terminal): Encuentra los umbrales de compactación de un agente real

Vas a leer, sin ejecutarlo, el código de Codex CLI, un agente de código de código abierto, para encontrar cómo decide compactar. Necesitas `git`. El clon no extrae los archivos al disco (`--no-checkout`): las búsquedas leen directamente la última versión guardada, así que funciona igual en Windows, macOS y Linux.

```
git clone --depth 1 --no-checkout https://github.com/openai/codex
cd codex
git grep -n "auto_compact_token_limit" HEAD -- codex-rs/core/src/config
git grep -n "auto_compact_token_limit" HEAD -- codex-rs/core/src/agent/child_config.rs
git grep -n "AGENTS.md" HEAD -- codex-rs/core/src/agents_md.rs
```

1. En la primera búsqueda, ubica dónde se define el límite de tokens que dispara la compactación automática. Fíjate en que es una opción de configuración (`Option`): puede venir vacía y tomar un valor por defecto.
2. En la segunda, mira qué hace el arnés con ese límite cuando crea un agente hijo, un subagente: el contexto por agente se configura aparte.
3. En la tercera, lee los comentarios del principio de `agents_md.rs`: explican en qué orden se buscan y se juntan los `AGENTS.md`, de la raíz del proyecto hacia la carpeta de trabajo.
4. Cuando termines, puedes borrar la carpeta `codex`.

**Qué observar:** el umbral es un dato de configuración del arnés, no una decisión del modelo, y la carga de instrucciones por carpeta sigue las capas de la sección anterior. Los nombres de archivos y de opciones cambian entre versiones; si una búsqueda no encuentra nada, prueba con `git grep -n -i "compact" HEAD -- codex-rs/core/src`.

## Medir lo que se pierde al compactar

Una compactación que «funciona» puede estar perdiendo información en silencio. El agente sigue trabajando, pero ya no sabe que el cliente pidió no recibir llamadas, o que la prueba 14 se había excluido a propósito. El síntoma aparece veinte turnos después, lejos de la causa. Por eso la compactación se **mide**, como cualquier otra pieza.

La técnica más directa es una **prueba de retención** (*retention test*): se toma una sesión real, se marcan de antemano los datos que deben sobrevivir (restricciones, decisiones, cifras, nombres de archivo), se compacta y se le pregunta al modelo por cada dato usando solo el contexto compactado. El porcentaje que contesta bien es la **tasa de retención**. Se compara entre resumen libre y estructurado, entre umbrales distintos y entre modelos de resumen.

Otras señales que conviene registrar como eventos en cada compactación:

- tokens antes y después, y cuánto se ahorró;
- cuántos resultados recortó la fase 1 y cuántos mensajes resumió la fase 2;
- si el resumen pasó el validador a la primera o hubo que reintentar;
- qué pasó después: si en los turnos siguientes el agente volvió a pedir una información que ya tenía, es señal de que el resumen la perdió.

> **Un caso real.** Un equipo que operaba un agente de soporte interno notó que, en las conversaciones largas, el agente volvía a pedirle al empleado datos que ya había dado: el número de equipo, la oficina. El historial completo estaba guardado; el problema estaba en la compactación, que usaba un resumen libre y priorizaba lo último que se había hablado. Pasaron a un resumen estructurado con un campo de datos críticos del caso y una prueba de retención en su banco de evaluación (capítulo 15). Las repreguntas casi desaparecieron, y la prueba quedó como guardia para cuando cambiaran el modelo de resumen.

La idea que se lleva este capítulo: el modelo no ve el mundo, ve lo que el arnés le arma. Elegir eso, con un presupuesto, con procedencia y sin perder lo importante al resumir, es una pieza de ingeniería con contrato y métricas, no un prompt más largo.

**El contexto como un presupuesto que administra el arnés.**

### Pruébate

- **¿Por qué el modelo «olvida» algo que se dijo en la conversación, si la conversación está guardada?**
  Respuesta: Porque el modelo solo ve lo que el motor de contexto pone en cada llamada. Si ese mensaje se quedó fuera por el presupuesto o se perdió en una compactación, para el modelo no existe, aunque el arnés lo tenga guardado.
- **¿Cuáles son las dos fases de una compactación y por qué ese orden?**
  Respuesta: Primero el recorte de resultados de herramientas grandes, sin modelo, porque es barato y muchas veces alcanza; después, solo si no basta, el resumen de la región antigua, que cuesta una llamada al modelo y puede perder información.
- **¿Por qué el punto de corte no puede caer entre una llamada a herramienta y su resultado?**
  Respuesta: Porque el modelo quedaría con una llamada sin respuesta o un resultado sin su llamada; pierde el sentido de ese paso y varios proveedores rechazan un historial así.
- **¿Qué ventaja tiene un resumen estructurado frente a uno libre?**
  Respuesta: Sus campos fijos (objetivo, restricciones, decisiones, próximos pasos, datos críticos) obligan a conservar lo que la tarea necesita, y un validador puede comprobar que estén. Un resumen libre tiende a quedarse con lo último o lo más llamativo.
- **¿Qué diferencia hay entre navegar a un punto anterior de la misma sesión y bifurcar en una sesión nueva?**
  Respuesta: Navegar cambia desde dónde sigue la misma sesión y guarda un resumen de la rama abandonada; bifurcar crea otra sesión independiente que comparte la historia hasta el punto de control.
- **Si `AGENTS.md` dice «no modifiques la carpeta prod/», ¿el agente queda protegido?**
  Respuesta: No. Es contexto, una sugerencia para el modelo. La protección real es una regla en el motor de políticas, que el modelo no puede saltarse con palabras.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo divide un tokenizador el texto en tokens y por qué los idiomas distintos del inglés suelen necesitar más?
   Pista: busca «byte pair encoding tokenizer».
2. ¿Qué es una prueba de «aguja en un pajar» (*needle in a haystack*) y qué mide, y qué no, sobre la ventana de un modelo?
3. ¿Cómo funciona la caché de prompts por prefijo y por qué conviene poner las capas estables al principio del contexto?
   Pista: busca la documentación de prompt caching de cualquier proveedor.
4. ¿Qué es la recuperación aumentada por generación (RAG) y en qué se diferencia de meter documentos completos en el contexto?
5. ¿Qué técnicas existen para estimar el número de tokens de un texto sin llamar al tokenizador exacto del modelo?

### Para saber más

- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) · lectura, en inglés
- [AGENTS.md](https://agents.md) · formato abierto, en inglés
- [LangGraph: persistencia y puntos de control](https://docs.langchain.com/oss/python/langgraph/persistence) · documentación, en inglés
