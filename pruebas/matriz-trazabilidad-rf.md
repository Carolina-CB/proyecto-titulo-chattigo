# Matriz de trazabilidad de requerimientos funcionales

## 1. Identificación y alcance

- Proyecto: Implementación de una Solución Inteligente para la Automatización y Apoyo de Primeras Respuestas Funcionales en la Mesa de Operaciones de Jira en Chattigo.
- Fecha de consolidación: 25/12/2026.
- Ambiente: DEMO (OPDEMO y ATDEMO).
- Referencia funcional: EA2_CarolinaCalquin.docx, sección 4, tablas 8 y 9 (requerimientos mantenidos desde EA1).
- Referencia de ejecución: [resultados-demo.md](resultados-demo.md) y [casos-prueba.md](casos-prueba.md).
- Versión base: v1.0.0-demo, commit `9c6f05a`.

## 2. Método de evaluación

Se asigna igual ponderación a los diez RF, tal como en EA2. Los criterios operativos de esta matriz se derivan de sus descripciones originales; no constituyen nuevos requerimientos ni reemplazan los criterios formales del plan. Se considera validado un RF cuando existe evidencia favorable de su comportamiento principal en DEMO. Se considera validado con reservas cuando el mecanismo funciona, pero persisten comprobaciones relevantes pendientes. Para el cálculo conservador solo se contabilizan los RF validados sin reservas específicas. La trazabilidad se realiza retrospectivamente sobre resultados documentados, sin ejecutar nuevas pruebas ni modificar sus estados.

## 3. Matriz de trazabilidad

| ID    | Requerimiento original                                | Prioridad | Criterio operativo de aceptación                                                                                  | Casos relacionados                    | Evidencia y resultado observado                                                                                                                   | Estado DEMO                       |
|-------|-------------------------------------------------------|-----------|-------------------------------------------------------------------------------------------------------------------|---------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| RF-01 | Identificación de tickets automatizables              | Alta      | Procesar solicitudes directas de Operaciones y excluir escaladas.                                                 | CP-OPS-02, 03, 15, 17, 20, 38         | OPDEMO-13 y 14 procesados; OPDEMO-12 y 29 excluidos; OPDEMO-18 sin origen excluido.                                                               | Validado                          |
| RF-02 | Identificación y clasificación de solicitudes         | Alta      | Distinguir respuesta pública de nota interna según solicitud y documentación.                                     | CP-OPS-01, 05, 06, 07, 08, 09, 21–23  | OPDEMO-13: INTERNA/GU1; OPDEMO-14: PUBLICA/GU2; OPDEMO-16: INTERNA/SIN_DOCUMENTACION. Simulación de inconsistencia deriva a revisión.             | Validado                          |
| RF-03 | Consulta de documentación en Confluence               | Alta      | Recuperar documentación pertinente para fundamentar la respuesta.                                                 | CP-OPS-01, 07, 08, 11, 18, 19         | Referencias GU1 y GU2 recuperadas en OPDEMO-13 y 14; OPDEMO-20 incorpora contenido actualizado.                                                   | Validado en escenarios evaluados  |
| RF-04 | Generación de primera respuesta funcional             | Alta      | Publicar orientación funcional cuando el cliente pueda ejecutar el procedimiento documentado.                     | CP-OPS-08, 19, 25, 37                 | OPDEMO-14 y 22: respuesta pública GU2; OPDEMO-28: respuesta pública y registro KPI.                                                               | Validado en escenarios evaluados  |
| RF-05 | Generación de notas internas para el analista         | Alta      | Generar nota de apoyo con referencia documental cuando se requiera intervención humana.                           | CP-OPS-07, 18, 24, 35                 | OPDEMO-13, 21 y 27: nota interna GU1; OPDEMO-21 confirma confidencialidad en portal.                                                              | Validado                          |
| RF-06 | Notificación de ausencia de documentación             | Alta      | Informar mediante nota interna cuando no exista documentación suficiente.                                         | CP-OPS-09                             | OPDEMO-16: SIN_DOCUMENTACION, sin referencia documental, revisión por analista.                                                                   | Validado                          |
| RF-07 | Derivación de atención al analista                    | Alta      | Mantener disponible el ticket que requiere intervención operativa, sin resolverlo automáticamente.                | CP-OPS-18, 24, 35, 36                 | OPDEMO-13 y 21 permanecen esperando ayuda; OPDEMO-27 recibe posteriormente respuesta pública del analista.                                        | Validado                          |
| RF-08 | Actualización de la base de conocimiento              | Media     | Incorporar o actualizar procedimientos en Confluence y recuperar cambios sin modificar la automatización.         | CP-OPS-11                             | OPDEMO-19 y 20: comparación antes/después del texto de control; historial V3/V4 y OPDEMO-22 tras restauración.                                    | Validado                          |
| RF-09 | Registro de respuestas y comentarios                  | Alta      | Registrar comentarios públicos e internos con visibilidad diferenciada.                                           | CP-OPS-07, 08, 12, 24, 25, 35–37      | OPDEMO-21 y 22: contraste Jira/portal; OPDEMO-27 y 28: acuse y respuesta pública, nota interna no visible al cliente.                             | Validado                          |
| RF-10 | Medición del tiempo de primera respuesta funcional    | Alta      | Registrar intervalo desde creación hasta primera respuesta funcional pública, excluyendo acuses y notas internas. | CP-OPS-13, 29–38                      | OPDEMO-27: analista, 7,30 min; OPDEMO-28: Rovo, 0,25 min; OPDEMO-29 excluido del conjunto mostrado. Dashboard y resumen Confluence consolidados.  | Validado con reservas             |

