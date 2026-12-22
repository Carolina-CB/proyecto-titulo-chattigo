# Historial de cambios

## [0.1.0-demo] – 2026-11-29

## [En desarrollo] - Entrega final

### Incorporado

- Creación de la Mesa de Atención al Cliente (ATDEMO) en el ambiente DEMO.
- Configuración de un segundo espacio para pruebas de escalamiento.
- Creación del ticket de prueba ATDEMO-1.
- Validación inicial de la exclusión de solicitudes creadas fuera de OPDEMO.
- Documentación técnica de la nueva Mesa de Atención.

### Pendiente

- Configuración del mecanismo de escalamiento.
- Identificación del origen de las solicitudes.
- Validación de exclusión de tickets escalados.
- Implementación de indicadores de tiempos de respuesta.
- Configuración del dashboard de seguimiento.
- Pruebas finales de integración.
- Consolidación de la versión v1.0.0-demo.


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

### Validación

- Pruebas funcionales exitosas de los tres escenarios principales en ambiente DEMO.

### Pendiente

- Validación completa de criterios de inclusión y exclusión.
- Pruebas de seguridad y permisos.
- Medición de tiempos de primera respuesta funcional.
- Implementación en el entorno corporativo de Chattigo.