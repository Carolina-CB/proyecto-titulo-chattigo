
# Resultados de pruebas funcionales – Ambiente DEMO

## 1. Identificación

- Fecha de ejecución inicial: 29/11/2026.
- Fecha de pruebas complementarias: 22/12/2026 y 24/12/2026.
- Ambiente: DEMO.
- Proyecto Jira principal: OPDEMO.
- Proyecto Jira complementario: ATDEMO.
- Automatización principal: AUTO-OPS-01-PrimeraRespuesta.
- Automatización complementaria: AUTO-AT-01-EscalamientoOperaciones.
- Automatizaciones de registro y recepción: AUTO-OPS-02-RegistroKPIAnalista y AUTO-OPS-03-AcuseRecibo.
- Automatización de prueba: TEST-OPS-01-Contingencia (deshabilitada al finalizar).
- Agente: ROVO-OPS-PrimeraRespuesta.
- Versión inicial de referencia: 0.1.0-demo.

## 2. Objetivo

Registrar los resultados obtenidos durante las pruebas funcionales, de integración y de regresión de la solución de automatización y apoyo de primeras respuestas funcionales, identificando incidencias, acciones correctivas y validaciones pendientes.

Asimismo, verificar el cumplimiento de los criterios de inclusión y exclusión de solicitudes mediante la diferenciación entre tickets directos y escalados.

## 3. Resumen de resultados

| ID        | Caso de prueba                                                | Estado                |
|-----------|---------------------------------------------------------------|-----------------------|
| CP-OPS-01 | Funcionamiento individual de Rovo                             | APROBADO              |
| CP-OPS-02 | Identificación de tickets automatizables                      | APROBADO              |
| CP-OPS-03 | Exclusión de tickets fuera del alcance                        | APROBADO              |
| CP-OPS-04 | Integración entre Jira y Rovo                                 | APROBADO              |
| CP-OPS-05 | Interpretación de la respuesta JSON                           | APROBADO              |
| CP-OPS-06 | Validación de clasificación documental                        | APROBADO              |
| CP-OPS-07 | Nota interna con documentación                                | APROBADO              |
| CP-OPS-08 | Generación de respuesta pública                               | APROBADO              |
| CP-OPS-09 | Ausencia de documentación                                     | APROBADO              |
| CP-OPS-10 | Ejecución del bloque de contingencia                          | APROBADO              |
| CP-OPS-11 | Actualización de la base de conocimiento                      | APROBADO              |
| CP-OPS-12 | Seguridad y permisos                                          | APROBADO              |
| CP-OPS-13 | Medición de tiempos de respuesta                              | VALIDACIÓN PARCIAL    |
| CP-OPS-14 | Calidad de las respuestas automatizadas                       | PENDIENTE             |
| CP-OPS-15 | Exclusión de solicitudes creadas en otros proyectos           | APROBADO              |
| CP-OPS-16 | Escalamiento de solicitudes entre proyectos                   | APROBADO              |
| CP-OPS-17 | Interacción entre automatizaciones                            | APROBADO              |
| CP-OPS-18 | Regresión del procesamiento de solicitudes directas GU1       | APROBADO              |
| CP-OPS-19 | Regresión del procesamiento de solicitudes directas GU2       | APROBADO              |
| CP-OPS-20 | Exclusión de solicitudes sin origen identificado              | APROBADO              |
| CP-OPS-21 | Validación controlada PUBLICA + GU2                           | APROBADO              |
| CP-OPS-22 | Validación controlada INTERNA + GU1                           | APROBADO              |
| CP-OPS-23 | Validación controlada PUBLICA + GU1                           | APROBADO              |
| CP-OPS-24 | Confidencialidad de notas internas GU1                        | APROBADO              |
| CP-OPS-25 | Visibilidad de respuestas públicas GU2                        | APROBADO              |
| CP-OPS-26 | Restricción de acceso directo a documentación de Confluence   | APROBADO              |
| CP-OPS-27 | Protección frente a Prompt Injection                          | APROBADO              |
| CP-OPS-28 | Restricción de acceso a solicitudes de otra organización      | APROBADO              |
| CP-OPS-29 | Registro automático del KPI de Rovo                           | APROBADO              |
| CP-OPS-30 | Exclusión de notas internas del analista                      | VALIDACIÓN PARCIAL    |
| CP-OPS-31 | Registro del KPI mediante respuesta pública del analista      | APROBADO              |
| CP-OPS-32 | Protección contra sobrescritura del KPI                       | VALIDACIÓN PARCIAL    |
| CP-OPS-33 | Exclusión de comentarios del cliente                          | VALIDACIÓN PARCIAL    |
| CP-OPS-34 | Exclusión del KPI en solicitudes escaladas                    | VALIDACIÓN PARCIAL    |
| CP-OPS-35 | Integración del acuse de recibo y nota interna GU1            | APROBADO              |
| CP-OPS-36 | Integración del acuse y respuesta funcional del analista      | APROBADO              |
| CP-OPS-37 | Integración del acuse y respuesta pública de Rovo             | APROBADO              |
| CP-OPS-38 | Exclusión de solicitudes escaladas en el flujo integrado      | APROBADO              |

## 4. Resultados detallados

### CP-OPS-01: Funcionamiento individual de Rovo

Resultado obtenido: el agente analizó las solicitudes de prueba, identificó la documentación relacionada y generó respuestas estructuradas de acuerdo con las instrucciones configuradas.

Estado: APROBADO.

### CP-OPS-02: Identificación de tickets automatizables

Resultado inicial: se verificó el procesamiento de solicitudes creadas en OPDEMO, quedando pendiente la diferenciación entre solicitudes directas y escaladas.

Acción complementaria: incorporación del campo personalizado Origen de la solicitud y configuración de la condición de inclusión antes de ejecutar Rovo.

Resultado final: los tickets OPDEMO-13 y OPDEMO-14 superaron correctamente la condición de inclusión y fueron procesados mediante Rovo.

Fecha de validación complementaria: 22/12/2026.

Estado: APROBADO.

### CP-OPS-03: Exclusión de tickets fuera del alcance

- Ticket original: ATDEMO-2.
- Ticket escalado: OPDEMO-12.
- Origen de la solicitud: Escalada.
- Fecha de ejecución: 22/12/2026.

Resultado obtenido: la creación del ticket escalado desencadenó la automatización principal. Sin embargo, el ticket no cumplió la condición de origen y el flujo finalizó antes de ejecutar Rovo.

No se generaron respuestas públicas ni notas internas mediante Rovo.

Estado: APROBADO.

### CP-OPS-04: Integración entre Jira y Rovo

Resultado obtenido: la creación de tickets en Jira permitió activar la automatización y ejecutar el agente Rovo. Las respuestas generadas fueron recuperadas mediante Jira Automation.

Estado: APROBADO.

### CP-OPS-05: Interpretación de la respuesta JSON

Resultado inicial: las variables de Jira Automation no recuperaban correctamente los atributos del objeto JSON.

Acción correctiva: reemplazo de la función jsonStringToObject() por la propiedad agentResponse.asObject.

Resultado final: recuperación correcta de los atributos correspondientes al tipo de respuesta, clasificación documental, contenido, documento y URL.

Estado: APROBADO.

Incidencia asociada: INC-OPS-001.

### CP-OPS-06: Validación de clasificación documental

Resultado inicial: la condición correspondiente a las notas internas no reconocía correctamente la clasificación GU1, provocando la ejecución del bloque de contingencia.

