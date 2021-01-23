### Commands
**This article is under contruction.**
#### Play
Control wallpaper playback state.

```control --play <state>```

state: `true/false` - play/pause wallpapers.

#### Volume
Set global wallpaper audio volume.
```control --volume <volume-level>```

volume-level: 0-100.

#### Set Wallpaper
```setWallpaper --file <file-path> --monitor <monitor-id>```


#### Close Wallpaper
Closes the running wallpaper on the given screen, if `screen-id`  is -1 then all wallpapers are closed.

```control --close <screen-id>```

screen-id: The screen number as seen in Lively control panel.

#### Desktop Icon
Control desktop icon visibility.

```--showIcons <state>```

state: true/false - show/hide desktop icons.

#### Open Application
Open Lively main application.

```--showApp <state>```

state: true/false - open/minimize Lively tray application.

 