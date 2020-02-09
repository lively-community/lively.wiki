## Video Wallpaper
Lively can play any video files as system wallpaper, navigate to Type & select Video to set video as wallpaper.

Turn any of these media files into wallpaper:-

_(*.wmv; *.3g2; *.3gp; *.3gp2; *.3gpp; *.amv; *.asf;  *.avi; *.bin; *.cue; *.divx; *.dv; *.flv; *.gxf; *.iso; *.m1v; *.m2v; *.m2t; *.m2ts; *.m4v;*.mkv; *.mov; *.mp2; *.mp2v; *.mp4; *.mp4v; *.mpa; *.mpe; *.mpeg; *.mpeg1; *.mpeg2; *.mpeg4; *.mpg; *.mpv2; *.mts; *.nsv; *.nuv; *.ogg; *.ogm; *.ogv; *.ogx; *.ps; *.rec; *.rm; *.rmvb; *.tod; *.ts; *.tts; *.vob; *.vro; *.webm")_

Lively can also stream videoclips from websites: [Streaming Guide](https://github.com/rocksdanister/lively/wiki/Youtube-Wallpaper)
## Video Player Setup
Currently lively supports these videoplayers for wallpaper:
* Microsoft Media Foundation 
* Mediakit (Directshow)
* External videoplayers: mpv

Under settings videoplayer can be switched realtime during playback, if switching fails try restarting lively.

#### Microsoft Media Foundation
Media Foundation comes installed with Windows unless you are using special version of Windows like Windows N.
If playback fails install the correct codec from
https://www.codecguide.com/windows_media_codecs.htm

Media foundation has some resolution limitation & issues in older version of windows, if having issue/want better control then switch to Mediakit.
#### Mediakit (DirectShow)
Mediakit can any mediaplayer under Directshow, you can use any external codec pack of your choice ( LAV, ffdshow, K-Lite codec pack...).

I recommend LAV, download the latest release from: https://github.com/Nevcairiel/LAVFilters/releases

LAV is very powerful, Once installed search for "LAV Video Configuration" in startmenu to access LAV settings.

I recommend changing Hardware Decoder to DXVA2 for gpu video decoding(low cpu usage), if buggy switch back to None to do cpu decoding instead.

After installing a codec, change video player to "DirectShow" in lively settings.

If Lively is playing video using LAV while settings are changed, toggle Videoplayer from Mediakit -> Mediafoundation -> Mediakit to restart player with the new settings.

#### Mpv
Use this if other players have issues on your system.

Download mpv videoplayer from: [mpv player](https://sourceforge.net/projects/mpv-player-windows/files/32bit/mpv-i686-20191215-git-2dbe33c.7z/download)

(its .7z file you will need [7-zip](https://www.7-zip.org/download.html) or [winrar](https://www.rarlab.com/download.htm) to open it)

1. Make sure Lively version is 0.4 or above.
2. Right click downloaded mpv file, 7-zip -> Extract to...
3. Open the extracted folder containing **mpv.exe** and copy everything to user's
  > Documents\Lively Wallpaper\external\mpv\ 

folder (create if does not exist.)

4. Folder structure should look like this:

> Documents\Lively Wallpaper\external\mpv\mpv.exe

etc...

5. In "Settings" under Video Player select "mpv"