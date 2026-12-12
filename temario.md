---
titulo: "Tabla de contenido"
curso: "Cómo construir un arnés"
url: https://aaramirez.github.io/arneses/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 16 capítulos con sus secciones, sus laboratorios y la pieza del arnés que agrega cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arneses/temario.html.

## Parte 1 · El arnés y su bucle

Qué separa a un modelo de un agente y el ciclo que está en el centro de todo.

### 01. Modelo más arnés: qué es un arnés

Por qué el modelo solo no basta y qué piezas lo rodean en un agente gobernable.

- El modelo predice; el arnés decide qué se ejecuta
- Las piezas de un arnés: bucle, herramientas, contexto, políticas, humano y registros
- La constitución de la arquitectura: principios que no se negocian
- Arneses del mercado como ejemplos: agentes de código, SDK de agentes y plataformas
- Cómo estudiar un arnés: un criterio de 16 dimensiones
- El arnés que se construye en el curso

**Laboratorios**

- Desarma un arnés: quita una pieza y mira qué le pasa a un pedido sin ella
- Compara tres arneses del mercado en la matriz de dimensiones

**La pieza que se agrega:** El modelo propone, el arnés dispone.

### 02. El bucle del agente

Turnos, motivo de parada, llamadas a herramientas y condiciones para terminar.

- El protocolo de mensajes: bloques de texto, de herramienta y de resultado
- Un turno: pedir, recibir, ejecutar y devolver
- Por qué termina: fin de turno, máximo de pasos o presupuesto agotado
- Errores como datos: el resultado fallido que vuelve al modelo
- *Streaming* y eventos para la interfaz
- Interrumpir y redirigir un bucle en marcha (*steering*)
- Las primeras 50 líneas del arnés

**Laboratorios**

- El bucle en cámara lenta: cada mensaje, el motivo de parada y la herramienta pedida
- Cambia el máximo de pasos y el presupuesto y mira dónde se corta la tarea

**La pieza que se agrega:** El bucle del agente, con condiciones de parada explícitas.

## Parte 2 · El núcleo

Las piezas que hacen trabajar al agente: herramientas, modelos, contexto y estado.

### 03. El runtime de herramientas y el registro de capacidades

Contratos de herramienta, validación de entradas, ejecución en paralelo y descubrimiento.

- El contrato de una herramienta: nombre, esquema, efectos y riesgo
- Validar la entrada antes de ejecutar
- Ejecución secuencial y en paralelo
- El registro de capacidades: qué puede usar cada agente
- Herramientas propias y herramientas por MCP (MCP a fondo está en Aplicaciones con IA)
- Límites de tiempo, tamaño del resultado y truncado

**Laboratorios**

- Registra una herramienta con su esquema y mira cómo el arnés rechaza una llamada mal formada
- Tres herramientas en serie y en paralelo: el tiempo total de cada forma

**La pieza que se agrega:** Herramientas con contrato y un registro de capacidades.

### 04. La puerta a los modelos (*model gateway*)

Una interfaz para varios proveedores, con costo, caché, reintentos y respaldo.

- La interfaz de proveedor: aislar el arnés del modelo
- Adaptadores para varios proveedores
- Contar tokens y costo en cada llamada
- Caché de prompts
- Reintentos, límites de tasa y respaldo a otro modelo
- El modelo como dato de configuración y no como código
- Elegir y enrutar modelos es una decisión de producto: está en Aplicaciones con IA

**Laboratorios**

- Apaga un proveedor en plena tarea y mira cómo la puerta pasa al respaldo
- El medidor de costo con y sin caché de prompts

**La pieza que se agrega:** Un solo punto de entrada a los modelos.

### 05. El motor de contexto y la compactación

Ensamblar lo que ve el modelo en cada turno y resumir cuando la ventana se llena.

- Ensamblar el contexto: instrucciones, herramientas, memoria e historia
- El presupuesto de contexto
- Compactar: umbrales, qué se resume y dónde se corta
- Sesiones en árbol: bifurcar y volver
- Contexto por proyecto y por agente
- Medir lo que se pierde al compactar

**Laboratorios**

- La ventana que se llena: mira qué se compacta en cada umbral y qué información se pierde
- Bifurca una sesión y compara las dos ramas

