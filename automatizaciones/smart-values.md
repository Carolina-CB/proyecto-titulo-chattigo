
# Smart Values y expresiones de validación

## Objetivo

Centralizar la documentación de las variables, valores inteligentes y expresiones de validación utilizadas en los flujos de automatización del ambiente DEMO:

- AUTO-OPS-01-PrimeraRespuesta.
- AUTO-AT-01-EscalamientoOperaciones.
- TEST-OPS-01-Contingencia.
- AUTO-OPS-02-RegistroKPIAnalista.
- AUTO-OPS-03-AcuseRecibo.

## 1. Flujo AUTO-OPS-01-PrimeraRespuesta

### Variables de entrada

| Smart Value               | Descripción                           |
|---------------------------|---------------------------------------|
| `{{issue.key}}`           | Identificador del ticket.             |
| `{{issue.summary}}`       | Asunto de la solicitud.               |
| `{{issue.description}}`   | Descripción de la solicitud.          |
| `{{agentResponse}}`       | Respuesta completa generada por Rovo. |

### Variables de procesamiento

| Variable                  | Smart Value                                           |
|---------------------------|-------------------------------------------------------|
| tipoRespuesta             | `{{agentResponse.asObject.tipo_respuesta}}`           |
| clasificacionDocumental   | `{{agentResponse.asObject.clasificacion_documental}}` |
| contenidoRespuesta        | `{{agentResponse.asObject.respuesta}}`                |
| documentoReferencia       | `{{agentResponse.asObject.documento}}`                |
| urlDocumento              | `{{agentResponse.asObject.url_documento}}`            |

La propiedad `asObject` permite acceder individualmente a los atributos del objeto JSON generado por Rovo.

### Validación del origen de la solicitud

Antes de ejecutar el agente Rovo, se evalúa el campo personalizado Origen de la solicitud mediante una condición nativa de Jira Automation.

| Campo                  | Operador     | Valor     |
|------------------------|--------------|-----------|
| Origen de la solicitud | Es igual a   | Directa   |

Las solicitudes escaladas o que no tengan definido el origen no cumplen esta condición y quedan excluidas del procesamiento mediante Rovo.

La condición fue validada el 22 de diciembre de 2026 en el ambiente DEMO:

| Origen | Ticket | Resultado |
|---|---|---|
| Directa | OPDEMO-17 | Ejecución de Rovo y nota interna GU1. |
| Escalada | OPDEMO-12 | Exclusión antes de ejecutar Rovo. |
| Sin valor (Ninguno) | OPDEMO-18 | Exclusión antes de ejecutar Rovo, sin comentarios automatizados. |

El escenario sin origen se creó directamente en Jira, donde fue posible dejar el campo vacío. En el portal del cliente, el usuario no puede modificar dicho campo.

### Expresiones de validación

Validación de clasificación documental para notas internas:

`^(GU1|SIN_DOCUMENTACION|GU2)$`

Validación de nomenclatura documental GU2:

`^CHG-OPE-GU2-.+$`

Validación de contenido no vacío:

`{{agentResponse.asObject.respuesta.trim.length}}`

El resultado debe ser mayor que cero.

### Valores de clasificación

| Atributo                  | Valor             | Descripción                               |
|---------------------------|-------------------|-------------------------------------------|
| tipo_respuesta            | PUBLICA           | Respuesta visible para el cliente.        |
| tipo_respuesta            | INTERNA           | Nota interna para el analista.            |
| clasificacion_documental  | GU1               | Procedimiento de configuración interna.   |
| clasificacion_documental  | GU2               | Procedimiento funcional para el cliente.  |
| clasificacion_documental  | SIN_DOCUMENTACION | Ausencia de documentación pertinente.     |

### Publicación de respuestas públicas

Se utiliza el siguiente Smart Value para recuperar el contenido de la respuesta funcional generada por Rovo:

`{{agentResponse.asObject.respuesta}}`

El comentario se publica con visibilidad para el cliente únicamente cuando se cumplen las condiciones establecidas en el bloque IF.

### Publicación de notas internas

Se utilizan los siguientes Smart Values para construir el comentario de uso interno:

- `{{agentResponse.asObject.clasificacion_documental}}`
- `{{agentResponse.asObject.respuesta}}`
- `{{agentResponse.asObject.documento}}`
- `{{agentResponse.asObject.url_documento}}`

La información permite entregar al analista una clasificación preliminar, una orientación funcional y una referencia documental cuando se encuentra disponible.

### Registro del KPI de Rovo

