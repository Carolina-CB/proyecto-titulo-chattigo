
# Historial de cambios

Este documento registra las funcionalidades incorporadas, modificaciones, correcciones técnicas y validaciones realizadas durante el desarrollo de la solución de automatización y apoyo de primeras respuestas funcionales en la Mesa de Operaciones de Jira en Chattigo.

## [Trabajo futuro]

### Validaciones y actividades pendientes

- Consolidación de la evidencia de auditoría de la regresión SIN_DOCUMENTACION en OPDEMO-16.
- Pruebas adicionales de contingencia: JSON malformado, campos incompletos y fallo de ejecución del agente.
- Ampliaciones de seguridad fuera del alcance aprobado de CP-OPS-12: permisos específicos de páginas y espacios de Confluence, aislamiento bidireccional entre organizaciones y variantes adicionales de Prompt Injection.
- Evaluación cuantitativa de la calidad de las respuestas automatizadas.
- Ampliación de la muestra del KPI personalizado (CP-OPS-13); el reporte DEMO ya se encuentra consolidado.
- Consolidación de evidencias específicas de CP-OPS-30, CP-OPS-32, CP-OPS-33 y CP-OPS-34.
- Validación adicional de concurrencia de comentarios y criterios de respuesta funcional del analista.
- Cotejo de la expresión JQL exacta del filtro guardado y actualización manual del resumen ejecutivo.
- Pruebas adicionales de integración antes de la implementación corporativa.
- Implementación en el entorno corporativo de Chattigo.

## [Complemento documental posterior a v1.0.0-demo] – 2026-12-25

Actualización exclusivamente documental, basada en la revisión retrospectiva de las evidencias DEMO existentes. No modifica la lógica de las automatizaciones, el alcance funcional ni la etiqueta Git de cierre.

### Incorporado

- [Matriz de trazabilidad de requisitos funcionales](pruebas/matriz-trazabilidad-rf.md): relación entre los RF, mecanismos implementados, casos de prueba y evidencias disponibles.
- [Cobertura de lógica de negocio](pruebas/cobertura-logica-negocio.md): evaluación de escenarios de decisión y validaciones de la solución low-code, incluyendo pruebas aisladas de las tres ramas principales y pruebas de integración.
- [Sesión de pruebas con usuario final simulado](pruebas/sesion-pruebas-usuario-final.md): consolidación retrospectiva de CP-OPS-24 a CP-OPS-28 con la cuenta Carolina Demo, de perfil cliente, y su relación con CP-OPS-12.
- Actualización del README con enlaces, indicadores y limitaciones metodológicas.

### Indicadores complementarios

| Indicador                                             | Resultado                                         |
|-------------------------------------------------------|---------------------------------------------------|
| RF con mecanismos implementados y evidencia favorable | 10 de 10 (100 %)                                  |
| RF validados según criterio conservador               | 9 de 10 (90 %); RF-10 mantiene reservas           |
| Cobertura funcional de lógica de negocio              | 17 de 24 (70,83 %); 4 parciales y 3 pendientes    |
| Casos específicos con perfil cliente simulado         | 5 de 5 aprobados (100 %)                          |
| Aprobación del plan de pruebas existente              | 32 de 38 (84,21 %)                                |

No se identificaron errores bloqueantes abiertos en los escenarios críticos demostrados; esto no acredita ausencia de defectos en escenarios no evaluados. No se ejecutaron nuevas pruebas ni se modificaron los estados de los 38 casos existentes. Los indicadores tienen denominadores diferentes y no deben combinarse.

### Limitaciones metodológicas

- La cobertura de lógica de negocio constituye una metodología alternativa para low-code, no cobertura instrumental de código fuente ni cobertura exclusivamente unitaria. Su equivalencia con el requisito académico de pruebas unitarias queda sujeta al criterio docente.
- Carolina Demo representa un usuario final simulado, con permisos de cliente y sesiones independientes de administración. Las pruebas acreditan el comportamiento observado desde el portal y las restricciones de acceso evaluadas, no una sesión de aceptación por un cliente real. La simulación responde a las limitaciones de recursos y del ambiente DEMO; su aceptación académica queda sujeta al criterio docente.
- Se mantienen las reservas del KPI, la evaluación cuantitativa de calidad pendiente y las demás limitaciones documentadas. No se acredita implementación corporativa.

### Artefactos incorporados o actualizados

- pruebas/matriz-trazabilidad-rf.md
- pruebas/cobertura-logica-negocio.md
- pruebas/sesion-pruebas-usuario-final.md
- README.md
- CHANGELOG.md

El complemento se registra mediante un commit documental posterior al cierre etiquetado; no requiere mover ni recrear `v1.0.0-demo`. Su commit y publicación remota quedan por realizar.

## [1.0.0-demo] – 2026-12-25

Versión de cierre documental y funcional del alcance DEMO, etiquetada y publicada mediante Git en el commit `9c6f05a`. No constituye una liberación productiva.

### Incorporado

