interact with web wallpaper.
coming soon, v0.8

**//note: article under contruction**
```javascript
//LivelyProperties.json file in wallpaper path.
 {
  "rainIntensity": {
    "max": 100,
    "min": 0,
    "tick": 25,
    "text": "Intensity",
    "type": "slider",
    "value": 43
  },
  "overlayColor": {
    "text": "Overlay Color",
    "type": "color",
    "value": "#C0C0C0"
  }
}
```
```javascript
//inside the html, lively event.
function livelyPropertyListener(name, val)
{
    if(name =="rainIntensity")
    {
      console.log(val); //43
    }
    else if(name =="overlayColor")
    {
      console.log(val); //#C0C0C0
    }
}
```