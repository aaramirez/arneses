---
titulo: "Planificador y ejecutor"
curso: "Cómo construir un arnés"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Planificador y ejecutor

*Un bucle que decide paso a paso sirve para tareas cortas. Cuando la tarea tiene diez pasos, dependencias y un correo al final, conviene separar dos trabajos: escribir el plan y seguirlo. Este capítulo convierte el plan en un dato que el arnés puede validar, ejecutar, revisar y corregir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html.

## Percibir, decidir y actuar: el patrón base

El bucle del capítulo 2 ya es un patrón de agente. En cada turno, el modelo **percibe** (lee la historia y el último resultado), **decide** (elige una herramienta o responde) y el arnés **actúa** (ejecuta y devuelve la observación). A esa forma de trabajar se le suele llamar **ReAct** (*Reason + Act*, razonar y actuar), por el artículo que la popularizó: el modelo alterna un pensamiento corto con una acción, y la siguiente decisión depende de lo que acaba de observar.

Para pedidos de dos o tres pasos es la mejor opción: es simple, se adapta a cada sorpresa y no gasta nada en planificar. «Busca la factura de la cliente 4512 y dime si está pagada» se resuelve en dos turnos.

El problema aparece cuando la tarea crece. Pide «concilia los pagos de octubre con las facturas abiertas, marca las vencidas y envíale el informe de mora a finanzas» y mira lo que suele pasar con un bucle puramente reactivo:

- **Miopía** (*myopia*): el modelo elige la acción que parece mejor ahora, sin mirar las que siguen. Lee facturas antes de saber qué pagos hay, y después tiene que volver a leerlas.
- **Deriva** (*drift*): después de quince turnos, la historia está llena de resultados intermedios y el objetivo original quedó lejos en el contexto. El agente termina puliendo una tabla que nadie pidió.
- **Trabajo repetido**: sin una lista de lo hecho, el modelo vuelve a consultar lo que ya consultó, o se salta un paso creyendo que ya lo hizo.
- **Nada que revisar antes**: la primera vez que alguien ve qué piensa hacer el agente es cuando ya lo hizo. Si el paso 6 era mandar un correo a un destinatario equivocado, nadie pudo verlo antes.

> **Imagínalo así.** Una persona que arma un mueble sin leer el instructivo avanza rápido al principio: atornilla lo que tiene a mano. En el paso 9 descubre que la tabla del fondo debía ir antes de los laterales y tiene que desarmar la mitad. El instructivo no la hace más lenta; le dice el orden, qué piezas usa cada paso y cómo se ve el mueble cuando el paso está bien hecho.

La respuesta es separar dos trabajos que el bucle reactivo mezcla: **planificar** (*planning*), decidir qué pasos hacen falta y en qué orden, y **ejecutar** (*execution*), hacer cada paso. Es el patrón **planificador y ejecutor** (*planner-executor*, también llamado *plan-and-execute*).

