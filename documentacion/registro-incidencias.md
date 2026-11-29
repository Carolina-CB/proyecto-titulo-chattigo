# Registro de incidencias técnicas

Ambiente: DEMO  
Fecha de identificación y corrección: 29/11/2026.

## INC-OPS-001 – Interpretación de la respuesta JSON

**Componente:** Jira Automation – Rovo.

**Problema detectado:** las variables creadas en Jira Automation no recuperaban los atributos del JSON generado por Rovo, a pesar de que la ejecución del agente finalizaba exitosamente.

**Configuración inicial:** utilización de la función jsonStringToObject().

**Acción correctiva:** reemplazo de la función por la propiedad agentResponse.asObject para acceder a los atributos de la respuesta estructurada.

**Resultado:** recuperación correcta de los valores correspondientes al tipo de respuesta, clasificación documental, documento, URL y contenido de la respuesta.

**Estado:** corregido y validado en ambiente DEMO.

## INC-OPS-002 – Validación de clasificación documental

**Componente:** Jira Automation.

**Problema detectado:** las solicitudes clasificadas como GU1 ejecutaban el bloque de contingencia en lugar del bloque correspondiente a la generación de notas internas.

**Causa raíz:** utilización incorrecta de caracteres de escape en la expresión regular de clasificación documental.

**Acción correctiva:** eliminación de las barras invertidas incorporadas antes de los operadores de alternancia.

**Expresión regular definitiva:**

`^(GU1|SIN_DOCUMENTACION|GU2)$`

**Resultado:** ejecución correcta de los escenarios de respuesta pública, nota interna con documentación y nota interna sin documentación.

**Estado:** corregido y validado en ambiente DEMO.

## Consideración de trazabilidad

Las incidencias fueron identificadas y corregidas antes de iniciar el versionamiento mediante Git. Su registro se realiza retrospectivamente, utilizando las evidencias de auditoría obtenidas durante la implementación.