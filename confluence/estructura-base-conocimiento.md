# Estructura de la base de conocimiento

## Espacio

Operaciones.

## Organización documental

### CHG-OPE-GU1

Documentación técnica relacionada con configuraciones que requieren intervención de un analista de Operaciones.

Tipo de respuesta esperada: nota interna.

### CHG-OPE-GU2

Documentación funcional relacionada con procedimientos que pueden ser ejecutados directamente por el cliente.

Tipo de respuesta esperada: respuesta pública, siempre que la documentación sea suficiente y pertinente.

### CHG-OPE-KPI - Monitoreo de indicadores

Carpeta creada para centralizar la documentación de seguimiento y evaluación de la solución en ambiente DEMO.

- Página publicada: `CHG-OPE-KPI-0001 - Resumen ejecutivo de indicadores DEMO`.
- Finalidad: consolidar los resultados registrados en Jira, presentar la metodología de medición y visualizar el cumplimiento de la meta de referencia.
- Tipo documental: informe de monitoreo interno; no corresponde a una guía GU1 o GU2 ni habilita una respuesta funcional al cliente.

## Administración del conocimiento

Los procedimientos se almacenan mediante páginas de Confluence, utilizando una nomenclatura estandarizada y etiquetas de clasificación.

Los procedimientos GU1 y GU2 constituyen la fuente documental funcional utilizada por el agente Rovo. Los informes KPI tienen una finalidad de seguimiento y no deben emplearse como instrucciones operativas ni como respaldo de respuestas públicas. Esta separación es un criterio documental; no se ha comprobado una exclusión técnica específica de la carpeta KPI del alcance de búsqueda del agente.

## Formato documental

En el ambiente DEMO, los procedimientos se mantienen como contenido directamente editable en páginas de Confluence, en lugar de archivos PDF adjuntos. Este formato permite actualizar instrucciones específicas sin reemplazar archivos completos y conservar el historial de versiones.

Cada página de procedimientos mantiene su código documental, título, clasificación y etiquetas correspondientes. Las modificaciones deben respetar la clasificación GU1 o GU2 y los permisos de acceso definidos. Las páginas de monitoreo conservan su nomenclatura KPI y se administran separadamente de las guías funcionales.

## Actualización y control de versiones

1. Identificar la página que requiere actualización y revisar su contenido vigente.
2. Editar las instrucciones necesarias, conservando la nomenclatura, clasificación y permisos.
3. Publicar los cambios mediante la opción Actualizar.
4. Revisar el historial de versiones para verificar la publicación y los cambios realizados.
5. Permitir que el contenido actualizado esté disponible para Rovo y comprobar su recuperación mediante una solicitud de prueba.
6. Verificar la pertinencia de la respuesta y su clasificación documental.

La actualización del contenido no requiere modificar las instrucciones de Rovo ni las reglas de Jira Automation cuando se conserva la estructura documental existente. La disponibilidad de los cambios para el agente debe comprobarse mediante pruebas; no se establece un plazo garantizado de indexación.

## Restauración documental

Cuando sea necesario revertir una modificación, se debe acceder al historial de versiones, revisar la versión anterior que se desea recuperar y utilizar la opción Restaurar. Confluence genera una nueva versión vigente y conserva las versiones anteriores. Se debe comprobar que el contenido restaurado corresponda al procedimiento esperado.

## Validación de mantenibilidad — CP-OPS-11

- Fecha: 22/12/2026.
- Ambiente: DEMO.
- Documento: `CHG-OPE-GU2-0001_reconectar_canales_rrss`.
- Requisito asociado: RNF-05 (mantenibilidad de la base de conocimiento).
- Automatización: `AUTO-OPS-01-PrimeraRespuesta`.

| Hito              | Evidencia observada                                                                                       |
|-------------------|-----------------------------------------------------------------------------------------------------------|
| Prueba inicial    | OPDEMO-19: respuesta pública GU2, sin marcador, en 16 segundos (18:15:08 a 18:15:24).                     |
| Actualización     | Reemplazo temporal del contenido del Paso 5 por una instrucción con el marcador `VALIDACION-RRSS-2026`.   |
| Publicación       | V2 y V3 registradas a las 18:26; V3 vigente antes de la segunda prueba.                                   |
| Segunda prueba    | OPDEMO-20: respuesta pública GU2 con el marcador, en 14 segundos (18:31:12 a 18:31:26).                   |
| Restauración      | V4 publicada a las 18:35, restaurada desde V1 del 29/11/2026 a las 15:13.                                 |

La prueba demuestra que Rovo recuperó el contenido actualizado del mismo documento y mantuvo la clasificación GU2, sin cambios en las instrucciones del agente ni en la automatización. La restauración recuperó las tres instrucciones originales del Paso 5 y eliminó el marcador del contenido vigente.

### Trazabilidad de evidencias

