---
titulo: "Validadores y ganchos"
curso: "Cómo construir un arnés"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/arneses/08-validadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Validadores y ganchos

*Que una acción esté permitida no quiere decir que esté bien hecha. Los validadores revisan cada acción antes de ejecutarla y su efecto después, y los ganchos dejan meter esas revisiones en cualquier punto del bucle sin tocar su código.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/08-validadores.html.

## Validadores antes de actuar: esquema, rango y alcance

El motor de políticas del capítulo 7 contesta una pregunta: **¿se permite?** ¿Puede este usuario, a través de este agente, reembolsar un cobro? Pero una acción permitida puede estar mal hecha. El modelo pide reembolsar 4.800 en vez de 48,00 porque se comió una coma. Pide borrar `build/` y escribe `build /`, con un espacio que cambia todo. Pide enviar el informe al cliente 4512 y el informe es del cliente 4521. Ninguna de esas acciones viola una regla de autorización, y todas hacen daño.

Para eso están los **validadores** (*validators*): comprobaciones deterministas o con modelo que revisan una acción, su efecto o la respuesta final, y dicen si está bien. No deciden quién puede hacer qué; deciden si lo que se va a hacer, o lo que se hizo, tiene sentido.

> **Imagínalo así.** Piensa en una farmacia. La receta autoriza al paciente a recibir el medicamento: eso es la política. Pero el farmacéutico igual revisa la dosis, que el medicamento no choque con otro que el paciente ya toma y que el nombre del frasco coincida con el de la receta. Y antes de entregarlo, mira la etiqueta otra vez. La receta dice «puede»; el farmacéutico comprueba «está bien».

Antes de ejecutar, un arnés serio revisa tres cosas, de la más barata a la más cara:

1. **Esquema** (*schema*): que los argumentos tengan la forma que declaró la herramienta, con los tipos y campos obligatorios de su **JSON Schema** (el formato para describir datos que se vio en el capítulo 3). `monto` es un número, `cliente` es una cadena con cuatro dígitos, no sobra ningún campo. Es la revisión mínima y la más rápida.
2. **Rango** (*range*): que los valores sean razonables para el dominio, aunque el esquema los acepte. Un reembolso no puede ser negativo ni superar el cobro original; una fecha de corte no puede estar en el pasado; un `LIMIT` de consulta no puede ser de diez millones de filas.
3. **Alcance** (*scope*): que la acción toque solo lo que la tarea necesita. La ruta del archivo está dentro de la carpeta de trabajo; el cliente del reembolso es el mismo del ticket que originó la tarea; el destinatario del correo está en el dominio de la empresa o en la lista de contactos del caso.

El esquema se puede generar a partir de la definición de la herramienta. El rango y el alcance no: dependen del dominio y del estado de la tarea, y por eso son código propio, escrito y probado como cualquier otra regla de negocio.

