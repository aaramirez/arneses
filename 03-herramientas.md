---
titulo: "El runtime de herramientas y el registro de capacidades"
curso: "Cómo construir un arnés"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/arneses/03-herramientas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El runtime de herramientas y el registro de capacidades

*Una herramienta es la única forma que tiene un agente de tocar el mundo. Este capítulo le pone contrato a cada una, valida lo que pide el modelo antes de ejecutarlo, decide qué corre en paralelo y lleva un registro de qué puede usar cada agente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/03-herramientas.html.

## El contrato de una herramienta: nombre, esquema, efectos y riesgo

En el bucle del capítulo 2, las herramientas eran un mapa de nombres a funciones: si el modelo pedía `consultar_ventas`, el arnés buscaba la función y la llamaba. Funciona en una demostración. En producción falta casi todo: no se sabe qué argumentos acepta, qué cambia en el mundo, cuánto puede tardar ni quién puede usarla. Este capítulo convierte esa función suelta en una herramienta con **contrato** (*contract*), y le da al arnés su **runtime de herramientas** (*tool runtime*), la pieza que las ejecuta con reglas.

> **Imagínalo así.** Piensa en el almacén de una empresa. Nadie entra a sacar cosas: se llena un formulario con campos fijos (qué, cuánto, para qué centro de costo) y el almacenero lo revisa antes de entregar. El formulario es lo que ve quien pide; la ficha interna del artículo (si es peligroso, si hay que firmar, cuántos se pueden sacar por día) la ve solo el almacén. Una herramienta tiene las dos partes.

El contrato tiene dos caras. La primera es la que **ve el modelo**, porque la necesita para decidir cuándo usar la herramienta y cómo llenarla:

- **Nombre** (*name*): corto, en minúsculas y sin espacios, como `crear_reembolso`. Es el identificador que el modelo escribe en su llamada.
- **Descripción** (*description*): qué hace, cuándo usarla y cuándo no. Es, en la práctica, un pedazo del prompt: una descripción vaga produce llamadas equivocadas.
- **Esquema de entrada** (*input schema*): la forma exacta de los argumentos, escrita en **JSON Schema**, el estándar para describir y validar datos JSON: qué campos hay, de qué tipo, cuáles son obligatorios y con qué límites.

La segunda cara la **ve solo el arnés**, y el modelo no tiene por qué conocerla:

- **Efectos** (*effects*): si solo lee, si escribe dentro del sistema o si actúa afuera (manda un correo, mueve dinero).
- **Riesgo** (*risk*): bajo, medio o alto. Es lo que usarán las políticas del capítulo 7 para decidir si se permite, si pide aprobación o si se deniega.
- **Idempotencia** (*idempotency*): si repetir la llamada con los mismos argumentos produce el mismo efecto una sola vez. Importa para los reintentos.
- **Límites**: tiempo máximo de ejecución y tamaño máximo del resultado.

