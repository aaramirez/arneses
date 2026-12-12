---
titulo: "Credenciales, aislamiento e idempotencia"
curso: "Cómo construir un arnés"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Credenciales, aislamiento e idempotencia

*Un agente útil necesita claves, archivos y red, y se equivoca, se cae y reintenta. Este capítulo arma las piezas que le dan acceso sin entregarle los secretos, lo encierran en un entorno con paredes y garantizan que cada efecto ocurra una sola vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html.

## El intermediario de credenciales: el agente pide, el arnés firma

Para consultar el CRM, el agente necesita una clave. Para leer el repositorio, un token. Para cobrar, una credencial de la pasarela de pagos. La tentación es obvia: poner la clave en una variable de entorno, o peor, en las instrucciones del sistema, y dejar que el modelo la use. Es el error más caro que se puede cometer con un agente.

Todo lo que está en el contexto puede salir del contexto. El modelo puede repetir la clave en una respuesta, escribirla en un archivo, mandarla en el cuerpo de una llamada a otra herramienta o, si un documento trae una inyección de prompts, enviarla a quien la pidió. Además, el contexto viaja al proveedor del modelo, se guarda en los registros y aparece en las trazas de depuración. Una clave en el contexto vive en cinco lugares que nadie controla del todo.

La pieza que resuelve esto es el **intermediario de credenciales** (*credential broker*). El modelo nunca ve un secreto: ve una **referencia** (*reference*), un nombre opaco como `cred://crm/lectura`. Cuando una herramienta necesita la credencial, el arnés la resuelve en el último momento, la usa en la llamada real y la descarta. El secreto existe solo dentro del arnés, durante esa llamada.

> **Imagínalo así.** Piensa en el valet de un restaurante. Le entregas las llaves al encargado, no al chico que estaciona: él recibe un ticket con un número. Cuando hace falta mover el auto, el encargado le presta las llaves para ese movimiento y las recupera. El chico nunca se las lleva a la casa, y si pierde el ticket, el ticket no abre ningún auto. El modelo es el chico del valet; la referencia es el ticket.

