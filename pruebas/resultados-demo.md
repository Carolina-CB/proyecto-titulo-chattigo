# Resultados de pruebas funcionales – Ambiente DEMO

## 1. Identificación

- Fecha de ejecución inicial: 29/11/2026.
- Ambiente: DEMO.
- Proyecto Jira: OPDEMO.
- Automatización: AUTO-OPS-01-PrimeraRespuesta.
- Agente: ROVO-OPS-PrimeraRespuesta.
- Versión de referencia: 0.1.0-demo.

## 2. Objetivo

Registrar los resultados obtenidos durante las pruebas funcionales y de integración de la solución de automatización y apoyo de primeras respuestas funcionales, identificando incidencias, acciones correctivas y validaciones pendientes.

## 3. Resumen de resultados

| ID        | Caso de prueba                            | Estado                |
|-----------|-------------------------------------------|-----------------------|
| CP-OPS-01 | Funcionamiento individual de Rovo         | APROBADO              |
| CP-OPS-02 | Identificación de tickets automatizables  | VALIDACIÓN PARCIAL    |
| CP-OPS-03 | Exclusión de tickets fuera del alcance    | PENDIENTE             |
| CP-OPS-04 | Integración entre Jira y Rovo             | APROBADO              |
| CP-OPS-05 | Interpretación de la respuesta JSON       | APROBADO              |
| CP-OPS-06 | Validación de clasificación documental    | APROBADO              |
| CP-OPS-07 | Nota interna con documentación            | APROBADO              |
| CP-OPS-08 | Generación de respuesta pública           | APROBADO              |
| CP-OPS-09 | Ausencia de documentación                 | APROBADO              |
| CP-OPS-10 | Ejecución del bloque de contingencia      | VALIDACIÓN PARCIAL    |
| CP-OPS-11 | Actualización de la base de conocimiento  | PENDIENTE             |
| CP-OPS-12 | Seguridad y permisos                      | PENDIENTE             |
| CP-OPS-13 | Medición de tiempos de respuesta          | PENDIENTE             |
| CP-OPS-14 | Calidad de las respuestas automatizadas   | PENDIENTE             |

## 4. Resultados detallados

### CP-OPS-01: Funcionamiento individual de Rovo

Resultado obtenido: el agente analizó las solicitudes de prueba, identificó la documentación relacionada y generó respuestas estructuradas de acuerdo con las instrucciones configuradas.

Estado: APROBADO.

### CP-OPS-04: Integración entre Jira y Rovo

Resultado obtenido: la creación de tickets en Jira permitió activar la automatización y ejecutar el agente Rovo. Las respuestas generadas fueron recuperadas mediante Jira Automation.

Estado: APROBADO.

### CP-OPS-05: Interpretación de la respuesta JSON

Resultado inicial: las variables de Jira Automation no recuperaban correctamente los atributos del objeto JSON.

Acción correctiva: reemplazo de la función jsonStringToObject() por la propiedad agentResponse.asObject.

Resultado final: recuperación correcta de los atributos correspondientes al tipo de respuesta, clasificación documental, contenido, documento y URL.

Estado: APROBADO.

Incidencia asociada: INC-OPS-001.

### CP-OPS-06: Validación de clasificación documental

Resultado inicial: la condición correspondiente a las notas internas no reconocía correctamente la clasificación GU1, provocando la ejecución del bloque de contingencia.

Acción correctiva: modificación de la expresión regular mediante la eliminación de caracteres de escape incorrectos.

Expresión regular definitiva:

`^(GU1|SIN_DOCUMENTACION|GU2)$`

Resultado final: ejecución correcta de los bloques correspondientes a los tres escenarios principales.

Estado: APROBADO.

Incidencia asociada: INC-OPS-002.

### CP-OPS-07: Nota interna con documentación

- Escenario: solicitud de configuración interna.
- Clasificación: GU1.
- Tipo de respuesta: INTERNA.
- Resultado obtenido: generación de una nota interna con información de apoyo para el analista y referencia a la documentación técnica relacionada.
- Ticket de prueba final: [Completar identificador].
- Evidencia: [Completar referencia a captura].
- Estado: APROBADO.

### CP-OPS-08: Generación de respuesta pública

- Escenario: consulta funcional que puede ser resuelta por el cliente mediante un procedimiento documentado.
- Clasificación: GU2.
- Tipo de respuesta: PUBLICA.
- Resultado obtenido: publicación de una respuesta funcional visible para el cliente.
- Ticket de prueba final: [Completar identificador].
- Evidencia: [Completar referencia a captura].
- Estado: APROBADO.