*Diagrama: **El bucle reactivo frente a planificar y ejecutar.** A la izquierda, el ciclo de siempre: percibir, decidir y actuar, un paso a la vez, sin nada escrito sobre lo que viene. A la derecha, el planificador escribe el plan completo, el arnés lo valida, el ejecutor lo sigue paso a paso con un punto de control en cada uno, y si algo falla la tarea vuelve al planificador con lo que ya se hizo. Abajo, cuándo conviene cada uno.* ([ver el diagrama](https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html#12-diagrama-1))

No es una cosa o la otra. Dentro de cada paso del plan sigue corriendo un bucle reactivo pequeño; lo que cambia es que ese bucle tiene un objetivo acotado, pocas herramientas y un criterio de terminado.

## Planificar primero: el plan como dato

La idea clave de este capítulo cabe en una frase: **el plan es un dato, no un párrafo**. Si el modelo escribe «primero voy a revisar los pagos y luego veré las facturas», el arnés no puede hacer nada con eso. Si escribe un objeto con forma fija, el arnés puede validarlo, mostrarlo, aprobarlo, guardarlo, ejecutarlo y compararlo con la versión siguiente.

```
type EstadoPaso = "pendiente" | "en_curso" | "hecho" | "fallido" | "omitido";

interface Paso {
  id: string;                    // "p3"
  objetivo: string;              // "Cruzar cada pago con su factura"
  herramientas: string[];        // solo las que este paso puede usar
  dependeDe: string[];           // ["p1", "p2"]
  terminado: string;             // criterio verificable: "toda factura queda pagada, parcial o abierta"
  riesgo: "bajo" | "medio" | "alto";
  estado: EstadoPaso;
  resultado?: string;            // lo que produjo, para los pasos que dependen de él
}

interface Plan {
  tarea: string;
  version: number;               // v1, v2… cada replanificación crea una nueva
  pasos: Paso[];
  costoEstimadoUSD: number;
  creadoPor: "modelo" | "persona" | "plantilla";
}
```

Fíjate en tres campos. `herramientas` reduce lo que el modelo puede hacer en cada paso: el paso que redacta el informe no puede enviar correos. `dependeDe` convierte la lista en un **grafo acíclico dirigido** (*DAG*, *directed acyclic graph*): pasos que no dependen entre sí pueden correr a la vez. Y `terminado` es lo que permite saber, sin preguntarle al modelo, si el paso cumplió.

Para el pedido de la conciliación, el plan v1 que propone el modelo tiene seis pasos: leer los pagos de octubre (p1), leer las facturas abiertas (p2), cruzarlos (p3, depende de p1 y p2), marcar las vencidas (p4), redactar el informe (p5) y enviarlo a finanzas (p6, riesgo alto).

Antes de ejecutar nada, el arnés revisa el plan completo. Es la misma lógica de los capítulos 7 y 8, aplicada una vez al principio y no solo acción por acción:

1. **Esquema**: el plan tiene la forma de `Plan`, cada `dependeDe` apunta a un paso que existe y no hay ciclos.
2. **Capacidades**: cada herramienta nombrada está en el registro de este agente (capítulo 3). Un plan que pide `borrar_facturas` se rechaza antes de empezar.
3. **Políticas por paso**: el motor de políticas clasifica cada paso. Si alguno queda en «denegar», el plan entero vuelve al planificador con el motivo.
4. **Presupuesto**: el costo estimado cabe en lo que le queda a la tarea.
5. **Aprobación del plan** (opcional): si algún paso es de riesgo alto, una persona puede aprobar el plan completo de una vez, en lugar de recibir una pregunta suelta a mitad de camino (capítulo 9).

> **Imagínalo así.** Es el plan de vuelo. Antes de despegar, el piloto lo presenta y control de tránsito aéreo lo revisa: ruta, combustible, aeropuertos alternos. Nadie le pregunta al piloto en pleno vuelo si pensó en el combustible. Y el plan aprobado no impide desviarse por una tormenta: obliga a avisar y a presentar uno nuevo.

Aprobar el plan no aprueba los efectos a ciegas. Si en la ejecución el paso 6 resulta tener otro destinatario que el aprobado, la política vuelve a decidir sobre la acción real. El plan dice qué se piensa hacer; las reglas siguen mirando lo que se hace.

## El ejecutor que sigue el plan paso a paso

El **ejecutor** (*executor*) es una pieza del arnés, no un modelo. Su trabajo es mecánico: elige el siguiente paso cuyas dependencias están en «hecho», lo marca «en curso», corre para él un bucle pequeño y lo cierra según su criterio de terminado.

Ese bucle pequeño es el del capítulo 2 con tres diferencias. Su contexto lleva el objetivo del paso, los resultados de los pasos de los que depende y un resumen del plan, no toda la historia de la tarea. Su registro de herramientas es solo el que declara el paso. Y su presupuesto es una porción del de la tarea, con pocos turnos.

*Diagrama: **El flujo del planificador y el ejecutor.** Seis participantes y el tiempo hacia abajo. La persona pide; el arnés le pide un plan al modelo, lo valida y, como el último paso es de riesgo alto, lo presenta para aprobación. Después el ejecutor corre p1 y p2 en paralelo, guarda un punto de control por paso en el diario y sigue con p3. Cuando p3 falla, el ejecutor no improvisa: devuelve la tarea al planificador con lo hecho y el error, y recibe el plan v2. A la derecha, las tres fases.* ([ver el diagrama](https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html#12-diagrama-2))

Cada paso cerrado queda en el diario de la ejecución como un **punto de control** (*checkpoint*), igual que en el capítulo 6. Si el proceso se cae en p4, al reanudar el ejecutor lee el plan y los estados, ve que p1 a p3 están «hecho» con sus resultados guardados, y sigue en p4. El plan es también la mejor interfaz posible para una persona: una lista con casillas que se van marcando, en vez de una conversación de cuarenta mensajes.

Hay dos decisiones de diseño que conviene tomar temprano:

- **Quién cierra el paso.** Lo ideal es un criterio que el arnés pueda comprobar: «el archivo existe y tiene 312 filas», «toda factura quedó en uno de tres estados». Cuando el criterio solo lo puede juzgar un modelo, entra el revisor de la sección siguiente.
- **Qué pasa entre pasos.** El ejecutor puede volver al planificador después de cada paso (más caro, más adaptable) o solo cuando algo falla (más barato, más rígido). La mayoría de los arneses hacen lo segundo y agregan puntos de revisión en los hitos.

### Práctica (en la terminal): Ejecuta un plan como dato y míralo replanificar

Vas a correr, sin red y sin modelo, un ejecutor que sigue un plan de seis pasos con dependencias. El paso 3 falla porque aparecen pagos en dos monedas, y un planificador de reglas fijas produce el plan v2. Necesitas Python 3. Crea un archivo `plan.py` con este contenido:

```
# plan.py: planificador y ejecutor con el plan como dato (simulado, sin red)
import copy

PLAN_V1 = {"version": 1, "pasos": [
    {"id": "p1", "objetivo": "leer pagos de octubre",   "depende": [],           "riesgo": "bajo"},
    {"id": "p2", "objetivo": "leer facturas abiertas",  "depende": [],           "riesgo": "bajo"},
    {"id": "p3", "objetivo": "cruzar pagos y facturas", "depende": ["p1", "p2"], "riesgo": "bajo"},
    {"id": "p4", "objetivo": "marcar facturas vencidas","depende": ["p3"],       "riesgo": "bajo"},
    {"id": "p5", "objetivo": "redactar informe de mora","depende": ["p4"],       "riesgo": "medio"},
    {"id": "p6", "objetivo": "enviar informe a finanzas","depende": ["p5"],      "riesgo": "alto"},
]}

def validar(plan):
    ids = {p["id"] for p in plan["pasos"]}
    for p in plan["pasos"]:
        for d in p["depende"]:
            if d not in ids:
                raise ValueError(f"{p['id']} depende de {d}, que no existe")
    return True

def herramienta(paso, estado):
    """Simula el mundo: los pagos traen dos monedas y el cruce directo falla."""
    if paso["id"] == "p1":
        estado["pagos"] = [("4512", 25.0, "USD"), ("4513", 30.0, "EUR"), ("4514", 40.0, "USD")]
    if paso["id"] == "p3" and any(m != "USD" for _, _, m in estado["pagos"]):
        raise RuntimeError("hay pagos en otra moneda: el cruce directo no sirve")
    if paso["id"] == "p3a":
        estado["pagos"] = [(c, round(v * 1.08, 2) if m == "EUR" else v, "USD") for c, v, m in estado["pagos"]]
    return f"ok ({paso['objetivo']})"

def replanificar(plan, fallido, error):
    """Un planificador de reglas fijas. En un arnés real, aquí se llama al modelo."""
    nuevo = copy.deepcopy(plan)
    nuevo["version"] += 1
    if "moneda" in error:
        i = next(k for k, p in enumerate(nuevo["pasos"]) if p["id"] == fallido)
        nuevo["pasos"].insert(i, {"id": "p3a", "objetivo": "convertir pagos a USD",
                                  "depende": ["p1"], "riesgo": "bajo"})
        nuevo["pasos"][i + 1]["depende"] = ["p3a", "p2"]
    for p in nuevo["pasos"]:
        if p.get("estado") == "fallido":
            p["estado"] = "pendiente"
    return nuevo

def ejecutar(plan, max_replanes=1):
    estado, replanes = {}, 0
    validar(plan)
    while True:
        listos = [p for p in plan["pasos"] if p.get("estado", "pendiente") == "pendiente"
                  and all(q.get("estado") == "hecho" for q in plan["pasos"] if q["id"] in p["depende"])]
        if not listos:
            break
        for p in listos:                       # los listos podrían correr en paralelo
            try:
                p["resultado"] = herramienta(p, estado)
                p["estado"] = "hecho"
                print(f"  v{plan['version']} {p['id']} hecho      {p['objetivo']}")
            except RuntimeError as e:
                p["estado"] = "fallido"
                print(f"  v{plan['version']} {p['id']} FALLIDO    {e}")
                if replanes >= max_replanes:
                    print("  sin replanificaciones disponibles: se escala a una persona")
                    return plan
                replanes += 1
                plan = replanificar(plan, p["id"], str(e))
                validar(plan)
                print(f"  -> plan v{plan['version']}: " + ", ".join(q["id"] for q in plan["pasos"]))
                break
    return plan

final = ejecutar(copy.deepcopy(PLAN_V1))
print("Estados finales:", {p["id"]: p.get("estado", "pendiente") for p in final["pasos"]})
```

Después, en la misma carpeta:

```
# Windows
python plan.py

# macOS y Linux
python3 plan.py
```

1. Sigue la salida: p1 y p2 quedan «hecho» en la versión 1 y no se vuelven a ejecutar en la versión 2.
2. Mira el plan v2: el paso nuevo `p3a` se insertó antes de p3, y p3 ahora depende de él.
3. Cambia `max_replanes=1` por `max_replanes=0` en la definición de `ejecutar` y vuelve a correrlo: ¿qué hace el arnés cuando no puede replanificar?
4. En `PLAN_V1`, cambia `"depende": ["p4"]` de p5 por `"depende": ["p9"]` y córrelo: el plan se rechaza antes de ejecutar un solo paso.

**Qué observar:** el plan es una estructura que el arnés valida, recorre y versiona, y el ejecutor no necesita entender las tareas para seguirlo. Lo ya hecho se conserva entre versiones: replanificar es cambiar lo que falta, no empezar de cero. La simulación no usa la red, así que la salida es la misma en cualquier sistema.

## Replanificar cuando algo falla

Ningún plan sobrevive intacto al contacto con los datos. Un plan bien hecho no es el que nunca cambia, sino el que cambia de forma controlada. Hay tres razones típicas para que un paso no termine:

- **Falla transitoria**: la API no respondió, se agotó el tiempo. El paso estaba bien pensado; el mundo estaba ocupado.
- **El dato contradice el plan**: el plan suponía que todos los pagos estaban en dólares y hay dos monedas. El paso no puede cumplir su criterio de terminado tal como fue escrito.
- **Falta permiso o algo es imposible**: la política deniega leer las facturas de otra filial. Ningún reintento lo cambia.

Para cada una, el arnés tiene cuatro respuestas posibles, de la más barata a la más cara:

1. **Reintentar** (*retry*) el mismo paso, con espera creciente. Sirve para lo transitorio; para lo demás, solo gasta.
2. **Rodear** (*fallback*): hacer el mismo paso con otra herramienta declarada como alternativa. Sirve si la alternativa resuelve el mismo problema, y nunca para esquivar una denegación.
3. **Replanificar** (*replan*): devolverle al planificador el plan, los pasos hechos con sus resultados y el error, para que escriba la versión siguiente. Los pasos en «hecho» son inmutables: el planificador puede agregar, cambiar o quitar pasos pendientes, pero no deshacer ni reescribir lo que ya ocurrió.
4. **Escalar** (*escalate*): traspasar la decisión a una persona, como en el capítulo 9.

Cada versión nueva del plan pasa por la misma validación que la primera. Si el plan v2 agrega un paso de riesgo alto, o cambia el destinatario del correo, la aprobación que se dio al v1 ya no alcanza. Y las replanificaciones tienen un límite propio, por ejemplo dos por tarea: un agente que replanifica sin fin es un bucle reactivo caro con pasos extra.

> **Laboratorio interactivo: Un plan de 6 pasos: falla el paso 3 y mira cómo replanifica**
>
> Elige por qué falla el paso 3 y qué estrategia aplica el arnés. Compara el plan v1 con el que resulta, mira qué pasos se conservan, cuántas llamadas al modelo se gastan y si la tarea termina bien. Prueba las cuatro estrategias con cada tipo de falla.
>
> Se usa en la página: https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html#12-lab-1

El laboratorio deja una regla práctica que muchos arneses escriben como política: la estrategia depende del **tipo de error**, no del humor del modelo. Las fallas transitorias se reintentan; los datos inesperados se replanifican; las denegaciones y los imposibles se escalan. Por eso conviene que las herramientas devuelvan errores con una categoría (`transitorio`, `datos`, `denegado`), no solo un mensaje.

## El revisor y la reflexión

Un paso puede terminar sin error y aun así estar mal. El informe de mora se redactó, tiene el formato pedido y no cita ninguna factura que no exista, pero suma mal los montos o deja afuera a las clientes con pagos parciales. Para eso existe el **revisor** (*reviewer* o *critic*): una pieza que examina el resultado de un paso, o el final, contra una **rúbrica** (*rubric*), una lista de criterios explícitos.

El revisor tiene dos capas, en este orden:

- **Comprobaciones deterministas**: las del capítulo 8. ¿Suman los totales? ¿Toda factura citada existe? ¿El informe tiene las secciones obligatorias? Son baratas, exactas y no se dejan convencer.
- **Un modelo revisor**: para lo que solo se juzga leyendo. ¿El informe explica bien por qué cada cliente está en mora? ¿Responde lo que pidió finanzas? Recibe la rúbrica, el objetivo del paso y el resultado, y devuelve un veredicto con forma fija: aprobado, o devuelto con observaciones concretas.

Cuando el revisor devuelve un resultado, sus observaciones vuelven al ejecutor como contexto del siguiente intento. Esa nota escrita sobre lo que salió mal se llama **reflexión** (*reflection*): «el total no incluye los pagos parciales; recalcula sumando la columna de abonos». La reflexión es lo que hace que el segundo intento sea distinto del primero, y no una repetición con otra temperatura.

*Diagrama: **El ciclo del revisor.** El ejecutor entrega el resultado de un paso. Primero pasan las comprobaciones deterministas; si fallan, el paso vuelve con el error exacto. Si pasan, el modelo revisor lo juzga con la rúbrica. Si lo aprueba, el paso queda en «hecho»; si lo devuelve, su observación se agrega como reflexión al siguiente intento. Después de dos devoluciones, el paso se escala. A la derecha, qué cuesta cada vuelta.* ([ver el diagrama](https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html#12-diagrama-3))

> **Imagínalo así.** Es la diferencia entre un corrector ortográfico y una editora. El corrector encuentra todas las tildes que faltan, siempre, y no opina sobre el argumento. La editora lee el capítulo y dice «el ejemplo del tercer párrafo contradice al primero». Un buen libro pasa por los dos, en ese orden, y la editora no pierde tiempo marcando tildes.

Tres advertencias que el diseño tiene que asumir:

- **Puntos ciegos compartidos**: un modelo que revisa lo que escribió él mismo, con el mismo prompt, tiende a no ver los errores que lo llevaron a escribirlo. Un revisor más útil usa otro prompt, otra rúbrica y a veces otro modelo.
- **Costo**: cada revisión es una llamada más al modelo, y cada devolución, un intento más del paso. Revisar todos los pasos de todas las tareas puede duplicar el gasto. Se revisa donde un error cuesta: el informe que sale de la empresa, no la lectura de un archivo.
- **El revisor no autoriza**: aprobar la calidad de un resultado no es permiso para ejecutar un efecto. El correo del paso 6 sigue pasando por la política y, si corresponde, por una persona.

> **Laboratorio interactivo: Con revisor y sin revisor: compara los errores que llegan al final**
>
> Cada cuadrito es una tarea de un lote de 200. Mueve la probabilidad de error por paso y el número de pasos, y elige el revisor. Mira cuántas tareas llegan al final con un error, cuántas corrigió el revisor y cuánto costó el lote.
>
> Se usa en la página: https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html#12-lab-2

### Práctica (en el navegador): Encuentra el planificador, el ejecutor y el revisor en una guía pública

Vas a leer [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), una guía pública sobre patrones de agentes, y la página [Plan-and-Execute](https://langchain-ai.github.io/langgraph/tutorials/plan-and-execute/plan-and-execute/) de la documentación de LangGraph.

1. En la guía, busca el patrón *prompt chaining*: ¿qué tiene en común con un plan fijo de pasos y qué le falta para ser un planificador y ejecutor?
2. Busca el patrón *evaluator-optimizer*: anota quién genera, quién evalúa y qué condición termina el ciclo.
3. En la página de LangGraph, encuentra cómo se representa el plan (la lista de pasos) y en qué nodo se decide replanificar.
4. Compara las dos fuentes con el contrato `Plan` de este capítulo: ¿alguna tiene `dependeDe`, un criterio de terminado o un nivel de riesgo por paso?

**Qué observar:** el planificador, el ejecutor y el revisor aparecen con otros nombres, pero con las mismas responsabilidades. Fíjate en lo que las guías suelen dejar al criterio de quien construye el arnés: la validación del plan antes de empezar, el límite de replanificaciones y las políticas por paso. Las páginas cambian con cada versión; si una sección cambió de nombre, busca por la idea.

## Horizontes cortos y puntos de control

Hay un motivo matemático para no confiar en planes largos sin revisión. Si cada paso sale bien con probabilidad *p* y los errores no se corrigen, la tarea completa sale bien con probabilidad *p* elevado al número de pasos. Con 95 % por paso, una tarea de 5 pasos sale bien el 77 % de las veces; una de 20, el 36 %; una de 50, menos del 8 %. Los errores se **componen** (*compound*): uno chico en el paso 3 contamina todo lo que depende de él.

Dos técnicas atacan ese número.

La primera es el **horizonte corto** (*short horizon*). En vez de planificar los 20 pasos con detalle desde el principio, el planificador detalla solo los próximos tres o cuatro y deja el resto como hitos gruesos («luego, el informe»). Al terminar el tramo, vuelve a planificar el siguiente con lo que ya sabe. Es la idea del **horizonte que retrocede** (*receding horizon*): el plan detallado siempre mira un poco adelante, nunca hasta el final.

*Diagrama: **Un horizonte que retrocede.** Tres momentos de la misma tarea, de arriba hacia abajo. En cada uno, los pasos ya hechos quedan a la izquierda, el tramo detallado (tres pasos) está en el centro y el resto son hitos gruesos. Los rombos son los puntos de control: al llegar a cada uno, se revisa lo hecho y se detalla el tramo siguiente.* ([ver el diagrama](https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html#12-diagrama-4))

La segunda son los **puntos de control con revisión** en los hitos: al cerrar cada tramo, el revisor, o una persona si el hito lo pide, comprueba el resultado acumulado antes de seguir. Un error detectado ahí se corrige rehaciendo un tramo, no la tarea entera. Es la versión de este capítulo de la ejecución durable del capítulo 6: el punto de control no solo permite reanudar, también permite **detenerse a mirar**.

> **Laboratorio interactivo: El error que se compone: la tarea larga con y sin puntos de control**
>
> Mueve la probabilidad de éxito por paso, la longitud de la tarea y cada cuántos pasos hay un punto de control. Compara las dos curvas: sin revisión, la probabilidad de terminar bien cae con cada paso; con puntos de control que detectan y rehacen tramos, cae mucho más despacio. La lectura dice cuántas revisiones cuesta.
>
> Se usa en la página: https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html#12-lab-3

> **Un caso real.** Un equipo que construía un agente para preparar cierres contables empezó con un bucle reactivo y una lista de instrucciones larga. En tareas de veinte pasos el agente terminaba casi siempre, pero una de cada tres veces el resultado tenía un error que se había colado temprano y nadie veía hasta el final. Pasaron a un plan como dato con criterio de terminado por paso y tres hitos con revisión, uno de ellos humano antes de publicar. Las tareas se hicieron un poco más lentas y bastante más baratas de corregir: los errores aparecían en el hito siguiente al paso que los causaba, con el plan a la vista para saber qué rehacer.

La idea que se lleva este capítulo: cuando una tarea es larga, el plan deja de estar en la cabeza del modelo y pasa a ser un dato del arnés, con pasos, dependencias, criterios de terminado y versiones. El modelo lo propone y lo corrige; el arnés lo valida, lo sigue, lo revisa y decide cuándo hace falta una persona. Cuando una sola línea de pasos no alcanza y el trabajo se reparte entre varios agentes, entra el capítulo 13, [orquestador y subagentes](https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html).

**Planificador y ejecutor.**

### Pruébate

- **¿Por qué un bucle puramente reactivo se pierde en tareas largas?**
  Respuesta: Porque decide un paso a la vez sin ver los siguientes (miopía), el objetivo queda lejos en el contexto (deriva), no lleva cuenta de lo hecho (trabajo repetido) y nadie puede revisar lo que piensa hacer antes de que lo haga.
- **¿Qué gana el arnés cuando el plan es un dato y no un párrafo?**
  Respuesta: Puede validarlo (esquema, dependencias, capacidades, políticas y presupuesto) antes de empezar, mostrarlo para aprobación, ejecutarlo paso a paso con puntos de control, reanudarlo y comparar versiones.
- **¿Qué puede cambiar el planificador al replanificar y qué no?**
  Respuesta: Puede agregar, cambiar o quitar pasos pendientes. No puede deshacer ni reescribir los pasos en «hecho», y la nueva versión pasa por la misma validación que la primera.
- **Si la política deniega leer las facturas de otra filial, ¿conviene reintentar o rodear?**
  Respuesta: Ninguna de las dos: reintentar no cambia una denegación, y rodear con otra herramienta sería intentar esquivar una regla. Se escala a una persona o se replanifica con un alcance que la persona confirme.
- **¿Por qué el revisor empieza por comprobaciones deterministas?**
  Respuesta: Porque son baratas, exactas y no se dejan convencer. El modelo revisor queda para lo que solo se juzga leyendo, y no gasta llamadas en errores que una regla detecta sola.
- **Con 95 % de éxito por paso y sin corrección, ¿cómo le va a una tarea de 20 pasos?**
  Respuesta: Termina bien alrededor del 36 % de las veces, porque los errores se componen: 0,95 elevado a 20.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un orden topológico y qué algoritmos lo calculan sobre un grafo de dependencias?
   Pista: busca «topological sort Kahn algorithm».
2. ¿De dónde viene la idea del horizonte que retrocede en el control de procesos industriales?
   Pista: busca «model predictive control receding horizon».
3. ¿Qué es la planificación con redes jerárquicas de tareas (HTN) de la inteligencia artificial clásica y en qué se parece a un plan con hitos gruesos?
4. ¿Qué propone el método *Tree of Thoughts* frente a escribir un solo plan?
   Pista: busca el artículo «Tree of Thoughts: Deliberate Problem Solving with Large Language Models».
5. ¿Qué dicen los estudios sobre el sesgo de los modelos que evalúan textos escritos por ellos mismos?
   Pista: busca «LLM self-preference bias evaluation».

### Para saber más

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) · artículo, en inglés
- [Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091) · artículo, en inglés
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) · artículo, en inglés
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · lectura, en inglés
