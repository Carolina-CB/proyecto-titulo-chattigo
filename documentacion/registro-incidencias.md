
# Registro de incidencias técnicas

Ambiente: DEMO.
Fecha de identificación inicial: 29/11/2026.
Fecha de última actualización: 24/12/2026.

## INC-OPS-001 – Interpretación de la respuesta JSON

**Componente:** Jira Automation – Rovo.

**Fecha de identificación y corrección:** 29/11/2026.

**Problema detectado:** las variables creadas en Jira Automation no recuperaban los atributos del JSON generado por Rovo, a pesar de que la ejecución del agente finalizaba exitosamente.

**Configuración inicial:** utilización de la función jsonStringToObject().

**Acción correctiva:** reemplazo de la función por la propiedad agentResponse.asObject para acceder a los atributos de la respuesta estructurada.

**Resultado:** recuperación correcta de los valores correspondientes al tipo de respuesta, clasificación documental, documento, URL y contenido de la respuesta.

**Casos de prueba asociados:** CP-OPS-05.

**Estado:** corregido y validado en ambiente DEMO.

## INC-OPS-002 – Validación de clasificación documental

**Componente:** Jira Automation.

**Fecha de identificación y corrección:** 29/11/2026.

**Problema detectado:** las solicitudes clasificadas como GU1 ejecutaban el bloque de contingencia en lugar del bloque correspondiente a la generación de notas internas.

**Causa raíz:** utilización incorrecta de caracteres de escape en la expresión regular de clasificación documental.

**Acción correctiva:** eliminación de las barras invertidas incorporadas antes de los operadores de alternancia.

**Expresión regular definitiva:**

`^(GU1|SIN_DOCUMENTACION|GU2)$`

**Resultado:** ejecución correcta de los escenarios de respuesta pública, nota interna con documentación y nota interna sin documentación.

**Casos de prueba asociados:** CP-OPS-06.

**Estado:** corregido y validado en ambiente DEMO.

## INC-OPS-003 – Desencadenamiento entre automatizaciones

**Componente:** Jira Automation.

**Fecha de identificación y corrección:** 22/12/2026.

**Automatizaciones involucradas:**

- AUTO-AT-01-EscalamientoOperaciones.
- AUTO-OPS-01-PrimeraRespuesta.

**Problema detectado:** durante la primera prueba de escalamiento desde la Mesa de Atención al Cliente, la automatización AUTO-AT-01-EscalamientoOperaciones creó correctamente una solicitud en OPDEMO. Sin embargo, la creación del ticket no desencadenó la automatización principal.

**Tickets asociados a la detección:**

- Ticket original: ATDEMO-1.
- Ticket generado: OPDEMO-11.

**Causa raíz:** la configuración de la automatización principal permitía su ejecución mediante acciones de usuario, pero no mediante eventos generados por otras automatizaciones.

**Impacto:** imposibilidad de verificar la evaluación del criterio de exclusión de solicitudes escaladas mediante el registro de auditoría de la automatización principal.

Aunque el ticket escalado no fue procesado por Rovo, no era posible acreditar que su exclusión se produjera como resultado de la condición de origen implementada.

**Acción correctiva:** modificación de la configuración de AUTO-OPS-01-PrimeraRespuesta, habilitando la opción Permitir que otras automatizaciones y acciones de usuario desencadenen este flujo.

Adicionalmente, se estableció una condición de inclusión previa a la ejecución del agente Rovo:

- Campo: Origen de la solicitud.
- Operador: Es igual a.
- Valor: Directa.

**Validación de la corrección:**

Se ejecutó una segunda prueba de escalamiento utilizando los siguientes tickets:

- Ticket original: ATDEMO-2.
- Ticket generado: OPDEMO-12.
- Origen de la solicitud: Escalada.

**Resultado obtenido:**

- Creación exitosa del ticket escalado.
- Desencadenamiento de la automatización principal.
- Evaluación de la condición de inclusión.
- Exclusión del ticket por presentar el origen Escalada.
- Finalización del flujo antes de ejecutar el agente Rovo.
- Ausencia de respuestas públicas y notas internas generadas por Rovo.

**Pruebas de regresión:**

Posteriormente, se ejecutaron pruebas adicionales para verificar que la corrección no afectara el procesamiento de solicitudes directas.

