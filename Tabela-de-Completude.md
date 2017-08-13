# Tabela de Completude Comparando sNCL com NCL

## Legenda
* :x: Elemento Não Suportado em sNCL
* :white_check_mark: Elemento Feito em sNCL
* :large_blue_circle: Elemento em desenvolvimento em sNCL
* :red_circle: Elemento em Consideração
 
## Head Elements
|importedDocumentBase    |            |                  |
|---                     |---         |---               |
|Propriedades            |id          |                  |
|Filhos                  |importNCL   |                  |
|**importNCL**           |Propriedades|alias, documentURI|

|ruleBase     |            |                                  |
|---          |---         |---                               |
|Propriedades |id          |                                  |
|Filhos       |importBase, compositeRule, rule                |
|**importBase**   |Propriedades|alias, documentURI, region, baseId|
|**compositeRule**|Propriedades|id, operator                      |
|             |Filhos      |compositeRule, rule               |
|**rule**         |Propriedades|id, var, comparator, value        |

|transitionBase|                      |   |
|---           |---                   |---|
|Propriedades  |id                    |   |
|Filhos        |transition, importBase|   |
|**transition**|Propriedades|id, type, subtype, dur, startProgress, endProgress, direction, fadeColor, horzRepeat, vertRepeat, borderWidth, borderColor|

|regionBase  |                        |                                                          |
|---         |---                     |---                                                       |
|Propriedades|id, device, region      |                                                          |
|Filhos      |importBase, rule, region|                                                          |
|**region**:white_check_mark:|Propriedades            |id, title, left, right, top, bottom, height, width, zIndex|
|            |Filhos                  |region                                                    |

|descriptorBase:x:|
|---           |
|              |

|meta:x:|
|--- |
|    |

|metadata:x:|
|---     |
|        |


## Body Elements

|Context :white_check_mark: |           |
|---      |---        |
|Atributos|id, refer                                                   |
|Filhos   |port:white_check_mark:, property:white_check_mark:, media:white_check_mark:, context:white_check_mark:, link:white_check_mark:, switch:large_blue_circle:, meta:x:, metadata:x:|

|Media :white_check_mark:   |    |   |
|---      |--- |---|
|Atributos|id, src, type, refer, instance, descriptor|
|Filhos   |area:white_check_mark:, property:white_check_mark:|
|**area** :white_check_mark:|Propriedades  |id, coords, begin, end, beginText, endText, beginPosition, endPosition, first, last, label, clip|


|Port :white_check_mark:     |                        |
|---      |---                     |
|Atributos|id, component, interface|

|Property |   |
|---      |---|
|Atributos|name, value, externable| 
|Filhos   |                       |

|Link     |   |   |
|---      |---|---|
|Atributos    |id, xconnector |
|Filhos       |linkParam, bind|
|**linkParam**|Atributos      |name, value|
|**bind**     |Atributos      |role, component, interface, descriptor|
|             |Filhos         |**bindParam**|
|**bind:white_check_mark:Param**|Atributos|name, value|