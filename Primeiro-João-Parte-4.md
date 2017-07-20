<<<<<<< HEAD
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
=======
# O elemento Context
>>>>>>> da571d7c3f1b8fdf4ed3a7d8ae2747c05f8bf755
