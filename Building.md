**Note: This article is under construction.**
### Requirements
Lively is built using Visual Studio Community 2019 and require:
1. .Net Core cross-platform development
2. .NET Desktop Development
3. Universal Windows Platform Development
4. .Net Core 3.1 SDK
5. Windows 10 1903 SDK

The libraries used are from nuget package manager, just restore them within visual studio.

Alternatively the list of libraries used for each project can be seen in the respective .csproj file.
```
  <ItemGroup>
    <PackageReference Include="DesktopBridge.Helpers" Version="1.2.2" />
    <PackageReference Include="LibVLCSharp.WPF" Version="3.4.7" />
    ...
  </ItemGroup>
```
Lively is a 32bit application and build is tested for only x86, so set CPU to x86 from Any CPU.

### Introduction
How is Lively drawing behind desktop icons?

https://www.codeproject.com/Articles/856020/Draw-Behind-Desktop-Icons-in-Windows-plus

https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/src/livelywpf/livelywpf/Core/SetupDesktop.cs

### Project Structure
Lively is a WPF(Windows Presentation Foundation) application hosting native UWP(Universal Windows Platform) controls using XAML Island.

The UWP controls are under `UserControls` folder.

Further read:

https://docs.microsoft.com/en-us/windows/apps/desktop/modernize/host-custom-control-with-xaml-islands

Both the videoplayer (libVLC and libMPV) and web browser (CefSharp) are separate programs, this is done for several reasons:
1. Stability - if the player program encounter a problem this does not cause lively or remaining wallpapers to crash.
2. Portability- by keeping the wallpaper player and main UI separate this allows mix and matching frameworks and more.
3. Efficiency - in the future Lively UI and Core can be made separate programs.

Currently the web browser is hosted in a separate repository and is using .net framework 4.7.2:

https://github.com/rocksdanister/lively-cef

Lively's own wallpaper plugin programs are coded to close themselves in the event Lively main program shutdown unexpectedly.

For external program .exe (Unity, godot..) wallpapers in the event Lively crashes - `livelySubProcess` is the watchdog program that terminates them and refreshes desktop; this is not required for Lively to run.

### Wallpaper Plugin
New wallpaper player/plugin can be added by implementing the `IWallpaper` interface:

https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/src/livelywpf/livelywpf/Core/Interface/Wallpaper.cs

1. Make a new class implementing IWallpaper interface in `Core/Wallpapers` folder.
2. Add new WallpaperType enum category (if required) in the `Enums.cs` file.
3. Implement new plugin selection in `Core/SetupDesktop.cs`
4. (Optional) If the new plugin require user input you need to setup lively to forward it in `RawInputDX.xaml.cs` or make a hook within the program itself as the desktop does not pass input messages by itself.


