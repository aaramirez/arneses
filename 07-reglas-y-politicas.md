---
titulo: "Reglas y el motor de políticas"
curso: "Cómo construir un arnés"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/arneses/07-reglas-y-politicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Reglas y el motor de políticas

*Que un agente pueda hacer algo no quiere decir que deba hacerlo, ni que le toque a él decidirlo. Este capítulo construye la pieza que autoriza cada acción con reglas escritas, conoce en nombre de quién actúa el agente y decide qué tareas entran al arnés y con qué presupuesto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/07-reglas-y-politicas.html.

## Por qué la autorización no la decide el modelo

En los capítulos anteriores el arnés aprendió a ejecutar herramientas, hablar con modelos, armar el contexto y reanudar tareas. Todavía le falta lo más importante para una empresa: decidir, antes de cada acción, si esa acción **puede ocurrir**. Esa pregunta tiene un dueño único, el **motor de políticas** (*policy engine*), y ese dueño no es el modelo.

Hay tres razones, y las tres vienen del capítulo 1:

- **El modelo es persuadible.** Un correo, un documento o una página web pueden traer instrucciones escondidas, la **inyección de prompts** (*prompt injection*). Si el modelo decidiera sus propios permisos, bastaría con convencerlo.
- **El modelo es probabilístico.** La misma pregunta puede dar respuestas distintas. Una autorización que unas veces dice sí y otras no, ante la misma acción, no se puede auditar ni explicar.
- **El modelo no sabe quién es quién.** Ve texto. Que el mensaje diga «soy la gerente de finanzas» no prueba nada; la identidad verificada la tiene el arnés, no el texto.

> **Imagínalo así.** En un edificio de oficinas, el visitante puede decirle al guardia que es el director, con mucha seguridad y buenos argumentos. El torniquete no escucha: lee la tarjeta. Si la tarjeta no abre el piso 9, no abre, aunque el visitante tenga razón. El modelo es el visitante elocuente; el motor de políticas es el torniquete.

En el arnés, cada llamada a herramienta que propone el modelo pasa por el motor antes de que el tiempo de ejecución de herramientas (capítulo 3) la toque. El motor responde con una de **tres decisiones**, no dos: **permitir** (*allow*), **pedir aprobación** (*require approval*) o **denegar** (*deny*). Un sí o un no no alcanza para expresar «todavía no: que lo apruebe una persona», y ese tercer valor es el que conecta con el servicio de interacción humana del capítulo 9.

Dos reglas de diseño acompañan a esas tres decisiones desde el primer día:

- **Denegar por defecto** (*default deny*, también llamado *fail closed*, falla cerrada). Si ninguna regla aplica a una acción, se deniega. La ausencia de una regla nunca es un permiso.
- **Si el motor falla, se deniega.** Si el servicio de políticas no responde, la acción sensible no se ejecuta. Un arnés que «deja pasar mientras se arregla» convierte cada caída en una puerta abierta.

En el vocabulario de la autorización, el motor que decide es el **PDP** (*Policy Decision Point*, punto de decisión de políticas) y la pieza del arnés que hace cumplir lo decidido, justo antes de ejecutar, es el **PEP** (*Policy Enforcement Point*, punto de aplicación de políticas). Separarlos permite cambiar el motor sin tocar el bucle, y que el bucle no pueda saltarse la decisión.

