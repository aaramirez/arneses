---
titulo: "Modelo más arnés: qué es un arnés"
curso: "Cómo construir un arnés"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/arneses/01-modelo-y-arnes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelo más arnés: qué es un arnés

*Un modelo de lenguaje solo predice texto: no lee archivos, no manda correos y no sabe quién le habla. Lo que lo convierte en un agente al que se le puede confiar trabajo es el software que lo rodea: el arnés.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/01-modelo-y-arnes.html.

## El modelo predice; el arnés decide qué se ejecuta

Empieza por lo que hace un **modelo de lenguaje** (*LLM*, *large language model*, modelo grande de lenguaje): recibe un texto y predice, pedazo a pedazo, el texto que debería seguir. Esos pedazos se llaman **tokens** (*tokens*, fragmentos de palabra con los que el modelo cuenta y con los que se cobra). Eso es todo. Un modelo no abre archivos, no consulta una base de datos, no manda un correo y no sabe si quien le escribe es la gerente de finanzas o un estudiante en práctica. Solo escribe.

Lo que cambió en los últimos años es que el modelo aprendió a escribir **pedidos de acción** con una forma fija. En vez de contestar «las ventas de octubre fueron…», puede contestar algo como `leer_archivo({"ruta": "ventas/2026-10.csv"})`. Eso es una **llamada a herramienta** (*tool call*): una propuesta, escrita en un formato que un programa puede leer, de que alguien ejecute una función con ciertos argumentos.

La palabra clave es *propuesta*. El modelo no ejecuta nada. Alguien tiene que leer esa propuesta, decidir si se permite, ejecutarla, devolverle el resultado y repetir hasta que la tarea termine. Ese alguien es el **arnés** (*harness*): el software que rodea al modelo y lo convierte en un **agente** (*agent*), un sistema que persigue una tarea en varios pasos usando herramientas.

> **Imagínalo así.** Piensa en un piloto de avión muy bueno que no puede tocar los mandos: solo habla por radio. Dice «baja el tren de aterrizaje», «gira 10 grados a la izquierda». La cabina es el arnés: convierte cada orden en un movimiento real, pero también tiene alarmas, límites y un copiloto. Si el piloto pide bajar el tren a 900 km/h, la cabina no obedece. El piloto propone; la cabina dispone.

Esa división de trabajo es la idea de todo el curso. El modelo es **probabilístico** (*probabilistic*): la misma pregunta puede dar respuestas distintas, y un texto bien armado puede convencerlo de casi cualquier cosa. El arnés es **determinista** (*deterministic*): ante la misma entrada hace siempre lo mismo, y sus reglas no se negocian con palabras. Por eso las decisiones que importan, como quién puede hacer qué, cuánto se puede gastar o qué datos salen de la empresa, viven en el arnés y no en el modelo.

*Diagrama: **La frontera entre lo que propone el modelo y lo que gobierna el arnés.** Arriba, lo probabilístico: interpretar el pedido, elegir qué intentar y analizar resultados. Al cruzar la línea gruesa, cada propuesta pasa a manos del arnés, que decide con reglas fijas la identidad, los permisos, los límites, las aprobaciones y el registro. Abajo, el mundo real, al que solo se llega a través del arnés.* ([ver el diagrama](https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-diagrama-3))

Mira cómo se reparte el trabajo en un pedido concreto. En el laboratorio, cada paso enciende la pieza que decide y lo anota en el registro. Fíjate en cuántas veces decide el modelo y cuántas el arnés.

> **Laboratorio interactivo: El modelo propone, el arnés dispone, paso a paso**
>
> Elige un pedido y avanza con «Siguiente» o con «Reproducir». En el pedido de borrar archivos, cambia la respuesta de la persona y compara los dos caminos. En el correo con una trampa, mira quién frena la fuga.
>
> Se usa en la página: https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-lab-1

## Las piezas de un arnés: bucle, herramientas, contexto, políticas, humano y registros

Un arnés de verdad tiene muchas piezas, y este curso dedica un capítulo a cada una. Para empezar bastan seis, las que aparecen en cualquier agente serio, desde un asistente de código en la terminal hasta una plataforma de agentes de una empresa.

