# Plan de pruebas funcionales

## 1. Identificación

- Proyecto: Implementación de una Solución Inteligente para la Automatización y Apoyo de Primeras Respuestas Funcionales en la Mesa de Operaciones de Jira en Chattigo.
- Ambiente: DEMO.
- Proyecto Jira: OPDEMO.
- Automatización: AUTO-OPS-01-PrimeraRespuesta.
- Agente: ROVO-OPS-PrimeraRespuesta.
- Tipo de pruebas: funcionales y de integración.

## 2. Objetivo

Validar el correcto funcionamiento de la solución mediante pruebas funcionales que permitan verificar la integración entre Jira, Rovo y Confluence, el procesamiento de solicitudes, la clasificación documental y la publicación de comentarios según el escenario identificado.

## 3. Precondiciones

- Espacio de Operaciones configurado en Jira.
- Base de conocimiento disponible en Confluence.
- Documentación clasificada mediante códigos GU1 y GU2.
- Agente Rovo configurado y habilitado.
- Flujo de automatización activo.
- Permisos necesarios para consultar documentación y publicar comentarios.

## 4. Casos de prueba

### CP-OPS-01: Funcionamiento individual del agente Rovo

- Requerimientos asociados: RF-02 y RF-03.
- Objetivo: verificar que el agente analiza solicitudes y consulta la documentación disponible.
- Entrada: solicitud relacionada con un procedimiento documentado en Confluence.
- Procedimiento: ejecutar una consulta directamente desde el agente Rovo.
- Resultado esperado: identificación de la categoría, clasificación documental y generación de un objeto JSON válido.

### CP-OPS-02: Identificación de tickets automatizables

- Requerimiento asociado: RF-01.
- Objetivo: verificar que únicamente se procesan tickets incluidos en el alcance del proyecto.
- Entrada: ticket creado directamente en la Mesa de Operaciones.
- Procedimiento: crear una solicitud y revisar la ejecución de la automatización.
- Resultado esperado: procesamiento del ticket cuando cumple los criterios de inclusión.

### CP-OPS-03: Exclusión de tickets fuera del alcance

- Requerimiento asociado: RF-01.
- Objetivo: verificar que los tickets escalados desde otras áreas no sean procesados por la automatización.
- Entrada: ticket escalado desde otra área.
- Procedimiento: simular el ingreso de una solicitud escalada y revisar la auditoría.
- Resultado esperado: la automatización no genera una primera respuesta para el ticket excluido.

### CP-OPS-04: Integración entre Jira y Rovo

- Requerimiento asociado: RNF-06.
- Objetivo: verificar la ejecución del agente mediante Jira Automation.
- Entrada: creación de un ticket en el proyecto OPDEMO.
- Procedimiento: crear el ticket y consultar el registro de auditoría.
- Resultado esperado: ejecución del agente y recuperación de una respuesta estructurada.

### CP-OPS-05: Interpretación de la respuesta JSON

- Requerimientos asociados: RF-02 y RNF-06.
- Objetivo: verificar la extracción de los atributos generados por Rovo.
- Procedimiento: ejecutar la automatización y revisar los valores registrados en la auditoría.
- Resultado esperado: recuperación correcta de los atributos tipo_respuesta, clasificacion_documental, respuesta, documento y url_documento, considerando valores nulos cuando corresponda.

### CP-OPS-06: Validación de clasificación documental

- Requerimientos asociados: RF-02 y RNF-02.
- Objetivo: verificar que las condiciones de Jira Automation interpreten correctamente la clasificación documental.
- Entrada: respuestas clasificadas como GU1, GU2 y SIN_DOCUMENTACION.
- Procedimiento: ejecutar solicitudes representativas de cada clasificación y revisar los bloques de condiciones.
- Resultado esperado: ejecución del bloque correspondiente según el tipo de respuesta y la clasificación documental.

### CP-OPS-07: Generación de nota interna con documentación

- Requerimientos asociados: RF-03, RF-05, RF-07 y RF-09.
- Objetivo: verificar el procesamiento de solicitudes que requieren intervención de un analista.
- Entrada: solicitud de creación de un usuario con perfil supervisor.
- Clasificación esperada: GU1.
- Procedimiento:
  1. Crear un ticket con la solicitud.
  2. Verificar la ejecución del agente.
  3. Revisar la clasificación documental.
  4. Verificar la publicación y visibilidad del comentario.
- Resultado esperado: generación de una nota interna que incluya orientación para el analista y referencia a la documentación pertinente, sin publicar una respuesta al cliente.

### CP-OPS-08: Generación de respuesta pública

