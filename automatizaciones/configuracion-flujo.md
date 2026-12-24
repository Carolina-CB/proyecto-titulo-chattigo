
# Configuración de los flujos de automatización

## 1. Flujo de primeras respuestas funcionales

### Identificación

- Nombre: AUTO-OPS-01-PrimeraRespuesta.
- Ambiente: DEMO.
- Espacio: Operaciones y Configuraciones.
- Clave del proyecto: OPDEMO.
- Tecnología: Jira Automation.
- Agente: ROVO-OPS-PrimeraRespuesta.
- Actor de ejecución: Automation for Jira.

### Objetivo

Automatizar y apoyar la generación de primeras respuestas funcionales mediante la integración de Jira, Rovo y Confluence, considerando exclusivamente las solicitudes ingresadas directamente en la Mesa de Operaciones y Configuraciones.

### Configuración del desencadenador

- Evento: creación de una actividad.
- Condición JQL: `project = OPDEMO`.
- Alcance: Operaciones y Configuraciones.
- Se permite que otras automatizaciones y acciones de usuario desencadenen el flujo.

### Criterios de inclusión y exclusión

Se utiliza el campo personalizado `Origen de la solicitud` para determinar si un ticket debe ser procesado por Rovo.

| Valor     | Comportamiento                                |
|-----------|-----------------------------------------------|
| Directa   | Continúa con el procesamiento mediante Rovo.  |
| Escalada  | Finaliza el flujo antes de ejecutar Rovo.     |
| Sin valor | No cumple la condición de inclusión.          |

La condición se evalúa antes de ejecutar el agente, evitando el procesamiento de solicitudes provenientes de otras áreas.

### Componentes del flujo

1. Desencadenador asociado a la creación de un ticket.
2. Validación del proyecto mediante JQL.
3. Validación del campo Origen de la solicitud.
4. Ejecución del agente Rovo.
5. Registro de la respuesta generada por el agente.
6. Creación de variables mediante Smart Values.
7. Registro de los valores recuperados.
8. Evaluación de condiciones mediante bloques IF, ELSE IF y ELSE.
9. Publicación del comentario según el escenario identificado.

### Registro del KPI por Rovo

En la rama pública se exige simultáneamente PUBLICA, GU2, contenido no vacío y documento que coincida con `^CHG-OPE-GU2-.+$`. Después de publicar el comentario, se recuperan los datos de la actividad y se verifica que `Primera respuesta funcional registrada` sea No. Solo entonces se actualizan los cuatro campos del KPI: Sí, fecha `{{issue.comments.last.created}}`, responsable Rovo y tiempo `{{#=}}{{issue.created.diff(issue.comments.last.created).seconds}} / 60{{/}}`.

Las ramas internas y de contingencia no registran el KPI. La protección mediante el indicador evita sobrescrituras en ejecuciones secuenciales; no constituye un bloqueo transaccional. El uso del último comentario supone que este corresponde a la respuesta recién publicada; la concurrencia de comentarios requiere validación adicional.

### Escenarios de procesamiento

| Escenario                 | Clasificación     | Acción                                        |
|---------------------------|-------------------|-----------------------------------------------|
| Consulta funcional        | GU2               | Respuesta pública al cliente.                 |
| Configuración interna     | GU1               | Nota interna con referencia documental.       |
| Ausencia de documentación | SIN_DOCUMENTACION | Nota interna para revisión del analista.      |
| Resultado no válido       | Contingencia      | Nota interna solicitando revisión manual.     |
| Solicitud escalada        | No aplica         | Exclusión del procesamiento mediante Rovo.    |

### Restricciones funcionales

- Rovo no ejecuta configuraciones operativas.
- Rovo no resuelve ni cierra tickets.
- Rovo no realiza escalamientos.
- Rovo no realiza seguimiento de solicitudes.
- Las solicitudes que requieren intervención humana permanecen disponibles para la atención del analista.
- Las notas internas no constituyen una primera respuesta funcional al cliente.

## 2. Flujo de escalamiento a Operaciones

### Identificación

- Nombre: AUTO-AT-01-EscalamientoOperaciones.
- Ambiente: DEMO.
- Espacio de origen: Mesa de Atención al Cliente.
- Clave del proyecto de origen: ATDEMO.
- Espacio de destino: Operaciones y Configuraciones.
- Clave del proyecto de destino: OPDEMO.
- Tecnología: Jira Automation.
- Desencadenador: manual.

