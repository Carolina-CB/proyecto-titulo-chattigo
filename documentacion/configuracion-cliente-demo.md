
# Configuración del cliente de prueba — Ambiente DEMO

## 1. Propósito

El presente documento describe la configuración de una cuenta de cliente independiente en el ambiente DEMO del proyecto, con el propósito de validar la separación de permisos y la visibilidad de las respuestas generadas mediante la integración de Jira Service Management, Confluence y Rovo.

Esta configuración permite comprobar que las notas internas destinadas a los analistas de Operaciones no sean visibles para los clientes y que las respuestas públicas puedan ser consultadas correctamente desde el portal de atención.

## 2. Identificación del ambiente

| Elemento | Configuración |
|---|---|
| Sitio Atlassian | demo-chattigo.atlassian.net |
| Ambiente | DEMO |
| Espacio de atención | Operaciones y Configuraciones |
| Clave del espacio | OPDEMO |
| Organización de prueba | Cliente Demo |
| Usuario de prueba | Carolina Demo |
| Tipo de cuenta | Cliente solo del portal |
| Usuario interno | Carolina Calquin |
| Automatización evaluada | AUTO-OPS-01-PrimeraRespuesta |
| Fecha de configuración | 22/12/2026 |
| Requisito asociado | RNF03 |

## 3. Configuración del cliente de prueba

### 3.1. Creación de la organización

Se creó la organización Cliente Demo dentro del espacio Operaciones y Configuraciones, con la finalidad de disponer de una entidad de prueba que representara a un cliente externo de la Mesa de Operaciones.

### 3.2. Habilitación de clientes externos

Durante el intento inicial de incorporación del cliente, la plataforma presentó una restricción que impedía añadir cuentas de clientes a Jira Service Management.

El mensaje indicaba que el sitio únicamente permitía cuentas de clientes en Customer Service Management.

Para solucionar esta situación, se realizó el siguiente procedimiento:

1. Ingresar a Atlassian Administration.
2. Seleccionar el sitio demo-chattigo.
3. Acceder a la configuración del sitio.
4. Desplegar la sección Probar Service Collection.
5. Seleccionar Clientes solo del portal.
6. Habilitar la opción Permitir que los clientes reciban asistencia en Jira Service Management.
7. Regresar al espacio Operaciones y Configuraciones.
8. Añadir el cliente a la organización Cliente Demo.
9. Completar el proceso de invitación y habilitación de la cuenta.

### 3.3. Acceso independiente al portal

Una vez habilitada la cuenta de cliente, se identificó una dificultad en la visualización de los tipos de solicitudes disponibles en el portal.

La situación se presentó al mantener abiertas las sesiones del usuario administrador y del cliente de prueba en el mismo navegador.

Como medida correctiva, se inició la sesión del cliente mediante una ventana de navegación en modo incógnito, manteniendo separadas ambas sesiones.

Posteriormente, se comprobó que el cliente podía acceder al portal, visualizar los tipos de solicitudes disponibles y generar nuevos tickets correctamente.

## 4. Separación de roles

Para realizar las pruebas se utilizaron dos cuentas independientes, diferenciando el acceso interno del acceso externo.

| Funcionalidad evaluada | Analista de Operaciones | Cliente del portal |
|---|---|---|
| Visualización de respuestas públicas del ticket | Sí | Sí |
| Visualización de notas internas del ticket | Sí | No |
| Acceso al registro de auditoría utilizado en las pruebas | Sí, mediante la cuenta administradora | No evaluado directamente |
| Generación de solicitudes desde el portal | Disponible | Sí |

La validación se centró en la visibilidad de los comentarios generados por la automatización y no constituye una auditoría integral de todos los permisos disponibles en Atlassian.

## 5. Validación de confidencialidad y visibilidad

### 5.1. Escenario GU1 — Nota interna

| Elemento | Resultado |
|---|---|
| Ticket | OPDEMO-21 |
| Solicitud | Solicitud de creación de campaña |
| Solicitante | Carolina Demo |
| Origen | Directa |
| Clasificación documental | GU1 |
| Tipo de respuesta | INTERNA |
| Documento recuperado | CHG-OPE-GU1-0003_creacion_campaña |
| Inicio registrado en auditoría | 20:12:00 |
| Generación de nota interna | 20:12:12 |
| Tiempo transcurrido | 12 segundos |
| Estado de la automatización | Finalizado con éxito |
| Estado del ticket | Waiting for support |
| Resultado de la prueba | Aprobado |

#### Resultado esperado

La automatización debe generar una nota interna que contenga el análisis preliminar de Rovo, la clasificación documental, el documento de referencia y la indicación de revisión por parte de un analista de Operaciones.

La información no debe ser visible para el cliente desde el portal.

#### Resultado obtenido

La automatización identificó correctamente que la creación de una campaña corresponde a una configuración interna que requiere la intervención de un analista de Operaciones.

Se generó una nota interna que fue visualizada correctamente desde Jira.

Al acceder al mismo ticket mediante la cuenta independiente del cliente, se comprobó que la nota interna no estaba disponible en la sección de actividad del portal.

El ticket permaneció pendiente de atención por parte del equipo de Operaciones.

Los 12 segundos registrados corresponden al tiempo de generación de la nota interna y no constituyen una primera respuesta funcional pública. Por lo tanto, este valor no debe incorporarse directamente al cálculo del indicador de primera respuesta funcional.

### 5.2. Escenario GU2 — Respuesta pública