*Diagrama: **La arquitectura mínima de un agente.** El modelo queda fuera del recuadro: es un servicio al que el arnés llama. Quien pide (una persona, una API o un evento) le habla al bucle, nunca al modelo directamente. Sigue las flechas: el contexto arma lo que ve el modelo, el bucle le entrega su propuesta a las políticas, que permiten, rechazan o piden aprobación; solo entonces las herramientas tocan el mundo, y su resultado vuelve al bucle. Las líneas punteadas bajan al registro: cada pieza escribe lo que hizo.* ([ver el diagrama](https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-diagrama-1))

1. **El bucle del agente** (*agent loop*). Repite un ciclo: le pasa al modelo lo que debe ver, recibe su propuesta, la hace ejecutar y le devuelve el resultado. Termina cuando el modelo da una respuesta final o cuando el arnés dice basta. Es el corazón, y el capítulo 2 lo construye línea por línea.
2. **Las herramientas** (*tools*). Funciones con un contrato: nombre, descripción, la forma exacta de sus argumentos (casi siempre en **JSON Schema**, un formato para describir datos) y qué efectos tienen. «Leer un archivo», «consultar ventas», «enviar un correo». Sin ellas, el agente solo puede hablar.
3. **El contexto** (*context*). Todo lo que el modelo ve en cada turno: instrucciones, herramientas disponibles, historia de la conversación, documentos. Cabe en una **ventana de contexto** (*context window*) de tamaño fijo, así que alguien tiene que elegir qué entra. Ese alguien es el arnés.
4. **Las políticas** (*policies*). Reglas que deciden, para cada acción propuesta, si se permite, si se rechaza o si necesita aprobación. Una regla dice, por ejemplo: «leer en `ventas/` se permite; borrar pide aprobación; enviar datos de clientes a un dominio externo se rechaza».
5. **El humano en el bucle** (*human-in-the-loop*, HITL). Cuando una política lo pide, el arnés pausa la tarea y le pregunta a una persona: aprobar, rechazar o corregir. La tarea sigue según la respuesta.
6. **Los registros** (*logs*) y la **auditoría** (*audit*). Cada pedido, cada propuesta, cada decisión de política y cada efecto quedan escritos, con quién, cuándo y por qué. Sin ellos no hay forma de explicar lo que hizo el agente. Muchos arneses los publican en formatos estándar como OpenTelemetry, para verlos en las mismas herramientas de monitoreo que el resto de los sistemas.

Hay más piezas que aparecerán después: la **puerta a los modelos** (*model gateway*), que aísla al arnés del proveedor; los **validadores** (*validators*) a los dos lados de cada acción; el **intermediario de credenciales** (*credential broker*), que usa las claves sin mostrárselas al modelo; la ejecución durable, que reanuda una tarea después de una caída. Todas encajan en este mismo esqueleto.

*Diagrama: **El flujo de un pedido por el arnés.** Seis participantes arriba y el tiempo corriendo hacia abajo. Cada flecha numerada es un mensaje: el bucle arma el contexto, el modelo propone una herramienta, las políticas la autorizan, la herramienta corre y su resultado vuelve al modelo como observación. Se repite hasta que el modelo responde sin pedir herramientas. A la derecha, los turnos; en la última columna, los puntos del registro que deja cada paso.* ([ver el diagrama](https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-diagrama-2))

¿Qué pasa si falta una pieza? Lo más instructivo es quitarlas una por una y mirar qué le ocurre a un pedido real.

> **Laboratorio interactivo: Desarma un arnés: quita una pieza y mira qué le pasa a un pedido sin ella**
>
> Elige un pedido y apaga piezas con los botones (o tocándolas en el dibujo). Lee qué le pasa al pedido: si no se cumple, si se cumple con riesgo de daño o si se cumple sin red. Prueba a quitar solo las políticas en el reembolso y en el correo del proveedor.
>
> Se usa en la página: https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-lab-2

Lo que muestra el laboratorio tiene un patrón. Sin bucle o sin herramientas, el pedido **no se cumple**: el agente se queda en la intención. Sin políticas, sin humano o sin registros, el pedido **sí se cumple**, y eso es lo peligroso: todo parece funcionar hasta el día en que un correo trae una instrucción escondida, el modelo la sigue y nadie lo detiene. Esa instrucción escondida tiene nombre, **inyección de prompts** (*prompt injection*), y es la razón por la que las reglas no pueden vivir en el texto que lee el modelo.

