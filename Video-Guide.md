## Video Player Setup
Currently lively supports these videoplayers for wallpaper:
* Microsoft Media Foundation 
* Mediakit (Directshow)

Under settings videoplayer can be switched realtime during playback, if switching fails try restarting lively.

#### Microsoft Media Foundation
Media Foundation comes installed with Windows unless you are using special version of Windows like Windows N.
If playback fails install the correct codec from
https://www.codecguide.com/windows_media_codecs.htm

Media foundation has some resolution limitation & issues in older version of windows, if having issue/want better control then switch to Mediakit.
#### Mediakit
Mediakit can any mediaplayer under Directshow, you can use any external codec pack of your choice ( LAV, ffdshow, K-Lite codec pack...).
I recommend LAV, download the latest release from: https://github.com/Nevcairiel/LAVFilters/releases

LAV is very powerful, Once installed search for "LAV Video Configuration" in startmenu to access LAV settings.

I recommend changing Hardware Decoder to DXVA2 for gpu video decoding(low cpu usage), if buggy switch back to None to do cpu decoding instead.

If Lively is playing video using LAV while settings are changed, toggle Videoplayer from Mediakit -> Mediafoundation -> Mediakit to restart player with the new settings.
