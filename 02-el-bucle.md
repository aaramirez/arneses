---
titulo: "El bucle del agente"
curso: "Cómo construir un arnés"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/arneses/02-el-bucle.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El bucle del agente

*En el centro de todo agente hay un ciclo de pocas líneas: pedirle al modelo, leer su propuesta, ejecutar lo que pidió y devolverle el resultado. Este capítulo lo construye y le pone lo que lo hace seguro: condiciones de parada que no dependen del modelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/02-el-bucle.html.

## El protocolo de mensajes: bloques de texto, de herramienta y de resultado

En el capítulo 1 viste que el modelo solo propone y que el arnés decide. Falta ver **cómo se hablan**. No hay magia: se mandan una lista de mensajes, siempre con la misma forma, y cada llamada al modelo manda la lista completa otra vez.

> **Imagínalo así.** Piensa en un expediente que va y viene entre dos oficinas. Cada vez que el expediente sale, lleva todas las hojas anteriores: la solicitud, cada respuesta y cada comprobante. Una oficina (el modelo) escribe hojas de «pedido»; la otra (el arnés) adjunta los comprobantes, cada uno con el número del pedido al que responde. Nadie recuerda nada fuera del expediente: si una hoja no va adentro, para la otra oficina no existe.

Ese expediente es la **conversación** (*conversation*), una lista de **mensajes** (*messages*). Cada mensaje tiene un **rol** (*role*): `usuario` para lo que entra al modelo (el pedido de una persona y también los resultados de las herramientas) y `asistente` para lo que produce el modelo. Aparte va el **prompt de sistema** (*system prompt*), las instrucciones fijas del agente, que el arnés pone al principio de cada llamada.

Cada mensaje no es un texto suelto: es una lista de **bloques** (*content blocks*). Hay tres tipos que importan aquí, y son los mismos que el arnés del curso definió en el capítulo 1:

- **Bloque de texto** (*text block*): lo que el modelo le dice a la persona, o lo que la persona escribe.
- **Bloque de llamada** (*tool use* o *tool call*): un pedido de acción con un `id` único, el nombre de la herramienta y sus argumentos, casi siempre un objeto JSON (*JavaScript Object Notation*, el formato de datos en texto más usado en la web).
- **Bloque de resultado** (*tool result*): la respuesta del arnés a una llamada. Lleva el **mismo `id`** de la llamada que responde, el contenido y una marca que dice si fue un error.

El `id` es lo que mantiene ordenado el expediente. Un modelo puede pedir dos o tres herramientas en una sola respuesta; el arnés debe devolver **un resultado por cada llamada**, con su `id`, en el mensaje siguiente. Si falta uno, los proveedores rechazan la conversación con un error, porque el modelo quedaría esperando un comprobante que no llega.