### Práctica (en la terminal): Encuentra las piezas en un SDK de agentes real

Vas a mirar, sin instalar nada ni ejecutarlo, el código de un SDK de agentes de código abierto: el OpenAI Agents SDK para Python. Necesitas `git` instalado; el clon pesa unas decenas de megabytes.

```
git clone --depth 1 https://github.com/openai/openai-agents-python
cd openai-agents-python
git ls-tree --name-only HEAD src/agents/
git grep -n "DEFAULT_MAX_TURNS ="
git grep -l "needs_approval" -- src
```

1. En la lista de `src/agents/`, busca un archivo o carpeta para cada pieza del capítulo: el bucle (`run.py`), las herramientas (`tool.py`), los modelos (`models/`), la memoria de sesión (`memory/`), los validadores (`guardrail.py`), el aislamiento (`sandbox/`) y los registros (`tracing/`).
2. Anota el valor de `DEFAULT_MAX_TURNS`: es el límite de turnos que pone el arnés si quien lo usa no dice otro.
3. Mira cuántos archivos mencionan `needs_approval`: ahí vive el humano en el bucle.
4. Cuando termines, puedes borrar la carpeta `openai-agents-python`.

**Qué observar:** cada pieza del diagrama es un módulo con nombre propio, y el límite de turnos es un número escrito en el código, no algo que decide el modelo. Al momento de escribir este capítulo, el valor era 10; los nombres de archivo pueden cambiar entre versiones, pero las piezas siguen ahí.

## La constitución de la arquitectura: principios que no se negocian

Cuando un arnés crece, aparecen presiones para saltarse sus reglas: «agreguemos al prompt que no borre nada», «que el modelo decida si hace falta aprobación, total razona bien». Para resistirlas conviene escribir, antes de programar, un puñado de principios que funcionan como una **constitución** (*constitution*): toda pieza nueva se revisa contra ella, y un cambio que la rompe necesita una decisión explícita y escrita, por ejemplo en un **ADR** (*Architecture Decision Record*, registro de decisión de arquitectura).

> **Imagínalo así.** Un banco tiene cajeros muy capaces, pero ninguno decide su propio límite de retiro ni abre la bóveda porque un cliente lo convenció con un buen argumento. Esas reglas están en el sistema y en la puerta de la bóveda, no en la buena voluntad del cajero. Los principios del arnés son la puerta de la bóveda.

Estos son los que este curso no negocia. Están escritos de nuevo para el curso, a partir de las arquitecturas de referencia que se estudian:

- **El modelo propone; el arnés decide las consecuencias.** Toda acción que cambia algo afuera pasa por una capa determinista de validación, autorización y políticas.
- **La autorización nunca la da el modelo.** Quién es el usuario y qué puede hacer sale de la identidad verificada, no de lo que diga un texto.
- **Los controles no viven en el prompt.** Una instrucción del tipo «no borres nada» es una sugerencia; la regla que impide borrar está en el código.
- **Toda llamada a herramienta se valida antes de ejecutarse**, y su resultado vuelve al modelo como observación, también cuando es un error.
- **Toda ejecución tiene límites explícitos** (turnos, llamadas, tokens, dinero, tiempo) **y se puede cancelar.** El modelo no es la única autoridad para decidir cuándo parar.
- **El modelo es reemplazable.** El arnés habla con los proveedores a través de contratos propios y adaptadores.
- **Todo lo importante produce un evento**, y toda decisión crítica se puede rastrear hasta quién la pidió, con qué contexto y bajo qué regla.
- **Los secretos no entran al contexto.** El agente pide usar una clave; el arnés la usa por él.
- **Un buen agente simple va antes que muchos agentes.** Dividir en varios agentes no arregla un contexto mal armado ni unas herramientas sin contrato.

Cada principio tiene su contraparte técnica. Por ejemplo, «toda llamada se valida» se vuelve un camino fijo por el que pasa cada acción, sin atajos.

