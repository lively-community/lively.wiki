**//note: article under contruction, coming soon release v0.8**

You can interact with web wallpaper through lively events, to set it up
### Supported controls
* Slider
```javascript
//LivelyProperties.json in wallpaper path
 {
  "rainIntensity": {
    "max": 100,
    "min": 0,
    "tick": 25,
    "text": "Intensity",
    "type": "slider",
    "value": 43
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
}
```
* Textbox
```javascript
{
 "apiKey": {
   "text" : "Enter API Key",
   "type" : "textbox",
   "value" : "Enter text"
  }
}
```
* Dropdown Box
```javascript
{
  "imgSelect": {
    "type": "dropdown",
    "value": 1,
    "text": "Image",
    "items": [
      "City",
      "Mountain",
      "Forest",
      "Leaves"
    ]
  }
}
```
* Button
```javascript
"btnOK" : {
 "text" : "Click the OK button",
 "type" : "button",
 "value" : "OK"
 }
}
```
* Label
```javascript
{
 "label1": {
  "type": "label",
  "value": "This is a title"
  }
}
```
* Color Picker
```javascript
 {
  "overlayColor": {
    "text": "Overlay Color",
    "type": "color",
    "value": "#C0C0C0"
  }
}
```
* Checkbox
```javascript
{
  "postProcessingChk": {
    "type": "checkbox",
    "value": true,
    "text": "Post Processing"
  }
}
```
