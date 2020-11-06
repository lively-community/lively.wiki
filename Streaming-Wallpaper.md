Lively can play video streams using the web browser.

**Simply drag and drop the video website address into lively window to set as wallpaper.**

Alternatively mpv player and youtube-dl can be used to play video streams.

### mpv player Setup
Download the latest version of youtube-dl software and close any running video wallpapers, navigate to lively install location `plugins/libMPVPlayer/lib` and copy the youtube-dl.exe file to this location.

(Make sure detect "Detect Streams" is checked in Settings -> Wallpaper > Stream")

To adjust video quality, Settings -> Wallpaper > Stream -> Video Quality.

(Player will restart to apply new settings if already running.)

#### Problems?
1. youtube-dl requires [Microsoft Visual C++ 2010 ](https://www.microsoft.com/en-US/download/details.aspx?id=5555) to run, install it if its not working.
2. Download the latest version of youtube-dl binary and close any running video wallpapers, navigate to lively install location `plugins/libMPVPlayer/lib` and replace youtube-dl.exe with the newly downloaded one.

3. Still not working?
mpv player and youtube-dl are projects I'm not officially affiliated with, if you find issues with the software make a bug report directly.