*Diagrama: **La conversación como una lista de mensajes.** Se lee de arriba hacia abajo, como la historia que el arnés reenvía en cada llamada. A la izquierda, el rol de cada mensaje; en el centro, sus bloques con el color de su tipo: texto (gris), llamada (violeta) y resultado (verde, o rojo si es un error). Las líneas unen cada llamada con su resultado por el `id`. A la derecha, las reglas que el arnés tiene que cumplir para que el proveedor acepte la conversación.* ([ver el diagrama](https://aaramirez.github.io/arneses/02-el-bucle.html#02-diagrama-1))

Cada proveedor escribe este protocolo con nombres propios. En la API de Anthropic los bloques se llaman `text`, `tool_use` y `tool_result`, y los resultados viajan en un mensaje con rol `user`. En la de OpenAI, las llamadas van en un campo `tool_calls` del mensaje del asistente, los argumentos llegan como un texto con JSON adentro y cada resultado es un mensaje propio con rol `tool`. La idea es la misma; los detalles no. Por eso el arnés del curso usa **sus propios tipos** y deja la traducción a un adaptador, que es el tema del capítulo 4.

## Un turno: pedir, recibir, ejecutar y devolver

Con el protocolo claro, el bucle se describe en una frase: **repite turnos hasta que algo diga basta**. Un **turno** (*turn*) es una llamada al modelo más la ejecución de lo que pidió en esa respuesta. Tiene cuatro tiempos:

1. **Pedir.** El arnés arma el contexto (instrucciones, definiciones de herramientas e historia) y llama al modelo.
2. **Recibir.** Llega la respuesta: bloques y un **motivo de parada** (*stop reason*), un campo que dice por qué el modelo dejó de escribir.
3. **Ejecutar.** Si el motivo es «quiero usar herramientas», el arnés toma cada bloque de llamada, la valida, consulta las políticas y la ejecuta.
4. **Devolver.** Los resultados se agregan a la historia como un nuevo mensaje, y empieza el turno siguiente.

*Diagrama: **Un turno del bucle, mensaje por mensaje.** Cuatro participantes arriba y el tiempo corriendo hacia abajo. Las flechas numeradas siguen los cuatro tiempos del turno: el bucle pide (①②), el modelo responde con dos llamadas y el motivo de parada (③), el arnés ejecuta las dos (④ a ⑦) y devuelve ambos resultados juntos (⑧). La flecha de la izquierda regresa al principio: eso es el bucle. A la derecha, la fase de cada tramo y el estado en que queda la ejecución.* ([ver el diagrama](https://aaramirez.github.io/arneses/02-el-bucle.html#02-diagrama-2))

Fíjate en un detalle que sorprende al principio: **el modelo no recuerda nada entre turnos**. Cada llamada es independiente y el modelo ve solo lo que le manda el arnés. Por eso el bucle reenvía la historia completa cada vez, y por eso cada turno cuesta más que el anterior: lleva todo lo de antes más lo nuevo. Ese crecimiento es el problema que resuelven la caché de prompts (capítulo 4) y la compactación (capítulo 5).

Mira un bucle en cámara lenta. Cada paso muestra el mensaje que se agrega a la conversación, el estado del arnés y el motivo de parada que trae el modelo.

> **Laboratorio interactivo: El bucle en cámara lenta: cada mensaje, el motivo de parada y la herramienta pedida**
>
> Elige un escenario y avanza con «Siguiente» o «Reproducir». Mira crecer la lista de mensajes y cómo cada resultado lleva el `id` de su llamada. Compara el escenario del error con el de las dos herramientas en paralelo, y mira qué hace el arnés cuando la respuesta se corta por `max_tokens`.
>
> Se usa en la página: https://aaramirez.github.io/arneses/02-el-bucle.html#02-lab-1

## Por qué termina: fin de turno, máximo de pasos o presupuesto agotado

Un bucle que no sabe parar es un problema caro. Un modelo puede insistir en la misma búsqueda una y otra vez, o creer que «ya casi» encuentra algo. Por eso un bucle tiene **dos clases de salida**: las que propone el modelo y las que impone el arnés.

> **Imagínalo así.** Un taxi termina el viaje cuando llegas a tu destino: esa es la salida normal, y la decides tú. Pero si le dijiste al chofer «no gastes más de 20 dólares», el taxímetro manda: a los 20 dólares el viaje se acaba aunque no hayas llegado. Tú propones el destino; el taxímetro, que no se deja convencer, pone el límite.

Las del modelo llegan en el motivo de parada. Cada proveedor usa sus nombres, y el arnés los traduce a unos pocos propios:

| El arnés lo llama | Qué significa | Anthropic (`stop_reason`) | OpenAI (`finish_reason`) |
|---|---|---|---|
| fin de turno | El modelo terminó de responder | `end_turn`, `stop_sequence` | `stop` |
| uso de herramienta | Quiere que se ejecuten sus llamadas | `tool_use` | `tool_calls` |
| máximo de tokens | Se acabó el espacio de salida a mitad de frase | `max_tokens` | `length` |
| rechazo | El modelo o un filtro se negó a seguir | `refusal` | `content_filter` |

El máximo de tokens merece cuidado: **no es un fin**, es una respuesta cortada. Si el arnés la trata como respuesta final, entrega media frase; si el corte cayó dentro de una llamada, los argumentos quedaron incompletos y no se pueden ejecutar. Lo correcto es decidir con una regla: pedir que continúe, reintentar con más espacio o terminar con un estado de «incompleto».

Las salidas del arnés no se le preguntan al modelo. Se revisan **antes de cada turno** y antes de cada llamada a herramienta:

- **Máximo de turnos** (*max turns*): cuántas veces se puede llamar al modelo en una ejecución.
- **Máximo de llamadas a herramientas**: un turno puede traer varias; este límite las cuenta todas.
- **Presupuesto de dinero o de tokens**: lo gastado hasta ahora, sumando cada llamada.
- **Tiempo máximo** (*timeout*): el reloj de pared desde que empezó la ejecución.
- **Cancelación** (*cancellation*): alguien, una persona o un sistema, pidió detenerla.

Algunos arneses agregan un **detector de bucles atascados** (*loop detection*): si el modelo propone la misma llamada con los mismos argumentos tres veces seguidas, el arnés corta o le avisa al modelo que está dando vueltas. Es barato y ahorra mucho.

Todo esto se ordena en una **máquina de estados** (*state machine*): la ejecución está siempre en un estado con nombre, y solo el arnés la mueve de uno a otro.

*Diagrama: **Los estados de una ejecución.** A la izquierda, el arranque; en el centro, el ciclo de trabajo entre esperar al modelo y esperar a las herramientas, con una salida a esperar a una persona que se usa desde el capítulo 9. A la derecha, los cuatro estados finales: completada, fallida, cancelada y vencida. Las etiquetas de las flechas dicen qué causa cada paso: en violeta, lo que propone el modelo; en rojo ladrillo, lo que decide el arnés. De un estado final no se sale.* ([ver el diagrama](https://aaramirez.github.io/arneses/02-el-bucle.html#02-diagrama-3))

Prueba los límites con una tarea que necesita nueve turnos. Cada barra es un turno; su altura, lo que costó. Mueve los límites y mira cuál corta primero.

> **Laboratorio interactivo: Cambia el máximo de pasos y el presupuesto y mira dónde se corta la tarea**
>
> Mueve el máximo de turnos, el presupuesto y el tiempo. Mira qué límite corta primero y si la tarea alcanza a completarse. Después activa «el modelo se atasca» y compara qué pasa con y sin el detector de repeticiones.
>
> Se usa en la página: https://aaramirez.github.io/arneses/02-el-bucle.html#02-lab-2

Fíjate en la forma de las barras: crecen. Cada turno reenvía toda la historia, así que el turno 9 cuesta más del triple que el primero. Un presupuesto en dinero corta antes de lo que haría pensar un conteo de turnos.

### Práctica (en el navegador): Compara los motivos de parada de dos proveedores y los límites de un SDK

Vas a leer documentación pública, sin crear cuentas. Abre la [guía de motivos de parada de Anthropic](https://docs.claude.com/en/api/handling-stop-reasons) y la [página sobre cómo correr agentes del OpenAI Agents SDK](https://openai.github.io/openai-agents-python/running_agents/).

1. En la guía de Anthropic, anota todos los valores de `stop_reason` que aparecen. ¿Hay alguno que no esté en la tabla de esta sección? ¿Qué recomienda hacer con él?
2. Busca qué se recomienda cuando la respuesta termina en `max_tokens`.
3. En la página del SDK, busca `max_turns`. ¿Qué pasa cuando se alcanza: devuelve una respuesta parcial o lanza una excepción? Anota su nombre.
4. Ubica cada motivo que encontraste en la máquina de estados del diagrama anterior: ¿lleva a completada, a otro turno o a un final distinto?

**Qué observar:** los proveedores agregan motivos con el tiempo, y por eso el arnés no debe asumir que solo existen dos. Un motivo desconocido tiene que caer en un camino definido (por ejemplo, terminar como «incompleto» y registrarlo), nunca en un `else` que lo trate como fin normal. Los nombres pueden cambiar entre versiones de la documentación.

## Errores como datos: el resultado fallido que vuelve al modelo

Cuando algo falla dentro de un agente, la reacción de un programador es lanzar una excepción y detener todo. En un arnés eso casi siempre es un error de diseño. La mayoría de las fallas son **información útil para el modelo**: la herramienta no encontró el archivo, la consulta pedía un formato de fecha distinto, el permiso fue denegado. Si el modelo lo sabe, puede corregir: pedir otro archivo, cambiar el formato, explicarle a la persona.

> **Imagínalo así.** Si le pides a un asistente que te traiga un expediente y el archivo dice «ese número no existe; los números tienen 8 dígitos», el asistente no renuncia a su trabajo: vuelve a buscar con el número bien escrito. Un arnés que lanza una excepción es como un asistente que, ante el primer «no existe», se va a su casa.

Por eso el bloque de resultado lleva la marca `esError`. Para ordenar las fallas conviene separarlas en tres familias, porque cada una se trata distinto:

| Familia | Ejemplos | Qué hace el arnés |
|---|---|---|
| Error de la herramienta | Archivo inexistente, argumentos inválidos, la API externa respondió 404 | Lo devuelve al modelo como resultado con `esError: true`, y sigue el bucle |
| Decisión del arnés | Política denegada, persona que rechazó, herramienta que no existe | También vuelve al modelo como resultado, con un mensaje claro de por qué |
| Error del arnés o del proveedor | El proveedor no responde, se acabó el presupuesto, un fallo interno | No es del modelo: reintenta (capítulo 4) o termina la ejecución como fallida |

Dos reglas hacen que esto funcione. La primera: **el mensaje de error se escribe para el modelo**. «Error 500» no le sirve; «formato de mes inválido: usa AAAA-MM, por ejemplo 2026-10» sí. La segunda: **los errores también se cuentan**. Si una herramienta falla cinco veces seguidas, el arnés debe cortar, porque el modelo puede reintentar sin fin algo que nunca va a funcionar.

> **En la práctica.** Un patrón frecuente en los primeros agentes de una empresa: una herramienta de consulta lanza una excepción cuando el cliente no existe, el arnés la deja subir y la ejecución entera falla con un mensaje técnico en pantalla. El arreglo es de dos líneas: atrapar el error en el ejecutor de herramientas y devolverlo como resultado. Después de ese cambio, el agente responde cosas como «no encontré ese cliente; ¿puedes confirmar el número?», que es justo lo que haría una persona.

## *Streaming* y eventos para la interfaz

Una respuesta del modelo puede tardar varios segundos. Si la interfaz espera a que termine, la persona mira una pantalla quieta. Por eso los proveedores ofrecen **transmisión** (*streaming*): la respuesta llega a pedazos, mientras se genera. Casi todos lo hacen con **eventos enviados por el servidor** (*SSE*, *Server-Sent Events*), una conexión HTTP que queda abierta y por la que el servidor manda una línea por evento.

En la API de Anthropic, por ejemplo, una respuesta llega como una secuencia de eventos: `message_start`, luego por cada bloque un `content_block_start`, varios `content_block_delta` con pedacitos de texto (o de los argumentos JSON de una llamada) y un `content_block_stop`, y al final un `message_delta` con el motivo de parada y un `message_stop`. Otros proveedores usan otros nombres para lo mismo.

Dos consecuencias para el bucle:

- **Una llamada no se ejecuta hasta que su bloque está completo.** Los argumentos llegan como fragmentos de texto; un JSON a medias no es un pedido válido.
- **La interfaz no debería escuchar al proveedor.** Si lo hace, queda atada a sus nombres de eventos, y además no se entera de lo que hace el arnés: las políticas, las herramientas, los límites. Lo correcto es que el arnés traduzca la transmisión a **sus propios eventos** y los publique.

*Diagrama: **De la transmisión del proveedor a los eventos del arnés.** Tres columnas, con el tiempo corriendo hacia abajo. A la izquierda, los eventos que manda el proveedor por SSE. En el centro, el arnés: reenvía el texto, junta los fragmentos de argumentos (recuadros punteados, sin evento) y emite sus propios eventos con nombres estables. A la derecha, la interfaz, que solo escucha al arnés: muestra el texto a medida que llega, una tarjeta cuando se propone una herramienta y el resultado cuando termina. La última fila no viene del proveedor: es trabajo del arnés.* ([ver el diagrama](https://aaramirez.github.io/arneses/02-el-bucle.html#02-diagrama-4))

Los eventos del arnés son pocos y con nombre propio: `turno_iniciado`, `texto_parcial`, `herramienta_propuesta`, `decision_de_politica`, `herramienta_terminada` y `ejecucion_terminada` con su motivo. Los mismos eventos sirven después para el registro y la auditoría; el capítulo 6 los convierte en un bus de eventos al que se suscribe quien los necesite.

## Interrumpir y redirigir un bucle en marcha (*steering*)

Una ejecución puede durar minutos. A mitad de camino, la persona se da cuenta de que pidió mal («solo octubre, no todo el año») o quiere agregar algo («después, mándame un resumen»). Esperar a que termine es lento; matar el proceso deja las cosas a medias. El arnés ofrece tres entradas distintas:

- **Cancelar** (*cancel*): detener la ejecución. El arnés aborta la llamada al modelo en curso y descarta su respuesta parcial. Una herramienta en marcha recibe una señal de cancelación; si ya produjo un efecto, ese efecto **no se deshace**.
- **Redirigir** (*steering*): un mensaje que cambia el rumbo de la tarea en curso. No se mete en medio de una llamada al modelo, porque no hay cómo: se guarda en una cola y entra en la **frontera del turno** siguiente, después de los resultados de las herramientas y antes de volver a llamar al modelo.
- **Seguimiento** (*follow-up*): un pedido nuevo que no cambia el actual. Espera a que la ejecución termine y entonces empieza otra, con la historia completa.

> **Imagínalo así.** Vas en un taxi con la ruta ya marcada. «Mejor por la avenida» es redirigir: el chofer no da un volantazo en mitad de la cuadra, gira en la próxima esquina. «Cuando lleguemos, espérame cinco minutos» es seguimiento: se cumple después. «Pare aquí» es cancelar: el taxi se detiene, pero los kilómetros recorridos no se devuelven.

El punto clave es dónde entra cada cosa. Si el arnés metiera la corrección en medio de un turno, quedaría una llamada sin resultado o un resultado sin llamada, y el protocolo de mensajes se rompería. Las fronteras de turno son los únicos lugares donde la conversación está completa.

> **Laboratorio interactivo: Redirige, agrega o cancela una ejecución en marcha**
>
> Elige qué mandas y mueve el momento en que llega. Mira en la línea de tiempo dónde lo aplica el arnés, cuánto espera tu mensaje y qué trabajo se pierde. Prueba a cancelar justo durante la herramienta que escribe un archivo.
>
> Se usa en la página: https://aaramirez.github.io/arneses/02-el-bucle.html#02-lab-3

## Las primeras 50 líneas del arnés

Ya están todas las ideas. Este es el bucle del curso en TypeScript, con los tipos del capítulo 1 (`Mensaje`, `Bloque`, `Presupuesto`). El proveedor y las herramientas llegan como parámetros: cómo se construyen es el tema de los capítulos 3 y 4.

```
type Parada = "fin_de_turno" | "uso_de_herramienta" | "max_tokens" | "rechazo" | "otro";
type Motivo = "completada" | "max_turnos" | "max_llamadas" | "presupuesto"
            | "tiempo" | "cancelada" | "incompleta";

// Definicion: nombre, descripción y esquema de una herramienta (capítulo 3)
interface Proveedor {
  completar(p: { mensajes: Mensaje[]; herramientas: Definicion[]; senal: AbortSignal }):
    Promise<{ bloques: Bloque[]; parada: Parada; costoUSD: number }>;
}
interface Herramienta {
  definicion: Definicion;
  ejecutar(args: unknown, senal: AbortSignal): Promise<string>;
}

export async function correr(pedido: string, modelo: Proveedor,
    hs: Map<string, Herramienta>, lim: Presupuesto, senal: AbortSignal,
    emitir: (e: object) => void) {
  const mensajes: Mensaje[] = [{ rol: "usuario", bloques: [{ tipo: "texto", texto: pedido }] }];
  const inicio = Date.now();
  let costo = 0, llamadas = 0;
  const fin = (motivo: Motivo) => { emitir({ tipo: "ejecucion_terminada", motivo, costo });
                                    return { motivo, mensajes, costo }; };

  for (let turno = 1; ; turno++) {
    if (senal.aborted) return fin("cancelada");                   // límites del arnés,
    if (turno > lim.maxTurnos) return fin("max_turnos");          // antes de cada turno
    if (costo >= lim.maxCostoUSD) return fin("presupuesto");
    if (Date.now() - inicio > lim.maxSegundos * 1000) return fin("tiempo");

    emitir({ tipo: "turno_iniciado", turno });
    const r = await modelo.completar({ mensajes, senal,
      herramientas: [...hs.values()].map(h => h.definicion) });
    costo += r.costoUSD;
    mensajes.push({ rol: "asistente", bloques: r.bloques });

    const pedidas = r.bloques.filter(b => b.tipo === "llamada");
    if (r.parada === "fin_de_turno" && pedidas.length === 0) return fin("completada");
    if (r.parada !== "uso_de_herramienta") return fin("incompleta");  // cortada, rechazo u otro

    const resultados: Bloque[] = [];
    for (const ll of pedidas) {
      if (++llamadas > lim.maxLlamadas) return fin("max_llamadas");
      emitir({ tipo: "herramienta_propuesta", id: ll.id, herramienta: ll.herramienta });
      const h = hs.get(ll.herramienta);
      let contenido: string, esError = false;
      try {
        if (!h) throw new Error(`No existe la herramienta «${ll.herramienta}».`);
        contenido = await h.ejecutar(ll.argumentos, senal);
      } catch (e) {
        contenido = String(e); esError = true;                    // el error es un dato
      }
      resultados.push({ tipo: "resultado", id: ll.id, contenido, esError });
      emitir({ tipo: "herramienta_terminada", id: ll.id, esError });
    }
    mensajes.push({ rol: "usuario", bloques: resultados });       // y vuelve a empezar
  }
}
```

Léelo de arriba hacia abajo y busca cada idea del capítulo. Los límites se revisan **antes** de llamar al modelo, no después. Un motivo de parada desconocido cae en «incompleta», nunca en «completada». Una herramienta que no existe o que falla produce un resultado con `esError`, no una excepción. Y cada paso emite un evento con nombre propio.

Este bucle todavía no tiene políticas (cualquier herramienta registrada se ejecuta), no valida argumentos y corre las herramientas de a una. Los capítulos siguientes le agregan esas piezas sin cambiar su forma.

### Práctica (en la terminal): Corre un bucle de agente con un modelo simulado

Vas a correr una versión en Python del mismo bucle, con un «modelo» que sigue un guion fijo. No usa la red ni claves de ningún proveedor. Necesitas Python 3. Crea un archivo `bucle.py` con este contenido:

```
# bucle.py: un bucle de agente con un modelo simulado (sin red y sin claves)
import json

# El guion hace de modelo: cada elemento es lo que «respondería» en un turno
GUION = [
    {"parada": "uso_de_herramienta", "bloques": [
        {"tipo": "llamada", "id": "t1", "herramienta": "consultar_ventas", "argumentos": {"mes": "octubre"}}]},
    {"parada": "uso_de_herramienta", "bloques": [
        {"tipo": "llamada", "id": "t2", "herramienta": "consultar_ventas", "argumentos": {"mes": "2026-10"}}]},
    {"parada": "fin_de_turno", "bloques": [
        {"tipo": "texto", "texto": "En octubre vendieron 48.230."}]},
]

def consultar_ventas(args):
    if args.get("mes") != "2026-10":
        raise ValueError("formato de mes inválido: usa AAAA-MM, por ejemplo 2026-10")
    return {"total": 48230}

HERRAMIENTAS = {"consultar_ventas": consultar_ventas}

def modelo(mensajes):
    turno = sum(1 for m in mensajes if m["rol"] == "asistente")
    return GUION[min(turno, len(GUION) - 1)]

def ejecutar(llamada):
    try:
        salida = HERRAMIENTAS[llamada["herramienta"]](llamada["argumentos"])
        return {"tipo": "resultado", "id": llamada["id"], "contenido": json.dumps(salida), "esError": False}
    except Exception as e:  # el error no tumba al agente: vuelve como dato
        return {"tipo": "resultado", "id": llamada["id"], "contenido": str(e), "esError": True}

def correr(pedido, max_turnos):
    mensajes = [{"rol": "usuario", "bloques": [{"tipo": "texto", "texto": pedido}]}]
    for turno in range(1, max_turnos + 1):
        resp = modelo(mensajes)
        mensajes.append({"rol": "asistente", "bloques": resp["bloques"]})
        llamadas = [b for b in resp["bloques"] if b["tipo"] == "llamada"]
        print(f"turno {turno} · motivo de parada del modelo: {resp['parada']}")
        if resp["parada"] != "uso_de_herramienta" or not llamadas:
            texto = " ".join(b["texto"] for b in resp["bloques"] if b["tipo"] == "texto")
            return f"FIN · {texto}"
        resultados = [ejecutar(ll) for ll in llamadas]
        for r in resultados:
            print(f"   resultado {r['id']} · esError={r['esError']} · {r['contenido']}")
        mensajes.append({"rol": "usuario", "bloques": resultados})
    return f"CORTADO por el arnés · máximo de {max_turnos} turnos"

print(correr("¿Cuánto vendimos en octubre?", max_turnos=5))
print("---")
print(correr("¿Cuánto vendimos en octubre?", max_turnos=2))
```

Guárdalo y córrelo desde la carpeta donde lo creaste:

```
# Windows
python bucle.py

# macOS y Linux
python3 bucle.py
```

1. En la primera ejecución, mira el turno 1: la herramienta falló y el resultado volvió con `esError=True`. El «modelo» corrigió el formato en el turno 2.
2. En la segunda, el arnés cortó en el turno 2 aunque el modelo quería seguir. Anota el motivo que imprime.
3. Cambia `"fin_de_turno"` por `"max_tokens"` en el último elemento del guion y vuelve a correrlo. ¿El bucle lo trata como fin? ¿Debería?
4. Agrega una segunda llamada al primer elemento del guion (con `"id": "t1b"`) y mira cómo vuelven los dos resultados en el mismo mensaje.

**Qué observar:** el bucle completo cabe en una pantalla y no tiene nada de inteligencia: la inteligencia está en el modelo; el bucle solo aplica reglas fijas. En el paso 3 descubrirás que este bucle trata `max_tokens` como si fuera un fin normal, el mismo error que la versión en TypeScript evita con su estado «incompleta».

La idea que se lleva este capítulo es la pieza que se agregó al arnés.

**El bucle del agente, con condiciones de parada explícitas.**

### Pruébate

- **¿Qué es un turno en el bucle de un agente?**
  Respuesta: Una llamada al modelo más la ejecución de las herramientas que pidió en esa respuesta: pedir, recibir, ejecutar y devolver.
- **¿Para qué sirve el `id` de un bloque de llamada?**
  Respuesta: Para unir cada llamada con su resultado. El arnés debe devolver un resultado con el mismo `id` por cada llamada; si falta uno, el proveedor rechaza la conversación.
- **¿Por qué cada turno cuesta más que el anterior?**
  Respuesta: Porque el modelo no recuerda nada entre llamadas: el arnés le reenvía toda la historia en cada turno, y la historia crece.
- **Si la respuesta llega con motivo de parada `max_tokens`, ¿se puede entregar como respuesta final?**
  Respuesta: No. Es una respuesta cortada: puede tener media frase o argumentos incompletos. El arnés decide con una regla si continúa, reintenta o termina como incompleta.
- **Una herramienta no encuentra el archivo pedido. ¿Qué debe hacer el arnés?**
  Respuesta: Devolver el error al modelo como un resultado con `esError: true` y un mensaje útil, para que el modelo corrija. No debe detener la ejecución con una excepción.
- **¿Dónde entra un mensaje de redirección (*steering*) que llega mientras el modelo está escribiendo?**
  Respuesta: En la siguiente frontera de turno: después de los resultados de las herramientas y antes de la siguiente llamada al modelo, que es donde la conversación está completa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el problema de la parada (*halting problem*) y qué dice sobre saber de antemano si un programa va a terminar?
   Pista: busca «Alan Turing halting problem».
2. ¿En qué se diferencian los eventos enviados por el servidor (SSE) de los WebSockets, y por qué los proveedores de modelos prefieren los primeros?
3. ¿Cómo funcionan `AbortController` y `AbortSignal` en JavaScript, y cuál es su equivalente en el `asyncio` de Python?
4. ¿Por qué el límite de tokens de salida de un modelo suele ser mucho menor que su ventana de contexto?
5. ¿Cómo hace un analizador de JSON incremental para leer argumentos que llegan a pedazos?
   Pista: busca «partial JSON parser streaming».

### Para saber más

- [Handling stop reasons](https://docs.claude.com/en/api/handling-stop-reasons) · documentación, en inglés
- [Streaming messages](https://docs.claude.com/en/docs/build-with-claude/streaming) · documentación, en inglés
- [Running agents (OpenAI Agents SDK)](https://openai.github.io/openai-agents-python/running_agents/) · documentación, en inglés
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · lectura, en inglés