| Ticket    | Origen  | Escenario             | Resultado |
|-----------|---------|-----------------------|-----------|
| OPDEMO-13 | Directa | Nota interna GU1      | Exitoso   |
| OPDEMO-14 | Directa | Respuesta pública GU2 | Exitoso   |

**Casos de prueba asociados:**

- CP-OPS-02: Identificación de tickets automatizables.
- CP-OPS-03: Exclusión de tickets fuera del alcance.
- CP-OPS-17: Interacción entre automatizaciones.
- CP-OPS-18: Regresión del procesamiento de solicitudes directas GU1.
- CP-OPS-19: Regresión del procesamiento de solicitudes directas GU2.

**Estado:** corregido y validado en ambiente DEMO para los escenarios evaluados.

## INC-OPS-004 – Interpretación del JSON simulado

**Componente:** Jira Automation – TEST-OPS-01-Contingencia.

**Fecha de identificación y corrección:** 22/12/2026.

**Ticket:** OPDEMO-16.

**Problema detectado:** el registro de auditoría mostraba el JSON completo recibido, pero los cinco atributos extraídos aparecían vacíos. La prueba positiva ejecutaba la rama ELSE en lugar de IF.

**Causa identificada:** la propiedad `asObject` utilizada sobre la variable de texto `respuestaPrueba` no recuperaba los atributos en este contexto. La entrada manual es distinta de la respuesta nativa del agente Rovo.

**Acción correctiva:** utilizar `jsonStringToObject()` sobre la entrada manual y almacenar los atributos en variables independientes:

| Variable | Smart Value |
|---|---|
| tipoRespuesta | `{{jsonStringToObject(userInputs.respuestaSimulada).tipo_respuesta}}` |
| clasificacionDocumental | `{{jsonStringToObject(userInputs.respuestaSimulada).clasificacion_documental}}` |
| contenidoRespuesta | `{{jsonStringToObject(userInputs.respuestaSimulada).respuesta}}` |
| documentoReferencia | `{{jsonStringToObject(userInputs.respuestaSimulada).documento}}` |
| urlDocumento | `{{jsonStringToObject(userInputs.respuestaSimulada).url_documento}}` |

Las condiciones IF y ELSE IF se adaptaron para utilizar las variables extraídas. La automatización principal conserva `agentResponse.asObject`.

**Resultado:** extracción correcta de los atributos, incluyendo el valor vacío esperado para una URL nula, y selección correcta de las tres ramas en los escenarios evaluados.

**Casos de prueba asociados:** CP-OPS-10, CP-OPS-21, CP-OPS-22 y CP-OPS-23.

**Estado:** corregido y validado en ambiente DEMO.

## INC-OPS-005 – Contenido vacío en comentarios simulados

**Componente:** Jira Automation – TEST-OPS-01-Contingencia.

**Fecha de identificación y corrección:** 22/12/2026.

**Ticket:** OPDEMO-16.

**Problema detectado:** la rama IF se ejecutaba correctamente y generaba una nota interna, pero el contenido de la respuesta no aparecía en el comentario.

**Causa identificada:** las acciones de comentario conservaban referencias a `respuestaPrueba.asObject`, aunque las variables ya se habían corregido.

**Acción correctiva:** sustituir las referencias anteriores por `{{contenidoRespuesta}}` en la rama IF y por `{{clasificacionDocumental}}`, `{{contenidoRespuesta}}`, `{{documentoReferencia}}` y `{{urlDocumento}}` en ELSE IF.

**Resultado:** las notas internas de ambas ramas mostraron el contenido simulado esperado. La URL vacía fue coherente con el valor nulo de entrada.

**Casos de prueba asociados:** CP-OPS-21 y CP-OPS-22.

**Estado:** corregido y validado en ambiente DEMO.

## INC-OPS-006 – Supresión de comentarios en ejecuciones repetidas

**Componente:** Jira Automation – TEST-OPS-01-Contingencia.

**Fecha de identificación y corrección:** 22/12/2026.

**Ticket:** OPDEMO-16.

**Problema detectado:** durante la repetición de la prueba positiva, la auditoría registraba la ejecución de la rama IF, pero no se incorporaba una nueva nota interna.

**Causa identificada:** comportamiento asociado a la opción de prevención de comentarios duplicados en la acción de comentario de prueba.