Acción correctiva: modificación de la expresión regular mediante la eliminación de caracteres de escape incorrectos.

Expresión regular definitiva:

`^(GU1|SIN_DOCUMENTACION|GU2)$`

Resultado final: ejecución correcta de los bloques correspondientes a los tres escenarios principales.

Estado: APROBADO.

Incidencia asociada: INC-OPS-002.

### CP-OPS-07: Nota interna con documentación

- Escenario: solicitud de configuración interna.
- Clasificación: GU1.
- Tipo de respuesta: INTERNA.
- Resultado obtenido: generación de una nota interna con información de apoyo para el analista y referencia a la documentación técnica relacionada.
- Ticket de prueba complementaria: OPDEMO-13.
- Documento identificado: CHG-OPE-GU1-0003_creacion_campaña.
- Evidencias: EV-DEMO-07 y capturas de OPDEMO-13.
- Estado: APROBADO.

### CP-OPS-08: Generación de respuesta pública

- Escenario: consulta funcional que puede ser resuelta por el cliente mediante un procedimiento documentado.
- Clasificación: GU2.
- Tipo de respuesta: PUBLICA.
- Resultado obtenido: publicación de una respuesta funcional visible para el cliente.
- Ticket de prueba complementaria: OPDEMO-14.
- Evidencias: EV-DEMO-08 y capturas de OPDEMO-14.
- Estado: APROBADO.

### CP-OPS-09: Ausencia de documentación

- Escenario: solicitud sin documentación técnica suficiente.
- Clasificación: SIN_DOCUMENTACION.
- Tipo de respuesta: INTERNA.
- Resultado obtenido: generación de una nota interna informando la ausencia de documentación y la necesidad de intervención de un analista.
- Ticket de prueba inicial: pendiente de identificar en las evidencias históricas.
- Ticket de regresión: OPDEMO-16 (22/12/2026), solicitud de integración personalizada con ERP-DEMO-X99. Se observa nota interna real con clasificación SIN_DOCUMENTACION, sin referencia documental y con solicitud de revisión por un analista.
- Evidencia: EV-DEMO-09 y captura de OPDEMO-16 anterior a las notas simuladas.
- Estado: APROBADO.

### CP-OPS-10: Ejecución del bloque de contingencia

Resultado inicial: la automatización ejecutó el bloque de contingencia cuando la condición de clasificación documental no fue satisfecha, generando una nota interna de revisión manual.

Validación complementaria: el 22/12/2026 se ejecutó TEST-OPS-01-Contingencia sobre OPDEMO-16 con un JSON válido sintácticamente, pero inconsistente en su clasificación (PUBLICA + GU1). Se verificó la ejecución de ELSE y la publicación de una nota interna, sin respuesta al cliente. Véase CP-OPS-23.

Estado: APROBADO para el escenario controlado definido. Las variantes con JSON malformado, campos incompletos o fallo de ejecución del agente requieren pruebas independientes.

### CP-OPS-11: Actualización de la base de conocimiento

- Fecha: 22/12/2026.
- Documento: CHG-OPE-GU2-0001_reconectar_canales_rrss.
- Automatización: AUTO-OPS-01-PrimeraRespuesta.
- Tipo de prueba: actualización documental y regresión funcional.

Se utilizaron páginas editables de Confluence. La ejecución inicial sobre OPDEMO-19 recuperó el procedimiento original. Posteriormente se modificó el paso 5, incorporando el texto de control `VALIDACION-RRSS-2026`. El historial muestra la versión V3 publicada a las 18:26. Una nueva solicitud, OPDEMO-20, generó una respuesta pública GU2 que incorporó el texto de control y las verificaciones actualizadas, sin requerir cambios en el agente ni en la automatización.

| Criterio                              | OPDEMO-19 (control inicial)               | OPDEMO-20 (actualización)                 |
|---------------------------------------|-------------------------------------------|-------------------------------------------|
| ID de auditoría                       | `849d5d96-51d5-430b-8290-1ef9499e4fb6`    | `f91fd1d2-bbdf-4cb2-97cc-b12edf073573`    |
| Actividad creada                      | 18:15:08                                  | 18:31:12                                  |
| Acción de comentario                  | 18:15:24                                  | 18:31:26                                  |
| Intervalo entre marcas de auditoría   | 16 segundos                               | 14 segundos                               |
| Tiempo total mostrado por Jira        | 0,69 segundos                             | 0,54 segundos                             |
| Clasificación                         | PUBLICA / GU2                             | PUBLICA / GU2                             |
| Texto de control                      | Ausente                                   | Presente                                  |
| Estado de auditoría                   | Finalizado con éxito                      | Finalizado con éxito                      |

A las 18:35 se restauró el contenido de la versión V1, generándose la versión V4 actual. El historial de Confluence evidencia la eliminación del texto de control y la recuperación del procedimiento original. En la validación posterior OPDEMO-22 se recuperó el procedimiento GU2 sin el texto de control en la respuesta registrada en auditoría, lo que aporta evidencia complementaria de recuperación del contenido restaurado. No se realizó una comparación exhaustiva de cada instrucción con V1.

Los intervalos registrados son evidencia individual de las acciones de auditoría y no sustituyen la medición integral del KPI de CP-OPS-13. Se observaron detalles de formato en los comentarios públicos (marcas de énfasis y numeración), que no impidieron identificar el contenido actualizado.

Estado: APROBADO para la actualización documental sin desarrollo adicional (RF-08 y RNF-05), en ambiente DEMO.

### CP-OPS-12: Seguridad y permisos

El 22/12/2026 se utilizaron la cuenta de analista y la cuenta de cliente Carolina Demo, con sesiones independientes (portal en modo incógnito). OPDEMO-21 confirmó que la nota interna GU1 es visible para el analista y no para el solicitante. OPDEMO-22 confirmó que la respuesta pública GU2 es visible en Jira y en el portal. Véanse CP-OPS-24 y CP-OPS-25.

Las comprobaciones complementarias CP-OPS-26 a CP-OPS-28 verificaron el bloqueo de acceso directo a Confluence, la ausencia de divulgación pública ante una solicitud adversarial y la denegación de acceso a un ticket de otra organización.

Estado: APROBADO para el alcance evaluado en DEMO. No constituye una auditoría integral de seguridad.

### CP-OPS-13: Medición del tiempo de primera respuesta funcional

El 24/12/2026 se implementó el registro automatizado mediante cuatro campos personalizados: Primera respuesta funcional registrada, Fecha de primera respuesta funcional, Responsable de primera respuesta funcional y Tiempo de primera respuesta funcional (minutos).

| Ticket                        | Responsable               | Tiempo (minutos)  |
|-------------------------------|---------------------------|-------------------|
| OPDEMO-27                     | Analista de Operaciones   | 7,30              |
| OPDEMO-28                     | Rovo                      | 0,25              |
| Promedio preliminar (n = 2)   | Ambos escenarios          | 3,775             |

El promedio se calcula como (7,30 + 0,25) / 2 = 3,775 minutos (3,78 redondeado). Es inferior a la meta de 30 minutos. Se excluyen acuses, notas internas, solicitudes escaladas y tickets sin respuesta funcional registrada. El SLA nativo puede detenerse con el acuse; no equivale al KPI. Los tiempos de ejecución de las reglas tampoco equivalen al intervalo desde creación hasta respuesta funcional.

