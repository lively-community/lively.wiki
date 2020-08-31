### If you are using Lively v1.0 or above then just drag and drop the url into lively window.

For Lively version older than v1.0:

Using mpv player & youtube-dl lively can play video streams from youtube & other websites as windows wallpaper.

You can also use mpv player to play local video files, under "Video Player" select "mpv".

### Setup:
#### youtube-dl
Download the latest release(youtube-dl.exe) from: [youtube-dl](https://github.com/ytdl-org/youtube-dl/releases)

youtube-dl requires [Microsoft Visual C++ 2010 ](https://www.microsoft.com/en-US/download/details.aspx?id=5555) to run, install it if its not working.

#### mpv player
Download mpv videoplayer from: [mpv player](https://sourceforge.net/projects/mpv-player-windows/files/32bit/mpv-i686-20191215-git-2dbe33c.7z/download)

(its .7z file you will need [7-zip](https://www.7-zip.org/download.html) or [winrar](https://www.rarlab.com/download.htm) to open it)

1. Make sure Lively version is 0.4 or above.
2. Right click downloaded mpv file, 7-zip -> Extract to...
3. Open the extracted folder containing **mpv.exe** and copy everything to user's
  > Documents\Lively Wallpaper\external\mpv\ 

folder (create if does not exist.)

4. Copy **youtube-dl.exe** into the same folder; folder structure should look like this:

> Documents\Lively Wallpaper\external\mpv\mpv.exe

> Documents\Lively Wallpaper\external\mpv\youtube-dl.exe

etc...

5. Video stream quality can be adjusted in "Settings" tab.
6. **(optional)** Can change default videoplayer for all video files to mpv in "Settings"
### How to:
Drag & drop youtube video link into lively window.

For other video sites listed goto "Type" tab & select "Streams" under web wallpaper type.

Supported sites: https://ytdl-org.github.io/youtube-dl/supportedsites.html

##### Note:
It will be your responsibility to keep youtube-dl updated, future youtube updates might break the program.

[mpv](https://github.com/mpv-player) & [youtube-dl](https://github.com/ytdl-org/youtube-dl) are projects I'm not officially affiliated with, if you find issues with the software make a bug report directly.