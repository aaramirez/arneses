---
titulo: "Orquestador y subagentes"
curso: "Cómo construir un arnés"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Orquestador y subagentes

*Cuando una tarea no cabe en un solo bucle, el arnés la reparte: un orquestador delega a subagentes con su propio contexto y menos permisos, espera, junta los resultados y, si hace falta, entrega el control a otro agente sin perder nada en el camino.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html.

## Cuándo dividir en varios agentes y cuándo no

Hasta el capítulo 12, todo el trabajo lo hacía un solo bucle: un agente, una ventana de contexto, una lista de herramientas. Con un plan y un ejecutor, ese agente ya puede llevar tareas largas. Pero hay tareas que no le caben. Investigar cinco fuentes a fondo llena la ventana antes de la tercera. Revisar un contrato y a la vez cobrar una factura pide permisos que no deberían estar juntos. Comparar tres proveedores, uno por uno, tarda tres veces lo que tardaría en paralelo.

La respuesta es un **sistema multiagente** (*multi-agent system*): varios agentes, cada uno con su bucle, que se reparten una tarea. La forma más común es la de un **orquestador** (*orchestrator*), el agente que recibe el pedido, lo divide y delega cada parte a un **subagente** (*subagent*), un agente que trabaja para otro agente y no para una persona.

> **Imagínalo así.** Piensa en una periodista que prepara un reportaje grande. No lee ella sola los cien documentos: le pide a tres colegas que investiguen un ángulo cada uno, con una consigna corta, y cada uno le devuelve una página con lo que encontró y de dónde lo sacó. Ella nunca ve los cien documentos, ve tres páginas. Si las consignas fueron vagas, dos colegas investigan lo mismo y nadie cubre el tercer ángulo. El orquestador es la periodista; la consigna, el *brief*; la página, el resumen que vuelve.

Dividir tiene tres razones buenas:

- **Aislar el contexto.** Cada subagente empieza con una ventana limpia y solo ve su parte. Lo que lee para llegar a su conclusión no ensucia el contexto de los demás.
- **Paralelizar.** Partes independientes corren al mismo tiempo, y el tiempo total se acerca al de la parte más lenta.
- **Separar permisos.** El subagente que lee el correo de clientes no necesita poder cobrar, y el que cobra no necesita leer el correo. Cada uno recibe solo lo que su parte necesita.

Y tiene costos que se pagan siempre. Los **tokens** (*tokens*, fragmentos de texto con los que se mide y se cobra el uso del modelo) se multiplican: cada subagente vuelve a leer instrucciones, herramientas y su consigna, y los equipos que publican sus sistemas de investigación multiagente reportan varias veces el consumo de un chat normal. La coordinación falla de formas nuevas: dos subagentes que hacen lo mismo, uno que espera a otro que nunca termina, una conclusión que se pierde al resumir. Y cada frontera entre agentes es un lugar donde se cae información.

Por eso el capítulo 1 dejó un principio escrito: **un buen agente simple va antes que muchos agentes**. Entre los dos extremos hay una opción intermedia que conviene mirar primero: un **flujo de trabajo** (*workflow*) con pasos deterministas, donde el arnés es dueño del orden del proceso y solo llama a un agente para las partes que necesitan razonar. Si el proceso tiene plazos, aprobaciones y auditoría obligatoria, ese suele ser el diseño correcto.

