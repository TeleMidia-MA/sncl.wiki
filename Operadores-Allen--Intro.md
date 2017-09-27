### Precedes e Preceded By

A media1 acontece antes da media2, ou a media2 é precedida pela media1.

```
```

### Meets e Met By

A media1 encontra a media2

``` 
macro meets (A, B)
   onEnd A do
      start B
   end
end

media media1
   src: "media2.mp4"
end

media media2
   src: "media2.mp4"
end

meets (media1, media2)
```

### Overlaps e Overlapped By

A media1 sobrepõe a media2

```
```

### Starts e Started By

A media1 começa a media2, ou a media2 é começada pela media1.

```
macro starts (A, B)
   onBegin A do
      start B end
   end
end

media media1
   src: "media1.mp4"
end

media media2
   src: "media2.mp4"
end

starts (media1, media2)
```

### During e Contains

A media1 acontece durante a media2, ou a media2 contém a media1.

```
```

### Finishes e Finished By

A media1 acaba a media 2, ou a media2 é acabada pela media1.

```
```

### Equals

A duração de ambas as mídias são iguais.

```
```