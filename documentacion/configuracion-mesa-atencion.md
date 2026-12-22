
# Configuración de la Mesa de Atención al Cliente

## 1. Identificación

- Nombre: Mesa de Atención al Cliente.
- Clave: ATDEMO.
- Plataforma: Jira Service Management.
- Ambiente: DEMO.
- Plantilla: Gestión de servicios de TI.
- Tipo de equipo: Atención al cliente.
- Tipo de gestión: Gestionado por la empresa.
- Fecha de implementación: 21/12/2026.

## 2. Objetivo

Implementar un segundo espacio de gestión de solicitudes que permita simular la recepción y el escalamiento de tickets desde otras áreas hacia la Mesa de Operaciones y Configuraciones (OPDEMO).

Esta configuración tiene como finalidad validar el cumplimiento del alcance definido para la solución de automatización de primeras respuestas funcionales.

## 3. Justificación técnica

La incorporación de una segunda mesa permite diferenciar las solicitudes ingresadas directamente en la Mesa de Operaciones de aquellas originadas en otras áreas de atención.

Esta separación facilita la validación del requerimiento funcional RF-01, correspondiente a la identificación de tickets automatizables, y contribuye a la evaluación del requerimiento no funcional RNF-02, relacionado con la fiabilidad de la solución.

## 4. Componentes involucrados

- ATDEMO: Mesa de Atención al Cliente.
- OPDEMO: Mesa de Operaciones y Configuraciones.
- AUTO-OPS-01-PrimeraRespuesta: automatización principal.
- ROVO-OPS-PrimeraRespuesta: agente inteligente.
- Confluence: base de conocimiento documental.

## 5. Validación funcional inicial

### Datos de entrada

- Ticket: ATDEMO-1.
- Resumen: Solicitud de creación de usuario supervisor.
- Mesa de origen: ATDEMO.
- Prioridad: Media.
- Estado inicial: Esperando por ayuda.

### Resultado esperado

La creación del ticket en ATDEMO no debe provocar la ejecución de la automatización AUTO-OPS-01-PrimeraRespuesta ni la generación de respuestas públicas o notas internas por parte de la solución implementada.

### Resultado obtenido

- Creación exitosa del ticket.
- Ausencia de respuestas públicas automatizadas.
- Ausencia de notas internas automatizadas.
- Ausencia de nuevas ejecuciones de la automatización principal asociadas a la creación del ticket.

### Estado

Prueba funcional aprobada en ambiente DEMO.

## 6. Evidencias

- EV-FINAL-01: Configuración de la nueva mesa.
- EV-FINAL-02: Visualización de ambas mesas.
- EV-FINAL-04: Creación del ticket ATDEMO-1.
- EV-FINAL-06: Ausencia de procesamiento automático.
- EV-FINAL-07: Registro de auditoría.

## 7. Actividades pendientes

- Configurar el mecanismo de escalamiento hacia OPDEMO.
- Implementar la identificación del origen de las solicitudes.
- Actualizar las condiciones de ejecución de la automatización principal.
- Validar la exclusión de tickets escalados.
- Revalidar el procesamiento de solicitudes directas.

## 8. Consideraciones de alcance

La implementación corresponde exclusivamente al ambiente DEMO y no implica modificaciones en el ambiente productivo de Chattigo.

La validación inicial acredita la exclusión de solicitudes creadas en ATDEMO, pero no constituye todavía una validación completa de la exclusión de tickets escalados hacia OPDEMO.