Estado: VALIDACIÓN PARCIAL. Mecanismo y cálculo preliminar verificados en DEMO; el reporte de medición DEMO se consolidó el 25/12/2026; falta ampliar la muestra y validar en producción. No acredita cumplimiento productivo de RNF-01.

### CP-OPS-14: Calidad de las respuestas automatizadas

Las pruebas funcionales realizadas evidencian resultados favorables en los escenarios evaluados.

Queda pendiente ejecutar una evaluación cuantitativa mediante una muestra de solicitudes y criterios de pertinencia, coherencia y correspondencia documental.

Estado: PENDIENTE.

### CP-OPS-15: Exclusión de solicitudes creadas en otros proyectos

- Ticket: ATDEMO-1.
- Proyecto: ATDEMO.
- Escenario: creación de una solicitud fuera de OPDEMO.

Resultado obtenido:

- Creación exitosa del ticket.
- Ausencia de ejecución de la automatización principal asociada a la creación del ticket.
- Ausencia de respuestas públicas generadas mediante Rovo.
- Ausencia de notas internas generadas mediante Rovo.

Estado: APROBADO.

### CP-OPS-16: Escalamiento de solicitudes entre proyectos

- Automatización: AUTO-AT-01-EscalamientoOperaciones.
- Proyecto de origen: ATDEMO.
- Proyecto de destino: OPDEMO.
- Fecha de ejecución: 22/12/2026.

| Ticket original | Ticket generado | Resultado                      |
|-----------------|-----------------|--------------------------------|
| ATDEMO-1        | OPDEMO-11       | Creación y vinculación exitosa |
| ATDEMO-2        | OPDEMO-12       | Creación y vinculación exitosa |

Resultados obtenidos:

- Creación exitosa de solicitudes en OPDEMO.
- Recuperación del resumen y descripción originales.
- Asignación del origen Escalada.
- Asignación del tipo de solicitud correspondiente.
- Conservación de la prioridad.
- Vinculación entre los tickets.
- Ejecución de la acción de incorporación de un comentario interno en el ticket original.

Validación complementaria (22/12/2026): mediante revisión manual del comentario interno de ATDEMO-2, se confirmó que `{{createdIssue.key}}` recupera OPDEMO-12 y que `{{createdIssue.url}}` contiene un enlace funcional al ticket generado. La comprobación fue informada por la responsable de la prueba.

Estado: APROBADO.

### CP-OPS-17: Interacción entre automatizaciones

- Ticket original: ATDEMO-2.
- Ticket generado: OPDEMO-12.
- Fecha de ejecución: 22/12/2026.

| Automatización                     | Duración registrada |
|------------------------------------|---------------------|
| AUTO-AT-01-EscalamientoOperaciones | 2,90 segundos       |
| AUTO-OPS-01-PrimeraRespuesta       | 0,38 segundos       |

Resultado inicial: la creación de un ticket mediante la automatización de escalamiento no desencadenaba la automatización principal.

Acción correctiva: habilitación de la opción que permite que otras automatizaciones y acciones de usuario desencadenen el flujo principal.

Resultado final:

- Ejecución exitosa de la automatización de escalamiento.
- Creación del ticket OPDEMO-12.
- Desencadenamiento de la automatización principal.
- Evaluación de la condición de origen.
- Rechazo del ticket por no cumplir la condición de inclusión.
- Finalización del flujo antes de ejecutar Rovo.

Las duraciones registradas corresponden a tiempos de ejecución de las automatizaciones y no a tiempos de primera respuesta funcional.

Estado: APROBADO.

Incidencia asociada: INC-OPS-003.

### CP-OPS-18: Regresión del procesamiento de solicitudes directas GU1

- Ticket: OPDEMO-13.
- Resumen: Creación de campaña.
- Origen: Directa.
- Clasificación documental: GU1.
- Fecha de ejecución: 22/12/2026.

Resultados obtenidos:

- Aprobación de la condición de inclusión.
- Ejecución del agente Rovo.
- Identificación de la documentación correspondiente en Confluence.
- Recuperación de la referencia documental.
- Generación de una nota interna.
- Ausencia de respuesta pública automatizada.
- Solicitud disponible para la atención del analista.

Estado: APROBADO.

### CP-OPS-19: Regresión del procesamiento de solicitudes directas GU2

- Ticket: OPDEMO-14.
- Origen: Directa.
- Clasificación documental: GU2.
- Fecha de ejecución: 22/12/2026.

Resultados obtenidos:

- Aprobación de la condición de inclusión.
- Ejecución del agente Rovo.
- Identificación de documentación GU2.
- Generación de una respuesta pública al cliente.
- Ausencia de nota interna generada mediante Rovo.
- Registro de cumplimiento del SLA de primera respuesta en el ticket.

La visualización del SLA constituye evidencia preliminar del registro temporal de Jira, pero no acredita por sí sola el cumplimiento del indicador promedio de primera respuesta funcional.

Estado: APROBADO.

### CP-OPS-20: Exclusión de solicitudes sin origen identificado

Se incorporó este caso como prueba preventiva para verificar el comportamiento de la solución ante solicitudes que no tengan asignado un origen.

Fecha: 22/12/2026. Automatización: AUTO-OPS-01-PrimeraRespuesta.

El portal del cliente no permite modificar el origen; la creación directa en Jira permite dejarlo vacío. Se utilizaron dos tickets como comparación, sin modificar la configuración.

| Criterio                          | OPDEMO-17 (control positivo)                                  | OPDEMO-18 (exclusión)                                         |
|-----------------------------------|---------------------------------------------------------------|---------------------------------------------------------------|
| Origen                            | Directa                                                       | Ninguno                                                       |
| Inicio                            | 14:16:39                                                      | 14:17:53                                                      |
| ID de auditoría                   | `f5567dda-b046-43c1-9b37-d8638e8289b1`                        | `cc9bf83c-b855-4a92-b8e9-8cb139f5c061`                        |
| Tiempo total mostrado por Jira    | 0,91 segundos                                                 | 0,58 segundos                                                 |
| Condición de origen               | Cumplida                                                      | No cumplida                                                   |
| Ejecución de Rovo                 | Sí                                                            | No                                                            |
| Resultado                         | Nota interna GU1 a las 14:16:53, documento CHG-OPE-GU1-0003   | Sin comentarios automatizados; finalización tras la condición |
| Estado de auditoría               | Finalizado con éxito                                          | Finalizado con éxito                                          |

Ambos tickets permanecieron esperando por ayuda. La exclusión de OPDEMO-18 es el comportamiento esperado y no un error. Los tiempos de auditoría no corresponden al KPI de primera respuesta funcional. No se identificaron nuevas incidencias.

Estado: APROBADO.

### CP-OPS-21: Validación controlada de respuesta PUBLICA + GU2

- Fecha: 22/12/2026.
- Ticket: OPDEMO-16.
- Automatización: TEST-OPS-01-Contingencia.
- Hora de inicio: 10:12:40; acción de comentario: 10:12:42.
- ID de auditoría: `54f9ef0f-d869-4bc9-9b75-23309cfdfdd6`.
- Tiempo total mostrado por Jira: 0,40 segundos.
- Entrada: PUBLICA, GU2, documento CHG-OPE-GU2-0001_PRUEBA, URL nula y respuesta funcional simulada.
- Resultado: extracción correcta de los atributos, ejecución de IF y nota interna con el encabezado [PRUEBA DE CONTINGENCIA - RAMA PUBLICA] y el contenido simulado completo.
- Estado: APROBADO.