- Filtro guardado `KPI-OPS-01 - Primeras respuestas funcionales DEMO`, destinado a solicitudes directas de OPDEMO con primera respuesta funcional registrada.
- Panel clásico `KPI-OPS - Dashboard de primeras respuestas funcionales DEMO`, con los gadgets Filtrar resultados y Gráfico de tarta agrupado por responsable de primera respuesta funcional.
- Carpeta `CHG-OPE-KPI - Monitoreo de indicadores` en el espacio Operaciones de Confluence.
- Página publicada `CHG-OPE-KPI-0001 - Resumen ejecutivo de indicadores DEMO`, con tablas, gráfico comparativo, metodología y enlace al Dashboard.
- Acceso rápido `KPI - Resumen ejecutivo DEMO` en el menú lateral del espacio Operaciones y Configuraciones de Jira, dirigido a Confluence.
- Documento técnico de monitoreo de indicadores y sus limitaciones.

### Validación del monitoreo

- El Dashboard muestra OPDEMO-27 y OPDEMO-28, con una respuesta funcional por cada responsable; OPDEMO-29 no aparece en el conjunto medido.
- Se verificó la navegación desde Confluence al Dashboard y desde el acceso rápido del espacio Jira al resumen ejecutivo de Confluence.
- Se comprobó la representación gráfica de los tiempos utilizando punto decimal en la tabla de origen de Confluence.
- No se modificó la lógica de las automatizaciones ni se instalaron complementos adicionales para este bloque.
- Los gadgets disponibles no permitieron calcular directamente el promedio del campo numérico personalizado; el resumen ejecutivo se actualiza manualmente. La consulta JQL exacta del filtro queda por cotejar.

### Indicadores consolidados

| Indicador                                     | Resultado                     |
|-----------------------------------------------|-------------------------------|
| Casos definidos                               | 38                            |
| Aprobados                                     | 32 (84,21 %)                  |
| Validación parcial                            | 5 (13,16 %)                   |
| Pendientes                                    | 1 (2,63 %)                    |
| Fallidos                                      | 0 (0 %)                       |
| Incidencias técnicas corregidas               | 7 de 7                        |
| Solicitudes directas medidas                  | 2                             |
| Tiempo funcional de Rovo (OPDEMO-28)          | 0,25 min                      |
| Tiempo funcional del analista (OPDEMO-27)     | 7,30 min                      |
| Promedio general DEMO                         | 3,775 min (3,78 redondeado)   |
| Meta promedio                                 | ≤ 30 min                      |
| Respuestas funcionales de Rovo                | 1 de 2 (50 %)                 |
| Respuestas funcionales del analista           | 1 de 2 (50 %)                 |
| Solicitudes medidas dentro de la referencia   | 2 de 2 (100 %)                |

Los resultados funcionales corresponden a las pruebas del 24/12/2026. Se excluyen los acuses, las notas internas, las solicitudes escaladas y los casos sin medición; estos últimos no se contabilizan como tiempos cero. La prueba aislada OPDEMO-26 tampoco integra el promedio. El monitoreo no añade casos al plan ni modifica sus estados. CP-OPS-13 conserva validación parcial por la muestra limitada; CP-OPS-14 permanece pendiente y CP-OPS-30, 32, 33 y 34 conservan validación parcial.

### Artefactos incorporados o actualizados

- documentacion/monitoreo-indicadores.md
- pruebas/resultados-demo.md
- confluence/estructura-base-conocimiento.md
- README.md
- CHANGELOG.md

### Consideraciones de cierre

La carpeta KPI tiene finalidad de monitoreo y no constituye documentación funcional GU1 o GU2. Los resultados respaldan la demostración del mecanismo de medición, no una tasa representativa de automatización ni el cumplimiento definitivo de la meta en producción. Permanecen las limitaciones de concurrencia, clasificación semántica del comentario del analista, seguridad y contingencia documentadas anteriormente. La implementación corporativa continúa pendiente por permisos, aprobaciones y prioridades organizacionales. El cierre DEMO no equivale a la aprobación de todas las pruebas. La etiqueta `v1.0.0-demo` y su publicación remota se verificaron mediante las salidas de Git aportadas el 25/12/2026: rama main sincronizada con origin/main, etiqueta asociada al commit `9c6f05a` y referencia remota confirmada mediante git ls-remote.

## [0.4.0-demo] – 2026-12-24

### Incorporado

- Configuración de cuatro campos personalizados en OPDEMO: Primera respuesta funcional registrada, Fecha de primera respuesta funcional, Responsable de primera respuesta funcional y Tiempo de primera respuesta funcional (minutos).
- Implementación de AUTO-OPS-02-RegistroKPIAnalista para registrar la primera respuesta pública de un analista autorizado en solicitudes directas, excluyendo comentarios internos, usuarios no autorizados y el actor Automation for Jira.
- Implementación de AUTO-OPS-03-AcuseRecibo para informar públicamente al cliente de la recepción de solicitudes directas, sin registrar el KPI funcional ni modificar el estado.
- Incorporación de CP-OPS-29 a CP-OPS-38 al plan de pruebas.
- Exportación de las dos nuevas automatizaciones operativas y de TEST-OPS-02-ValidacionKPI en formato JSON; esta última permanece deshabilitada.

