# Some things that are still missing from the language

##  Media Property sem Valor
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

## Link Action com "and"
``` Lua
onBegin media1 do
   start media2 and media3 
      delay="5s"
   end
end
```

## Refer
