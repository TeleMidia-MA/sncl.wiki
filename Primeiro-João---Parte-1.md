# O elemento Media

Em sncl, o elemento media representa uma mídia, que pode ser um áudio, foto, vídeo, ou codigo-fonte. Ele é declarado com a palavra-reservada "media", seguida do id da mídia, para que ela possa ser referenciada por outros elementos. 

``` Lua
media animation
   src = "media/animGar.mp4"
end
```

Em NCL, o elemento é separado entre \<head> e \<body>, porém em sncl não há essa separação, enquanto o código acima é um código válido em sncl, o equivalente em NCL dele em NCL seria:
``` HTML
<ncl id="main" xmlns="http://www.ncl.org.br/NCL3.0/EDTVProfile">
   <head>
   </head>
   <body>
      <media id="animation" src="media/animGar.mp4"/>
   </media>
   </body>
</ncl>
```
Assim, para fins desse tutorial, todas as tags irrelevantes serão omitidas no código NCL, tags como \<ncl>, \<head> e \<body>.

Uma mídia pode ter atributos definidas dentro dela, que definem propriedades como a posição da mídia na tela. Tais atributos são declarados dentro da mídia, no formato *nome_do_atributo* = *"valor_do_atributo"*. Eles podem ficar todos em uma linha, ou em linhas separadas.
``` Lua
media animation
   src = "media/animGar.mp4"
   width = "100%" heigth = "100%"
   zIndex = "2"
end
```

O equivalente em HTML do código acima:
``` HTML
<media id="animation" src="media/animGar.mp4">
   <property name="width" value="100%"/>
   <property name="heigth" value="100%"/>
   <property name="zIndex" value="2"/>
</media>
```

As mídias também possuem um elemento filho chamado área, que representa um trecho no tempo ou espaço da mídia pai. Vale ressaltar que neste tutorial o código com recuo para uma maior legibilidade, mas ela não é necessária, como mostrada pela diferença na declaração da área *segDrible* e da área *segPhoto* no trecho de código abaixo.

``` Lua
media animation
   src = "media/animGar.mp4"
   area segDrible
      begin = "12s"
   end
   area segPhoto begin = "41s" end
   width = "100%" heigth = "100%"
   zIndex = "2"
end
``` 

``` HTML
<media id="animation" src="media/animGar.mp4">
   <area id="segDrible" begin="12s"/>
   <area id="segPhoto" begin="41s"/>
   <property name="width" value="100%"/>
   <property name="heigth" value="100%"/>
   <property name="zIndex" value="2"/>
</media>
```