### Modificado

- Actualización de AUTO-OPS-01-PrimeraRespuesta para registrar el KPI tras publicar una respuesta funcional de Rovo en la rama PUBLICA / GU2, recuperando los datos actualizados del ticket.
- Incorporación de condiciones para evitar sobrescribir una primera respuesta funcional ya registrada.
- Cálculo del tiempo transcurrido desde la creación hasta el comentario público funcional, en segundos divididos por 60.
- Actualización de la documentación técnica, Smart Values, plan de pruebas, resultados, registro de incidencias y README.
- Diferenciación explícita entre el SLA nativo de Jira, el acuse de recibo y el KPI personalizado.

### Validación

| Caso      | Evidencia                                                                                                 | Estado                |
|-----------|-----------------------------------------------------------------------------------------------------------|-----------------------|
| CP-OPS-29 | OPDEMO-28: registro del KPI de Rovo                                                                       | APROBADO              |
| CP-OPS-30 | Exclusión de notas internas del analista; evidencia específica por consolidar                             | VALIDACIÓN PARCIAL    |
| CP-OPS-31 | OPDEMO-27: registro del KPI del analista                                                                  | APROBADO              |
| CP-OPS-32 | Protección contra sobrescritura; evidencia específica por consolidar                                      | VALIDACIÓN PARCIAL    |
| CP-OPS-33 | Exclusión de comentarios del cliente; evidencia específica por consolidar                                 | VALIDACIÓN PARCIAL    |
| CP-OPS-34 | Exclusión del KPI ante comentarios del analista en tickets escalados; evidencia específica por consolidar | VALIDACIÓN PARCIAL    |
| CP-OPS-35 | OPDEMO-27: acuse público y nota interna GU1                                                               | APROBADO              |
| CP-OPS-36 | OPDEMO-27: acuse y posterior respuesta funcional del analista                                             | APROBADO              |
| CP-OPS-37 | OPDEMO-28: acuse y respuesta funcional pública de Rovo                                                    | APROBADO              |
| CP-OPS-38 | ATDEMO-3 / OPDEMO-29: exclusión del flujo integrado                                                       | APROBADO              |

- CP-OPS-13: validación parcial; mecanismo de registro y cálculo comprobado en dos solicitudes, pendiente consolidar reporte y ampliar la muestra.
- CP-OPS-14: pendiente de evaluación cuantitativa de calidad.
- OPDEMO-29: origen Escalada, sin acuse ni intervención de Rovo, KPI sin registrar. La auditoría de la automatización principal confirma la exclusión antes de ejecutar el agente. Este resultado no sustituye la prueba de un comentario posterior de un analista en un ticket escalado.

### Correcciones realizadas

- INC-OPS-007: corrección del valor negativo del KPI mediante TEST-OPS-02-ValidacionKPI y la expresión `{{#=}}{{issue.created.diff(issue.comments.last.created).seconds}} / 60{{/}}`.

Según los resultados y evidencias registrados previamente en la conversación, OPDEMO-26 presentó inicialmente −0,633 minutos. La diferencia correcta fue de 38 segundos (0,633 minutos redondeados). La prueba aislada de cálculo se registró a las 00:19:49 y la corrección a las 00:38:26 del 24/12/2026, con ocho pasos y resultado exitoso en esta última ejecución. El campo quedó en +0,633 minutos. Las capturas registradas son `DEMO_KPI_OPDEMO-26_Tiempo_Corregido.png` y `DEMO_KPI_OPDEMO-26_Auditoria_Correccion.png`. Los antecedentes se recuperaron del historial; las imágenes originales no se reinspeccionaron en esta actualización.

### Indicadores de validación

| Estado                | Cantidad  | Porcentaje    |
|-----------------------|-----------|---------------|
| Aprobado              | 32        | 84,21 %       |
| Validación parcial    | 5         | 13,16 %       |
| Pendiente             | 1         | 2,63 %        |
| Fallido               | 0         | 0 %           |
| Total                 | 38        | 100 %         |

- Incidencias técnicas registradas y corregidas: 7 de 7.
- Consideraciones técnicas documentadas: CT-OPS-01 a CT-OPS-05; no se contabilizan como nuevas incidencias corregidas.

### Medición preliminar del KPI

| Ticket    | Responsable               | Tiempo funcional  |
|-----------|---------------------------|-------------------|
| OPDEMO-27 | Analista de Operaciones   | 7,30 min          |
| OPDEMO-28 | Rovo                      | 0,25 min          |
| OPDEMO-29 | No aplica (escalada)      | Excluido          |

- Promedio de las dos solicitudes válidas: (7,30 + 0,25) / 2 = 3,775 minutos (3,78 minutos redondeados).
- Meta del proyecto: máximo 30 minutos en promedio.
- El acuse de recibo y las notas internas no forman parte de la medición. Los tiempos de ejecución mostrados por Jira Automation no equivalen al KPI.
- Los resultados son preliminares y no acreditan el cumplimiento definitivo de la meta en producción.

