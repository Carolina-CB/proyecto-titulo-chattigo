# Automatización de primeras respuestas funcionales – Chattigo

## Descripción del proyecto

Implementación de una solución inteligente para la automatización y apoyo de primeras respuestas funcionales en la Mesa de Operaciones de Jira en Chattigo.

## Objetivo

Reducir el tiempo promedio de primera respuesta funcional a un máximo de 30 minutos mediante la integración y configuración de Jira, Confluence y Rovo.

El proyecto contempla un periodo de 12 semanas. La meta se evaluará mediante el tiempo transcurrido entre la creación de una solicitud directa y su primera respuesta funcional pública, ya sea de Rovo o de un analista.

## Alcance funcional

- Se incluyen exclusivamente solicitudes de origen Directa en OPDEMO.
- Se excluyen solicitudes escaladas desde otras mesas y solicitudes sin origen identificado.
- Rovo analiza la solicitud y consulta Confluence; no ejecuta configuraciones, resuelve, cierra, escala ni realiza seguimiento de tickets.
- Las solicitudes que requieren intervención humana permanecen pendientes de atención.

## Tecnologías utilizadas

- Jira Service Management.
- Jira Automation.
- Confluence Cloud.
- Atlassian Rovo.
- Git.

## Alcance del repositorio

Este repositorio contiene los artefactos técnicos, configuraciones exportables, instrucciones del agente, documentación, casos de prueba y registros de modificaciones asociados al proyecto.

## Arquitectura y funcionamiento

Jira Service Management recibe las solicitudes; Jira Automation orquesta los flujos; Rovo analiza el contenido y consulta la base de conocimiento de Confluence. Las reglas interpretan la respuesta JSON y controlan la visibilidad de los comentarios. Los campos personalizados de Jira conservan la medición funcional. El componente de monitoreo utiliza un filtro guardado y un Dashboard de Jira para consultar los registros, complementados por un resumen ejecutivo publicado en Confluence.

| Clasificación             | Comportamiento de Rovo                                                                                            |
|---------------------------|-------------------------------------------------------------------------------------------------------------------|
| GU2                       | Respuesta pública cuando el procedimiento puede ser realizado por el cliente y existe documentación suficiente.   |
| GU1                       | Nota interna con orientación y referencia documental para el analista.                                            |
| SIN_DOCUMENTACION         | Nota interna solicitando revisión humana, sin inventar procedimientos.                                            |
| Resultado inconsistente   | Nota interna de contingencia cuando no se cumplen las condiciones de las ramas anteriores.                        |

## Automatizaciones

| Regla                                 | Responsabilidad                                                                   | Estado DEMO                       |
|---------------------------------------|-----------------------------------------------------------------------------------|-----------------------------------|
| AUTO-OPS-01-PrimeraRespuesta          | Clasificación, respuesta pública o nota interna y registro del KPI de Rovo.       | Habilitada                        |
| AUTO-OPS-02-RegistroKPIAnalista       | Registro del primer comentario público elegible de un analista.                   | Habilitada                        |
| AUTO-OPS-03-AcuseRecibo               | Confirmación pública de recepción de solicitudes directas, sin registrar el KPI.  | Habilitada                        |
| AUTO-AT-01-EscalamientoOperaciones    | Simulación manual de escalamiento desde ATDEMO hacia OPDEMO.                      | Habilitada                        |
| TEST-OPS-01-Contingencia              | Pruebas controladas con JSON simulado y notas exclusivamente internas.            | Deshabilitada tras las pruebas    |
| TEST-OPS-02-ValidacionKPI             | Validación aislada y corrección del KPI en OPDEMO-26.                             | Deshabilitada tras las pruebas    |

Se documentan seis automatizaciones: cuatro operativas DEMO y dos temporales deshabilitadas. La exportación de la segunda regla de prueba se encuentra en [su JSON](automatizaciones/automatizaciones_TEST-OPS-02-ValidacionKPI.json).

La automatización de contingencia no acredita recuperación ante una caída real del agente.

## KPI de primera respuesta funcional

Campos personalizados:

- Primera respuesta funcional registrada (Sí/No).
- Fecha de primera respuesta funcional.
- Responsable de primera respuesta funcional (Rovo o Analista de Operaciones).
- Tiempo de primera respuesta funcional (minutos).

El tiempo se calcula como la diferencia en segundos entre la creación del ticket y la primera respuesta funcional pública, dividida por 60. Se busca registrar una sola medición por solicitud directa. Las notas internas, los acuses de recibo, los comentarios del cliente y las solicitudes escaladas no forman parte del indicador. El SLA nativo de Jira puede detenerse con el acuse de recibo, por lo que no sustituye este KPI.

## Monitoreo de indicadores

El 25/12/2026 se consolidó el monitoreo DEMO mediante los siguientes componentes:

