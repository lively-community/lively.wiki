## GIF Wallpaper
Lively can play any animated gifs as system wallpaper, navigate to Type & select GIF to set wallpaper. 

Gif is an old format and it has its limiation when it comes to color & file size, I find cinemagraphs, retro art style type content ideal for gif wallpaper.

## GIF Player Setup
Currently lively supports these gifplayers:
* XamlAnimatedGif (https://github.com/XamlAnimatedGif/XamlAnimatedGif)
* Mediakit (Directshow)

Gifplayer can be switched realtime, during playback under settings.

#### XamlAnimatedGif
Mostly uses cpu to playback gif, low ram usage but higher cpu usage.

#### Mediakit
Mediakit can any mediaplayer under Directshow, you can use any external codec pack of your choice ( LAV, ffdshow, K-Lite codec pack...).

I recommend LAV, download the latest release from: https://github.com/Nevcairiel/LAVFilters/releases

LAV is very powerful, Once installed search for "LAV Video Configuration" in startmenu to access LAV settings.

I recommend changing Hardware Decoder to DXVA2 for gpu video decoding(low cpu usage), if buggy switch back to None to do cpu decoding instead.

Higher ram usage, but load is more spread out between cpu & gpu depending on your codec settings.