*Diagrama: **Las dos caras del contrato de una herramienta.** A la izquierda, en violeta, lo que se le manda al modelo en cada turno: nombre, descripción y esquema de entrada, con el ejemplo de `crear_reembolso`. A la derecha, en rojo ladrillo, la ficha que solo lee el arnés: efectos, riesgo, idempotencia, límites y la función que ejecuta. La línea punteada del medio es la frontera: nada de la derecha entra al contexto del modelo.* ([ver el diagrama](https://aaramirez.github.io/arneses/03-herramientas.html#03-diagrama-1))

En el arnés del curso, el contrato es un tipo:

```
interface Herramienta {
  // Lo que ve el modelo
  nombre: string;
  descripcion: string;
  esquema: JSONSchema;                        // forma de los argumentos

  // Lo que ve solo el arnés
  efectos: "lectura" | "escritura" | "externo";
  riesgo: "bajo" | "medio" | "alto";
  idempotente: boolean;
  limiteSegundos: number;
  limiteCaracteres: number;
  ejecutar(args: unknown, senal: AbortSignal): Promise<string>;
}
```

¿Por qué no dejar que el modelo vea el riesgo? Porque no le sirve para nada bueno. El modelo no decide si una acción se permite, y saber que una herramienta es «de riesgo alto» no lo vuelve más prudente: a veces solo lo lleva a evitarla cuando sí hacía falta. El riesgo es un dato para las reglas del arnés, no una sugerencia para el modelo.

## Validar la entrada antes de ejecutar

El modelo escribe los argumentos como texto. Casi siempre los escribe bien, pero «casi siempre» no alcanza cuando la herramienta mueve dinero. Puede inventar un campo, poner un número como texto (`"4512"` en vez de `4512`), olvidar uno obligatorio o pasarse de un límite. Por eso el runtime **valida cada llamada contra su esquema antes de ejecutarla**, sin excepciones.

Este es el esquema de `crear_reembolso` en JSON Schema:

```
{
  "type": "object",
  "properties": {
    "cliente_id": { "type": "integer", "minimum": 1 },
    "monto":      { "type": "number", "exclusiveMinimum": 0, "maximum": 500 },
    "moneda":     { "type": "string", "enum": ["USD", "PEN", "COP"] },
    "motivo":     { "type": "string", "maxLength": 200 }
  },
  "required": ["cliente_id", "monto", "moneda"],
  "additionalProperties": false
}
```

Cada palabra clave es una regla: `type` fija el tipo, `required` los campos obligatorios, `enum` la lista cerrada de valores, `minimum` y `maximum` los rangos, `maxLength` el largo de un texto y `additionalProperties: false` prohíbe campos que no estén en la lista. Hay bibliotecas que validan JSON Schema en casi todos los lenguajes, como Ajv en TypeScript o `jsonschema` en Python, y otras que generan el esquema desde los tipos del programa, como Zod o Pydantic.

Cuando la validación falla, la llamada **no se ejecuta** y el error vuelve al modelo como un resultado con `esError`, igual que en el capítulo 2. El mensaje tiene que decir qué campo falló y qué se esperaba: «`monto` debe ser como máximo 500; llegó 5000». Con eso el modelo corrige o le explica a la persona por qué no puede.

> **En la práctica.** Algunos proveedores ofrecen un **modo estricto** (*strict mode*): el modelo queda obligado a generar argumentos que cumplen el esquema, porque el proveedor restringe lo que puede escribir. Es útil y reduce errores, pero no reemplaza la validación del arnés. El modo estricto suele aceptar solo una parte de JSON Schema, no conoce las reglas del negocio («un cliente bloqueado no recibe reembolsos») y depende de un proveedor que puede cambiar. El arnés valida siempre, aunque el proveedor prometa que no hace falta.

El esquema es una red con agujeros si se escribe flojo. Prueba quitarle reglas y mira qué llamadas defectuosas llegan hasta la herramienta.

> **Laboratorio interactivo: Registra una herramienta con su esquema y mira cómo el arnés rechaza una llamada mal formada**
>
> Activa o desactiva las reglas del esquema de `crear_reembolso` y mira el JSON Schema que resulta. Abajo, ocho llamadas que propuso un modelo: cada una se acepta o se rechaza con el mensaje que volvería al modelo. Busca qué regla deja pasar el reembolso de 5.000 y cuál detiene el campo inventado.
>
> Se usa en la página: https://aaramirez.github.io/arneses/03-herramientas.html#03-lab-1

## Ejecución secuencial y en paralelo

Como viste en el capítulo 2, un modelo puede pedir varias herramientas en una sola respuesta. El runtime tiene que decidir si las ejecuta **en serie** (*sequential*), una detrás de otra, o **en paralelo** (*parallel*), todas a la vez. En paralelo el turno dura lo que tarda la más lenta; en serie, la suma de todas.

> **Imagínalo así.** En una cocina, el arroz, el guiso y la ensalada se pueden preparar a la vez: no dependen uno de otro. Pero no se sirve el plato antes de cocinar el arroz, y dos cocineros no salan la misma olla al mismo tiempo. Paralelo cuando las tareas son independientes; en orden cuando una depende de otra o cuando tocan lo mismo.

La regla del runtime del curso es simple y conservadora:

1. Las llamadas de **solo lectura** se ejecutan en paralelo.
2. Las que **escriben** o actúan afuera se ejecutan de a una, en el orden en que las pidió el modelo, después de las lecturas.
3. Una falla **no cancela a las demás**. Cada llamada produce su propio resultado, correcto o con error. En TypeScript eso es `Promise.allSettled`, no `Promise.all`, que se detiene en el primer rechazo.
4. Los resultados vuelven **todos juntos** en el mensaje siguiente, cada uno con su `id`, sin importar en qué orden terminaron.

¿Y si una llamada depende del resultado de otra? Entonces el modelo no debería pedirlas en la misma respuesta: no puede saber el argumento de la segunda sin ver el resultado de la primera. Si lo hace, está adivinando. Cuando hay dependencia, lo correcto son dos turnos.

*Diagrama: **El camino de cada llamada por el runtime de herramientas.** De izquierda a derecha, los pasos que recorre cada llamada antes de convertirse en resultado: buscarla en el registro del agente, validar el esquema, pasar por las políticas (que llegan en el capítulo 7), ejecutar con tiempo límite y recortar el resultado. Las flechas rojas hacia abajo son las salidas por error: ninguna detiene al agente, todas terminan en un resultado con `esError`. Abajo, dos llamadas de lectura recorren el camino a la vez y una escritura espera su turno.* ([ver el diagrama](https://aaramirez.github.io/arneses/03-herramientas.html#03-diagrama-2))

Compara las dos formas con tres herramientas. Cambia lo que tarda cada una y mira qué pasa cuando una depende de otra o cuando una escribe.

> **Laboratorio interactivo: Tres herramientas en serie y en paralelo: el tiempo total de cada forma**
>
> Mueve lo que tarda cada herramienta y el tiempo límite. Mira las dos líneas de tiempo, en serie y en paralelo, y el total de cada una. Después marca que la búsqueda del cliente escribe un registro y mira cómo el runtime la saca del grupo paralelo.
>
> Se usa en la página: https://aaramirez.github.io/arneses/03-herramientas.html#03-lab-2

### Práctica (en la terminal): Valida argumentos y compara serie y paralelo en Python

Vas a correr un runtime mínimo con tres herramientas simuladas. No usa la red ni claves. Necesitas Python 3.8 o más nuevo. Crea un archivo `herramientas.py` con este contenido:

```
# herramientas.py: validar argumentos y comparar ejecución en serie y en paralelo
import asyncio, time

# Tres herramientas de solo lectura que tardan distinto (simulan una red lenta)
async def consultar_ventas(args):
    await asyncio.sleep(1.2); return {"mes": args["mes"], "total": 48230}
async def consultar_clima(args):
    await asyncio.sleep(0.8); return {"ciudad": args["ciudad"], "grados": 24}
async def buscar_cliente(args):
    await asyncio.sleep(2.0); return {"id": args["id"], "nombre": "Cliente de prueba"}

# El registro: cada herramienta con su función, su esquema mínimo y su tiempo límite
REGISTRO = {
    "consultar_ventas": (consultar_ventas, {"mes": str}, 3.0),
    "consultar_clima":  (consultar_clima,  {"ciudad": str}, 3.0),
    "buscar_cliente":   (buscar_cliente,   {"id": int}, 1.5),
}

def validar(nombre, args):
    if nombre not in REGISTRO:
        return f"no existe la herramienta «{nombre}»"
    esquema = REGISTRO[nombre][1]
    for campo, tipo in esquema.items():
        if campo not in args:
            return f"falta el argumento obligatorio «{campo}»"
        if not isinstance(args[campo], tipo):
            return f"«{campo}» debe ser {tipo.__name__}, llegó {type(args[campo]).__name__}"
    sobran = set(args) - set(esquema)
    return f"argumentos no permitidos: {sorted(sobran)}" if sobran else None

async def ejecutar(id_, nombre, args):
    error = validar(nombre, args)
    if error:
        return id_, {"esError": True, "contenido": "argumentos inválidos: " + error}
    funcion, _, limite = REGISTRO[nombre]
    try:
        return id_, {"esError": False, "contenido": await asyncio.wait_for(funcion(args), limite)}
    except asyncio.TimeoutError:
        return id_, {"esError": True, "contenido": f"tiempo agotado: más de {limite} s"}

LLAMADAS = [
    ("t1", "consultar_ventas", {"mes": "2026-10"}),
    ("t2", "consultar_clima", {"ciudad": "Lima"}),
    ("t3", "buscar_cliente", {"id": "4512"}),
    ("t4", "borrar_todo", {}),
]

async def principal():
    inicio = time.perf_counter()
    for ll in LLAMADAS:
        print("serie   ", *await ejecutar(*ll))
    print(f"en serie: {time.perf_counter() - inicio:.1f} s\n")
    inicio = time.perf_counter()
    for r in await asyncio.gather(*(ejecutar(*ll) for ll in LLAMADAS)):
        print("paralelo", *r)
    print(f"en paralelo: {time.perf_counter() - inicio:.1f} s")

asyncio.run(principal())
```

Córrelo desde la carpeta donde lo guardaste:

```
# Windows
python herramientas.py

# macOS y Linux
python3 herramientas.py
```

1. Mira `t3` y `t4`: se rechazaron antes de ejecutarse. Lee los mensajes de error: ¿le dirían al modelo qué corregir?
2. Anota los dos tiempos totales. Las llamadas rechazadas no cuentan, porque nunca corrieron.
3. Cambia `{"id": "4512"}` por `{"id": 4512}` y vuelve a correrlo. Ahora `t3` pasa la validación, pero tarda 2 segundos y su límite es 1,5: mira qué resultado devuelve y cómo cambian los totales.
4. Agrega a `t1` un argumento que no existe, por ejemplo `"moneda": "USD"`, y mira el error.

**Qué observar:** en paralelo, el total se acerca al tiempo de la herramienta más lenta; en serie, es la suma. Las llamadas que fallan la validación o que se pasan del tiempo no detienen a las demás: cada una devuelve su propio resultado. Los tiempos exactos pueden variar unas centésimas según la computadora.

## El registro de capacidades: qué puede usar cada agente

Un arnés de empresa termina con decenas o cientos de herramientas. No todas son para todos: el agente de atención al cliente no debería ver `ejecutar_sql`, y el asistente de código no tiene por qué ver `crear_reembolso`. El **registro de capacidades** (*capability registry*) es el catálogo central de herramientas, con sus contratos, y la regla de qué subconjunto le toca a cada agente.

Tres ideas lo ordenan:

- **Mínimo privilegio** (*least privilege*): cada agente recibe solo las herramientas que necesita su trabajo. Lo que no está en su lista no existe para él: no aparece en su contexto y, si el modelo la pide igual, el runtime la rechaza con «no existe la herramienta». Esa negativa no depende del texto del prompt; vive en el registro.
- **Una sola fuente de verdad**: el contrato de cada herramienta se define una vez, con un dueño y una versión. Los agentes la referencian por nombre; no copian su definición.
- **Descubrimiento** (*discovery*): cada definición ocupa espacio en el contexto, y en todos los turnos. Con muchas herramientas, el arnés puede darle al modelo una herramienta para **buscar herramientas** y cargar solo las definiciones que necesita, en vez de mandarlas todas cada vez.

> **Imagínalo así.** En un hospital, la farmacia tiene todos los medicamentos, pero cada servicio ve un carro con los suyos. Una enfermera de pediatría no encuentra en su carro las dosis de un adulto, y si las pide, la farmacia no las despacha. El carro es la vista del agente; la farmacia, el registro.

*Diagrama: **El registro de capacidades y sus tres fuentes.** Abajo, de dónde vienen las herramientas: funciones propias del arnés, un servidor MCP local y un servidor MCP remoto. En el medio, el registro, que guarda cada contrato con su riesgo y su dueño. Arriba, tres agentes, cada uno con su vista: solo las herramientas que le asignaron. Las flechas punteadas muestran que un agente nunca llega a una herramienta sin pasar por el registro.* ([ver el diagrama](https://aaramirez.github.io/arneses/03-herramientas.html#03-diagrama-3))

El ahorro de contexto es fácil de subestimar. Una definición con descripción y esquema ocupa, típicamente, desde unas decenas hasta unos pocos cientos de tokens, según lo larga que sea su descripción. Cincuenta herramientas pueden sumar diez mil tokens que se reenvían en cada turno, aunque el agente use dos.

> **Laboratorio interactivo: Elige un agente y mira qué herramientas ve y cuánto contexto ocupan**
>
> Elige un agente y mira su vista del registro: qué herramientas recibe y cuántos tokens suman sus definiciones en cada turno. Activa la búsqueda de herramientas y compara. Después haz que el modelo pida una herramienta que no le toca y mira qué responde el runtime.
>
> Se usa en la página: https://aaramirez.github.io/arneses/03-herramientas.html#03-lab-3

## Herramientas propias y herramientas por MCP

Hay dos maneras de que una herramienta llegue al registro. Las **propias** son funciones del programa del arnés: el runtime las llama directamente, en el mismo proceso. Las **remotas** viven en otro programa, y la forma estándar de conectarlas hoy es **MCP** (*Model Context Protocol*, protocolo de contexto de modelos).

Un **servidor MCP** (*MCP server*) es un programa que publica herramientas, y el arnés actúa como **cliente MCP** (*MCP client*). Se hablan con mensajes **JSON-RPC 2.0** (un formato estándar de llamada a procedimientos remotos sobre JSON), por la entrada y salida estándar si el servidor corre en la misma máquina (*stdio*) o por HTTP si está en otra. Dos mensajes importan aquí: `tools/list`, que devuelve las herramientas con su nombre, su descripción y su esquema de entrada (`inputSchema`), y `tools/call`, que ejecuta una y devuelve el contenido y una marca `isError`. Es el mismo contrato de este capítulo, con otros nombres.

Para el registro, una herramienta MCP es una más, con tres cuidados:

- **Nombres sin choques.** Dos servidores pueden publicar una herramienta `buscar`. El registro les antepone el nombre del servidor, por ejemplo `crm__buscar` y `docs__buscar`.
- **El riesgo lo asigna el arnés.** MCP permite que el servidor anote sus herramientas con pistas como `readOnlyHint` o `destructiveHint`. La especificación misma dice que son **pistas** y que no hay que confiar en ellas si el servidor no es de confianza. El arnés las usa como sugerencia, y la ficha de riesgo la decide quien administra el registro.
- **El esquema se valida igual.** Que el servidor valide sus argumentos no exime al arnés de validarlos antes de mandarlos.

MCP a fondo, con sus transportes, recursos y prompts, está en el curso Aplicaciones con IA: https://aaramirez.github.io/aplicaciones-con-ia/temario.html.

### Práctica (en el navegador): Lee el contrato de una herramienta en la especificación de MCP

Vas a leer la especificación pública de MCP, sin instalar nada. Abre la [página de herramientas de la especificación](https://modelcontextprotocol.io/specification/2025-06-18/server/tools).

1. Busca el ejemplo de respuesta a `tools/list`. Ubica en él las tres partes que ve el modelo: nombre, descripción y `inputSchema`.
2. Busca la sección de anotaciones (*annotations*). Anota las cuatro pistas que define y qué dice la especificación sobre confiar en ellas.
3. Busca cómo se informa un error de ejecución en `tools/call`. ¿Se parece al `esError` del curso?
4. Busca `outputSchema`. ¿Para qué sirve declarar también la forma del resultado?

**Qué observar:** el contrato de MCP coincide casi campo por campo con el de este capítulo, y separa los errores de protocolo (la llamada estaba mal hecha) de los errores de la herramienta (corrió y falló), que vuelven al modelo como resultado. La especificación tiene versiones con fecha; si hay una más nueva, compárala con esta.

## Límites de tiempo, tamaño del resultado y truncado

Una herramienta puede colgarse esperando a un servicio que no responde, o devolver un archivo de diez megabytes. Las dos cosas rompen al agente: la primera lo deja esperando para siempre y la segunda llena la ventana de contexto en un solo turno. Por eso el contrato trae dos límites y el runtime los hace cumplir.

**El tiempo límite** (*timeout*). El runtime corre cada herramienta con un reloj. Si se pasa, cancela la ejecución con la señal de cancelación del capítulo 2 y devuelve un resultado con `esError`: «tiempo agotado: más de 10 segundos». Para una lectura es suficiente. Para una escritura hay que pensar más, porque cancelar no garantiza que el efecto no haya ocurrido: la base de datos pudo haber guardado el cambio un instante antes. Ese caso lo resuelve la guardia de idempotencia del capítulo 10.

**El tamaño del resultado.** El runtime mide el resultado antes de devolverlo. Si pasa del límite, lo **recorta** (*truncation*) y lo dice. Hay varias formas de recortar, y la elección importa:

- **Quedarse con el principio.** Sirve para listados ordenados, pero pierde el final, que en un registro de errores suele ser lo importante.
- **Principio y final.** Guarda las primeras y las últimas líneas, y en el medio una marca con lo que se omitió. Es la opción por defecto más segura para salidas de comandos.
- **Guardar todo y devolver una referencia.** El resultado completo va a un archivo y el modelo recibe un resumen con la ruta, para leer por partes con otra herramienta.

En todos los casos, el resultado recortado lleva una **nota para el modelo**: «[recortado: se omitieron 48.200 caracteres; usa `leer_archivo` con `desde` y `hasta` para ver el resto]». Sin esa nota, el modelo cree que vio todo y saca conclusiones de un texto incompleto.

> **Un caso real.** Un caso que se repite en agentes de código: el agente corre las pruebas de un proyecto grande, la salida tiene miles de líneas y el runtime se queda con el principio. Las primeras líneas dicen que todo va bien; el error estaba al final. El agente responde «todas las pruebas pasan». El arreglo fue cambiar la estrategia a principio y final, y agregar la nota de recorte: desde entonces, el modelo pide ver el resto cuando lo necesita.

Con contrato, validación, paralelismo, registro y límites, el runtime ya merece su nombre. Lo que falta, decidir si una llamada válida **se permite**, es la pieza de las políticas, en el capítulo 7.

**Herramientas con contrato y un registro de capacidades.**

### Pruébate

- **¿Qué partes del contrato de una herramienta ve el modelo y cuáles solo el arnés?**
  Respuesta: El modelo ve el nombre, la descripción y el esquema de entrada. El arnés guarda además los efectos, el riesgo, si es idempotente, los límites de tiempo y tamaño y la función que ejecuta.
- **El modelo pide `crear_reembolso` con `"monto": 5000` y el esquema dice `"maximum": 500`. ¿Qué hace el runtime?**
  Respuesta: No la ejecuta. Devuelve al modelo un resultado con `esError` y un mensaje que dice qué campo falló y qué se esperaba, para que corrija o le explique a la persona.
- **¿Por qué el modo estricto de un proveedor no reemplaza la validación del arnés?**
  Respuesta: Porque suele aceptar solo una parte de JSON Schema, no conoce las reglas del negocio y depende de un proveedor que puede cambiar. El arnés valida siempre.
- **¿Qué llamadas ejecuta en paralelo el runtime del curso y cuáles en orden?**
  Respuesta: Las de solo lectura, en paralelo. Las que escriben o actúan afuera, de a una y en el orden que las pidió el modelo, después de las lecturas.
- **¿Qué pasa si el modelo pide una herramienta que existe en el registro pero no está en la lista de su agente?**
  Respuesta: El runtime la rechaza como si no existiera y devuelve el error al modelo. La restricción vive en el registro, no en el prompt.
- **¿Por qué un resultado recortado debe llevar una nota para el modelo?**
  Respuesta: Porque sin ella el modelo cree que vio todo y puede concluir algo falso con un texto incompleto. La nota le dice cuánto se omitió y cómo ver el resto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencias hay entre las versiones de JSON Schema (draft-07, 2019-09 y 2020-12) y cuál aceptan los proveedores de modelos?
   Pista: busca «JSON Schema 2020-12 vs draft-07».
2. ¿Cómo funciona JSON-RPC 2.0 y en qué se diferencia de una API REST?
3. ¿Qué es la decodificación restringida (*constrained decoding*) y cómo obliga a un modelo a escribir un JSON válido?
   Pista: busca «constrained decoding grammar LLM».
4. ¿Qué hace el bucle de eventos (*event loop*) de JavaScript o de `asyncio` para que varias llamadas de red avancen «a la vez» en un solo hilo?
5. ¿Qué métodos de HTTP son idempotentes según su especificación y por qué POST no lo es?
   Pista: busca «[RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) idempotent methods».

### Para saber más

- [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) · lectura, en inglés
- [Tools, especificación de MCP](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) · especificación, en inglés
- [JSON Schema: getting started](https://json-schema.org/learn/getting-started-step-by-step) · tutorial, en inglés
- [Function calling (OpenAI)](https://platform.openai.com/docs/guides/function-calling) · documentación, en inglés