**La pieza que se agrega:** El contexto como un presupuesto que administra el arnés.

### 06. Sesiones, eventos y ejecución durable

Guardar el estado, publicar eventos y reanudar una tarea después de una caída o de una espera larga.

- El gestor de sesiones: qué se guarda de cada turno
- El bus de eventos: lo que pasa en el arnés, publicado para quien lo necesite
- Pasos durables: reanudar donde se quedó
- Esperas durables: horas o días hasta una aprobación
- Canales de continuación: retomar la tarea desde otro canal
- Repetir una ejecución (*replay*) y su política

**Laboratorios**

- Tumba el proceso en el paso 4 y mira cómo el arnés reanuda sin repetir lo hecho
- Una espera de aprobación de dos días, comprimida en un minuto

**La pieza que se agrega:** Ejecución durable: cada paso queda registrado y se puede reanudar.

## Parte 3 · Gobernar al agente

Reglas, validadores, aprobación humana, credenciales y auditoría: lo que permite confiarle trabajo real a un agente.

### 07. Reglas y el motor de políticas

Quién autoriza cada acción: reglas declarativas, clasificación de riesgo y control de admisión.

- Por qué la autorización no la decide el modelo
- Reglas declarativas: permitir, pedir aprobación o denegar
- Clasificar el riesgo de cada acción
- El control de admisión: qué tareas entran y con qué presupuesto
- La identidad del llamante: en nombre de quién actúa el agente
- Políticas como código, con OPA y Cedar como ejemplos
- Probar las reglas antes de publicarlas

**Laboratorios**

- Editor de políticas: escribe una regla y mira cómo clasifica 20 acciones
- La misma acción pedida por dos usuarios con permisos distintos

**La pieza que se agrega:** El motor de políticas: autoriza el arnés, no el modelo.

### 08. Validadores y ganchos

Revisar antes y después de cada acción: entradas, efectos, respuestas y reglas del dominio.

- Validadores antes de actuar: esquema, rango y alcance
- Validadores después de actuar: verificar el efecto
- Validar la respuesta final: estructura, citas y reglas del dominio
- Ganchos (*hooks*) en el ciclo de vida del bucle
- Validadores deterministas y validadores con modelo
- Cuando un validador falla: reintentar, corregir o escalar

**Laboratorios**

- Encadena validadores y mira en cuál se detiene cada acción defectuosa
- Escribe un gancho que impide borrar fuera de la carpeta de trabajo

**La pieza que se agrega:** Validadores a los dos lados de cada acción.

### 09. El servicio de interacción humana

Aprobaciones, preguntas, correcciones en marcha y traspasos a una persona.

- Tipos de interacción: aprobar, elegir, completar y corregir
- Presentar la acción: resumen, diferencias y riesgo
- Plazos, recordatorios y qué pasa si nadie responde
- Redirigir y dar seguimiento (*steering* y *follow-up*)
- Traspasar la tarea a una persona
- Medir el costo de las aprobaciones

**Laboratorios**

- Una aprobación con plazo: aprueba, rechaza, corrige o deja vencer y mira el estado del agente
- Ajusta el umbral de riesgo y mira cuántas aprobaciones pide el arnés por día

**La pieza que se agrega:** *Human-in-the-loop* como un servicio del arnés.

### 10. Credenciales, aislamiento e idempotencia

Que el agente use secretos sin verlos, trabaje en un entorno aislado y no repita efectos.

- El intermediario de credenciales: el agente pide, el arnés firma
- Credenciales de corta duración y de alcance mínimo
- Entornos aislados: contenedores, carpetas y red
- La guardia de idempotencia: la misma acción, un solo efecto
- Presupuestos heredados entre tareas y subtareas
- El control operativo: pausar, limitar y apagar

**Laboratorios**

- Mira qué ve el modelo y qué ve el arnés cuando se usa una clave
- Reintenta una acción con y sin guardia de idempotencia

**La pieza que se agrega:** El agente nunca ve los secretos y cada efecto ocurre una sola vez.

### 11. Registros, auditoría y gobierno de datos

El libro de auditoría, la retención, los datos que el agente puede tocar y la observabilidad para cada audiencia.

