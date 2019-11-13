## System Requirement
* OS: Windows 10, 8.1, 7
* Processor: Intel i3 or equivalent
* Memory: 2048 MB RAM 
* Graphics: HD Graphics 3000 or above  
* DirectX: Version 10 or above  
* Storage: 512 MB available space
 
Check the [Performance](https://github.com/rocksdanister/lively/wiki/Performance) page for additional information.
## Setup
Lively is portable(require no installation & administrator rights), just extract the .zip file & open livelywpf.exe

If enabled make sure to uncheck "Run on System start" to delete entry before uninstalling or delete the shortcut in the windows startup folder.

### Windows settings
Open “This PC”(My Computer)-> Right-click empty area -> Properties -> Advanced System Settings -> Performance -> Settings-> Enable "Animate controls and elements inside windows" & Apply.

For windows 7 just enable "Adjust for best appearance" & Save.

Certain video features require additional codec installation, [Check the video guide.](https://github.com/rocksdanister/lively/wiki/Video-Guide)

### High Contrast Mode
High contrast mode in windows disables certain visual features, Lively will not be able to play wallpaper behind desktop icons if this windows feature is enabled.

As a workaround I added an option to render the windows as bottom-most(infront of icons).

This feature was a last minute addition, have some weird behaviors that need fixing, if you want to try it then: 
Open & close lively, goto:

_Savedata/lively_config.json_ & Set WallpaperRendering to 1, save & open lively.