### Objetivo

Simular el escalamiento de solicitudes desde la Mesa de Atención al Cliente hacia la Mesa de Operaciones y Configuraciones, permitiendo validar los criterios de exclusión establecidos para el procesamiento automatizado mediante Rovo.

### Componentes del flujo

1. Ejecución manual de la automatización desde un ticket de ATDEMO.
2. Creación de una nueva solicitud en OPDEMO.
3. Incorporación del resumen y descripción del ticket original.
4. Registro del identificador y enlace del ticket de origen.
5. Asignación del valor Escalada al campo Origen de la solicitud.
6. Asignación del tipo de solicitud correspondiente.
7. Vinculación del ticket original con el ticket generado mediante la relación `relates to`.
8. Incorporación de una nota interna en el ticket original, informando el escalamiento realizado.

### Configuración de la solicitud generada

| Campo                     | Valor                         |
|---------------------------|-------------------------------|
| Proyecto                  | OPDEMO                        |
| Tipo de actividad         | [System] Service request      |
| Tipo de solicitud         | Solicitud de configuraciones  |
| Resumen                   | `{{issue.summary}}`           |
| Descripción original      | `{{issue.description}}`       |
| Ticket de origen          | `{{issue.key}}`               |
| Enlace de origen          | `{{issue.url}}`               |
| Origen de la solicitud    | Escalada                      |
| Tipo de vínculo           | relates to                    |

### Restricciones funcionales

- El escalamiento es iniciado manualmente por un usuario autorizado.
- El flujo no utiliza Rovo.
- El flujo no genera respuestas públicas al cliente.
- La solicitud generada queda pendiente de atención por parte del equipo de Operaciones.
- La solicitud escalada queda excluida del procesamiento automatizado de primeras respuestas funcionales.

Este flujo constituye un componente complementario del ambiente DEMO, utilizado para validar los límites del alcance de la solución principal.

## 3. Flujo de pruebas de contingencia

### Identificación

- Nombre: TEST-OPS-01-Contingencia.
- Ambiente: DEMO.
- Proyecto: OPDEMO.
- Tecnología: Jira Automation.
- Estado final: deshabilitado (DISABLED).

### Objetivo

Validar de forma controlada la lógica de decisión y el mecanismo de contingencia mediante respuestas JSON simuladas, sin invocar al agente Rovo ni publicar mensajes al cliente.

### Configuración del desencadenador

- Ejecución manual por usuarios del grupo `jira-users-demo-chattigo`.
- Condición JQL: `project = OPDEMO AND key = OPDEMO-16`.
- Origen de la solicitud: Directa.
- Entrada obligatoria de tipo párrafo: `respuestaSimulada`.
- Smart Value de entrada: `{{userInputs.respuestaSimulada}}`.

### Procesamiento de variables

La respuesta simulada se almacena en `respuestaPrueba` para el registro de auditoría. Los campos se extraen mediante `jsonStringToObject`, utilizando directamente la entrada del usuario.

| Variable | Smart Value |
|---|---|
| tipoRespuesta | `{{jsonStringToObject(userInputs.respuestaSimulada).tipo_respuesta}}` |
| clasificacionDocumental | `{{jsonStringToObject(userInputs.respuestaSimulada).clasificacion_documental}}` |
| contenidoRespuesta | `{{jsonStringToObject(userInputs.respuestaSimulada).respuesta}}` |
| documentoReferencia | `{{jsonStringToObject(userInputs.respuestaSimulada).documento}}` |
| urlDocumento | `{{jsonStringToObject(userInputs.respuestaSimulada).url_documento}}` |

### Lógica condicional

| Rama | Condiciones | Acción |
|---|---|---|
| IF | PUBLICA, GU2, contenido no vacío y documento que coincide con `^CHG-OPE-GU2-.+$` | Nota interna identificada como RAMA PUBLICA, con el contenido simulado. |
| ELSE IF | INTERNA, clasificación GU1, GU2 o SIN_DOCUMENTACION y contenido no vacío | Nota interna identificada como RAMA INTERNA, con clasificación, contenido y referencia documental. |
| ELSE | No se cumplen las condiciones anteriores | Nota interna de contingencia solicitando revisión manual. |

Las condiciones de cada rama IF y ELSE IF deben cumplirse en conjunto. La longitud del contenido se evalúa mediante `{{contenidoRespuesta.trim.length}}`, comparada con cero.