Después de publicar la respuesta pública GU2, el flujo recupera los datos de la actividad y comprueba que `Primera respuesta funcional registrada` sea No antes de editar los campos.

| Campo | Valor |
|---|---|
| Primera respuesta funcional registrada | Sí |
| Fecha de primera respuesta funcional | `{{issue.comments.last.created}}` |
| Responsable de primera respuesta funcional | Rovo |
| Tiempo de primera respuesta funcional (minutos) | `{{#=}}{{issue.created.diff(issue.comments.last.created).seconds}} / 60{{/}}` |

La expresión calcula minutos transcurridos desde la creación hasta el último comentario disponible después de recuperar los datos. En OPDEMO-28 se registraron 0,25 minutos (15 segundos). Las notas internas no actualizan el KPI. Existe un riesgo de concurrencia si otro comentario se publica antes de recuperar los datos; la condición de registro previo tampoco constituye un bloqueo atómico.

## 2. Flujo AUTO-AT-01-EscalamientoOperaciones

### Smart Values del ticket de origen

| Smart Value               | Descripción                                   |
|---------------------------|-----------------------------------------------|
| `{{issue.key}}`           | Identificador del ticket original en ATDEMO.  |
| `{{issue.summary}}`       | Resumen del ticket original.                  |
| `{{issue.description}}`   | Descripción del ticket original.              |
| `{{issue.url}}`           | Enlace al ticket original.                    |

Estos valores permiten recuperar la información de la solicitud y conservar su trazabilidad durante la creación del ticket en OPDEMO.

### Smart Values del ticket generado

| Smart Value            | Descripción                                  |
|------------------------|----------------------------------------------|
| `{{createdIssue.key}}` | Identificador del ticket generado en OPDEMO. |
| `{{createdIssue.url}}` | Enlace al ticket generado en OPDEMO.         |

Estos valores se utilizan en la configuración del comentario interno incorporado al ticket original después de crear la solicitud escalada.

El 22 de diciembre de 2026 se verificó manualmente el comentario interno de ATDEMO-2: `createdIssue.key` recuperó OPDEMO-12 y `createdIssue.url` recuperó un enlace funcional hacia ese ticket (CP-OPS-16).

### Construcción de la descripción del ticket escalado

Solicitud escalada desde la Mesa de Atención al Cliente.

Ticket de origen: {{issue.key}}

Enlace al ticket original: {{issue.url}}

Descripción de la solicitud:

{{issue.description}}

### Construcción del comentario interno

Solicitud escalada a la Mesa de Operaciones y Configuraciones.

Ticket generado: {{createdIssue.key}}

Enlace: {{createdIssue.url}}

La solicitud queda pendiente de atención por parte del equipo de Operaciones.

### Valores de configuración complementarios

| Campo                         | Valor         |
|-------------------------------|---------------|
| Proyecto de origen            | ATDEMO        |
| Proyecto de destino           | OPDEMO        |
| Origen de la solicitud        | Escalada      |
| Tipo de vínculo               | relates to    |
| Visibilidad del comentario    | Interna       |

El campo Origen de la solicitud se establece durante la creación del ticket, permitiendo que el flujo de primeras respuestas funcionales identifique y excluya las solicitudes escaladas.

## 3. Flujo TEST-OPS-01-Contingencia

### Entrada y variables de procesamiento

El desencadenador manual solicita un campo obligatorio de tipo párrafo llamado `respuestaSimulada`. La prueba está restringida mediante JQL a `project = OPDEMO AND key = OPDEMO-16` y requiere origen Directa.

| Variable | Smart Value |
|---|---|
| respuestaPrueba | `{{userInputs.respuestaSimulada}}` |
| tipoRespuesta | `{{jsonStringToObject(userInputs.respuestaSimulada).tipo_respuesta}}` |
| clasificacionDocumental | `{{jsonStringToObject(userInputs.respuestaSimulada).clasificacion_documental}}` |
| contenidoRespuesta | `{{jsonStringToObject(userInputs.respuestaSimulada).respuesta}}` |
| documentoReferencia | `{{jsonStringToObject(userInputs.respuestaSimulada).documento}}` |
| urlDocumento | `{{jsonStringToObject(userInputs.respuestaSimulada).url_documento}}` |

La variable `respuestaPrueba` conserva el texto de entrada para auditoría. La función `jsonStringToObject()` procesa directamente la entrada manual. A diferencia de la automatización principal, no existe una respuesta real del agente Rovo en este flujo.

### Condiciones de validación