*Diagrama: **El flujo de una credencial a través del intermediario.** El modelo propone consultar el CRM y solo nombra la referencia. La política autoriza la acción; el intermediario comprueba en nombre de quién actúa el agente y qué alcance pide, y obtiene del almacén de secretos una credencial temporal. La herramienta llama a la API con ella; el resultado pasa por un filtro que borra cualquier secreto que la respuesta haya repetido, y vuelve al modelo. La franja a la derecha marca dónde existe el secreto: solo entre el intermediario y la API.* ([ver el diagrama](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html#10-diagrama-1))

El intermediario hace cuatro cosas, en orden:

1. **Verifica la identidad**: en nombre de quién actúa el agente (capítulo 7). Una credencial se entrega para una persona y una tarea, no para «el agente» en abstracto.
2. **Comprueba el alcance**: la referencia `cred://crm/lectura` no sirve para escribir, aunque la herramienta lo intente.
3. **Obtiene el secreto** de un **almacén de secretos** (*secrets manager* o *vault*), el sistema especializado que guarda las claves cifradas y registra quién pidió cada una.
4. **Limpia la salida**: si la respuesta de la API repite el token (pasa más de lo que parece, en mensajes de error o en encabezados), un filtro de **redacción** (*redaction*) lo reemplaza por `[secreto omitido]` antes de que llegue al contexto o al registro.

En el arnés del curso, la herramienta declara qué credenciales necesita, pero nunca las recibe del modelo:

```
interface Herramienta {
  definicion: Definicion;
  credenciales?: string[];                 // p. ej. ["cred://crm/lectura"]
  ejecutar(args: unknown, senal: AbortSignal,
           usar: (ref: string) => Promise<Credencial>): Promise<string>;
}

interface Credencial {
  valor: string;          // existe solo durante esta llamada
  venceEn: string;        // minutos, no meses
  alcance: string[];      // lo mínimo para esta acción
  emitidaPara: string;    // la identidad del llamante, para la auditoría
}
```

Mira la diferencia con el bucle del capítulo 2: `usar` es una función que entrega el arnés. La herramienta la llama, recibe la credencial, la usa y termina. El modelo no puede pedir «muéstrame la credencial del CRM», porque no hay ninguna herramienta que devuelva su valor.

Mira lo que ve cada uno en una misma llamada, con y sin intermediario.

> **Laboratorio interactivo: Qué ve el modelo y qué ve el arnés cuando se usa una clave**
>
> Avanza paso a paso una consulta al CRM. Compara las dos columnas: lo que entra al contexto del modelo y lo que maneja el arnés. Cambia a «clave en el prompt» para ver por dónde se escapa el secreto, y enciende la respuesta que repite el token para ver el filtro de redacción.
>
> Dónde existe el secreto al terminar:
>
> Se usa en la página: https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html#10-lab-1

## Credenciales de corta duración y de alcance mínimo

Esconder el secreto del modelo es la mitad. La otra mitad es que el secreto, si se escapa por otro camino, valga poco. Dos propiedades lo logran:

- **Corta duración** (*short-lived*): la credencial vence en minutos o en una hora, no en meses. Una clave robada que caduca a los 15 minutos es un incidente pequeño; una clave permanente es un incidente que dura hasta que alguien la descubre.
- **Alcance mínimo** (*least privilege*, mínimo privilegio): la credencial permite exactamente lo que la acción necesita. Leer las facturas de una cliente, no administrar el CRM completo.

En la práctica, el almacén de secretos no guarda la credencial final sino una capacidad de **emitirla** (*issue*) en el momento: crea un usuario temporal de base de datos que se borra solo, o pide a un proveedor de identidad un token con permisos recortados. Este patrón se llama **credenciales dinámicas** (*dynamic credentials*), y es la base de servicios como los tokens temporales de las nubes públicas o los motores de secretos de HashiCorp Vault.

Para un agente hay un paso más: la credencial debe llevar la identidad de la persona en nombre de quien actúa, no una cuenta de servicio con todos los permisos. Si Ana no puede ver la nómina, el agente que trabaja para Ana tampoco. El estándar que permite cambiar un token de usuario por otro más acotado para un servicio intermedio es el **intercambio de tokens** (*token exchange*) de OAuth 2.0.

### Práctica (en el navegador): Mira cuánto dura y qué permite una credencial temporal real

Vas a leer la documentación pública de dos sistemas que emiten credenciales de corta duración y anotar sus límites. Abre la página de GitHub sobre [tokens de acceso de instalación de una GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app) y la del [motor de secretos de bases de datos de HashiCorp Vault](https://developer.hashicorp.com/vault/docs/secrets/databases).

1. En GitHub, busca cuánto dura un token de instalación y qué datos trae la respuesta además del token.
2. Busca cómo se limita el token a ciertos repositorios y a ciertos permisos al pedirlo.
3. En Vault, busca qué significa que una credencial sea «dinámica» y qué pasa con ella cuando vence su arrendamiento (*lease*).
4. Para cada sistema, anota qué tendría que guardar el intermediario de credenciales de un agente: el secreto final o la capacidad de emitirlo.

**Qué observar:** los dos sistemas devuelven, junto con el secreto, cuándo vence y qué permite. Ese es el contrato `Credencial` del capítulo: valor, vencimiento y alcance. Ninguno de los dos pide guardar una clave permanente en el agente, y los dos dejan rastro de quién pidió cada credencial.

## Entornos aislados: contenedores, carpetas y red

Los validadores del capítulo 8 revisan cada acción antes de ejecutarla, pero tienen huecos: un script que borra por dentro no muestra sus rutas, un paquete instalado puede abrir una conexión de red que nadie previó. Por eso un agente que corre código o comandos lo hace dentro de un **entorno aislado** (*sandbox*): un espacio con paredes que limitan lo que cualquier proceso puede tocar, sin importar lo que el modelo haya pedido.

> **Imagínalo así.** Es el laboratorio de química de un colegio. Los alumnos pueden mezclar lo que quieran dentro de la campana de extracción, con guantes y con el extintor al lado. Si algo sale mal, sale mal ahí adentro. Nadie confía en que ningún alumno se equivoque; se diseña el lugar para que el error no salga de la mesa.

Las paredes se ponen en capas, y cada capa cubre algo distinto:

- **Proceso**: el agente corre como un usuario sin privilegios, dentro de un **contenedor** (*container*) o de una **micro máquina virtual** (*microVM*), separado del sistema anfitrión.
- **Sistema de archivos**: solo la carpeta de trabajo se puede escribir; el resto es de solo lectura o invisible. Archivos sensibles dentro del proyecto, como `.git/hooks` o `.env`, quedan protegidos aunque estén dentro.
- **Red**: por defecto, sin salida. Si la tarea la necesita, la salida pasa por un **intermediario de salida** (*egress proxy*) con una **lista de destinos permitidos** (*allowlist*): el registro de paquetes, la API de la empresa y nada más. Esa es también la pared que impide que un secreto o un dato se vaya a un dominio externo.
- **Recursos**: límites de CPU, memoria, disco y tiempo, para que un bucle infinito no tumbe la máquina.

*Diagrama: **Las paredes de un entorno aislado.** De afuera hacia adentro: los recursos (CPU, memoria, tiempo), la red (sin salida, o solo a destinos permitidos a través del intermediario de salida), el sistema de archivos (solo la carpeta de trabajo se escribe) y el proceso (un usuario sin privilegios en un contenedor). En el centro, el comando que propuso el modelo. A la derecha, un ejemplo de lo que cada pared detiene.* ([ver el diagrama](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html#10-diagrama-2))

Los agentes de código del mercado usan mecanismos del sistema operativo para estas paredes: seatbelt en macOS, Landlock y seccomp en Linux, y contenedores o máquinas virtuales en los servicios en la nube. Y suelen ofrecer niveles con nombre, del más cerrado al más abierto, para que la persona elija cuánto confía en cada tarea.

### Práctica (en la terminal): Encuentra los niveles de aislamiento de un agente de código real

Vas a leer, sin ejecutarlo, cómo define Codex CLI, un agente de código de código abierto, sus niveles de aislamiento. Necesitas `git`. El clon no extrae los archivos al disco (`--no-checkout`), así que las búsquedas funcionan igual en Windows, macOS y Linux.

```
git clone --depth 1 --no-checkout https://github.com/openai/codex
cd codex
git grep -n -e "DangerFullAccess," -e "ReadOnly {" -e "WorkspaceWrite {" HEAD -- codex-rs/protocol/src/protocol.rs
git grep -n -e "network_access: bool" -e "writable_roots:" HEAD -- codex-rs/protocol/src/protocol.rs
git ls-tree --name-only HEAD codex-rs/
```

1. En la primera búsqueda, encuentra los niveles del más cerrado al más abierto: solo lectura, escritura en la carpeta de trabajo y acceso total. Lee los comentarios que están justo encima de cada uno en el archivo.
2. En la segunda, mira qué opciones tiene cada nivel: si la red está permitida y qué carpetas adicionales se pueden escribir. Fíjate en el valor por defecto de la red.
3. En la lista de carpetas, busca las que tienen `sandbox` en el nombre: hay una por sistema operativo, porque cada uno pone las paredes con su propio mecanismo.
4. Cuando termines, puedes borrar la carpeta `codex`.

**Qué observar:** el aislamiento es una configuración con niveles y valores por defecto, no una promesa del modelo. La red viene apagada salvo que se pida, y la escritura se limita a carpetas con nombre. Los nombres pueden cambiar entre versiones; si una búsqueda no encuentra nada, prueba con `git grep -n "enum SandboxPolicy" HEAD -- codex-rs`.

## La guardia de idempotencia: la misma acción, un solo efecto

Los arneses reintentan: cuando una llamada vence por tiempo, cuando el proceso se cae y se reanuda desde el último paso durable (capítulo 6), cuando el modelo, confundido, propone la misma acción dos veces. Para leer un archivo, eso no importa. Para cobrar, sí. Si la pasarela cobró pero la respuesta se perdió en la red, el arnés ve un error y reintenta, y la cliente paga dos veces.

Una operación es **idempotente** (*idempotent*) cuando hacerla varias veces deja el mundo igual que hacerla una vez. Leer es idempotente; «poner el saldo en cero» también. «Cobrar US$ 25» no lo es. La pieza que convierte una acción no idempotente en una que se puede reintentar sin miedo es la **guardia de idempotencia** (*idempotency guard*).

> **Imagínalo así.** Es el botón del ascensor. Si lo aprietas cinco veces porque tienes apuro, el ascensor viene una vez. El tablero recuerda que ya hay un pedido para tu piso y los otros cuatro no hacen nada nuevo. Una guardia de idempotencia es ese tablero para las acciones del agente.

La guardia funciona con una **clave de idempotencia** (*idempotency key*), un identificador que se calcula igual cada vez que se intenta la misma acción. En un arnés se arma con la ejecución, el paso y la acción: por ejemplo, un resumen criptográfico de `ejecución + número de paso + herramienta + argumentos`. Antes de ejecutar, la guardia mira su registro:

- **Clave nueva**: anota la clave como «en curso», ejecuta y guarda el resultado como «completada».
- **Clave completada**: no ejecuta. Devuelve el resultado guardado, como si la acción acabara de ocurrir.
- **Clave en curso**: otro intento está ejecutando o quedó a medias. No ejecuta a ciegas: espera, o consulta el sistema externo para saber si el efecto ocurrió.

*Diagrama: **El flujo de la guardia de idempotencia.** El bucle pide ejecutar un cobro; la guardia calcula la clave y la busca en su registro. Arriba, la primera vez: la anota «en curso», la herramienta cobra, la respuesta se pierde, y el bucle reintenta. Abajo, el reintento: la guardia encuentra la clave y, como el efecto ya ocurrió, no vuelve a cobrar. A la derecha, el registro de la guardia y los cobros reales: uno solo.* ([ver el diagrama](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html#10-diagrama-3))

Cuando la API externa lo permite, la clave viaja también con la llamada. Varias pasarelas de pago aceptan un encabezado `Idempotency-Key` y recuerdan las claves por un tiempo: si reciben la misma dos veces, devuelven la primera respuesta sin cobrar de nuevo. Con eso, la guardia del arnés y la de la API se cubren mutuamente: el arnés evita reintentos que no hacían falta, y la API evita el doble efecto aunque el arnés se haya caído justo entre cobrar y anotar.

> **Laboratorio interactivo: Reintenta una acción con y sin guardia de idempotencia**
>
> Elige dónde falla la llamada (antes de cobrar, después de cobrar o con caída del proceso), cuántas veces reintenta el arnés y si la guardia está encendida. Mira la línea de tiempo de intentos, el registro de la guardia y los cobros reales que recibe la cliente.
>
> Se usa en la página: https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html#10-lab-2

### Práctica (en la terminal): Simula un cobro que se reintenta con y sin clave de idempotencia

Vas a correr una simulación en Python, sin red y sin cobrar nada, de una pasarela de pagos que a veces pierde la respuesta después de cobrar. Necesitas Python 3. Crea un archivo `idempotencia.py` con este contenido:

```
# idempotencia.py: reintentos con y sin guardia de idempotencia (simulado, sin red)
import hashlib
import json

class Pasarela:
    """Simula una API de cobros que pierde la respuesta DESPUÉS de cobrar."""
    def __init__(self, perder):
        self.cobros = []
        self.claves = {}            # clave -> resultado ya entregado
        self.perder = perder        # intentos cuya respuesta se pierde
        self.intento = 0

    def cobrar(self, cliente, monto, clave=None):
        self.intento += 1
        if clave in self.claves:
            return self.claves[clave]                  # ya ocurrió: mismo resultado
        self.cobros.append((cliente, monto))           # el efecto real
        resultado = {"cobro": len(self.cobros), "monto": monto}
        if clave:
            self.claves[clave] = resultado
        if self.intento in self.perder:
            raise TimeoutError("se cortó la conexión antes de la respuesta")
        return resultado

def clave_de(ejecucion, paso, herramienta, args):
    texto = json.dumps([ejecucion, paso, herramienta, args], sort_keys=True)
    return hashlib.sha256(texto.encode()).hexdigest()[:16]

def correr(con_guardia, perder={1, 2}):
    p = Pasarela(perder)
    args = {"cliente": "4512", "monto": 25.00}
    clave = clave_de("ejec-81", 4, "cobrar", args) if con_guardia else None
    print(f"  clave: {clave}")
    for intento in range(1, 5):
        try:
            r = p.cobrar(args["cliente"], args["monto"], clave)
            print(f"  intento {intento}: ok {r}")
            break
        except TimeoutError as e:
            print(f"  intento {intento}: {e}; el arnés reintenta")
    total = sum(m for _, m in p.cobros)
    print(f"  cobros reales a la cliente 4512: {len(p.cobros)} (US$ {total:.2f})\n")

print("Sin guardia de idempotencia:")
correr(False)
print("Con guardia de idempotencia:")
correr(True)
```

Después, en la misma carpeta:

```
# Windows
python idempotencia.py

# macOS y Linux
python3 idempotencia.py
```

1. Compara los cobros reales de las dos corridas: el mismo pedido, la misma red inestable.
2. Mira el intento 2 de la corrida con guardia: la pasarela reconoce la clave y devuelve el resultado del intento 1.
3. Cambia `perder={1, 2}` por `perder={1}` en la última línea de `correr` y vuelve a correrlo: ¿cuántos cobros hay ahora sin guardia?
4. Cambia el número de paso (`4`) por otro en `clave_de` y fíjate en que la clave cambia: para la guardia, sería otra acción.

**Qué observar:** sin guardia, cada respuesta perdida se convierte en un cobro extra, aunque el código del arnés «solo reintentó». Con guardia, la clave es la misma en cada intento porque sale de la ejecución, el paso y los argumentos, y el efecto ocurre una sola vez. El resultado no depende de tu sistema: la simulación no usa la red.

## Presupuestos heredados entre tareas y subtareas

El capítulo 2 le puso un presupuesto a cada ejecución: turnos, llamadas, costo y tiempo. Pero en los capítulos 12 y 13 una tarea va a crear subtareas y subagentes. Si cada subtarea recibe un presupuesto propio y completo, una tarea de US$ 5 que crea cinco subtareas puede gastar US$ 30. El límite existe en el papel, pero cualquiera lo esquiva dividiendo el trabajo.

La regla es simple: **el presupuesto se hereda y se descuenta**. Una subtarea recibe una porción del presupuesto que le queda a su madre, nunca más. Lo que gasta la hija se descuenta de la madre. Y lo mismo vale para la profundidad: una subtarea no puede crear subtareas sin fin, porque el arnés también hereda un límite de niveles.

*Diagrama: **Un presupuesto que se hereda.** Arriba, la tarea con US$ 5,00 y profundidad máxima 2. Le asigna a cada subtarea una porción de lo que le queda: US$ 2,00 a la de investigación y US$ 1,50 a la de redacción, y se reserva el resto para juntar los resultados. La subtarea de investigación crea a su vez dos hijas con US$ 0,80 cada una; una tercera hija se rechaza porque ya no queda presupuesto. Abajo a la derecha, un nivel 3 rechazado por profundidad.* ([ver el diagrama](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html#10-diagrama-4))

Los permisos se heredan igual: una subtarea nunca tiene más alcance que su madre, y sus credenciales son las de la madre o menos. Así, delegar trabajo nunca sirve para escalar permisos.

## El control operativo: pausar, limitar y apagar

La última pieza no la usa el agente sino quien lo opera. Cuando algo sale mal en producción (un proveedor que devuelve basura, una herramienta que empezó a fallar, un agente que gasta diez veces lo normal), alguien tiene que poder frenar todo **sin depender del agente**. El **control operativo** (*operational control*) ofrece tres acciones, cada una a varios niveles:

- **Pausar** (*pause*): las ejecuciones en curso terminan su paso actual y se detienen en la próxima frontera; su estado queda guardado para reanudar.
- **Limitar** (*throttle*): bajar el ritmo, por ejemplo a cinco ejecuciones simultáneas o a cero llamadas por minuto a una herramienta.
- **Apagar** (*kill switch*, interruptor de apagado): cortar de inmediato, cancelando lo que está en curso.

Y los niveles: todo el arnés, un agente, una herramienta, un proveedor de modelos, una ejecución concreta. Apagar la herramienta `enviar_correo` en todos los agentes, sin tocar lo demás, es un caso típico.

*Diagrama: **El tablero de control operativo.** Las filas son los niveles (todo el arnés, un agente, una herramienta, un proveedor, una ejecución) y las columnas, las tres acciones (pausar, limitar, apagar). El ejemplo marcado: la herramienta de correo apagada en todos los agentes y el agente de cobranza limitado. A la derecha, el camino del control: el operador escribe una directiva, el arnés la consulta antes de cada turno y antes de cada herramienta, y cada directiva queda en el registro.* ([ver el diagrama](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html#10-diagrama-5))

Dos propiedades hacen que este control sirva de verdad. La primera: el bucle consulta las directivas **antes de cada turno y antes de cada herramienta**, de modo que una orden de apagar llega en segundos y no al terminar la tarea. La segunda: las directivas viven **fuera del agente**, en un almacén que el modelo no puede leer ni escribir. Un agente no puede quitarse su propio freno.

> **Un caso real.** Un equipo que operaba varios agentes internos descubrió un viernes en la tarde que uno de ellos estaba mandando correos repetidos a clientes por un error en una plantilla. El arnés tenía una sola forma de detenerlo: bajar el servicio completo, que también apagaba a los otros agentes que funcionaban bien. Tardaron cuarenta minutos en decidirlo. Después agregaron interruptores por herramienta y por agente, consultados antes de cada llamada. En el siguiente incidente, alguien de operación apagó `enviar_correo` en un minuto, y el resto siguió trabajando.

La idea que se lleva este capítulo: un agente puede trabajar con claves, archivos, red y dinero sin que nada de eso quede en sus manos. El arnés firma por él, lo encierra en paredes, recuerda lo que ya hizo y conserva siempre un freno que el agente no puede tocar.

**El agente nunca ve los secretos y cada efecto ocurre una sola vez.**

### Pruébate

- **¿Por qué no se pone una clave en el contexto del modelo, aunque las instrucciones digan «no la reveles»?**
  Respuesta: Porque todo lo que está en el contexto puede salir: el modelo puede repetirla, una inyección de prompts puede pedirla, y el contexto viaja al proveedor y queda en registros y trazas. La regla del prompt es una sugerencia; el intermediario de credenciales es la pared.
- **¿Qué ve el modelo cuando una herramienta necesita una credencial?**
  Respuesta: Solo una referencia opaca, como `cred://crm/lectura`. El arnés la resuelve en el momento, usa el secreto en la llamada real, lo descarta y filtra la respuesta por si lo repite.
- **¿Por qué conviene que una credencial dure minutos y tenga alcance mínimo?**
  Respuesta: Porque si se escapa por otro camino vale poco: vence pronto y solo permite lo que la acción necesitaba.
- **¿Qué capas tiene un entorno aislado y qué cubre cada una?**
  Respuesta: Proceso (usuario sin privilegios en un contenedor o micro máquina virtual), sistema de archivos (solo la carpeta de trabajo se escribe), red (sin salida o solo a destinos permitidos) y recursos (CPU, memoria, disco y tiempo).
- **¿Qué hace la guardia de idempotencia cuando encuentra una clave ya completada?**
  Respuesta: No ejecuta la acción de nuevo: devuelve el resultado guardado. Así un reintento no repite el efecto.
- **¿Por qué una subtarea no puede recibir un presupuesto propio y completo?**
  Respuesta: Porque dividir el trabajo serviría para esquivar el límite: cinco subtareas con presupuesto completo gastarían cinco veces más. La subtarea recibe una porción de lo que le queda a su madre y lo gastado se descuenta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre un contenedor y una micro máquina virtual como Firecracker en cuanto al aislamiento del núcleo del sistema operativo?
   Pista: busca «container vs microVM isolation kernel».
2. ¿Qué es seccomp en Linux y qué tipo de reglas permite escribir sobre las llamadas al sistema?
3. ¿Qué es un HMAC y por qué se usa a veces en lugar de un resumen simple para calcular claves o firmar pedidos?
4. ¿Qué semántica de entrega prometen los sistemas de mensajería, «al menos una vez» o «exactamente una vez», y por qué la segunda es tan difícil?
   Pista: busca «exactly-once delivery».
5. ¿Qué es el problema del «diputado confundido» (*confused deputy*) y qué tiene que ver con un agente que usa credenciales en nombre de otra persona?

### Para saber más

- [Stripe: solicitudes idempotentes](https://docs.stripe.com/api/idempotent_requests) · documentación, en inglés
- [IETF: el encabezado Idempotency-Key](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · borrador de norma, en inglés
- [Claude Code sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing) · lectura, en inglés
- [OAuth 2.0 Token Exchange](https://oauth.net/2/token-exchange/) · referencia, en inglés