*Diagrama: **¿Uno, un flujo o varios agentes?** Se lee de arriba hacia abajo, respondiendo cada pregunta. Si la tarea cabe en una ventana y no mezcla permisos, basta un agente con plan. Si el proceso tiene pasos fijos, plazos y aprobaciones, conviene un flujo determinista que llama a agentes para las partes que razonan. Solo cuando hay partes independientes que no caben juntas, o que necesitan permisos distintos, aparece el orquestador con subagentes. En la columna de la derecha, lo que cuesta cada opción.* ([ver el diagrama](https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html#13-diagrama-1))

## El orquestador: repartir, esperar y juntar

El trabajo del orquestador tiene tres tiempos. **Repartir** (*fan-out*, abanico de salida): convierte el pedido en partes, cada una con una consigna, y lanza un subagente por parte. **Esperar**: los subagentes trabajan, y el orquestador queda en pausa. **Juntar** (*fan-in*, abanico de entrada): recibe los resultados y arma la respuesta.

Para el arnés, lanzar un subagente no es nada exótico: es una **llamada a herramienta** larga. El modelo del orquestador propone `delegar({agente: "investigador", consigna: "..."})`, la política la autoriza como cualquier otra acción (capítulo 7), y el resultado del subagente vuelve como el resultado de esa herramienta. Mientras tanto, la ejecución del orquestador queda estacionada con una espera durable, igual que en el capítulo 6: si el proceso se cae, la invocación sigue registrada y no se lanza dos veces.

```
interface Invocacion {
  id: string;               // sale del paso y la llamada: igual al reanudar
  padre: string;            // la ejecución que delegó
  agente: string;           // a quién se delegó
  consigna: string;         // lo único que el subagente sabe de la tarea
  profundidad: number;      // 0 es la ejecución raíz
  presupuesto: Presupuesto; // sale del presupuesto madre (cap. 10)
  plazo: string;            // hasta cuándo se espera
  estado: "en_curso" | "esperando_persona" | "completada" | "fallida" | "vencida";
}
```

¿Cuánto se espera? Depende de la tarea, y el arnés debe dejarlo explícito con una **estrategia de espera**:

- **Todos**: se junta cuando terminan todos. Sirve cuando cada parte es indispensable, como las secciones de un informe.
- **El primero**: gana el primer resultado válido y los demás se cancelan. Sirve para buscar lo mismo por caminos distintos.
- **Quórum**: basta con que terminen *k* de *n*. Sirve cuando hay redundancia, como tres fuentes de las que alcanza con dos.
- **Plazo**: se junta lo que haya llegado a una hora fija, y lo que falte se marca como faltante.

En las cuatro, el resultado puede ser **parcial**. La regla es que el orquestador nunca lo disimula: la respuesta final dice qué partes llegaron, cuáles fallaron y cuáles vencieron. Un informe que omite en silencio la fuente que no respondió es peor que uno que dice «no se pudo consultar la fuente C».

*Diagrama: **El flujo de un orquestador con tres subagentes.** Participantes arriba y el tiempo hacia abajo. El modelo del orquestador propone delegar; el bucle pasa cada invocación por la política y la registra; los tres subagentes corren en paralelo, cada uno con su consigna. Dos devuelven un resumen y el tercero vence su plazo. El bucle junta lo que llegó, marca lo faltante y se lo entrega al modelo para la respuesta. A la derecha, las tres fases: repartir, esperar y juntar.* ([ver el diagrama](https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html#13-diagrama-2))

## Subagentes con contexto propio y menos permisos

La gracia de un subagente es lo que **no** ve. Empieza con una ventana nueva: sus instrucciones, sus herramientas y la consigna del orquestador. No ve la conversación con la persona, ni lo que leyeron los otros subagentes, ni la historia de la tarea. Todo lo que necesita saber tiene que estar en la consigna.

Eso convierte a la consigna en la pieza más delicada del patrón. Una buena consigna dice el objetivo, el alcance (qué sí y qué no), el formato del resultado, cuándo parar y qué fuentes usar. Una consigna vaga, como «investiga el mercado de fibra», produce subagentes que repiten trabajo o se van por las ramas.

A la vuelta pasa lo mismo, en sentido contrario. El subagente pudo leer 40.000 tokens de documentos, pero al orquestador le devuelve un **resumen condensado** (*condensed summary*) de unos cientos, con las conclusiones y las referencias. Si devolviera todo lo que leyó, el contexto del orquestador se llenaría igual que si hubiera hecho el trabajo él mismo, y la división no habría servido de nada.

Los permisos siguen la misma lógica de reducción. Un subagente recibe un **subconjunto** (*subset*) de las herramientas y del alcance del orquestador, nunca más. El arnés lo arma desde el registro de capacidades del capítulo 3: el investigador recibe `buscar_web` y `leer_documento`, sin `enviar_correo` ni `cobrar`. Y como la identidad del llamante viaja con la invocación (capítulo 7), el subagente actúa en nombre de la misma persona, con sus mismos límites o menos.

> **Laboratorio interactivo: Reparte una investigación entre tres subagentes y mira el contexto de cada uno**
>
> Compara un agente solo con un orquestador y tres subagentes. Cambia la calidad de las consignas y lo que devuelve cada subagente (un resumen o todo lo que leyó), y mira cómo se llena la ventana de cada agente, cuántos tokens se gastan en total y qué herramientas tiene cada uno.
>
> Se usa en la página: https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html#13-lab-1

Fíjate en dos efectos del laboratorio. Con resúmenes, la ventana del orquestador queda casi vacía aunque el trabajo total sea grande; si los subagentes devuelven todo, el orquestador se desborda como el agente solo. Y el total de tokens siempre sube al dividir: se paga aislamiento y paralelismo con más consumo, no se ahorra.

## El coordinador de traspasos (*handoff*)

Delegar no es la única forma de repartir. En una **delegación** (*delegation*) el control vuelve: el orquestador espera y sigue siendo el dueño de la tarea. En un **traspaso** (*handoff*) el control se entrega: un agente le pasa la tarea entera a otro y deja de actuar sobre ella. El agente de atención que detecta un caso de facturación y se lo entrega al agente de facturación no espera la respuesta; la conversación sigue con el otro.

El capítulo 9 trató el traspaso a una persona. Aquí la idea es la misma con un agente del otro lado, y con un riesgo extra: un agente no pregunta «¿y esto qué es?» como lo haría una persona; actúa con lo que recibe.

> **Imagínalo así.** Es el cambio de turno en un hospital. La enfermera que se va no le dice a la que llega «todo bien, suerte»: le entrega cada paciente con su diagnóstico, lo que ya se le dio, a qué hora, y lo que falta. Si omite que la paciente de la cama 4 ya recibió su dosis de las 8, la del turno siguiente se la vuelve a dar. El error no está en ninguna de las dos: está en la entrega.

La pieza que hace bien la entrega es el **coordinador de traspasos** (*handoff coordinator*). No decide si hay que traspasar (eso lo deciden el modelo con sus herramientas o las políticas), sino **cómo** se representa el traspaso: un **paquete de traspaso** (*handoff package*) estructurado, no un párrafo libre.

```
interface PaqueteDeTraspaso {
  objetivo: string;                 // qué quiere la persona, en una frase
  hecho: string[];                  // lo que ya se resolvió
  pendiente: string[];              // lo que falta
  datosVerificados: Record<string, string>;  // identidad, cuenta, montos ya confirmados
  efectos: { accion: string; clave: string;
             estado: "ocurrido" | "no_ocurrido" | "dudoso" }[];
  contexto: string;                 // referencia a la sesión, no una copia
  motivo: "especialidad" | "permisos" | "limite" | "pedido_de_la_persona";
  estado: "pendiente" | "aceptado" | "completado";
}
```

Tres campos evitan los errores más caros. `datosVerificados` evita que el agente que recibe vuelva a pedirle a la cliente lo que ya dio. `efectos`, con la clave de idempotencia del capítulo 10, evita que repita un reembolso que ya ocurrió. Y `estado` hace explícito quién tiene el control: mientras el traspaso está `pendiente`, el primer agente todavía responde; cuando pasa a `aceptado`, deja de actuar. Así nunca hay dos agentes trabajando el mismo caso a la vez.

> **Laboratorio interactivo: Un traspaso que pierde información, y cómo se arregla**
>
> El agente de atención traspasa el caso de la cliente 4512 al agente de facturación. Enciende y apaga los campos del paquete de traspaso y mira qué hace el agente que lo recibe: qué pregunta de nuevo, qué repite y qué deja sin hacer.
>
> Se usa en la página: https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html#13-lab-2

## Comunicación e invocación entre agentes

Hasta aquí, orquestador y subagentes vivían en el mismo arnés. La invocación era una llamada dentro del mismo proceso. Pero un agente también puede estar en otro servicio, en otro equipo de la empresa o en otra empresa. Entonces hace falta un medio para hablar, y cada medio tiene sus cuidados:

- **En el mismo proceso**: una función. Lo más simple y lo más rápido.
- **HTTP o gRPC** (*gRPC Remote Procedure Calls*, un sistema de llamadas remotas entre servicios): un servicio llama a otro y espera. Exige autenticación entre servicios, plazos y límites.
- **Colas de mensajes** (*message queues*), como Kafka o RabbitMQ: el pedido se deja en una cola y la respuesta llega después. Desacopla, pero exige idempotencia, porque un mensaje puede llegar dos veces o en otro orden.
- **A2A** (*Agent2Agent*, de agente a agente): un protocolo abierto para que agentes hechos con arneses distintos se descubran y se pasen tareas. Cada agente publica una **tarjeta de agente** (*Agent Card*), un documento JSON con su nombre, sus habilidades, sus direcciones y cómo autenticarse.

No hay que confundir A2A con MCP. **MCP** (*Model Context Protocol*, protocolo de contexto de modelos) conecta un agente con **herramientas y datos**; A2A conecta un agente con **otro agente**, que tiene su propio bucle y su propio juicio.

Y hay una regla que vale para todos los medios: **el protocolo transporta mensajes, no da permisos**. Que la tarjeta de un agente diga «sé emitir reembolsos» no autoriza a nadie a pedirle reembolsos. La autorización sale de un contrato de delegación explícito, y el arnés la verifica igual sea cual sea el medio.

Por eso toda **solicitud delegada** (*delegated request*) lleva más que la consigna:

- la ejecución madre y un **identificador de correlación** (*correlation id*) para seguir el pedido en las trazas;
- la identidad del llamante y una **concesión de delegación** (*delegation grant*): qué puede hacer el agente destino en nombre de quién, y hasta cuándo;
- el plazo, el presupuesto y la profundidad;
- una **clave de idempotencia**, para que reenviar la misma solicitud no duplique el trabajo.

*Diagrama: **El flujo de una solicitud delegada a otro agente.** El agente origen arma la solicitud con su ejecución madre, la correlación, la concesión, el plazo, el presupuesto y la clave de idempotencia. El adaptador de transporte la normaliza; el arnés destino verifica la identidad, vuelve a evaluar los permisos del solicitante con sus propias políticas y busca la clave. Solo entonces corre su bucle. El resultado vuelve con la misma correlación. Abajo, la diferencia entre un agente interno, que recibe la identidad de la persona acotada, y uno externo, que autentica al arnés y no a la persona.* ([ver el diagrama](https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html#13-diagrama-3))

El destino **vuelve a evaluar** los permisos, aunque el origen ya lo haya hecho. Si Ana no puede ver la nómina, el agente de nómina tampoco se la muestra al agente que trabaja para Ana. Y la identidad cruza de dos formas. Un agente **interno** recibe la identidad de la persona, acotada por la concesión: actúa por Ana, con menos que Ana. Un agente **externo**, de otra empresa, no recibe la identidad de Ana: autentica a tu arnés como cliente, con sus propias credenciales, y tu arnés responde por lo que pide.

### Práctica (en el navegador): Lee una tarjeta de agente en la especificación de A2A

Vas a mirar qué anuncia un agente sobre sí mismo en el protocolo A2A y qué no. Abre la [especificación de A2A](https://a2a-protocol.org/latest/specification/) y busca la sección «Agent Discovery: The Agent Card».

1. En «Discovery Mechanisms», anota la dirección conocida (*well-known URI*) donde un servidor publica su tarjeta.
2. Mira el ejemplo de tarjeta y anota sus campos principales: nombre, descripción, interfaces soportadas, capacidades y habilidades (*skills*).
3. Busca cómo declara la tarjeta los esquemas de seguridad: qué tipo de autenticación pide el agente.
4. Busca la parte sobre firmar tarjetas (*Agent Card Signing*) y anota para qué sirve la firma.
5. Para cada campo, pregúntate: ¿esto me dice qué **sabe** hacer el agente, o qué **puedo** pedirle?

**Qué observar:** la tarjeta describe habilidades y cómo conectarse, pero ningún campo dice quién está autorizado a pedir qué en nombre de quién. Eso sigue siendo trabajo de tu arnés y del contrato de delegación. La firma prueba quién publicó la tarjeta, no que sus habilidades sean seguras. La especificación cambia entre versiones; los nombres de las secciones pueden variar.

## Presupuestos heredados y límites de profundidad

El capítulo 10 dejó la regla del dinero: una subtarea recibe una porción de lo que le queda a su madre, y lo que gasta se descuenta. Con subagentes que a su vez delegan, esa regla necesita compañía, porque un árbol de agentes crece rápido. Con tres hijos por agente y tres niveles, ya son 39 agentes; con cinco hijos y cuatro niveles, 780.

> **Imagínalo así.** Es una cadena de mensajes del tipo «reenvía esto a cinco amigos». Cada persona hace algo pequeño y razonable, y en pocas vueltas el mensaje le llegó a medio país. Nadie decidió eso; lo decidió la forma del árbol. Los límites del arnés son la regla que dice «esta cadena se corta en la tercera vuelta».

Los límites que pone el arnés se cuentan **por árbol**, no por agente:

- **Profundidad máxima**: cuántos niveles de delegación puede haber debajo de la ejecución raíz.
- **Hijos por agente y agentes por árbol**: cuántos subagentes puede lanzar cada uno y cuántos en total.
- **Concurrencia**: cuántos corren a la vez, para no saturar al proveedor del modelo ni a las herramientas.
- **Detección de ciclos**: si A delega en B y B intenta delegar de vuelta en A, el arnés lo ve recorriendo la cadena de ejecuciones madre y deniega la invocación, registrándola como ciclo.
- **Parada del árbol**: si el árbol agota su presupuesto o alguien lo cancela, ningún agente del árbol lanza hijos nuevos, y los que corren se detienen en su próxima frontera (capítulo 10).

> **Laboratorio interactivo: El árbol de agentes: profundidad, hijos y ciclos**
>
> Mueve la profundidad y los hijos por agente y mira cómo crecen el árbol, la cantidad de agentes y el costo. Enciende los límites del arnés y mira qué ramas se cortan. Activa el ciclo para ver una delegación que vuelve al agente que la pidió.
>
> Se usa en la página: https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html#13-lab-3

## El agente como directorio: la configuración que se lee de archivos

Con varios agentes, cada uno con sus instrucciones, herramientas, habilidades y reglas, aparece un problema práctico: ¿dónde se define cada agente? Si vive en el código, cambiar una instrucción exige desplegar. La solución que adoptaron muchos arneses es tratar al **agente como directorio** (*agent as a directory*): una carpeta con **ranuras** (*slots*) convencionales, donde cada archivo produce una pieza que el arnés ya conoce.

```
agentes/facturacion/
  agente.json          # modelo, presupuesto, límites (obligatorio)
  instrucciones.md     # el bloque de sistema (obligatorio)
  herramientas/        # contratos de herramientas (capítulo 3)
    reembolso.json
  habilidades/         # procedimientos que se cargan a demanda (capítulo 14)
  politicas/           # reglas del motor de políticas (capítulo 7)
  ganchos/             # código que interviene en el ciclo (capítulo 8)
```

Tres reglas lo hacen seguro. **La ruta es la identidad**: `herramientas/reembolso.json` dentro de `facturacion` se llama `facturacion-reembolso`, sin que el archivo pueda declararse otro nombre. **El markdown es dato y el código necesita confianza**: instrucciones y habilidades en texto se leen siempre; un gancho en código solo se carga si el directorio es de confianza, porque ejecuta en el arnés. Y **el arnés publica un manifiesto** (*manifest*): la lista de todo lo que descubrió, con su ruta y con **diagnósticos** (*diagnostics*) por nivel. Un error en el manifiesto impide activar al agente; una advertencia lo deja correr y queda a la vista.

*Diagrama: **Del directorio al manifiesto.** A la izquierda, la carpeta de un agente con sus ranuras. Al centro, el cargador del arnés: lee cada ranura, convierte la ruta en nombre, deja pasar el markdown y retiene el código si el directorio no es de confianza. A la derecha, el manifiesto que resulta, con cada pieza, su origen y los diagnósticos: una advertencia y un error que impide activar.* ([ver el diagrama](https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html#13-diagrama-4))

Los arneses del mercado usan variantes de esta idea. Claude Code define sus **subagentes** en archivos markdown dentro de `.claude/agents/`, con un encabezado que dice su nombre, su descripción y sus herramientas permitidas. Muchos agentes de código leen un archivo `AGENTS.md` en la raíz del repositorio con instrucciones para el proyecto. Son ejemplos del mercado, no recomendaciones: la idea común es que el agente se configura con archivos que se versionan y se revisan como cualquier otro código.

### Práctica (en la terminal): Arma un directorio de agente y genera su manifiesto

Vas a crear, con un script de Python sin dependencias, una carpeta de agente de ejemplo (solo la primera vez que lo corres) y leerla como lo haría un arnés: nombres desde la ruta, código retenido si no hay confianza y diagnósticos. Necesitas Python 3. Crea un archivo `manifiesto.py` con este contenido:

```
# manifiesto.py: lee un directorio de agente y publica su manifiesto (ejemplo, sin red)
import json
import pathlib
import sys

RANURAS = {"herramientas": ".json", "habilidades": ".md", "politicas": ".json", "ganchos": ".py"}

def crear_ejemplo(raiz):
    (raiz / "herramientas").mkdir(parents=True, exist_ok=True)
    (raiz / "habilidades").mkdir(exist_ok=True)
    (raiz / "ganchos").mkdir(exist_ok=True)
    (raiz / "agente.json").write_text(json.dumps({"modelo": "modelo-medio", "maxTurnos": 12, "maxCostoUSD": 1.5}))
    (raiz / "instrucciones.md").write_text("Atiendes facturación. Nunca reembolsas más de US$ 50 sin aprobación.\n", encoding="utf-8")
    (raiz / "herramientas" / "reembolso.json").write_text(json.dumps({"descripcion": "Emite un reembolso", "riesgo": "alto"}))
    (raiz / "herramientas" / "consulta.json").write_text("{ esto no es JSON")
    (raiz / "habilidades" / "notas-de-credito.md").write_text("# Notas de crédito\nPasos para emitir una nota de crédito.\n", encoding="utf-8")
    (raiz / "ganchos" / "antes_de_cobrar.py").write_text("def gancho(accion):\n    return 'permitir'\n")

def leer(raiz, confiable):
    agente = raiz.name
    piezas, diagnosticos = [], []
    for obligatorio in ("agente.json", "instrucciones.md"):
        if not (raiz / obligatorio).exists():
            diagnosticos.append(("ERROR", "falta-obligatorio", obligatorio))
    for ranura, ext in RANURAS.items():
        for archivo in sorted((raiz / ranura).glob("*")) if (raiz / ranura).is_dir() else []:
            ruta = archivo.relative_to(raiz).as_posix()
            nombre = f"{agente}-{archivo.stem}"          # la ruta es la identidad
            if archivo.suffix != ext:
                diagnosticos.append(("ADVERTENCIA", "extension-inesperada", ruta))
                continue
            if ext == ".py" and not confiable:
                diagnosticos.append(("ADVERTENCIA", "codigo-retenido", ruta))
                continue
            if ext == ".json":
                try:
                    json.loads(archivo.read_text(encoding="utf-8"))
                except ValueError:
                    diagnosticos.append(("ERROR", "json-invalido", ruta))
                    continue
            piezas.append((ranura, nombre, ruta))
    return piezas, diagnosticos

if __name__ == "__main__":
    raiz = pathlib.Path("agentes") / "facturacion"
    if not raiz.exists():                               # solo la primera vez
        crear_ejemplo(raiz)
    confiable = "--confiable" in sys.argv
    piezas, diags = leer(raiz, confiable)
    print(f"Manifiesto de '{raiz.name}' (directorio confiable: {confiable})")
    for ranura, nombre, ruta in piezas:
        print(f"  {ranura:<13} {nombre:<36} <- {ruta}")
    print("Diagnósticos:")
    for nivel, codigo, ruta in diags:
        print(f"  {nivel:<12} {codigo:<22} {ruta}")
    errores = sum(1 for d in diags if d[0] == "ERROR")
    print("Resultado:", "NO se puede activar" if errores else "se puede activar")
```

Después, en la misma carpeta, córrelo dos veces, sin y con confianza:

```
# Windows
python manifiesto.py
python manifiesto.py --confiable

# macOS y Linux
python3 manifiesto.py
python3 manifiesto.py --confiable
```

1. En la primera corrida, mira el nombre de cada pieza: sale de la carpeta del agente y del archivo, no de su contenido.
2. Busca el diagnóstico `codigo-retenido`: el gancho en Python no se cargó porque el directorio no es de confianza. Compara con la segunda corrida.
3. Mira por qué el resultado es «NO se puede activar»: un archivo de herramienta tiene JSON inválido.
4. Abre `agentes/facturacion/herramientas/consulta.json`, escribe `{"descripcion": "Consulta saldo", "riesgo": "bajo"}` y vuelve a correr el script. Cuando termines, puedes borrar la carpeta `agentes`.

**Qué observar:** el arnés no le cree al archivo, le cree a la ruta y a sus reglas: el nombre lo pone la ubicación, el código espera confianza y un error impide activar en vez de dejar al agente a medias. El manifiesto es lo único que el arnés sabe del agente, y por eso se puede revisar antes de ponerlo a trabajar. El resultado es el mismo en cualquier sistema; el script escribe la carpeta `agentes` donde lo corras.

> **Un caso real.** Un equipo armó un sistema de investigación con un orquestador y cinco subagentes para preparar informes de mercado. En las primeras pruebas, los informes salían largos y con huecos: dos subagentes cubrían el mismo competidor y nadie cubría precios. Al leer las trazas vieron que el orquestador mandaba consignas de una línea. Cambiaron el prompt del orquestador para exigir en cada consigna el objetivo, el alcance, el formato de salida y qué no investigar, y limitaron a los subagentes a devolver un resumen con fuentes. La duplicación desapareció y el consumo total de tokens bajó, aunque seguía siendo varias veces el de un solo agente.

Con el orquestador, los subagentes, los traspasos y los límites del árbol, el arnés ya puede repartir una tarea grande sin perder el control de lo que hace cada parte. Falta que los agentes recuerden lo que aprendieron entre una tarea y otra, y que carguen procedimientos solo cuando les hacen falta: eso es el capítulo 14.

La idea de este capítulo: dividir es una herramienta con costo, y el arnés, no el modelo, decide cómo se reparte, qué ve cada parte, qué puede hacer y cuándo se corta el árbol. La pieza que se agrega: **orquestador y subagentes.**

### Pruébate

- **¿Cuáles son las tres buenas razones para dividir una tarea entre varios agentes?**
  Respuesta: Aislar el contexto (cada subagente ve solo su parte), paralelizar partes independientes y separar permisos que no deberían estar juntos.
- **¿Por qué el total de tokens sube al usar subagentes, aunque cada ventana quede más liviana?**
  Respuesta: Porque cada subagente vuelve a leer sus instrucciones, sus herramientas y su consigna, y hace su propio trabajo. Se paga aislamiento y paralelismo con más consumo total.
- **¿Qué diferencia hay entre una delegación y un traspaso?**
  Respuesta: En la delegación el control vuelve al orquestador, que espera el resultado y sigue siendo dueño de la tarea. En el traspaso el control se entrega: el primer agente deja de actuar y la tarea sigue con el otro.
- **¿Qué campo del paquete de traspaso evita que el agente que recibe repita un reembolso?**
  Respuesta: El estado de los efectos, con cada acción marcada como ocurrida, no ocurrida o dudosa y su clave de idempotencia.
- **Si la tarjeta A2A de un agente anuncia que sabe emitir reembolsos, ¿ya se le pueden pedir reembolsos?**
  Respuesta: No. El protocolo transporta mensajes, no da permisos. Hace falta un contrato de delegación explícito, y el arnés destino vuelve a evaluar los permisos del solicitante.
- **¿Cómo detecta el arnés que A delega en B y B intenta delegar de vuelta en A?**
  Respuesta: Recorre la cadena de ejecuciones madre de la invocación; si el agente destino ya aparece en esa cadena, deniega la invocación y la registra como ciclo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es mTLS (TLS mutuo) y por qué se usa para autenticar servicios entre sí, además del usuario?
   Pista: busca «mutual TLS service-to-service authentication».
2. ¿Qué es una cola de mensajes fallidos (*dead letter queue*) y qué se hace con los mensajes que terminan ahí?
3. ¿Qué es JSON-RPC y en qué se diferencia de una API REST?
4. ¿Qué es el patrón *MapReduce* y de qué sistema de procesamiento de datos viene el nombre?
   Pista: busca el artículo de 2004 sobre MapReduce.
5. ¿Qué es la canonicalización de JSON ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)) y por qué hace falta antes de firmar un documento JSON?

### Para saber más

- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) · lectura, en inglés
- [OpenAI Agents SDK: handoffs](https://openai.github.io/openai-agents-python/handoffs/) · documentación, en inglés
- [Especificación del protocolo A2A](https://a2a-protocol.org/latest/specification/) · norma, en inglés
- [Claude Code: subagentes](https://docs.claude.com/en/docs/claude-code/sub-agents) · documentación, en inglés
