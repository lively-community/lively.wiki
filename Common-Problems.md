### Lively crashed, how do I share my problem?
Share the crashlog file `logfile.txt` from Local Appdata folder `C:\Users\<UserName>\AppData\Local\Lively Wallpaper\logs`
with detailed information on steps you took when the crash happened by either creating an [Issue](https://github.com/rocksdanister/lively/issues) on github (recommended) / sending email / social media.

### Lively keeps crashing on start?
Do you have any fps overlay software like Rivatuner statistics server(RTSS) from msi afterburner or equivalent on system? 

If yes then add exception to lively and reduce its detection level to low, else create a new bug report.

### Windows protected your pc (Smart screen warning)?
Click **More info** => **run anyway**

### Wallpaper icon appearing on taskbar? 
In startmenu search for "Multitasking", then Virtual Desktops > On the taskbar, show windows that are open on to Only the desktop I'm using.

### Screensaver/Display-sleep not working?
Make sure selected videoplayer is libMPV (External)

### Laptops/systems with multiple gpu?
Windows by default might use the igpu/weaker gpu instead of the main gpu; although not a problem for simple video wallpapers, this can be limiting if you try running some fancy 3d web wallpapers. Make sure to change this settings in windows/driver control panel (both `livelywpf.exe` & `plugins/cef/LivelyCefSharp.exe` needs to be set to use main gpu.)

### Web wallpapers not working?
Install latest Visual C++ Redistributable: [vc_redist.x86.exe](https://aka.ms/vs/16/release/vc_redist.x86.exe)

### Web Audio Reactive wallpapers not working?
1. Open sound output properties
2. Open Advanced tab
3. In Signal Enhancements, uncheck Enable audio enhancements & apply.

### Antivirus warning/ Files missing?
Some antivirus software's heuristics system will report lively as virus depending on its sensitivity, not a lot I can do here. 

**If you still wish to proceed exclude lively folder & exe in the antivirus software settings.**
 
Lively is fully opensource, meaning the whole [code](https://github.com/rocksdanister/lively) is visible to anyone - you are free to audit/ build the software.

