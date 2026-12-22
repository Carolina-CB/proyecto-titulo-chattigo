
# Configuración de la Mesa de Atención al Cliente

## 1. Identificación

- Nombre: Mesa de Atención al Cliente.
- Clave: ATDEMO.
- Plataforma: Jira Service Management.
- Ambiente: DEMO.
- Plantilla: Gestión de servicios de TI.
- Tipo de equipo: Atención al cliente.
- Tipo de gestión: Gestionado por la empresa.
- Fecha de implementación inicial: 21/12/2026.
- Fecha de implementación del escalamiento: 22/12/2026.

## 2. Objetivo

Implementar un segundo espacio de gestión de solicitudes que permita simular la recepción y el escalamiento de tickets desde otras áreas hacia la Mesa de Operaciones y Configuraciones (OPDEMO).

Esta configuración tiene como finalidad validar el cumplimiento del alcance definido para la solución de automatización de primeras respuestas funcionales, diferenciando las solicitudes directas de aquellas escaladas desde otras áreas.

## 3. Justificación técnica

La incorporación de una segunda mesa permite diferenciar las solicitudes ingresadas directamente en la Mesa de Operaciones de aquellas originadas en otras áreas de atención.

Esta separación facilita la validación del requerimiento funcional RF-01, correspondiente a la identificación de tickets automatizables, y contribuye a la evaluación del requerimiento no funcional RNF-02, relacionado con la fiabilidad de la solución.

La implementación del mecanismo de escalamiento permite reproducir un escenario operativo en el cual una solicitud requiere la intervención de un área especializada, sin que necesariamente deba ser procesada por el agente inteligente.

## 4. Componentes involucrados

- ATDEMO: Mesa de Atención al Cliente.
- OPDEMO: Mesa de Operaciones y Configuraciones.
- AUTO-AT-01-EscalamientoOperaciones: automatización de escalamiento.
- AUTO-OPS-01-PrimeraRespuesta: automatización principal.
- ROVO-OPS-PrimeraRespuesta: agente inteligente.
- Confluence: base de conocimiento documental.
- Jira Automation: mecanismo de integración y automatización entre espacios.
- Origen de la solicitud: campo personalizado de identificación.

## 5. Identificación del origen de las solicitudes

Se utiliza el campo personalizado Origen de la solicitud para diferenciar las solicitudes ingresadas directamente en OPDEMO de aquellas escaladas desde otras áreas.

| Valor     | Descripción                                       | Procesamiento mediante Rovo |
|-----------|---------------------------------------------------|-----------------------------|
| Directa   | Solicitud ingresada directamente en OPDEMO.       | Permitido                   |
| Escalada  | Solicitud proveniente de otra mesa de atención.   | Excluido                    |
| Sin valor | Solicitud sin origen identificado.                | Excluido                    |

La automatización principal evalúa este campo antes de ejecutar el agente Rovo.

## 6. Configuración del mecanismo de escalamiento

### Identificación de la automatización

- Nombre: AUTO-AT-01-EscalamientoOperaciones.
- Proyecto de origen: ATDEMO.
- Proyecto de destino: OPDEMO.
- Desencadenador: manual.
- Actor de ejecución: Automation for Jira.
- Grupo autorizado: jira-users-demo-chattigo.

### Componentes del flujo

1. Ejecución manual de la automatización desde el ticket original.
2. Creación de una nueva solicitud en OPDEMO.
3. Recuperación del resumen y descripción del ticket original.
4. Incorporación del identificador y enlace del ticket original.
5. Asignación del valor Escalada al campo Origen de la solicitud.
6. Asignación del tipo de solicitud.
7. Vinculación entre el ticket original y el ticket generado.
8. Incorporación de un comentario interno en el ticket original.

### Configuración del ticket generado

| Campo                     | Configuración                                                 |
|---------------------------|---------------------------------------------------------------|
| Proyecto de destino       | OPDEMO                                                        |
| Tipo de actividad         | [System] Service request                                      |
| Tipo de solicitud         | Solicitud de configuraciones                                  |
| Resumen                   | Recuperado desde el ticket original                           |
| Descripción               | Información del ticket original y referencias de trazabilidad |
| Origen de la solicitud    | Escalada                                                      |
| Tipo de vínculo           | relates to                                                    |
| Estado inicial observado  | Esperando por ayuda                                           |

### Configuración del comentario

La automatización incorpora un comentario interno en el ticket original para informar que la solicitud fue escalada hacia la Mesa de Operaciones y Configuraciones.

El comentario está configurado para incluir el identificador y enlace del ticket generado mediante Smart Values.

La visibilidad del comentario se encuentra restringida al uso interno.

## 7. Interacción con la automatización principal

La automatización AUTO-OPS-01-PrimeraRespuesta se configuró para permitir que otras automatizaciones y acciones de usuario desencadenen su ejecución.

Cuando se crea una solicitud escalada en OPDEMO, se ejecuta la automatización principal y se evalúa la condición asociada al campo Origen de la solicitud.

Si el valor corresponde a Escalada, la automatización finaliza antes de ejecutar Rovo.

Si el valor corresponde a Directa, la automatización continúa con el procesamiento y la generación de una respuesta pública o nota interna, según la clasificación documental obtenida.

Esta configuración permite mantener la separación entre las solicitudes incluidas y excluidas del alcance de la solución.

## 8. Validación funcional

### 8.1. Exclusión de solicitudes creadas en ATDEMO

#### Datos de entrada

- Ticket: ATDEMO-1.
- Resumen: Solicitud de creación de usuario supervisor.
- Mesa de origen: ATDEMO.
- Prioridad: Media.
- Estado inicial: Esperando por ayuda.

#### Resultado esperado

