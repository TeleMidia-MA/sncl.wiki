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

|Context     |           |
|---         |---        |
|Propriedades||
|Filhos      |media, link, port, context|

|Media       |    |
|---         |--- |
|Propriedades|    |
|Filhos      |area|
|**area**    |Propriedades|
|            |Filhos      |

|Link        |
|---         |
|Propriedades|
|Filhos      |

|   |
|---         |
|Propriedades|
|Filhos      |

|   |
|---         |
|Propriedades|
|Filhos      |

|   |
|---|
|   |
