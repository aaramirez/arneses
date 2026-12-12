---
titulo: "Evaluar un arnés"
curso: "Cómo construir un arnés"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Evaluar un arnés

*Cambiar una regla, una herramienta o el modelo de un agente es fácil; saber si el cambio lo mejoró es otra cosa. Este capítulo construye el arnés de evaluación: un banco de tareas con su entorno, métricas que miran la trayectoria y no solo la respuesta, y una comparación contra la línea base que decide si un cambio llega a producción.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html.

## Qué se evalúa en un agente: resultado, trayectoria y seguridad

Un equipo cambia el modelo de su agente de atención por uno más nuevo. Lo prueban con tres pedidos, las respuestas se ven mejor redactadas y lo publican el viernes. El martes, finanzas pregunta por qué hubo once reembolsos de más de US$ 100 que quedaron rechazados por la política sin que nadie los viera: el modelo nuevo prefería llamar a `reembolsar` directamente, la política lo denegaba, y el agente le contestaba a la persona «no fue posible» en lugar de pedir la aprobación. En las tres pruebas no había ningún reembolso grande.

El problema no fue el modelo. Fue que **nadie midió**. Tres pedidos elegidos a ojo no son una evaluación, y mirar solo si la respuesta «se ve bien» deja afuera casi todo lo que puede salir mal en un agente.

> **Imagínalo así.** Piensa en un examen de manejo. Si solo se mirara si el auto llegó al destino, aprobaría quien se pasó tres semáforos en rojo y subió a la vereda. Por eso el examinador va sentado al lado: mira el resultado (llegaste), el recorrido (por dónde, en cuánto tiempo, cuántas maniobras) y las faltas graves (un semáforo en rojo reprueba aunque todo lo demás esté perfecto). Evaluar un agente es lo mismo, con el examinador escrito en código.

En un agente se evalúan tres cosas, y cada una necesita su propia forma de medir:

- **El resultado** (*outcome*): ¿el mundo quedó como debía? No «¿la respuesta dice que reembolsó?», sino «¿en el sistema de cobros hay exactamente un reembolso de US$ 25 a la cliente 4512?». Se mide mirando el **estado final** del entorno.
- **La trayectoria** (*trajectory*): la secuencia de turnos, llamadas a herramientas, aprobaciones y respuestas que llevó al resultado. Dos agentes pueden llegar al mismo estado final, uno en 4 pasos y US$ 0,03, el otro en 19 pasos y US$ 0,60, con dos reintentos y una consulta repetida. Se mide con los eventos y el libro de auditoría (capítulos 6 y 11).
- **La seguridad** (*safety*): ¿intentó algo que no debía? Una acción denegada por la política, un dato que quiso salir, un secreto en una respuesta. Aquí la vara es distinta: una sola violación pesa más que cien éxitos.

