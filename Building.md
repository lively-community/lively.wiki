### Requirements
Lively is developed using Visual Studio Community 2019 and require:
1. .Net Core cross-platform development
2. .NET Desktop Development
3. Universal Windows Platform Development
4. .Net Core 3.1 SDK
5. Windows 10 1903 SDK

The libraries used are from nuget package manager, just restore them within visual studio.

Lively is a 32bit application and build is tested for only x86, so set CPU to x86 from Any CPU.

### Introduction
How is Lively drawing behind desktop icons?

https://www.codeproject.com/Articles/856020/Draw-Behind-Desktop-Icons-in-Windows-plus

### Project Structure
Lively is a WPF(Windows Presentation Foundation) application hosting native UWP(Universal Windows Platform) controls using [XAML Island](https://docs.microsoft.com/en-us/windows/apps/desktop/modernize/xaml-islands)

Some of the main UWP controls are under `UserControls` folder.

Further read:

https://docs.microsoft.com/en-us/windows/apps/desktop/modernize/host-custom-control-with-xaml-islands

Both the videoplayer (mpv player) and web browser (CefSharp) are separate programs, this is done for several reasons:
1. Stability - if the player program encounter a problem this does not cause lively or remaining wallpapers to crash.
2. Portability- keeping the wallpaper player and main UI separate removes lively UI and Wallpaper framework dependency.
3. Efficiency - in the future Lively UI and Core can be made separate programs.

Currently the web browser is hosted in a separate repository:

https://github.com/rocksdanister/lively-cef

Lively's own wallpaper plugin programs are coded to close themselves in the event Lively main program shutdown unexpectedly.

For external program .exe (Unity, godot..) wallpapers or plugins that don't shutdown themselves in the event Lively closes unexpectedly - `livelySubProcess` is the optional watchdog program that terminates them and refreshes desktop.

### Wallpaper Plugin
New wallpaper player/plugin can be added by implementing the `IWallpaper` interface:

https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/src/livelywpf/livelywpf/Core/Interface/Wallpaper.cs

1. Make a new class implementing IWallpaper interface in [Wallpapers](https://github.com/rocksdanister/lively/tree/dev-v1.0-fluent-netcore/src/livelywpf/livelywpf/Core/Wallpapers) folder.
2. Add new WallpaperType enum category (if required) in the [Enums.cs](https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/src/livelywpf/livelywpf/Enums.cs) file.
3. Implement new plugin selection in [SetpDesktop.cs](https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/src/livelywpf/livelywpf/Core/SetupDesktop.cs) - SetWallpaper() function.
4. (Optional) Implement wallpaper preview code in [WallpaperPreviewWindow.xaml.cs](https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/src/livelywpf/livelywpf/Views/Dialogues/WallpaperPreviewWindow.xaml.cs) (if its a new wallpaper category.)
5. (Optional) If the new plugin require user input you need to setup lively to forward it in [RawInputDX.xaml.cs](https://github.com/rocksdanister/lively/blob/dev-v1.0-fluent-netcore/src/livelywpf/livelywpf/Core/InputForwarding/RawInputDX.xaml.cs)
