---
titulo: "La puerta a los modelos (*model gateway*)"
curso: "Cómo construir un arnés"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La puerta a los modelos (*model gateway*)

*El arnés no debería saber con qué proveedor habla. Toda llamada a un modelo pasa por una sola puerta que traduce formatos, cuenta tokens y dinero, aprovecha la caché, reintenta cuando el proveedor falla y pasa a un respaldo cuando no vuelve.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html.

## La interfaz de proveedor: aislar el arnés del modelo

En el bucle del capítulo 2, el modelo llegaba como un parámetro con un solo método, `completar`. Esa línea esconde una decisión de arquitectura: **el arnés no llama a ningún proveedor directamente**. Llama a una interfaz propia, y detrás de ella hay una pieza que se encarga de todo lo que tiene que ver con modelos. Esa pieza es la **puerta a los modelos** (*model gateway*).

> **Imagínalo así.** Cuando viajas con tus aparatos, no cambias el cable de cada uno en cada país: llevas un adaptador de enchufe. Tus aparatos tienen una sola forma de conectarse y el adaptador se ocupa de la forma de cada pared. Si además el adaptador te dice cuánta energía gastaste y corta la corriente cuando hay un pico, ya no es solo un adaptador: es un tablero eléctrico. La puerta a los modelos es las dos cosas.

¿Por qué no llamar al SDK del proveedor desde el bucle? Porque cada línea que lo usa ata al arnés a ese proveedor. Los nombres de los campos, la forma de los bloques, los motivos de parada y los errores cambian de uno a otro, como viste en el capítulo 2. Un arnés atado a un proveedor no puede cambiar de modelo sin reescribirse, no puede usar un respaldo cuando el proveedor se cae y no puede medir el costo de forma pareja. El principio del capítulo 1, «el modelo es reemplazable», se cumple aquí o no se cumple.

La puerta tiene una interfaz pequeña, con los tipos del arnés y no los del proveedor:

```
interface Solicitud {
  agente: string;                      // quién llama: decide modelo y presupuesto
  sistema: string;
  mensajes: Mensaje[];
  herramientas: Definicion[];
  maxTokensSalida: number;
}

interface Uso {
  entrada: number; cacheLeida: number; cacheEscrita: number; salida: number;
  costoUSD: number;
}

interface Respuesta {
  bloques: Bloque[];
  parada: Parada;                       // ya traducida: fin_de_turno, uso_de_herramienta…
  uso: Uso;
  modelo: string;                       // quién respondió de verdad (puede ser el respaldo)
  intentos: number;
}

interface PuertaModelos {
  completar(s: Solicitud, senal: AbortSignal): Promise<Respuesta>;
  transmitir(s: Solicitud, senal: AbortSignal): AsyncIterable<EventoModelo>;
}
```

Fíjate en lo que **no** está: no hay nombre de proveedor ni de modelo. El bucle dice qué agente llama, y la puerta decide con qué modelo, según su configuración. Y la respuesta dice quién respondió de verdad, porque con un respaldo puede no ser el modelo de siempre.

