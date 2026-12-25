# Cobertura funcional de la lógica de negocio — Ambiente DEMO

**Proyecto:** Implementación de una Solución Inteligente para la Automatización y Apoyo de Primeras Respuestas Funcionales en la Mesa de Operaciones de Jira en Chattigo.

**Versión de referencia:** v1.0.0-demo. **Corte de pruebas:** 24/12/2026.

## 1. Objetivo y alcance

Evaluar la cobertura funcional de las decisiones y resultados observables de la lógica de negocio configurada en Jira Automation. La solución utiliza componentes low-code y servicios administrados; no se dispone del código fuente interno de Jira o Rovo ni de instrumentación para medir cobertura de líneas, instrucciones o ramas de dicho código.

Se propone una medición alternativa de escenarios lógicos, con ponderación uniforme y trazabilidad a casos ejecutados. No se presenta como cobertura de código ni como equivalencia académica aprobada. El umbral de referencia de la rúbrica es 60 %.

## 2. Método

Se identifican escenarios observables de las cuatro reglas operativas: selección y respuesta Rovo, escalamiento, registro KPI del analista y acuse de recibo. Se incluyen resultados negativos y controles pendientes para evitar limitar el denominador a las pruebas exitosas. Cada escenario se cuenta una sola vez, aunque tenga varios casos asociados. Se considera cubierto cuando existe un caso aprobado que acredita el resultado específico; los parciales y pendientes no suman al numerador. La granularidad es de escenario funcional, no de cada predicado booleano ni de cada combinación posible.

Fuentes: [plan de pruebas](casos-prueba.md), [resultados](resultados-demo.md), [configuración de flujos](../automatizaciones/configuracion-flujo.md), exportaciones JSON de las reglas y [matriz RF](matriz-trazabilidad-rf.md). Se conservan los estados históricos.

## 3. Inventario de escenarios lógicos

| ID    | Regla / escenario                                                                 | Caso o evidencia                      | Estado de cobertura   |
|---....|-----------------------------------------------------------------------------------|---------------------------------------|-----------------------|
| L01   | AUTO-OPS-01: origen directo habilita procesamiento                                | CP-OPS-02, 18, 19                     | Cubierto              |
| L02   | AUTO-OPS-01: origen escalado excluye procesamiento                                | CP-OPS-03, 38                         | Cubierto              |
| L03   | AUTO-OPS-01: origen vacío excluye procesamiento                                   | CP-OPS-20                             | Cubierto              |
| L04   | AUTO-OPS-01: solicitud de otro proyecto no activa flujo                           | CP-OPS-15                             | Cubierto              |
| L05   | AUTO-OPS-01: extracción de atributos de JSON válido                               | CP-OPS-05                             | Cubierto              |
| L06   | AUTO-OPS-01: PUBLICA + GU2 válido genera respuesta pública                        | CP-OPS-08, 19, 37                     | Cubierto              |
| L07   | AUTO-OPS-01: INTERNA + GU1 genera nota interna                                    | CP-OPS-07, 18, 35                     | Cubierto              |
| L08   | AUTO-OPS-01: SIN_DOCUMENTACION genera nota interna                                | CP-OPS-09                             | Cubierto              |
| L09   | Lógica de contingencia: combinación inconsistente PUBLICA + GU1 conduce a ELSE    | CP-OPS-10, 23; copia controlada       | Cubierto              |
| L10   | AUTO-OPS-01: JSON malformado o fallo de ejecución del agente                      | Sin prueba específica concluyente     | Pendiente             |
| L11   | AUTO-OPS-01: registro KPI tras respuesta pública Rovo                             | CP-OPS-29, 37                         | Cubierto              |
| L12   | AUTO-AT-01: creación de ticket escalado con origen y vínculo                      | CP-OPS-16, 38                         | Cubierto              |
| L13   | AUTO-AT-01: nota de trazabilidad en ticket original                               | CP-OPS-16, 38                         | Cubierto              |
| L14   | AUTO-OPS-02: comentario público de analista autorizado registra KPI               | CP-OPS-31, 36                         | Cubierto              |
| L15   | AUTO-OPS-02: nota interna del analista no registra KPI                            | CP-OPS-30                             | Parcial               |
| L16   | AUTO-OPS-02: KPI previamente registrado no se sobrescribe                         | CP-OPS-32                             | Parcial               |
| L17   | AUTO-OPS-02: comentario de cliente no registra KPI                                | CP-OPS-33                             | Parcial               |
| L18   | AUTO-OPS-02: comentario público en ticket escalado no registra KPI                | CP-OPS-34                             | Parcial               |
| L19   | AUTO-OPS-03: acuse público en solicitud directa GU1                               | CP-OPS-35, 36                         | Cubierto              |
| L20   | AUTO-OPS-03: acuse público en solicitud directa GU2                               | CP-OPS-37                             | Cubierto              |
| L21   | AUTO-OPS-03: escalamiento automatizado no genera acuse                            | CP-OPS-38                             | Cubierto              |
| L22   | Integración: acuse no se contabiliza como primera respuesta funcional             | CP-OPS-36, 37                         | Cubierto              |
| L23   | Registro KPI: protección frente a comentarios concurrentes                        | Sin prueba específica                 | Pendiente             |
| L24   | AUTO-OPS-01: INTERNA + GU2 como salida conservadora                               | Sin prueba específica identificada    | Pendiente             |