| Rama | Smart Value | Operador | Valor |
|---|---|---|---|
| IF | `{{tipoRespuesta}}` | Igual a | PUBLICA |
| IF | `{{clasificacionDocumental}}` | Igual a | GU2 |
| IF | `{{contenidoRespuesta.trim.length}}` | Mayor que | 0 |
| IF | `{{documentoReferencia}}` | Coincide con expresión regular | `^CHG-OPE-GU2-.+$` |
| ELSE IF | `{{tipoRespuesta}}` | Igual a | INTERNA |
| ELSE IF | `{{clasificacionDocumental}}` | Coincide con expresión regular | `^(GU1\|SIN_DOCUMENTACION\|GU2)$` |
| ELSE IF | `{{contenidoRespuesta.trim.length}}` | Mayor que | 0 |

Cada bloque exige el cumplimiento conjunto de sus condiciones. ELSE se ejecuta cuando ninguna de las ramas anteriores coincide. La expresión regular comprueba la nomenclatura, no la existencia del documento. La URL no es una condición de selección de rama.

### Construcción de comentarios

Rama IF:

```text
[PRUEBA DE CONTINGENCIA - RAMA PUBLICA]

{{contenidoRespuesta}}
```

Rama ELSE IF:

```text
[PRUEBA DE CONTINGENCIA - RAMA INTERNA]

Análisis preliminar simulado de Rovo.

Clasificación: {{clasificacionDocumental}}

{{contenidoRespuesta}}

Documento de referencia: {{documentoReferencia}}

Enlace: {{urlDocumento}}

Se requiere revisión por parte de un analista de Operaciones.
```

Rama ELSE:

```text
[PRUEBA DE CONTINGENCIA - RAMA ELSE]

No fue posible validar el resultado del procesamiento automatizado de Rovo.

Se requiere la revisión manual de la solicitud por parte de un analista de Operaciones.
```

Las tres acciones generan exclusivamente notas internas (`publicComment: false`). Incluso la rama denominada PUBLICA es una simulación interna. Un valor JSON nulo en `url_documento` se visualizó como un campo vacío durante las pruebas.

### Registros de auditoría

```text
Ticket: {{issue.key}} Modo de ejecución: PRUEBA DE CONTINGENCIA Respuesta simulada: {{respuestaPrueba}}
```

```text
PRUEBA DE CONTINGENCIA TIPO: [{{tipoRespuesta}}] CLASIFICACION: [{{clasificacionDocumental}}] DOCUMENTO: [{{documentoReferencia}}] URL: [{{urlDocumento}}] RESPUESTA: [{{contenidoRespuesta}}]
```

El flujo se deshabilitó al finalizar las pruebas. No invoca Rovo, no modifica el estado del ticket y sus notas no se incluyen en el KPI de primera respuesta funcional.

### Smart Values de TEST-OPS-02-ValidacionKPI

| Expresión | Finalidad |
|---|---|
| `{{issue.key}}` | Ticket |
| `{{issue.created}}` | Creación |
| `{{issue.comments.last.created}}` | Fecha del último comentario |
| `{{issue.comments.last.author.displayName}}` | Autor |
| `{{issue.comments.size}}` | Cantidad de comentarios |
| `{{issue.created.diff(issue.comments.last.created).seconds}}` | Diferencia en segundos |

Conversión: `{{#=}}{{issue.created.diff(issue.comments.last.created).seconds}} / 60{{/}}`.

Condiciones acumulativas: KPI registrado = Sí; origen Directa; responsable Rovo; tiempo registrado inferior a cero; exactamente un comentario; diferencia calculada superior a cero. La restricción de un comentario corresponde exclusivamente a OPDEMO-26, no al flujo integrado con acuse.

Según los resultados y evidencias registrados previamente en la conversación, OPDEMO-26 presentó inicialmente −0,633 minutos. La diferencia correcta fue de 38 segundos (0,633 minutos redondeados). La prueba aislada de cálculo se registró a las 00:19:49 y la corrección a las 00:38:26 del 24/12/2026, con ocho pasos y resultado exitoso en esta última ejecución. El campo quedó en +0,633 minutos. Las capturas registradas son `DEMO_KPI_OPDEMO-26_Tiempo_Corregido.png` y `DEMO_KPI_OPDEMO-26_Auditoria_Correccion.png`. Los antecedentes se recuperaron del historial; las imágenes originales no se reinspeccionaron en esta actualización.

## 4. Flujo AUTO-OPS-02-RegistroKPIAnalista

### Condiciones de registro

