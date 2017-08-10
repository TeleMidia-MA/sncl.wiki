# Tabela de Completude Comparando sNCL com sNCL

## Head Elements

|Head Elements|   |   |   |   |
|---          |---|---|---|---|
|**importedDocumentBase**  |Propriedades|id          |            ||
|                      |Filhos      |**importNCL**   |Propriedades|alias, documentURI|
|                      |            |            |            ||
|**ruleBase**    |Propriedades|id           |||
|            |Filhos      |**importBase**   |Propriedades|alias, documentURI, region, baseId|
|            |            |**compositeRule**|Propriedades|id, operator|
|            |            |             |Filhos      |**compositeRule**|
|            |            |             |            |**Rule**|
|            |            |**rule**         |Propriedades|id, var, comparator, value|
|            |            |             |            ||
|**transitionBase**|Propriedades|id|
|              |Filhos      |**importBase**|||
|              |            |**transition**|Propriedades|id, type, subtype, dur, startProgress, endProgress, direction, fadeColor, horzRepeat, vertRepeat, borderWidth, borderColor|
|              |            |          |            |
|**regionBase**|Propriedades|id, device, region|||
|          |Filhos      |**importBase**        |||
|          |            |**region**            |Propriedades|id, title, left, right, top, bottom, height, width, zIndex|
|          |            |                  |Filhos      |**region**|
|          |            |                  |            ||
|**descriptorBase**|Propriedades|id|
|              |Filhos      |**importBase**      ||
|              |            |**descriptor**      |Propriedades|id, player, explicitDur, region, freeze, moveLeft, moveRight, moveUp, moveDown, focusIndex, focusBorderColor, focusBorderWidth, focusBorderTransparency, focusSrc, focusSelSrc, selBorderColor, transIn, transOut|
|              |            |                |Filhos          |**descriptorParam**|Propriedades|name, value|
|              |            |**descriptorSwitch**|Propriedades|id|
|              |            |                |Filhos      |**defaultDescriptor**|Propriedades|descriptor|
|              |            |                |            |**bindRule**         |Propriedades|constituent, rule|
|              |            |                |            |**descriptor**       ||
|              |            |                |            |                 ||
|connectorBase|id             |
|             |importBase     |
|             |causalConnector|id|
|             |               |connectorParam|
|             |               |simpleCondition|
|             |               |compoundCondition|
|             |               |simpleAction|
|             |               |compoundAction|
|meta|name, content|
|metadata|   |

## Body Elements
|Body Elements|   |
|---|---|
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |
|   |   |