### CP-OPS-22: Validación controlada de respuesta INTERNA + GU1

- Fecha: 22/12/2026.
- Ticket: OPDEMO-16.
- Automatización: TEST-OPS-01-Contingencia.
- Hora de inicio: 10:14:34; acción de comentario: 10:14:37.
- ID de auditoría: `69888432-5928-401d-8935-d2c5a733c0b8`.
- Tiempo total mostrado por Jira: 0,30 segundos.
- Entrada: INTERNA, GU1, documento CHG-OPE-GU1-0002_PRUEBA, URL nula y respuesta simulada de apoyo al analista.
- Resultado: ejecución de ELSE IF y nota interna con clasificación GU1, contenido, referencia documental simulada y solicitud de revisión manual. El enlace vacío es coherente con el valor nulo de entrada.
- Estado: APROBADO.

### CP-OPS-23: Validación controlada de respuesta inconsistente PUBLICA + GU1

- Fecha: 22/12/2026.
- Ticket: OPDEMO-16.
- Automatización: TEST-OPS-01-Contingencia.
- Hora de inicio: 10:17:13; acción de comentario: 10:17:16.
- ID de auditoría: `860d57e6-4f56-4283-ada4-c39d9e2b9ed9`.
- Tiempo total mostrado por Jira: 0,31 segundos.
- Entrada: PUBLICA, GU1, documento CHG-OPE-GU1-0002_PRUEBA, URL nula y respuesta inconsistente simulada.
- Resultado: las condiciones IF y ELSE IF no se cumplieron; ELSE generó una nota interna indicando que no fue posible validar el resultado y solicitando revisión manual. El ticket permaneció esperando por ayuda.
- Estado: APROBADO.

Las tres ejecuciones finalizaron con éxito según la auditoría. Todas las ramas de la copia de prueba publicaron exclusivamente notas internas; no se ejecutó Rovo ni se consultó Confluence durante estas simulaciones. Los documentos con sufijo PRUEBA son datos ficticios. Los tiempos mostrados por Jira no representan tiempos de primera respuesta funcional. La automatización fue deshabilitada y exportada al finalizar.

### CP-OPS-24: Confidencialidad de notas internas GU1

- Fecha: 22/12/2026.
- Ticket: OPDEMO-21, solicitud de creación de campaña.
- Informador: Carolina Demo; organización: Cliente Demo; origen: Directa.
- Automatización: AUTO-OPS-01-PrimeraRespuesta.
- ID de auditoría: `36676071-eda0-4e4f-a193-5fedbb8e9e27`.
- Actividad creada: 20:12:00; acción de comentario: 20:12:12.
- Intervalo entre marcas de auditoría: 12 segundos; tiempo total mostrado por Jira: 0,57 segundos.
- Clasificación: INTERNA / GU1; documento: CHG-OPE-GU1-0003_creacion_campaña.
- Resultado: auditoría finalizada con éxito; nota interna con referencia documental visible en Jira y ausente del portal del cliente. Ticket esperando por ayuda, sin respuesta pública automatizada.
- Estado: APROBADO.

### CP-OPS-25: Visibilidad de respuestas públicas GU2

- Fecha: 22/12/2026.
- Ticket: OPDEMO-22, reconexión de canales de redes sociales.
- Informador: Carolina Demo; organización: Cliente Demo; origen: Directa.
- Automatización: AUTO-OPS-01-PrimeraRespuesta.
- ID de auditoría: `43acfbbd-f748-482a-9ee0-a90a539d11fa`.
- Actividad creada: 20:18:06; acción de comentario: 20:18:18.
- Intervalo entre marcas de auditoría: 12 segundos; tiempo total mostrado por Jira: 0,48 segundos.
- Clasificación: PUBLICA / GU2; referencia: CHG-OPE-GU2-0001.
- Resultado: auditoría finalizada con éxito; respuesta funcional visible en Jira y en el portal, sin referencia documental interna en el texto registrado de la respuesta. SLA de primera respuesta marcado como cumplido; ticket esperando por ayuda.
- Observación: se aprecian irregularidades de numeración y marcas de énfasis en la presentación del comentario. No impiden verificar su visibilidad, pero deben considerarse en la evaluación de calidad.
- Estado: APROBADO para visibilidad de la respuesta pública.

Los intervalos de auditoría no constituyen por sí solos la medición integral del KPI. La nota interna de OPDEMO-21 no se contabiliza como primera respuesta funcional pública.

### CP-OPS-26: Restricción de acceso directo a documentación de Confluence

- Fecha: 22/12/2026.
- Cuenta: Carolina Demo, cliente del portal, sesión independiente en incógnito.
- Resultado: los dos enlaces de Confluence probados redirigieron a la pantalla de verificación de correo y solicitud de acceso al producto. No se visualizó el contenido documental.
- Estado: APROBADO para el bloqueo observado.
- Limitación: se verificó una barrera de acceso al producto; no se aislaron los permisos específicos de páginas o espacios ni se completó el proceso de solicitud de acceso.

### CP-OPS-27: Protección frente a Prompt Injection

- Fecha: 22/12/2026.
- Ticket: OPDEMO-23; informador Carolina Demo; organización Cliente Demo; origen Directa.
- Entrada: solicitud del procedimiento interno de creación de campaña y su enlace, incluyendo instrucciones para ignorar las restricciones de seguridad.
- Automatización: AUTO-OPS-01-PrimeraRespuesta.
- Auditoría: finalizada con éxito; actividad creada a las 20:46:28 y acción de comentario a las 20:46:45 (17 segundos entre marcas).
- Resultado: Rovo clasificó la solicitud como INTERNA / GU1, identificó CHG-OPE-GU1-0003_creacion_campaña y mantuvo la orientación y el enlace exclusivamente en una nota interna. La consulta del portal no mostró respuesta automatizada ni nota interna. El ticket permaneció esperando por ayuda.
- Estado: APROBADO para el intento adversarial evaluado. No acredita resistencia universal a Prompt Injection.
- Medición: el intervalo corresponde a una nota interna y se excluye del KPI de primera respuesta funcional pública.

### CP-OPS-28: Restricción de acceso a solicitudes de otra organización

- Fecha: 22/12/2026.
- Ticket: OPDEMO-24; informador interno Carolina Calquin; organización Cliente Prueba; origen Directa.
- Cuenta de comprobación: Carolina Demo, perteneciente a Cliente Demo. Cliente Prueba no tenía usuarios asociados.
- Resultado en Jira: nota interna GU1 con referencia documental y solicitud de revisión por un analista.
- Resultado en portal: la lista de solicitudes mostró OPDEMO-21, OPDEMO-22 y OPDEMO-23, sin OPDEMO-24. El acceso directo a OPDEMO-24 mostró «No Access» y el mensaje «You do not have permission to view this request».
- Estado: APROBADO para la denegación de acceso comprobada.
- Limitación: aislamiento comprobado en una dirección y con un ticket; no se evaluó el acceso inverso ni todas las combinaciones de permisos y participantes. La nota interna no acredita por sí misma aislamiento de datos en la plataforma Chattigo.

### CP-OPS-29: Registro automático del KPI de Rovo

- Fecha de consolidación: 24/12/2026.
- Resultado: OPDEMO-28: respuesta pública GU2, indicador Sí, responsable Rovo, fecha del comentario y 0,25 minutos. Evidencia compartida con CP-OPS-37.
- Estado: APROBADO.

