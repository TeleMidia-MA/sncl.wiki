# Tabela de Completude Comparando sNCL com sNCL

## Head Elements

|Head Elements|   |   |   |   |
|---          |---|---|---|---|
|importedDocumentBase |            |                  |
||Propriedades         |id          |                  |
||Filhos               |            |                  |
||                     |importNCL   |                  |
||                     |Propriedades|alias, documentURI|
||                     |            |                   |
|ruleBase    |             |
|Propriedades|id           |
|Filhos      |importBase   |
|            |Propriedades |alias, documentURI, region, baseId|
|            |compositeRule|
|            |rule         |



|transitionBase|id        |
|Filhos        |importBase||
|              |transition|id, type, subtype, dur, startProgress, endProgress, direction, fadeColor, horzRepeat, vertRepeat, borderWidth, borderColor|
|regionBase|id, device, region|
|Filhos    |importBase        ||
|          |region            |id, title, left, right, top, bottom, height, width, zIndex|
|          |                  |region|
|descriptorBase|id              |
|Filhos        |importBase      ||
|              |descriptor      |id, player, explicitDur, region, freeze, moveLeft, moveRight, moveUp, moveDown, focusIndex, focusBorderColor, focusBorderWidth, focusBorderTransparency, focusSrc, focusSelSrc, selBorderColor, transIn, transOut|
|              |Filhos          |descriptorParam|name, value|
|              |descriptorSwitch|id|
|              |Filhos          |defaultDescriptor|descriptor|
|              |                |bindRule|constituent, rule|
|              |                |descriptor|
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


