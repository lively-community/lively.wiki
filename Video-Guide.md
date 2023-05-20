<img src="https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/resources/wallpaper_video.gif" width="450" height="250"/>

Lively can play any video files as system wallpaper.

**Windows N/KN/Education** systems require installation of [additional codecs](https://www.codecguide.com/windows_media_codecs.htm) for video playback.

## Video Player Setup
![Screenshot 2023-05-20 144455-mh bak](https://github.com/rocksdanister/lively/assets/17554161/bcccd709-ebe5-44a2-a04e-f98c93a5ce6c)

Currently lively supports these video players:
* [Mpv](https://github.com/rocksdanister/lively/wiki/Video-Guide#mpv)
* [Vlc](https://github.com/rocksdanister/lively/wiki/Video-Guide#vlc)
* [Windows Media Foundation (wmf)](https://github.com/rocksdanister/lively/wiki/Video-Guide#windows-media-foundation-wmf)

In settings player can be changed.

#### Mpv
This is the **default** and **recommended** player; uses the official mpv player build.

Custom configuration file can be used, create `mpv.conf` file in: 

`<Lively install location>\plugins\mpv\portable_config\`

or application data folder:

Installer: `C:\Users\<UserName>\AppData\Local\Lively Wallpaper\Mpv\portable_config\`

Windows store: `%LocalAppData%\Packages\12030rocksdanister.LivelyWallpaper_97hta09mmv6hy\LocalCache\Local\Lively Wallpaper\Mpv\portable_config\`

and follow the [manual](https://mpv.io/manual/master/) for mpv commands.

It is also possible to implement [Lively Properties](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction) with mpv commands for real-time customization. 

**Default LivelyProperty** is used if no user defined one is present in the wallpaper media folder:

```json
{
  "saturation": {
    "max": 100,
    "min": -100,
    "tick": 200,
    "text": "Saturation",
    "type": "slider",
    "value": 0
  },
   "hue": {
    "max": 100,
    "min": -100,
    "tick": 200,
    "text": "Hue",
    "type": "slider",
    "value": 0
  },
  "brightness": {
    "max": 100,
    "min": -100,
    "tick": 200,
    "text": "Brightness",
    "type": "slider",
    "value": 0
  },
   "contrast": {
    "max": 100,
    "min": -100,
    "tick": 200,
    "text": "Contrast",
    "type": "slider",
    "value": 0
  },
  "gamma": {
    "max": 100,
    "min": -100,
    "tick": 200,
    "text": "Gamma",
    "type": "slider",
    "value": 0
  },
   "speed": {
    "max": 5,
    "min": 0.25,
    "tick": 10,
    "step": 0.01,
    "text": "Speed",
    "type": "slider",
    "value": 1
  },
   "mute": {
    "type": "checkbox",
    "value": false,
    "text": "Mute"
  }
}
```

#### Vlc
Uses official vlc player build.

[Setup instructions](https://youtu.be/8vgrsoBGoHI?t=88)

(Still under development.)

#### Windows Media Foundation (wmf)
Download latest [release](https://github.com/rocksdanister/lively/releases/download/v2.0.6.1/lively_wmf.zip) and extract the files to `<Lively install location>\plugins\wmf` folder.

In Settings select Wallpaper -> Video player -> wmf
