#### Having a problem, how do I get help / How to retrieve log files?
Goto Lively settings (Gear icon) -> Misc. -> Log File

or alternatively open logs folder in Lively's data folder:
 
`C:\Users\<UserName>\AppData\Local\Lively Wallpaper\logs`
 
Share the file(s) along with more information by creating a [new Issue](https://github.com/rocksdanister/lively/issues) if its a problem or [discussion](https://github.com/rocksdanister/lively/discussions) if its a question.

#### Lively keeps crashing on start/performance overlay visible?
Do you have any fps overlay software like Rivatuner statistics server(RTSS) from msi afterburner or equivalent on system? 

If yes then add reduce the detection in RTSS to low, if that does not work then add exceptions to the following programs:

For Lively installer v1.0:
* `<install_location>/livelywpf.exe`
* `<install_location>/plugins/cef/LivelyCefSharp.exe`
* `<install_location>/plugins/mpv/mpv.exe`

For Windows store Lively v2.0:
* `<install_location>/Lively.UI.WinUI.exe`
* `<install_location>/Build/Plugins/Cef/Lively.PlayerCefSharp.exe`
* `<install_location>/Build/Plugins/Mpv/mpv.exe`

#### Windows protected your pc (Smart screen warning)?
Click **More info** -> **run anyway**

#### .Net Core required message?
Install [.NET Core 6 x86 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.5-windows-x86-installer)

#### Video wallpapers (Example: Eternal Light) not working?
If your Windows version is N/KN additional codec installation is required: https://www.codecguide.com/windows_media_codecs.htm

Otherwise create a bug report.

#### Screensaver/Display-sleep not working?
Make sure selected videoplayer is mpv.

#### Laptops/systems with multiple gpu?
Windows by default may use the igpu/weaker gpu instead of the main gpu.

If performance is too slow make sure to change the gpu in windows/driver control panel for the following programs:
* `<install_location>/livelywpf.exe`
* `<install_location>/plugins/cef/LivelyCefSharp.exe`
* `<install_location>/plugins/mpv/mpv.exe`

#### Desktop Window Manager(DWM) high cpu usage?
If you have multiple monitors, make sure they are all connected and using the same gpu.

#### Web wallpapers not working?
Install latest Visual C++ Redistributable: [vc_redist.x86.exe](https://aka.ms/vs/16/release/vc_redist.x86.exe)

#### Can I login to websites?
Yes its possible, follow these [steps.](https://github.com/rocksdanister/lively/issues/10#issuecomment-696098947)

Starting in June 2019 Google blocks logins from CEF based browsers to Google Services, this includes Gmail, Drive, Docs etc..

#### Antivirus warning/ Files missing?
Some antivirus software's heuristics system will report lively as virus depending on its sensitivity, not a lot I can do here. 

_If you still wish to proceed exclude lively folder & exe in the antivirus software settings._
 
Lively is fully opensource, meaning the whole [code](https://github.com/rocksdanister/lively) is visible to anyone - you are free to audit/ build the software.