### Medidas de control

- La automatización está restringida al ticket de prueba OPDEMO-16.
- Las tres acciones de comentario tienen `publicComment: false`.
- Se registra la entrada simulada y los valores extraídos en auditoría.
- No se modifica el estado del ticket ni se invoca Rovo.
- Se deshabilita la regla al finalizar las pruebas.
- Las notas simuladas no se consideran primeras respuestas funcionales ni se incluyen en la medición del KPI.

Este flujo es independiente de la automatización principal y no constituye un mecanismo de recuperación ante una interrupción real de Rovo. Las pruebas verifican la lógica condicional con entradas simuladas, no la disponibilidad del servicio ni la existencia de los documentos ficticios utilizados.

### Validación aislada del KPI: TEST-OPS-02-ValidacionKPI

Regla manual restringida a OPDEMO-26 en OPDEMO, exportada deshabilitada y sin desencadenamiento por otras reglas. Actualiza los datos del ticket y registra fechas, autor, cantidad de comentarios y cálculo en auditoría. Condiciones acumulativas: KPI registrado = Sí; origen Directa; responsable Rovo; tiempo registrado inferior a cero; exactamente un comentario; diferencia calculada superior a cero. Si se cumplen, actualiza exclusivamente el tiempo funcional con `{{#=}}{{issue.created.diff(issue.comments.last.created).seconds}} / 60{{/}}`. No llama a Rovo, publica comentarios ni cambia el estado.

Según los resultados y evidencias registrados previamente en la conversación, OPDEMO-26 presentó inicialmente −0,633 minutos. La diferencia correcta fue de 38 segundos (0,633 minutos redondeados). La prueba aislada de cálculo se registró a las 00:19:49 y la corrección a las 00:38:26 del 24/12/2026, con ocho pasos y resultado exitoso en esta última ejecución. El campo quedó en +0,633 minutos. Las capturas registradas son `DEMO_KPI_OPDEMO-26_Tiempo_Corregido.png` y `DEMO_KPI_OPDEMO-26_Auditoria_Correccion.png`. Los antecedentes se recuperaron del historial; las imágenes originales no se reinspeccionaron en esta actualización.

No forma parte del flujo operativo ni de la muestra integrada de OPDEMO-27 y OPDEMO-28.

## 4. Flujo de registro del KPI por analista

### Identificación y objetivo

- Nombre: AUTO-OPS-02-RegistroKPIAnalista.
- Ambiente: DEMO; proyecto OPDEMO.
- Desencadenador: actividad comentada.
- No permite desencadenamiento por otras automatizaciones (`canOtherRuleTrigger: false`).

Registra la primera respuesta pública de un analista autorizado cuando el ticket directo todavía no tiene una primera respuesta funcional registrada.

### Condiciones y acciones

1. Origen de la solicitud igual a Directa.
2. Primera respuesta funcional registrada igual a No.
3. `{{comment.internal}}` igual a `false`.
4. Iniciador perteneciente al rol `Service Desk Team`.
5. Iniciador distinto de la cuenta Automation for Jira.
6. Actualización de los cuatro campos del KPI.
7. Registro de auditoría del ticket, autor, visibilidad, fechas, responsable y tiempo.

| Campo | Valor registrado |
|---|---|
| Primera respuesta funcional registrada | Sí |
| Fecha de primera respuesta funcional | `{{comment.created}}` |
| Responsable de primera respuesta funcional | Analista de Operaciones |
| Tiempo de primera respuesta funcional (minutos) | `{{#=}}{{issue.created.diff(comment.created).seconds}} / 60{{/}}` |

El flujo no publica comentarios ni modifica el estado. Excluye notas internas, comentarios de clientes que no pertenecen al rol autorizado, solicitudes escaladas y tickets con KPI ya registrado. La condición técnica identifica comentarios públicos de analistas autorizados; no evalúa semánticamente si el contenido es funcional. El equipo debe reservar la primera respuesta pública del analista para contenido funcional.

## 5. Flujo de acuse de recibo

### Identificación y objetivo

- Nombre: AUTO-OPS-03-AcuseRecibo.
- Ambiente: DEMO; proyecto OPDEMO.
- Estado: habilitado.
- Actor: Automation for Jira.
- Desencadenador: creación de actividad.
- `canOtherRuleTrigger: false`.

