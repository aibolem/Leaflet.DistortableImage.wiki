https://github.com/aibolem/Leaflet.DistortableImage/wiki/

This wiki is still growing, feel free to participate!

Existing pages so far:
* [[awikile_h Adding a Custom Action to the Toolbar]]
* [[awikile_h Additional Components]]
* [[awikile_h singleclick event]]
* [[awikile_h SVG Icon System]]
* [[awikile_h Testing]]
* [[awikile_h Toolbar Actions and Keybindings]]


```var imageBounds=[```

https://www.wrld3d.com/wrld.js/v0.1.1335/docs/leaflet/L.ImageOverlay/

```
useEffect(() => {
      if (map && layer) {
        layer.addTo(map);
        layer.setOpacity(0.7);
      }
    }, [layer]);
```

https://github.com/publiclab/Leaflet.DistortableImage/issues/1391

# [Opacity](https://stackoverflow.com/questions/39117678/setting-image-transparency-using-leaflet)

```
function imageStyle(){

        return{ opacity:0.5,}   
                }       
var imageBounds=[
 [-22.0,22.5],
 [-26.18,25.452]
 ]
var imageLayer=L.imageOverlay(imageUrl,imageBounds).addTo(map);
//imageLayer.setOpacity( 0.5);
```


# OR

```
L.imageOverlay(imageUrl, imageBounds, {opacity: 0.5}).addTo(map);

```