El desencadenador es Actividad comentada. Se exige origen Directa, campo Primera respuesta funcional registrada igual a No, comentario público, iniciador perteneciente al rol Service Desk Team y distinto de la cuenta Automation for Jira. La propiedad `canOtherRuleTrigger` es false. Un campo de registro vacío no equivale a No.

| Smart Value | Descripción |
|---|---|
| `{{comment.internal}}` | Visibilidad interna; se exige false. |
| `{{comment.created}}` | Fecha del comentario desencadenante. |
| `{{comment.author.displayName}}` | Nombre del autor para auditoría. |
| `{{comment.author.accountId}}` | Identificador del autor para auditoría. |
| `{{issue.created}}` | Fecha de creación del ticket. |
| `{{issue.created.diff(comment.created).seconds}}` | Diferencia en segundos. |

### Actualización de campos

| Campo | Valor |
|---|---|
| Primera respuesta funcional registrada | Sí |
| Fecha de primera respuesta funcional | `{{comment.created}}` |
| Responsable de primera respuesta funcional | Analista de Operaciones |
| Tiempo de primera respuesta funcional (minutos) | `{{#=}}{{issue.created.diff(comment.created).seconds}} / 60{{/}}` |

La fórmula utiliza el comentario desencadenante, no el último comentario del ticket. El flujo no analiza semánticamente el texto: considera funcional el primer comentario público del analista autorizado, conforme al procedimiento definido. Las respuestas posteriores no deben sobrescribir el registro; esta protección se verificó secuencialmente, no bajo concurrencia simultánea.

## 5. Flujo AUTO-OPS-03-AcuseRecibo

| Smart Value | Uso |
|---|---|
| `{{issue.key}}` | Identificador dinámico en el mensaje público y auditoría. |
| `{{issue.created}}` | Fecha de creación para auditoría. |
| `{{now}}` | Fecha de ejecución del registro de auditoría, no fecha de respuesta funcional. |

La regla se ejecuta al crear una solicitud directa. Configuración exportada: `publicComment: true`, `sendNotifications: true`, `addCommentOnce: true` y `canOtherRuleTrigger: false`. No edita campos del KPI ni el estado. El acuse puede completar el SLA nativo de Jira, pero no constituye respuesta funcional. El mensaje de auditoría indica esta exclusión; la protección efectiva depende de las condiciones de los flujos de registro.

## 6. Convenciones de nomenclatura

- Variables de Jira Automation: camelCase.
- Atributos JSON: snake_case.
- Identificadores documentales: códigos estandarizados en mayúsculas.
- Automatizaciones de Operaciones: prefijo AUTO-OPS.
- Automatizaciones de Atención al Cliente: prefijo AUTO-AT.
- Automatizaciones de pruebas de Operaciones: prefijo TEST-OPS.
- Identificadores de proyectos DEMO: OPDEMO y ATDEMO.

## 7. Correcciones técnicas

Durante las pruebas iniciales se identificaron las siguientes incidencias:

1. La función jsonStringToObject() no recuperaba correctamente los atributos de la respuesta de Rovo. Se reemplazó por la propiedad agentResponse.asObject.

2. La expresión regular de clasificación documental contenía caracteres de escape incorrectos. Se corrigió utilizando el operador de alternancia sin barras invertidas.

3. El flujo de primeras respuestas funcionales no se desencadenaba cuando la solicitud era creada mediante otra automatización. Se modificó su configuración para permitir que otras automatizaciones y acciones de usuario desencadenen el flujo.

4. En el flujo de contingencia, el uso de `respuestaPrueba.asObject` no recuperaba correctamente los atributos del texto simulado. Se utilizó `jsonStringToObject(userInputs.respuestaSimulada)` directamente para cada atributo.

5. Los comentarios de prueba inicialmente utilizaban expresiones de extracción que no devolvían el contenido esperado. Se reemplazaron por las variables de procesamiento ya calculadas, como `{{contenidoRespuesta}}`.

6. Durante las repeticiones de prueba, Jira omitió comentarios repetidos. La configuración final exportada establece `addCommentOnce: false` en las tres acciones de comentario del flujo de contingencia.

Las correcciones fueron verificadas mediante pruebas funcionales en el ambiente DEMO.

## 8. Reutilización y mantenibilidad

La extracción de los atributos de la respuesta de Rovo se realiza mediante variables de procesamiento y expresiones Smart Values.

La utilización de una estructura JSON estandarizada facilita la identificación, validación y recuperación de los atributos requeridos por Jira Automation.

Los Smart Values utilizados en el flujo de escalamiento permiten reutilizar dinámicamente la información del ticket original y del ticket generado, evitando incorporar identificadores y enlaces estáticos en la configuración.

