# Monitoreo de indicadores — Ambiente DEMO

## 1. Objetivo y alcance

El mecanismo de monitoreo permite consultar y evaluar el tiempo de primera respuesta funcional de las solicitudes directas de la Mesa de Operaciones y Configuraciones (OPDEMO), considerando las respuestas públicas de Rovo y de los analistas de Operaciones. La meta es un promedio de hasta 30 minutos transcurridos.

Se excluyen los acuses de recibo automáticos, las notas internas y las solicitudes escaladas desde otras mesas. Los resultados corresponden a pruebas controladas, no a producción.

## 2. Registro de indicadores en Jira

Las automatizaciones AUTO-OPS-01-PrimeraRespuesta y AUTO-OPS-02-RegistroKPIAnalista registran los siguientes campos:

- Primera respuesta funcional registrada.
- Fecha de primera respuesta funcional.
- Responsable de primera respuesta funcional.
- Tiempo de primera respuesta funcional (minutos).

AUTO-OPS-03-AcuseRecibo genera un acuse público independiente, sin registrar el KPI funcional. El SLA nativo de primera respuesta no sustituye este indicador personalizado.

El tiempo funcional se calcula como la diferencia entre la creación del ticket y la publicación de su primera respuesta funcional, expresada en minutos transcurridos.

## 3. Filtro y Dashboard de Jira

- Filtro guardado: `KPI-OPS-01 - Primeras respuestas funcionales DEMO`.
- Panel clásico: `KPI-OPS - Dashboard de primeras respuestas funcionales DEMO`.
- Criterio funcional del filtro: solicitudes directas de OPDEMO con primera respuesta funcional registrada.

Consulta JQL de referencia para reproducir el criterio (la expresión exacta del filtro guardado debe cotejarse en Jira):

```jql
project = OPDEMO
AND "Origen de la solicitud" = "Directa"
AND "Primera respuesta funcional registrada" = "Sí"
```

### 3.1. Gadgets

| Gadget                | Configuración y finalidad                                                                                                                                             |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Filtrar resultados    | Utiliza el filtro guardado y presenta clave, resumen, fecha de creación, origen, registro, fecha y responsable de primera respuesta funcional y tiempo en minutos.    |
| Gráfico de tarta      | Utiliza el mismo filtro y agrupa por Responsable de primera respuesta funcional.                                                                                      |

El panel presenta dos solicitudes medidas, distribuidas entre Rovo y Analista de Operaciones. Los gadgets disponibles no permitieron configurar directamente un promedio del campo numérico personalizado en las pruebas realizadas. Por ello se complementó el panel con un resumen ejecutivo en Confluence.

## 4. Resumen ejecutivo en Confluence

- Espacio: Operaciones.
- Carpeta: `CHG-OPE-KPI - Monitoreo de indicadores`.
- Página publicada: `CHG-OPE-KPI-0001 - Resumen ejecutivo de indicadores DEMO`.

La página contiene el objetivo y alcance, resumen de indicadores, resultados detallados, gráfico comparativo, metodología de medición y enlace al Dashboard de Jira.

El gráfico de barras se construye desde una tabla de Confluence con los valores registrados en Jira. Se emplea punto decimal en los datos de origen del gráfico para evitar interpretaciones numéricas incorrectas. La actualización del resumen es manual.

La carpeta KPI cumple una finalidad de monitoreo y no constituye documentación funcional GU1 o GU2. No debe utilizarse como fuente de procedimientos para respuestas a clientes.

## 5. Resultados de validación

Pruebas controladas del 24/12/2026:

| Ticket    | Escenario                             | Responsable               | Tiempo (min)  | Resultado                 |
|---------- |---------------------------------------|---------------------------|---------------|---------------------------|
| OPDEMO-27 | GU1, apoyo mediante nota interna      | Analista de Operaciones   | 7.30          | Cumple referencia         |
| OPDEMO-28 | GU2, respuesta pública automatizada   | Rovo                      | 0.25          | Cumple referencia         |
| OPDEMO-29 | Solicitud escalada                    | No aplica                 | No aplica     | Excluida de la medición   |

Promedio general: (7.30 + 0.25) / 2 = 3.775 minutos, redondeado a 3.78 minutos.

| Indicador                                     | Resultado         |
|-----------------------------------------------|-------------------|
| Meta promedio                                 | <= 30 minutos     |
| Promedio DEMO                                 | 3.78 minutos      |
| Solicitudes medidas                           | 2                 |
| Solicitudes medidas dentro de la referencia   | 2 de 2 (100 %)    |
| Respuestas funcionales de Rovo                | 1 de 2 (50 %)     |
| Respuestas funcionales de analista            | 1 de 2 (50 %)     |

Los porcentajes describen únicamente las solicitudes medidas en este conjunto de pruebas y no representan tasas de automatización o cumplimiento en producción.

## 6. Navegación entre plataformas

El 25/12/2026 se verificó la navegación en ambos sentidos:

- Confluence hacia el Dashboard de Jira mediante el enlace incluido en el resumen ejecutivo.
- Jira hacia Confluence mediante el acceso rápido `KPI - Resumen ejecutivo DEMO`, ubicado en el menú lateral de Operaciones y Configuraciones.

El acceso rápido pertenece al menú del espacio de Jira, no a un gadget personalizado del Dashboard. No se requirió instalar complementos adicionales.

## 7. Evidencias y limitaciones

Evidencias disponibles para el informe: filtro con los dos tickets, Dashboard con tabla y distribución por responsable, página publicada en Confluence, gráfico comparativo y acceso rápido validado.

El resumen ejecutivo no se sincroniza automáticamente con Jira. Los tickets sin respuesta funcional registrada no deben contabilizarse como tiempos cero. El promedio obtenido corresponde a dos casos medidos y no constituye una evaluación estadística de producción. La implementación productiva permanece pendiente de permisos y aprobaciones.

La configuración del monitoreo complementa las automatizaciones existentes sin modificar su lógica de ejecución.