**Acción correctiva:** desactivar dicha opción en la acción de prueba correspondiente y repetir la ejecución con el mismo JSON. Se conservó la visibilidad interna de los comentarios y la restricción al ticket OPDEMO-16.

**Resultado:** se generó una nueva nota interna con el contenido completo y se aprobó la prueba positiva. Posteriormente se validaron las ramas ELSE IF y ELSE.

**Casos de prueba asociados:** CP-OPS-21; antecedente de las validaciones CP-OPS-22 y CP-OPS-23.

**Estado:** corregido y validado en ambiente DEMO.

La prevención de duplicados es una medida de configuración, no una falla intrínseca de Jira. El ajuste se realizó exclusivamente para facilitar la repetición de pruebas controladas.

## INC-OPS-007 – Valor negativo del KPI funcional

**Fecha:** 24/12/2026.

**Componente:** Jira Automation – TEST-OPS-02-ValidacionKPI.

**Problema:** valor negativo en OPDEMO-26.

**Acción correctiva:** ajustar el cálculo temporal a `{{#=}}{{issue.created.diff(issue.comments.last.created).seconds}} / 60{{/}}` y corregir exclusivamente el campo numérico mediante la regla temporal. Condiciones acumulativas: KPI registrado = Sí; origen Directa; responsable Rovo; tiempo registrado inferior a cero; exactamente un comentario; diferencia calculada superior a cero.

**Resultado:** Según los resultados y evidencias registrados previamente en la conversación, OPDEMO-26 presentó inicialmente −0,633 minutos. La diferencia correcta fue de 38 segundos (0,633 minutos redondeados). La prueba aislada de cálculo se registró a las 00:19:49 y la corrección a las 00:38:26 del 24/12/2026, con ocho pasos y resultado exitoso en esta última ejecución. El campo quedó en +0,633 minutos. Las capturas registradas son `DEMO_KPI_OPDEMO-26_Tiempo_Corregido.png` y `DEMO_KPI_OPDEMO-26_Auditoria_Correccion.png`. Los antecedentes se recuperaron del historial; las imágenes originales no se reinspeccionaron en esta actualización.

**Estado:** corregido en DEMO según evidencia previamente registrada. Regla deshabilitada. Antecedente complementario de CP-OPS-29.

## Resumen de incidencias

| Identificador | Componente             | Fecha      | Estado    |
|---------------|------------------------|------------|-----------|
| INC-OPS-001   | Jira Automation – Rovo | 29/11/2026 | Corregido |
| INC-OPS-002   | Jira Automation        | 29/11/2026 | Corregido |
| INC-OPS-003   | Jira Automation        | 22/12/2026 | Corregido |
| INC-OPS-004   | Jira Automation – Pruebas | 22/12/2026 | Corregido |
| INC-OPS-005   | Jira Automation – Pruebas | 22/12/2026 | Corregido |
| INC-OPS-006   | Jira Automation – Pruebas | 22/12/2026 | Corregido |

| INC-OPS-007 | Jira Automation – KPI | 24/12/2026 | Corregido |

### Indicadores

- Total de incidencias identificadas: 7.
- Incidencias corregidas: 7.
- Incidencias abiertas registradas: 0.
- Porcentaje de corrección de incidencias registradas: 100 %.

Estos indicadores corresponden exclusivamente a las incidencias técnicas registradas y no representan el cumplimiento total del plan de pruebas.

## Consideraciones técnicas del KPI y acuse de recibo (24/12/2026)

Estas observaciones no constituyen nuevas incidencias técnicas corregidas.

### CT-OPS-01 – Diferencia entre SLA nativo y KPI funcional

**Comportamiento observado:** el acuse público puede detener el SLA nativo de Jira sin constituir una respuesta funcional.

**Tratamiento:** AUTO-OPS-03-AcuseRecibo no modifica el KPI. AUTO-OPS-01-PrimeraRespuesta y AUTO-OPS-02-RegistroKPIAnalista registran la primera respuesta funcional pública, excluyendo acuses y notas internas.

**Evidencia:** OPDEMO-27 (analista, 7,3 minutos) y OPDEMO-28 (Rovo, 0,25 minutos). Promedio preliminar: 3,775 minutos sobre dos solicitudes directas. CP-OPS-35 a CP-OPS-37 aprobados para los escenarios observados. CP-OPS-13 mantiene validación parcial hasta consolidar el reporte y ampliar la muestra.

