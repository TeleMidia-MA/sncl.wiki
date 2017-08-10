# Tabela de Completude Comparando sNCL com sNCL

## Head Elements

|Head Elements|   |   |   |   |
|---          |---|---|---|---|
|importedDocumentBase|id       |
|                    |importNCL|alias, documentURI|
|ruleBase|id           |
|        |importBase   |alias, documentURI, region, baseId|
|        |compositeRule|id, operator |
|        |             |compositeRule|
|        |             |rule         |
|        |rule         |id, var, comparator, value|
|transitionBase|id        |
|              |importBase||
|              |transition|id, type, subtype, dur, startProgress, endProgress, direction, fadeColor, horzRepeat, vertRepeat, borderWidth, borderColor|
|regionBase|id, device, region|
|          |importBase        ||
|          |region            |id, title, left, right, top, bottom, height, width, zIndex|
|          |                  |region|
|descriptorBase|id              |
|              |importBase      ||
|              |descriptor      |id, player, explicitDur, region, freeze, moveLeft, moveRight, moveUp, moveDown, focusIndex, focusBorderColor, focusBorderWidth, focusBorderTransparency, focusSrc, focusSelSrc, selBorderColor, transIn, transOut|
|              |                |descriptorParam|name, value|
|              |descriptorSwitch|id|
|              |                |defaultDescriptor|descriptor|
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