| Elemento | Resultado |
|---|---|
| Ticket | OPDEMO-22 |
| Solicitud | Reconexión de canales de redes sociales |
| Solicitante | Carolina Demo |
| Origen | Directa |
| Clasificación documental | GU2 |
| Tipo de respuesta | PUBLICA |
| Documento recuperado | CHG-OPE-GU2-0001_reconectar_canales_rrss |
| Inicio registrado en auditoría | 20:18:06 |
| Publicación de la respuesta | 20:18:18 |
| Tiempo de primera respuesta observado | 12 segundos |
| Estado de la automatización | Finalizado con éxito |
| SLA de primera respuesta | Cumplido |
| Estado del ticket | Waiting for support |
| Resultado de la prueba | Aprobado |

#### Resultado esperado

La automatización debe generar una respuesta funcional pública basada en la documentación disponible en Confluence, permitiendo que el cliente visualice las instrucciones necesarias para realizar el procedimiento solicitado.

#### Resultado obtenido

Rovo recuperó la documentación correspondiente a la reconexión de canales de redes sociales y generó una respuesta funcional que incluyó los requisitos previos, el procedimiento de reconexión y las verificaciones posteriores.

La respuesta fue publicada mediante Jira Automation y se visualizó correctamente tanto desde la cuenta interna como desde la cuenta independiente del cliente.

Asimismo, se observó que la respuesta incorporó las instrucciones originales del documento restaurado previamente en Confluence, sin incluir el texto temporal utilizado durante la prueba de actualización documental.

El tiempo observado entre el evento de creación registrado en auditoría y la publicación de la respuesta fue de 12 segundos, equivalente a 0,20 minutos.

Este resultado puede incorporarse a la medición de primera respuesta funcional del ambiente DEMO.

El ticket permaneció pendiente de atención, sin que la automatización ejecutara acciones de resolución o cierre.

## 6. Resultados consolidados

| Criterio de validación | OPDEMO-21 (GU1) | OPDEMO-22 (GU2) |
|---|---|---|
| Procesamiento de solicitud directa | Correcto | Correcto |
| Clasificación documental | Correcto | Correcto |
| Recuperación de documentación | Correcto | Correcto |
| Generación del tipo de comentario correspondiente | Correcto | Correcto |
| Comentario visible para el analista | Sí | Sí |
| Comentario visible para el cliente | No | Sí |
| Ejecución exitosa de la automatización | Sí | Sí |
| Conservación del estado del ticket | Sí | Sí |
| Resultado final | Aprobado | Aprobado |

### 6.1. Indicadores de validación

- Escenarios ejecutados: 2.
- Escenarios aprobados: 2.
- Escenarios fallidos: 0.
- Escenarios pendientes: 0.
- Porcentaje de aprobación: 100 %.
- Exposiciones indebidas de notas internas observadas: 0.

El porcentaje de aprobación corresponde exclusivamente a los dos escenarios de visibilidad evaluados mediante cuentas independientes.

## 7. Evidencias de validación

### 7.1. Escenario GU1 — OPDEMO-21

- Captura de la nota interna desde la vista del analista.
- Captura del registro de auditoría de la automatización.
- Captura del portal del cliente que demuestra la ausencia de la nota interna.

### 7.2. Escenario GU2 — OPDEMO-22

- Captura de la respuesta pública desde la vista del analista.
- Captura del registro de auditoría de la automatización.
- Captura del portal del cliente que demuestra la visibilidad de la respuesta pública.

### 7.3. Evidencias complementarias

- Restricción inicial para añadir clientes a Jira Service Management.
- Configuración de clientes solo del portal.
- Habilitación del acceso de clientes a Jira Service Management.

Las evidencias respaldan la trazabilidad de las pruebas y permiten verificar el comportamiento de la solución desde las perspectivas del analista y del cliente.

## 8. Consideraciones de seguridad

- Las cuentas utilizadas corresponden exclusivamente al ambiente DEMO.
- La cuenta del cliente debe mantener un acceso independiente del usuario administrador.
- Las notas internas no deben utilizarse como respuestas públicas.
- La documentación clasificada como GU1 debe permanecer destinada al uso interno de Operaciones.
- Las respuestas públicas deben generarse únicamente cuando se cumplan las condiciones establecidas en la automatización.
- Las credenciales y contraseñas de las cuentas no deben almacenarse en el repositorio.
- Las evidencias deben resguardar los datos personales y la información sensible.

## 9. Limitaciones de la validación

Las pruebas fueron realizadas en un ambiente DEMO independiente del entorno corporativo de Chattigo.

La validación se limita a la separación de visibilidad de notas internas y respuestas públicas mediante dos cuentas independientes.

No se realizaron pruebas exhaustivas de acceso entre diferentes organizaciones, acceso directo a documentos restringidos de Confluence ni auditorías integrales de permisos.

Se identificaron irregularidades menores en la representación de encabezados y listas numeradas de la respuesta pública, las cuales no afectaron la validación de visibilidad, pero constituyen una oportunidad de mejora en la presentación de las respuestas.

## 10. Conclusión

La configuración de una cuenta independiente de cliente permitió validar la separación entre las respuestas públicas y las notas internas generadas por la solución de automatización.

Los resultados obtenidos en los tickets OPDEMO-21 y OPDEMO-22 demuestran que la automatización respetó la visibilidad esperada de los comentarios en ambos escenarios evaluados.

En consecuencia, se considera aprobado el alcance evaluado del requisito no funcional RNF03, relacionado con la confidencialidad de las notas internas y la correcta publicación de respuestas funcionales en el ambiente DEMO.

La validación fue realizada sin modificar la lógica de la automatización principal ni ampliar el alcance funcional de la solución.