## 4. Resultado consolidado

| Indicador                                                     | Resultado     |
|---------------------------------------------------------------|---------------|
| RF definidos                                                  | 10            |
| RF con mecanismo implementado y evidencia de funcionamiento   | 10 (100 %)    |
| RF validados según criterio conservador                       | 9 (90 %)      |
| RF validados con reservas                                     | 1 (10 %)      |
| Umbral de referencia de la rúbrica                            | 90 %          |

Cálculo conservador: 9 / 10 × 100 = 90 %. El 100 % expresa presencia de mecanismos funcionales demostrados, no validación exhaustiva. En EA2 se registraban seis RF implementados preliminarmente, tres en desarrollo y uno pendiente. Esta matriz actualiza la evaluación DEMO sin modificar los RF originales.

El plan ampliado contiene 38 casos: 32 aprobados (84,21 %), cinco parciales (13,16 %) y uno pendiente (2,63 %). Este indicador es distinto del porcentaje de RF validados. Se documentaron siete incidencias corregidas y ningún caso con estado final fallido. No se identifican errores bloqueantes abiertos en los escenarios críticos demostrados; ello no garantiza ausencia de defectos en escenarios no probados.

## 5. Demostración del MVP

| Escenario demostrable                                                     | Evidencia histórica                           | RF                            |
|---------------------------------------------------------------------------|-----------------------------------------------|-------------------------------|
| Solicitud directa GU1, nota interna y respuesta posterior del analista    | OPDEMO-27                                     | RF-01, 02, 03, 05, 07, 09, 10 |
| Solicitud directa GU2 y respuesta pública                                 | OPDEMO-28                                     | RF-01, 02, 03, 04, 09, 10     |
| Solicitud sin documentación                                               | OPDEMO-16 (nota real previa a simulaciones)   | RF-02, 06, 07                 |
| Escalamiento y exclusión                                                  | ATDEMO-3 / OPDEMO-29                          | RF-01                         |
| Actualización documental                                                  | OPDEMO-19 y 20, historial Confluence          | RF-08                         |
| Monitoreo de resultados                                                   | Dashboard KPI-OPS y página CHG-OPE-KPI-0001   | RF-10                         |

Estos escenarios pueden utilizarse como guion de demostración en vivo o video. La matriz no certifica que se haya grabado un video ni ejecutado una nueva sesión.

## 6. Reservas y límites

- RF-10: CP-OPS-13, 30, 32, 33 y 34 mantienen validación parcial. Falta vincular evidencias individuales y evaluar concurrencia. La regla del analista no distingue semánticamente comentarios funcionales; la regla de Rovo utiliza el último comentario. La muestra de dos tickets arroja 3,775 minutos (3,78 redondeado), sin representatividad productiva.
- RF-03 y RF-04: la evaluación cuantitativa de pertinencia y calidad CP-OPS-14 permanece pendiente; existen detalles de formato y una referencia documental cuya pertinencia requiere contraste. Su validación funcional se limita a los escenarios favorables observados y no acredita RNF-04.
- Contingencia: las pruebas controladas cubren tres ramas, no todas las variantes de JSON inválido ni fallos del agente.
- Seguridad: las comprobaciones con cuentas DEMO no constituyen una auditoría integral.
- La implementación productiva permanece pendiente por permisos, aprobaciones y prioridades organizacionales. No se extrapolan los resultados al ambiente corporativo.
- Esta matriz no acredita cobertura de código ni una sesión independiente de aceptación por un cliente real; estos aspectos se documentan por separado.

## 7. Conclusión

Con la ponderación uniforme y el criterio operativo descritos, se alcanza el umbral del 90 % de RF validados en DEMO. Los diez RF cuentan con mecanismos implementados y evidencia favorable de funcionamiento, uno de ellos con reservas específicas. La conclusión se limita a las evidencias registradas y queda sujeta a la interpretación de la rúbrica por el evaluador. Se mantienen intactos los estados históricos del plan de pruebas.
