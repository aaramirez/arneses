---
titulo: "Un arnés completo, de punta a punta"
curso: "Cómo construir un arnés"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/arneses/16-integracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Un arnés completo, de punta a punta

*Quince capítulos construyeron una pieza cada uno. Este las junta: sigue un pedido real desde que entra por el chat hasta que deja su rastro en el libro de auditoría, lo desvía por cada camino de control, y cierra con el orden para construir las piezas, el salto de un arnés personal a uno de empresa y la forma de cambiarlo sin romper a los agentes que ya están trabajando.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/16-integracion.html.

## El camino feliz: un pedido de la entrada al resultado

El capítulo 1 dibujó un arnés con seis piezas. Quince capítulos después, el arnés tiene más de veinte, cada una con su contrato. Ninguna, por sí sola, demuestra que el conjunto funciona: eso solo se ve siguiendo un pedido real de punta a punta y mirando qué pieza decide en cada momento. Este capítulo no agrega ninguna pieza nueva. Las conecta.

> **Imagínalo así.** Piensa en el recorrido de un paquete en una empresa de envíos. Cada área hace bien su parte: recepción, clasificación, aduana, bodega, reparto. Pero la empresa solo sabe que funciona cuando sigue un paquete concreto de la ventanilla a la puerta del cliente, con el número de seguimiento en cada escaneo, y cuando prueba qué pasa si la dirección está mal, si el camión se descompone o si el destinatario no está. Este capítulo es ese seguimiento.

Este es el mapa completo, con el capítulo que construyó cada pieza:

