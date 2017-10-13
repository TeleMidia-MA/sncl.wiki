# O elemento Link

Em NCL, relacionamentos causais entre mídias são definidos pelo elemento \<link>, que é declarado dentro do elemento \<body>.  Um \<link>, porém, é apenas uma instância de uma relação, definida pelo elemento \<causalConnector>, declarado dentro do \<head>.  O código abaixo exemplifica um \<link> que informa: que ao começar a mídia "animation", a mídia "choro" deve ser iniciada depois de 5s.

``` HTML
<body>
  <link id="lMusic" xconnector="onBeginStart_delay">
    <bind role="onBegin" component="animation"/>
    <bind role="start" component="choro">
      <bindParam name="delay" value="5s"/>
    </bind>
  </link>
</body>
```

Um exemplo de connector para o \<link> acima é:

``` HTML
<head>
  <connectorBase>
    <causalConnector id="onBeginStart_delay">
      <connectorParam name="delay"/>
      <simpleCondition role="onBegin"/>
      <simpleAction role="start" delay="$delay" max="unbounded" qualifier="par"/>
    </causalConnector>
  </connectorBase>
</head>
```

Como dito, sNCL não faz a separação entre elementos filhos do head e filhos do body.  Além disso, o elemento \<connectorBase> e seus filhos, os \<causauConnector>s são removidos da linguagem, restando somente o elemento \<link>.  Isso se deve ao fato de que a linguagem infere o connector e o produz a partir das informações providas no *link*.

O \<link> acima pode ser escrito em sNCL como:

``` Lua
onBegin animation do
  start choro delay = "5s" end
end
```

As condições do elemento *link* são declaradas na primeira linha do elemento, no formato "*condição* *elemento_da_condição*" várias condições podem ser declaradas, nesse caso, usa-se a palavra reservada "and" para separa-las, isso será visto em exemplos futuros. Entre a palavra reservada "do" e "end" do link, são definidas as ações dele e os parâmetros. 

As ações são blocos, que começam pela palavra definindo a ação, e a mídia que sofre a ação, e terminando com a palavra "end", dentro deles podendo ser declarados os parâmetros da ação.

Nossa aplicação agora está assim:
``` Lua
port entry animation

media animation
  src = "media/animgar.mp4"
  width = "100%"
  height = "100%"
  zIndex = "2"
  area segDrible begin = "12s" end
  area segPhoto begin = "41s" end
end
media choro
  src = "media/choro.mp4"
end
media drible
  src = "media/drible.mp4"
  top = "6.7%"
  left = "5%"
  width = "18.5%"
  height = "18.5%"
  zIndex = "3"
end
media photo
  src = "media/photo.png"
  left = "5%"
  top = "6.7%"
  width = "18.5%"
  height = "18.5%"
  zIndex = "3"
  explicitDur = "5s"
end

onBegin animation do
  start choro delay = "5s" end
end
onBegin animation.segDrible do
  start drible end
end
onBegin animation.segPhoto do
  start photo end
end
onEnd animation do
  stop choro end
end
```