*Diagrama: **El camino controlado de una acción.** Lee de izquierda a derecha en la fila de arriba y de derecha a izquierda en la de abajo. La intención del modelo (violeta) atraviesa los controles deterministas del arnés (rojo ladrillo) antes de ejecutarse (verde). Las salidas laterales muestran qué pasa si un control dice que no: el error no detiene al agente, vuelve al modelo como un resultado más.* ([ver el diagrama](https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-diagrama-4))

Ahora prueba tu criterio. Para cada decisión, di si le toca al modelo o al arnés. Al responder, la decisión cae en su lado de la frontera y se arma el mapa completo.

> **Laboratorio interactivo: ¿Quién decide? El modelo o el arnés**
>
> Para cada decisión, toca «Modelo» o «Arnés». La explicación dice por qué y la decisión se acomoda en su lado de la frontera. Si fallas, vuelve a elegir.
>
> Se usa en la página: https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-lab-3

## Arneses del mercado como ejemplos: agentes de código, SDK de agentes y plataformas

No hace falta construir un arnés desde cero para entender uno: hay muchos publicados, y varios con el código abierto. Se agrupan en tres familias. Los nombres que siguen son **ejemplos del mercado** para estudiar y comparar, no recomendaciones.

- **Agentes de código en la terminal.** Un arnés completo, listo para usar, especializado en programar: lee el repositorio, corre comandos y edita archivos, pidiendo permiso según reglas. Ejemplos: [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), [Codex CLI](https://github.com/openai/codex), [opencode](https://github.com/sst/opencode), [Aider](https://aider.chat) y [OpenHands](https://github.com/All-Hands-AI/OpenHands).
- **SDK de agentes** (*software development kit*, kit de desarrollo). Una biblioteca con el bucle, las herramientas y algunos controles ya hechos, para que construyas tu propio agente dentro de tu programa. Ejemplos: el [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), el [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview) y [LangGraph](https://langchain-ai.github.io/langgraph/).
- **Plataformas de agentes.** Un servicio en la nube que pone el arnés por ti: identidad, ejecución aislada, memoria, observabilidad. Ejemplo: [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/), junto a ofertas parecidas de otros proveedores de nube.

Las tres familias comparten el esqueleto de seis piezas y se diferencian en dónde ponen el esfuerzo. Un agente de código cuida mucho los permisos y la interfaz, porque corre en tu computadora y tú lo miras trabajar. Un SDK te da piezas y deja en tus manos las reglas de tu dominio. Una plataforma resuelve la identidad, el aislamiento y la operación, a cambio de atarte a su nube.

Muchos de estos arneses conectan herramientas externas con **MCP** (*Model Context Protocol*, protocolo de contexto de modelos), un estándar abierto para publicar herramientas y datos que cualquier agente puede usar. MCP a fondo, y cómo elegir modelos para un producto, están en el curso [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html). Usar y configurar estos agentes como usuario, sin construirlos, está en [Agentes personales](https://aaramirez.github.io/agentes-personales/temario.html).

> **En la práctica.** Cuando un agente de código en la terminal te pregunta «¿permito que ejecute `rm -rf build/`?», estás viendo tres piezas a la vez: el modelo propuso un comando, una política del arnés lo clasificó como riesgoso y el servicio de interacción humana te lo presenta. Si lo configuras para no preguntar nunca, no le quitaste una molestia: le quitaste una pieza al arnés. Algunos agentes además corren los comandos dentro de un **entorno aislado** (*sandbox*), con mecanismos del sistema operativo como seatbelt en macOS o Landlock en Linux, para que un error no salga de la carpeta del proyecto.

## Cómo estudiar un arnés: un criterio de 16 dimensiones

Para comparar arneses tan distintos sin mezclar peras con manzanas hace falta un criterio fijo: las mismas preguntas, en el mismo orden, para cada uno. Este curso usa 16 dimensiones agrupadas en cinco bloques. Para cada dimensión se responde qué hace el arnés, cómo lo hace y con qué evidencia (un archivo, una página de la documentación), y se resume con una marca: **✔** presente y bien resuelto, **◐** presente pero parcial, **✖** ausente y **n/a** cuando no aplica a esa familia.

*Diagrama: **Las 16 dimensiones para estudiar un arnés, en cinco bloques.** De izquierda a derecha: identidad (qué es y cómo está organizado), arquitectura (sus capas y el camino de un pedido), núcleo (bucle, contexto, modelos y herramientas), gobierno (permisos, compactación y subagentes) y extensibilidad con la síntesis final. Abajo, la escala de marcas. Es una evaluación descriptiva, no un ranking.* ([ver el diagrama](https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-diagrama-5))

Dos advertencias. La primera: las marcas no se suman para elegir al «mejor». Un SDK no trae interfaz y no tiene por qué traerla; marcarle ✖ ahí describe, no castiga. La segunda: un ✔ sin evidencia no vale. Si no puedes señalar el archivo o la página donde está la pieza, la marca es ◐ como mucho.

> **Laboratorio interactivo: Compara tres arneses del mercado en la matriz de dimensiones**
>
> Cada columna es el perfil típico de una familia de arneses, con ejemplos. Toca una celda para cambiar su marca (✔, ◐, ✖, n/a) si tu lectura de la documentación es otra. Cambia el lente para ver qué familia conviene según lo que te importa, y abre la ficha de cada una.
>
> Código: agente de código en la terminal (Claude Code, Codex CLI, opencode, Aider). SDK: kit para construir tu agente (OpenAI Agents SDK, Claude Agent SDK, LangGraph). Plataforma: servicio gestionado en la nube (Amazon Bedrock AgentCore y similares). Las marcas son el perfil típico de cada familia, no la evaluación de un producto.
>
> Se usa en la página: https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-lab-4

### Práctica (en el navegador): Califica un arnés con cuatro dimensiones

Vas a evaluar un agente de código con su documentación pública. Abre la [página de permisos de Claude Code](https://docs.claude.com/en/docs/claude-code/iam) y la de [ganchos](https://docs.claude.com/en/docs/claude-code/hooks); si prefieres otro arnés, usa la [documentación de Codex CLI](https://github.com/openai/codex).

1. Dimensión 10, permisos y seguridad: ¿quién autoriza cada acción? ¿Hay reglas para permitir, preguntar y denegar? Anota la sección que lo dice.
2. Dimensión 14, configuración y extensibilidad: ¿en qué archivo se escriben las reglas? ¿Se pueden agregar ganchos?
3. Dimensión 6, el bucle: ¿se puede limitar el número de turnos o el gasto de una ejecución?
4. Dimensión 11, compactación: ¿qué hace el arnés cuando la conversación ya no cabe en la ventana de contexto?
5. Pon una marca a cada dimensión y llévala al laboratorio anterior, en la columna de agentes de código.

**Qué observar:** si puedes señalar, para cada marca, la frase de la documentación que la respalda. Las páginas cambian con cada versión, así que es posible que encuentres más (o menos) de lo que dice el perfil típico del laboratorio: tu evidencia manda.

## El arnés que se construye en el curso

Este curso no se queda en mirar arneses ajenos: construye uno. Empieza como un bucle de pocas líneas y cada capítulo le agrega una pieza con su contrato, es decir, la interfaz que la define y las reglas que debe cumplir. Al final tiene políticas, validadores, aprobación humana, credenciales seguras, auditoría inalterable, subagentes y un banco de evaluación.

*Diagrama: **El arnés que crece capítulo a capítulo.** Se lee de abajo hacia arriba, como un edificio: la parte 1 pone los cimientos (modelo, arnés y bucle), la 2 el núcleo que hace trabajar al agente, la 3 todo lo que lo gobierna, la 4 los patrones para tareas grandes y la 5 la medición y la integración. Cada recuadro es un capítulo con la pieza que agrega.* ([ver el diagrama](https://aaramirez.github.io/arneses/01-modelo-y-arnes.html#01-diagrama-6))

Los ejemplos de código del curso están en **TypeScript** y se traducen sin esfuerzo a Python. No dependen de ningún proveedor: el arnés define sus propios tipos y el proveedor se conecta con un adaptador. Este es el primer contrato, el vocabulario mínimo que comparten todas las piezas; el bucle que lo usa llega en el capítulo 2.

```
// Lo que circula por el arnés: mensajes propios, no los de un proveedor
type Bloque =
  | { tipo: "texto"; texto: string }
  | { tipo: "llamada"; id: string; herramienta: string; argumentos: unknown }
  | { tipo: "resultado"; id: string; contenido: string; esError: boolean };

interface Mensaje { rol: "usuario" | "asistente"; bloques: Bloque[] }

// Lo que el arnés decide sobre cada acción propuesta
type Decision = "permitir" | "pedir_aprobacion" | "denegar";

// Los límites de una ejecución: los pone el arnés, no el modelo
interface Presupuesto {
  maxTurnos: number;
  maxLlamadas: number;
  maxCostoUSD: number;
  maxSegundos: number;
}
```

Fíjate en tres detalles. El resultado de una herramienta lleva `esError`: los errores son datos que vuelven al modelo, no excepciones que tumban al agente. `Decision` tiene tres valores, no dos: entre permitir y denegar está pedir aprobación. Y el `Presupuesto` existe desde el primer día, porque toda ejecución tiene límites.

> **En la práctica.** Un equipo que publica su primer agente interno suele empezar con un prompt largo y una función que llama al modelo. Funciona en la demostración. El primer incidente real, un correo enviado a quien no era o un archivo borrado, lleva a agregar reglas, aprobaciones y registros a toda prisa. Diseñar las seis piezas desde el principio cuesta poco más y evita reconstruir el agente después: es el orden que sigue este curso.

La idea que se lleva este capítulo cabe en una línea, y todo lo que sigue la desarrolla.

**El modelo propone, el arnés dispone.**

### Pruébate

- **¿Qué hace realmente un modelo de lenguaje cuando «usa una herramienta»?**
  Respuesta: Escribe una propuesta con forma fija, el nombre de la herramienta y sus argumentos. No ejecuta nada: el arnés lee la propuesta, decide si se permite, la ejecuta y le devuelve el resultado.
- **¿Por qué no basta con escribir en las instrucciones «nunca envíes datos de clientes fuera de la empresa»?**
  Respuesta: Porque el modelo es probabilístico y un texto bien armado, por ejemplo una inyección de prompts en un correo, puede convencerlo de lo contrario. La regla tiene que estar en una política determinista del arnés, que no se negocia con palabras.
- **Si quitas las políticas de un arnés, ¿el agente deja de funcionar?**
  Respuesta: No, y ese es el peligro: los pedidos se siguen cumpliendo, pero nada impide una acción dañina. Sin bucle o sin herramientas, en cambio, el pedido directamente no se cumple.
- **¿Cuáles son las tres decisiones posibles de una política ante una acción propuesta?**
  Respuesta: Permitir, denegar o pedir aprobación a una persona.
- **¿Qué tres familias de arneses hay en el mercado y en qué se diferencian?**
  Respuesta: Agentes de código en la terminal (arnés completo y listo, fuerte en permisos e interfaz), SDK de agentes (piezas para construir el tuyo, las reglas del dominio las pones tú) y plataformas de agentes (la nube resuelve identidad, aislamiento y operación).
- **¿Qué significa una marca ✔ en la matriz de 16 dimensiones y qué hace falta para ponerla?**
  Respuesta: Que la dimensión está presente y bien resuelta. Hace falta evidencia: el archivo o la página de la documentación donde se ve.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la temperatura de muestreo de un modelo y qué tiene que ver con que la misma pregunta dé respuestas distintas?
   Pista: busca «temperature sampling LLM».
2. ¿Qué tipos de restricciones permite expresar JSON Schema sobre los argumentos de una herramienta?
   Pista: mira json-schema.org, la sección de validación.
3. ¿De dónde viene la palabra «arnés» (*harness*) en el software, por ejemplo en la expresión *test harness*?
4. ¿Qué campos suele tener un ADR y quién propuso ese formato?
   Pista: busca «Architecture Decision Records Michael Nygard».
5. ¿Cómo funcionan seatbelt en macOS y Landlock en Linux para limitar lo que puede hacer un proceso?
6. ¿Qué es OpenTelemetry y cómo se usa para seguir la ejecución de un agente paso a paso?
   Pista: busca «OpenTelemetry semantic conventions generative AI».

### Para saber más

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · lectura, en inglés
- [OpenAI Agents SDK: documentación](https://openai.github.io/openai-agents-python/) · documentación, en inglés
- [Model Context Protocol](https://modelcontextprotocol.io) · sitio oficial, en inglés