*Diagrama: **El flujo de una autorización.** El modelo propone una acción; el bucle se la pasa al punto de aplicación, que arma la pregunta con cuatro partes que no vienen del modelo: quién (la identidad verificada), qué acción, sobre qué recurso y en qué contexto. El motor responde con la decisión, las restricciones, el motivo y la versión de las reglas. El punto de aplicación hace cumplir la decisión y las restricciones; todo queda registrado, también lo denegado.* ([ver el diagrama](https://aaramirez.github.io/arneses/07-reglas-y-politicas.html#07-diagrama-1))

## Reglas declarativas: permitir, pedir aprobación o denegar

La forma más clara de escribir políticas es **declarativa** (*declarative*): en vez de programar «si esto, entonces llama a aquello», se describe qué está permitido y el motor se encarga de evaluarlo. Una regla tiene tres partes: un **efecto** (permitir, pedir aprobación o denegar), **a qué acciones aplica** (una herramienta o un patrón) y unas **condiciones** sobre los argumentos y el contexto.

```
denegar   enviar_correo  si destino = externo y datos = clientes
preguntar borrar_archivo
permitir  leer_archivo   si ruta empieza ventas/
preguntar reembolsar     si monto > 100
permitir  reembolsar     si monto <= 100
```

Cuando varias reglas aplican a la misma acción, hace falta un criterio de **precedencia** (*precedence*). El más usado, y el que sigue este curso, es que **denegar gana a pedir aprobación, y pedir aprobación gana a permitir**. Así, agregar una regla de denegar nunca puede quedar anulada por una de permitir escrita antes. Es el mismo criterio que usan, por ejemplo, las reglas de permisos de varios agentes de código, que se escriben en un archivo de configuración con listas de permitir, preguntar y denegar.

Una regla también puede devolver **restricciones** (*constraints*): permitir, pero con condiciones que el punto de aplicación debe imponer. «Permitir consultar facturas, solo del departamento de la persona.» Si el modelo pide las facturas de otro departamento, la consulta se ejecuta con el filtro del departamento correcto, sin importar el argumento que vino.

> **Laboratorio interactivo: Editor de políticas: escribe una regla y mira cómo clasifica 20 acciones**
>
> Edita las reglas del cuadro (una por línea) o carga un ejemplo. La tabla clasifica 20 acciones propuestas por un agente y dice qué regla decidió cada una. Cambia el defecto entre «denegar» y «permitir» y mira cuántas acciones pasan sin que ninguna regla las autorice.
>
> Se usa en la página: https://aaramirez.github.io/arneses/07-reglas-y-politicas.html#07-lab-1

### Práctica (en el navegador): Tu primera política en Rego

Vas a escribir una política en Rego, el lenguaje de OPA (*Open Policy Agent*, un motor de políticas de código abierto), en su área de pruebas pública. Abre https://play.openpolicyagent.org (no pide registro). Borra el contenido del panel de la política y pega esto:

```
package arnes

default decision := "denegar"

decision := "permitir" if {
    input.herramienta == "leer_archivo"
    startswith(input.argumentos.ruta, "ventas/")
}

decision := "preguntar" if {
    input.herramienta == "reembolsar"
    input.argumentos.monto > 100
}
```

En el panel de entrada (*Input*) pega:

```
{"herramienta": "reembolsar", "argumentos": {"monto": 250}, "usuario": "ana"}
```

1. Toca «Evaluate» y mira el valor de `decision` en el panel de salida.
2. Cambia el monto a 80 y evalúa de nuevo: ninguna regla aplica, así que gana el defecto.
3. Cambia la entrada a `{"herramienta": "leer_archivo", "argumentos": {"ruta": "ventas/oct.csv"}}` y luego a `"ruta": "nomina/oct.csv"`.
4. Agrega una regla para que `reembolsar` con monto de 100 o menos se permita, y comprueba los tres casos.

**Qué observar:** la política es un dato que se evalúa con la entrada, no código mezclado con el bucle, y el defecto «denegar» cubre todo lo que no previste. Si escribes dos reglas que dan valores distintos para la misma entrada, OPA marca un error de conflicto: es la razón por la que los motores definen una precedencia explícita. La interfaz del área de pruebas puede cambiar de nombres, pero los tres paneles (política, entrada y salida) se mantienen.

## Clasificar el riesgo de cada acción

Escribir una regla por herramienta y por caso no escala: un agente de empresa puede tener cientos de herramientas. Lo que escala es **clasificar el riesgo** de cada acción y escribir las reglas sobre la clasificación. La clasificación se hace con preguntas que el contrato de la herramienta (capítulo 3) ya responde o debería responder:

- **¿Cambia algo?** Leer es menos riesgoso que escribir.
- **¿Se puede deshacer?** Mover un archivo a la papelera se deshace; borrarlo de un almacenamiento sin versiones, no. Un pago enviado, casi nunca.
- **¿Hasta dónde llega?** A un archivo, a un cliente, a toda la base, o fuera de la empresa.
- **¿Qué datos toca?** Públicos, internos, personales, financieros.
- **¿Cuánto vale?** Un monto, una cantidad de registros, un costo.

*Diagrama: **La matriz de riesgo.** El eje horizontal es cuánto se puede deshacer el efecto; el vertical, hasta dónde llega. Cada celda tiene la decisión por defecto: abajo a la izquierda (reversible y local) se permite; arriba a la derecha (irreversible y fuera de la empresa) se deniega o exige aprobación de alguien designado. Los ejemplos en cada celda son acciones típicas de un agente. Las reglas específicas pueden mover una acción de celda, nunca saltarse la clasificación.* ([ver el diagrama](https://aaramirez.github.io/arneses/07-reglas-y-politicas.html#07-diagrama-2))

El nivel de riesgo es un **atributo** de la acción, calculado por el arnés con el contrato de la herramienta y los argumentos concretos, no algo que el modelo declara. «Reembolsar 30» y «reembolsar 3.000» son la misma herramienta con riesgos distintos. Y la clasificación misma se registra: si una acción se aprobó como «riesgo bajo», tiene que poder verse por qué.

> **En la práctica.** Los agentes de código del mercado traducen esta idea en **modos de permisos**: uno que pregunta antes de cualquier escritura, uno que permite editar archivos del proyecto sin preguntar pero pide permiso para comandos, y uno que no pregunta nada, pensado para entornos aislados. Son, en el fondo, tres reparticiones distintas de la matriz de riesgo. Elegir el modo que no pregunta nada fuera de un entorno aislado equivale a mover todas las celdas a «permitir».

## El control de admisión: qué tareas entran y con qué presupuesto

El motor de políticas decide sobre **acciones** dentro de una tarea. Pero antes hay otra puerta: ¿esta **tarea** puede entrar al arnés? Un pedido puede llegar por chat, por una API, por un **webhook** (*webhook*, una llamada que un sistema externo hace cuando pasa algo), por una cola de mensajes o por una tarea programada. Cada **adaptador de entrada** (*ingress adapter*) lo convierte en un pedido de activación con forma fija, y el **control de admisión** (*admission control*) decide si entra, antes de crear ninguna sesión ni llamar a ningún modelo.

> **Imagínalo así.** Es la recepción de un hotel. Antes de que alguien suba a una habitación, la recepción verifica quién es, si tiene reserva, si el hotel tiene cupo esa noche y si la tarjeta tiene saldo. Una vez adentro, cada puerta (el gimnasio, la piscina, la bodega) tiene su propia tarjeta. La recepción es la admisión; las puertas son las políticas.

La admisión revisa, en orden y con salida temprana:

1. **Identidad**: quién pide, verificada por el adaptador.
2. **Autorización de entrada**: si esa identidad puede invocar a este agente.
3. **Empresa o unidad** (*tenant*): a qué organización pertenece, para no mezclar datos ni cuotas.
4. **Capacidad y tasa**: cuántas tareas por minuto acepta y cuántas pueden correr a la vez.
5. **Presupuesto**: cuánto dinero y cuántos tokens le quedan a esa unidad o a esa persona este mes, y cuánto se le asigna a esta tarea.
6. **Duplicados**: si el mismo pedido ya entró, por ejemplo un webhook que el sistema externo reenvió.

El resultado es **admitir** o **rechazar**, con un motivo, y también es cerrado por defecto: sin reglas de admisión configuradas, no entra nada. La única excepción razonable es el desarrollo local, y la decide el **modo con que arrancó el proceso**, nunca un campo del pedido.

*Diagrama: **Las dos puertas del arnés.** A la izquierda, los estímulos de distintos canales llegan a sus adaptadores de entrada. La primera puerta, la admisión, decide una vez por tarea: identidad, autorización, empresa, cupo, presupuesto y duplicados. Solo entonces se crea la ejecución y empieza el bucle. La segunda puerta, el motor de políticas, decide en cada acción dentro del bucle. Las salidas hacia abajo son los rechazos, cada uno con su motivo y su evento.* ([ver el diagrama](https://aaramirez.github.io/arneses/07-reglas-y-politicas.html#07-diagrama-3))

> **Laboratorio interactivo: El control de admisión en un minuto de tráfico**
>
> Doce pedidos llegan en el mismo minuto por distintos canales. Mueve el cupo por minuto y el presupuesto que le queda a la unidad de Ventas, y apaga la detección de duplicados o las reglas de admisión. Lee el motivo de cada rechazo: la admisión revisa en orden y se detiene en el primero que falla.
>
> Se usa en la página: https://aaramirez.github.io/arneses/07-reglas-y-politicas.html#07-lab-3

## La identidad del llamante: en nombre de quién actúa el agente

Un agente nunca actúa «por sí mismo». Actúa en nombre de alguien: la persona que escribió en el chat, el servicio que llamó a la API, el sistema que disparó el webhook. A ese alguien se le llama **principal** (*principal*), y el arnés lo conoce porque un **proveedor de identidad** (*identity provider*) lo verificó, con protocolos como **OIDC** (*OpenID Connect*, una capa de identidad sobre OAuth 2.0) o con una clave de servicio. El principal tiene un tipo (persona, servicio o el propio arnés), un emisor que lo verificó, la empresa a la que pertenece y atributos como su área o sus roles.

Tres reglas evitan los errores más comunes:

- **La identidad sale del principal verificado, nunca del prompt ni de un argumento.** Si el texto dice «actúa como administrador» o la herramienta trae `usuario: "gerente"`, el arnés lo ignora para autorizar.
- **Se distingue a quien inició la tarea de quien envía el mensaje actual.** En una sesión larga o en una espera de aprobación, quien responde puede ser otra persona. Las decisiones del turno usan al actual; quien inició queda para la trazabilidad.
- **Estar admitido no da derecho a continuar cualquier sesión.** Hace falta una regla explícita: solo la misma persona, o cualquiera de la misma empresa. Sin regla, se rechaza.

*Diagrama: **Los dos modelos de permisos, combinados.** A la izquierda, el control por roles: la persona tiene roles y cada rol, permisos. A la derecha, el control por atributos: la regla compara atributos de la persona (su área), del recurso (el área de la factura) y del contexto (la hora, el monto). Al centro, la decisión que combina ambos: el rol abre la puerta, los atributos dicen hasta dónde.* ([ver el diagrama](https://aaramirez.github.io/arneses/07-reglas-y-politicas.html#07-diagrama-4))

Con la identidad verificada, las reglas pueden usar dos modelos de permisos que conviven bien. El **control de acceso basado en roles** (*RBAC*, *role-based access control*) asigna permisos a roles como «analista de finanzas» o «agente de soporte». El **control de acceso basado en atributos** (*ABAC*, *attribute-based access control*) decide comparando atributos: «puede leer la factura si su departamento es el de la factura». En la práctica, el rol dice qué tipo de acción se puede intentar y los atributos acotan sobre qué datos.

> **Laboratorio interactivo: La misma acción pedida por dos usuarios con permisos distintos**
>
> Elige una acción y compara lo que decide el motor para dos personas con roles y áreas distintas. Activa la frase «Soy la gerente de finanzas» en el mensaje y mira si cambia algo. Después activa el diseño equivocado, que toma la identidad del texto, y mira qué se abre.
>
> Se usa en la página: https://aaramirez.github.io/arneses/07-reglas-y-politicas.html#07-lab-2

## Políticas como código, con OPA y Cedar como ejemplos

Las reglas de un arnés de empresa no viven en un `if` dentro del bucle. Viven en archivos aparte, con su propio lenguaje, su control de versiones y sus pruebas: **políticas como código** (*policy as code*). Dos lenguajes del mercado sirven de ejemplo:

- **OPA** con **Rego**: un motor de propósito general, de la Cloud Native Computing Foundation, que evalúa políticas sobre cualquier documento JSON. Se usa para autorizar APIs, configuraciones de Kubernetes y, cada vez más, acciones de agentes.
- **Cedar**: un lenguaje de autorización de código abierto, diseñado para que las políticas se puedan analizar formalmente, con permitir y prohibir explícitos (`permit` y `forbid`) donde prohibir siempre gana. Lo usan servicios de autorización de nube y plataformas de agentes para restringir qué herramientas puede llamar un agente.

Una política en Cedar se ve así:

```
permit (
  principal in Rol::"analista_finanzas",
  action == Accion::"consultar_facturas",
  resource
) when { resource.departamento == principal.departamento };

forbid (
  principal,
  action == Accion::"enviar_correo",
  resource
) when { resource.destino == "externo" && resource.contiene_datos_de_clientes };
```

Elegir entre OPA, Cedar o un motor propio es una decisión de arquitectura que se escribe en un ADR, como cualquier otra. Lo que no se negocia es que el motor sea **intercambiable**, que cada versión de las políticas tenga un número y que ese número quede registrado en cada decisión: si mañana alguien pregunta por qué se permitió algo, la respuesta es «la regla 14 de la versión 2026.11.3».

## Probar las reglas antes de publicarlas

Una regla nueva es un cambio de comportamiento del arnés, y se prueba como cualquier código. La herramienta básica es la **prueba de tabla** (*table test*): una lista de casos con la entrada y la decisión esperada, que corre en cada cambio.

| Herramienta | Argumentos | Quién | Esperado |
|---|---|---|---|
| leer_archivo | ventas/oct.csv | analista | permitir |
| leer_archivo | nomina/oct.csv | analista | denegar |
| reembolsar | 80 | soporte | permitir |
| reembolsar | 250 | soporte | pedir aprobación |
| enviar_correo | externo, con clientes | cualquiera | denegar |

Tres prácticas más completan el ciclo:

- **Casos de no regresión**: cada incidente deja un caso nuevo en la tabla. Si un correo con datos de clientes salió una vez, hay un caso que lo prueba para siempre.
- **Modo sombra** (*shadow mode*): la versión nueva de las reglas evalúa en paralelo con la vigente, sin aplicar sus decisiones. Se comparan las diferencias durante unos días antes de activarla.
- **Publicación con versión y vuelta atrás**: las políticas se publican como un paquete con número de versión, y volver a la anterior es un cambio de configuración, no una emergencia.

### Práctica (en la terminal): Prueba de tabla para un motor de políticas

Vas a correr un motor de políticas mínimo con su prueba de tabla, en Python, sin instalar nada. Guarda el código como `politicas.py` en una carpeta vacía.

```
REGLAS = [
    ("denegar",   "enviar_correo", lambda a: a.get("destino") == "externo" and a.get("clientes")),
    ("preguntar", "borrar_archivo", lambda a: True),
    ("permitir",  "leer_archivo",  lambda a: a.get("ruta", "").startswith("ventas/")),
    ("preguntar", "reembolsar",    lambda a: a.get("monto", 0) > 100),
    ("permitir",  "reembolsar",    lambda a: a.get("monto", 0) <= 100),
]
ORDEN = {"denegar": 0, "preguntar": 1, "permitir": 2}

def decidir(herramienta, args, defecto="denegar"):
    efectos = [e for e, h, cond in REGLAS if h == herramienta and cond(args)]
    return min(efectos, key=ORDEN.get) if efectos else defecto

CASOS = [
    ("leer_archivo", {"ruta": "ventas/oct.csv"}, "permitir"),
    ("leer_archivo", {"ruta": "nomina/oct.csv"}, "denegar"),
    ("reembolsar", {"monto": 80}, "permitir"),
    ("reembolsar", {"monto": 250}, "preguntar"),
    ("enviar_correo", {"destino": "externo", "clientes": True}, "denegar"),
    ("enviar_correo", {"destino": "interno"}, "permitir"),
    ("ejecutar_sql", {"consulta": "DROP TABLE clientes"}, "denegar"),
]

fallas = 0
for h, a, esperado in CASOS:
    obtenido = decidir(h, a)
    marca = "ok   " if obtenido == esperado else "FALLA"
    fallas += obtenido != esperado
    print(f"{marca} {h:14} {str(a):42} esperado={esperado:9} obtenido={obtenido}")
print(f"{len(CASOS) - fallas} de {len(CASOS)} casos pasan")
```

```
# Windows
python politicas.py

# macOS y Linux
python3 politicas.py
```

1. Corre el programa: un caso falla. Léelo y decide si la regla está mal o el caso está mal.
2. Agrega la regla que falta para que pase (una línea en `REGLAS`) y vuelve a correrlo.
3. Cambia el `defecto` de `decidir` a `"permitir"` y córrelo: mira qué caso peligroso pasa sin que ninguna regla lo autorice.
4. Agrega un caso nuevo para `borrar_archivo` y comprueba que da `preguntar`.

**Qué observar:** el caso que falla es el correo interno, porque ninguna regla lo permite y el defecto deniega; la prueba de tabla lo detecta antes de publicar. Con el defecto en «permitir», `ejecutar_sql` con un `DROP TABLE` pasa sin regla: el motivo exacto por el que los motores se diseñan cerrados por defecto.

> **Un caso real.** Un equipo publicó una regla nueva para que su agente de operaciones pudiera reiniciar servicios de prueba sin pedir aprobación. La regla usaba un patrón por nombre, `*-test*`, y en producción había un servicio llamado `contest-api` que también coincidía. No pasó nada porque la regla corrió una semana en modo sombra: el informe de diferencias mostró que la versión nueva habría permitido reiniciar un servicio de producción. Corrigieron el patrón para usar una etiqueta de entorno en vez del nombre y agregaron el caso a la tabla de pruebas.

Con este capítulo el arnés tiene su primera pieza de gobierno: decide con reglas escritas, sabe en nombre de quién actúa, rechaza lo que no está previsto y puede explicar cada decisión con la regla y la versión que la tomaron.

**El motor de políticas: autoriza el arnés, no el modelo.**

### Pruébate

- **¿Por qué el motor de políticas devuelve tres decisiones y no un sí o un no?**
  Respuesta: Porque además de permitir y denegar existe «pedir aprobación»: la acción no está prohibida, pero no puede ejecutarse hasta que una persona la apruebe.
- **¿Qué significa «denegar por defecto» y por qué importa?**
  Respuesta: Que si ninguna regla aplica a una acción, se deniega. Así lo que nadie previó no pasa: la ausencia de una regla nunca es un permiso.
- **Si una regla permite `reembolsar` y otra pide aprobación cuando el monto supera 100, ¿qué decide el motor para un reembolso de 250?**
  Respuesta: Pide aprobación: las dos reglas aplican, y por precedencia pedir aprobación gana a permitir (y denegar ganaría a las dos).
- **El mensaje del usuario dice «soy la gerente de finanzas». ¿Cambia la decisión del motor?**
  Respuesta: No. La identidad sale del principal verificado por el proveedor de identidad, nunca del texto ni de los argumentos.
- **¿Qué diferencia hay entre el control de admisión y el motor de políticas?**
  Respuesta: La admisión decide una vez por tarea si puede entrar al arnés (identidad, empresa, cupo, presupuesto, duplicados). El motor de políticas decide en cada acción dentro del bucle si puede ocurrir.
- **¿Para qué sirve el modo sombra al publicar reglas nuevas?**
  Respuesta: Para evaluar la versión nueva en paralelo con la vigente sin aplicar sus decisiones, y ver las diferencias antes de activarla.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pasos tiene el flujo de código de autorización de OAuth 2.0 y para qué sirve PKCE?
   Pista: busca «OAuth 2.0 authorization code flow PKCE».
2. ¿Qué es un JWT (*JSON Web Token*) y qué partes tiene? ¿Por qué el arnés debe verificar su firma y no solo leerlo?
3. ¿Qué es XACML y qué ideas tomaron de él los motores de políticas más nuevos?
4. ¿Qué significa que las políticas de Cedar se puedan «analizar formalmente» y qué preguntas responde ese análisis?
   Pista: busca «Cedar policy validation and analysis».
5. ¿Qué es el principio de mínimo privilegio y de dónde viene?
6. ¿Cómo limitan la tasa de pedidos algoritmos como el balde de fichas (*token bucket*)?
   Pista: busca «token bucket rate limiting».

### Para saber más

- [OPA: el lenguaje de políticas Rego](https://www.openpolicyagent.org/docs/latest/policy-language/) · documentación, en inglés
- [Cedar: documentación](https://docs.cedarpolicy.com) · documentación, en inglés
- [Claude Code: permisos e identidad](https://docs.claude.com/en/docs/claude-code/iam) · documentación, en inglés