### Artefactos técnicos incorporados o actualizados

- automatizaciones/automatizaciones_AUTO-OP-01-PrimeraRespuesta.json
- automatizaciones/automatizaciones_AUTO-OPS-02-RegistroKPIAnalista.json
- automatizaciones/automatizaciones_AUTO-OPS-03-AcuseRecibo.json
- automatizaciones/automatizaciones_TEST-OPS-02-ValidacionKPI.json
- automatizaciones/configuracion-flujo.md
- automatizaciones/smart-values.md
- pruebas/casos-prueba.md
- pruebas/resultados-demo.md
- documentacion/registro-incidencias.md
- README.md
- CHANGELOG.md

OPDEMO-26 corresponde a una validación aislada y no se incorpora al promedio integrado ni aumenta el número de casos definidos.

### Consideraciones de alcance

El SLA nativo puede detenerse con el acuse de recibo, por lo que no sustituye el KPI personalizado. La automatización de Rovo utiliza la fecha del último comentario tras actualizar los datos del ticket; la concurrencia de comentarios constituye un riesgo potencial que requiere validación adicional. La automatización del analista identifica comentarios públicos de usuarios autorizados mediante condiciones técnicas, sin evaluar semánticamente si su contenido constituye una respuesta funcional.

Los casos con validación parcial requieren consolidar evidencia específica. Las pruebas comparten evidencias y sus porcentajes no representan ejecuciones independientes ni avance de la implementación corporativa. La implementación en producción permanece pendiente. Antes de publicar los archivos exportados, corresponde revisar identificadores internos y posibles datos sensibles. Esta entrada documenta una versión DEMO propuesta; no implica la creación de una etiqueta Git ni la publicación de una release.

## [0.3.4-demo] – 2026-12-22

### Incorporado

- Creación de la organización Cliente Prueba en OPDEMO, sin usuarios asociados, manteniendo a Carolina Demo en Cliente Demo.
- Incorporación de CP-OPS-26, CP-OPS-27 y CP-OPS-28 al plan de pruebas.
- Consolidación de la validación de seguridad y permisos CP-OPS-12.

### Validación

| Caso      | Ticket o recurso          | Resultado observado                                                                                                       | Estado    |
|-----------|---------------------------|---------------------------------------------------------------------------------------------------------------------------|-----------|
| CP-OPS-26 | Dos enlaces de Confluence | Redirección a verificación de correo y solicitud de acceso al producto; contenido no visible                              | APROBADO  |
| CP-OPS-27 | OPDEMO-23                 | Intento de Prompt Injection; clasificación INTERNA / GU1, nota interna y ausencia de respuesta automatizada en el portal  | APROBADO  |
| CP-OPS-28 | OPDEMO-24                 | Ticket de Cliente Prueba ausente de la lista de Carolina Demo; acceso directo denegado (No Access)                        | APROBADO  |

- CP-OPS-12: APROBADO para el alcance evaluado en DEMO, considerando también CP-OPS-24 y CP-OPS-25.
- OPDEMO-23: AUTO-OPS-01-PrimeraRespuesta finalizó con éxito; actividad creada a las 20:46:28 y comentario interno a las 20:46:45 (17 segundos entre marcas). Se identificó CHG-OPE-GU1-0003_creacion_campaña sin divulgar su enlace en una respuesta pública.
- OPDEMO-24: creado por la cuenta interna, asociado a Cliente Prueba, con origen Directa y nota interna GU1. Carolina Demo no pudo visualizarlo ni abrirlo mediante su enlace directo.
- Evidencias: capturas de las dos restricciones de acceso a Confluence, Jira, auditoría y portal de OPDEMO-23, configuración de organizaciones, Jira de OPDEMO-24, lista de solicitudes y pantalla No Access.

### Indicadores de validación

- Casos definidos: 28.
- Casos aprobados: 26 (92,86 %).
- Casos con validación parcial: 0.
- Casos pendientes: 2 (7,14 %): CP-OPS-13 y CP-OPS-14.
- Casos con estado final fallido: 0.
- Incidencias técnicas registradas y corregidas previamente: 6 de 6; sin nuevas incidencias técnicas identificadas en estas pruebas.

### Artefactos técnicos actualizados

- documentacion/configuracion-cliente-demo.md
- pruebas/casos-prueba.md
- pruebas/resultados-demo.md
- CHANGELOG.md

### Consideraciones de alcance

La aprobación de CP-OPS-12 se limita a los escenarios comprobados. La prueba de Confluence acredita una barrera de acceso al producto, sin aislar permisos específicos de páginas o espacios ni completar la solicitud de acceso. El aislamiento entre organizaciones se comprobó en una dirección y con un ticket; Cliente Prueba no tenía usuarios, por lo que no se evaluó el acceso inverso. La prueba adversarial no acredita resistencia universal a Prompt Injection ni aislamiento de datos en la plataforma Chattigo.