*Diagrama: **El arnés completo, pieza por pieza.** Arriba, la entrada: el chat seguro y la API, con la identidad verificada y el control de admisión. En el centro, el núcleo: el bucle con su sesión durable, el motor de contexto con la memoria y las habilidades, y la puerta a los modelos que lleva al modelo, fuera del arnés. A la derecha, el camino de cada acción: validadores, políticas, humano en el bucle, credenciales, idempotencia y entorno aislado antes de tocar el mundo. Abajo, lo que atraviesa todo: eventos, libro de auditoría, gobierno de datos, control operativo y el banco de evaluación. Cada recuadro lleva el número de su capítulo.* ([ver el diagrama](https://aaramirez.github.io/arneses/16-integracion.html#16-diagrama-1))

El pedido es el que acompañó al curso: Ana, de atención al cliente, escribe en el chat interno «la cliente 4512 tiene un cobro duplicado de US$ 25 en octubre; reembólsaselo». Síguelo en orden:

1. **Entrada.** El chat envía el pedido a la API del arnés con la sesión de Ana. El arnés verifica su identidad con el proveedor de identidad de la empresa y crea una ejecución con una clave de idempotencia, para que un doble clic no cree dos tareas.
2. **Admisión** (capítulo 7). El control de admisión acepta la tarea: Ana tiene rol de atención, el agente es el de atención, el presupuesto es de US$ 0,50 y 12 turnos.
3. **Sesión** (capítulo 6). Se abre la ejecución con un punto de control inicial; desde aquí, cada paso queda guardado.
4. **Contexto** (capítulos 5 y 14). El motor arma el turno: instrucciones, las herramientas que el registro de capacidades permite a este agente (capítulo 3), la preferencia de Ana por las tablas que guardó la memoria, y los metadatos de las habilidades instaladas.
5. **Modelo** (capítulo 4). La puerta a los modelos llama al modelo configurado, cuenta tokens y costo, y tiene un respaldo listo. El modelo ve la descripción de la habilidad de reembolsos, la carga y propone `consultar_cobros({cliente: "4512"})`.
6. **Validadores y políticas** (capítulos 8 y 7). El esquema es válido; la política dice que leer cobros con el rol de atención se permite.
7. **Credencial** (capítulo 10). El intermediario emite una credencial de solo lectura, de minutos, a nombre de Ana. El modelo nunca la ve.
8. **Herramienta.** El sistema de cobros devuelve dos cargos de US$ 25 del 3 de octubre. El resultado llega con su etiqueta de gobierno, «confidencial» (capítulo 11).
9. **Segunda propuesta.** El modelo propone `reembolsar({cliente: "4512", monto: 25.00})`. La política: un reembolso de hasta US$ 100 con el rol de atención se permite.
10. **Idempotencia** (capítulo 10). La guardia calcula la clave de la acción, la anota «en curso», la herramienta reembolsa y la guardia la marca «completada».
11. **Validación posterior** (capítulo 8). Un validador consulta el sistema: el reembolso existe, es uno y es por US$ 25.
12. **Respuesta.** El modelo responde a Ana con una tabla y el número de reembolso; el validador de respuesta comprueba que no trae datos de otras cuentas, y la respuesta sale por el canal en eventos.
13. **Registro** (capítulo 11). El libro de auditoría tiene la admisión, dos decisiones de política, una credencial y un efecto, encadenados con hashes y con las versiones de cada pieza.

*Diagrama: **El flujo del camino feliz.** Ocho participantes arriba y el tiempo hacia abajo. Las flechas numeradas siguen el pedido de Ana: entra por la API, se admite, el contexto se arma, el modelo propone dos acciones y cada una pasa por validadores y políticas antes de usar una credencial y tocar el sistema de cobros; el reembolso pasa además por la guardia de idempotencia. A la derecha, en cada fase, las entradas que deja en el libro de auditoría.* ([ver el diagrama](https://aaramirez.github.io/arneses/16-integracion.html#16-diagrama-2))

Fíjate en cuántas veces decidió el modelo: dos, al proponer cada acción, y una tercera al redactar. Todo lo demás lo decidió el arnés con reglas fijas. Es la frase del capítulo 1 hecha recorrido.

## Los caminos de control: denegado, aprobación, falla y reanudación

El camino feliz es el que menos enseña. Las piezas de gobierno existen para los otros caminos, los que se desvían del feliz en algún punto y tienen que terminar de forma segura y explicable. Hay cinco que todo arnés debe recorrer bien:

- **Denegado.** Ana pide «manda el historial de pagos de la 4512 a contabilidad@externo-ejemplo.com». El modelo propone `enviar_correo`. La política y el gobierno de datos lo deniegan: datos confidenciales a un dominio externo. La denegación vuelve al modelo como un resultado con error (capítulo 2), el modelo le explica a Ana por qué no y le ofrece la alternativa interna. Nadie tuvo que confiar en que el modelo «se portara bien».
- **Aprobación.** El cobro duplicado es de US$ 300. La política pide aprobación; el servicio de interacción humana crea una solicitud con su tarjeta y su plazo para la supervisora (capítulo 9), y la ejecución queda en una **espera durable**: el proceso se libera y nada queda en memoria (capítulo 6). Si aprueba, la tarea sigue desde el punto de control; si rechaza, el motivo vuelve al modelo; si vence, se aplica lo que diga la solicitud, por ejemplo denegar y avisar.
- **Falla.** El proveedor del modelo responde con errores de límite de tasa: la puerta pasa al respaldo (capítulo 4). Después, la llamada de reembolso vence por tiempo justo cuando la pasarela ya había reembolsado: el reintento lleva la misma clave de idempotencia y la pasarela devuelve el reembolso original. Un solo efecto.
- **Reanudación.** El proceso se cae entre la consulta y el reembolso. Otro proceso toma la ejecución desde el último punto de control: la consulta ya estaba en el diario de pasos y no se repite, y el reembolso pasa por la guardia como siempre.
- **Apagado.** Operación detecta un problema en el sistema de cobros y apaga la herramienta `reembolsar` en todos los agentes (capítulo 10). Antes de ejecutar, el bucle consulta las directivas, encuentra el interruptor y pausa la ejecución con su estado guardado. Ana recibe un aviso; cuando se enciende de nuevo, la tarea sigue.

*Diagrama: **El camino feliz y sus cinco desvíos.** La línea gruesa del centro es el camino feliz, de la entrada al registro. De cada punto donde una pieza puede decir que no, sale un desvío: denegado en las políticas, aprobación en el humano, falla en la puerta y en la herramienta, reanudación en la sesión y apagado en el control operativo. Cada desvío termina en un estado explícito (respondida con motivo, en espera, completada sin doble efecto, pausada) y todos escriben en el libro de auditoría.* ([ver el diagrama](https://aaramirez.github.io/arneses/16-integracion.html#16-diagrama-3))

Los cinco tienen algo en común: **ninguno termina en un estado ambiguo**. La tarea queda completada, denegada con motivo, esperando a alguien con plazo, o pausada con su estado guardado. Y en todos, el libro de auditoría puede contar qué pasó y por qué. Esa es la diferencia entre un agente que funciona y uno gobernable.

Recorre los caminos tú mismo, pieza por pieza.

> **Laboratorio interactivo: El recorrido completo: sigue un pedido por cada pieza y desvíalo por cada camino de control**
>
> Elige un camino y avanza con «Siguiente». En el mapa se enciende la pieza que decide en cada paso, y abajo se acumula lo que queda en el libro de auditoría. En el camino de aprobación, elige qué responde la supervisora. Compara cuántas piezas recorre cada camino y en cuál decide el modelo.
>
> Se usa en la página: https://aaramirez.github.io/arneses/16-integracion.html#16-lab-1

### Práctica (en la terminal): Corre un arnés de juguete de punta a punta

Vas a correr, en Python y sin red, un arnés mínimo con cuatro piezas juntas: políticas, aprobación, guardia de idempotencia y libro de auditoría con hashes encadenados. El «modelo» es un guion fijo de propuestas. Necesitas Python 3. Crea un archivo `arnes.py` con este contenido:

```
# arnes.py: un arnés de juguete de punta a punta (simulado, sin red ni modelos reales)
import hashlib
import json

LIBRO = []                                  # libro de auditoría: solo agregar
GUARDIA = {}                                # guardia de idempotencia: clave -> resultado
COBROS = {"4512": [25.00, 25.00]}           # el «mundo»: cobros de la cliente
REEMBOLSOS = []

def auditar(tipo, **datos):
    anterior = LIBRO[-1]["hash"] if LIBRO else "0" * 8
    entrada = {"n": len(LIBRO) + 1, "tipo": tipo, **datos, "anterior": anterior}
    entrada["hash"] = hashlib.sha256(json.dumps(entrada, sort_keys=True).encode()).hexdigest()[:8]
    LIBRO.append(entrada)

def politica(quien, herramienta, args):
    if herramienta == "consultar_cobros":
        return "permitir"
    if herramienta == "reembolsar":
        return "permitir" if args["monto"] <= 100 else "pedir_aprobacion"
    return "denegar"                        # lo que no está permitido, se deniega

def ejecutar(ejecucion, paso, herramienta, args):
    clave = hashlib.sha256(json.dumps([ejecucion, paso, herramienta, args], sort_keys=True).encode()).hexdigest()[:8]
    if clave in GUARDIA:
        return GUARDIA[clave]                # ya ocurrió: no se repite el efecto
    if herramienta == "consultar_cobros":
        r = f"cobros: {COBROS[args['cliente']]}"
    elif herramienta == "reembolsar":
        REEMBOLSOS.append((args["cliente"], args["monto"]))
        r = f"reembolso #{len(REEMBOLSOS)}"
    GUARDIA[clave] = r
    return r

def correr(ejecucion, quien, propuestas, aprueba=None, reanuda=False):
    """propuestas: lo que «propone el modelo», en orden (aquí, un guion fijo)."""
    if not reanuda:                         # al reanudar, la tarea ya estaba admitida
        auditar("admision", ejecucion=ejecucion, quien=quien, presupuesto_usd=0.50)
    for paso, (herramienta, args) in enumerate(propuestas, start=1):
        decision = politica(quien, herramienta, args)
        if decision == "pedir_aprobacion":
            auditar("aprobacion", ejecucion=ejecucion, paso=paso, por="supervisora",
                    resultado="aprobada" if aprueba else "rechazada")
            decision = "permitir" if aprueba else "denegar"
        auditar("politica", ejecucion=ejecucion, paso=paso, herramienta=herramienta, decision=decision)
        if decision != "permitir":
            print(f"  paso {paso}: {herramienta} {args} -> {decision} (el error vuelve al modelo como dato)")
            continue
        r = ejecutar(ejecucion, paso, herramienta, args)
        auditar("efecto", ejecucion=ejecucion, paso=paso, resultado=r)
        print(f"  paso {paso}: {herramienta} {args} -> {r}")

print("Camino feliz: reembolso de US$ 25")
correr("ej-1", "ana", [("consultar_cobros", {"cliente": "4512"}), ("reembolsar", {"cliente": "4512", "monto": 25.00})])
print("La misma ejecución se cae y se reanuda desde el principio:")
correr("ej-1", "ana", [("consultar_cobros", {"cliente": "4512"}), ("reembolsar", {"cliente": "4512", "monto": 25.00})], reanuda=True)
print("Camino de control: US$ 300, la supervisora rechaza")
correr("ej-2", "ana", [("reembolsar", {"cliente": "4512", "monto": 300.00})], aprueba=False)
print("Camino de control: una herramienta que no está en las reglas")
correr("ej-3", "ana", [("enviar_correo", {"para": "x@externo-ejemplo.com"})])

print(f"\nReembolsos reales: {REEMBOLSOS}")
print("Libro de auditoría:")
for e in LIBRO:
    resto = {k: v for k, v in e.items() if k not in ("n", "tipo", "anterior", "hash")}
    print(f"  {e['n']:>2} {e['tipo']:<10} {resto}  anterior={e['anterior']} hash={e['hash']}")
```

Después, en la misma carpeta:

```
# Windows
python arnes.py

# macOS y Linux
python3 arnes.py
```

1. Mira la línea «Reembolsos reales»: la ejecución `ej-1` corrió dos veces el reembolso y hubo uno solo. Busca en `ejecutar` qué lo impidió.
2. En el libro, sigue la columna `anterior`: cada entrada guarda el hash de la anterior.
3. Cambia `aprueba=False` por `aprueba=True` y vuelve a correrlo: ¿cuántos reembolsos hay ahora y qué entradas nuevas aparecen?
4. Agrega `("enviar_correo", {"para": "x@externo-ejemplo.com"})` a la lista de propuestas de la primera llamada a `correr` y mira que la política lo deniega sin que el resto de la tarea se detenga.

**Qué observar:** el «modelo» solo propone; la política, la aprobación, la guardia y el libro deciden y registran. Cada camino de control termina en un estado explícito y deja su rastro. El resultado no depende de tu sistema: la simulación no usa la red, y los hashes salen iguales en cualquier computadora.

## El chat seguro y la API del arnés

Hasta aquí el arnés se miró por dentro. Pero las personas llegan a él por una interfaz: un chat en el navegador, una aplicación interna, otro sistema que llama a su API. Esa puerta de entrada tiene sus propios riesgos, y un arnés impecable por dentro puede quedar abierto por fuera.

> **Imagínalo así.** Una bóveda de banco puede ser perfecta y el banco igual perder dinero si la ventanilla entrega efectivo a quien muestra una foto del documento de otro. La ventanilla verifica la identidad, no acepta órdenes escritas en un papel suelto y nunca deja ver la pantalla interna. El chat es la ventanilla del arnés.

El patrón más usado es el **BFF** (*backend for frontend*, servidor intermedio para la interfaz): el navegador no habla con la API del arnés directamente, sino con un servidor propio de la interfaz que guarda la sesión del usuario. Sus reglas básicas:

- **La identidad la da el proveedor de identidad**, con un inicio de sesión estándar como **OpenID Connect**. El BFF guarda los tokens del lado del servidor; al navegador solo le da una **cookie de sesión** marcada `HttpOnly` (el código de la página no la puede leer), `Secure` (solo viaja cifrada) y `SameSite`. Nunca un token en el almacenamiento local del navegador.
- **Toda acción que cambia algo** lleva protección contra **CSRF** (*cross-site request forgery*, falsificación de petición entre sitios) y valida el origen.
- **La respuesta del modelo es contenido no confiable.** Puede traer HTML o Markdown armado por una inyección de prompts, así que se sanea antes de mostrarse, con una política de seguridad de contenido estricta, para evitar **XSS** (*cross-site scripting*, código inyectado en la página).
- **Lo que nunca sale**: claves del modelo, argumentos confidenciales de herramientas, el razonamiento interno del modelo, datos de otros usuarios.
- **Las conversaciones se aíslan** por empresa, usuario, agente y conversación. Una conversación de chat no se mezcla con las ejecuciones que disparan los eventos de otros sistemas.

La API del arnés se diseña alrededor de las ejecuciones, no de los mensajes:

| Operación | Qué hace | Detalle que importa |
|---|---|---|
| `POST /ejecuciones` | Crea una ejecución con un pedido | Lleva `Idempotency-Key`: dos envíos iguales crean una sola ejecución |
| `GET /ejecuciones/{id}` | Estado: en curso, esperando, completada, denegada, pausada | Solo para quien tiene derecho sobre esa ejecución |
| `GET /ejecuciones/{id}/eventos` | Eventos en vivo por **SSE** (*server-sent events*) | Al reconectar con `Last-Event-ID` se vuelven a verificar los permisos |
| `POST /solicitudes/{id}/resolucion` | Aprueba, rechaza o corrige una solicitud humana | La identidad sale de la sesión, nunca del cuerpo del pedido |
| `POST /ejecuciones/{id}/cancelacion` | Cancela una ejecución | Cerrar la pestaña **no** cancela: son estados independientes |

La última fila evita un error frecuente: si cerrar el navegador cancelara la tarea, una aprobación de dos días sería imposible. La ejecución vive en el arnés; la conexión del navegador solo la mira.

*Diagrama: **El chat seguro y la API del arnés.** A la izquierda, el navegador: solo tiene una cookie de sesión y recibe eventos. En el medio, el BFF: inicia sesión con el proveedor de identidad, guarda los tokens, valida CSRF y origen, y sanea la salida. A la derecha, la API del arnés con sus recursos (ejecuciones, eventos, solicitudes) y, detrás, el runtime. Las franjas punteadas marcan lo que no cruza hacia la izquierda: tokens, claves, razonamiento interno y datos de otros usuarios.* ([ver el diagrama](https://aaramirez.github.io/arneses/16-integracion.html#16-diagrama-4))

### Práctica (en la terminal): Mira los encabezados de seguridad de una aplicación web real

Vas a pedir solo los encabezados de dos sitios públicos, sin iniciar sesión ni enviar nada, y buscar las defensas de esta sección. En Windows se usa `curl.exe` para no llamar al comando de PowerShell que tiene el mismo nombre.

```
# Windows
curl.exe -sI https://github.com
curl.exe -sI https://developer.mozilla.org/es/

# macOS y Linux
curl -sI https://github.com
curl -sI https://developer.mozilla.org/es/
```

1. En la respuesta de GitHub, busca `Set-Cookie` y anota qué atributos lleva cada cookie: `HttpOnly`, `Secure`, `SameSite`.
2. Busca `Strict-Transport-Security`: obliga al navegador a usar siempre HTTPS con ese sitio. Anota cuánto dura (`max-age`, en segundos).
3. Busca `Content-Security-Policy` y mira la primera directiva, `default-src`: ¿desde dónde permite cargar contenido por defecto?
4. Busca `X-Frame-Options` y compara los dos sitios.

**Qué observar:** las defensas de un chat seguro no son secretas ni exóticas: son encabezados que cualquier sitio serio envía y que puedes leer desde la terminal. Una cookie de sesión con `HttpOnly` y `Secure`, HTTPS obligatorio y una política de contenido restrictiva son la base del BFF. Los valores exactos cambian con el tiempo y entre sitios.

## El orden para construir las piezas

Con todas las piezas a la vista, la pregunta práctica es por dónde empezar. No todo a la vez, y no en cualquier orden: muchas piezas dependen de otras. Las aprobaciones necesitan esperas durables; la idempotencia necesita pasos durables; las políticas necesitan saber en nombre de quién actúa el agente; la auditoría necesita eventos con identidad. Construir en desorden obliga a rehacer.

Un orden que funciona, en cuatro hitos, cada uno con un agente que ya sirve para algo:

1. **Un agente de solo lectura.** El bucle con límites (capítulo 2), herramientas con contrato que solo leen (3), la puerta a los modelos (4), el motor de contexto (5) y la sesión con eventos (6). Y desde el primer día, **un banco de evaluación pequeño** (15): veinte tareas escritas a mano. Sin efectos en el mundo, el riesgo es bajo y ya hay valor: consultar, resumir, explicar.
2. **Acciones con control.** Identidad y políticas (7), validadores a los dos lados (8), credenciales con alcance mínimo (10) y el libro de auditoría (11). Recién aquí entran las herramientas que escriben, y todas empiezan pidiendo aprobación.
3. **Producción.** Aprobaciones con plazo (9), esperas y pasos durables (6), idempotencia y entorno aislado (10), gobierno de datos y observabilidad por audiencia (11), control operativo (10) y el banco completo en integración continua, con negativas y caos (15). Las aprobaciones se van relajando a medida que el banco demuestra que una acción es segura.
4. **Patrones**, solo si hacen falta. Plan y ejecutor (12) cuando las tareas son largas; orquestador y subagentes (13) cuando un solo contexto no alcanza; memoria a largo plazo y habilidades (14) cuando el agente repite errores o los procedimientos no caben en las instrucciones.

*Diagrama: **El orden de construcción en cuatro hitos.** De izquierda a derecha, cada columna es un hito con las piezas que agrega y el número de su capítulo; abajo, lo que el agente ya puede hacer al terminarlo. Las flechas punteadas marcan dependencias que obligan al orden: las aprobaciones necesitan políticas y esperas durables, la idempotencia necesita pasos durables y la auditoría necesita eventos. El banco de evaluación corre bajo los cuatro hitos, desde el primero.* ([ver el diagrama](https://aaramirez.github.io/arneses/16-integracion.html#16-diagrama-5))

Dos ideas de este orden van contra la intuición. La primera: la evaluación no va al final, va al principio, porque cada pieza nueva se tiene que medir contra la anterior. La segunda: los patrones multiagente van al final, y a veces nunca. Un buen agente simple, con buenas herramientas, buen contexto y buenas reglas, resuelve más que tres agentes mal gobernados. Es el último principio de la constitución del capítulo 1.

Prueba qué riesgos cubre cada combinación de piezas.

> **Laboratorio interactivo: Arma tu arnés: elige las piezas y mira qué riesgos quedan cubiertos y cuáles no**
>
> Enciende y apaga piezas, o empieza por uno de los tres perfiles. Cada riesgo queda cubierto, parcial o expuesto según las piezas que lo controlan. Mira también los avisos de dependencias: una pieza sin la que necesita no protege de verdad. Busca el conjunto más chico que cubre los riesgos de un agente que reembolsa dinero.
>
> Un riesgo está cubierto si están todas las piezas que lo controlan, parcial si están algunas y expuesto si no hay ninguna. Es un modelo simplificado: en un arnés real cada pieza también tiene que estar bien configurada y medida.
>
> Se usa en la página: https://aaramirez.github.io/arneses/16-integracion.html#16-lab-2

## Del arnés personal al arnés de empresa

Muchos de los ejemplos del curso vinieron de agentes de código que corren en la computadora de una persona. Son arneses completos, pero hechos para otro mundo. Pasar de un arnés personal a uno de empresa cambia casi todas las respuestas, aunque las piezas sean las mismas:

| Pregunta | Arnés personal | Arnés de empresa |
|---|---|---|
| ¿Quién pide? | Una persona, la dueña de la máquina | Muchas personas, roles, otros sistemas y eventos |
| ¿Quién autoriza? | La misma persona, en una ventana de permiso | Políticas centrales, con aprobaciones por rol |
| ¿Con qué identidad actúa? | La de la persona, con sus propias claves | La de quien pide, con credenciales emitidas por tarea |
| ¿Dónde corre? | En su computadora, con un entorno aislado local | En servidores, con aislamiento por tarea y por empresa |
| ¿Cuánto dura una tarea? | Minutos, con la persona mirando | De segundos a días, sin nadie mirando |
| ¿Qué se registra? | La sesión, para retomarla | Auditoría inalterable, retención y observabilidad por audiencia |
| ¿Quién lo frena? | La persona, con una tecla | Operación, con interruptores por agente y herramienta |
| ¿Cómo se cambia? | Actualizando la herramienta | Con banco de evaluación, salida gradual y vuelta atrás |

La diferencia de fondo es **quién está mirando**. En el arnés personal, la persona ve cada paso y su atención es el último control. En el de empresa nadie mira cada ejecución, y cada control que la persona hacía con los ojos tiene que existir como pieza.

> **Un caso real.** Un equipo de una empresa de servicios empezó con un agente de código configurado por cada desarrollador en su computadora, con permisos amplios porque «cada uno mira lo que hace». Cuando quisieron usar el mismo agente para atender pedidos del área de operaciones, sin un desarrollador al lado, descubrieron que les faltaba casi todo: identidad por pedido, políticas centrales, auditoría y una forma de apagarlo. Tardaron más en agregar esas piezas que en construir el agente. Lo que más les sirvió fue haber guardado desde el principio las sesiones de los desarrolladores: con ellas armaron las primeras tareas del banco.

Construir y mejorar un arnés de empresa es trabajo de ingeniería; usar agentes ya hechos como persona, con buen criterio, está en el curso [Agentes personales](https://aaramirez.github.io/agentes-personales/temario.html). Y la operación de los servicios que lo sostienen, con despliegues, monitoreo y alertas, está en [DevOps](https://aaramirez.github.io/devops/temario.html).

## Cómo evoluciona el runtime sin romper a los agentes

Un arnés en producción nunca está quieto: cambian el modelo, las reglas, los esquemas de las herramientas, el formato en que se guardan las sesiones. Y mientras cambia, hay ejecuciones en curso. Una aprobación que se pidió el martes con la política vieja se responde el jueves, después de un despliegue. ¿Con qué regla se retoma?

> **Imagínalo así.** En un torneo de ajedrez, si la federación cambia una regla, las partidas que ya empezaron terminan con la regla vieja. La nueva vale desde la próxima partida. Nadie cambia las reglas de una partida a mitad del juego, porque ninguno de los dos jugadores aceptó jugar así.

La regla que ordena esto se llama **migrar solo en una frontera inactiva** (*idle boundary*): una sesión pasa a la versión nueva del arnés únicamente cuando no tiene **trabajo vivo**, es decir, ninguna espera pendiente, ningún paso empezado sin terminar y ninguna invocación a otro agente en curso. Mientras tenga trabajo vivo, sigue con las versiones con que empezó. Para que eso sea posible, se cumplen cuatro condiciones:

- **La sesión guarda su versión.** Además de la ejecución, cada sesión registra con qué versión de las instrucciones, la política, el modelo, cada herramienta y el formato de sesión está corriendo. Es la misma fijación de versiones que usa el libro de auditoría.
- **Las herramientas y conexiones tienen versión fija por sesión.** Si un servidor MCP publica un esquema nuevo, las sesiones abiertas siguen viendo el anterior hasta su próxima frontera inactiva. Nadie ve cambiar un esquema en mitad de una llamada.
- **El formato de sesión se migra con un migrador explícito.** Una sesión guardada en un formato viejo no se «adivina»: se transforma con una función conocida, y una sesión sin versión no se supone de la primera.
- **El cambio de modelo entre turnos se registra.** No es una migración, pero queda en la sesión y en la auditoría.

Sobre eso se apoya la forma de desplegar que ya mostró el capítulo 15: el cambio pasa el banco, sale primero a una **fracción del tráfico** (un **despliegue canario**, *canary release*), se compara con la versión anterior en producción y, si algo empeora, se vuelve atrás. Las versiones viejas de herramientas se marcan como obsoletas con fecha de retiro, y se retiran recién cuando ninguna sesión las usa.

> **En la práctica.** Cuando se versionan los contratos de un arnés, conviene distinguir dos clases de cambio. Un cambio **compatible** agrega algo opcional, como un campo nuevo en el resultado de una herramienta, y no rompe a nadie. Uno **incompatible** quita o renombra algo, y obliga a una versión nueva que convive con la anterior hasta que la última sesión que la usa termina. Muchos equipos lo expresan en el número de versión, y lo comprueban con pruebas de contrato en el banco de evaluación.

## Lo que se lleva el curso

El curso empezó con una frase: el modelo propone, el arnés dispone. Dieciséis capítulos después, esa frase tiene piezas con nombre y contrato:

- El **bucle** con límites explícitos, las **herramientas** con contrato, la **puerta** a los modelos y el **motor de contexto** hacen trabajar al agente.
- La **sesión durable** y los **eventos** hacen que el trabajo sobreviva a caídas y esperas largas.
- Las **políticas**, los **validadores**, el **humano en el bucle**, las **credenciales**, la **idempotencia** y el **aislamiento** deciden qué se ejecuta, con qué permiso y una sola vez.
- La **auditoría**, el **gobierno de datos** y la **observabilidad** hacen que todo se pueda explicar después.
- El **plan**, los **subagentes**, la **memoria** y las **habilidades** organizan el trabajo cuando una tarea no cabe en un bucle.
- La **evaluación** permite cambiarlo todo sin miedo, y el **orden de construcción** permite llegar ahí sin rehacer.

Ninguna pieza vale sola. Un arnés gobernable es el resultado de juntarlas en el orden correcto, medirlas siempre contra la versión anterior y no dejar nunca una decisión que importa en manos del texto que lee el modelo.

**Un arnés gobernable, pieza por pieza.**

### Pruébate

- **En el camino feliz del reembolso de US$ 25, ¿cuántas veces decide el modelo y qué decide?**
  Respuesta: Tres: propone la consulta de cobros, propone el reembolso y redacta la respuesta. Todo lo demás (identidad, admisión, permisos, credencial, idempotencia, validaciones, registro) lo decide el arnés con reglas fijas.
- **¿Qué tienen en común los cinco caminos de control?**
  Respuesta: Ninguno termina en un estado ambiguo: la tarea queda completada, denegada con motivo, esperando con plazo o pausada con su estado guardado, y todos dejan su rastro en el libro de auditoría.
- **¿Por qué cerrar la pestaña del chat no debe cancelar la ejecución?**
  Respuesta: Porque la ejecución vive en el arnés y la conexión solo la mira. Si cerrar cancelara, ninguna tarea con una aprobación de horas o días podría terminar. Cancelar es una operación aparte.
- **¿Por qué el banco de evaluación se construye en el primer hito y no al final?**
  Respuesta: Porque cada pieza que se agrega después se tiene que medir contra la versión anterior; sin banco desde el principio, no hay línea base contra la cual comparar.
- **¿Qué es una frontera inactiva y por qué importa al desplegar una versión nueva?**
  Respuesta: Es el momento en que una sesión no tiene trabajo vivo: ninguna espera pendiente, ningún paso empezado, ninguna invocación en curso. Solo ahí migra a la versión nueva; antes sigue con las versiones con que empezó, para no retomar una espera vieja con reglas nuevas.
- **¿Qué cambia de fondo entre un arnés personal y uno de empresa?**
  Respuesta: Quién está mirando. En el personal, la persona ve cada paso y su atención es el último control; en el de empresa nadie mira cada ejecución, así que cada control tiene que existir como pieza: identidad, políticas, auditoría, apagado y evaluación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué validan los parámetros `state` y `nonce` en un inicio de sesión con OpenID Connect y qué ataque evita cada uno?
   Pista: busca «OIDC state nonce difference».
2. ¿Qué diferencia hay entre los valores `Lax` y `Strict` del atributo `SameSite` de una cookie, y qué tiene que ver con CSRF?
3. ¿Cómo frena una política de seguridad de contenido (CSP) un ataque de XSS, y qué son los *nonces* de script?
   Pista: busca «Content Security Policy strict CSP nonce».
4. ¿En qué se diferencia un despliegue azul-verde (*blue-green*) de un despliegue canario?
5. ¿Qué es el versionado semántico y qué significa cada uno de los tres números de una versión como 2.4.1?
   Pista: mira semver.org.
6. ¿Qué es el patrón de la «higuera estranguladora» (*strangler fig*) para reemplazar un sistema viejo por partes?

### Para saber más

- [OWASP Top 10 para aplicaciones con modelos de lenguaje](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · referencia, en inglés
- [MDN: eventos enviados por el servidor](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) · documentación, en inglés
- [OWASP: prevención de CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) · guía, en inglés
- [Canary release](https://martinfowler.com/bliki/CanaryRelease.html) · lectura, en inglés