- Filtro guardado: `KPI-OPS-01 - Primeras respuestas funcionales DEMO`, para solicitudes directas con primera respuesta funcional registrada.
- Dashboard: `KPI-OPS - Dashboard de primeras respuestas funcionales DEMO`, con tabla de resultados y gráfico de distribución por responsable.
- Carpeta de Confluence: `CHG-OPE-KPI - Monitoreo de indicadores`.
- Página publicada: `CHG-OPE-KPI-0001 - Resumen ejecutivo de indicadores DEMO`, con resultados, metodología y gráfico comparativo respecto de la meta.
- Navegación verificada desde Confluence al Dashboard y desde el acceso rápido del espacio de Operaciones en Jira hacia Confluence.

El Dashboard consulta los registros de Jira. El resumen ejecutivo de Confluence se actualiza manualmente, dado que los gadgets evaluados no permitieron calcular directamente el promedio del campo numérico personalizado. No se instalaron complementos adicionales. La documentación KPI tiene finalidad de monitoreo y no debe emplearse como fuente de procedimientos GU1 o GU2; su exclusión técnica del conocimiento de Rovo no se ha verificado.

Consultar [monitoreo-indicadores.md](documentacion/monitoreo-indicadores.md) y [estructura-base-conocimiento.md](confluence/estructura-base-conocimiento.md) para conocer la configuración y las limitaciones.

## Estructura del repositorio

Principales rutas documentadas (no constituye un inventario exhaustivo):

| Ruta                                      | Contenido                                                                                                                     |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| [automatizaciones/](automatizaciones/)    | Exportaciones JSON, configuración de flujos y Smart Values.                                                                   |
| [confluence/](confluence/)                | Estructura y convenciones de la base de conocimiento.                                                                         |
| [rovo/](rovo/)                            | Configuración, instrucciones y formato de respuesta del agente.                                                               |
| [documentacion/](documentacion/)          | Configuración complementaria, registro de incidencias y [monitoreo de indicadores](documentacion/monitoreo-indicadores.md).   |
| [pruebas/](pruebas/)                      | Plan de pruebas, resultados DEMO y documentación complementaria de validación.                                                |
| [CHANGELOG.md](CHANGELOG.md)              | Historial de cambios.                                                                                                         |

Para revisar la solución, consultar [configuracion-flujo.md](automatizaciones/configuracion-flujo.md), [smart-values.md](automatizaciones/smart-values.md), [casos-prueba.md](pruebas/casos-prueba.md), [resultados-demo.md](pruebas/resultados-demo.md) y [registro-incidencias.md](documentacion/registro-incidencias.md).

## Resultados de validación DEMO

Corte documental: 25/12/2026. Los estados del plan corresponden a las pruebas consolidadas al 24/12/2026 y se mantienen sin cambios tras configurar el monitoreo.

| Estado                | Casos | Porcentaje    |
|-----------------------|-------|---------------|
| Aprobado              | 32    | 84,21 %       |
| Validación parcial    | 5     | 13,16 %       |
| Pendiente             | 1     | 2,63 %        |
| Fallido               | 0     | 0 %           |
| Total                 | 38    | 100 %         |

Se registraron siete incidencias técnicas, todas corregidas en DEMO según los resultados documentados. La séptima corresponde al valor negativo de OPDEMO-26, corregido de −0,633 a +0,633 minutos en una prueba aislada excluida del promedio integrado. El porcentaje de aprobación corresponde al plan documentado, no a ejecuciones independientes ni al avance productivo.

| Ticket    | Responsable               | Tiempo funcional  |
|-----------|---------------------------|-------------------|
| OPDEMO-27 | Analista de Operaciones   | 7,30 min          |
| OPDEMO-28 | Rovo                      | 0,25 min          |
| OPDEMO-29 | No aplica (escalada)      | No aplica         |

Promedio preliminar de las dos solicitudes válidas: **3,775 minutos (3,78 redondeado)**. El resultado está por debajo de la meta de 30 minutos para esta muestra, pero no acredita el cumplimiento definitivo del objetivo. CP-OPS-13 permanece en validación parcial; CP-OPS-30, 32, 33 y 34 requieren consolidar evidencia específica. CP-OPS-14 (evaluación cuantitativa de calidad) permanece pendiente.

### Resumen de indicadores de la muestra integrada

| Indicador                                                 | Resultado         |
|-----------------------------------------------------------|-------------------|
| Solicitudes directas medidas                              | 2                 |
| Meta promedio                                             | ≤ 30 min          |
| Promedio general                                          | 3,78 min          |
| Respuestas funcionales de Rovo                            | 1 de 2 (50 %)     |
| Respuestas funcionales del analista                       | 1 de 2 (50 %)     |
| Solicitudes medidas dentro de la referencia de 30 minutos | 2 de 2 (100 %)    |