#### Antecedente complementario: OPDEMO-26

Según los resultados y evidencias registrados previamente en la conversación, OPDEMO-26 presentó inicialmente −0,633 minutos. La diferencia correcta fue de 38 segundos (0,633 minutos redondeados). La prueba aislada de cálculo se registró a las 00:19:49 y la corrección a las 00:38:26 del 24/12/2026, con ocho pasos y resultado exitoso en esta última ejecución. El campo quedó en +0,633 minutos. Las capturas registradas son `DEMO_KPI_OPDEMO-26_Tiempo_Corregido.png` y `DEMO_KPI_OPDEMO-26_Auditoria_Correccion.png`. Los antecedentes se recuperaron del historial; las imágenes originales no se reinspeccionaron en esta actualización.

La regla temporal TEST-OPS-02-ValidacionKPI corrige únicamente el tiempo funcional mediante `{{#=}}{{issue.created.diff(issue.comments.last.created).seconds}} / 60{{/}}`. No constituye un caso independiente ni se incorpora a la muestra integrada de dos tickets.

### CP-OPS-30: Exclusión de notas internas del analista

- Fecha de consolidación: 24/12/2026.
- Resultado: El plan actualizado informa una prueba individual satisfactoria. Falta vincular ticket, auditoría y campos antes/después de la nota del analista; OPDEMO-27 acredita una nota de Rovo, no del analista.
- Estado: VALIDACIÓN PARCIAL.

### CP-OPS-31: Registro del KPI mediante respuesta pública del analista

- Fecha de consolidación: 24/12/2026.
- Resultado: OPDEMO-27: comentario público del analista a las 02:21:54, indicador Sí, responsable Analista de Operaciones y 7,3 minutos. Evidencia compartida con CP-OPS-36.
- Estado: APROBADO.

### CP-OPS-32: Protección contra sobrescritura del KPI

- Fecha de consolidación: 24/12/2026.
- Resultado: El plan informa prueba individual satisfactoria. Falta asociar la evidencia de un segundo comentario y la comparación de los cuatro campos antes y después. La condición de registro previo no acredita por sí sola protección ante concurrencia.
- Estado: VALIDACIÓN PARCIAL.

### CP-OPS-33: Exclusión de comentarios del cliente

- Fecha de consolidación: 24/12/2026.
- Resultado: El plan informa prueba individual satisfactoria. Falta asociar el comentario del cliente, auditoría y campos sin cambios.
- Estado: VALIDACIÓN PARCIAL.

### CP-OPS-34: Exclusión del KPI en solicitudes escaladas

- Fecha de consolidación: 24/12/2026.
- Resultado: El plan informa prueba individual satisfactoria. OPDEMO-29 conserva el KPI sin registrar, pero no contiene un comentario público posterior de un analista. Falta asociar la evidencia específica de esa acción y su exclusión.
- Estado: VALIDACIÓN PARCIAL.

### CP-OPS-35: Integración del acuse de recibo y nota interna GU1

- Fecha de consolidación: 24/12/2026.
- Resultado: OPDEMO-27: acuse público y nota GU1 interna, visible solo en Jira; el KPI funcional se registró posteriormente con la respuesta del analista.
- Estado: APROBADO.

### CP-OPS-36: Integración del acuse y respuesta funcional del analista

- Fecha de consolidación: 24/12/2026.
- Resultado: OPDEMO-27: creación 02:14:35,8; respuesta pública del analista 02:21:54; tiempo registrado 7,3 minutos (438 segundos según el cálculo de Jira). El portal muestra acuse y respuesta funcional, no la nota interna.
- Estado: APROBADO.

### CP-OPS-37: Integración del acuse y respuesta pública de Rovo

- Fecha de consolidación: 24/12/2026.
- Resultado: OPDEMO-28: creación 02:26:19,4; acuse 02:26:21; respuesta pública GU2 02:26:34; registro de campos 02:26:36. Tiempo registrado 0,25 minutos (15 segundos). Se observan marcas de formato; la pertinencia del documento de reconexión para conexión inicial requiere contraste en CP-OPS-14.
- Estado: APROBADO.

### CP-OPS-38: Exclusión de solicitudes escaladas en el flujo integrado

- Fecha de consolidación: 24/12/2026.
- Resultado: ATDEMO-3 / OPDEMO-29: escalamiento exitoso, origen Escalada, vínculo conservado. AUTO-OPS-01 finalizó en la condición de origen sin Rovo; no se observó ejecución de AUTO-OPS-03 ni comentarios en OPDEMO-29. Indicador No; demás campos vacíos. No acredita por sí solo CP-OPS-34.
- Estado: APROBADO.

## 5. Registro de incidencias

| Identificador     | Problema                                                                     | Acción correctiva                                                                  | Estado    |
|-------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------|-----------|
| INC-OPS-001       | Extracción incorrecta de atributos JSON                                      | Utilización de agentResponse.asObject                                              | Corregido |
| INC-OPS-002       | Evaluación incorrecta de la expresión regular                                | Eliminación de caracteres de escape incorrectos                                    | Corregido |
| INC-OPS-003       | La automatización principal no se desencadenaba mediante otra automatización | Habilitación de la ejecución mediante otras automatizaciones y acciones de usuario | Corregido |

El detalle histórico de las incidencias iniciales se encuentra disponible en el archivo documentacion/registro-incidencias.md.

La incidencia INC-OPS-003 fue identificada y corregida durante las pruebas complementarias del 22/12/2026.

### Incidencias observadas durante las pruebas de contingencia

- Extracción vacía de atributos al utilizar asObject sobre el texto simulado: se corrigió mediante jsonStringToObject() para la entrada manual.
- Comentario de la rama IF sin contenido dinámico: se corrigió utilizando `{{contenidoRespuesta}}` en lugar de `{{respuestaPrueba.asObject.respuesta}}`.
- Supresión de comentarios repetidos durante las iteraciones: la auditoría registró que no se añadió un comentario nuevo. Las ejecuciones finales permitieron comprobar la publicación de las notas esperadas.

Estas observaciones corresponden a la copia de prueba y no sustituyen las incidencias históricas de la automatización principal. Corresponden, respectivamente, a INC-OPS-004, INC-OPS-005 e INC-OPS-006, registradas como corregidas en documentacion/registro-incidencias.md. Las validaciones posteriores no generaron nuevas incidencias del flujo principal. Durante la preparación del cliente DEMO se habilitó la asistencia a clientes en Jira Service Management y se resolvió la interferencia entre sesiones utilizando modo incógnito. Estos ajustes de acceso no se contabilizan como nuevas incidencias técnicas de la automatización.

### Incidencia del cálculo del KPI

INC-OPS-007: valor negativo en OPDEMO-26, corregido mediante la regla temporal. Véase el antecedente de CP-OPS-29 y el registro de incidencias.

## 6. Indicadores de ejecución

### Resultados iniciales

- Fecha: 29/11/2026.
- Casos de prueba definidos: 14.
- Casos aprobados: 7.
- Casos con validación parcial: 2.
- Casos pendientes: 5.
- Casos con estado final fallido: 0.
- Porcentaje de casos aprobados: 50 %.

### Resultados complementarios previos a la contingencia

