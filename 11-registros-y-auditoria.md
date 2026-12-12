---
titulo: "Registros, auditoría y gobierno de datos"
curso: "Cómo construir un arnés"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/arneses/11-registros-y-auditoria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Registros, auditoría y gobierno de datos

*Tarde o temprano alguien va a preguntar qué hizo el agente, por qué y con qué permiso. Este capítulo arma el libro de auditoría que responde sin dudas, las reglas que deciden qué datos se guardan y cuáles nunca salen, y la observabilidad que muestra a cada audiencia lo que le toca ver.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/11-registros-y-auditoria.html.

## Qué registrar de cada turno y de cada acción

Un lunes llega un correo de finanzas: la cliente 4512 recibió dos reembolsos por el mismo cobro, y el agente de atención fue quien los hizo. La pregunta es sencilla: ¿qué pasó? Para contestarla no basta con saber que el agente «llamó a `reembolsar`». Hace falta saber quién pidió la tarea, qué vio el modelo en ese turno, qué propuso, qué regla lo permitió, en qué versión estaba esa regla, quién aprobó (si alguien aprobó) y qué respondió el sistema de cobros. Si falta una sola de esas piezas, la respuesta es una suposición.

El capítulo 6 armó el bus de eventos, y es tentador pensar que con eso alcanza. No alcanza, porque en un arnés serio conviven **tres señales distintas**, cada una con su propósito, su público y sus reglas:

- Los **eventos** (*events*) **observan**: cuentan lo que pasa para que la interfaz, los costos o las alertas reaccionen. Si un suscriptor se cae, el evento se pierde para él y el agente sigue. Son útiles, pero no son prueba de nada.
- Las **trazas** (*traces*) y la **telemetría** (*telemetry*) **diagnostican**: cuánto tardó cada paso, dónde falló, cuántos tokens gastó. Están pensadas para ingeniería y operación, se muestrean, se recortan y se borran en semanas.
- Las **entradas de auditoría** (*audit records*) **prueban**: qué se decidió, quién lo decidió, bajo qué regla y con qué versión de cada pieza. No se muestrean, no se editan y se guardan el tiempo que diga la norma.

> **Imagínalo así.** Un avión comercial lleva varias cosas que registran el vuelo. Las pantallas de la cabina muestran todo en vivo a los pilotos; los sistemas de mantenimiento guardan datos del motor para el taller; y la caja negra, naranja y blindada, guarda lo esencial para reconstruir un accidente. Nadie diseña la caja negra para que se vea bonita ni para que el taller la consulte cada día: la diseñan para que sobreviva y para que nadie la pueda reescribir. El libro de auditoría es la caja negra del agente.

