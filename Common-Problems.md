### Lively crashed, how do I share my problem?
First launch lively again - this will create the necessary error information files for you to share, you will be prompted with a message asking weather to _restore previously running wallpaper_, best to choose **No** if you are unsure what caused the crash. 

For every crash, the error information log file will be found under folder:

`Documents/Lively Wallpaper/ErrorLogs`

Share the log file(s) in Errorlogs folder with detailed information on steps you took when the crash happened by either creating an [Issue](https://github.com/rocksdanister/lively/issues) on github (recommended) / sending email / social media.

### Windows protected your pc (Smart screen warning)?
Click **More info** => **run anyway**

### Screensaver/Display-sleep not working?
Open windows media player rightclick empty area top - > Tools - > Options and then select Allow screen saver during playback.

or

 change videoplayer to Mediakit.

### Laptops/systems with multiple gpu?
Windows by default might use the igpu/weaker gpu instead of the main gpu; although not a problem for simple video wallpapers, this can be limiting if you try running some fancy 3d web wallpapers. Make sure to change this settings in windows/driver control panel (both `livelywpf.exe` & `Documents/Lively Wallpaper/external/cef/LivelyCefSharp.exe` needs to be set to use main gpu) or leave it as it is if you are satisfied by the performance.

### Web wallpapers not working?
Install latest Visual C++ Redistributable: [vc_redist.x86.exe](https://aka.ms/vs/16/release/vc_redist.x86.exe)

### Web Audio Reactive wallpapers not working?
1. Open sound output properties
2. Open Advanced tab
3. In Signal Enhancements, uncheck Enable audio enhancements & apply.

### Video is glitchy?
Change videoplayer from Mediafoundation to Directshow or mpv, install the codec & set hardware decoder to "**None/Software**".
Follow complete instructions on [Video Guide.](https://github.com/rocksdanister/lively/wiki/Video-Guide)

### AMD GPU?
Current amd driver's for some gpu (5700?) have issue with hardware acceleration on chromium based browsers;  web based wallpapers might cause system instability/issues, better to stick with video wallpapers.

### UI is glitchy/laggy?
The UI lag is something I noticed in certain systems. Its when the gpu downclocks too much playing video thinking there is no load but the lively ui is fully gpu accelerated, resulting in laggy performance. 

You can turn off UI HW Acceleration by closing lively, open: 

> Documents/Lively Wallpaper/SaveData/lively_config.json

Change **UiDisableHW** to **true**, save & reopen lively.

_(alternatively always running gpu in fullperformance mode is also a fix, not recommended.)_
### Antivirus warning/ Files missing?
Some antivirus software's heuristics system will report lively as virus depending on its sensitivity, not a lot I can do here. 

**If you still wish to proceed exclude lively folder & exe in the antivirus software settings.**
 
Lively is fully opensource, meaning the whole [code](https://github.com/rocksdanister/lively) is visible to anyone - you are free to audit/ build the software.

