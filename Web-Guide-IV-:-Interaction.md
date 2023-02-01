## Contents
* [Mouse & Keyboard](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#mouse--keyboard)
* [Lively Properties](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#lively-properties)
* [Controls](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#controls)
  * [Slider](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#slider)
  * [Textbox](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#textbox)
  * [Dropdown](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#dropdown)
  * [Folder Dropdown](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#folder-dropdown)
  * [Button](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#button)
  * [Label](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#label)
  * [Color Picker](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#color-picker)
  * [Checkbox](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#checkbox)
* [JSON Schema](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#json-schema)

## Mouse & Keyboard
Desktop does not forward mouse and keyboard input to wallpapers, so Lively is doing it instead.

Lively **v1.1.9** onwards supports keyboard input, by default only mouse is enabled and keyboard can be enabled by:

`Lively settings -> Wallpaper ->Interaction -> Wallpaper Input -> Keyboard`

when `Keyboard` is selected, mouse input is also enabled.

**Note:**
[Application](https://github.com/rocksdanister/lively/wiki/Application-Wallpaper) wallpapers can create their input hooks, so disabling input does not guarantee input to be disabled for them.

## Lively Properties
<img src="https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/resources/main_preview.gif" width="450" height="250"/>

Recommended and persistent way to interact with webpage wallpapers is via LivelyProperty API.
#### Why use lively properties?
1. Saves values on disk, next time you open the wallpaper this settings will be **restored**.
2. Supports **multiple displays**, each display will have its own properties & will be restored accordingly.
3. Has **Restore Default** option which resets all user modified values to default value the wallpaper came with.
4. Its super **easy** to setup and most of the work is done for you already.
5. Works across different wallpaper layouts - span, duplicate and perscreen with each layout having its own property file.
6. Can be paired with other Lively features like [commandline control.](https://github.com/rocksdanister/lively/wiki/Command-Line-Controls#customize-wallpaper)
6. Officialy maintained and supported by Lively.

#### To set it up:
1. Make sure installed version of Lively is **v0.8** or above.
2. Create **LivelyProperties.json** text file in wallpaper location, lively will generate menu's based on this file.
3. In the webpage write `livelyPropertyListener(name, val)` event function, this will be called everytime user interacts with the menu.
4. Once wallpaper is launched right-click it in gallery and select `Customise`

Example:
```json
//LivelyProperties.json in wallpaper path
 {
  "property1Class": {
    "max": 100,
    "min": 0,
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
```js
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
* Lively will make a copy of the LivelyProperties.json file and make modification to the copy only, so inorder to update the copy with the source folder file click on **Restore Default.**
* **livelyPropertyListener** is called once when page is loaded to initialize webpage based on the **value** field in 
LivelyProperties.json
* This is a one way communication, as the user interacts with gui the **value** field in json is updated; restoring the settings next time wallpaper is launched.
* All the fields are **required**, follow the syntax provided below.

## Controls

#### Slider

> **Returns**: Integer.
```json
//LivelyProperties.json in wallpaper path
 {
  "rainIntensity": {
    "max": 100,
    "min": 0,
    "step": 0.01,
    "text": "Intensity",
    "type": "slider",
    "value": 43
  }
}
```
#### Textbox

> **Returns**: String.

Event is called each time a key is pressed.
```json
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
```json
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
#### Folder Dropdown
Scans the given folder & populate the dropdown list automatically.
> **Returns**:  Relative file location if file exists, null otherwise.
```json 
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
* (sometimes) Wallpaper needs to be reloaded if folder contents change.
#### Button

> **Returns**: value String.
```json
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
```json
{
 "label1": {
  "type": "label",
  "value": "This is a title"
  }
}
```
#### Color Picker

> **Returns**: hex color string starting with #
```json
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
```json
{
  "postProcessingChk": {
    "type": "checkbox",
    "value": true,
    "text": "Post Processing"
  }
}
```

#### JSON Schema
JSON Schema for Lively Properties can be found [here](https://github.com/rocksdanister/lively/tree/core-separation/schemas) and [JSON Schema Store](https://www.schemastore.org/json/)