La creación del ticket en ATDEMO no debe provocar la ejecución de la automatización AUTO-OPS-01-PrimeraRespuesta ni la generación de respuestas públicas o notas internas por parte de la solución principal.

#### Resultado obtenido

- Creación exitosa del ticket.
- Ausencia de respuestas públicas automatizadas.
- Ausencia de notas internas automatizadas por la solución principal.
- Ausencia de ejecuciones de la automatización principal asociadas a la creación del ticket.

Estado: APROBADO.

### 8.2. Validación del mecanismo de escalamiento

#### Datos de entrada

- Ticket original: ATDEMO-1.
- Ticket generado: OPDEMO-11.
- Resumen: Solicitud de creación de usuario supervisor.
- Fecha: 22/12/2026.

#### Resultado obtenido

- Ejecución exitosa del flujo de escalamiento.
- Creación de la solicitud en OPDEMO.
- Recuperación de la información del ticket original.
- Asignación del origen Escalada.
- Vinculación entre ambos tickets.
- Incorporación de un comentario en el ticket original, según el registro de auditoría.

Estado: APROBADO para la creación y vinculación del ticket escalado.

### 8.3. Validación de exclusión de solicitudes escaladas

#### Datos de entrada

- Ticket original: ATDEMO-2.
- Ticket generado: OPDEMO-12.
- Resumen: Creación de campaña.
- Origen de la solicitud: Escalada.
- Fecha: 22/12/2026.

#### Resultado esperado

La solicitud escalada debe desencadenar la automatización principal, pero no debe superar la condición de inclusión ni ejecutar el agente Rovo.

#### Resultado obtenido

- Creación exitosa del ticket escalado.
- Vinculación entre ATDEMO-2 y OPDEMO-12.
- Ejecución de la automatización principal.
- Exclusión del ticket mediante la condición de origen.
- Ausencia de ejecución del agente Rovo.
- Ausencia de respuestas públicas y notas internas generadas por Rovo.
- Permanencia del ticket en estado Esperando por ayuda.

Estado: APROBADO.

### 8.4. Revalidación de solicitudes directas

Se realizaron pruebas adicionales para comprobar que la incorporación del criterio de exclusión no afectara el procesamiento de solicitudes directas.

| Ticket    | Origen  | Escenario                          | Resultado |
|-----------|---------|------------------------------------|-----------|
| OPDEMO-13 | Directa | Nota interna con documentación GU1 | Aprobado  |
| OPDEMO-14 | Directa | Respuesta pública al cliente GU2   | Aprobado  |

Ambas pruebas finalizaron exitosamente, verificando la continuidad del procesamiento mediante Rovo para las solicitudes incluidas en el alcance.

## 9. Evidencias

### Evidencias iniciales

- EV-FINAL-01: Configuración de la nueva mesa.
- EV-FINAL-02: Visualización de ambas mesas.
- EV-FINAL-04: Creación del ticket ATDEMO-1.
- EV-FINAL-06: Ausencia de procesamiento automático.
- EV-FINAL-07: Registro de auditoría.

### Evidencias complementarias

- Configuración del flujo AUTO-AT-01-EscalamientoOperaciones.
- Configuración del campo Origen de la solicitud.
- Configuración del desencadenador de la automatización principal.
- Registro de auditoría del escalamiento ATDEMO-1.
- Visualización del ticket OPDEMO-11.
- Registro de auditoría del escalamiento ATDEMO-2.
- Registro de auditoría de exclusión de OPDEMO-12.
- Visualización del ticket OPDEMO-12 sin comentarios generados por Rovo.
- Visualización de la nota interna del ticket OPDEMO-13.
- Registro de auditoría del ticket OPDEMO-13.
- Visualización de la respuesta pública del ticket OPDEMO-14.
- Registro de auditoría del ticket OPDEMO-14.

## 10. Estado de implementación

| Actividad                                                                     | Estado     |
|-------------------------------------------------------------------------------|------------|
| Creación de la Mesa de Atención al Cliente                                    | Completada |
| Configuración del mecanismo de escalamiento                                   | Completada |
| Identificación del origen de las solicitudes                                  | Completada |
| Actualización de las condiciones de ejecución de la automatización principal  | Completada |
| Validación de exclusión de tickets escalados                                  | Completada |
| Revalidación del procesamiento de solicitudes directas                        | Completada |
| Exportación de las configuraciones JSON                                       | Completada |
| Verificación de los valores dinámicos del comentario en el ticket original    | Pendiente  |

## 11. Artefactos técnicos

La configuración del mecanismo de escalamiento se encuentra respaldada mediante el siguiente archivo exportado desde Jira Automation:

`automatizaciones/automatizaciones_AUTO-AT-01-EscalamientoOperaciones.json`

La configuración actualizada de la automatización principal se encuentra respaldada en:

`automatizaciones/automatizaciones_AUTO-OP-01-PrimeraRespuesta.json`

Ambos archivos forman parte de los artefactos técnicos del proyecto y permiten mantener el control de versiones de las configuraciones implementadas.

## 12. Consideraciones de alcance

La implementación corresponde exclusivamente al ambiente DEMO y no implica modificaciones en el ambiente productivo de Chattigo.

La Mesa de Atención al Cliente y su mecanismo de escalamiento constituyen componentes complementarios destinados a validar los criterios de inclusión y exclusión de la solución principal.

El escalamiento es ejecutado mediante una automatización independiente iniciada manualmente por un usuario autorizado y no constituye una funcionalidad del agente Rovo.

Los resultados obtenidos permiten acreditar el comportamiento esperado de los criterios de inclusión y exclusión en los escenarios evaluados, aportando evidencia para los requerimientos RF-01 y RNF-02.

La validación integral de los requerimientos deberá considerar la totalidad de los criterios de aceptación establecidos para el proyecto.