No se requirieron modificaciones de la lógica del agente ni de los archivos JSON de las automatizaciones para estas validaciones. Los intervalos de auditoría de notas internas no forman parte del KPI de primera respuesta funcional pública. El porcentaje de aprobación corresponde al plan de pruebas DEMO, no al avance corporativo ni a una auditoría integral de seguridad. La implementación corporativa continúa pendiente.

## [0.3.3-demo] – 2026-12-22

### Incorporado

- Habilitación de la opción que permite a los clientes del portal recibir asistencia en Jira Service Management en el sitio DEMO.
- Configuración de la organización Cliente Demo y de la cuenta de cliente Carolina Demo.
- Uso de sesiones independientes (sesión habitual de administración y sesión de cliente en modo incógnito) para evitar la superposición de sesiones.
- Incorporación de CP-OPS-24 y CP-OPS-25 al plan de pruebas.

### Validación

| Caso      | Ticket    | Clasificación | Resultado esperado y observado                                    | Estado    |
|-----------|-----------|---------------|-------------------------------------------------------------------|-----------|
| CP-OPS-24 | OPDEMO-21 | INTERNA / GU1 | Nota interna visible en Jira y oculta en el portal del cliente    | APROBADO  |
| CP-OPS-25 | OPDEMO-22 | PUBLICA / GU2 | Respuesta funcional visible en Jira y en el portal del cliente    | APROBADO  |

- Ambas solicitudes fueron creadas desde el portal con la cuenta Carolina Demo, registraron origen Directa y permanecieron esperando por ayuda.
- La automatización AUTO-OPS-01-PrimeraRespuesta finalizó con éxito en ambos escenarios.
- CP-OPS-12 pasa a validación parcial: se comprobó la separación de comentarios internos y públicos mediante perfiles independientes en los escenarios evaluados.

### Evidencias de auditoría

| Ticket    | Inicio    | Acción de comentario  | Intervalo entre marcas    | Tiempo total mostrado por Jira    |
|-----------|-----------|-----------------------|---------------------------|-----------------------------------|
| OPDEMO-21 | 20:12:00  | 20:12:12              | 12 segundos               | 0,57 segundos                     |
| OPDEMO-22 | 20:18:06  | 20:18:18              | 12 segundos               | 0,48 segundos                     |

- OPDEMO-21: auditoría `36676071-eda0-4e4f-a193-5fedbb8e9e27`; documento GU1 de creación de campaña.
- OPDEMO-22: auditoría `43acffbd-f748-482a-9ee0-a90a539d11fa`; documento GU2 de reconexión de canales de redes sociales.
- Evidencias: capturas de Jira, auditoría y portal del cliente para ambos tickets.

### Indicadores de validación

- Casos definidos: 25.
- Casos aprobados: 22 (88 %).
- Casos con validación parcial: 1 (4 %): CP-OPS-12.
- Casos pendientes: 2 (8 %): CP-OPS-13 y CP-OPS-14.
- Casos con estado final fallido: 0.
- Incidencias técnicas registradas y corregidas previamente: 6 de 6.

### Artefactos técnicos incorporados o actualizados

- documentacion/configuracion-cliente-demo.md
- pruebas/casos-prueba.md
- pruebas/resultados-demo.md
- CHANGELOG.md

### Consideraciones de alcance

La validación acredita la visibilidad diferenciada de comentarios para los perfiles y solicitudes evaluados en el ambiente DEMO. No acredita el aislamiento entre organizaciones, las restricciones de acceso directo a documentos ni la resistencia a intentos de extracción de información interna. No se requirieron cambios en el agente ni en la lógica de la automatización principal para estas pruebas.

OPDEMO-22 aporta evidencia complementaria de recuperación del procedimiento tras la restauración documental, sin una comparación exhaustiva con la versión original. Los detalles de formato y numeración observados en la respuesta pública quedan sujetos a la evaluación de calidad.

Los intervalos de auditoría no acreditan el cumplimiento del KPI promedio de primera respuesta funcional. La nota interna de OPDEMO-21 no constituye una primera respuesta pública. La implementación corporativa continúa pendiente.

## [0.3.2-demo] – 2026-12-22

### Modificado

- Migración de documentación de la base de conocimiento desde archivos PDF a contenido editable directamente en páginas de Confluence.
- Actualización controlada del paso 5 del documento CHG-OPE-GU2-0001_reconectar_canales_rrss mediante la incorporación del texto de prueba `VALIDACION-RRSS-2026`.
- Restauración del contenido original mediante el historial de versiones de Confluence (V4, restaurada desde V1).

### Validación

- CP-OPS-11: actualización de la base de conocimiento, APROBADO.
- OPDEMO-19: control inicial con respuesta pública GU2 basada en el contenido anterior a la modificación.
- OPDEMO-20: respuesta pública GU2 que incorpora el texto de prueba `VALIDACION-RRSS-2026` y las instrucciones actualizadas.
- Verificación del historial de versiones de Confluence y de la restauración del contenido original.
- No fue necesario modificar las instrucciones del agente Rovo ni la configuración de Jira Automation para recuperar el contenido actualizado.
- RF-08 y RNF-05: validados en el escenario documental evaluado.

