## Video Wallpaper
Lively can play any video files as system wallpaper.

## Video Player Setup
Currently lively supports these videoplayers for wallpaper:
* Windows Media Foundation (wmf)
* libMPV
* libVLC

In settings videoplayer can be switched realtime during playback.

#### Microsoft Media Foundation (wmf)
Media Foundation comes installed with Windows unless you are using special version of Windows like Windows N.

If playback fails install the correct codec from:
https://www.codecguide.com/windows_media_codecs.htm

Not recommended due to being limited in features.

#### libMPV
Uses [mpv player](https://github.com/mpv-player/mpv) engine.

libMPV (External) means the player is a separate program being managed by lively.

External player is recommended for stability reasons, if the wallpaper encounter an error it does not cause lively or remaining wallpapers to crash.

Custom mpv configuration file can be used by creating the file in (Lively v1.1.3 or above):

`C:\Users\<UserName>\AppData\Local\Lively Wallpaper\mpv\mpv.conf`

#### libVLC
Uses [vlc player](https://github.com/videolan/libvlcsharp) engine.

libVLC (External) means the player is a separate program being managed by lively.

Lively dose not include this player by default, separate download is required.

