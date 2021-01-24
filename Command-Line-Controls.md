## Instruction
**This article is under construction, subject to change and this feature is not implemented yet.**

Lively can be controlled with command line arguments. 

This allows you to interact with Lively through scripts or third party applications like Rainmeter.

Make sure Lively is already running and then send the commands through its executable.

(You can download the messenger application which has `--help` documentation and set it as environment variable to globally refer it.)

Example, the wallpaper music can by muted by running the following command:

`livelywpf.exe control --volume 0`

## Commands

### Play
Control wallpaper playback state.

```control --play <state>```

state: `true/false` - play/pause wallpapers.

### Volume
Set global wallpaper sound level.

```control --volume <volume-level>```

volume-level: Number in the range 0-100.

### Close Wallpaper
Closes the running wallpaper on the given screen, if `screen-id`  is -1 then all wallpapers are closed.

```control --close <screen-id>```

screen-id: The screen number as seen in Lively control panel.

### Set Wallpaper
```setWallpaper --file <file-path> --monitor <screen-id>```

screen-id: (optional) The screen number as seen in Lively control panel.

file-path: Folder containing LivelyInfo.json project file.

###### Example:
```setWallpaper --file "C:\Users\rocks\AppData\Local\Lively Wallpaper\Library\wallpapers\xyz"```

Set wallpaper to primary screen.

```setWallpaper --file "C:\Users\rocks\AppData\Local\Lively Wallpaper\Library\wallpapers\xyz" ---monitor 1```

Set wallpaper to screen 1.

### Desktop Icon
Control desktop icon visibility.

```--showIcons <state>```

state: true/false - show/hide desktop icons.

### Open Application
Open Lively main application.

```--showApp <state>```

state: true/false - open/minimize Lively tray application.

### Customise Wallpaper
Customise wallpaper property.

```customiseWallpaper --monitor <screen-id> --property <arg>```

screen-id: The screen number as seen in Lively control panel.

arg: LivelyProperty.json argument, format `"keyValue=value"`. 

###### Example:

To change the color control:
```json
   "backgroundColor": {
    "text": "Overlay Color",
    "type": "color",
    "value": "#C0C0C0"
  }
```

`customiseWallpaper --monitor 1 --property "backgroundColor=#ff0000"`

To change the file in folderDropdown control: 
```json
   "imgSelect": {
    "type": "folderDropdown",
    "value": "image3.jpg",
    "text": "Image",
    "filter": "*.jpg|*.png",
    "folder": "wallpapers"
  }
```

`customiseWallpaper --monitor 1 --property "imgSelect=image1.jpg"`

###### Special cases:
Reset properties: `"lively_default_settings_reload=true"`

Button press: `"button_name=true"`
 