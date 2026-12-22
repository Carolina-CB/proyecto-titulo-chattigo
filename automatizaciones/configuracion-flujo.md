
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

## 4. Interacción entre los flujos

Cuando se ejecuta el flujo de escalamiento desde ATDEMO, se genera una nueva solicitud en OPDEMO con el campo Origen de la solicitud establecido como Escalada.

La creación de esta solicitud desencadena el flujo AUTO-OPS-01-PrimeraRespuesta. Sin embargo, al evaluar la condición de origen, el flujo finaliza sin ejecutar el agente Rovo ni generar comentarios automatizados.

Por el contrario, las solicitudes identificadas como Directa continúan con el procesamiento mediante Rovo y la evaluación de los escenarios documentales correspondientes.

## 5. Buenas prácticas aplicadas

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

## 6. Artefactos técnicos

Los siguientes archivos corresponden a las configuraciones exportadas desde Jira Automation en el ambiente DEMO:

- `automatizaciones_AUTO-OP-01-PrimeraRespuesta.json`
- `automatizaciones_AUTO-AT-01-EscalamientoOperaciones.json`
- `automatizaciones_TEST-OPS-01-Contingencia.json`

Estos archivos permiten conservar y versionar las configuraciones implementadas.

## 7. Estado de implementación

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

Queda pendiente la validación integral de seguridad, permisos, calidad de las respuestas y medición de los tiempos de primera respuesta funcional.

Las pruebas corresponden al ambiente DEMO y no constituyen una validación del ambiente productivo.