Los porcentajes se limitan a esta muestra controlada y no representan tasas de automatización o cumplimiento productivo. La solicitud escalada OPDEMO-29 se excluye del cálculo. Las solicitudes sin respuesta funcional registrada no se contabilizan como tiempos cero.

## Validación documental complementaria

La revisión retrospectiva de las evidencias del ambiente DEMO complementa el plan de pruebas sin modificar sus 38 casos ni sus estados históricos.

| Documento                                                                                 | Resultado y alcance                                                                                                                                                       |
|-------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Matriz de trazabilidad de RF](pruebas/matriz-trazabilidad-rf.md)                         | 10 de 10 RF con mecanismos implementados y evidencia favorable; 9 de 10 (90 %) validados según el criterio conservador. RF-10 mantiene reservas.                          |
| [Cobertura de lógica de negocio](pruebas/cobertura-logica-negocio.md)                     | 17 de 24 escenarios cubiertos (70,83 %), cuatro parciales y tres pendientes. Incluye pruebas aisladas de las tres ramas principales de decisión y pruebas de integración. |
| [Sesión de pruebas con usuario final simulado](pruebas/sesion-pruebas-usuario-final.md)   | Cinco casos específicos aprobados de cinco evaluados con el perfil cliente Carolina Demo (CP-OPS-24 a CP-OPS-28), consolidados en CP-OPS-12.                              |

No se identificaron errores bloqueantes abiertos en los escenarios críticos demostrados. Esto no garantiza ausencia de defectos en escenarios no evaluados. La cobertura funcional de lógica de negocio es una metodología alternativa para la solución low-code, no cobertura de código fuente ni una medición exclusivamente unitaria. La sesión con Carolina Demo no constituye una aceptación por un cliente real. La equivalencia de ambas evidencias con los requisitos de la rúbrica queda sujeta al criterio docente.

Los porcentajes de RF, cobertura lógica, aprobación de casos y sesión simulada tienen denominadores distintos y no deben combinarse. No se incorporaron nuevas funcionalidades ni se ejecutaron nuevas pruebas para esta revisión documental.

## Ambientes

- DEMO: ambiente independiente destinado a pruebas de concepto y validación funcional.
- Corporativo: ambiente destinado a la implementación definitiva en Chattigo.

La implementación corporativa permanece pendiente por permisos, aprobaciones y prioridades organizacionales. No se dispone de una medición de impacto productivo.

## Limitaciones y próximos pasos

- Ampliar la muestra de solicitudes para evaluar el KPI de forma representativa; el reporte DEMO ya fue consolidado.
- Cotejar la expresión JQL exacta del filtro guardado y mantener actualizado manualmente el resumen de Confluence.
- Validar la calidad de las respuestas frente a la documentación (meta de al menos 90 %).
- Consolidar las pruebas de exclusión de notas internas, comentarios de clientes, sobrescritura y comentarios de analistas en solicitudes escaladas.
- Evaluar concurrencia de comentarios: la rama pública de Rovo utiliza `issue.comments.last.created` después de actualizar los datos del ticket, lo que puede identificar otro comentario si existen ejecuciones simultáneas.
- La regla del analista identifica comentarios públicos por condiciones de origen, autor y registro previo; no verifica semánticamente su contenido funcional.
- Ampliar las pruebas de seguridad, contingencia y permisos antes de la implementación corporativa.

## Seguridad

El repositorio está destinado a conservar artefactos DEMO sin credenciales, tokens, datos personales de clientes ni documentación corporativa confidencial. Las exportaciones revisadas de las tres reglas de Operaciones no muestran credenciales explícitas, pero contienen identificadores internos del ambiente. Antes de publicar o actualizar el repositorio para auditoría institucional, revisar los JSON, documentos, capturas y el historial Git para evitar exposición de información personal o corporativa. No se ha realizado una auditoría exhaustiva de todo el repositorio.

Las pruebas de seguridad DEMO respaldan la separación de comentarios públicos e internos y los controles de acceso en los escenarios evaluados; no constituyen una auditoría integral.

## Control de versiones

Se utiliza Git y la convención Conventional Commits para mantener la trazabilidad de las modificaciones.

Versión de cierre DEMO: `v1.0.0-demo`, etiquetada y publicada en el repositorio remoto sobre el commit `9c6f05a`, según la evidencia de Git del 25/12/2026. Esta versión identifica el cierre del alcance DEMO documentado, no una liberación productiva ni la aprobación de todas las pruebas. La documentación complementaria es posterior a dicha etiqueta y no modifica la implementación ni desplaza la etiqueta existente.

El control de versiones mediante Git se inicia con el registro de la configuración existente del ambiente DEMO. Las actividades anteriores se documentan mediante registros de auditoría y evidencias de implementación.

Los cambios se documentan en [CHANGELOG.md](CHANGELOG.md). Las configuraciones exportadas deben revisarse y adaptarse al ambiente de destino antes de su importación; no constituyen un instalador autónomo.
