Lively can play video streams as wallpaper.

## Not working?
Try the following:
1. Download the latest version of [yt-dlp](https://github.com/yt-dlp/yt-dlp/releases) software.
2. Close any running video wallpapers.
3. Navigate to Lively install location.
* For non-admin install:

  `C:\Users\<UserName>\AppData\Local\Programs\Lively Wallpaper\`

* For admin install:

  `C:\Program Files (x86)\Lively Wallpaper\`

4. Open `\plugins\mpv\` folder, rename `yt-dlp` to `youtube-dl` and copy the file to this location.
5. Close and re-open Lively, make sure "Detect Streams" is checked in Lively Settings -> Wallpaper > Stream
6. Simply drag and drop the video website address into lively window to set as wallpaper.
* If you did the above steps correctly, after restarting the application stream quality settings should be visible:

  `Lively Settings -> Wallpaper > Stream -> Video Quality.`

### Note
This is mainly intended for live streams and will consume internet data.