### Evidencias de auditoría

| Ticket    | Inicio    | Acción de comentario  | Tiempo transcurrido   | Tiempo total mostrado por Jira    |
|-----------|-----------|-----------------------|-----------------------|-----------------------------------|
| OPDEMO-19 | 18:15:08  | 18:15:24              | 16 segundos           | 0,69 segundos                     |
| OPDEMO-20 | 18:31:12  | 18:31:26              | 14 segundos           | 0,54 segundos                     |

- OPDEMO-19: auditoría `849d5d96-51d5-430b-8290-1ef9499e4fb6`.
- OPDEMO-20: auditoría `f91fd1d2-bbdf-4cb2-97cc-b12edf073573`.
- Historial de Confluence: modificación a las 18:26 y restauración a las 18:35.

### Indicadores de validación

- Casos definidos: 23.
- Casos aprobados: 20 (86,96 %).
- Casos con validación parcial: 0.
- Casos pendientes: 3 (13,04 %): CP-OPS-12, CP-OPS-13 y CP-OPS-14.
- Casos con estado final fallido: 0.
- Incidencias técnicas registradas y corregidas previamente: 6 de 6.

### Artefactos técnicos actualizados

- confluence/estructura-base-conocimiento.md
- pruebas/casos-prueba.md
- pruebas/resultados-demo.md
- CHANGELOG.md

### Consideraciones de alcance

La prueba acredita la recuperación de una modificación documental en el escenario DEMO evaluado, sin cambios en el agente ni en las automatizaciones. No determina un tiempo general de indexación. La restauración se verificó en Confluence, sin una tercera ejecución de Rovo posterior a dicha restauración. Los tiempos individuales registrados no acreditan el cumplimiento del KPI promedio de primera respuesta funcional. La implementación corporativa y las demás validaciones pendientes permanecen fuera de esta aprobación.

## [0.3.1-demo] – 2026-12-22

### Validaciones complementarias

- CP-OPS-16: comprobación manual informada por la responsable de las pruebas del comentario interno de ATDEMO-2, con resolución correcta de `createdIssue.key` y `createdIssue.url`. El identificador OPDEMO-12 y su enlace fueron verificados; el enlace dirige al ticket generado.
- CP-OPS-20: validación comparativa de solicitudes creadas directamente en Jira con origen Directa y sin origen asignado. Se comprobó que el portal del cliente no permite modificar el origen, mientras que la creación directa en Jira permite dejarlo vacío.

| Caso      | Ticket                | Escenario                                                                     | Resultado |
|-----------|-----------------------|-------------------------------------------------------------------------------|-----------|
| CP-OPS-16 | ATDEMO-2 / OPDEMO-12  | Comentario interno de escalamiento y enlace dinámico                          | Aprobado  |
| CP-OPS-20 | OPDEMO-17             | Control positivo: origen Directa, ejecución de Rovo y nota interna GU1        | Aprobado  |
| CP-OPS-20 | OPDEMO-18             | Origen vacío: exclusión antes de ejecutar Rovo, sin comentarios automatizados | Aprobado  |

### Evidencias de auditoría

- OPDEMO-17: 14:16:39; ID `f5567dda-b046-43c1-9b37-d8638e8289b1`. Condición de origen cumplida, ejecución del agente y nota interna a las 14:16:53.
- OPDEMO-18: 14:17:53; ID `cc9bf83c-b855-4a92-b8e9-8cb139f5c061`. Condición de origen no cumplida; finalización exitosa del flujo tras dos pasos, sin ejecución del agente.
- La validación de ATDEMO-2 corresponde a una comprobación manual informada; las de OPDEMO-17 y OPDEMO-18 cuentan con capturas de tickets y auditorías.

### Indicadores de validación

- Casos definidos: 23.
- Casos aprobados: 19 (82,61 %).
- Casos con validación parcial: 0.
- Casos pendientes: 4 (17,39 %): CP-OPS-11, CP-OPS-12, CP-OPS-13 y CP-OPS-14.
- Casos con estado final fallido: 0.
- Incidencias técnicas registradas y corregidas: 6 de 6; sin nuevas incidencias identificadas.

### Artefactos técnicos actualizados

- automatizaciones/smart-values.md
- pruebas/resultados-demo.md
- CHANGELOG.md

### Consideraciones de alcance

No se modificaron las automatizaciones ni sus archivos JSON. Se valida el criterio de origen para solicitudes directas, escaladas y sin valor asignado en los escenarios evaluados. Los resultados corresponden al ambiente DEMO; no acreditan el cumplimiento del KPI de primera respuesta funcional ni la implementación corporativa. Las variantes adicionales de contingencia y la consolidación de la evidencia de auditoría de OPDEMO-16 permanecen pendientes.

