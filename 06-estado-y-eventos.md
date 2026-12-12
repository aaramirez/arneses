---
titulo: "Sesiones, eventos y ejecución durable"
curso: "Cómo construir un arnés"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/arneses/06-estado-y-eventos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sesiones, eventos y ejecución durable

*Un agente que trabaja durante horas, o que espera dos días a que alguien apruebe un pago, no puede vivir solo en la memoria de un proceso. Este capítulo le da al arnés un estado que sobrevive a las caídas, un bus de eventos para que todos se enteren de lo que pasa, y la forma de reanudar una tarea sin repetir lo que ya hizo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/06-estado-y-eventos.html.

## El gestor de sesiones: qué se guarda de cada turno

Hasta aquí, el arnés del curso guarda todo en variables: la historia, el presupuesto gastado, el turno en que va. Funciona en una demostración. En producción, el proceso que corre al agente se reinicia por una actualización, el servidor se cae o la tarea tiene que esperar a una persona que contesta mañana. Si el estado vive solo en memoria, todo eso significa empezar de cero.

La pieza que resuelve esto es el **gestor de sesiones** (*session manager*). Responde una pregunta: ¿qué historia de ejecución se guarda y desde dónde se puede reconstruir? Para contestarla separa dos cosas que suelen mezclarse:

- La **ejecución** (*run*): una corrida del bucle para un pedido, con su estado operativo (en curso, esperando, terminada). Le pertenece al bucle.
- La **sesión** (*session*): la historia continua de un agente con una persona o un canal, que puede abarcar muchas ejecuciones a lo largo de días. Le pertenece al gestor de sesiones.

> **Imagínalo así.** Piensa en un expediente de un trámite en una oficina pública. Cada visita del ciudadano es una ejecución: llega, presenta un papel, se le pide otro, se va. El expediente es la sesión: guarda todo lo que pasó en cada visita, y cualquier funcionario, aunque no sea el de la primera vez, puede abrirlo y seguir exactamente desde donde quedó. Si el funcionario se enferma, el trámite no vuelve a empezar.

De cada turno se guarda lo necesario para **reconstruir** la sesión sin ningún proceso vivo: los mensajes con sus bloques, las llamadas a herramientas con sus argumentos, los resultados, las decisiones de política, el uso del presupuesto y un **punto de control** (*checkpoint*), una foto inmutable del estado del agente en ese momento. Inmutable quiere decir que no se corrige: si algo cambia, se escribe un punto de control nuevo. El capítulo 5 ya usó estos puntos para bifurcar sesiones; aquí son la base para reanudarlas.

```
interface PuntoDeControl {
  id: string;
  ejecucion: string;        // a qué corrida pertenece
  turno: number;
  historia: Mensaje[];      // o una referencia a donde está guardada
  presupuestoUsado: { turnos: number; tokens: number; costoUSD: number };
  creado: string;           // fecha y hora
}

interface Sesion {
  id: string;
  ejecuciones: string[];    // en orden
  ultimoPunto: PuntoDeControl;
  puntoPadre?: string;      // si nació de una bifurcación
}
```

Dónde se guarda es una decisión de infraestructura: una base de datos relacional como PostgreSQL o SQLite, un almacén de documentos, archivos. Los agentes de código suelen guardar cada sesión como un archivo de líneas JSON (*JSON Lines*, un objeto JSON por línea) en la carpeta del usuario, y por eso pueden retomar una conversación de ayer. Lo que no se negocia es la regla: **la sesión se puede reconstruir solo desde lo guardado**.

## El bus de eventos: lo que pasa en el arnés, publicado para quien lo necesite

Cada pieza del arnés hace cosas que a otros les interesan. La interfaz quiere mostrar que el agente está corriendo una prueba. Auditoría quiere cada decisión de política. Finanzas quiere el costo de cada llamada al modelo. Operación quiere una alerta si una ejecución falla tres veces. Si cada pieza llamara directamente a cada interesado, el bucle terminaría sabiendo de pantallas, de contabilidad y de alertas.

La solución es un **bus de eventos** (*event bus*): cada pieza **publica** (*publish*) un evento cuando pasa algo, y quien quiera **se suscribe** (*subscribe*) a los que le interesan, con un filtro. El bus no decide nada; solo reparte. A ese patrón se le llama **publicación y suscripción** (*publish/subscribe*, o *pub/sub*).

