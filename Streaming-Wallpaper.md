Lively can play video streams using its web browser.

**Simply drag and drop the video website address into lively window to set as wallpaper.**

### mpv player setup
Alternatively mpv player and youtube-dl can be used to play video streams.
1. Download the latest version of youtube-dl software.
2. Close any running video wallpapers.
3. Navigate to lively install location `plugins/libMPVPlayer/lib` and copy the `youtube-dl.exe` file to this location.
4. Make sure detect "Detect Streams" is checked in Lively Settings -> Wallpaper > Stream
5. Simply drag and drop the video website address into lively window to set as wallpaper.
6. To adjust video quality, Lively Settings -> Wallpaper > Stream -> Video Quality.

#### Problems?
1. youtube-dl requires [Microsoft Visual C++ 2010 ](https://www.microsoft.com/en-US/download/details.aspx?id=5555) to run, install it if its not working.
2. Download the latest version of youtube-dl binary and close any running video wallpapers, navigate to lively install location `plugins/libMPVPlayer/lib` and replace youtube-dl.exe with the newly downloaded one.

3. Still not working?
mpv player and youtube-dl are projects I'm not officially affiliated with, if you find issues with the software make a bug report directly.