Informa al cliente de la recepción de su solicitud y de los plazos establecidos en el SLA, sin constituir una respuesta funcional.

### Componentes y restricciones

1. Creación de actividad en OPDEMO.
2. Validación del origen Directa.
3. Publicación del mensaje de recepción con referencia `{{issue.key}}`, notificaciones habilitadas (`sendNotifications: true`) y prevención de comentarios idénticos duplicados (`addCommentOnce: true`).
4. Registro de auditoría con ticket, fecha de creación, fecha de ejecución, origen, visibilidad, tipo de respuesta, exclusión del KPI y responsable de ejecución.

No invoca Rovo, no modifica los campos del KPI, no resuelve ni cambia el estado del ticket. Las solicitudes escaladas quedan fuera del alcance. En OPDEMO-29 no se observó ejecución de este flujo, coherente con la restricción de desencadenamiento por otras reglas; ello no demuestra por sí solo la ejecución de la condición Directa en una solicitud escalada.

## 6. Campos personalizados y medición del KPI

| Campo | Tipo | Valor inicial esperado | Valor al registrar |
|---|---|---|---|
| Primera respuesta funcional registrada | Selección | No | Sí |
| Fecha de primera respuesta funcional | Fecha y hora | Sin valor | Fecha del comentario funcional |
| Responsable de primera respuesta funcional | Selección | Sin valor | Rovo o Analista de Operaciones |
| Tiempo de primera respuesta funcional (minutos) | Numérico | Sin valor | Diferencia en segundos dividida por 60 |

El KPI mide minutos transcurridos desde la creación de una solicitud directa hasta su primera respuesta pública funcional. La meta es un promedio de 30 minutos o menos. Se consideran ambos responsables y se excluyen acuses de recibo, notas internas, solicitudes escaladas y comentarios de pruebas simuladas. Los tickets directos pendientes deben identificarse separadamente, sin asignarles tiempo cero.

El SLA nativo `Time to first response` puede completarse con el acuse de recibo público; por ello no sustituye al KPI personalizado. La medición del KPI utiliza tiempo transcurrido, no el calendario de horas hábiles del SLA. Los resultados DEMO no acreditan el cumplimiento de la meta en producción.

## 7. Interacción entre los flujos

Cuando se ejecuta el flujo de escalamiento desde ATDEMO, se genera una nueva solicitud en OPDEMO con el campo Origen de la solicitud establecido como Escalada.

La creación de esta solicitud desencadena el flujo AUTO-OPS-01-PrimeraRespuesta. Sin embargo, al evaluar la condición de origen, el flujo finaliza sin ejecutar el agente Rovo ni generar comentarios automatizados.

Por el contrario, las solicitudes identificadas como Directa continúan con el procesamiento mediante Rovo y la evaluación de los escenarios documentales correspondientes. Para solicitudes directas creadas por usuarios, el flujo de acuse de recibo se ejecuta independientemente del flujo principal; el orden relativo no está garantizado por una dependencia explícita. En los casos probados el acuse precedió a la respuesta funcional.

Si Rovo publica una respuesta funcional, AUTO-OPS-01 registra el KPI. Si genera una nota interna, el registro queda pendiente hasta que un analista autorizado publique su primera respuesta mediante AUTO-OPS-02. El acuse no debe activar el registro del analista. Los tickets escalados permanecen fuera de ambos mecanismos de registro.

La regla TEST-OPS-02 es manual e independiente de los flujos operativos.

## 8. Buenas prácticas aplicadas

- Separación de responsabilidades.
- Modularidad mediante bloques funcionales.
- Nomenclatura estandarizada.
- Reutilización de variables.
- Validación previa a la publicación de comentarios.
- Control de visibilidad de las respuestas.
- Trazabilidad mediante registros de auditoría.
- Trazabilidad entre solicitudes de diferentes proyectos.
- Validación del origen antes de ejecutar el agente.
- Prevención del procesamiento de solicitudes fuera del alcance.
- Manejo de resultados inesperados mediante un bloque de contingencia.
- Control de versiones de las configuraciones exportadas.
- Separación de las pruebas controladas respecto del flujo principal.
- Restricción de las pruebas a un ticket específico y uso exclusivo de notas internas.
- Deshabilitación del flujo de pruebas tras su ejecución.
- Separación del acuse de recibo respecto de la medición funcional.
- Control del registro único del KPI mediante indicador de respuesta registrada.
- Validación de visibilidad y rol del iniciador para el registro por analista.

