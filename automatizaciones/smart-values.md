# Smart Values y expresiones de validación

## Objetivo

Centralizar la documentación de las variables y expresiones utilizadas en el flujo AUTO-OPS-01-PrimeraRespuesta.

## Variables de entrada

| Smart Value               | Descripción                           |
|---------------------------|---------------------------------------|
| `{{issue.key}}`           | Identificador del ticket.             |
| `{{issue.summary}}`       | Asunto de la solicitud.               |
| `{{issue.description}}`   | Descripción de la solicitud.          |
| `{{agentResponse}}`       | Respuesta completa generada por Rovo. |

## Variables de procesamiento

| Variable                  | Smart Value                                           |
|---------------------------|-------------------------------------------------------|
| tipoRespuesta             | `{{agentResponse.asObject.tipo_respuesta}}`           |
| clasificacionDocumental   | `{{agentResponse.asObject.clasificacion_documental}}` |
| contenidoRespuesta        | `{{agentResponse.asObject.respuesta}}`                |
| documentoReferencia       | `{{agentResponse.asObject.documento}}`                |
| urlDocumento              | `{{agentResponse.asObject.url_documento}}`            |

## Expresiones de validación

Validación de clasificación documental para notas internas:

`^(GU1|SIN_DOCUMENTACION|GU2)$`

Validación de nomenclatura documental GU2:

`^CHG-OPE-GU2-.+$`

Validación de contenido no vacío:

`{{agentResponse.asObject.respuesta.trim.length}}`

El resultado debe ser mayor que cero.

## Convenciones de nomenclatura

- Variables de Jira Automation: camelCase.
- Atributos JSON: snake_case.
- Identificadores documentales: códigos estandarizados en mayúsculas.
- Identificadores de automatización: prefijo AUTO-OPS.

## Correcciones técnicas

Durante las pruebas iniciales se identificaron dos incidencias:

1. La función jsonStringToObject() no recuperaba correctamente los atributos de la respuesta de Rovo. Se reemplazó por la propiedad agentResponse.asObject.

2. La expresión regular de clasificación documental contenía caracteres de escape incorrectos. Se corrigió utilizando el operador de alternancia sin barras invertidas.

Ambas correcciones fueron validadas mediante pruebas funcionales en el ambiente DEMO.

## Reutilización y mantenibilidad

La extracción de los atributos de la respuesta se realiza mediante variables centralizadas, evitando repetir las expresiones de procesamiento en las condiciones y acciones posteriores.