*Diagrama: **El gestor de sesiones y el bus de eventos dentro del arnés.** Arriba, las piezas que producen eventos: bucle, contexto, políticas, herramientas, humano. Todas publican en el bus, la franja central, y el gestor de sesiones guarda lo que hace falta para reconstruir. Abajo, los consumidores desacoplados, cada uno con su filtro: la interfaz, la auditoría, los costos, las alertas y las evaluaciones. Ninguno de ellos puede cambiar lo que pasó: solo lo observan.* ([ver el diagrama](https://aaramirez.github.io/arneses/06-estado-y-eventos.html#06-diagrama-1))

Un evento es un registro con forma fija. Un sobre mínimo lleva el tipo, el momento, la ejecución y la sesión a la que pertenece, un **identificador de traza** (*trace id*) para seguir un pedido a través de todas las piezas, y los datos propios del tipo. Muchos sistemas usan la especificación abierta **CloudEvents** (https://cloudevents.io) para ese sobre, y llevan los eventos a una plataforma de transmisión como Apache Kafka cuando hay muchos consumidores o hace falta guardar la secuencia.

```
interface EventoDelArnes {
  tipo: "ejecucion.iniciada" | "modelo.respondio" | "politica.evaluada"
      | "herramienta.completada" | "paso.comprometido" | "ejecucion.estacionada"
      | "ejecucion.reanudada" | "ejecucion.terminada";
  momento: string;
  ejecucion: string;
  sesion: string;
  traza: string;
  datos: Record<string, unknown>;
}
```

Una regla separa a los eventos de los ganchos del capítulo 8: **los eventos observan; los ganchos intervienen**. Un suscriptor del bus no puede frenar una acción ni cambiar un argumento; si se cae, el agente sigue. Lo que necesita detener algo va en las políticas o en los validadores, que están en el camino de la acción.

> **Laboratorio interactivo: El bus de eventos: quién se entera de qué**
>
> Dispara eventos de una ejecución con los botones y mira a qué suscriptores les llegan según su filtro. Cambia el filtro de un suscriptor y vuelve a disparar. Al final, apaga la auditoría y mira qué se perdería.
>
> Se usa en la página: https://aaramirez.github.io/arneses/06-estado-y-eventos.html#06-lab-1

## Pasos durables: reanudar donde se quedó

Guardar la sesión al final de cada turno no alcanza. Imagina un turno que hace esto: el modelo propone `crear_reembolso`, el arnés lo ejecuta, el sistema de pagos lo procesa y, justo antes de guardar el resultado, el proceso se cae. Al reanudar, el arnés solo sabe lo que guardó, y lo último guardado es «el modelo va a proponer algo». Repite el turno, el modelo vuelve a proponer el reembolso y la cliente recibe dos.

La **ejecución durable** (*durable execution*) resuelve esto con una regla simple: **escribir antes del efecto** (*write-ahead*). Cada hecho del paso se guarda en un **diario** (*journal*) antes de dar el paso siguiente: la respuesta del modelo se guarda antes de gobernar la propuesta, y la llamada a herramienta se registra **antes** de ejecutarla. Así el diario distingue dos situaciones que sin él son idénticas:

- hay una respuesta con una propuesta, pero ninguna llamada registrada: **ningún efecto empezó**, y es seguro volver a gobernar la propuesta;
- hay una llamada registrada sin resultado: **el efecto pudo haber empezado**, y repetirlo a ciegas es peligroso.

Un paso cuya respuesta y cuyo resultado ya están guardados queda **comprometido** (*committed*) y nunca se vuelve a ejecutar: al reanudar, su resultado se lee del diario.

> **Imagínalo así.** Es la bitácora de una cirugía. La enfermera anota «se administra anestesia» antes de administrarla, y «anestesia administrada a las 10:42» después. Si hay un cambio de turno en medio, el equipo nuevo no adivina: si la primera anotación está y la segunda no, saben que tienen que comprobar al paciente antes de volver a administrar nada.

*Diagrama: **Un paso durable, con sus puntos de caída.** El tiempo corre hacia abajo. Fíjate en el orden: cada flecha hacia el diario ocurre antes de la flecha siguiente hacia afuera. Los rayos marcan dónde se puede caer el proceso, y la columna de la derecha dice qué hace la recuperación en cada caso: repetir la llamada al modelo, volver a gobernar la propuesta, resolver un efecto dudoso o leer el resultado ya comprometido.* ([ver el diagrama](https://aaramirez.github.io/arneses/06-estado-y-eventos.html#06-diagrama-2))

El caso difícil es el del medio: una llamada registrada sin resultado. El arnés no sabe si el reembolso se hizo. Aquí entra la **política de repetición** (*replay policy*) que cada herramienta declara en su contrato:

- **segura** (*safe*): repetir no hace daño, como una lectura, o una escritura que el sistema externo deduplica con una **clave de idempotencia** (*idempotency key*), un identificador que hace que dos pedidos iguales produzcan un solo efecto;
- **nunca** (*never*): no se repite; el arnés le informa al modelo que el resultado es **desconocido** y que hay que verificarlo, por ejemplo consultando el estado del reembolso antes de decidir.

Si una herramienta no declara política, vale «nunca». Es conservador, a veces se pregunta lo que se podría haber repetido, pero nunca duplica un efecto. La guardia de idempotencia completa está en el capítulo 10.

> **Laboratorio interactivo: Tumba el proceso en el paso 4 y mira cómo el arnés reanuda sin repetir lo hecho**
>
> Elige en qué paso y en qué momento se cae el proceso, y si el arnés usa diario durable. Toca «Correr» y mira el diario, la recuperación de cada paso y cuántos reembolsos recibe la cliente. Prueba la caída justo después de registrar la llamada, con la política de repetición en «nunca» y en «segura».
>
> Se usa en la página: https://aaramirez.github.io/arneses/06-estado-y-eventos.html#06-lab-2

En el mercado, la ejecución durable es una categoría de herramientas con nombre propio. Motores de flujos como Temporal (https://docs.temporal.io/workflows), Restate o DBOS guardan cada paso y reanudan desde el último comprometido; LangGraph guarda un punto de control por paso con sus **checkpointers**; varios SDK de agentes ofrecen integraciones con estos motores para que el bucle del agente sea durable sin escribir el diario a mano. El arnés del curso escribe el suyo, para entender lo que esas herramientas hacen por dentro.

### Práctica (en la terminal): Un diario durable en 40 líneas

Vas a correr un programa de Python que simula una tarea de 6 pasos con un diario en un archivo JSON. Lo interrumpes a la mitad, lo vuelves a correr y miras qué repite. Necesitas Python 3; no instala nada ni usa la red. Guarda el código como `durable.py` en una carpeta vacía.

```
import json, os, sys, time

DIARIO = "diario.json"
PASOS = ["leer pedido", "consultar cobros", "calcular monto",
         "crear reembolso", "enviar correo", "cerrar ticket"]
EFECTOS = {"crear reembolso", "enviar correo"}

diario = json.load(open(DIARIO)) if os.path.exists(DIARIO) else {}

def guardar():
    with open(DIARIO, "w") as f:
        json.dump(diario, f, indent=1)

for i, paso in enumerate(PASOS, 1):
    clave = str(i)
    estado = diario.get(clave, {}).get("estado")
    if estado == "comprometido":
        print(f"{i}. {paso}: ya estaba hecho, se lee del diario")
        continue
    if estado == "iniciado" and paso in EFECTOS:
        print(f"{i}. {paso}: resultado DESCONOCIDO, verificar antes de repetir")
        sys.exit(1)
    diario[clave] = {"paso": paso, "estado": "iniciado"}
    guardar()  # escribir antes del efecto
    print(f"{i}. {paso}: ejecutando...", flush=True)
    time.sleep(2)
    diario[clave]["estado"] = "comprometido"
    guardar()
print("Tarea terminada")
```

```
# Windows
python durable.py
type diario.json
del diario.json

# macOS y Linux
python3 durable.py
cat diario.json
rm diario.json
```

1. Corre el programa y, cuando diga `4. crear reembolso: ejecutando...`, interrúmpelo con Ctrl+C.
2. Mira el diario: los pasos 1 a 3 están comprometidos y el 4, iniciado.
3. Corre el programa otra vez: los pasos 1 a 3 se leen del diario y el 4 se detiene como resultado desconocido.
4. Borra el diario y repite, pero interrumpe durante el paso 3, `calcular monto`, que no tiene efectos externos: al volver a correr, ese paso se repite sin problema.

**Qué observar:** el programa nunca repite un paso comprometido, y distingue un paso sin efectos, que repite tranquilo, de uno con efectos, que no repite a ciegas. Es la misma lógica del laboratorio, sin la parte de preguntarle al sistema externo qué pasó.

## Esperas durables: horas o días hasta una aprobación

Un agente que pide aprobación para un pago de 4.800 dólares puede esperar diez minutos o dos días, según la agenda de quien aprueba. Si la espera vive en un proceso que se queda bloqueado, ese proceso ocupa memoria y una conexión todo ese tiempo, y una actualización del servidor la mata. La solución es la **espera estacionada** (*parked wait*): la ejecución se detiene de forma durable, el proceso termina y lo único que queda es un registro.

> **Imagínalo así.** Es el número de un turno en una oficina que te dice «vuelva el jueves». No te quedas parado en la ventanilla tres días. Te vas con un papel que dice qué trámite es y qué falta. El jueves, cualquier ventanilla abre tu expediente con ese número y sigue. Esperar tres días cuesta lo mismo que esperar tres minutos: un papel.

El registro de una espera dice qué ejecución está detenida, de qué tipo es la espera (una aprobación, una pregunta, una autorización de acceso o un límite de presupuesto), quién la pidió, **quién puede responder** y hasta cuándo. La regla de quién responde es parte del contrato, no se infiere: puede ser la misma persona que pidió la tarea, cualquier persona verificada de la misma empresa o un aprobador designado, por ejemplo la responsable de pagos. Si la respuesta llega de alguien que no cumple la regla, se rechaza y queda un evento.

*Diagrama: **El ciclo de vida de una ejecución.** Los recuadros son estados y las flechas, las transiciones con lo que las provoca. Desde «En curso», una aprobación o una pregunta llevan a «Esperando a una persona»; una autorización de acceso o un presupuesto agotado llevan a «Pausada». En los dos casos el proceso puede terminar: el estado vive en el registro. Una respuesta válida vuelve a «En curso»; si vence el plazo, la ejecución termina como «Vencida». Los estados de abajo son finales.* ([ver el diagrama](https://aaramirez.github.io/arneses/06-estado-y-eventos.html#06-diagrama-3))

Cuando llega una respuesta válida, el arnés **reanuda**: reconstruye la sesión desde el último punto de control, agrega la respuesta como resultado del paso que esperaba y sigue el bucle. El modelo no nota que pasaron dos días, salvo que el arnés se lo diga, y conviene decírselo: los precios, el saldo o el estado del cliente pudieron cambiar mientras tanto.

> **Laboratorio interactivo: Una espera de aprobación de dos días, comprimida en un minuto**
>
> Elige quién responde, a qué hora y la regla de quién puede responder, y toca «Reproducir». El reloj corre 48 horas en unos segundos. Mira el estado de la ejecución, el registro de la espera y lo que cuesta esperar con un proceso vivo frente a un registro estacionado.
>
> Se usa en la página: https://aaramirez.github.io/arneses/06-estado-y-eventos.html#06-lab-3

## Canales de continuación: retomar la tarea desde otro canal

Las tareas no siempre empiezan y terminan en el mismo lugar. Un agente de soporte recibe un pedido por chat, pide una aprobación por correo, y la persona responde desde la aplicación de mensajería del equipo. O un agente que revisa código continúa una conversación cada vez que alguien comenta en la misma solicitud de cambios. El arnés necesita saber que un mensaje nuevo **continúa** una sesión existente y no empieza otra.

La herramienta es la **dirección de continuación** (*continuation address*): el par «canal + conversación» que identifica una conversación externa, como «chat del equipo, hilo 1718» o «repositorio, solicitud 42». Hace falta el canal porque el número 42 puede existir en dos lugares sin ser la misma conversación. Cuando llega un estímulo:

- si su dirección tiene una sesión dueña, **continúa** esa sesión;
- si nadie la tiene, **activa** una sesión nueva y la reclama;
- si el canal no declara dirección, cada estímulo activa una sesión propia.

Cada dirección tiene **a lo sumo una sesión dueña a la vez**. Sin esa regla, dos mensajes rápidos en el mismo hilo podrían abrir dos sesiones que trabajan en paralelo sobre lo mismo. Y continuar no salta la identidad: que un mensaje llegue al hilo correcto no le da derecho a continuar la sesión de otra persona; eso lo decide la regla de propiedad de sesión del capítulo 7.

*Diagrama: **Continuar o activar.** A la izquierda, tres estímulos que llegan por canales distintos. El adaptador de entrada verifica la identidad y extrae la dirección; la tabla de direcciones, al centro, dice qué sesión es dueña de cada una. El primer estímulo continúa la sesión S-17, el segundo activa una sesión nueva y reclama su dirección, y el tercero, sin dirección, activa una sesión propia.* ([ver el diagrama](https://aaramirez.github.io/arneses/06-estado-y-eventos.html#06-diagrama-4))

## Repetir una ejecución (*replay*) y su política

Con el diario y los eventos guardados aparece una capacidad muy útil: **repetir** (*replay*) una ejecución. Pero la palabra se usa para tres cosas distintas, y conviene no mezclarlas:

1. **Reanudar** después de una caída. Los pasos comprometidos se leen del diario, no se vuelven a ejecutar. Es lo que hace la recuperación de este capítulo.
2. **Reproducir para depurar.** Se vuelve a recorrer una ejecución pasada con las respuestas del modelo y los resultados de herramientas **grabados**, sin llamar a nada real, para ver paso a paso qué vio el modelo y qué decidió el arnés. Es la base de la auditoría del capítulo 11.
3. **Volver a correr con cambios.** Se toma el mismo pedido y se corre de nuevo con otro modelo, otra regla u otra herramienta, para comparar. Es la base de la evaluación del capítulo 15.

Las tres comparten una regla: **ningún efecto real se repite sin permiso explícito**. En la reproducción para depurar, las herramientas con efectos se reemplazan por sus resultados grabados; en la reejecución con cambios, corren en un entorno de prueba o contra dobles. La política de repetición de cada herramienta, «segura» o «nunca», es la que el arnés consulta antes de tocar algo real.

> **Un caso real.** Un equipo que operaba un agente de facturación tenía un procedimiento para los fallos: «reiniciar la tarea». Funcionó hasta que un fallo de red cortó la conexión con el sistema de cobros justo después de emitir una nota de crédito, y el reinicio la emitió de nuevo. La corrección no fue un prompt más cuidadoso. Pasaron a registrar cada llamada antes de ejecutarla, declararon «nunca» como política de repetición de las herramientas de cobro y agregaron una consulta de estado para resolver los casos dudosos. Las reanudaciones dejaron de duplicar efectos, y la reproducción con resultados grabados les permitió investigar los fallos sin tocar el sistema de cobros.

El estado guardado, los eventos publicados y los pasos que no se repiten convierten a un agente frágil en uno que se puede operar: se cae, se reinicia, espera días y sigue donde estaba.

**Ejecución durable: cada paso queda registrado y se puede reanudar.**

### Pruébate

- **¿Qué diferencia hay entre una ejecución y una sesión?**
  Respuesta: Una ejecución es una corrida del bucle para un pedido, con su estado operativo; una sesión es la historia continua de un agente con una persona o un canal, que puede abarcar muchas ejecuciones y días.
- **¿Por qué la llamada a herramienta se registra antes de ejecutarla y no después?**
  Respuesta: Porque así, al reanudar, el arnés distingue «ningún efecto empezó» (no hay llamada registrada) de «el efecto pudo haber empezado» (hay llamada sin resultado). Si se registrara después, una caída en medio haría que el arnés repitiera un efecto que ya ocurrió.
- **¿Qué hace el arnés al reanudar con un paso comprometido?**
  Respuesta: No lo vuelve a ejecutar: lee su respuesta y su resultado del diario.
- **Un suscriptor del bus de eventos detecta una acción sospechosa. ¿Puede detenerla?**
  Respuesta: No. Los eventos observan y los ganchos intervienen: lo que debe detener una acción va en políticas o validadores, en el camino de la acción.
- **¿Por qué una espera de dos días no debe vivir en un proceso bloqueado?**
  Respuesta: Porque ocupa memoria y conexiones todo ese tiempo y se pierde con cualquier reinicio. Una espera estacionada es un registro: el proceso termina y cualquier proceso la reanuda cuando llega la respuesta.
- **¿Para qué sirve la dirección de continuación y por qué incluye el canal?**
  Respuesta: Para saber que un mensaje continúa una sesión existente. Incluye el canal porque el mismo número de conversación puede existir en dos canales sin ser la misma conversación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un registro de escritura anticipada (*write-ahead log*) en las bases de datos y cómo lo usa PostgreSQL para recuperarse de una caída?
   Pista: busca «PostgreSQL WAL».
2. ¿Qué garantías de entrega ofrecen los sistemas de mensajería («como máximo una vez», «al menos una vez», «exactamente una vez») y por qué la última es tan difícil?
3. ¿Qué es el patrón *outbox* transaccional y qué problema resuelve al publicar eventos desde una base de datos?
   Pista: busca «transactional outbox pattern».
4. ¿Cómo garantiza un motor como Temporal que el código de un flujo sea determinista al reproducirlo?
   Pista: busca «Temporal workflow determinism».
5. ¿Qué es el *event sourcing* y en qué se diferencia de guardar solo el estado actual?

### Para saber más

- [Temporal: qué es un workflow](https://docs.temporal.io/workflows) · documentación, en inglés
- [LangGraph: persistencia](https://docs.langchain.com/oss/python/langgraph/persistence) · documentación, en inglés
- [CloudEvents](https://cloudevents.io) · especificación, en inglés
- [OpenAI Agents SDK: sesiones](https://openai.github.io/openai-agents-python/sessions/) · documentación, en inglés
