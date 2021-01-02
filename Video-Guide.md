## Video Wallpaper
Lively can play any video files as system wallpaper.

**Windows N/KN** systems require installation of [additional codecs](https://www.codecguide.com/windows_media_codecs.htm) for video playback.

## Video Player Setup
Currently lively supports these videoplayers for wallpaper:
* Windows Media Foundation (wmf)
* libMPV
* libVLC

In settings videoplayer can be switched realtime during playback.

### Microsoft Media Foundation (wmf)
Use built in windows video player.

Not recommended due to being limited features and not updated.

### libMPV
Uses [mpv player](https://github.com/mpv-player/mpv) engine.

**libMPV (External)** is the **default** and **recommended player**; external means it is a separate program controlled by lively.

External player is recommended for stability reasons, if the player program encounter a problem this does not cause lively or remaining wallpapers to crash.

Custom mpv configuration file can be used by creating the file in (require Lively v1.1.3 or above):

`C:\Users\<UserName>\AppData\Local\Lively Wallpaper\mpv\mpv.conf`

It is also possible to implement [LivelyProperties](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction) for real-time customisation, documentation will be updated with more information.

[Default](https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/src/livelywpf/libMPVPlayer/api/LivelyProperties.json) LivelyProperty is used if no user defined one is present.

### libVLC
Uses [vlc player](https://github.com/videolan/libvlcsharp) engine.

libVLC (External) means the player is a separate program controlled by lively.

Lively dose not include this player plugin by default, separate download is required:
1. Download libVLCPlayer.zip from latest [release.](https://github.com/rocksdanister/lively/releases)
2. Make new folder `<Lively install location>\plugins\libVLCPlayer` and extract the zip contents.
3. Switch videoplayer to libVLC or libVLC(External) in Lively settings -> Wallpapers -> Video Player.