## 9. Artefactos técnicos

Los siguientes archivos corresponden a las configuraciones exportadas desde Jira Automation en el ambiente DEMO:

- `automatizaciones_AUTO-OP-01-PrimeraRespuesta.json`
- `automatizaciones_AUTO-AT-01-EscalamientoOperaciones.json`
- `automatizaciones_TEST-OPS-01-Contingencia.json`
- `automatizaciones_TEST-OPS-02-ValidacionKPI.json`
- `automatizaciones_AUTO-OPS-02-RegistroKPIAnalista.json`
- `automatizaciones_AUTO-OPS-03-AcuseRecibo.json`

Estos archivos permiten conservar y versionar las configuraciones implementadas.

## 10. Estado de implementación

Se realizaron pruebas funcionales de los escenarios principales de procesamiento mediante Rovo:

- Respuesta pública al cliente.
- Nota interna con documentación.
- Nota interna sin documentación.

El 22 de diciembre de 2026 se realizaron pruebas adicionales para validar los criterios de inclusión y exclusión de solicitudes.

| Ticket                | Escenario evaluado                                        | Resultado |
|-----------------------|-----------------------------------------------------------|-----------|
| ATDEMO-1 / OPDEMO-11  | Creación y vinculación de una solicitud escalada          | Exitoso   |
| ATDEMO-2 / OPDEMO-12  | Escalamiento y exclusión del procesamiento mediante Rovo  | Exitoso   |
| OPDEMO-13             | Solicitud directa con generación de nota interna GU1      | Exitoso   |
| OPDEMO-14             | Solicitud directa con generación de respuesta pública GU2 | Exitoso   |

Los resultados permiten validar el comportamiento diferenciado entre solicitudes directas y escaladas en los escenarios evaluados.

### Pruebas controladas de contingencia

El 22 de diciembre de 2026 se validaron las tres ramas del flujo de pruebas en OPDEMO-16, mediante entradas JSON simuladas.

| Ticket | Entrada simulada | Rama esperada y ejecutada | Hora de auditoría | Resultado |
|---|---|---|---|---|
| OPDEMO-16 | PUBLICA + GU2 | IF | 10:12:40 | Exitoso |
| OPDEMO-16 | INTERNA + GU1 | ELSE IF | 10:14:34 | Exitoso |
| OPDEMO-16 | PUBLICA + GU1 | ELSE | 10:17:13 | Exitoso |

Las tres pruebas finales generaron notas internas y finalizaron con éxito. La combinación inconsistente PUBLICA + GU1 fue rechazada por las condiciones de clasificación y derivada a revisión manual mediante la rama ELSE. El ticket permaneció pendiente de atención y la automatización de pruebas quedó deshabilitada.

Los resultados corresponden a tres escenarios simulados aprobados de tres ejecutados en el ciclo final. No representan una medición de la precisión de Rovo ni de los tiempos de primera respuesta funcional.

### Validación integrada del acuse y KPI (24 de diciembre de 2026)

| Ticket | Escenario | Acuse | Responsable KPI | Tiempo funcional | Resultado |
|---|---|---|---|---|---|
| OPDEMO-27 | Solicitud directa, atención por analista | Sí | Analista de Operaciones | 7,3 min (438 s) | Exitoso |
| OPDEMO-28 | Solicitud directa, respuesta pública GU2 | Sí | Rovo | 0,25 min (15 s) | Exitoso |
| ATDEMO-3 / OPDEMO-29 | Escalamiento desde Atención al Cliente | No | No aplica | Sin valor | Exitoso |

En OPDEMO-28 el acuse se registró a las 02:26:21 y el comentario funcional a las 02:26:34; posteriormente se actualizaron los campos del KPI. En OPDEMO-29 se verificó el vínculo con ATDEMO-3, origen Escalada, ausencia de comentarios automatizados y campos funcionales sin registrar. El flujo principal finalizó al no cumplirse la condición de origen, sin invocar Rovo. El flujo de acuse no presentó ejecución para este ticket.

Las pruebas demuestran el registro diferenciado del KPI en los escenarios evaluados, sin atribuir al acuse un tiempo funcional. Queda pendiente la evaluación integral de seguridad, permisos, calidad documental, concurrencia y cumplimiento de la meta de tiempos sobre una muestra representativa.

Las pruebas corresponden al ambiente DEMO y no constituyen una validación del ambiente productivo.
