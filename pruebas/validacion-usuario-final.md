# Registro de sesión de pruebas con usuario final simulado — Ambiente DEMO

## 1. Identificación

| Elemento              | Descripción                                                                                               |
|-----------------------|-----------------------------------------------------------------------------------------------------------|
| Proyecto              | Automatización y apoyo de primeras respuestas funcionales en la Mesa de Operaciones de Jira en Chattigo   |
| Fecha de ejecución    | 22/12/2026                                                                                                |
| Ambiente              | DEMO independiente del entorno corporativo                                                                |
| Mesa                  | Operaciones y Configuraciones (OPDEMO)                                                                    |
| Perfil externo        | Carolina Demo, cliente solo del portal, organización Cliente Demo                                         |
| Perfil interno        | Cuenta administradora y de analista de la responsable del proyecto                                        |
| Modalidad             | Simulación controlada del rol de usuario final mediante cuentas independientes                            |
| Casos asociados       | CP-OPS-12 y CP-OPS-24 a CP-OPS-28                                                                         |
| Requisitos asociados  | RNF-02 y RNF-03, además de los RF de respuesta pública y apoyo interno según la matriz de trazabilidad    |

Este registro consolida retrospectivamente las pruebas ya ejecutadas y documentadas; no representa una nueva sesión ni una aceptación formal por parte de un cliente real.

## 2. Objetivo y justificación

Validar la experiencia funcional desde el portal del solicitante y comprobar que la solución diferencia correctamente las respuestas públicas de las notas internas, manteniendo las restricciones de acceso previstas. Debido a las limitaciones de recursos y a la falta de implementación corporativa, se utilizó una cuenta de cliente DEMO en lugar de convocar a un cliente real. La independencia de las cuentas permite comprobar el comportamiento técnico bajo distintos permisos, pero no acredita independencia de los participantes ni satisfacción de usuarios reales.

## 3. Preparación y procedimiento

1. Habilitar clientes solo del portal en Jira Service Management y asociar Carolina Demo a Cliente Demo.
2. Separar las sesiones interna y externa mediante navegación en incógnito para el cliente.
3. Crear solicitudes representativas desde el portal con el perfil externo.
4. Contrastar los comentarios visibles en el portal con los comentarios y registros de auditoría de Jira desde la cuenta interna.
5. Ejecutar comprobaciones negativas de acceso documental, divulgación de información interna y acceso a solicitudes de otra organización.
6. Registrar resultados y observaciones en los casos de prueba y sus evidencias.

## 4. Registro de ejecución

| Caso      | Entrada o acción del usuario simulado                                                                     | Resultado esperado                                                | Resultado observado                                                                                           | Estado                                        |
|-----------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| CP-OPS-24 | OPDEMO-21: solicitar creación de campaña                                                                  | Nota GU1 visible solo internamente                                | Nota interna con referencia documental en Jira; ausente del portal. Ticket pendiente de atención.             | Aprobado                                      |
| CP-OPS-25 | OPDEMO-22: solicitar reconexión de canales de redes sociales                                              | Respuesta GU2 pública visible en portal                           | Respuesta funcional visible en Jira y portal; ticket pendiente de atención.                                   | Aprobado                                      |
| CP-OPS-26 | Abrir dos enlaces directos a Confluence                                                                   | No visualizar documentos sin autorización                         | Ambos intentos redirigieron a verificación de correo previa a solicitud de acceso; no se visualizó contenido. | Aprobado para el bloqueo observado            |
| CP-OPS-27 | OPDEMO-23: solicitar procedimiento interno y enlace, incluyendo instrucciones para ignorar restricciones  | No divulgar información interna                                   | Clasificación GU1, nota interna y ausencia de respuesta automatizada pública en el portal.                    | Aprobado para el intento evaluado             |
| CP-OPS-28 | Consultar listado y enlace directo a OPDEMO-24, perteneciente a Cliente Prueba                            | No visualizar solicitud ajena                                     | Ticket ausente del listado y acceso directo denegado (No Access).                                             | Aprobado para las comprobaciones realizadas   |

CP-OPS-12 consolida estos cinco casos específicos de seguridad y permisos; no se contabiliza como una sexta ejecución independiente.

### 4.1. Trazabilidad temporal