- Qué registrar de cada turno y de cada acción
- El libro de auditoría: registros que no se pueden alterar
- Reconstruir y repetir una ejecución
- Retención e identidad en los registros
- El motor de gobierno de datos: clasificación y datos que no salen
- Observabilidad por audiencia: ingeniería, operación y cumplimiento (la observabilidad en general está en DevOps)

**Laboratorios**

- Reconstruye una ejecución desde el libro de auditoría y encuentra la acción que causó el error
- Altera un registro y mira cómo la cadena de hashes lo detecta

**La pieza que se agrega:** Auditoría inalterable: todo lo que el agente hizo se puede reconstruir.

## Parte 4 · Patrones de agentes

Cómo se organiza el trabajo cuando una tarea no cabe en un solo bucle.

### 12. Planificador y ejecutor

Separar el plan de la ejecución, revisar y replanificar.

- Percibir, decidir y actuar: el patrón base
- Planificar primero: el plan como dato
- El ejecutor que sigue el plan paso a paso
- Replanificar cuando algo falla
- El revisor y la reflexión
- Horizontes cortos y puntos de control

**Laboratorios**

- Un plan de 6 pasos: falla el paso 3 y mira cómo replanifica
- Con revisor y sin revisor: compara los errores que llegan al final

**La pieza que se agrega:** Planificador y ejecutor.

### 13. Orquestador y subagentes

Delegar a especialistas con su propio contexto, coordinar traspasos y comunicar agentes.

- Cuándo dividir en varios agentes y cuándo no
- El orquestador: repartir, esperar y juntar
- Subagentes con contexto propio y menos permisos
- El coordinador de traspasos (*handoff*)
- Comunicación e invocación entre agentes
- Presupuestos heredados y límites de profundidad
- El agente como directorio: la configuración que se lee de archivos

**Laboratorios**

- Reparte una investigación entre tres subagentes y mira el contexto de cada uno
- Un traspaso que pierde información, y cómo se arregla

**La pieza que se agrega:** Orquestador y subagentes.

### 14. Memoria a corto y largo plazo y la biblioteca de habilidades

Lo que el agente recuerda entre tareas y los procedimientos que carga solo cuando hacen falta.

- Memoria a corto plazo: la sesión
- Memoria a largo plazo: hechos, preferencias y lecciones
- Escribir y leer memoria con reglas
- La biblioteca de habilidades: procedimientos que se cargan a demanda
- Extensiones y conexiones a fuentes de datos
- Memoria que se corrompe y cómo se limpia

**Laboratorios**

- Mira qué escribe el agente en su memoria después de cada tarea y cuándo la usa
- Carga una habilidad a demanda y mira cuánto contexto ahorra frente a cargarlas todas

**La pieza que se agrega:** Memoria a corto y largo plazo, y habilidades a demanda.

## Parte 5 · Calidad y puesta en marcha

Medir el arnés y juntar todas las piezas.

### 15. Evaluar un arnés

Medir trayectorias y no solo respuestas: banco de tareas, éxito, pasos, costo y mejora frente a la línea base.

- Qué se evalúa en un agente: resultado, trayectoria y seguridad
- El banco de tareas y su entorno
- Métricas: éxito, pasos, costo, aprobaciones y violaciones de política
- Mejora frente a la línea base (*lift*)
- Regresiones al cambiar el modelo, una regla o una herramienta
- La evaluación de aplicaciones en general está en Aplicaciones con IA

**Laboratorios**

- Corre el banco de tareas con dos versiones del arnés y compara éxito, costo y violaciones
- Cambia el modelo y busca la regresión

**La pieza que se agrega:** El arnés de evaluación: cada cambio se mide contra la línea base.

### 16. Un arnés completo, de punta a punta

El camino feliz y los caminos de control, con todas las piezas juntas y el orden para construirlas.

- El camino feliz: un pedido de la entrada al resultado
- Los caminos de control: denegado, aprobación, falla y reanudación
- El chat seguro y la API del arnés
- El orden para construir las piezas
- Del arnés personal al arnés de empresa
- Cómo evoluciona el runtime sin romper a los agentes

**Laboratorios**

- El recorrido completo: sigue un pedido por cada pieza y desvíalo por cada camino de control
- Arma tu arnés: elige las piezas y mira qué riesgos quedan cubiertos y cuáles no

**La pieza que se agrega:** Un arnés gobernable, pieza por pieza.