### CP-OPS-09: Ausencia de documentación

- Escenario: solicitud sin documentación técnica suficiente.
- Clasificación: SIN_DOCUMENTACION.
- Tipo de respuesta: INTERNA.
- Resultado obtenido: generación de una nota interna informando la ausencia de documentación y la necesidad de intervención de un analista.
- Ticket de prueba final: [Completar identificador].
- Evidencia: [Completar referencia a captura].
- Estado: APROBADO.

### CP-OPS-10: Ejecución del bloque de contingencia

Resultado obtenido: durante las pruebas iniciales, la automatización ejecutó el bloque de contingencia cuando la condición de clasificación documental no fue satisfecha.

Se observó la generación de una nota interna solicitando revisión manual.

Estado: VALIDACIÓN PARCIAL.

Queda pendiente la ejecución de pruebas controladas con diferentes respuestas inválidas o incompletas.

## 5. Registro de incidencias

| Identificador | Problema                                      | Acción correctiva                                | Estado    |
|---------------|-----------------------------------------------|--------------------------------------------------|-----------|
| INC-OPS-001   | Extracción incorrecta de atributos JSON.      | Utilización de agentResponse.asObject.           | Corregido |
| INC-OPS-002   | Evaluación incorrecta de la expresión regular.| Eliminación de caracteres de escape incorrectos. | Corregido |

El detalle de las incidencias se encuentra disponible en el archivo documentacion/registro-incidencias.md.

## 6. Indicadores de ejecución

- Casos de prueba definidos: 14.
- Casos aprobados: 7.
- Casos con validación parcial: 2.
- Casos pendientes: 5.
- Casos con estado final fallido: 0.
- Incidencias técnicas identificadas: 2.
- Incidencias técnicas corregidas: 2.
- Escenarios funcionales principales validados: 3 de 3.

El porcentaje de casos aprobados corresponde al 50 % del plan de pruebas definido.

La totalidad de los tres escenarios funcionales principales fue validada satisfactoriamente. Este resultado no representa el porcentaje de avance de la implementación corporativa ni el cumplimiento total de los requerimientos.

## 7. Registro de evidencias

| Código     | Descripción                                              |
|------------|----------------------------------------------------------|
| EV-DEMO-01 | Configuración del espacio y documentación en Confluence. |
| EV-DEMO-02 | Configuración del agente Rovo.                           |
| EV-DEMO-03 | Configuración del flujo de Jira Automation.              |
| EV-DEMO-04 | Registro de auditoría de la incidencia INC-OPS-001.      |
| EV-DEMO-05 | Recuperación correcta de los atributos JSON.             |
| EV-DEMO-06 | Registro de auditoría de la incidencia INC-OPS-002.      |
| EV-DEMO-07 | Nota interna con documentación GU1.                      |
| EV-DEMO-08 | Respuesta pública GU2.                                   |
| EV-DEMO-09 | Nota interna por ausencia de documentación.              |
| EV-DEMO-10 | Registro de ejecución del bloque de contingencia.        |

Los códigos corresponden a la nomenclatura propuesta para organizar las evidencias. Se deberán asociar a las capturas efectivamente disponibles.

## 8. Validaciones pendientes

- Verificación completa de los criterios de inclusión y exclusión de tickets.
- Pruebas controladas del bloque de contingencia.
- Validación de actualización de la base de conocimiento.
- Validación exhaustiva de seguridad y permisos.
- Evaluación cuantitativa de la calidad de las respuestas.
- Medición del tiempo promedio de primera respuesta funcional.
- Ejecución de pruebas en el ambiente corporativo.

## 9. Conclusión

Las pruebas realizadas en el ambiente DEMO permitieron validar la viabilidad funcional de la arquitectura propuesta y la integración entre Jira, Confluence y Rovo.

Durante la implementación se identificaron dos incidencias técnicas relacionadas con el procesamiento de respuestas estructuradas y la evaluación de condiciones. Ambas fueron corregidas y posteriormente se verificó el funcionamiento de los tres escenarios principales.

Los resultados constituyen una evidencia preliminar del funcionamiento de la solución y establecen una línea base para las siguientes etapas de implementación, validación y mejora continua.

## 10. Trazabilidad

Los resultados fueron documentados retrospectivamente en el repositorio Git, utilizando las pruebas ejecutadas y los registros de auditoría disponibles durante la implementación DEMO.

El control de versiones permitirá registrar nuevas pruebas, correcciones y modificaciones de manera progresiva durante las siguientes etapas del proyecto.