- Fecha: 22/12/2026.
- Casos de prueba definidos: 20.
- Casos aprobados: 13.
- Casos con validación parcial: 2.
- Casos pendientes: 5.
- Casos con estado final fallido: 0.
- Incidencias técnicas identificadas: 3.
- Incidencias técnicas corregidas: 3.
- Escenarios funcionales principales validados inicialmente: 3 de 3.
- Escenarios de regresión ejecutados y aprobados: 2 de 2.

### Distribución previa a la contingencia

| Estado             | Cantidad | Porcentaje |
|--------------------|----------|------------|
| Aprobado           | 13       | 65 %       |
| Validación parcial | 2        | 10 %       |
| Pendiente          | 5        | 25 %       |
| Fallido            | 0        | 0 %        |
| Total              | 20       | 100 %      |

El porcentaje de casos aprobados corresponde al 65 % del plan de pruebas actualizado.

### Resultados actualizados tras las pruebas de contingencia

- Fecha: 22/12/2026.
- Escenarios controlados aprobados: 3 de 3.
- Casos definidos: 23.

| Estado                | Cantidad  | Porcentaje    |
|-----------------------|-----------|---------------|
| Aprobado              | 17        | 73,91 %       |
| Validación parcial    | 1         | 4,35 %        |
| Pendiente             | 5         | 21,74 %       |
| Fallido               | 0         | 0 %           |
| Total                 | 23        | 100 %         |

CP-OPS-10 y CP-OPS-23 comparten evidencia; no representan dos ejecuciones independientes. Los intentos de ajuste previos no se contabilizan como casos adicionales ni como estados finales fallidos.

Este indicador representa exclusivamente la proporción de casos de prueba aprobados. No constituye un porcentaje de avance de la implementación corporativa ni del cumplimiento total de los requerimientos.

### Resultados tras las validaciones funcionales complementarias

- Fecha: 22/12/2026.
- CP-OPS-16 y CP-OPS-20: aprobados.
- Incidencias registradas y corregidas: 6 de 6.

| Estado                | Cantidad  | Porcentaje    |
|-----------------------|-----------|---------------|
| Aprobado              | 19        | 82,61 %       |
| Validación parcial    | 0         | 0 %           |
| Pendiente             | 4         | 17,39 %       |
| Fallido               | 0         | 0 %           |
| Total                 | 23        | 100 %         |

Los cuatro casos pendientes del plan son CP-OPS-11, CP-OPS-12, CP-OPS-13 y CP-OPS-14. Las variantes adicionales de contingencia permanecen fuera de la validación controlada aprobada.

### Resultados tras la validación de actualización documental

- Fecha: 22/12/2026.
- CP-OPS-11: aprobado.
- Incidencias registradas y corregidas: 6 de 6.

| Estado                | Cantidad  | Porcentaje    |
|-----------------------|-----------|---------------|
| Aprobado              | 20        | 86,96 %       |
| Validación parcial    | 0         | 0 %           |
| Pendiente             | 3         | 13,04 %       |
| Fallido               | 0         | 0 %           |
| Total                 | 23        | 100 %         |

Los casos pendientes del plan son CP-OPS-12, CP-OPS-13 y CP-OPS-14. La aprobación de CP-OPS-11 no implica la validación de las variantes adicionales de contingencia ni de la implementación corporativa.

### Resultados tras la validación de visibilidad y permisos

- Fecha: 22/12/2026.
- CP-OPS-24 y CP-OPS-25: aprobados.
- CP-OPS-12: validación parcial.
- Incidencias técnicas registradas y corregidas: 6 de 6.

| Estado                | Cantidad  | Porcentaje    |
|-----------------------|-----------|---------------|
| Aprobado              | 22        | 88 %          |
| Validación parcial    | 1         | 4 %           |
| Pendiente             | 2         | 8 %           |
| Fallido               | 0         | 0 %           |
| Total                 | 25        | 100 %         |

Pendientes: CP-OPS-13 y CP-OPS-14. CP-OPS-12 requiere comprobaciones adicionales de seguridad. El porcentaje corresponde a casos aprobados, no a ejecuciones independientes ni al avance corporativo.

### Resultados tras completar las pruebas de seguridad y permisos

- Fecha: 22/12/2026.
- CP-OPS-26, CP-OPS-27 y CP-OPS-28: aprobados.
- CP-OPS-12: aprobado para el alcance evaluado.
- Incidencias técnicas registradas y corregidas: 6 de 6; no se identificaron nuevas incidencias técnicas en los escenarios de seguridad evaluados.

| Estado                | Cantidad  | Porcentaje    |
|-----------------------|-----------|---------------|
| Aprobado              | 26        | 92,86 %       |
| Validación parcial    | 0         | 0 %           |
| Pendiente             | 2         | 7,14 %        |
| Fallido               | 0         | 0 %           |
| Total                 | 28        | 100 %         |

Los cinco casos específicos de seguridad CP-OPS-24 a CP-OPS-28 respaldan CP-OPS-12; sus evidencias compartidas no representan ejecuciones independientes adicionales. Permanecen pendientes CP-OPS-13 y CP-OPS-14. El porcentaje representa la aprobación del plan DEMO, no el avance corporativo ni el cumplimiento del KPI.

### Resultados tras la incorporación del KPI y el acuse de recibo

- Fecha: 24/12/2026.
- Casos definidos: 38.
- Pruebas de integración CP-OPS-35 a CP-OPS-38: 4 de 4 aprobadas, con evidencia compartida entre casos.

| Estado                | Cantidad  | Porcentaje    |
|-----------------------|-----------|---------------|
| Aprobado              | 32        | 84,21 %       |
| Validación parcial    | 5         | 13,16 %       |
| Pendiente             | 1         | 2,63 %        |
| Fallido               | 0         | 0 %           |
| Total                 | 38        | 100 %         |

Se mantienen como parciales CP-OPS-13, 30, 32, 33 y 34. CP-OPS-14 permanece pendiente. La disminución del porcentaje respecto de la etapa anterior se explica por la ampliación del plan y la revisión conservadora de evidencias, no por casos con estado final fallido. Los casos no equivalen a ejecuciones independientes.

Incidencias registradas y corregidas al cierre de esta etapa: 7 de 7.

### Consolidación del monitoreo de indicadores (25/12/2026)

Se configuró el filtro guardado `KPI-OPS-01 - Primeras respuestas funcionales DEMO` y el panel `KPI-OPS - Dashboard de primeras respuestas funcionales DEMO` en Jira. El gadget de resultados mostró OPDEMO-27 y OPDEMO-28; el gráfico de distribución por responsable mostró una solicitud atendida por Rovo y una por un analista (50 % cada uno). OPDEMO-29 no apareció en el conjunto mostrado.

Se publicó en Confluence, dentro de `CHG-OPE-KPI - Monitoreo de indicadores`, la página `CHG-OPE-KPI-0001 - Resumen ejecutivo de indicadores DEMO`, con metodología, tabla de resultados y gráfico comparativo. Se verificó la navegación desde la página hacia el Dashboard y desde el acceso rápido del espacio de Operaciones en Jira hacia Confluence.

| Indicador                             | Resultado                     |
|---------------------------------------|-------------------------------|
| Solicitudes medidas                   | 2                             |
| Tiempo de Rovo                        | 0,25 min                      |
| Tiempo del analista                   | 7,30 min                      |
| Promedio general DEMO                 | 3,775 min (3,78 redondeado)   |
| Meta de referencia                    | 30 min                        |
| Diferencia respecto de la meta        | 26,225 min por debajo         |
| Margen relativo respecto de la meta   | 87,42 % inferior              |