*Diagrama: **Validadores a los dos lados de una acción.** Se lee de izquierda a derecha. La propuesta del modelo (violeta) pasa primero por los validadores previos (esquema, rango y alcance) y por la política, todos del arnés (rojo ladrillo). Solo entonces la herramienta toca el mundo (verde). Después, el validador posterior comprueba el efecto real. Al final de la tarea, un último validador revisa la respuesta antes de entregarla. Debajo de cada control, qué hace cuando dice que no.* ([ver el diagrama](https://aaramirez.github.io/arneses/08-validadores.html#08-diagrama-1))

Un detalle de orden: los validadores de esquema corren **antes** que la política, porque no tiene sentido evaluar una regla sobre argumentos mal formados. Los de alcance pueden ir antes o después según el arnés; lo importante es que todos corran antes del efecto y que ninguno dependa de que el modelo «se porte bien».

## Validadores después de actuar: verificar el efecto

Una herramienta que devuelve «ok» no prueba que el mundo haya cambiado como se esperaba. La API de pagos responde `200` pero el reembolso quedó en estado `pendiente`. El comando `git push` termina sin error pero empujó a la rama equivocada. El archivo se escribió, pero vacío. El modelo, que solo ve el texto del resultado, va a seguir adelante convencido de que todo salió bien.

El **validador posterior** (*post-action validator*) compara el efecto real con el efecto esperado. Lo hace mirando el mundo de nuevo, no releyendo lo que dijo la herramienta:

- después de escribir un archivo, lo vuelve a leer y compara su tamaño o su suma de verificación;
- después de un reembolso, consulta el estado del movimiento en el sistema de pagos;
- después de cambiar código, corre las pruebas o el compilador;
- después de enviar un correo, confirma que el mensaje aparece en la carpeta de enviados con el destinatario correcto.

> **Imagínalo así.** Es el electricista que, después de cambiar el interruptor, prende la luz. No le basta con que el destornillador haya girado: quiere ver la lámpara encendida. Y si no enciende, lo sabe ahora, con la escalera puesta, y no cuando el cliente llame en la noche.

Cuando el validador posterior falla, el arnés tiene una ventaja enorme: sabe exactamente qué acción produjo el problema, porque acaba de ocurrir. El resultado que vuelve al modelo cambia de «ok» a un error con datos: «el reembolso quedó en estado pendiente; esperado: aplicado». Es el principio del capítulo 2 aplicado al efecto: los errores son datos que vuelven al modelo.

Ahora encadena tú los validadores. Cada acción de la lista tiene un defecto distinto; enciende y apaga validadores y mira en cuál se detiene cada una, y cuáles llegan al mundo.

> **Laboratorio interactivo: Encadena validadores y mira en cuál se detiene cada acción defectuosa**
>
> Enciende o apaga cada validador de la cadena (o tócalo en el dibujo). Cada fila es una acción con un defecto: mira en qué eslabón se detiene o si llega al mundo. Apaga el esquema y mira qué tiene que atrapar el resto; enciende el validador con modelo y compara lo que atrapa con lo que cuesta.
>
> Se usa en la página: https://aaramirez.github.io/arneses/08-validadores.html#08-lab-1

## Validar la respuesta final: estructura, citas y reglas del dominio

Además de las acciones, el agente produce una **respuesta final** (*final answer*): el texto o el objeto que le entrega a la persona o al sistema que lo llamó. También se valida, y aquí hay tres capas:

- **Estructura.** Si quien recibe la respuesta es otro programa, la respuesta tiene un esquema: un JSON con `estado`, `monto` y `motivo`, por ejemplo. Muchos proveedores ofrecen **salidas estructuradas** (*structured outputs*), que obligan al modelo a respetar un esquema al generar. Ayudan mucho, pero el arnés igual valida: el contrato es suyo, no del proveedor.
- **Citas** (*citations*). Si el agente dice «según la política de devoluciones, el plazo es de 30 días», el validador comprueba que la cita apunte a un documento que de verdad estuvo en el contexto y que el fragmento citado exista. Una cifra sin fuente, o con una fuente que el agente nunca leyó, es una **alucinación** (*hallucination*), un dato inventado que suena plausible.
- **Reglas del dominio.** Cosas que la respuesta nunca debe hacer, aunque esté bien formada: prometer un reembolso que no se ejecutó, dar un consejo médico o legal, mostrar el número de tarjeta completo, contradecir el resultado de una herramienta. Algunas se revisan con código (una expresión regular para números de tarjeta) y otras necesitan leer el sentido.

> **En la práctica.** Un agente de soporte termina con «Listo, ya te devolvimos los US$ 48,00». El validador de respuesta busca en la sesión una llamada a `reembolsar` con ese monto y un validador posterior que haya confirmado el estado `aplicado`. Si no las encuentra, la respuesta no sale: el agente promete algo que el arnés no puede respaldar. Esta regla, «no afirmar un efecto que no está en el registro», atrapa una familia entera de errores con pocas líneas de código.

## Ganchos (*hooks*) en el ciclo de vida del bucle

Los validadores tienen que correr en momentos precisos: antes de cada herramienta, después de cada herramienta, antes de entregar la respuesta. Si cada uno se programa metido dentro del bucle, el bucle se llena de `if` y cada regla nueva obliga a tocar el corazón del arnés. La solución es abrir puntos de extensión con nombre: los **ganchos** (*hooks*).

Un gancho es una función, o un programa externo, que el arnés llama en un momento fijo del **ciclo de vida** (*lifecycle*) de una ejecución. Le pasa los datos de ese momento y espera una respuesta: seguir, bloquear con un motivo o seguir con un cambio. El bucle del capítulo 2 no cambia de forma; solo emite «estoy por ejecutar `borrar`» y escucha.

*Diagrama: **Los puntos de gancho en el ciclo de vida de una ejecución.** El tiempo corre de izquierda a derecha por el bucle: inicio de sesión, pedido del usuario, antes de cada herramienta, después de cada herramienta, antes de compactar y al terminar. Cada punto dice qué datos recibe el gancho y qué puede responder. Los ganchos que pueden bloquear van con borde grueso; los que solo observan, punteados.* ([ver el diagrama](https://aaramirez.github.io/arneses/08-validadores.html#08-diagrama-2))

Los momentos más comunes en los arneses del mercado son:

- **Al iniciar la sesión** (*session start*): cargar contexto extra o comprobar que el entorno está listo.
- **Al recibir el pedido** (*user prompt submit*): rechazar pedidos fuera de alcance o agregar información antes de que los vea el modelo.
- **Antes de la herramienta** (*pre-tool use*): el lugar natural de los validadores previos. Puede bloquear la llamada y explicar por qué.
- **Después de la herramienta** (*post-tool use*): validadores posteriores, formateo automático, registro.
- **Antes de compactar** (*pre-compact*): guardar algo que no debe perderse en el resumen (capítulo 5).
- **Al terminar** (*stop*): validar la respuesta final o impedir que el agente se detenga si faltan pasos, por ejemplo si las pruebas no pasan.

Claude Code, por ejemplo, implementa sus ganchos como programas que reciben la llamada en JSON por la entrada estándar; si el programa termina con el código de salida 2, la herramienta se bloquea y el texto de error vuelve al modelo como explicación. El OpenAI Agents SDK los llama **barreras** (*guardrails*): de entrada, de salida y de herramienta, y cuando una se activa dispara un **cable trampa** (*tripwire*) que detiene la ejecución. La palabra cambia, la pieza es la misma.

En el arnés del curso, un validador es un gancho con contrato:

```
type Momento = "inicio" | "pedido" | "antes_herramienta" | "despues_herramienta"
             | "antes_compactar" | "fin";

type Veredicto =
  | { tipo: "seguir" }
  | { tipo: "bloquear"; motivo: string }                 // vuelve al modelo como error
  | { tipo: "corregir"; argumentos: unknown; nota: string } // cambio determinista y registrado
  | { tipo: "escalar"; motivo: string };                 // pasa a una persona (capítulo 9)

interface Gancho {
  nombre: string;
  momento: Momento;
  aplicaA?: string[];                 // herramientas a las que se engancha; vacío: todas
  clase: "determinista" | "modelo";
  plazoMs: number;                    // un gancho lento no detiene el bucle para siempre
  revisar(e: { llamada?: Bloque; resultado?: Bloque; mensajes: Mensaje[] }): Promise<Veredicto>;
}
```

Fíjate en el `plazoMs`. Un gancho es código que corre en el camino crítico de cada acción: si se cuelga, se cuelga el agente. El arnés le pone un límite de tiempo y decide qué pasa si se vence. Para un gancho que protege algo, la respuesta segura es **cerrar ante la falla** (*fail closed*): si el validador no contestó, la acción no pasa.

Ahora escribe uno. El gancho más clásico de un agente de código es el que impide borrar fuera de la carpeta del proyecto, y es más difícil de lo que parece.

> **Laboratorio interactivo: Escribe un gancho que impide borrar fuera de la carpeta de trabajo**
>
> Elige cómo compara tu gancho la ruta pedida con la carpeta de trabajo, encendiendo o apagando cada técnica. Diez pedidos de borrado pasan por el gancho: mira cuáles bloquea, cuáles deja pasar y cuáles se le escapan. La meta es 10 de 10 sin bloquear lo que sí se puede borrar.
>
> Carpeta de trabajo: `/home/ana/proyecto`. Carpeta personal: `/home/ana`. Dentro del proyecto, `datos` es un enlace simbólico a `/mnt/compartido/datos`.
>
> Se usa en la página: https://aaramirez.github.io/arneses/08-validadores.html#08-lab-2

Lo que muestra el laboratorio es una lección general: comparar textos no es comparar rutas. `../` sube de carpeta, `~` es la carpeta personal, un **enlace simbólico** (*symbolic link*) apunta a otro lugar y `/proyecto-viejo` empieza con las mismas letras que `/proyecto`. El gancho correcto primero **normaliza** la ruta (resuelve todo eso a una ruta absoluta y real) y después compara carpetas completas. Y aun así, el gancho es una capa: el entorno aislado del capítulo 10 es la que impide el daño si el gancho tiene un hueco.

### Práctica (en la terminal): Corre un gancho previo que impide borrar fuera del proyecto

Vas a correr, en tu computadora y sin borrar nada, un gancho escrito en Python que decide si un borrado se permite. Compara una versión ingenua con una correcta. Necesitas Python 3. Crea una carpeta vacía, entra en ella y guarda este archivo como `gancho.py`:

```
# gancho.py: gancho previo que impide borrar fuera de la carpeta de trabajo (no borra nada)
import os
import sys

TRABAJO = os.path.realpath("proyecto")   # la carpeta de trabajo del agente

def ingenuo(pedida):
    # resuelve ".." pero compara letras y no expande "~": el error más común
    return os.path.normpath(os.path.join(TRABAJO, pedida)).startswith(TRABAJO)

def correcto(pedida):
    # normaliza (~, .., enlaces) y compara carpetas completas
    real = os.path.realpath(os.path.join(TRABAJO, os.path.expanduser(pedida)))
    try:
        return os.path.commonpath([real, TRABAJO]) == TRABAJO
    except ValueError:                      # otra unidad de disco en Windows
        return False

CASOS = ["build/tmp.txt", "src/../dist/app.js", "../secreto.txt",
         "src/../../notas.txt", "../proyecto-viejo/datos.csv", "~/.ssh/id_rsa"]

if len(sys.argv) > 1:                       # modo gancho: una ruta, un código de salida
    ruta = sys.argv[1]
    if correcto(ruta):
        print(f"permitir: {ruta}")
        sys.exit(0)
    print(f"bloquear: {ruta} queda fuera de {TRABAJO}", file=sys.stderr)
    sys.exit(2)                             # 2 = bloquear, como en varios agentes de código

print(f"Carpeta de trabajo: {TRABAJO}\n")
print(f"{'ruta pedida':32} {'ingenuo':10} correcto")
for c in CASOS:
    a = "permite" if ingenuo(c) else "bloquea"
    b = "permite" if correcto(c) else "bloquea"
    print(f"{c:32} {a:10} {b}{'   <- se escapa' if a != b else ''}")
```

Después, en la misma carpeta:

```
# Windows
python gancho.py
python gancho.py ../secreto.txt
echo $LASTEXITCODE
python gancho.py build/tmp.txt
echo $LASTEXITCODE

# macOS y Linux
python3 gancho.py
python3 gancho.py ../secreto.txt
echo $?
python3 gancho.py build/tmp.txt
echo $?
```

1. En la tabla, busca las filas marcadas «se escapa»: son borrados que la versión ingenua deja pasar y la correcta bloquea.
2. Mira la ruta `../proyecto-viejo/datos.csv`: ¿por qué la versión ingenua la permite si está fuera?
3. Corre el gancho con una sola ruta y anota el código de salida: 2 cuando bloquea, 0 cuando permite.
4. Agrega a `CASOS` una ruta absoluta de tu sistema, como `C:/Windows/win.ini` o `/etc/hosts`, y vuelve a correrlo.

**Qué observar:** la versión ingenua ya resuelve `../`, así que atrapa `../secreto.txt`, pero deja escapar dos rutas: `../proyecto-viejo/datos.csv`, porque «proyecto-viejo» empieza con las letras de «proyecto» y la comparación es de letras y no de carpetas, y `~/.ssh/id_rsa`, porque no sabe que la terminal convierte `~` en tu carpeta personal. La correcta normaliza todo primero y compara carpetas completas. El código de salida es la interfaz del gancho: el arnés no necesita entender Python, solo leer 0 o 2 y el motivo. La carpeta `proyecto` ni siquiera tiene que existir, porque el gancho solo razona sobre rutas.

## Validadores deterministas y validadores con modelo

Hasta aquí casi todos los validadores fueron **deterministas**: código que, ante la misma entrada, da siempre el mismo veredicto. Esquemas, rangos, rutas, expresiones regulares, consultas al sistema para verificar un efecto. Son baratos, rápidos y se pueden probar con casos fijos.

Pero hay defectos que el código no ve. ¿El resumen que el agente le va a mandar al cliente tiene un tono agresivo? ¿El correo revela, con otras palabras, información de otro cliente? ¿La respuesta contradice el documento que cita, aunque cite bien? Para eso existen los **validadores con modelo** (*model-based validators*), también llamados **LLM como juez** (*LLM-as-a-judge*, donde LLM es *large language model*, modelo grande de lenguaje): otro llamado a un modelo, con instrucciones cortas y una salida estructurada (`aprueba: sí/no`, `motivo`), que revisa lo que el primero produjo.

*Diagrama: **Validadores deterministas frente a validadores con modelo.** Cada fila es un criterio: qué detectan, costo, tiempo, si dan siempre el mismo veredicto, cómo se prueban y cómo pueden ser engañados. Las barras sugieren el orden de magnitud, no una medición. La última fila dice dónde conviene cada uno: el determinista primero y siempre; el de modelo, solo donde el código no llega.* ([ver el diagrama](https://aaramirez.github.io/arneses/08-validadores.html#08-diagrama-3))

Las reglas para usarlos bien salen de su naturaleza probabilística:

- **El determinista va primero.** Si una regla se puede escribir como código, se escribe como código. El validador con modelo cubre el resto, no reemplaza lo que el código ya resuelve.
- **El juez también se puede engañar.** Lee el mismo texto que el agente, y una inyección de prompts en ese texto puede intentar convencerlo de que todo está bien. Por eso su salida es un veredicto con forma fija, que el arnés interpreta, y nunca texto libre que se ejecuta.
- **Tiene falsos positivos y falsos negativos.** Un **falso positivo** (*false positive*) bloquea algo que estaba bien; un **falso negativo** (*false negative*) deja pasar algo malo. Se miden con un conjunto de casos etiquetados, como cualquier clasificador, y la medición se repite al cambiar el modelo juez (capítulo 15).
- **Cuesta en cada acción.** Un juez en cada llamada a herramienta puede duplicar el costo y el tiempo de la tarea. Se pone donde el riesgo lo justifica: la respuesta que sale a un cliente, no cada lectura de un archivo.

### Práctica (en el navegador): Compara los ganchos de dos arneses del mercado

Vas a leer la documentación pública de dos arneses y ubicar en cada uno los momentos y las respuestas de este capítulo. Abre la [guía de ganchos de Claude Code](https://docs.claude.com/en/docs/claude-code/hooks) y la [guía de barreras del OpenAI Agents SDK](https://openai.github.io/openai-agents-python/guardrails/).

1. En Claude Code, haz una lista de los eventos de gancho. Empareja cada uno con un punto de la figura de los puntos de gancho de este capítulo.
2. Busca qué código de salida bloquea una herramienta y a dónde va el mensaje de error.
3. En el Agents SDK, encuentra los tres tipos de barrera (de entrada, de salida y de herramienta) y qué es el *tripwire*.
4. Busca si las barreras de entrada corren en paralelo con el agente o antes que él, y qué consecuencia tiene eso en costo.
5. Para cada arnés, anota si un validador puede ser un programa externo, una función o un llamado a otro modelo.

**Qué observar:** los dos arneses ofrecen la misma pieza con otro nombre: puntos fijos del ciclo de vida donde una revisión puede seguir, bloquear o detener. Uno la expone como programas externos que cualquiera escribe en el lenguaje que quiera; el otro, como funciones dentro del programa. Las páginas cambian con cada versión, así que confía en lo que encuentres tú.

## Cuando un validador falla: reintentar, corregir o escalar

Un validador que dice «no» todavía no resolvió nada. Falta decidir qué pasa con la tarea, y hay cuatro salidas, de la más suave a la más dura:

1. **Reintentar** (*retry*). El error vuelve al modelo como resultado de la herramienta, con un mensaje que diga qué falló y cómo arreglarlo: «el monto 4800 supera el cobro original de 48,00; revisa el separador decimal». Un buen mensaje es la mitad de la corrección. Un mensaje vago («entrada inválida») produce el mismo error otra vez.
2. **Corregir** (*repair*). Si el arreglo es obvio y seguro, el propio arnés lo aplica: quitar un espacio al final de una ruta, convertir `"48,00"` en `48.00`, ordenar los campos de un JSON. La corrección se registra, y solo se permite para cambios que no alteran la intención.
3. **Escalar** (*escalate*). Si el defecto no se puede corregir solo o el riesgo es alto, la acción pasa a una persona: el servicio de interacción humana del capítulo 9.
4. **Abortar** (*abort*). Si la violación es grave (un intento de leer secretos, una inyección detectada), la ejecución se detiene y queda una alerta.

*Diagrama: **Qué hacer cuando un validador dice que no.** Se lee de arriba abajo como un árbol de decisión. Primero: ¿es grave? Si sí, se aborta. Si no: ¿hay una corrección determinista segura? Si sí, el arnés corrige y registra. Si no, el error vuelve al modelo con un mensaje que dice cómo arreglarlo, hasta un máximo de reintentos. Al agotarse, se escala a una persona. A la derecha, el contador de reintentos de cada llamada.* ([ver el diagrama](https://aaramirez.github.io/arneses/08-validadores.html#08-diagrama-4))

El punto delicado es el **límite de reintentos**. Sin él, un modelo terco y un validador estricto entran en un bucle que solo se corta cuando se acaba el presupuesto. El arnés cuenta los rechazos por llamada y por validador, y a la tercera vez escala o aborta. Ese contador es otro dato que va al registro: un validador que rechaza mucho es una señal de que la herramienta está mal descrita, o de que la regla es demasiado estricta.

> **Un caso real.** Un equipo que operaba un agente interno de facturación agregó un validador de rango al reembolso: el monto no podía superar el cobro original. En la primera semana, el validador rechazó decenas de pedidos, y el modelo los reintentaba con el mismo monto. Al mirar el registro vieron por qué: el mensaje de error decía solo «monto inválido». Lo cambiaron por uno que daba el cobro original y el separador decimal esperado, y los reintentos exitosos pasaron a ser casi todos al primer intento. El validador no cambió; cambió lo que le decía al modelo.

La idea que se lleva este capítulo: el arnés no confía en que una acción esté bien porque estaba permitida, ni en que un efecto ocurrió porque la herramienta dijo «ok». Revisa antes, revisa después y revisa lo que entrega, con ganchos que se agregan sin tocar el bucle.

**Validadores a los dos lados de cada acción.**

### Pruébate

- **¿En qué se diferencia una política de un validador?**
  Respuesta: La política decide si la acción se permite, según quién la pide y qué es. El validador decide si la acción, su efecto o la respuesta están bien hechos: forma, rango, alcance, efecto real, citas y reglas del dominio.
- **¿Por qué no basta con que la herramienta devuelva «ok»?**
  Respuesta: Porque el texto del resultado no prueba el efecto. El validador posterior mira el mundo de nuevo (vuelve a leer el archivo, consulta el estado del pago, corre las pruebas) y compara con lo esperado.
- **¿Por qué un gancho que compara rutas como texto deja escapar borrados?**
  Respuesta: Porque `../`, `~` y los enlaces simbólicos cambian a dónde apunta una ruta, y una carpeta como `proyecto-viejo` empieza con las mismas letras que `proyecto`. Hay que normalizar la ruta y comparar carpetas completas.
- **¿Qué debe hacer el arnés si un gancho de seguridad no responde a tiempo?**
  Respuesta: Cerrar ante la falla: la acción no pasa. Por eso cada gancho tiene un plazo y una decisión por defecto.
- **¿Cuándo conviene un validador con modelo y qué riesgos trae?**
  Respuesta: Cuando el defecto depende del sentido del texto y el código no lo ve (tono, fugas de información con otras palabras, contradicciones). Cuesta en cada uso, tiene falsos positivos y negativos que hay que medir, y también se puede engañar con una inyección; por eso su salida es un veredicto con forma fija.
- **¿Por qué un validador necesita un límite de reintentos?**
  Respuesta: Porque sin él un modelo que repite el mismo error y un validador que lo rechaza entran en un bucle que solo se corta con el presupuesto. Al agotar los reintentos se escala o se aborta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la sintaxis «JSONPath» o «JSON Pointer» y cómo la usan los mensajes de error de un validador de JSON Schema para decir qué campo falló?
   Pista: busca «JSON Schema output formats».
2. ¿Qué es un ataque TOCTOU (*time of check to time of use*) y por qué afecta a un gancho que revisa una ruta antes de que la herramienta la use?
3. ¿Qué son los enlaces duros (*hard links*) y por qué un gancho que resuelve enlaces simbólicos no los detecta?
4. ¿Qué sesgos conocidos tienen los modelos cuando se usan como jueces, por ejemplo el sesgo de posición o la preferencia por respuestas largas?
   Pista: busca «LLM-as-a-judge bias».
5. ¿Cómo se calculan la precisión y la exhaustividad (*precision* y *recall*) de un clasificador, y cuál de las dos importa más en un validador de seguridad?

### Para saber más

- [Claude Code: hooks](https://docs.claude.com/en/docs/claude-code/hooks) · documentación, en inglés
- [OpenAI Agents SDK: guardrails](https://openai.github.io/openai-agents-python/guardrails/) · documentación, en inglés
- [Understanding JSON Schema](https://json-schema.org/understanding-json-schema) · guía, en inglés
- [OWASP Top 10 para aplicaciones con LLM](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · referencia, en inglés
