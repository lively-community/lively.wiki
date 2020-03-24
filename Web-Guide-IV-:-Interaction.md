**v0.9.5** onwards Lively supports mouse inputs, just interact using the mouse cursor as you normally do.

**Another way** to interact with web wallpaper is through lively events, to set it up:
1. Make sure installed version of Lively is **v0.8** or above.
2. Create **LivelyProperties.json** text file in wallpaper location, lively will generate menu's based on this file.
3. In the webpage write `livelyPropertyListener(name, val)` event function, this will be called everytime user interacts with the menu.
4. Once wallpaper is launched you will get a **Customise Wallpaper** button in Lively window & system-tray to access the menu.

Example:
```javascript
//LivelyProperties.json in wallpaper path
 {
  "property1Class": {
    "max": 100,
    "min": 0,
    "tick": 25,
    "text": "Property 1",
    "type": "slider",
    "value": 43 
  },
  "color1Class": {
    "text": "Color 1",
    "type": "color",
    "value": "#C0C0C0"
  }
}
```
```javascript
//inside the html, lively event.
function livelyPropertyListener(name, val)
{
    // or switch-case...
    if(name =="property1Class")
    {
      console.log(val); //43
    }
    else if(name =="color1Class")
    {
      console.log(val); //#C0C0C0
    }
}
```
You can check out the [Raindrop project](https://github.com/rocksdanister/shadertoy-heartfelt) for a complete example.

Note:
* The class names should start with **lowercase** letter.
* **livelyPropertyListener** is called once when page is loaded to initialize webpage based on the **value** field in 
LivelyProperties.json
* This is a one way communication, as the user interacts with gui the **value** field in json is updated; restoring the settings next time wallpaper is launched.
* All the fields are **required**, follow the syntax provided below.
* Error/Debug log is saved as **debug.log** located at **external/cef/** folder.
### Supported controls
* [Slider](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#slider)
* [Textbox](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#textbox)
* [Dropdown](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#dropdown)
* [Folder Dropdown](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#folder-dropdown)
* [Button](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#button)
* [Label](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#label)
* [Color Picker](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#color-picker)
* [Checkbox](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#checkbox)
#### Slider

> **Returns**: Integer.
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
#### Textbox

> **Returns**: String.

Event is called each time a key is pressed.
```javascript
{
 "apiKey": {
   "text" : "Enter API Key",
   "type" : "textbox",
   "value" : "Text here"
  }
}
```
#### Dropdown

> **Returns**: item array index, starting from 0
```javascript
{
  "imgSelect": {
    "type": "dropdown",
    "value": 1, //mountain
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
#### Folder Dropdown
Scans the given folder & populate the dropdown list automatically.
> **Returns**:  Relative file location if file exists, null otherwise.
``` 
{
"imgSelect": {
    "type": "folderDropdown",
    "value": "forest.jpg",
    "text": "Image",
    "filter": "*.jpg|*.png",
    "folder": "textures"
  }
```
Note: 
* Require Lively version 0.8.7 or above.
* Only works for directory within parent html file.
* Only the given folder is scanned, inner directories are ignored.
* Wallpaper needs to be reloaded if folder contents change.
#### Button

> **Returns**: value String.
```javascript
{
"btnOK" : {
 "text" : "Click the OK button",
 "type" : "button",
 "value" : "OK"
 }
}
```
#### Label

> **Returns**: value String.
```javascript
{
 "label1": {
  "type": "label",
  "value": "This is a title"
  }
}
```
#### Color Picker

> **Returns**: hex color string starting with #
```javascript
 {
  "overlayColor": {
    "text": "Overlay Color",
    "type": "color",
    "value": "#C0C0C0"
  }
}
```
#### Checkbox

> **Returns**: true or false.
```javascript
{
  "postProcessingChk": {
    "type": "checkbox",
    "value": true,
    "text": "Post Processing"
  }
}
```