La separación de responsabilidades entre los cinco flujos documentados facilita su mantenimiento, modificación y control de versiones.

## 9. Trazabilidad y validación

La ejecución de los flujos y la evaluación de sus condiciones pueden verificarse mediante los registros de auditoría de Jira Automation.

Las pruebas realizadas el 22 de diciembre de 2026 permitieron verificar:

- Recuperación de información del ticket original.
- Creación de solicitudes escaladas.
- Vinculación entre tickets de ATDEMO y OPDEMO.
- Exclusión de solicitudes escaladas antes de ejecutar Rovo.
- Procesamiento de solicitudes directas.
- Recuperación de atributos de la respuesta JSON de Rovo.
- Generación de notas internas con documentación.
- Generación de respuestas públicas al cliente.

Las pruebas controladas en OPDEMO-16 del 22 de diciembre de 2026 verificaron adicionalmente:

| Hora de inicio | Entrada simulada | Rama | Resultado |
|---|---|---|---|
| 10:12:40 | PUBLICA / GU2 | IF | Nota interna con contenido simulado recuperado correctamente. |
| 10:14:34 | INTERNA / GU1 | ELSE IF | Nota interna con clasificación, contenido y documento. |
| 10:17:13 | PUBLICA / GU1 | ELSE | Nota interna de contingencia por inconsistencia. |

Estas pruebas validan la extracción de atributos y la selección de ramas con entradas simuladas. No acreditan una recuperación ante una caída real de Rovo ni la existencia de los documentos ficticios.

### Validaciones complementarias del 22 de diciembre de 2026

| Caso | Ticket | Resultado |
|---|---|---|
| CP-OPS-16 | ATDEMO-2 / OPDEMO-12 | APROBADO: comprobación manual del comentario interno, identificador y enlace funcional. |
| CP-OPS-20 (control positivo) | OPDEMO-17 | Origen Directa, ejecución de Rovo y nota interna GU1. |
| CP-OPS-20 (exclusión) | OPDEMO-18 | APROBADO: origen vacío, condición no cumplida y finalización antes de ejecutar Rovo. |

| Ticket | Inicio de ejecución | ID de auditoría | Estado |
|---|---|---|---|
| OPDEMO-17 | 14:16:39 | `f5567dda-b046-43c1-9b37-d8638e8289b1` | Finalizado con éxito |
| OPDEMO-18 | 14:17:53 | `cc9bf83c-b855-4a92-b8e9-8cb139f5c061` | Finalizado con éxito |

En OPDEMO-17 se registró la acción de comentario a las 14:16:53. En OPDEMO-18 se registraron únicamente el desencadenador y la evaluación de la condición de origen. La finalización exitosa corresponde a la exclusión prevista, no a la ejecución del agente.

Los tiempos de auditoría y las notas internas no constituyen mediciones de primera respuesta funcional pública. Estas validaciones no requirieron cambios de configuración ni generaron nuevas incidencias técnicas.

### Validaciones del 24 de diciembre de 2026

| Ticket | Escenario | Resultado |
|---|---|---|
| OPDEMO-13 | Nota interna, primera respuesta pública y segunda respuesta del analista | Exclusión de nota interna, registro inicial y conservación de valores. |
| OPDEMO-16 | Comentario público del cliente | Sin registro del KPI. |
| OPDEMO-12 | Respuesta pública del analista en solicitud escalada | Sin registro del KPI. |
| OPDEMO-27 | Acuse, nota interna GU1 y respuesta pública del analista | 438 segundos / 60 = 7,3 minutos. |
| OPDEMO-28 | Acuse y respuesta pública GU2 de Rovo | 15 segundos / 60 = 0,25 minutos. |
| ATDEMO-3 / OPDEMO-29 | Escalamiento | Sin invocación de Rovo, acuse ni registro del KPI. |

El promedio preliminar de OPDEMO-27 y OPDEMO-28 es (7,3 + 0,25) / 2 = 3,775 minutos. No constituye una medición representativa de producción. Se excluyen las solicitudes escaladas, las notas internas, los comentarios del cliente, los acuses y los tiempos de pruebas simuladas. Los tiempos de ejecución de auditoría no sustituyen la diferencia entre creación y respuesta pública funcional.

En las pruebas integradas los tickets nuevos mostraron el indicador inicial No. La configuración del campo debe conservar ese valor inicial para las solicitudes elegibles; las reglas de registro no inicializan por sí mismas los campos vacíos. No se acredita aquí una validación exhaustiva de concurrencia, seguridad ni calidad documental.
