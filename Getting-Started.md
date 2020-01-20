## System Requirement
* OS: Windows 10, 8.1
* Processor: Intel i3 or equivalent
* Memory: 2048 MB RAM 
* Graphics: HD Graphics 3000 or above  
* DirectX: Version 10 or above  
* Storage: 512 MB available space
 
Check the [Performance](https://github.com/rocksdanister/lively/wiki/Performance) page for additional information.
## Setup
Default installation of lively does not require administrator rights (recommended). 

While installing you will get option to select components to install; Lite version of lively only takes 40mb disk space.

Plugins & wallpapers are located at user's
> Documents/Lively Wallpaper

folder.

When uninstalling user will be prompted weather to delete this folder or not.

### Windows settings
Open “This PC”(My Computer)-> Right-click empty area -> Properties -> Advanced System Settings -> Performance -> Settings-> Enable "Animate controls and elements inside windows" & Apply.

For windows 7 just enable "Adjust for best appearance" & Save.

Certain video features require additional codec installation, [Check the video guide.](https://github.com/rocksdanister/lively/wiki/Video-Guide)

### High Contrast Mode
High contrast mode in windows disables certain visual features, Lively will not be able to play wallpaper behind desktop icons if this windows feature is enabled.

As a workaround I added an option to render the windows as bottom-most(infront of icons).

This feature was a last minute addition, have some weird behaviors that need fixing, if you want to try it then 
Open & close lively, goto:

_Savedata/lively_config.json_ & Set WallpaperRendering to 1, save & open lively.