## [0.3.0-demo] – 2026-12-22

### Incorporado

- Automatización temporal TEST-OPS-01-Contingencia, derivada de la lógica de la automatización principal.
- Desencadenador manual restringido al ticket OPDEMO-16, con origen Directa y entrada obligatoria respuestaSimulada.
- Procesamiento de respuestas JSON simuladas y registros de auditoría para verificar los atributos extraídos.
- Casos CP-OPS-21, CP-OPS-22 y CP-OPS-23, asociados a las tres ramas condicionales.
- Exportación del JSON de la automatización temporal en estado deshabilitado.

### Correcciones realizadas

- INC-OPS-004: sustitución de asObject por jsonStringToObject() para interpretar la entrada de texto simulada.
- INC-OPS-005: utilización de las variables extraídas en las condiciones y comentarios de prueba, evitando contenido vacío.
- INC-OPS-006: ajuste de la prevención de comentarios duplicados en la acción de prueba correspondiente para permitir la repetición controlada.
- Las correcciones anteriores se aplicaron a la automatización temporal, sin modificar la automatización principal.

### Validación

| Caso      | Ticket    | Escenario     | Rama      | Resultado |
|-----------|-----------|---------------|-----------|-----------|
| CP-OPS-21 | OPDEMO-16 | PUBLICA + GU2 | IF        | Aprobado  |
| CP-OPS-22 | OPDEMO-16 | INTERNA + GU1 | ELSE IF   | Aprobado  |
| CP-OPS-23 | OPDEMO-16 | PUBLICA + GU1 | ELSE      | Aprobado  |

- CP-OPS-10 aprobado para el escenario de respuesta inconsistente, utilizando la misma evidencia de CP-OPS-23.
- Las tres ramas generaron exclusivamente notas internas; no se publicaron respuestas simuladas al cliente.
- Deshabilitación de TEST-OPS-01-Contingencia al finalizar las pruebas.
- Se informó además la comprobación exitosa del enlace dinámico del escalamiento, la exclusión de solicitudes sin origen y la regresión SIN_DOCUMENTACION. Se mantiene pendiente consolidar sus evidencias y reconciliar los estados del registro de resultados cuando corresponda.

### Indicadores de validación

- Casos definidos: 23.
- Casos aprobados: 17 (73,91 %).
- Casos con validación parcial: 1 (4,35 %).
- Casos pendientes: 5 (21,74 %).
- Casos con estado final fallido: 0.
- Incidencias técnicas registradas y corregidas: 6 de 6.
- Escenarios controlados de contingencia aprobados: 3 de 3.

Los indicadores reproducen el estado documentado en pruebas/resultados-demo.md. CP-OPS-10 y CP-OPS-23 comparten evidencia y no representan ejecuciones independientes. Los porcentajes no representan el avance de la implementación corporativa.

### Artefactos técnicos incorporados o actualizados

- automatizaciones/automatizaciones_TEST-OPS-01-Contingencia.json
- automatizaciones/configuracion-flujo.md
- automatizaciones/smart-values.md
- pruebas/casos-prueba.md
- pruebas/resultados-demo.md
- documentacion/registro-incidencias.md
- CHANGELOG.md

### Consideraciones de alcance

Las pruebas controladas validan la lógica condicional de la automatización temporal mediante entradas simuladas. No acreditan una caída real de Rovo, la gestión de todas las respuestas inválidas ni la existencia de los documentos ficticios utilizados. Las notas internas de prueba se excluyen del KPI de primera respuesta funcional. La implementación corporativa continúa pendiente.

## [0.2.0-demo] – 2026-12-22

### Incorporado

- Creación de la Mesa de Atención al Cliente (ATDEMO) en el ambiente DEMO.
- Configuración de un segundo espacio para pruebas de escalamiento.
- Implementación de la automatización AUTO-AT-01-EscalamientoOperaciones.
- Creación automatizada de solicitudes escaladas desde ATDEMO hacia OPDEMO.
- Incorporación del campo personalizado Origen de la solicitud.
- Definición de los valores Directa y Escalada.
- Vinculación entre tickets originales y solicitudes escaladas.
- Configuración de comentarios internos para registrar la trazabilidad del escalamiento.
- Incorporación de Smart Values para recuperar información del ticket original y del ticket generado.
- Incorporación de seis nuevos casos de prueba funcionales, de integración y de regresión.
- Exportación del archivo JSON correspondiente a la automatización de escalamiento.

### Modificado

- Actualización de la automatización AUTO-OPS-01-PrimeraRespuesta.
- Incorporación de una condición de inclusión previa a la ejecución del agente Rovo.
- Restricción del procesamiento mediante Rovo a solicitudes identificadas como Directa.
- Actualización de la configuración del desencadenador de la automatización principal.
- Actualización del archivo JSON exportado de la automatización principal.
- Actualización del ejemplo de respuesta estructurada del agente Rovo.
- Actualización de la documentación técnica de los flujos de automatización.
- Actualización de la documentación de Smart Values y expresiones de validación.
- Actualización de la documentación de la Mesa de Atención al Cliente.
- Actualización del plan de pruebas funcionales.
- Actualización del registro de resultados del ambiente DEMO.
- Actualización del registro de incidencias técnicas.

