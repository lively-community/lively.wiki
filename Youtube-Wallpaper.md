Using mpv player and youtube-dl lively can play video streams from video streaming websites.

**Simply drag and drop the video website address into lively window to set as wallpaper.**

(Make sure detect "Detect Streams" is checked in Settings -> Wallpaper > Stream")

To adjust video quality, Settings -> Wallpaper > Stream -> Video Quality.

(Player will restart to apply new settings if running.)

#### Problems?
##### youtube-dl requires [Microsoft Visual C++ 2010 ](https://www.microsoft.com/en-US/download/details.aspx?id=5555) to run, install it if its not working.

##### Try updating youtube-dl:
Download the latest release(youtube-dl.exe) from: [youtube-dl](https://github.com/ytdl-org/youtube-dl/releases)

Make sure to close any running  video wallpaper, goto lively install location `plugins/libMPVPlayer/lib` and replace youtube-dl.exe with the newly downloaded one.

[mpv](https://github.com/mpv-player) and [youtube-dl](https://github.com/ytdl-org/youtube-dl) are projects I'm not officially affiliated with, if you find issues with the software make a bug report directly.