*Diagrama: **Tres señales, tres propósitos.** Cada columna es una señal del arnés: eventos, trazas y auditoría. Lee las filas de arriba abajo: para qué sirve cada una, quién la consume, si puede perderse, si se recorta según la audiencia y cuánto tiempo se guarda. La columna de auditoría es la única que no se puede perder ni editar: por eso no se mezcla con las otras dos, aunque nazcan del mismo momento.* ([ver el diagrama](https://aaramirez.github.io/arneses/11-registros-y-auditoria.html#11-diagrama-1))

¿Qué se registra en el libro de auditoría? No todo lo que pasa, sino cada **decisión crítica**: la admisión de una tarea, cada decisión de política, cada aprobación o rechazo humano, cada uso de una credencial, cada efecto real en un sistema externo, cada traspaso, y también cada **cambio de configuración**: una regla editada, una herramienta nueva, un modelo distinto. Lo último se olvida a menudo, y es justo lo que hace falta cuando la pregunta es «¿por qué ayer sí se permitía y hoy no?».

Cada entrada responde seis preguntas: **quién** (la identidad verificada del actor y en nombre de quién actuaba, capítulo 7), **qué** (la acción, con sus argumentos o un resumen de ellos), **por qué** (la regla que decidió y su resultado), **cuándo**, **dónde** (ejecución, paso y traza) y **con qué versiones**. Esta última es la que convierte un registro en evidencia. Se llama **fijar versiones** (*version pinning*): la entrada guarda la versión exacta del agente, de las instrucciones, de la política, de la configuración del modelo y del contrato de la herramienta en el instante de la decisión. Si la regla cambia mañana, la entrada sigue diciendo contra qué regla se decidió hoy.

```
interface EntradaAuditoria {
  id: string;
  secuencia: number;               // posición en el libro: 1, 2, 3…
  tipo: "admision" | "politica" | "aprobacion" | "credencial"
      | "efecto" | "traspaso" | "configuracion";
  actor: string;                   // identidad verificada: persona, agente o servicio
  enNombreDe?: string;             // la persona para quien trabajaba el agente
  sujeto: string;                  // referencia a la decisión: "decision:pol-5531"
  resultado: string;               // "permitir", "aprobada", "cobro #2"…
  versiones: { agente: string; instrucciones: string; politica: string;
               modelo: string; herramienta?: string };
  ejecucion?: string; paso?: number; traza?: string;
  momento: string;
  hashAnterior: string;            // la cadena de la sección siguiente
  hash: string;
}
```

Fíjate en dos decisiones de diseño. La primera: la entrada no tiene ningún campo de estado, como «pendiente» o «verificada». Un registro que puede cambiar de estado invita a escribirle encima. La segunda: `sujeto` es una referencia a la decisión original, no una copia. El libro de auditoría prueba que la decisión ocurrió y con qué versiones; la decisión completa sigue viviendo donde nació.

## El libro de auditoría: registros que no se pueden alterar

Un registro que un administrador puede editar con un `UPDATE` no prueba nada ante una auditora, ni ante un juez, ni ante el propio equipo cuando hay un incidente y alguien tiene interés en que la historia sea otra. El **libro de auditoría** (*audit ledger*) es la pieza que garantiza que lo escrito no se cambia, y lo hace con tres capas.

> **Imagínalo así.** Piensa en el libro de actas de una notaría, con las páginas numeradas y cosidas. Si alguien arranca una página, se nota el salto en la numeración. Si alguien reescribe un acta, tendría que reescribir también la firma y el sello de cada acta posterior, que remite a la anterior. Y una vez al mes, la notaría deposita una copia del índice en un archivo público que no controla. Para falsificar una página habría que falsificar el libro entero y el archivo público.

**Primera capa: solo agregar** (*append-only*). El libro solo tiene una operación de escritura, agregar al final. No hay función para actualizar ni para borrar, ni en el código ni en los permisos de la base de datos: la cuenta con la que escribe el arnés no tiene permiso de `UPDATE` ni de `DELETE` sobre esa tabla. Y la escritura es obligatoria: si el libro no puede registrar una decisión crítica, la acción no ocurre. Un efecto sin su entrada de auditoría es justo lo que el libro existe para impedir.

**Segunda capa: la cadena de hashes** (*hash chain*). Cada entrada guarda un **hash** (*hash*, resumen criptográfico), una huella de pocos caracteres calculada a partir de su contenido con una función como SHA-256, y además el hash de la entrada anterior. Si alguien cambia una coma en la entrada 3, su hash ya no coincide; y como la entrada 4 guardaba el hash viejo de la 3, la cadena se rompe desde ese punto hasta el final. Verificar el libro es recorrerlo y recalcular.

```
function agregar(libro: EntradaAuditoria[], nueva: Omit<EntradaAuditoria, "secuencia" | "hashAnterior" | "hash">) {
  const anterior = libro.at(-1);
  const entrada = { ...nueva, secuencia: (anterior?.secuencia ?? 0) + 1,
                    hashAnterior: anterior?.hash ?? "0".repeat(64) };
  entrada.hash = sha256(canonico(entrada));   // JSON con las claves en orden fijo
  libro.push(entrada);                         // la única escritura posible
  return entrada;
}

function verificar(libro: EntradaAuditoria[]): number | null {
  let previo = "0".repeat(64);
  for (const e of libro) {
    const { hash, ...resto } = e;
    if (e.hashAnterior !== previo || sha256(canonico(resto)) !== hash) return e.secuencia;
    previo = hash;
  }
  return null;                                 // null: la cadena está íntegra
}
```

**Tercera capa: el anclaje** (*anchoring*). La cadena tiene un punto débil: quien controla toda la base de datos podría cambiar una entrada y recalcular todos los hashes siguientes. Para cerrar ese hueco, cada cierto tiempo (cada hora, cada día) el arnés toma el hash de la última entrada y lo deposita **fuera de su alcance**: lo firma con una clave que el equipo de operación no tiene, lo escribe en un almacenamiento de otra cuenta o lo publica en un sistema externo. Si alguien recalcula la cadena, el último hash ya no coincide con el anclado. Los registros de transparencia de certificados de la web funcionan con una idea parecida, a gran escala.

*Diagrama: **La cadena de hashes y su anclaje.** Cada bloque es una entrada del libro, con su contenido, el hash de la entrada anterior y su propio hash. Las flechas muestran que cada entrada remite a la anterior. En la entrada 3 alguien cambió el monto: su hash ya no coincide y la entrada 4 apunta a un hash que ya no existe, así que todo lo que sigue queda marcado. Abajo, el anclaje: el hash de la entrada 5 depositado fuera del arnés, que delata incluso a quien recalcula la cadena completa.* ([ver el diagrama](https://aaramirez.github.io/arneses/11-registros-y-auditoria.html#11-diagrama-2))

En la práctica, las tres capas se apoyan en infraestructura conocida: tablas con permisos de solo inserción, almacenamiento **WORM** (*write once, read many*, se escribe una vez y se lee muchas) como el bloqueo de objetos de los servicios de almacenamiento en la nube, y servicios de firma o de sellado de tiempo. El arnés no inventa nada nuevo: aplica a las decisiones del agente lo que los bancos aplican a sus transacciones desde hace décadas. Los hashes y las firmas a fondo están en el curso de [Criptografía](https://aaramirez.github.io/criptografia/temario.html).

Prueba la cadena en el laboratorio. Primero verifícala intacta; después cambia una entrada y mira dónde se rompe; por último, ponte en el lugar de quien quiere esconder el cambio y recalcula todo.

> **Laboratorio interactivo: Altera un registro y mira cómo la cadena de hashes lo detecta**
>
> Elige una entrada y cambia su monto o su resultado, o bórrala. Mira qué hashes dejan de coincidir. Después toca «Recalcular la cadena desde aquí», como haría alguien que quiere esconder el cambio, y enciende el anclaje externo para ver qué lo delata.
>
> Para que el laboratorio sea rápido, el «hash» es un resumen simplificado de 8 caracteres (FNV-1a). Un arnés real usa SHA-256, como la práctica de esta sección.
>
> Se usa en la página: https://aaramirez.github.io/arneses/11-registros-y-auditoria.html#11-lab-2

### Práctica (en la terminal): Arma una cadena de hashes y altérala

Vas a correr en Python 3, sin red, un libro de auditoría mínimo con SHA-256: agrega cinco entradas, lo verifica, cambia un monto y lo verifica otra vez. Crea un archivo `cadena.py` con este contenido:

```
# cadena.py: un libro de auditoría mínimo con cadena de hashes (sin red)
import hashlib
import json

def canonico(d):
    return json.dumps(d, sort_keys=True, ensure_ascii=False).encode()

def agregar(libro, datos):
    anterior = libro[-1]["hash"] if libro else "0" * 64
    e = {"secuencia": len(libro) + 1, "hashAnterior": anterior, **datos}
    e["hash"] = hashlib.sha256(canonico(e)).hexdigest()
    libro.append(e)

def verificar(libro):
    previo = "0" * 64
    for e in libro:
        resto = {k: v for k, v in e.items() if k != "hash"}
        if e["hashAnterior"] != previo or hashlib.sha256(canonico(resto)).hexdigest() != e["hash"]:
            return f"rota en la entrada {e['secuencia']}"
        previo = e["hash"]
    return "íntegra"

libro = []
agregar(libro, {"tipo": "admision", "actor": "ana", "resultado": "admitida"})
agregar(libro, {"tipo": "politica", "actor": "arnes", "resultado": "permitir", "politica": "v12"})
agregar(libro, {"tipo": "efecto", "actor": "agente-atencion", "resultado": "reembolso 25.00 a 4512"})
agregar(libro, {"tipo": "efecto", "actor": "agente-atencion", "resultado": "correo enviado a 4512"})
agregar(libro, {"tipo": "configuracion", "actor": "ops-3", "resultado": "politica v13 publicada"})

for e in libro:
    print(e["secuencia"], e["hash"][:12], "<-", e["hashAnterior"][:12], e["resultado"])
ancla = libro[-1]["hash"]
print("verificación:", verificar(libro), "| ancla:", ancla[:12])

libro[2]["resultado"] = "reembolso 250.00 a 4512"          # alguien cambia el monto
print("después de cambiar la entrada 3:", verificar(libro))

for i in range(2, len(libro)):                              # y recalcula todo para esconderlo
    libro[i]["hashAnterior"] = libro[i - 1]["hash"]
    resto = {k: v for k, v in libro[i].items() if k != "hash"}
    libro[i]["hash"] = hashlib.sha256(canonico(resto)).hexdigest()
print("después de recalcular:", verificar(libro))
print("¿coincide con el ancla?", libro[-1]["hash"] == ancla)
```

Después, en la misma carpeta:

```
# Windows
python cadena.py

# macOS y Linux
python3 cadena.py
```

1. Mira la primera tabla: cada hash nuevo empieza distinto, y la columna de la derecha repite el hash de la fila anterior.
2. Anota en qué entrada se rompe la cadena después del cambio de monto.
3. Mira las dos últimas líneas: la cadena recalculada parece íntegra, pero el último hash ya no coincide con el ancla.
4. Cambia en el script `250.00` por `25.00` (el valor original) y vuelve a correrlo: ¿qué dice ahora la verificación después del cambio?

**Qué observar:** un cambio mínimo en una entrada cambia su hash por completo, y la verificación señala exactamente dónde está la alteración. Recalcular la cadena engaña a la verificación interna, no al ancla guardada aparte: por eso el anclaje vive fuera del alcance de quien opera el arnés. El resultado es el mismo en cualquier sistema, porque SHA-256 es una norma.

## Reconstruir y repetir una ejecución

Volvamos al reembolso doble de la cliente 4512. Con el libro de auditoría, el diario de pasos del capítulo 6 y la sesión guardada, la investigación ya no es arqueología: es seguir un hilo. El hilo es el **identificador de traza** (*trace id*) y el número de ejecución, que aparecen en cada entrada.

Reconstruir una ejecución tiene tres pasos:

1. **Ordenar**. Se filtran del libro todas las entradas de la ejecución y se ponen en secuencia. Ahí aparece la línea de tiempo de decisiones: quién pidió, qué se admitió, qué propuso el modelo, qué decidió la política, qué efectos ocurrieron.
2. **Ver lo que vio el modelo**. Para cada turno, la sesión guarda el contexto ensamblado, o una referencia y un hash que prueban cuál fue. Así se responde la pregunta que más importa en un incidente con un agente: ¿el modelo se equivocó con buena información, o hizo lo razonable con información mala?
3. **Reproducir**. Con las respuestas del modelo y los resultados de las herramientas grabados, se vuelve a recorrer la ejecución paso a paso, sin llamar a nada real. Es la reproducción para depurar del capítulo 6: ningún efecto se repite.

*Diagrama: **El flujo de una reconstrucción.** Cinco participantes: la persona que investiga, el libro de auditoría, el gestor de sesiones, el reproductor y el informe. La investigadora pide las entradas de una ejecución, verifica la cadena, pide los contextos de cada turno y reproduce la ejecución con los resultados grabados, sin tocar sistemas reales. A la derecha, las fases: ordenar, ver lo que vio el modelo, reproducir e informar.* ([ver el diagrama](https://aaramirez.github.io/arneses/11-registros-y-auditoria.html#11-diagrama-3))

La parte difícil de una reconstrucción no es técnica: es distinguir la **causa** de los **síntomas**. En un incidente típico hay varias entradas que «se ven mal»: el segundo cobro, el correo que confirmaba el reembolso, la alerta de finanzas. Todas son consecuencias. La causa suele estar antes y verse inocente: una herramienta declarada con política de repetición «segura» cuando no lo era, un contexto que trajo el ticket de otro cliente, una regla que alguien cambió el viernes. Por eso los cambios de configuración van al mismo libro: sin ellos, la causa queda fuera del hilo.

> **Laboratorio interactivo: Reconstruye una ejecución desde el libro de auditoría y encuentra la acción que causó el error**
>
> Elige un incidente. Lee las entradas del libro en orden, filtra por tipo de actor y toca la entrada que crees que causó el problema. El laboratorio te dice si encontraste la causa, un síntoma o una entrada que estaba bien, y por qué.
>
> Se usa en la página: https://aaramirez.github.io/arneses/11-registros-y-auditoria.html#11-lab-1

> **Un caso real.** Un equipo que operaba un agente de reembolsos recibió una pregunta de su área de cumplimiento: ¿con qué regla se habían aprobado los reembolsos de un trimestre por encima de cierto monto? Los registros decían «política: permitir» en cada caso, pero las políticas se editaban en el mismo archivo y nadie sabía qué decía ese archivo tres meses antes. Tardaron semanas en reconstruirlo desde el historial del repositorio y correos. Después agregaron la versión de la política, de las instrucciones y del modelo a cada entrada de auditoría, y registraron cada publicación de reglas como una entrada más. La siguiente pregunta de cumplimiento se respondió con una consulta.

## Retención e identidad en los registros

Guardar todo para siempre parece lo más seguro, y es un error. Los registros de un agente están llenos de datos personales: nombres, montos, conversaciones con clientes. Muchas leyes de protección de datos piden guardarlos **solo el tiempo necesario**, y otras normas, de finanzas o de salud, piden guardar ciertos registros **por lo menos** varios años. El arnés tiene que cumplir las dos cosas a la vez, y para eso cada tipo de dato lleva su **política de retención** (*retention policy*):

- Las **trazas** con contenido: días o pocas semanas. Sirven para depurar, no para recordar.
- Las **sesiones** con las conversaciones: lo que diga el negocio, por ejemplo meses.
- El **libro de auditoría**: años, según la norma que aplique.
- Una **retención por orden legal** (*legal hold*): cuando hay un litigio o una investigación, se suspende el borrado de lo que toca al caso, aunque su plazo ya haya vencido. La suspensión tiene precedencia sobre cualquier plazo.

Una regla más, que viene de la ejecución durable: el diario de una ejecución no se evalúa para borrarse mientras esa ejecución pueda necesitarlo para recuperarse. Borrar el diario de una tarea que está esperando una aprobación de dos días sería romper el arnés para cumplir un plazo.

Aparece entonces un choque: el libro de auditoría no se puede alterar, pero una persona tiene derecho a que se borren sus datos. La salida es no meter los datos personales en el libro. La entrada guarda un **seudónimo** (*pseudonym*), un identificador que no dice quién es la persona, y una referencia al dato; el dato vive aparte, cifrado con una clave propia de esa persona. Para «borrar» a la persona se destruye su clave, y el dato queda ilegible para siempre sin tocar la cadena. Esta técnica se conoce como **borrado criptográfico** (*crypto-shredding*).

> **En la práctica.** Cuando se diseña la entrada de auditoría, conviene preguntar campo por campo: «¿esto lo necesita una auditora dentro de cinco años, o lo necesita un ingeniero esta semana?». El monto, la regla y la versión van al libro. El texto completo de la conversación va a la sesión, con su propia retención, y el libro guarda solo su hash. Si la entrada de auditoría empieza a parecerse a una traza, es señal de que se están mezclando las dos señales.

La identidad merece el mismo cuidado. Una entrada que dice «actor: agente-atencion» no alcanza: el agente actúa siempre **en nombre de alguien** (capítulo 7), y la aprobación la dio una persona con identidad verificada (capítulo 9). Por eso cada entrada guarda las dos identidades, la del actor y la de la persona para quien trabajaba, ambas tomadas del sistema de identidad y nunca de lo que diga un texto. Cuando la tarea viene de otro agente, la cadena de identidades llega hasta la persona que la originó, un tema que vuelve en el capítulo 13.

## El motor de gobierno de datos: clasificación y datos que no salen

Hasta aquí el capítulo habla de lo que el arnés guarda **sobre** el agente. Falta lo que el agente **toca**: las facturas, los contratos, la nómina, los datos de salud. El capítulo 7 decide si una persona puede ver un dato; el capítulo 5 decide si un dato es relevante para el turno. Ninguno de los dos responde una tercera pregunta: **¿qué reglas viajan con este dato?** ¿Puede ir al proveedor del modelo? ¿Puede quedar en una traza? ¿Cuánto tiempo puede guardarse? ¿Puede salir del país? Esa es la tarea del **motor de gobierno de datos** (*data governance engine*).

> **Imagínalo así.** En un hospital, cada expediente lleva una etiqueta de color en la tapa: blanco, amarillo, rojo. La etiqueta no dice quién lo puede abrir (eso lo decide el sistema de acceso), sino cómo se trata: si puede salir del edificio, si se puede fotocopiar, cuándo se destruye. La etiqueta va pegada al expediente y lo acompaña a cualquier oficina. Nadie la decide en el pasillo según lo que le parezca el contenido.

La pieza central es la **etiqueta de gobierno** (*governance label*): un registro que acompaña a cada dato desde que entra al arnés. Lleva el **nivel de clasificación** (*data classification*), por ejemplo público, interno, confidencial o restringido; el requisito de **residencia** (*data residency*), dónde puede procesarse o guardarse; su plazo de retención y si tiene una retención por orden legal; y de dónde vino, su **linaje** (*lineage*).

```
type Clasificacion = "publico" | "interno" | "confidencial" | "restringido";

interface EtiquetaDeGobierno {
  sujeto: string;                 // el dato al que acompaña: "resultado:consultar_cobros#7"
  clasificacion: Clasificacion;   // nunca un "esSensible: boolean"
  residencia?: string;            // p. ej. "solo-region-local"
  retencionHasta?: string;
  ordenLegal: boolean;            // suspende cualquier borrado
  linaje?: string;                // de qué fuente o transformación viene
}
```

Lo importante es **quién pone la etiqueta**: la fuente, no el modelo. La herramienta que consulta el CRM sabe que sus resultados son confidenciales y lo declara en su contrato; el conector de documentos lee la clasificación que el documento ya trae. El modelo nunca decide si algo es sensible, por la misma razón por la que no decide los permisos.

Con la etiqueta puesta, el motor se consulta en cada frontera por la que el dato quiere pasar:

- **Al contexto**: ¿este dato puede ir al proveedor de modelos configurado? Un dato restringido con residencia local no puede ir a un modelo que corre en otra región; el arnés elige otro modelo a través de la puerta del capítulo 4, o lo deja fuera.
- **A la respuesta**: ¿la audiencia de esta conversación puede ver este nivel? En un canal público, el techo baja.
- **A los registros y trazas**: ¿se guarda el contenido, un resumen, un hash o nada?
- **Al exterior**: ¿esta herramienta puede enviarlo afuera? Un correo a un dominio externo con datos confidenciales se bloquea, lo pida quien lo pida. A esta defensa se le llama **prevención de fuga de datos** (*DLP*, *data loss prevention*).

La etiqueta se hereda: un resumen hecho a partir de un dato confidencial es confidencial, y un dato que combina dos fuentes toma la clasificación más alta. Así una compactación del capítulo 5 no sirve para «lavar» un dato.

*Diagrama: **La etiqueta que viaja con el dato.** A la izquierda, la fuente (el CRM) entrega el resultado con su etiqueta «confidencial, residencia local». En cada frontera, marcada con un rombo, el motor de gobierno decide: al contexto pasa solo hacia el modelo de la región local, a la traza llega solo un hash, a la respuesta llega completo porque la audiencia es privada, y el correo a un dominio externo se bloquea. Abajo, el libro de auditoría registra cada decisión del motor.* ([ver el diagrama](https://aaramirez.github.io/arneses/11-registros-y-auditoria.html#11-diagrama-4))

Las leyes de protección de datos y las obligaciones que imponen están en el curso de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). Aquí lo que importa es la arquitectura: las reglas viven en el arnés, se aplican en cada frontera y no dependen de que el modelo se porte bien.

## Observabilidad por audiencia: ingeniería, operación y cumplimiento

El último problema es de público. Ingeniería quiere trazas detalladas para encontrar por qué un turno tardó doce segundos. Operación quiere tableros: ejecuciones por minuto, tasa de error, gasto por hora, aprobaciones pendientes. Cumplimiento quiere el libro de auditoría, con identidades y versiones, y nada más. Y la persona que usa el agente quiere ver en la interfaz qué está haciendo, sin ver los datos de otros. Darles a todos la misma vista es darles a todos demasiado.

La **observabilidad por audiencia** (*audience-scoped observability*) aplica a la telemetría la misma idea que el gobierno de datos aplica a todo lo demás: cada destino tiene un **techo de captura** (*capture ceiling*), la clasificación máxima que puede recibir y si recibe el contenido o solo la forma. La regla clave es **recortar antes de enviar**: cada destino recibe el registro ya recortado. Lo que su techo excluyó nunca le llegó, así que no hay forma de recuperarlo desde ahí, ni por error ni por un acceso indebido.

La audiencia de la sesión también importa, en las dos direcciones. Si la conversación es pública, por ejemplo un canal abierto, baja el techo de lo que el agente puede responder. Si es privada, por ejemplo una persona hablando de su salud, baja el techo de lo que ven los operadores en las trazas. Si el canal no dice cuál es su audiencia, el arnés asume lo más restrictivo en las dos.

Para las trazas, el estándar del mercado es **OpenTelemetry**, un proyecto abierto que define cómo se describen y se envían trazas, métricas y registros. Tiene **convenciones semánticas** (*semantic conventions*) específicas para IA generativa: nombres fijos para el modelo pedido, los tokens usados, la herramienta ejecutada o el agente invocado. Con ellas, las trazas del agente se ven en las mismas herramientas que el resto de los sistemas. La observabilidad en general, con sus métricas, alertas y tableros, está en el curso de [DevOps](https://aaramirez.github.io/devops/temario.html).

> **Laboratorio interactivo: Una misma ejecución vista por cada audiencia**
>
> Elige quién mira (ingeniería, operación, cumplimiento o la persona usuaria), la clasificación del dato que tocó el agente y la audiencia de la sesión. Enciende o apaga la captura de contenido. Mira qué campos llegan completos, cuáles como hash y cuáles nunca salen del arnés.
>
> Se usa en la página: https://aaramirez.github.io/arneses/11-registros-y-auditoria.html#11-lab-3

### Práctica (en la terminal): Encuentra qué atributos de una traza de agente son opcionales por privacidad

Vas a descargar, sin instalar nada, la convención de OpenTelemetry para el tramo (*span*) que describe la ejecución de una herramienta, y buscar qué atributos se capturan siempre y cuáles solo si alguien lo activa. Es un archivo de texto de unos 70 KB.

```
# Windows
curl.exe -sL https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/docs/gen-ai/execute-tool.md -o execute-tool.md
findstr /N /C:"Required" execute-tool.md
findstr /N /C:"Opt-In" execute-tool.md
findstr /N /C:"sensitive information" execute-tool.md

# macOS y Linux
curl -sL https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/docs/gen-ai/execute-tool.md -o execute-tool.md
grep -n "Required" execute-tool.md
grep -n "Opt-In" execute-tool.md
grep -n "sensitive information" execute-tool.md
```

1. En la búsqueda de `Required`, fíjate en las primeras líneas: los atributos marcados solo `Required` (sin «Conditionally») son obligatorios en el tramo de una herramienta, como el nombre de la operación y el de la herramienta.
2. En la de `Opt-In`, mira qué atributos solo se capturan si alguien lo activa: los argumentos de la llamada y su resultado.
3. En la última, cuenta cuántas veces el documento advierte que un atributo puede tener información sensible.
4. Compara con el capítulo: ¿qué techo de captura tendría una traza que guarda los argumentos de `reembolsar` de la cliente 4512?

**Qué observar:** la norma separa la forma de la ejecución (qué herramienta, cuánto tardó) de su contenido (con qué datos y qué respondió), y deja el contenido apagado por defecto. Es el techo de captura del capítulo hecho estándar. La convención está en desarrollo y se mudó hace poco a su propio repositorio, así que los nombres pueden cambiar; si la descarga falla, busca el repositorio `semantic-conventions-genai` de OpenTelemetry en GitHub.

La idea que se lleva este capítulo: un agente al que se le confía trabajo real tiene que poder explicarse después, ante quien sea y años más tarde, sin que nadie haya podido retocar la historia. Y los datos que toca llevan sus reglas pegadas, para que ni el modelo ni un registro descuidado las saquen de donde deben estar.

**Auditoría inalterable: todo lo que el agente hizo se puede reconstruir.**

### Pruébate

- **¿En qué se diferencian un evento, una traza y una entrada de auditoría?**
  Respuesta: El evento observa y puede perderse sin que el agente se detenga; la traza diagnostica, se muestrea, se recorta por audiencia y dura poco; la entrada de auditoría prueba qué se decidió, con qué regla y versiones, no se edita y se guarda años.
- **¿Por qué cada entrada de auditoría guarda las versiones de la política, las instrucciones y el modelo?**
  Respuesta: Porque esas piezas cambian. Sin la versión, no se puede saber contra qué regla se decidió en ese momento; con ella, la entrada sigue siendo evidencia aunque la regla se edite después.
- **Si alguien cambia una entrada y recalcula todos los hashes siguientes, ¿cómo se detecta?**
  Respuesta: Con el anclaje: el hash de la última entrada se depositó antes fuera del alcance del arnés (firmado, en otra cuenta o en un sistema externo), y el recalculado ya no coincide.
- **¿Cómo se concilia un libro inalterable con el derecho de una persona a que se borren sus datos?**
  Respuesta: El libro guarda un seudónimo y una referencia, no el dato personal. El dato vive aparte, cifrado con una clave propia de la persona; para borrarlo se destruye la clave (borrado criptográfico).
- **¿Quién pone la etiqueta de clasificación a un dato y por qué no el modelo?**
  Respuesta: La fuente: la herramienta o el conector que lo trae, según su contrato. El modelo es probabilístico y puede ser manipulado; la clasificación tiene que aplicarse con independencia de lo que razone.
- **¿Qué significa «recortar antes de enviar» en la observabilidad por audiencia?**
  Respuesta: Que cada destino de telemetría recibe el registro ya recortado según su techo de captura. Lo que el techo excluyó nunca le llegó, así que no puede recuperarse desde ese destino.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un árbol de Merkle y por qué los registros de transparencia de certificados lo usan en lugar de una cadena simple?
   Pista: busca «Merkle tree Certificate Transparency [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962)».
2. ¿Qué es una autoridad de sellado de tiempo y qué prueba un sello de tiempo según la [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161)?
3. ¿Qué diferencia legal hay entre datos seudonimizados y datos anonimizados en el Reglamento General de Protección de Datos europeo?
   Pista: busca «pseudonymisation vs anonymisation GDPR recital 26».
4. ¿Qué campos tiene el encabezado `traceparent` de la norma W3C Trace Context y cómo viaja un identificador de traza entre servicios?
5. ¿Por qué ciertas normas financieras exigen almacenamiento WORM para algunos registros, y qué dice al respecto la regla 17a-4 de la SEC de Estados Unidos?

### Para saber más

- [OpenTelemetry: convenciones semánticas para IA generativa](https://github.com/open-telemetry/semantic-conventions-genai) · repositorio, en inglés
- [RFC 6962: Certificate Transparency](https://datatracker.ietf.org/doc/html/rfc6962) · norma, en inglés
- [Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) · documentación de un almacenamiento WORM, en inglés
- [NIST SP 800-92: guía de gestión de registros](https://csrc.nist.gov/pubs/sp/800/92/final) · guía, en inglés
