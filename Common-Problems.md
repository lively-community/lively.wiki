#### Having a problem, how do I get help/How to retrieve log files?
Open Lively's AppData folder:
 
`C:\Users\<UserName>\AppData\Local\Lively Wallpaper\`
 
(Alternatively/Store users open Lively settings page and press the button to the right-side of Wallpaper Directory to open this folder.)

Navigate to `logs` folder and share the log file(s) along with more information by filling an [Issue](https://github.com/rocksdanister/lively/issues/new/choose) if its a problem or creating a [discussion](https://github.com/rocksdanister/lively/discussions) if its a question.

#### Lively keeps crashing on start?
Do you have any fps overlay software like Rivatuner statistics server(RTSS) from msi afterburner or equivalent on system? 

If yes then add exception to lively and reduce its detection level to low, else create a new bug report.

#### Windows protected your pc (Smart screen warning)?
Click **More info** => **run anyway**

#### .Net Core required message?
Install [.NET Core 3.1 x86 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-desktop-3.1.8-windows-x86-installer)

#### Video wallpapers (Example: Eternal Light) not working?
If your Windows version is N/KN additional codec installation is required: https://www.codecguide.com/windows_media_codecs.htm

Otherwise create a bug report.
#### High Desktop Window Manager cpu usage?
If you have multiple monitors, make sure they are all connected to the same gpu.

#### Screensaver/Display-sleep not working?
Make sure selected videoplayer is mpv.

#### Laptops/systems with multiple gpu?
Windows by default might use the igpu/weaker gpu instead of the main gpu; although not a problem for simple video wallpapers, this can be limiting if you try running some fancy 3d web wallpapers. Make sure to change this settings in windows/driver control panel (both `livelywpf.exe` and `plugins/cef/LivelyCefSharp.exe` needs to be set to use main gpu.)

#### Web wallpapers not working?
Install latest Visual C++ Redistributable: [vc_redist.x86.exe](https://aka.ms/vs/16/release/vc_redist.x86.exe)

#### Fluid v2/Web Audio Reactive wallpapers not working?
1. Open sound output properties
2. Open Advanced tab
3. In Signal Enhancements, uncheck Enable audio enhancements & apply.

#### Can I login to websites?
Yes its possible, follow these [steps.](https://github.com/rocksdanister/lively/issues/10#issuecomment-696098947)

Starting in June 2019 Google blocks logins from CEF based browsers to Google Services, this includes Gmail, Drive, Docs etc..

#### Antivirus warning/ Files missing?
Some antivirus software's heuristics system will report lively as virus depending on its sensitivity, not a lot I can do here. 

**If you still wish to proceed exclude lively folder & exe in the antivirus software settings.**
 
Lively is fully opensource, meaning the whole [code](https://github.com/rocksdanister/lively) is visible to anyone - you are free to audit/ build the software.

