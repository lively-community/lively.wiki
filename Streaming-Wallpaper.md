<img src="https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/resources/wallpaper_yt.gif" width="450" height="250"/>

Lively can play video streams as wallpaper.

### Updating youtube-dl
mpv player and [youtube-dl](https://github.com/ytdl-org/youtube-dl/releases) are used to play video streams.
1. Download the latest version of youtube-dl software.
2. Close any running video wallpapers.
3. Navigate to Lively install location.
* For non-admin install:

  `C:\Users\<UserName>\AppData\Local\Programs\Lively Wallpaper\`

* For admin install:

  `C:\Program Files (x86)\Lively Wallpaper\`

4. Goto `\plugins\mpv\` folder and copy the `youtube-dl.exe` file to this location.
5. Make sure "Detect Streams" is checked in Lively Settings -> Wallpaper > Stream
6. Simply drag and drop the video website address into lively window to set as wallpaper.
7. To adjust video quality, Lively Settings -> Wallpaper > Stream -> Video Quality.

#### Problems?
1. youtube-dl requires [Microsoft Visual C++ 2010 ](https://www.microsoft.com/en-US/download/details.aspx?id=5555) to run, install it if its not working.
2. Update the youtube-dl binary.
3. Still not working?
mpv player and youtube-dl are projects I'm not officially affiliated with, if you find issues make a bug report directly to its developers.