---
titulo: "El servicio de interacción humana"
curso: "Cómo construir un arnés"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El servicio de interacción humana

*Cuando una regla dice «esto lo decide una persona», el agente tiene que detenerse, explicar qué quiere hacer, esperar horas si hace falta y seguir según la respuesta. Hacer eso bien es un servicio del arnés, no una ventana emergente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html.

## Tipos de interacción: aprobar, elegir, completar y corregir

En el capítulo 7, el motor de políticas aprendió a contestar «pedir aprobación». En el capítulo 8, los validadores aprendieron a «escalar». Las dos respuestas dicen lo mismo: aquí decide una persona. Pero alguien tiene que convertir esa frase en algo real. Pausar la tarea sin perderla, avisarle a la persona correcta por el canal correcto, mostrarle lo necesario para decidir, recibir la respuesta, comprobar que vale y reanudar. Esa pieza es el **servicio de interacción humana** (*human interaction service*), y es lo que se suele llamar **humano en el bucle** (*human-in-the-loop*, HITL).

> **Imagínalo así.** Piensa en un hospital y en la firma del consentimiento antes de una operación. El cirujano no improvisa una hoja: hay un formulario fijo que dice qué se va a hacer, qué riesgos tiene y qué alternativas existen. Si el paciente no puede firmar, hay reglas sobre quién firma por él y qué pasa si nadie aparece. La operación espera, pero no se olvida. El servicio de interacción humana es ese formulario con sus reglas, hecho software.

La primera decisión de diseño es que una persona no solo dice «sí» o «no». Hay cuatro tipos mínimos de interacción, y cada uno tiene su forma de respuesta:

1. **Aprobar** (*approval*): la persona acepta o rechaza una acción concreta. «¿Reembolso US$ 480 a la cliente 4512?» Respuesta: aprobado o rechazado, con un motivo opcional.
2. **Elegir** (*decision*): el agente presenta opciones y la persona escoge. «Encontré dos cobros duplicados, ¿reembolso el de marzo, el de abril o los dos?» Respuesta: una de las opciones ofrecidas, nunca otra.
3. **Completar** (*input*): al agente le falta un dato que solo la persona tiene. «¿Cuál es el número de orden de compra?» Respuesta: un valor, que se valida contra un esquema como cualquier argumento.
4. **Corregir** (*review*): la persona revisa lo que el agente preparó y lo cambia antes de que siga. «Este es el correo para la cliente; edítalo si hace falta.» Respuesta: la versión corregida, que reemplaza a la propuesta.

La diferencia importa porque el arnés valida la respuesta según el tipo. Una aprobación no puede traer un valor; una elección no puede traer una opción que no se ofreció. Es el mismo principio de los validadores, aplicado a lo que entra desde una persona: **negar por defecto** (*default deny*). Una respuesta que no encaja con su solicitud no se acepta solo porque llegó.

