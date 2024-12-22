## Picture Wallpapers
Lively can play animated gifs as system wallpaper.

Regular picture files (jpeg, png ...) are also supported so that you can manage all your wallpapers in one place!

### Gif Player Setup
Currently lively supports these gif players:
* [Mpv](https://github.com/rocksdanister/lively/wiki/GIF-Guide#mpv)
* [Win10](https://github.com/rocksdanister/lively/wiki/GIF-Guide#win10)

<img width="500" src="https://github.com/rocksdanister/lively/assets/17554161/ead287e7-eb82-40cb-8085-ecced02e44b3">

In settings player can be changed.

#### Mpv
This is the default and recommended player; uses the official mpv player build.

[Integer/Nearest-neighbor interpolation](https://en.wikipedia.org/wiki/Image_scaling#Algorithms) is used for improved GIF sharpness.

Custom configuration file can be used, create `mpv.conf` file in: 

`<Lively install location>\plugins\mpv\portable_config\`

or application data folder:

Installer: `C:\Users\<UserName>\AppData\Local\Lively Wallpaper\Mpv\portable_config\`

Windows store (paste this path to explorer addressbar) : `%LocalAppData%\Packages\12030rocksdanister.LivelyWallpaper_97hta09mmv6hy\LocalCache\Local\Lively Wallpaper\Mpv\portable_config\`

and follow the [manual](https://mpv.io/manual/master/) for mpv commands.

It is also possible to implement [Lively Properties](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#video-player) with mpv commands for real-time customization. 

#### Win10
Uses native Windows image control.

(Still under development.)

## Note
For best performance GPU decode (dedicated video hardware) is used to render the wallpaper, if you experience any stability issues then turn this feature off.
