### Requirements
Lively is developed using Visual Studio Community 2022 and require:
1. .NET Core cross-platform development
2. .NET Desktop Development
3. [WinUI 3 (Unpackaged)](https://docs.microsoft.com/en-us/windows/apps/winui/winui3/create-your-first-winui3-app?pivots=winui3-unpackaged-csharp)
4. Required latest .NET Desktop SDK and .NET Framework 4.7.2
5. Windows 10.0.18362 and 10.0.22621 SDK.

Set CPU architecture to x86 from Any CPU.

### Project Structure
Lively is split into separate application and communicate over grpc ipc protocol using namedpipes.

The Core (Lively project) is a wpf project and has no dependency on the main UI project.

The wallpaper player plugins are also separate projects and has no dependency on Core or UI project.

Plugins are structured in the Core folder as follows:
* ../Plugins/UI
* ../Plugins/Wv2
* ../Plugins/Cef
* ../Plugins/Wmf
* ../Plugins/Mpv
* ../Plugins/Watchdog

Create a `Plugins` folder inside the Core project, build and copy the required plugin (for basic functioning Cef, Mpv, UI and Watchdog is recommended) there - the core project will copy it to output during build.

Lively's own wallpaper plugin programs are designed to close themselves in the event of unexpected shutdown - for the rest Watchdog is required.

#### Hierarchy
* `Lively` - Core that handles all the system tasks.
* `Lively.Models` - Data models shared between projects.
* `Lively.Common` - Helper functions and constants shared between projects.
* `Lively.Common.Services` - Commonly used services shared between projects.
* `Lively.UI.WinUI` - Primary UI front-end.
* `Lively.Grpc.Common` - Grpc classes and proto files.
* `Lively.Grpc.Client` - Client library used to interact with the core.
* `Lively.ConsoleDemo` - Sample console project using `Lively.Grpc.Client` library.
* `Lively.Watchdog` - Program that monitors and cleans up resources in the event Lively core crashes unexpectedly.
* `Lively.Screensaver` - [Screensaver](https://github.com/rocksdanister/lively/wiki/Screen-Saver) utility.
* `Lively.Commandline` - [Commandline](https://github.com/rocksdanister/lively/wiki/Command-Line-Controls) control utility.

Lively and WinUI project use .NET 7 or latest.

Most class libraries use .NET Standard 2.0 for compatibility.

Some plugins may use .NET Framework 4.7.2 to reduce build size.

#### External projects
[Browser (Lively CefSharp)](https://github.com/rocksdanister/lively-cef)

[Video player (Mpv)](https://mpv.io/installation/)

### Create wallpaper plugin
Implement [IWallpaper](https://github.com/rocksdanister/lively/blob/core-separation/src/Lively/Lively/Core/IWallpaper.cs) and add it to [IWallpaperPluginFactory.](https://github.com/rocksdanister/lively/blob/core-separation/src/Lively/Lively/Factories/IWallpaperPluginFactory.cs)

### Debugging
TODO