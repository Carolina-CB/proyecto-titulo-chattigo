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

## Administración del conocimiento

Los procedimientos se almacenan mediante páginas de Confluence, utilizando una nomenclatura estandarizada y etiquetas de clasificación.

La documentación constituye la fuente de conocimiento utilizada por el agente Rovo.
## Formato documental

En el ambiente DEMO, los procedimientos se mantienen como contenido directamente editable en páginas de Confluence, en lugar de archivos PDF adjuntos. Este formato permite actualizar instrucciones específicas sin reemplazar archivos completos y conservar el historial de versiones.

Cada página mantiene su código documental, título, clasificación y etiquetas correspondientes. Las modificaciones deben respetar la clasificación GU1 o GU2 y los permisos de acceso definidos.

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

| Hito | Evidencia observada |
| --- | --- |
| Prueba inicial | OPDEMO-19: respuesta pública GU2, sin marcador, en 16 segundos (18:15:08 a 18:15:24). |
| Actualización | Reemplazo temporal del contenido del Paso 5 por una instrucción con el marcador `VALIDACION-RRSS-2026`. |
| Publicación | V2 y V3 registradas a las 18:26; V3 vigente antes de la segunda prueba. |
| Segunda prueba | OPDEMO-20: respuesta pública GU2 con el marcador, en 14 segundos (18:31:12 a 18:31:26). |
| Restauración | V4 publicada a las 18:35, restaurada desde V1 del 29/11/2026 a las 15:13. |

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

La disponibilidad del contenido actualizado se comprobó aproximadamente cinco minutos después de su publicación, sin determinar el tiempo exacto de indexación. La restauración se verificó en Confluence; no se ejecutó una tercera consulta a Rovo para validar la recuperación del contenido restaurado.