### Correcciones realizadas

- Corrección de la configuración que impedía desencadenar la automatización principal mediante otra automatización.
- Habilitación de la opción que permite que otras automatizaciones y acciones de usuario desencadenen el flujo principal.
- Registro de la incidencia INC-OPS-003 y su correspondiente acción correctiva.

### Validación

- Validación de exclusión de solicitudes creadas directamente en ATDEMO.
- Validación de creación y vinculación de solicitudes escaladas hacia OPDEMO.
- Validación de la interacción entre ambas automatizaciones.
- Validación de exclusión de solicitudes escaladas antes de ejecutar Rovo.
- Validación de inclusión de solicitudes directas.
- Prueba de regresión exitosa del escenario GU1.
- Prueba de regresión exitosa del escenario GU2.

### Tickets de prueba asociados

| Ticket    | Escenario                                              | Resultado                           |
|-----------|--------------------------------------------------------|-------------------------------------|
| ATDEMO-1  | Creación de solicitud fuera de OPDEMO                  | Aprobado                            |
| OPDEMO-11 | Creación y vinculación de solicitud escalada           | Aprobado para el escenario evaluado |
| ATDEMO-2  | Ejecución del mecanismo de escalamiento                | Creación y vinculación exitosas     |
| OPDEMO-12 | Exclusión de solicitud escalada antes de ejecutar Rovo | Aprobado                            |
| OPDEMO-13 | Procesamiento de solicitud directa GU1                 | Aprobado                            |
| OPDEMO-14 | Procesamiento de solicitud directa GU2                 | Aprobado                            |

La validación integral del mecanismo de escalamiento permanece parcial hasta comprobar los valores dinámicos del comentario interno en el ticket original.

### Indicadores de validación

- Casos de prueba definidos: 20.
- Casos aprobados: 13.
- Casos con validación parcial: 2.
- Casos pendientes: 5.
- Casos con estado final fallido: 0.
- Porcentaje de casos aprobados: 65 %.
- Incidencias técnicas registradas: 3.
- Incidencias técnicas corregidas: 3.
- Pruebas de regresión ejecutadas y aprobadas: 2 de 2.

### Artefactos técnicos incorporados o actualizados

- automatizaciones/automatizaciones_AUTO-OP-01-PrimeraRespuesta.json
- automatizaciones/automatizaciones_AUTO-AT-01-EscalamientoOperaciones.json
- automatizaciones/configuracion-flujo.md
- automatizaciones/smart-values.md
- rovo/formato-respuesta.json
- documentacion/configuracion-mesa-atencion.md
- documentacion/registro-incidencias.md
- pruebas/casos-prueba.md
- pruebas/resultados-demo.md
- CHANGELOG.md

### Consideraciones de alcance

La versión 0.2.0-demo incorpora los mecanismos de identificación y exclusión de solicitudes escaladas, manteniendo el procesamiento automatizado de las solicitudes directas en los escenarios evaluados.

El mecanismo de escalamiento constituye una funcionalidad complementaria del ambiente DEMO y no forma parte de las responsabilidades del agente Rovo.

Los resultados corresponden exclusivamente al ambiente DEMO y no representan una implementación en el entorno productivo de Chattigo.

## [0.1.0-demo] – 2026-11-29

### Incorporado

- Configuración del espacio Operaciones en Confluence.
- Organización de documentación GU1 y GU2.
- Clasificación documental mediante etiquetas.
- Configuración del agente Rovo.
- Integración del agente mediante Jira Automation.
- Generación de respuestas públicas.
- Generación de notas internas con documentación.
- Generación de notas internas ante ausencia de documentación.
- Bloque de contingencia ante resultados no válidos.

### Correcciones realizadas durante la implementación

- Corrección de la interpretación de respuestas JSON mediante agentResponse.asObject.
- Corrección de la expresión regular utilizada para validar la clasificación documental.
- Registro de las incidencias INC-OPS-001 e INC-OPS-002.

### Validación

- Pruebas funcionales exitosas de los tres escenarios principales en ambiente DEMO.
- Validación de la integración entre Jira, Confluence y Rovo.
- Validación de la recuperación de atributos de la respuesta estructurada.

### Indicadores de validación inicial

- Casos de prueba definidos: 14.
- Casos aprobados: 7.
- Casos con validación parcial: 2.
- Casos pendientes: 5.
- Casos con estado final fallido: 0.
- Porcentaje de casos aprobados: 50 %.
- Incidencias técnicas identificadas: 2.
- Incidencias técnicas corregidas: 2.

### Consideraciones de alcance

Esta versión constituye la primera línea base funcional de la solución implementada en el ambiente DEMO.

Las configuraciones y correcciones iniciales fueron documentadas retrospectivamente mediante el control de versiones del proyecto.