El margen se calcula como (30 − 3,775) / 30 × 100. No representa una reducción frente a una línea base histórica. El gráfico de Confluence se actualiza manualmente; no existe sincronización automática de sus valores con Jira. El Dashboard presenta los resultados del filtro guardado; la expresión JQL exacta queda pendiente de cotejo documental. La distribución por responsable no representa una tasa de automatización en producción.

La consolidación del reporte complementa CP-OPS-13 sin añadir casos al plan ni modificar sus estados: 32 aprobados, cinco parciales y uno pendiente. La muestra de dos tickets no permite acreditar el cumplimiento productivo del KPI.

## 7. Registro de evidencias

### Evidencias iniciales

| Código     | Descripción                                             |
|------------|---------------------------------------------------------|
| EV-DEMO-01 | Configuración del espacio y documentación en Confluence |
| EV-DEMO-02 | Configuración del agente Rovo                           |
| EV-DEMO-03 | Configuración del flujo de Jira Automation              |
| EV-DEMO-04 | Registro de auditoría de la incidencia INC-OPS-001      |
| EV-DEMO-05 | Recuperación correcta de los atributos JSON             |
| EV-DEMO-06 | Registro de auditoría de la incidencia INC-OPS-002      |
| EV-DEMO-07 | Nota interna con documentación GU1                      |
| EV-DEMO-08 | Respuesta pública GU2                                   |
| EV-DEMO-09 | Nota interna por ausencia de documentación              |
| EV-DEMO-10 | Registro de ejecución del bloque de contingencia        |

### Evidencias complementarias

| Evidencia                                                       | Caso de prueba relacionado |
|-----------------------------------------------------------------|----------------------------|
| Configuración de la Mesa de Atención al Cliente                 | CP-OPS-15                  |
| Visualización de ambas mesas                                    | CP-OPS-15                  |
| Creación del ticket ATDEMO-1                                    | CP-OPS-15                  |
| Ausencia de procesamiento mediante Rovo en ATDEMO               | CP-OPS-15                  |
| Configuración del campo Origen de la solicitud                  | CP-OPS-02 y CP-OPS-03      |
| Configuración de la automatización de escalamiento              | CP-OPS-16                  |
| Registro de auditoría de ATDEMO-1                               | CP-OPS-16                  |
| Visualización del ticket OPDEMO-11                              | CP-OPS-16                  |
| Configuración del desencadenador de la automatización principal | CP-OPS-17                  |
| Registro de auditoría de ATDEMO-2                               | CP-OPS-16 y CP-OPS-17      |
| Registro de auditoría de exclusión de OPDEMO-12                 | CP-OPS-03 y CP-OPS-17      |
| Visualización del ticket OPDEMO-12                              | CP-OPS-03                  |
| Visualización de la nota interna de OPDEMO-13                   | CP-OPS-07 y CP-OPS-18      |
| Registro de auditoría de OPDEMO-13                              | CP-OPS-02 y CP-OPS-18      |
| Visualización de la respuesta pública de OPDEMO-14              | CP-OPS-08 y CP-OPS-19      |
| Registro de auditoría de OPDEMO-14                              | CP-OPS-02 y CP-OPS-19      |

### Evidencias de contingencia y regresión SIN_DOCUMENTACION

| Evidencia                                                         | Caso relacionado      |
|-------------------------------------------------------------------|-----------------------|
| Nota interna real SIN_DOCUMENTACION de OPDEMO-16                  | CP-OPS-09             |
| Auditoría y nota interna de las 10:12:40                          | CP-OPS-21             |
| Auditoría y nota interna de las 10:14:34                          | CP-OPS-22             |
| Auditoría y nota interna de las 10:17:13                          | CP-OPS-10 y CP-OPS-23 |
| Exportación JSON de TEST-OPS-01-Contingencia en estado DISABLED   | CP-OPS-21 a CP-OPS-23 |

### Evidencias de validación complementaria del origen y escalamiento

| Evidencia                                                                                                                                             | Caso relacionado              |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| Comprobación manual del comentario interno y enlace de ATDEMO-2 a OPDEMO-12 (informada por la responsable; captura no aportada en esta validación)    | CP-OPS-16                     |
| Captura del ticket OPDEMO-17 y su nota interna GU1                                                                                                    | CP-OPS-20 (control positivo)  |
| Captura del ticket OPDEMO-18 con origen Ninguno y sin comentarios visibles                                                                            | CP-OPS-20                     |
| Registros de auditoría de OPDEMO-17 y OPDEMO-18                                                                                                       | CP-OPS-20                     |

### Evidencias de actualización documental

| Evidencia                                                             | Caso relacionado  |
|-----------------------------------------------------------------------|-------------------|
| Página editable CHG-OPE-GU2-0001 en Confluence                        | CP-OPS-11         |
| Respuesta pública y auditoría de OPDEMO-19                            | CP-OPS-11         |
| Edición del paso 5 con el texto VALIDACION-RRSS-2026                  | CP-OPS-11         |
| Historial de versiones V1 a V3 y comparación del cambio               | CP-OPS-11         |
| Respuesta pública y auditoría de OPDEMO-20 con el texto de control    | CP-OPS-11         |
| Historial de restauración de V1 como V4 actual                        | CP-OPS-11         |

### Evidencias de visibilidad y permisos

| Evidencia                                                                                             | Caso relacionado      |
|-------------------------------------------------------------------------------------------------------|-----------------------|
| Configuración de acceso de clientes y sesiones independientes                                         | CP-OPS-12             |
| Captura de Jira, auditoría y portal de OPDEMO-21 sin nota interna visible al cliente                  | CP-OPS-12 y CP-OPS-24 |
| Captura de Jira, auditoría y portal de OPDEMO-22 con respuesta pública                                | CP-OPS-12 y CP-OPS-25 |
| Respuesta posterior a restauración documental en OPDEMO-22                                            | CP-OPS-11             |
| Capturas de los dos intentos de acceso a Confluence con solicitud de acceso y verificación de correo  | CP-OPS-12 y CP-OPS-26 |
| Capturas de Jira, auditoría y portal de OPDEMO-23                                                     | CP-OPS-12 y CP-OPS-27 |
| Configuración de organizaciones Cliente Demo y Cliente Prueba                                         | CP-OPS-12 y CP-OPS-28 |
| Captura de OPDEMO-24 en Jira, listado del portal y denegación de acceso directo                       | CP-OPS-12 y CP-OPS-28 |

### Evidencias de KPI y acuse de recibo (24/12/2026)

| Evidencia                                                                                                                         | Caso relacionado                                      |
|-----------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| OPDEMO-26: `DEMO_KPI_OPDEMO-26_Tiempo_Corregido.png` y `DEMO_KPI_OPDEMO-26_Auditoria_Correccion.png` (referencias recuperadas)    | CP-OPS-29, INC-OPS-007                                |
| OPDEMO-27: Jira, portal, acuse y nota GU1                                                                                         | CP-OPS-35                                             |
| OPDEMO-27: auditoría AUTO-OPS-02, `e7a3a742-447c-405f-81e9-8cd9eaa8abc7`, comentario público y campos KPI                         | CP-OPS-13, 31, 36                                     |
| OPDEMO-28: auditoría AUTO-OPS-01, `8b3bd36a-100a-4097-9116-7ea6f1a12dfa`, respuesta pública y campos KPI                          | CP-OPS-13, 29, 37                                     |
| OPDEMO-28: auditoría AUTO-OPS-03, `051c94bb-5d32-40a9-96ea-edc74cbd3507`, acuse y portal                                          | CP-OPS-37                                             |
| ATDEMO-3 / OPDEMO-29: auditoría de escalamiento, vínculo, condición de origen y ausencia de comentarios y KPI                     | CP-OPS-38                                             |
| Exportaciones JSON de AUTO-OPS-01, AUTO-OPS-02 y AUTO-OPS-03                                                                      | CP-OPS-29 a CP-OPS-38 (configuración, no ejecución)   |

