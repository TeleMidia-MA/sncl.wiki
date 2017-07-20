# Links e Regions

``` Lua
media background
   src = "media/background.png"
   rg = backgroundReg
end
media animation
   src = "media/animGar.mp4"
   rg = regionDesc
   area segDrible
      begin = "12s"
   end
   area segPhoto
      begin = "41s"
   end
   area segIcon
      begin = "45s"
      end = "51s"
   end
   bounds
end
media choro
   src = "media/choro.mp4"
   rg = audioReg
end
media drible
   src = "media/drible.mp4"
   rg = dribleReg
end
media photo
   src = "media/photo.png"
   rg = photoReg
   explicitDur = "5s"
end
media icon
   src = "media/icon.png"
   rg = iconReg
end
media shoes
   src = "media/shoes.mp4"
   rg = shoesReg
   explicitDur = "6s"
end
```

``` Lua
region screenReg
   width = "100%" height = "100%"
   zIndex = "2"
   region iconReg
      left = "87.5%" top = "11.7%"
      width = "8.45%" height = "6.7%"
      zIndex = "3"
   end
   region = shoesReg
      left = "15%" top = "60%"
      width = "25%" height = "25%"
      zIndex = "3"
   end
end
```

``` Lua
onBegin animation do
   start background and choro
      delay = "5s"
   end
end
onEnd animation do
   stop background and choro end
end
onBegin animation.segIcon do
   start icon end
end
onSelection.RED icon do
   set animation.bounds
      var = "5%, 6.67%, 45%, 45%"
   end
   start shoes end
   stop icon end
end
```

``` HTML
<ncl id="syncEx" xmlns="http://www.ncl.org.br/NCL3.0/EDTVProfile">
<head>
<connectorBase>
<causalConnector id="onBeginStart_delay">
<connectorParam name="delay"/>
<simpleCondition role="onBegin"/>
<simpleAction role="start" delay="$delay" max="unbounded"
qualifier="par"/>
</causalConnector>
<causalConnector id="onBeginStart">
<simpleCondition role="onBegin"/>
<simpleAction role="start" max="unbounded" qualifier="par"/>
</causalConnector>
<causalConnector id="onEndStop">
<simpleCondition role="onEnd"/>
<simpleAction role="stop" max="unbounded" qualifier="par"/>
</causalConnector>
</connectorBase>
59</head>
<body>
<port id="entry" component="animation"/>
<media id="animation" src="../media/animGar.mp4">
<area id="segDrible" begin="12s"/>
<area id="segPhoto" begin="41s"/>
<property name="width" value="100%"/>
<property name="heigth" value="100%"/>
<property name="zIndex" value="2"/>
</media>
<media id="choro" src="../media/choro.mp4"/>
<media id="drible" src="../media/drible.mp4">
<property name="left" value="5%"/>
<property name="top" value="6.7%"/>
<property name="width" value="18.5%"/>
<property name="heigth" value="18.5%"/>
<property name="zIndex" value="3"/>
</media>
<media id="photo" src="../media/photo.png">
<property name="left" value="5%"/>
<property name="top" value="6.7%"/>
<property name="width" value="18.5%"/>
<property name="heigth" value="18.5%"/>
<property name="zIndex" value="3"/>
<property name="explicitDur" value="5s"/>
</media>
<link
id="lMusic" xconnector="onBeginStart_delay">
<bind role="onBegin" component="animation"/>
<bind role="start" component="choro">
<bindParam name="delay" value="5s"/>
</bind>
</link>
<link
id="lDrible" xconnector="onBeginStart">
<bind role="onBegin" component="animation"
interface="segDrible"/>
<bind role="start" component="drible"/>
</link>
<link
id="lPhoto" xconnector="onBeginStart">
<bind role="onBegin" component="animation" interface="segPhoto"/>
<bind role="start" component="photo"/>
</link>
<link id="lEnd" xconnector="onEndStop"><bind role="onEnd" component="animation"/>
<bind role="stop" component="choro"/>
</link>
</body>
</ncl>
```