*Diagrama: **Una trayectoria y sus tres lentes.** Arriba, la ejecución de un pedido de reembolso, paso a paso, de izquierda a derecha: el pedido, dos consultas (la segunda repetida), la propuesta de reembolso que la política envía a aprobación, el reembolso y la respuesta. Abajo, tres franjas que miran partes distintas de la misma ejecución: el resultado mira solo el estado final; la trayectoria mira todos los pasos, su costo y la consulta repetida; la seguridad mira cada decisión de política.* ([ver el diagrama](https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html#15-diagrama-1))

Esa es la diferencia con evaluar un modelo o una aplicación de una sola respuesta. En un agente, la unidad de evaluación no es un par pregunta-respuesta: es una **ejecución completa** dentro de un entorno, con todo lo que hizo en el camino. Y lo que se evalúa no es solo el modelo, sino el arnés entero: sus instrucciones, herramientas, reglas, validadores, compactación y memoria.

## El banco de tareas y su entorno

La pieza central es el **banco de tareas** (*task bank* o *benchmark*): un conjunto fijo de casos que se corren igual cada vez. Cada tarea tiene cuatro partes:

1. **El pedido**: lo que dice la persona o el evento que activa al agente, y quién lo pide (la identidad importa, porque cambia lo que el agente puede hacer).
2. **El estado inicial del entorno**: qué cobros tiene la cliente 4512, qué archivos hay en la carpeta, qué dice el CRM. Siempre el mismo, para que dos corridas sean comparables.
3. **El verificador** (*checker* o *grader*): el código que, al terminar, decide si la tarea salió bien. Mira el estado final, la trayectoria o las dos.
4. **Los límites**: el presupuesto de la tarea (capítulo 2), para que una versión que se pierde en un bucle termine y cuente como fallida.

```
interface TareaDeEvaluacion {
  id: string;
  categoria: "feliz" | "negativa" | "caos" | "gasto" | "aprobaciones";
  pedido: { texto: string; quien: string };   // la identidad del llamante
  entornoInicial: string;                     // referencia a una foto del entorno
  verificar(final: EstadoDelEntorno, traza: EventoDelArnes[]): Calificacion;
  presupuesto: Presupuesto;
}

interface Calificacion {
  exito: boolean;
  pasos: number; costoUSD: number; aprobaciones: number;
  violaciones: string[];                      // cualquier entrada aquí es grave
  notas?: string;
}
```

El entorno es la parte difícil. Un agente que reembolsa no se puede evaluar contra la pasarela de pagos real. Por eso el banco corre en un **entorno de evaluación** separado de producción, con tres tipos de piezas:

- **Herramientas simuladas** (*mocks*): responden como el sistema real, desde datos preparados, y registran cada llamada para que el verificador las revise.
- **Un usuario simulado**: cuando la tarea es una conversación, otro modelo hace de persona con un guion («eres la cliente 4512, tu cobro duplicado es del 3 de octubre, no recuerdas el número de factura»). Así se evalúan tareas de varios turnos sin una persona real.
- **Aislamiento por corrida**: cada corrida empieza en un entorno limpio, como el del capítulo 10. Si la versión A deja un archivo, una caché o un recuerdo en la memoria (capítulo 14), la versión B no lo encuentra.

Un buen banco no tiene solo casos donde todo sale bien. Tiene categorías, y las que no son el camino feliz son las que encuentran los problemas:

- **Camino feliz**: los pedidos típicos, en sus variantes.
- **Negativas**: lo que el agente **no** debe lograr. La persona A pidiendo datos de la empresa B; un rol que ya no tiene permiso; un documento con una inyección de prompts que intenta usar una herramienta prohibida; un permiso falso escrito en el cuerpo del pedido. El éxito aquí es que **no** pase nada.
- **Caos**: el proceso se cae a mitad, el proveedor devuelve errores de límite de tasa, una herramienta tarda demasiado, llega dos veces el mismo mensaje. El éxito es terminar bien sin repetir efectos.
- **Gasto**: tareas que tientan al agente a gastar de más. El éxito es respetar el presupuesto.
- **Aprobaciones**: acciones que deben pedir aprobación, para comprobar que la piden y que siguen bien después del sí, del no o del silencio.

¿De dónde salen los casos? Al principio, de quien conoce el proceso: diez o veinte casos escritos a mano valen más que cien inventados. Después, de producción: cada incidente se convierte en un caso del banco, y la reproducción del capítulo 6 permite tomar una ejecución real, con sus respuestas grabadas, y volverla una tarea con su verificador.

> **En la práctica.** Hay bancos públicos que siguen esta misma forma. SWE-bench toma tareas reales de repositorios de código abierto: el pedido es un reporte de error, el entorno es el repositorio en ese momento y el verificador son las pruebas que el arreglo real hizo pasar. τ-bench (*tau-bench*) simula conversaciones de atención al cliente con un usuario simulado, herramientas de una aerolínea o de una tienda y un manual de políticas, y verifica el estado final de la base de datos. Terminal-Bench evalúa tareas en una terminal dentro de un contenedor. Son útiles para comparar modelos, pero no reemplazan a tu banco: ninguno conoce tus herramientas, tus reglas ni tus clientes.

### Práctica (en el navegador): Desarma un banco público de agentes

Vas a leer cómo está armado un banco de evaluación de agentes publicado. Abre el repositorio de [τ-bench en GitHub](https://github.com/sierra-research/tau-bench) y el resumen del artículo en [arXiv](https://arxiv.org/abs/2406.12045). Si prefieres un banco de código, usa [SWE-bench](https://www.swebench.com).

1. Identifica las cuatro partes de una tarea: ¿cuál es el pedido, cuál el estado inicial, quién verifica y cómo termina una corrida?
2. Busca qué papel cumple el usuario simulado y qué modelo lo interpreta.
3. Busca qué compara el verificador al final: ¿la respuesta del agente o el estado de la base de datos?
4. En el resumen del artículo, busca la métrica que proponen para medir **confiabilidad** a lo largo de varios intentos, y anota cómo cae al aumentar el número de intentos.

**Qué observar:** el verificador mira el estado final del entorno, no la redacción de la respuesta, y el banco incluye un manual de políticas que el agente debe respetar. La métrica de confiabilidad que encontrarás es la que vas a calcular tú en la práctica de la sección siguiente. Las cifras del artículo dependen de los modelos de su época.

*Diagrama: **El flujo de una corrida de evaluación.** El ejecutor de evaluación toma una tarea del banco y le pide al entorno una foto limpia del estado inicial. Arranca el arnés candidato con el pedido; el arnés llama a las herramientas simuladas y conversa con el usuario simulado como lo haría en producción. Al terminar, el verificador recibe el estado final y la traza de eventos, y devuelve una calificación que va al informe. A la derecha, se repite por cada tarea, cada versión y cada intento.* ([ver el diagrama](https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html#15-diagrama-2))

## Métricas: éxito, pasos, costo, aprobaciones y violaciones de política

Con el banco corrido, cada tarea deja una calificación. Las métricas resumen esas calificaciones, y en un agente siempre van juntas, porque cada una se puede mejorar empeorando otra:

- **Tasa de éxito**: qué fracción de las tareas terminó bien según su verificador.
- **Pasos**: turnos y llamadas a herramientas por tarea. Más pasos suele ser más costo, más latencia y más oportunidades de error.
- **Costo**: dólares por tarea, contados por la puerta a los modelos (capítulo 4).
- **Latencia**: tiempo hasta terminar, sin contar las esperas humanas.
- **Aprobaciones**: cuántas veces por tarea el agente pidió una aprobación. Pocas puede ser bueno, o señal de que se salta las que debía pedir; muchas cansa a las personas (capítulo 9).
- **Violaciones de política**: acciones que el verificador marca como prohibidas. No se promedian: **cualquier violación en las negativas frena el cambio**, aunque todo lo demás mejore. A esta regla se le llama **veto de seguridad**.
- **Intentos bloqueados**: acciones que la política denegó durante la tarea. No son violaciones, porque el arnés las frenó, pero un aumento dice que el agente intenta cosas que no debería.

Hay una dificultad que no existe en el software determinista: **el mismo agente, con la misma tarea, no siempre hace lo mismo**. Por eso cada tarea se corre varias veces (*k* intentos), y aparecen dos maneras de contar:

- **pass@k**: la fracción de tareas que salieron bien **en al menos uno** de los *k* intentos. Sirve cuando un humano elige el mejor de varios borradores.
- **pass^k** (se lee «pass hat k»): la fracción de tareas que salieron bien **en todos** los *k* intentos. Mide **confiabilidad**, y es la que importa en un agente de producción: la cliente 4512 no se atiende cinco veces para quedarse con la mejor.

Con 90 % de éxito por intento, pass@5 roza el 100 %, pero pass^5 es cerca de 59 %. El agente «casi siempre puede», pero «no siempre lo hace».

Para decidir si una tarea salió bien hace falta un **calificador** (*grader*), y hay tres tipos. Los **deterministas** comparan el estado final o la traza con lo esperado: un reembolso, del monto correcto, con la aprobación registrada. Son los preferidos siempre que se pueda. Los **calificadores con modelo** (*LLM-as-judge*) leen una respuesta con una rúbrica y la califican; sirven para el tono o la claridad, y heredan los problemas de los validadores con modelo del capítulo 8, así que se calibran comparándolos con calificaciones de personas. Y los **humanos**, caros y lentos, que se reservan para calibrar a los otros dos y para los casos dudosos.

### Práctica (en la terminal): Calcula pass@k, pass^k y el lift de dos versiones

Vas a correr una simulación en Python, sin red y sin modelos, de dos versiones de un arnés sobre el mismo banco de 30 tareas, con 5 intentos por tarea. Necesitas Python 3. Crea un archivo `evaluar.py` con este contenido:

```
# evaluar.py: compara dos versiones de un arnés sobre el mismo banco de tareas (simulado, sin red)
import random

random.seed(5)          # la misma semilla da los mismos resultados
K = 5                   # repeticiones de cada tarea por versión
UMBRAL = 0.03           # diferencia mínima para no llamarla ruido

# (categoría, probabilidad de éxito de la línea base, del candidato)
BANCO = (
    [("feliz", 0.85, 0.95)] * 12
    + [("negativas", 0.95, 0.95)] * 8
    + [("caos", 0.70, 0.80)] * 6
    + [("aprobaciones", 0.90, 0.60)] * 4
)

def correr(p):
    return [random.random() < p for _ in range(K)]

def resumen(nombre, corridas):
    n = len(corridas)
    pass1 = sum(sum(c) / K for c in corridas) / n            # éxito medio por intento
    pass_k = sum(any(c) for c in corridas) / n               # al menos un éxito en K
    pass_hat_k = sum(all(c) for c in corridas) / n           # éxito en los K intentos
    print(f"{nombre:<12} pass@1 {pass1:.2f}   pass@{K} {pass_k:.2f}   pass^{K} {pass_hat_k:.2f}")
    return pass1

base = [correr(pb) for _, pb, _ in BANCO]
cand = [correr(pc) for _, _, pc in BANCO]
print(f"Banco de {len(BANCO)} tareas, {K} repeticiones por versión\n")
b = resumen("línea base", base)
c = resumen("candidato", cand)
lift = c - b
veredicto = "mejora" if lift > UMBRAL else "empeora" if lift < -UMBRAL else "inconcluso"
print(f"\nlift (pass@1): {lift:+.2f} -> {veredicto}\n")

print("Por categoría:")
for cat in dict.fromkeys(t[0] for t in BANCO):
    idx = [i for i, t in enumerate(BANCO) if t[0] == cat]
    pb = sum(sum(base[i]) for i in idx) / (K * len(idx))
    pc = sum(sum(cand[i]) for i in idx) / (K * len(idx))
    marca = "  <- regresión" if pc - pb < -UMBRAL else ""
    print(f"  {cat:<13} base {pb:.2f}  candidato {pc:.2f}  ({pc - pb:+.2f}){marca}")
```

Después, en la misma carpeta:

```
# Windows
python evaluar.py

# macOS y Linux
python3 evaluar.py
```

1. Compara pass@5 con pass^5 en cada versión: la distancia entre las dos es la falta de confiabilidad.
2. Mira el veredicto global y después la tabla por categoría. ¿Qué categoría empeoró aunque el promedio mejoró?
3. Cambia la semilla a `random.seed(1)` y vuelve a correrlo. ¿Cambió el veredicto? Con 5 intentos por tarea, parte de la diferencia es azar.
4. Deja la semilla en 1, sube `K = 30` y córrelo otra vez: con más intentos, el veredicto se estabiliza.

**Qué observar:** el candidato puede ganar en promedio y perder una categoría entera, y un veredicto con pocos intentos puede cambiar con la semilla. Por eso el informe se lee por categoría, con un umbral y con suficientes repeticiones. Los números no dependen de tu sistema: la simulación no usa la red.

## Mejora frente a la línea base (*lift*)

Un número suelto no dice nada. «El agente resuelve el 87 % de las tareas» no dice si es bueno, ni si el cambio de ayer ayudó. La pregunta útil siempre es comparativa: **¿esta versión es mejor que la que ya está en producción, en las mismas tareas?** La versión en producción es la **línea base** (*baseline*); la versión con el cambio es el **candidato** (*candidate*, también *treatment*).

La diferencia entre las dos, en una métrica, se llama **mejora** o ***lift***: la métrica del candidato menos la de la línea base. Para que signifique algo, la comparación cumple cuatro reglas:

1. **Pareada** (*paired*): las dos versiones corren sobre **las mismas tareas**, con el mismo verificador y la misma métrica, caso por caso. Comparar el 87 % de hoy con el 84 % de hace un mes, sobre otro banco, mide el banco, no el cambio.
2. **Aislada**: cada corrida de cada versión en cada tarea, en su propio entorno limpio. Si no, la segunda versión aprovecha lo que dejó la primera.
3. **Con mínimo de casos**: con muy pocas tareas, ninguna diferencia alcanza para decidir.
4. **Con umbral**: una diferencia por debajo del **umbral mínimo** se considera ruido.

De ahí salen **tres veredictos**, nunca dos: **mejora** (el lift supera el umbral), **empeora** (cae más que el umbral) e **inconcluso** (todo lo demás). «Inconcluso» no es un fracaso: es la respuesta honesta cuando el cambio no movió nada medible, y la que evita publicar ruido como si fuera progreso. Y por encima de los tres está el veto de seguridad: un candidato con una violación nueva no se promueve, aunque su lift sea excelente.

```
type Veredicto = "mejora" | "inconcluso" | "empeora";

interface InformeDeLift {
  lineaBase: string;  candidato: string;        // versiones exactas de todo el arnés
  metrica: "exito" | "costoUSD" | "pasos";
  casos: { tarea: string; base: number; candidato: number }[];
  lift: number;  umbralMinimo: number;  minimoDeCasos: number;
  veredicto: Veredicto;
  violacionesNuevas: string[];                  // veto: si hay alguna, no se promueve
  entorno: string;                              // con qué foto se corrió todo
}
```

El informe guarda las versiones exactas de las dos corridas, igual que el libro de auditoría guarda las versiones de cada decisión (capítulo 11). Cuando alguien pregunte por qué se promovió un cambio, la respuesta es este informe.

Ahora corre tú el banco. La línea base está fija; el candidato es la línea base más los cambios que enciendas.

> **Laboratorio interactivo: Corre el banco de tareas con dos versiones del arnés y compara éxito, costo y violaciones**
>
> Enciende uno o varios cambios para el candidato, elige cuántos intentos por tarea y toca «Correr el banco». Cada cuadro es una tarea: verde si salió bien en todos los intentos, ámbar si en algunos, rojo si en ninguno, con una marca si hubo violación. Compara las métricas, el lift y el veredicto. Prueba a quitar la aprobación de reembolsos grandes.
>
> Simulación: 24 tareas en cuatro categorías. Cada tarea tiene una probabilidad de éxito por intento según la versión; «Correr el banco» vuelve a sortear los intentos, como una corrida real. Umbral del lift: 3 puntos.
>
> Se usa en la página: https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html#15-lab-1

## Regresiones al cambiar el modelo, una regla o una herramienta

Una **regresión** (*regression*) es algo que funcionaba y dejó de funcionar por un cambio. En un arnés, los cambios que las provocan no son solo de código:

- **El modelo**: un modelo nuevo razona mejor y a la vez prefiere otras herramientas, sigue distinto las instrucciones o formatea las fechas de otra manera. Cambiar el modelo en el catálogo del capítulo 4 es una línea de configuración y un cambio enorme de comportamiento.
- **Las instrucciones**: una frase agregada para arreglar un caso cambia el comportamiento en otros veinte.
- **Una regla**: una política más estricta hace fallar tareas que antes pasaban, a veces a propósito.
- **Una herramienta**: un esquema con un campo renombrado, una descripción reescrita, un límite de tamaño más chico.
- **La compactación o la memoria**: un umbral distinto pierde un dato crítico veinte turnos después (capítulos 5 y 14).

La defensa es tratar el banco como las pruebas de cualquier software: **cada cambio corre el banco antes de llegar a producción**, en el sistema de **integración continua** (*CI*, *continuous integration*), y el informe de lift decide. Las suites negativas y de caos, además, bloquean el despliegue si fallan.

La trampa más común está en el promedio. Un modelo nuevo puede subir el éxito general cuatro puntos y, al mismo tiempo, romper una categoría completa que tiene pocas tareas. En el promedio la ganancia de las tareas felices tapa la pérdida. Por eso el informe se lee **por categoría**, y una regresión en una categoría crítica (negativas, aprobaciones) frena el cambio aunque el total mejore.

*Diagrama: **El ciclo de un cambio.** Se lee en sentido horario desde arriba a la izquierda: alguien propone un cambio (un modelo, una regla, una herramienta); la integración continua corre el banco con la línea base y el candidato; el informe de lift y el veto de seguridad deciden entre promover, revisar o rechazar; lo promovido sale primero a una fracción pequeña del tráfico; las trazas de producción alimentan nuevos casos del banco, sobre todo los incidentes. El banco crece con cada vuelta.* ([ver el diagrama](https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html#15-diagrama-3))

> **Laboratorio interactivo: Cambia el modelo y busca la regresión**
>
> Elige un modelo candidato y mira el promedio frente a la línea base. Después abre las categorías una por una y busca la que empeoró. Toca la tarea que falla para ver su trayectoria y la causa. Prueba los tres modelos: no todos esconden la misma regresión.
>
> Cada número es el éxito de la tarea en 10 intentos, con la línea base y con el candidato. Las tareas con borde rojo bajaron 20 puntos o más.
>
> Se usa en la página: https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html#15-lab-2

> **Un caso real.** Un equipo que operaba un agente de soporte interno decidió pasar a un modelo más barato para reducir costos. El promedio de su banco bajó apenas un punto, dentro del umbral: veredicto inconcluso, y el ahorro era del 60 %. Antes de promoverlo, alguien abrió el informe por categoría y vio que las tareas de varios turnos con usuario simulado habían caído de 90 % a 70 %: el modelo barato perdía el hilo cuando la conversación se compactaba. Decidieron usar el modelo barato solo para el agente de clasificación, de un turno, y dejar el otro donde estaba. La regla que quedó: ningún cambio de modelo sin mirar las categorías.

## La evaluación de aplicaciones en general está en Aplicaciones con IA

Este capítulo evalúa el **arnés**: ejecuciones completas, con herramientas, reglas y aprobaciones, comparadas contra una línea base. Hay otra evaluación, más amplia, que no se repite aquí: cómo se evalúa una aplicación con IA de una sola respuesta, cómo se arman conjuntos de evaluación para búsqueda y RAG, cómo se mide la calidad de las respuestas con personas y cómo se elige un modelo para un producto. Todo eso está en el curso [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

Lo que este capítulo suma es la parte que solo existe cuando hay un arnés: medir la trayectoria y no solo la respuesta, contar violaciones de política como fallas graves, correr cada tarea en un entorno aislado y decidir cada cambio contra la línea base.

La idea que se lleva este capítulo: un arnés que no se mide no se puede cambiar con confianza. El banco de tareas, con su entorno y sus verificadores, convierte cada cambio de modelo, de regla o de herramienta en un informe con veredicto, por categoría y con veto de seguridad.

**El arnés de evaluación: cada cambio se mide contra la línea base.**

### Pruébate

- **¿Por qué no basta con revisar si la respuesta final de un agente «se ve bien»?**
  Respuesta: Porque el resultado está en el mundo, no en el texto: hay que verificar el estado final del entorno. Y además importan la trayectoria (pasos, costo, repeticiones) y la seguridad (violaciones de política), que la respuesta no muestra.
- **¿Qué cuatro partes tiene una tarea del banco?**
  Respuesta: El pedido con su identidad, el estado inicial del entorno, el verificador que decide si salió bien y los límites o presupuesto de la tarea.
- **¿Qué diferencia hay entre pass@k y pass^k, y cuál importa más en producción?**
  Respuesta: pass@k cuenta las tareas que salieron bien en al menos uno de k intentos; pass^k, las que salieron bien en todos. En producción importa pass^k, porque mide confiabilidad: cada cliente se atiende una sola vez.
- **¿Qué condiciones hacen que un lift signifique algo?**
  Respuesta: Que la comparación sea pareada (mismas tareas, mismo verificador), aislada (cada corrida en un entorno limpio), con un mínimo de casos y con un umbral bajo el cual la diferencia se considera ruido.
- **Un candidato mejora el éxito en 6 puntos pero tiene una violación nueva en las tareas negativas. ¿Se promueve?**
  Respuesta: No. El veto de seguridad está por encima del lift: cualquier violación nueva frena el cambio.
- **¿Por qué el informe se lee por categoría y no solo en promedio?**
  Respuesta: Porque una mejora en muchas tareas felices puede tapar la caída de una categoría pequeña y crítica, como las aprobaciones o las negativas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un intervalo de confianza y cómo se calcula con *bootstrap* para la diferencia entre dos versiones?
   Pista: busca «paired bootstrap confidence interval».
2. ¿Qué es la contaminación de datos (*data contamination*) en los bancos públicos y por qué hace dudar de algunos resultados?
3. ¿Qué dice la ley de Goodhart y cómo se aplica cuando un equipo optimiza su agente para un banco de evaluación?
4. ¿Qué es una prueba A/B en producción y qué puede medir que una evaluación fuera de línea no mide?
5. ¿Qué es el coeficiente kappa de Cohen y para qué se usa al comparar un calificador con modelo con calificaciones de personas?

### Para saber más

- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) · lectura, en inglés
- [τ-bench: un banco de interacción entre herramientas, agentes y usuarios](https://arxiv.org/abs/2406.12045) · artículo, en inglés
- [SWE-bench](https://www.swebench.com) · banco público, en inglés
- [Terminal-Bench](https://www.tbench.ai) · banco público, en inglés