*Diagrama: **La puerta a los modelos, entre el arnés y los proveedores.** Arriba, en la franja del arnés, el bucle y el motor de contexto, que solo conocen la interfaz de la puerta. En el centro, la puerta y sus etapas, en el orden en que pasa cada llamada: elegir el modelo en el catálogo, ordenar el prompt para la caché, respetar los límites de tasa, reintentar o pasar al respaldo, y contar tokens y costo. Abajo, un adaptador por proveedor traduce al formato de cada uno, y al pie están los proveedores: dos en la nube y un modelo propio. La línea punteada sube al registro de uso: cada llamada deja sus tokens, su costo y su latencia.* ([ver el diagrama](https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html#04-diagrama-1))

## Adaptadores para varios proveedores

Cada proveedor se conecta con un **adaptador** (*adapter*): un módulo que traduce la solicitud del arnés al formato del proveedor y la respuesta del proveedor al formato del arnés. El resto de la puerta no sabe que existen formatos distintos.

Lo que traduce un adaptador es concreto. Algunos ejemplos entre dos de las APIs más usadas:

| Qué | Arnés | Anthropic (Messages) | OpenAI (Chat Completions) |
|---|---|---|---|
| Instrucciones | `sistema` | campo `system` aparte | un mensaje con rol `system` |
| Llamada | bloque `llamada` | bloque `tool_use`, argumentos como objeto | `tool_calls`, argumentos como texto JSON |
| Resultado | bloque `resultado` | bloque `tool_result` en un mensaje `user` | mensaje con rol `tool` |
| Error de herramienta | `esError` | `is_error` | no hay campo: va en el texto |
| Motivo de parada | `uso_de_herramienta` | `tool_use` | `tool_calls` |
| Uso | `Uso` | `usage` con tokens de caché aparte | `usage` con tokens en caché como detalle |

Hay diferencias más finas: un proveedor exige que los mensajes alternen de rol, otro acepta varios seguidos; uno devuelve los argumentos ya como objeto y otro como texto que hay que analizar (y que puede venir mal formado). El adaptador absorbe todo eso. Si un proveedor no soporta algo que el arnés pide, el adaptador lo dice con un error claro en vez de ignorarlo en silencio.

Para que dos adaptadores se comporten igual, se prueban con **las mismas pruebas de contrato** (*contract tests*): una conversación con una llamada, una con dos llamadas en paralelo, un resultado con error, una respuesta cortada. Cada adaptador debe producir exactamente los mismos bloques y el mismo motivo de parada. Esas pruebas corren contra respuestas grabadas, sin gastar en llamadas reales.

> **En la práctica.** No hace falta escribir todos los adaptadores desde cero. Hay bibliotecas y servicios que los traen hechos, y sirven como ejemplos del mercado: [LiteLLM](https://docs.litellm.ai/docs/proxy/reliability), una biblioteca y un proxy de código abierto que habla con más de cien proveedores con una sola interfaz; [OpenRouter](https://openrouter.ai/docs/features/model-routing), un servicio que enruta a muchos modelos con una sola clave; el AI SDK de Vercel o Pydantic AI, como bibliotecas dentro del programa. Aun usando uno, el arnés conserva sus propios tipos: la biblioteca es el adaptador, no el contrato.

## Contar tokens y costo en cada llamada

Los proveedores cobran por **tokens**, y con precios distintos para lo que entra y lo que sale. Lo que sale suele costar varias veces más que lo que entra. Si hay caché, se suman dos precios más: leer de la caché, mucho más barato, y escribir en ella, a veces algo más caro que la entrada normal. El costo de una llamada es la suma de cuatro productos:

**costo = entrada × precio de entrada + caché leída × precio de lectura + caché escrita × precio de escritura + salida × precio de salida**

Los números de tokens **no se estiman**: se leen del campo de uso (*usage*) que trae cada respuesta. Cada modelo parte el texto en tokens a su manera, así que el mismo texto da cuentas distintas en dos modelos. El arnés puede estimar antes de llamar, para saber si la solicitud cabe en el presupuesto, pero la cuenta que se registra es la del proveedor.

Cada llamada deja un **registro de uso** (*usage record*): agente, ejecución, persona que lo pidió, modelo, proveedor, los cuatro conteos, el costo, la latencia y los intentos. Con eso se responden las preguntas que siempre llegan: cuánto gastó este agente este mes, cuánto cuesta resolver un caso, qué persona o qué equipo consume más. Y con eso funciona el presupuesto en dinero del capítulo 2: el bucle suma el `costoUSD` que le devuelve la puerta.

> **Un caso real.** Un caso frecuente cuando un agente pasa de la prueba a producción: nadie miraba el costo por ejecución, porque en las pruebas eran centavos. En producción, un pequeño porcentaje de ejecuciones entra en bucles largos con mucha historia y concentra buena parte del gasto. Sin registro de uso por ejecución, eso se descubre en la factura del mes. Con registro, aparece en un tablero el primer día, y la solución es la del capítulo 2: un presupuesto por ejecución.

## Caché de prompts

Recuerda lo que viste en el capítulo 2: el bucle reenvía toda la historia en cada turno. Las instrucciones, las definiciones de herramientas y los primeros mensajes viajan una y otra vez, idénticos. La **caché de prompts** (*prompt caching*) es la forma en que los proveedores evitan reprocesarlos: guardan el estado del modelo para el **principio** de un prompt, y si la siguiente solicitud empieza exactamente igual, lo reutilizan y lo cobran mucho más barato.

> **Imagínalo así.** Piensa en una fotocopiadora que recuerda las últimas páginas que copió. Si traes el mismo expediente con dos hojas nuevas al final, solo copia las dos nuevas y te cobra una tarifa mínima por las demás. Pero si le cambias una coma a la primera página, todo el expediente cuenta como nuevo: la fotocopiadora compara desde el principio y se detiene en la primera diferencia.

De esa comparación desde el principio salen las reglas para aprovecharla:

- **Lo estable va primero.** El orden es: definiciones de herramientas, instrucciones de sistema, documentos fijos y, al final, la historia y el mensaje nuevo. Lo que cambia en cada turno, al final.
- **Nada variable al principio.** Poner la fecha y la hora en la primera línea de las instrucciones, o reordenar las herramientas en cada llamada, invalida la caché en todos los turnos.
- **La caché vence.** Dura unos minutos desde el último uso; algunos proveedores ofrecen una duración más larga, por ejemplo una hora, a un precio de escritura mayor. Un agente que espera a una persona durante diez minutos puede volver con la caché vencida.
- **Hay un mínimo.** Los prompts muy cortos no se guardan en caché; el mínimo depende del proveedor y del modelo, y suele rondar el millar de tokens.

Los proveedores lo implementan distinto. En algunos la caché es automática; en otros, el que llama marca hasta dónde guardar con un **punto de corte** (*cache breakpoint*). En un proveedor, por ejemplo, leer de la caché cuesta una décima parte del precio normal de entrada y escribir en ella cuesta un 25 % más. Esos detalles los resuelve el adaptador; la regla de «lo estable primero» la cumple el motor de contexto, y la puerta mide cuánto se aprovechó en cada llamada.

*Diagrama: **Cómo se arma un prompt para que la caché funcione.** Arriba, la solicitud del turno 5 de izquierda a derecha: primero lo estable (herramientas, instrucciones, documentos fijos), después la historia que crece y al final el mensaje nuevo. La línea vertical gruesa marca hasta dónde coincide con la solicitud del turno anterior: todo lo verde se lee de la caché y solo lo naranja se escribe. Abajo, el mismo turno con la fecha y la hora al principio: la primera diferencia está en la primera línea y todo se procesa, y se cobra, de nuevo. Al pie, el precio relativo de cada parte en un proveedor de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html#04-diagrama-2))

Mira cuánto cambia el costo de una ejecución larga con y sin caché, y qué la rompe.

> **Laboratorio interactivo: El medidor de costo con y sin caché de prompts**
>
> Mueve el tamaño de lo estable, lo que crece por turno y el número de turnos, y compara las dos curvas de costo. Después alarga los minutos entre turnos más allá de la duración de la caché, y por último pon la fecha al principio de las instrucciones. Mira cuándo la caché sale más cara que no usarla.
>
> Se usa en la página: https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html#04-lab-1

## Reintentos, límites de tasa y respaldo a otro modelo

Los proveedores fallan, y no de una sola forma. La puerta tiene que distinguir qué errores vale la pena reintentar y cuáles no, porque reintentar un error que no se va a arreglar solo es gastar tiempo.

| Error | Ejemplo | ¿Reintentar? |
|---|---|---|
| Límite de tasa (*rate limit*) | HTTP 429: pasaste las solicitudes o los tokens por minuto permitidos | Sí, después de esperar lo que diga el encabezado `Retry-After` |
| Proveedor sobrecargado o caído | HTTP 500, 503, o 529 en algunos proveedores | Sí, con espera creciente; si persiste, respaldo |
| Tiempo agotado o conexión cortada | La respuesta no llegó a tiempo | Sí, con cuidado si ya llegaba por transmisión |
| Solicitud inválida | HTTP 400: un campo mal formado, el prompt no cabe en la ventana | No: hay que corregir la solicitud |
| Autenticación o permiso | HTTP 401 o 403: la clave es inválida o no tiene acceso | No: hay que avisar a operación |

Los **límites de tasa** (*rate limits*) los pone cada proveedor por cuenta y por modelo: cuántas solicitudes por minuto y cuántos tokens por minuto. La puerta puede adelantarse llevando su propia cuenta, y repartir el cupo entre agentes para que uno no deje sin servicio a los demás.

Para reintentar se usa una **espera exponencial** (*exponential backoff*): esperar 1 segundo, después 2, después 4, hasta un máximo de intentos. Y se le agrega **variación aleatoria** (*jitter*): en vez de esperar exactamente 4 segundos, esperar un tiempo al azar entre 0 y 4.

> **Imagínalo así.** Si llamas a una línea ocupada, no marcas cada segundo: esperas cada vez un poco más. Pero si toda la oficina recibió el tono de ocupado a la misma hora y todos esperan exactamente un minuto, a la misma hora vuelven a chocar. Que cada uno espere un tiempo distinto es lo que deshace el atasco.

> **Laboratorio interactivo: Treinta clientes reintentan a la vez: con y sin variación aleatoria**
>
> Treinta agentes reciben un 429 al mismo tiempo. Elige cómo reintentan y mira las barras: cuántas solicitudes llegan en cada momento frente a la capacidad del proveedor. Compara cuánto tardan todos en ser atendidos y cuántos intentos se gastaron.
>
> Se usa en la página: https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html#04-lab-2

Cuando los reintentos se agotan, la puerta puede pasar al **respaldo** (*fallback*): otro modelo, del mismo proveedor o de otro, que está en la configuración como alternativa. Para no insistir con un proveedor caído en cada llamada, la puerta usa un **cortacircuitos** (*circuit breaker*): después de varias fallas seguidas, deja de intentar con ese proveedor durante un rato y va directo al respaldo; pasado ese rato, prueba de nuevo con una sola llamada.

El respaldo no es gratis, y el arnés tiene que saberlo:

- **Otro modelo se comporta distinto.** Puede usar las herramientas de otra manera o seguir peor las instrucciones. El respaldo tiene que estar evaluado con las mismas tareas, no solo configurado (el capítulo 15 trata la evaluación).
- **La caché se pierde.** La caché es de cada proveedor: la primera llamada al respaldo paga todo el prompt.
- **Puede costar más** o tener otra ventana de contexto. Si la conversación no cabe en el respaldo, el respaldo no sirve.
- **Los datos pueden no poder ir ahí.** Si una regla dice que ciertos datos no salen de una región o de un proveedor aprobado, el respaldo tiene que cumplirla también.

Y una advertencia que conecta con las herramientas: reintentar una llamada **al modelo** es seguro, porque no tiene efectos en el mundo. Reintentar una **herramienta** que escribe no lo es. Eso lo resuelve la guardia de idempotencia del capítulo 10.

*Diagrama: **Una llamada que reintenta y pasa al respaldo.** Cuatro participantes arriba y el tiempo hacia abajo. La puerta traduce la solicitud y llama al proveedor A, que responde 429; espera lo que pide y reintenta; recibe un 529 y espera más; al tercer error abre el cortacircuitos y pasa al proveedor B, con su propio adaptador. La respuesta vuelve al bucle traducida, con el uso, el costo y la marca de que la sirvió el respaldo. A la derecha, el tiempo que se fue en cada fase.* ([ver el diagrama](https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html#04-diagrama-3))

> **Laboratorio interactivo: Apaga un proveedor en plena tarea y mira cómo la puerta pasa al respaldo**
>
> Pulsa «Reproducir» y, mientras corre la tarea de 12 llamadas, cambia el estado del proveedor principal: lento, con límite de tasa o caído. Mira los intentos de cada llamada, cuándo se abre el cortacircuitos y qué llamadas sirve el respaldo. Prueba sin respaldo y con cero reintentos.
>
> Se usa en la página: https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html#04-lab-3

### Práctica (en el navegador): Encuentra las señales de los límites de tasa en una API real

Vas a leer documentación pública, sin crear cuentas. Abre la [página de límites de tasa de Anthropic](https://docs.claude.com/en/api/rate-limits) y la de [errores](https://docs.claude.com/en/api/errors).

1. En la de límites, anota qué se limita: ¿solicitudes, tokens de entrada, tokens de salida? ¿Por minuto?
2. Busca los encabezados de respuesta que informan cuánto cupo queda y cuándo se renueva. ¿Cuál dice cuántos segundos esperar?
3. En la de errores, busca qué código se usa cuando el servicio está sobrecargado y cuál para el límite de tasa.
4. Con eso, completa la tabla de esta sección: ¿qué errores reintentarías y cuáles no?

**Qué observar:** el proveedor le dice al cliente cuánto esperar. Una puerta bien hecha usa ese dato en vez de su propio reloj, y lleva la cuenta del cupo para no chocar con el límite. Los nombres de los encabezados y los códigos son de este proveedor; otros usan nombres distintos para la misma idea.

## El modelo como dato de configuración y no como código

Si el nombre de un modelo aparece escrito en el código del bucle, cambiar de modelo es un cambio de código: hay que programar, revisar y desplegar. Los modelos cambian seguido: salen versiones nuevas, bajan los precios y los viejos se retiran con fecha. Por eso el arnés trata al modelo como **un dato de configuración**: un **catálogo de modelos** (*model catalog*) describe cada uno, y cada agente apunta a un nombre lógico.

```
modelos:
  rapido:
    proveedor: proveedor-a
    id: modelo-a-chico-2026-05
    ventana: 200000
    salida_max: 16000
    usd_por_millon: { entrada: 0.80, cache_lectura: 0.08, cache_escritura: 1.00, salida: 4.00 }
    capacidades: [herramientas, cache, transmision]
    retiro: 2027-03-31
    respaldo: [rapido-b]
  razonador:
    proveedor: proveedor-b
    id: modelo-b-grande-2026-09
    # …
agentes:
  atencion: { modelo: rapido, max_usd_por_ejecucion: 0.20 }
  finanzas: { modelo: razonador, max_usd_por_ejecucion: 1.50 }
```

Con el catálogo, la puerta sabe todo lo que necesita sin tocar código: a qué proveedor llamar, cuánto cuesta cada token para calcular el `costoUSD`, si el modelo soporta herramientas, cuánto cabe en su ventana y cuál es su respaldo. Cambiar el modelo de un agente es cambiar una línea de configuración, revisada y con historia, que además se puede probar antes en el banco de evaluación del capítulo 15. Y la fecha de retiro permite que el arnés avise antes de que un modelo deje de existir.

### Práctica (en la terminal): Mira un catálogo de modelos real como dato

Vas a descargar el catálogo público de precios y capacidades que mantiene el proyecto de código abierto LiteLLM: un archivo JSON de unos 5 MB con miles de modelos. Solo se lee; al final puedes borrarlo.

```
# Windows (PowerShell)
curl.exe -s -o precios.json https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json
Select-String -Path precios.json -Pattern '"gpt-4o-mini": \{' -Context 0,14
(Select-String -Path precios.json -Pattern '"cache_read_input_token_cost"').Count
(Select-String -Path precios.json -Pattern '"supports_parallel_function_calling": true').Count

# macOS y Linux
curl -s -o precios.json https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json
grep -A 14 '"gpt-4o-mini": {' precios.json
grep -c '"cache_read_input_token_cost"' precios.json
grep -c '"supports_parallel_function_calling": true' precios.json
```

1. En la entrada del modelo, ubica `input_cost_per_token`, `output_cost_per_token` y `cache_read_input_token_cost`. Están en dólares por token: multiplícalos por un millón para compararlos con los precios por millón de las páginas de los proveedores.
2. Calcula cuántas veces más barata es la lectura de caché que la entrada normal.
3. Busca `max_input_tokens` y `deprecation_date`: la ventana y la fecha de retiro, como en el catálogo del curso.
4. Mira los dos conteos: cuántos modelos tienen precio de lectura de caché y cuántos declaran llamadas a herramientas en paralelo.
5. Si quieres, busca otro modelo cambiando el nombre entre comillas.

**Qué observar:** un catálogo de modelos es un archivo de datos, no código, y una puerta lo usa para calcular costos y decidir qué puede pedirle a cada modelo. Los nombres y los precios cambian seguido, y el modelo del ejemplo puede tener ya una fecha de retiro: si no aparece, prueba con otro nombre del archivo.

## Elegir y enrutar modelos es una decisión de producto

La puerta sabe **cómo** llamar a cualquier modelo del catálogo. **Cuál** conviene para cada tarea (uno grande para razonar, uno chico y barato para clasificar, uno local para datos que no pueden salir) es una decisión de producto, con su propia evaluación de calidad, costo y latencia. Se trata en el curso Aplicaciones con IA: https://aaramirez.github.io/aplicaciones-con-ia/temario.html. Lo que le toca al arnés es que esa decisión se tome en la configuración y que la puerta la cumpla.

Con la puerta, el arnés ya habla con cualquier modelo sin saber cuál es, sabe cuánto gasta en cada llamada y sigue trabajando cuando un proveedor falla.

**Un solo punto de entrada a los modelos.**

### Pruébate

- **¿Por qué el bucle no debería llamar al SDK de un proveedor directamente?**
  Respuesta: Porque quedaría atado a sus formatos, sus motivos de parada y sus errores: no podría cambiar de modelo, usar un respaldo ni medir el costo de forma pareja. Con la puerta, el modelo es reemplazable.
- **¿Qué hace un adaptador?**
  Respuesta: Traduce la solicitud del arnés al formato de un proveedor y la respuesta del proveedor al formato del arnés: roles, bloques, argumentos, motivos de parada y uso.
- **¿De dónde salen los tokens con que se calcula el costo de una llamada?**
  Respuesta: Del campo de uso de la respuesta del proveedor. El arnés puede estimar antes de llamar, pero registra la cuenta del proveedor, porque cada modelo cuenta los tokens a su manera.
- **¿Por qué poner la fecha y la hora al principio de las instrucciones arruina la caché de prompts?**
  Respuesta: Porque la caché compara el prompt desde el principio y se detiene en la primera diferencia: si la primera línea cambia en cada turno, nada coincide y todo se cobra de nuevo, a veces con el recargo de escritura.
- **¿Qué errores de un proveedor vale la pena reintentar?**
  Respuesta: Los transitorios: límite de tasa (429), sobrecarga o caída (500, 503, 529) y tiempos agotados. No los de solicitud inválida (400) ni los de autenticación (401, 403).
- **¿Para qué sirve la variación aleatoria (*jitter*) en la espera entre reintentos?**
  Respuesta: Para que muchos clientes que fallaron a la vez no reintenten todos en el mismo instante y vuelvan a chocar con el límite.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un tokenizador por pares de bytes (*BPE*) y por qué el mismo texto da distinta cantidad de tokens en dos modelos?
   Pista: busca «byte pair encoding tokenizer».
2. ¿Qué es el algoritmo del cubo de fichas (*token bucket*) y cómo lo usan los servicios para sus límites de tasa?
3. ¿Cómo funcionan las API por lotes (*batch*) de los proveedores de modelos y por qué cuestan menos que las llamadas normales?
4. ¿Qué es la latencia hasta el primer token (*TTFT*, *time to first token*) y por qué se mide aparte del tiempo total de una respuesta?
5. ¿Qué es la residencia de datos (*data residency*) y qué obligaciones crea para una empresa que usa modelos en la nube?

### Para saber más

- [Prompt caching](https://docs.claude.com/en/docs/build-with-claude/prompt-caching) · documentación, en inglés
- [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · lectura, en inglés
- [LiteLLM: reliability, retries and fallbacks](https://docs.litellm.ai/docs/proxy/reliability) · documentación, en inglés
- [OpenTelemetry: semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) · especificación, en inglés
