
# Historial de cambios

Este documento registra las funcionalidades incorporadas, modificaciones, correcciones técnicas y validaciones realizadas durante el desarrollo de la solución de automatización y apoyo de primeras respuestas funcionales en la Mesa de Operaciones de Jira en Chattigo.

## [En desarrollo]

### Pendiente

- Verificación de los valores dinámicos del comentario de escalamiento.
- Validación de solicitudes sin origen identificado.
- Prueba de regresión del escenario SIN_DOCUMENTACION.
- Pruebas controladas del bloque de contingencia.
- Validación de actualización de la base de conocimiento.
- Pruebas de seguridad y permisos.
- Evaluación cuantitativa de la calidad de las respuestas automatizadas.
- Implementación de indicadores de tiempos de primera respuesta funcional.
- Configuración del dashboard de seguimiento.
- Pruebas finales de integración.
- Consolidación de la versión 1.0.0-demo.
- Implementación en el entorno corporativo de Chattigo.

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