### CT-OPS-02 – Concurrencia de comentarios

**Riesgo potencial:** la regla de Rovo utiliza `{{issue.comments.last.created}}` después de recuperar los datos del ticket. Un comentario concurrente podría alterar la fecha utilizada. La condición de registro previo tampoco garantiza atomicidad entre reglas concurrentes.

**Medida existente:** recuperación de datos y comprobación previa del indicador de registro.

**Recomendación:** evaluar una referencia inequívoca al comentario funcional y ejecutar pruebas de concurrencia antes del despliegue productivo.

**Estado:** riesgo potencial, sin fallo acreditado en las pruebas observadas.

### CT-OPS-03 – Identificación de respuesta funcional del analista

**Limitación:** la regla identifica comentarios públicos de usuarios autorizados, excluye Automation for Jira y comprueba el origen y el registro previo, pero no evalúa semánticamente el contenido.

**Tratamiento:** establecer un procedimiento operativo para que el primer comentario público del analista sea funcional o evaluar un mecanismo explícito de identificación.

**Evidencia:** OPDEMO-27 registró la respuesta pública del analista mediante `{{comment.created}}`. La limitación semántica permanece vigente.

### CT-OPS-04 – Integridad del KPI y exclusiones

**Controles:** origen Directa, indicador de registro previo, visibilidad pública y validación del autor en la regla del analista. El acuse no modifica los campos del KPI.

**Evidencia:** OPDEMO-29, escalado desde ATDEMO-3, no recibió acuse ni procesamiento de Rovo y mantuvo el KPI sin registrar. CP-OPS-38 aprobado para el escenario observado.

**Validaciones por consolidar:** CP-OPS-30 (nota interna del analista), CP-OPS-32 (sobrescritura), CP-OPS-33 (comentario del cliente) y CP-OPS-34 (comentario público del analista en una solicitud escalada). La ausencia de comentarios en OPDEMO-29 no acredita por sí sola esta última condición.

### CT-OPS-05 – Presentación de respuestas públicas

**Observación:** irregularidades de numeración y marcas de énfasis documentadas en pruebas anteriores y observadas nuevamente en OPDEMO-28.

**Tratamiento recomendado:** evaluar claridad, formato, pertinencia, coherencia y correspondencia documental mediante CP-OPS-14.

**Estado:** observación de calidad pendiente de evaluación cuantitativa; no se declara corregida.

### Balance de la etapa

Se registran siete incidencias corregidas, incluidas las seis históricas y la corrección del KPI. Las consideraciones CT-OPS-01 a CT-OPS-05 no modifican el indicador de corrección (7 de 7). Los resultados corresponden exclusivamente al ambiente DEMO y no acreditan la implementación productiva.

## Consideración de trazabilidad

Las incidencias INC-OPS-001 e INC-OPS-002 fueron identificadas y corregidas antes de iniciar el versionamiento mediante Git. Su registro se realiza retrospectivamente, utilizando las evidencias de auditoría obtenidas durante la implementación.

La incidencia INC-OPS-003 fue identificada y corregida durante las pruebas complementarias del 22/12/2026, después de iniciar el control de versiones del proyecto.

Las incidencias INC-OPS-004 a INC-OPS-006 corresponden a la automatización temporal de contingencia, deshabilitada después de las pruebas. No acreditan una caída real del servicio Rovo ni modifican el KPI de primera respuesta funcional.

La configuración corregida se encuentra respaldada mediante los archivos JSON exportados desde Jira Automation:

- automatizaciones/automatizaciones_AUTO-OP-01-PrimeraRespuesta.json
- automatizaciones/automatizaciones_AUTO-AT-01-EscalamientoOperaciones.json
- automatizaciones/automatizaciones_TEST-OPS-01-Contingencia.json
- automatizaciones/automatizaciones_TEST-OPS-02-ValidacionKPI.json
- automatizaciones/automatizaciones_AUTO-OPS-02-RegistroKPIAnalista.json
- automatizaciones/automatizaciones_AUTO-OPS-03-AcuseRecibo.json

Los resultados de las pruebas asociadas se encuentran documentados en:

- pruebas/casos-prueba.md
- pruebas/resultados-demo.md

El registro de incidencias permite mantener la trazabilidad de los problemas identificados, las acciones correctivas implementadas y las validaciones realizadas durante el desarrollo de la solución.
