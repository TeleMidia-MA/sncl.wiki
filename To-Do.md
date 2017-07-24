# Coisas que ainda faltam fazer

## Sei como fazer:

###  Media Property sem Valor
```Lua
media media1
   bounds
end
```
No momento, tá:
```Lua
media media1
   bounds = "nil"
end
```

### Link Action com "and"
``` Lua
onBegin media1 do
   start media2 and media3 
      delay="5s"
   end
end
```
No momento, tá:
``` Lua
onBegin media1 do
   start media2
      delay="5s"
   end
   start media3
      delay="5s"
   end
end
```

### Múltiplas RegionBase

## Ainda não sei como fazer

### Switch (???)
* Não sei como a sintaxe vai ser

### Reúso de Propriedades de Mídias (???)
* Não sei como a sintaxe vai ser