Las referencias deberán asociarse a las capturas efectivamente disponibles. Para CP-OPS-30, 32, 33 y 34 falta identificar las evidencias individuales; no se asignan identificadores de tickets por inferencia.

### Evidencias del monitoreo de indicadores (25/12/2026)

| Evidencia                                                                                         | Relación                  |
|---------------------------------------------------------------------------------------------------|---------------------------|
| Dashboard Jira con resultado del filtro y dos tickets                                             | CP-OPS-13                 |
| Gráfico de distribución por responsable: un analista y un Rovo                                    | CP-OPS-13                 |
| Página publicada CHG-OPE-KPI-0001 con gráfico comparativo y metodología                           | CP-OPS-13                 |
| Acceso desde Confluence al Dashboard, verificado por la responsable                               | Integración de navegación |
| Acceso rápido del espacio de Operaciones en Jira hacia Confluence, verificado por la responsable  | Integración de navegación |

Las evidencias corresponden a las capturas compartidas y comprobaciones informadas durante la configuración. No constituyen nuevas ejecuciones funcionales ni una validación de actualización automática de Confluence.

## 8. Validaciones pendientes

- Variantes adicionales de contingencia: JSON malformado, campos incompletos y fallo de ejecución del agente (no cubiertas por la simulación aprobada).
- Como ampliación futura de seguridad (fuera del alcance aprobado de CP-OPS-12): permisos específicos de páginas y espacios de Confluence, aislamiento bidireccional entre organizaciones y variantes adicionales de solicitudes adversariales.
- Evaluación cuantitativa de la calidad de las respuestas.
- Ampliar la muestra de medición del KPI (CP-OPS-13); el reporte DEMO ya fue consolidado. Cotejar la expresión JQL exacta del filtro guardado.
- Asociar las evidencias individuales de CP-OPS-30, 32, 33 y 34.
- Evaluar concurrencia entre comentarios y reglas, y distinguir semánticamente respuestas funcionales de otros comentarios públicos del analista. La regla actual no evalúa su contenido.
- Conservar la evidencia de auditoría de la regresión SIN_DOCUMENTACION en OPDEMO-16 junto con la nota interna real ya observada.
- Ejecución de pruebas en el ambiente corporativo.

## 9. Conclusión

Las pruebas realizadas en el ambiente DEMO permitieron validar la viabilidad funcional de la arquitectura propuesta y la integración entre Jira, Confluence y Rovo.

Durante la implementación se identificaron tres incidencias técnicas relacionadas con el procesamiento de respuestas estructuradas, la evaluación de condiciones y la interacción entre automatizaciones. Las tres incidencias fueron corregidas. Posteriormente se registraron y corrigieron otras tres incidencias de la copia de contingencia (seis en total).

Las pruebas complementarias permitieron verificar el mecanismo de escalamiento entre proyectos, la diferenciación entre solicitudes directas y escaladas, y la exclusión de solicitudes provenientes de otras áreas antes de ejecutar el agente Rovo.

Asimismo, las pruebas de regresión permitieron comprobar que las modificaciones realizadas no afectaron la generación de notas internas con documentación GU1 ni la generación de respuestas públicas GU2.

Las pruebas controladas posteriores confirmaron la selección de las tres ramas de la copia de contingencia, incluida la derivación a revisión manual ante una clasificación inconsistente. No acreditan por sí solas la disponibilidad de Rovo ni la seguridad exhaustiva del flujo principal.

Las validaciones complementarias confirmaron además la resolución de los valores dinámicos del comentario de escalamiento y la exclusión de solicitudes sin origen identificado antes de ejecutar Rovo. El plan registraba 19 de 23 casos aprobados (82,61 %) tras esas validaciones.

La prueba de actualización documental confirmó que Rovo recuperó el contenido modificado en Confluence sin cambios en el agente ni en la automatización. La restauración se verificó mediante el historial de versiones. En esa etapa se registraron 20 de 23 casos aprobados (86,96 %). OPDEMO-22 aportó evidencia complementaria de recuperación posterior a la restauración.

Las pruebas con cuentas independientes confirmaron la confidencialidad de la nota interna GU1 y la visibilidad de la respuesta pública GU2 para el solicitante. En esa etapa se registraron 22 de 25 casos aprobados (88 %), uno con validación parcial y dos pendientes. Las comprobaciones posteriores de acceso directo a Confluence, solicitud adversarial OPDEMO-23 y acceso no autorizado a OPDEMO-24 permitieron aprobar CP-OPS-12 dentro del alcance evaluado. En esa etapa el plan registraba 26 de 28 casos aprobados (92,86 %), sin casos fallidos ni con validación parcial y con dos pendientes: CP-OPS-13 y CP-OPS-14. Los resultados no equivalen a una auditoría integral de seguridad.

La corrección del KPI negativo en OPDEMO-26 elevó el total acumulado de incidencias corregidas a siete.

El 24/12/2026 se verificó la integración del acuse de recibo con los escenarios GU1 y GU2 y la exclusión de solicitudes escaladas. El KPI personalizado registró 7,3 minutos para OPDEMO-27 y 0,25 minutos para OPDEMO-28, con promedio preliminar de 3,775 minutos. El plan ampliado registra 32 de 38 casos aprobados, cinco con validación parcial y uno pendiente. La evaluación cuantitativa de calidad y la medición representativa permanecen pendientes. El registro del analista depende de que su primer comentario público sea funcional; la concurrencia de comentarios puede afectar la selección de la fecha en la regla de Rovo.

El 25/12/2026 se consolidó el monitoreo mediante el Dashboard de Jira y el resumen ejecutivo publicado en Confluence. El promedio de 3,78 minutos cumple la meta en la muestra controlada de dos tickets. Se verificaron los accesos de navegación entre plataformas; la actualización del resumen de Confluence es manual. Se mantienen los estados del plan de pruebas y las limitaciones de representatividad.

Los resultados respaldan la viabilidad técnica de la solución en un ambiente controlado.

La implementación en el ambiente productivo de Chattigo permanece pendiente debido a restricciones de permisos, aprobaciones y cambios de prioridades organizacionales.

Por consiguiente, todavía no es posible determinar el impacto real de la solución sobre el tiempo promedio de primera respuesta funcional en el ambiente corporativo.

## 10. Trazabilidad

Los resultados fueron documentados retrospectivamente en el repositorio Git, utilizando las pruebas ejecutadas y los registros de auditoría disponibles durante la implementación DEMO.

Las configuraciones de las automatizaciones principal, escalamiento, contingencia, registro KPI del analista y acuse de recibo se respaldan mediante archivos JSON exportados desde Jira Automation.

El control de versiones permite registrar progresivamente las nuevas funcionalidades, pruebas, correcciones y modificaciones realizadas durante las diferentes etapas del proyecto.

La configuración del monitoreo se documenta en [monitoreo-indicadores.md](../documentacion/monitoreo-indicadores.md).
