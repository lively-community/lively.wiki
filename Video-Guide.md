## Video Wallpaper
Lively can play any video files as system wallpaper.

Lively can also stream videoclips from websites: [Streaming Guide](https://github.com/rocksdanister/lively/wiki/Streaming-Wallpaper)
## Video Player Setup
Currently lively supports these videoplayers for wallpaper:
* Windows Media Foundation (wmf)
* libMPV
* libVLC

In settings videoplayer can be switched realtime during playback.

#### Microsoft Media Foundation (wmf)
Media Foundation comes installed with Windows unless you are using special version of Windows like Windows N.
If playback fails install the correct codec from
https://www.codecguide.com/windows_media_codecs.htm

Not recommended due to being outdated.

#### libMPV
Uses [mpv player](https://github.com/mpv-player/mpv) engine.

libMPV (External) means the player is a separate program being managed by lively.

This is the default and recommended videoplayer.

Custom configuration file can be used by creating the file in (Lively v1.1.3 or above):

`C:\Users\<UserName>\AppData\Local\Lively Wallpaper\mpv\mpv.conf`

#### libVLC
Uses [vlc player](https://github.com/videolan/libvlcsharp) engine.

libVLC (External) means the player is a separate program being managed by lively.