- Auditoría OPDEMO-19: `849d5d96-51d5-430b-8290-1ef9499e4fb6`.
- Auditoría OPDEMO-20: `f91fd1d2-bbdf-4cb2-97cc-b12edf073573`.
- Capturas E01 y E02: respuesta y auditoría iniciales.
- Capturas E03 y E04: historial de versiones y modificación documental.
- Capturas E05 y E06: respuesta actualizada y auditoría de la segunda ejecución.
- Captura E07: restauración documental y versión V4.

Resultado de CP-OPS-11: **APROBADO en ambiente DEMO**.

### Consideraciones de alcance

El promedio de primera respuesta de estas dos ejecuciones fue de 15 segundos, calculado mediante las marcas temporales de creación y publicación del comentario. No representa el KPI global del proyecto ni un resultado del ambiente corporativo.

La disponibilidad del contenido actualizado se comprobó aproximadamente cinco minutos después de su publicación, sin determinar el tiempo exacto de indexación. La restauración se verificó inicialmente en Confluence, sin una tercera consulta específica dentro de CP-OPS-11. Posteriormente, OPDEMO-22 aportó evidencia complementaria de recuperación del procedimiento sin el marcador, según el registro de resultados; no se realizó una comparación exhaustiva con V1.


## Monitoreo de indicadores — CHG-OPE-KPI

### Integración de navegación con Jira

El resumen ejecutivo publicado en Confluence contiene un enlace al panel `KPI-OPS - Dashboard de primeras respuestas funcionales DEMO`. El panel utiliza el filtro `KPI-OPS-01 - Primeras respuestas funcionales DEMO`, con un gadget de resultados del filtro y un gráfico de distribución por responsable.

En el menú lateral del proyecto Operaciones y Configuraciones se creó un acceso rápido al resumen ejecutivo de Confluence. Se comprobó manualmente la navegación en ambos sentidos. El acceso desde Jira pertenece al menú del proyecto, no a un gadget personalizado del Dashboard. Los enlaces no sincronizan automáticamente los datos ni modifican los permisos de acceso.

### Contenido del resumen ejecutivo

La página presenta objetivo y alcance, resumen de indicadores, resultados detallados, gráfico comparativo y metodología de medición. Los datos corresponden a las pruebas controladas del 24/12/2026.

| Indicador                             | Resultado DEMO                    |
|---------------------------------------|-----------------------------------|
| OPDEMO-27 — Analista de Operaciones   | 7,30 minutos                      |
| OPDEMO-28 — Rovo                      | 0,25 minutos                      |
| Promedio general (n = 2)              | 3,775 minutos (3,78 redondeado)   |
| Meta de referencia                    | 30 minutos                        |
| Distribución por responsable          | 50 % Rovo / 50 % analista         |

OPDEMO-29 corresponde a una solicitud escalada excluida de la medición. Los acuses de recibo y las notas internas tampoco constituyen primeras respuestas funcionales. La muestra permite validar el mecanismo en DEMO, pero no acreditar el cumplimiento productivo del KPI.

### Actualización y control de versiones del resumen ejecutivo

1. Consultar el filtro y el Dashboard de Jira, verificando el periodo, los tickets incluidos y los campos de primera respuesta funcional.
2. Comprobar que las solicitudes correspondan al alcance definido y que los tiempos registrados sean válidos. No contabilizar como cero las solicitudes pendientes de respuesta funcional.
3. Calcular el promedio de los tiempos registrados y la distribución por responsable, indicando el tamaño de la muestra.
4. Editar manualmente las tablas del resumen ejecutivo y actualizar los datos del gráfico comparativo. Utilizar punto decimal en la tabla que alimenta el gráfico para evitar interpretaciones numéricas incorrectas.
5. Registrar la fecha de corte, el ambiente y las limitaciones de la medición. Publicar mediante Actualizar y revisar el historial de versiones.
6. Verificar la concordancia entre Jira y Confluence y comprobar que los enlaces continúen funcionando.

Jira constituye la fuente de los valores registrados; Confluence presenta una consolidación manual. No se implementó una sincronización automática del informe ni se verificó aquí la consulta JQL exacta del filtro.

### Seguridad y trazabilidad

La documentación de monitoreo está destinada al seguimiento interno. Se deben revisar los permisos efectivos de la página, carpeta y espacio antes de compartir resultados, especialmente en producción. La existencia de un enlace no otorga permisos adicionales. No se realizaron pruebas específicas de acceso a la nueva carpeta KPI ni de su exclusión del conocimiento recuperable por Rovo.

Como evidencia se conservan las capturas del Dashboard, de la página publicada, del gráfico comparativo y del acceso rápido en Jira. La navegación fue confirmada por la responsable de la implementación. La incorporación de esta estructura no modifica los estados de los casos de prueba existentes.

Documentación relacionada: `../pruebas/resultados-demo.md` y `../documentacion/monitoreo-indicadores.md`.