*Diagrama: **El flujo de una aprobación.** Siete participantes arriba y el tiempo corriendo hacia abajo. El modelo propone un reembolso, la política responde «pedir aprobación» y el servicio de interacción crea una solicitud persistida; la sesión guarda el estado y el agente se pausa. El canal le lleva la tarjeta a la persona, que responde horas después. El servicio comprueba que la solicitud siga pendiente y que la respuesta sea válida, y solo entonces el bucle se reanuda y la herramienta corre. A la derecha, las fases: proponer, esperar y reanudar.* ([ver el diagrama](https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html#09-diagrama-1))

Observa en el diagrama que el servicio no decide **si** hace falta aprobación (eso es de la política), ni **cómo** se ejecuta la acción aprobada (eso es de la herramienta), ni **por dónde** se le avisa a la persona (eso es de un **adaptador de canal**, *channel adapter*: chat, correo, aplicación móvil o una API). El servicio decide una sola cosa: cómo se representa, se espera y se resuelve una intervención humana. Por eso la misma aprobación puede llegar por chat a una persona y por correo a otra sin cambiar el núcleo.

En código, la solicitud y su resolución son dos registros con forma fija, guardados por el arnés:

```
type TipoInteraccion = "aprobar" | "elegir" | "completar" | "corregir";

interface SolicitudHumana {
  id: string;
  tipo: TipoInteraccion;
  llamadaId: string;          // la llamada a herramienta que la originó
  paraQuien: string[];        // roles o personas que pueden resolverla
  presentacion: Tarjeta;      // lo que ve la persona (siguiente sección)
  opciones?: string[];        // solo para "elegir"
  esquema?: object;           // solo para "completar"
  venceEn: string;            // fecha y hora límite
  siVence: "denegar" | "escalar" | "cancelar_tarea";
  estado: "pendiente" | "resuelta" | "vencida";
}

interface Resolucion {
  solicitudId: string;
  resultado: "aprobada" | "rechazada" | "elegida" | "completada" | "corregida";
  valor?: unknown;            // la opción, el dato o la versión corregida
  motivo?: string;            // vuelve al modelo si se rechaza
  resueltaPor: string;        // identidad verificada, no un nombre escrito
  resueltaEn: string;
}
```

Dos campos merecen atención. `resueltaPor` es una identidad verificada por el sistema de acceso, no un nombre que alguien escribió: es lo que luego permite auditar quién aprobó qué (capítulo 11). Y `siVence` existe desde el principio, porque una solicitud que nadie contesta es el caso normal, no la excepción.

## Presentar la acción: resumen, diferencias y riesgo

Una aprobación solo vale lo que vale la información con que se toma. Si la persona ve «¿Aprobar `reembolsar({"cliente":"4512","monto":480})`?», va a decir que sí sin entender, o va a tener que abrir tres sistemas para entender. Las dos cosas destruyen el valor del control.

La pieza que resuelve esto es la **tarjeta de aprobación** (*approval card*): una presentación fija, armada por el arnés y no por el modelo, con lo que hace falta para decidir en menos de un minuto.

*Diagrama: **Anatomía de una tarjeta de aprobación.** A la izquierda, la tarjeta como la ve la persona; a la derecha, de dónde sale cada parte. El resumen lo propone el modelo, pero los datos, las diferencias, el riesgo y la regla que pidió la aprobación los pone el arnés desde el sistema. Abajo, los botones según el tipo de interacción y el plazo visible.* ([ver el diagrama](https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html#09-diagrama-2))

Una buena tarjeta tiene seis partes:

- **Qué se va a hacer**, en una frase y en lenguaje del negocio: «Reembolsar US$ 480,00 a la cliente 4512 por el cobro duplicado de abril».
- **Las diferencias** (*diff*): el antes y el después. En un cambio de código, las líneas que cambian; en un reembolso, el saldo antes y después; en un correo, el texto completo y los destinatarios.
- **El riesgo y por qué se pide aprobación**: la regla que se activó, por ejemplo «reembolsos mayores de US$ 100 requieren aprobación de finanzas». Esto le dice a la persona qué mirar.
- **El contexto mínimo**: el ticket que originó la tarea, los dos cobros que el agente considera duplicados, con enlace al sistema donde se pueden ver.
- **Qué pasa si rechazas**: la tarea no se cancela necesariamente; el agente recibe el motivo y puede proponer otra cosa.
- **El plazo**: hasta cuándo se espera la respuesta y qué pasa si no llega.

La regla de oro: **el modelo puede redactar el resumen, pero los hechos los pone el arnés**. Los montos, los destinatarios y las diferencias se toman de los argumentos reales de la llamada y del sistema, no de lo que el modelo dice que va a hacer. Si el modelo escribiera la tarjeta completa, una inyección de prompts podría hacer que la tarjeta diga «reembolso de US$ 48» mientras la llamada real es de US$ 4.800.

> **En la práctica.** Los agentes de código en la terminal son el ejemplo más visible. Antes de editar un archivo, muestran las líneas que se quitan y las que se agregan, con colores; antes de correr un comando, muestran el comando exacto que se va a ejecutar, no una descripción. Y suelen ofrecer más de dos botones: «sí», «sí, y no me preguntes más por este comando en este proyecto» y «no, y te digo qué hacer distinto». Esa tercera opción es una corrección, no un simple rechazo.

## Plazos, recordatorios y qué pasa si nadie responde

Una aprobación puede tardar dos minutos o dos días. Mientras tanto, el agente no puede quedarse con un proceso abierto esperando: el servidor se reinicia, la conexión se cae, el costo de mantenerlo vivo se acumula. Por eso la espera tiene que ser **durable** (*durable wait*): el arnés guarda el estado completo de la ejecución, libera los recursos y la retoma cuando llega la respuesta. Las piezas para eso, la sesión y los pasos durables, son del capítulo 6; aquí se usan.

Toda solicitud tiene un **plazo** (*deadline*) y una política para cuando se vence. Las opciones razonables son tres:

- **Denegar por defecto**: si nadie aprobó, la acción no ocurre y el agente recibe el resultado «vencida sin aprobación». Es la opción segura para acciones riesgosas.
- **Escalar** (*escalate*): la solicitud pasa a otra persona o a un rol superior, con un plazo nuevo.
- **Cancelar la tarea**: si la acción era imprescindible y nadie respondió, la tarea entera termina y queda registrada como incompleta.

Lo que nunca es razonable: **aprobar por defecto**. Un control que se aprueba solo cuando nadie mira no es un control.

Entre la creación y el vencimiento, el servicio manda **recordatorios** (*reminders*): uno a mitad del plazo, otro cerca del final. Y hay un caso delicado: una respuesta que llega **tarde**, después de que la solicitud venció o fue escalada. El servicio la rechaza, porque la solicitud ya no está pendiente. Si no lo hiciera, la misma acción podría quedar aprobada dos veces por dos personas distintas.

*Diagrama: **Los estados de una solicitud de interacción.** Nace pendiente. Desde ahí, una persona la aprueba, la rechaza o la corrige, y la solicitud queda resuelta; o se cumple el plazo y queda vencida, y entonces su política decide: denegar o escalar, que crea una solicitud nueva con otra persona y otro plazo. Los recordatorios no cambian el estado. Una respuesta que llega a una solicitud que ya no está pendiente se rechaza (la flecha tachada).* ([ver el diagrama](https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html#09-diagrama-3))

Pruébalo. Tienes una aprobación con plazo en curso y el reloj corre comprimido. Decide qué hacer y mira en qué estado queda el agente.

> **Laboratorio interactivo: Una aprobación con plazo: aprueba, rechaza, corrige o deja vencer**
>
> Ajusta el plazo y la política para cuando se vence, y pon a correr el reloj. Responde con un botón en cualquier momento o deja que se venza. Mira el estado de la solicitud y del agente en el diagrama, y el registro de eventos. Prueba responder después del vencimiento.
>
> Se usa en la página: https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html#09-lab-1

### Práctica (en la terminal): Encuentra cómo un SDK pausa y reanuda una aprobación

Vas a leer, sin ejecutarlo, el código del OpenAI Agents SDK para Python, un SDK de agentes de código abierto, y ubicar las piezas de este capítulo. Necesitas `git`. El clon no extrae los archivos al disco (`--no-checkout`): las búsquedas leen directamente la última versión guardada.

```
git clone --depth 1 --no-checkout https://github.com/openai/openai-agents-python
cd openai-agents-python
git grep -n "needs_approval" HEAD -- src/agents/tool.py
git grep -n -e "def approve" -e "def reject" HEAD -- src/agents/run_state.py
git grep -n "rejection_message" HEAD -- src/agents/run_state.py
git grep -n -e "def to_json" -e "def from_json" HEAD -- src/agents/run_state.py
```

1. En la primera búsqueda, mira dónde una herramienta declara que necesita aprobación: es un dato de la herramienta, no algo que decide el modelo.
2. En la segunda, ubica los métodos para aprobar y rechazar sobre el estado de la ejecución (`RunState`).
3. En la tercera, lee el comentario sobre `rejection_message`: qué texto vuelve al modelo cuando una persona rechaza.
4. En la cuarta, encuentra cómo el estado se convierte a JSON y vuelve: eso es lo que permite esperar horas sin un proceso abierto.
5. Cuando termines, puedes borrar la carpeta `openai-agents-python`.

**Qué observar:** la pausa no es un `input()` que bloquea el programa. La ejecución se detiene con una lista de interrupciones, el estado se guarda como dato y se reanuda con la aprobación o el rechazo aplicados. El rechazo lleva un mensaje que el modelo recibe como resultado, igual que un error de herramienta. Los nombres y números de línea cambian entre versiones; si algo no aparece, busca con `git grep -n -i "approv" HEAD -- src/agents`.

## Redirigir y dar seguimiento (*steering* y *follow-up*)

No toda intervención humana la pide el agente. A veces la persona interviene por su cuenta mientras el agente trabaja: «espera, la cliente es la 4521, no la 4512», o «cuando termines, mándame un resumen». El capítulo 2 mostró cómo el bucle acepta una interrupción; aquí el problema es otro: **cuándo** y **cómo** entra ese mensaje en una ejecución en marcha sin romperla.

> **Imagínalo así.** Es la diferencia entre el copiloto que dice «gira en la próxima» mientras manejas y el pasajero que dice «cuando lleguemos, recuérdame comprar pan». Lo primero cambia la ruta ahora, en la siguiente esquina, no en medio de la curva. Lo segundo se anota y se atiende cuando el viaje termina.

El arnés distingue dos clases de mensaje que llegan durante una ejecución:

- **Redirección** (*steering*): cambia lo que el agente está haciendo. Se guarda en una cola y se entrega en la **próxima frontera de turno** (*turn boundary*): después de que termina la herramienta en curso y antes de la siguiente llamada al modelo. Nunca en medio de una herramienta, porque eso dejaría un efecto a medias.
- **Seguimiento** (*follow-up*): agrega algo para después. Se guarda y se entrega cuando el agente iba a terminar, como un pedido nuevo en la misma sesión.

*Diagrama: **Redirección y seguimiento en una ejecución en marcha.** La línea del tiempo muestra tres turnos del agente, con sus llamadas a herramienta. Un mensaje de redirección que llega durante la herramienta del turno 1 espera en la cola y entra en la frontera, antes del turno 2. Un mensaje de seguimiento espera hasta el final y abre un turno extra. Las fronteras de turno son los únicos puntos donde algo entra.* ([ver el diagrama](https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html#09-diagrama-4))

Hay un detalle de seguridad. Un mensaje de redirección cambia la tarea, así que pasa por los mismos controles que el pedido original: identidad de quien lo manda (¿es la misma persona o alguien con permiso?), validadores de entrada y registro. Que alguien pueda escribir en el chat de un agente en marcha no quiere decir que pueda cambiarle el destino de un reembolso.

## Traspasar la tarea a una persona

A veces lo correcto no es pedir una aprobación, sino entregar la tarea. El agente llegó a un caso que no sabe resolver, el validador escaló tres veces seguidas, la cliente pidió hablar con una persona, o la política dice que este tipo de caso lo atiende alguien del equipo. Eso es un **traspaso a una persona** (*human handoff*).

Un buen traspaso tiene tres partes:

1. **Un resumen estructurado** del caso, con la misma forma que la compactación del capítulo 5: objetivo, lo que ya se hizo, lo que falló, datos críticos y qué falta. La persona no debería tener que releer toda la conversación.
2. **El estado de los efectos**: qué acciones ya ocurrieron y cuáles no. Si el agente ya reembolsó un cobro y faltaba el segundo, la persona tiene que saberlo para no repetirlo.
3. **Una cola de destino**: el traspaso entra en el sistema donde trabaja esa persona (una mesa de ayuda, una cola de tickets), con su prioridad, no en un correo que se pierde.

Después del traspaso, el agente deja de actuar sobre ese caso. Si la persona quiere devolverlo, lo hace explícitamente, y el agente retoma con lo que la persona agregó. Lo peor es el traspaso a medias: el agente y la persona trabajando el mismo caso a la vez, sin saber lo que hace el otro.

> **Un caso real.** Un equipo que operaba un agente de atención de primer nivel medía cuántos casos traspasaba a personas, pero no qué pasaba después. Al mirar una muestra encontraron que en muchos traspasos la persona volvía a preguntarle a la cliente datos que el agente ya tenía, porque el traspaso solo decía «la cliente pide hablar con un humano». Agregaron un resumen estructurado con los datos verificados y las acciones ya hechas, visible en la ficha del ticket. El tiempo de atención de los casos traspasados bajó, y las clientes dejaron de quejarse de «repetir todo otra vez».

## Medir el costo de las aprobaciones

Las aprobaciones no son gratis. Cada una cuesta minutos de una persona, retrasa la tarea y, si son demasiadas, produce el peor efecto posible: la **fatiga de aprobación** (*approval fatigue*). Una persona que aprueba ochenta solicitudes al día empieza a hacer clic sin leer, y entonces el control existe en el papel pero no en la práctica. El mismo fenómeno se ve con las alarmas de un hospital o con las ventanas de permisos de un sistema operativo.

Por eso el umbral de riesgo a partir del cual se pide aprobación es una decisión de diseño que se mide. Si el umbral es muy bajo, el agente pide aprobación para todo, la persona se cansa y los errores pasan igual. Si es muy alto, casi nada pasa por una persona y los errores caros llegan al mundo. Hay un punto intermedio, y depende del volumen, del riesgo de cada acción y de cuántas personas aprueban.

Las métricas que conviene registrar, como eventos del servicio, son:

- **solicitudes por día y por persona** que aprueba;
- **tiempo hasta la respuesta**, en mediana y en el peor 5 %;
- **tasa de aprobación**: si es casi 100 %, o el umbral es demasiado bajo o la gente aprueba sin leer;
- **tasa de vencimiento**: solicitudes que nadie contestó;
- **incidentes de acciones aprobadas**: errores que pasaron con la firma de alguien.

> **Laboratorio interactivo: Ajusta el umbral de riesgo y mira cuántas aprobaciones pide el arnés por día**
>
> Mueve el umbral de riesgo, el número de personas que aprueban y el volumen de acciones. La gráfica muestra cuántas aprobaciones pide el arnés, cuánto tiempo cuestan y cuántos incidentes se esperan por día, incluidos los que pasan por fatiga. Busca el umbral que deja el menor costo total.
>
> Modelo de juguete: el riesgo de cada acción va de 0 a 1 y la mayoría son de riesgo bajo; el 1 % de las acciones tiene un error, cuyo daño crece con el riesgo. Revisar cuesta 1,5 minutos de una persona. Con más de 30 aprobaciones por persona al día, la revisión empieza a fallar por fatiga.
>
> Se usa en la página: https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html#09-lab-2

### Práctica (en el navegador): Compara cómo dos SDK pausan una ejecución para una persona

Vas a leer la documentación pública de dos SDK de agentes y comparar cómo representan la interacción humana. Abre la [guía de humano en el bucle del OpenAI Agents SDK](https://openai.github.io/openai-agents-python/human_in_the_loop/) y la [de interrupciones de LangGraph](https://docs.langchain.com/oss/python/langgraph/interrupts).

1. En cada una, busca cómo se marca que una acción necesita a una persona: ¿en la herramienta, en el grafo o en una función dentro del código?
2. Busca cómo se reanuda la ejecución: ¿con qué objeto o comando se entrega la respuesta de la persona?
3. Clasifica los patrones que muestra LangGraph (aprobar, editar, revisar, pedir un dato) en los cuatro tipos de este capítulo.
4. Busca qué se guarda mientras la ejecución espera y dónde: en memoria, en un archivo o en una base de datos.

**Qué observar:** los dos SDK separan la pausa (una interrupción con datos) de la respuesta (un comando que reanuda), y los dos necesitan guardar el estado para que la espera sobreviva. Ninguno trae la tarjeta, los plazos ni los recordatorios: esas partes del servicio las pone quien construye el arnés. Las páginas cambian con cada versión.

Una regla práctica para cerrar: cada aprobación que pide el arnés debería poder responder a la pregunta «¿qué error caro evita esta firma?». Si la respuesta es «ninguno, pero por si acaso», esa aprobación es un candidato a convertirse en un validador automático, y la atención de la persona queda para lo que de verdad la necesita.

**El humano en el bucle como un servicio del arnés.**

### Pruébate

- **¿Cuáles son los cuatro tipos de interacción humana y en qué se diferencian sus respuestas?**
  Respuesta: Aprobar (sí o no, con motivo), elegir (una de las opciones ofrecidas), completar (un valor que se valida con un esquema) y corregir (una versión editada que reemplaza a la propuesta). El arnés valida cada respuesta según su tipo.
- **¿Por qué los datos de la tarjeta de aprobación los pone el arnés y no el modelo?**
  Respuesta: Porque el modelo puede equivocarse o ser manipulado con una inyección de prompts, y la tarjeta podría decir algo distinto de lo que la llamada real va a hacer. Los montos, los destinatarios y las diferencias se toman de los argumentos reales y del sistema.
- **¿Qué opciones razonables hay cuando una aprobación vence, y cuál nunca lo es?**
  Respuesta: Denegar por defecto, escalar a otra persona o cancelar la tarea. Aprobar por defecto nunca es razonable: un control que se aprueba solo cuando nadie mira no es un control.
- **¿Por qué el servicio rechaza una respuesta que llega después del vencimiento?**
  Respuesta: Porque la solicitud ya no está pendiente; quizá ya se escaló y otra persona la resolvió. Aceptarla podría aprobar la misma acción dos veces.
- **¿Cuándo entra un mensaje de redirección en una ejecución en marcha y por qué ahí?**
  Respuesta: En la próxima frontera de turno: después de la herramienta en curso y antes de la siguiente llamada al modelo. Nunca en medio de una herramienta, para no dejar un efecto a medias.
- **¿Qué es la fatiga de aprobación y cómo se detecta?**
  Respuesta: El hábito de aprobar sin leer cuando hay demasiadas solicitudes. Se detecta con las métricas: muchas solicitudes por persona, tasa de aprobación cercana al 100 % y respuestas muy rápidas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *webhook* y cómo lo usa un adaptador de canal para avisar que una persona respondió en una aplicación de mensajería?
2. ¿Qué es la «automatización complaciente» (*automation bias*) y qué dicen los estudios de aviación y de medicina sobre ella?
   Pista: busca «automation bias» y «alarm fatigue».
3. ¿Cómo se firma un enlace de aprobación que se manda por correo para que no lo pueda usar otra persona ni reusarse?
   Pista: busca «signed URL» y «one-time token».
4. ¿Qué es un percentil 95 (p95) y por qué se usa para medir tiempos de respuesta en vez del promedio?
5. ¿Qué dice el principio de los «cuatro ojos» (*four-eyes principle*) en los controles financieros y cuándo exige dos aprobaciones distintas?

### Para saber más

- [OpenAI Agents SDK: human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/) · documentación, en inglés
- [LangGraph: interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) · documentación, en inglés
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · lectura, en inglés