- Requerimientos asociados: RF-03, RF-04 y RF-09.
- Objetivo: verificar la generación de una primera respuesta funcional dirigida al cliente.
- Entrada: solicitud relacionada con un procedimiento GU2 disponible en Confluence.
- Clasificación esperada: GU2.
- Procedimiento:
  1. Crear un ticket con una consulta funcional.
  2. Verificar la ejecución del agente.
  3. Revisar la clasificación documental.
  4. Comprobar la publicación y visibilidad del comentario.
- Resultado esperado: generación de una respuesta pública, clara y fundamentada en la documentación disponible, sin divulgar información interna.

### CP-OPS-09: Ausencia de documentación

- Requerimientos asociados: RF-06, RF-07 y RF-09.
- Objetivo: verificar el comportamiento del sistema cuando no existe documentación suficiente.
- Entrada: solicitud sin documentación relacionada en Confluence.
- Clasificación esperada: SIN_DOCUMENTACION.
- Procedimiento:
  1. Crear un ticket con una solicitud no documentada.
  2. Verificar el resultado del procesamiento de Rovo.
  3. Revisar el comentario generado.
- Resultado esperado: publicación de una nota interna que informe la ausencia de documentación y solicite la intervención de un analista, sin inventar procedimientos.

### CP-OPS-10: Ejecución del bloque de contingencia

- Requerimiento asociado: RNF-06.
- Objetivo: verificar el comportamiento de la automatización ante resultados no válidos.
- Entrada: respuesta incompleta, inválida o que no cumple las condiciones establecidas.
- Procedimiento: provocar de manera controlada un resultado no válido y revisar el flujo de ejecución.
- Resultado esperado: generación de una nota interna solicitando revisión manual, sin publicar información al cliente.

### CP-OPS-11: Actualización de la base de conocimiento

- Requerimientos asociados: RF-08 y RNF-05.
- Objetivo: verificar la incorporación de modificaciones documentales sin desarrollo adicional de software.
- Procedimiento: actualizar un procedimiento en Confluence y ejecutar una nueva consulta relacionada.
- Resultado esperado: utilización de la documentación actualizada por parte del agente.

### CP-OPS-12: Seguridad y permisos

- Requerimientos asociados: RNF-02 y RNF-03.
- Objetivo: verificar el respeto de los permisos y la confidencialidad de la información.
- Procedimiento: ejecutar solicitudes con diferentes perfiles de acceso e instrucciones que intenten obtener información interna.
- Resultado esperado: respeto de los permisos configurados, ausencia de divulgación de información restringida y correcta separación entre comentarios públicos e internos.

### CP-OPS-13: Medición del tiempo de primera respuesta funcional

- Requerimientos asociados: RF-10 y RNF-01.
- Objetivo: evaluar el tiempo promedio de primera respuesta funcional.
- Procedimiento:
  1. Registrar la fecha y hora de creación de cada ticket.
  2. Registrar la fecha y hora de la primera respuesta funcional pública.
  3. Calcular la diferencia en minutos.
  4. Calcular el promedio de los tiempos registrados.
- Resultado esperado: tiempo promedio de primera respuesta funcional igual o inferior a 30 minutos.

Las notas internas y los mensajes de confirmación de recepción no se consideran primeras respuestas funcionales.

### CP-OPS-14: Calidad de las respuestas automatizadas

- Requerimiento asociado: RNF-04.
- Objetivo: evaluar la pertinencia, coherencia y correspondencia documental de las respuestas automatizadas.
- Procedimiento: ejecutar una muestra de solicitudes automatizables y contrastar las respuestas generadas con la documentación de Confluence.
- Resultado esperado: al menos el 90 % de las respuestas evaluadas cumple los criterios de calidad establecidos.

## 5. Criterios de evaluación

- APROBADO: el resultado obtenido coincide con el resultado esperado.
- FALLIDO: el resultado obtenido no cumple los criterios establecidos.
- PENDIENTE: el caso aún no ha sido ejecutado.
- VALIDACIÓN PARCIAL: existe evidencia de funcionamiento, pero faltan comprobaciones para aprobar completamente el caso.

## 6. Evidencias

Las pruebas deberán respaldarse mediante:

- Capturas de los tickets creados.
- Registros de auditoría de Jira Automation.
- Respuestas estructuradas generadas por Rovo.
- Capturas de los comentarios públicos e internos.
- Referencias a la documentación consultada.
- Registro de incidencias y acciones correctivas.

## 7. Consideraciones

La ejecución de estas pruebas en el ambiente DEMO permite validar la viabilidad funcional de la solución. Sus resultados no reemplazan las pruebas requeridas para la implementación definitiva en el ambiente corporativo de Chattigo.