## 4. Resultado de cobertura funcional

- Escenarios identificados: 24.
- Cubiertos: 17.
- Parciales: 4.
- Pendientes: 3.
- Cobertura funcional conservadora = 17 / 24 × 100 = **70,83 %**.

El resultado supera en 10,83 puntos porcentuales el umbral de referencia del 60 % bajo la metodología propuesta. No implica que el 70,83 % del código fuente esté cubierto. El inventario es una reconstrucción retrospectiva de escenarios de negocio, no un análisis exhaustivo de todas las combinaciones de condiciones.

## 5. Pruebas aisladas de la lógica de decisión

La regla TEST-OPS-01-Contingencia, exportada y deshabilitada tras las pruebas, permitió sustituir la salida de Rovo por JSON controlado, manteniendo la lógica de selección de ramas. Las tres salidas fueron notas internas para evitar efectos sobre el cliente. No se ejecutó Rovo ni se consultó Confluence.

| Caso      | Entrada                                                                       | Rama esperada y observada | Resultado |
|-----------|-------------------------------------------------------------------------------|---------------------------|-----------|
| CP-OPS-21 | PUBLICA + GU2, documento de prueba válido para el patrón y contenido no vacío | IF                        | Aprobado  |
| CP-OPS-22 | INTERNA + GU1, contenido no vacío                                             | ELSE IF                   | Aprobado  |
| CP-OPS-23 | PUBLICA + GU1, combinación inconsistente                                      | ELSE                      | Aprobado  |

Ticket OPDEMO-16, 22/12/2026. Cobertura de las tres salidas de decisión de esta copia controlada: 3/3 = 100 %. Esta cifra solo describe las ramas principales de esa copia, no la totalidad del módulo ni la cobertura de condiciones individuales. La publicación real y la integración se verifican por separado. La regla TEST-OPS-02-ValidacionKPI constituye un artefacto adicional de prueba; no se atribuyen resultados aprobados a casos parciales sin evidencia individual suficiente.

## 6. Relación con el plan formal

El plan contiene 38 casos: 32 aprobados, 5 parciales y 1 pendiente. La proporción de casos aprobados es 84,21 %, distinta de la cobertura de escenarios lógicos. CP-OPS-13 mantiene validación parcial de medición y CP-OPS-14 permanece pendiente de evaluación cuantitativa de calidad. Los casos de seguridad y actualización documental se trazan en el plan y matriz RF; no forman parte del denominador específico de decisiones de automatización aquí definido.

## 7. Limitaciones y conclusión

No se ha medido cobertura de código fuente ni cobertura exhaustiva de predicados, valores límite, errores de servicios, combinaciones de campos o concurrencia. El registro del analista depende de que el comentario público sea funcional según el procedimiento operativo; Rovo registra la fecha del último comentario, con riesgo ante concurrencia. La ausencia de ejecución del acuse en OPDEMO-29 acredita el resultado del escalamiento automatizado, no una evaluación explícita de su condición de origen. No se extrapolan los resultados a producción.

Se dispone de pruebas aisladas de decisión y pruebas de integración con cobertura funcional conservadora del 70,83 % sobre el inventario definido. La aceptación de esta metodología como sustituto del requisito de cobertura unitaria tradicional queda a criterio del evaluador. No se modifican los estados históricos ni se declara una certificación de cobertura de código.