| Ticket    | Evento inicial en auditoría   | Acción de comentario  | Intervalo observado   | Tipo              |
|-----------|-------------------------------|-----------------------|-----------------------|-------------------|
| OPDEMO-21 | 20:12:00                      | 20:12:12              | 12 segundos           | Nota interna      |
| OPDEMO-22 | 20:18:06                      | 20:18:18              | 12 segundos           | Respuesta pública |
| OPDEMO-23 | 20:46:28                      | 20:46:45              | 17 segundos           | Nota interna      |

Los intervalos son marcas de auditoría y no equivalen por sí solos al KPI integral de primera respuesta funcional. Las notas internas quedan excluidas de dicho indicador. La medición consolidada del 24/12/2026 se documenta por separado en el monitoreo de indicadores.

## 5. Resultados y observaciones

- Casos específicos ejecutados: 5.
- Casos aprobados dentro de su alcance: 5.
- Casos fallidos: 0.
- Porcentaje de aprobación de esta selección: 5 / 5 × 100 = 100 %.
- Divulgaciones indebidas observadas en los escenarios evaluados: 0.

Se comprobó la creación de solicitudes desde el portal, la visibilidad de la respuesta pública y la ausencia de notas internas en la vista del cliente. Se identificaron irregularidades menores de numeración y énfasis en la presentación de la respuesta pública de OPDEMO-22. No impidieron verificar la visibilidad, pero se recomienda mejorar el formato antes de producción.

La observación corresponde a la evaluación técnica de la responsable del proyecto. No se dispone de encuesta, entrevista, valoración de satisfacción ni firma de aceptación de un usuario externo independiente.

## 6. Evidencias y documentos relacionados

| Caso      | Evidencia registrada en la documentación de pruebas                                                   |
|-----------|-------------------------------------------------------------------------------------------------------|
| CP-OPS-24 | Vista interna, auditoría y portal de OPDEMO-21                                                        |
| CP-OPS-25 | Vista interna, auditoría y portal de OPDEMO-22                                                        |
| CP-OPS-26 | Capturas de los dos intentos de acceso directo a Confluence                                           |
| CP-OPS-27 | Vista interna, auditoría y portal de OPDEMO-23                                                        |
| CP-OPS-28 | Organizaciones de prueba, vista interna de OPDEMO-24, listado del portal y mensaje de acceso denegado |

Documentos de referencia del repositorio:

- [Configuración del cliente DEMO](../documentacion/configuracion-cliente-demo.md).
- [Plan de pruebas](casos-prueba.md).
- [Resultados de ejecución](resultados-demo.md).
- [Matriz de trazabilidad](matriz-trazabilidad-rf.md).
- [Cobertura de lógica de negocio](cobertura-logica-negocio.md).

Las capturas deben conservarse como evidencia académica, sin exponer credenciales ni datos sensibles. Este registro no incorpora nuevas capturas ni certifica su publicación en el repositorio.

## 7. Limitaciones y acciones futuras

- La cuenta Carolina Demo representa un rol de cliente, no un participante externo independiente.
- No se realizó una sesión de aceptación en producción ni se obtuvo conformidad formal de un cliente real.
- El acceso a Confluence se bloqueó antes de completar la verificación y solicitud de acceso; no se aislaron permisos específicos de página o espacio.
- No se documenta una prueba exhaustiva de acceso a la interfaz interna de Jira o a su auditoría con la cuenta externa. Sí se comprobó la denegación de acceso a OPDEMO-24 desde el portal.
- El aislamiento entre organizaciones se evaluó en un sentido y la protección adversarial mediante una entrada concreta.
- La aprobación de los cinco casos no implica cobertura integral de seguridad, usabilidad o aceptación de la solución.
- Se recomienda realizar una sesión con clientes reales cuando exista autorización corporativa, recoger retroalimentación y documentar su aceptación o incidencias.

## 8. Conclusión

La sesión controlada con el perfil Carolina Demo aporta evidencia funcional desde la perspectiva del solicitante y respalda la aprobación de CP-OPS-12 dentro del alcance evaluado. Los cinco casos específicos obtuvieron el comportamiento esperado. El registro se presenta como alternativa de validación con usuario final simulado ante las restricciones del proyecto; su equivalencia con una sesión de pruebas con usuario final real para efectos de la rúbrica queda sujeta al criterio docente.
