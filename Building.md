### Requirements
Lively is developed using Visual Studio Community 2022 and require:
1. .NET Core cross-platform development
2. .NET Desktop Development
3. [WinUI 3 (Unpackaged)](https://docs.microsoft.com/en-us/windows/apps/winui/winui3/create-your-first-winui3-app?pivots=winui3-unpackaged-csharp)
4. Required latest .NET Desktop SDK and .NET Framework 4.7.2
5. Windows 10.0.22621 SDK.

Set CPU architecture to x64 from Any CPU.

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
* `Lively.Utility.ConsoleDemo` - Sample console project using `Lively.Grpc.Client` library.
* `Lively.Utility.Watchdog` - Program that monitors and cleans up resources in the event Lively core crashes unexpectedly.
* `Lively.Utility.Screensaver` - [Screensaver](https://github.com/rocksdanister/lively/wiki/Screen-Saver) utility.
* `Lively.Utility.Commandline` - [Commandline](https://github.com/rocksdanister/lively/wiki/Command-Line-Controls) control utility.

Most class libraries use .NET Standard 2.0 for compatibility.

Some plugins may use .NET Framework 4.7.2 to reduce build size.

#### External projects

[Video player (Mpv)](https://mpv.io/installation/)

### Create wallpaper plugin
Implement [IWallpaper](https://github.com/rocksdanister/lively/blob/core-separation/src/Lively/Lively/Core/IWallpaper.cs) and add it to [IWallpaperPluginFactory.](https://github.com/rocksdanister/lively/blob/core-separation/src/Lively/Lively/Factories/IWallpaperPluginFactory.cs)

### Build Process

Installer (x64):

1. Set [IsMsixRelease](https://github.com/rocksdanister/lively/blob/core-separation/src/Lively/Lively.UI.WinUI/Directory.Build.props) in Build.props to false.
2. Include default wallpaper in 'Lively\Bundle\Wallpapers\' and theme 'Lively\Bundle\Themes\' folder in filename 0.zip,1.zip..etc
3. Download [mpv player x86](https://sourceforge.net/projects/mpv-player-windows/files/) and place in  `Lively/Plugins/Mpv` folder.
4. Publish win10-x64 build of [Lively UI](https://github.com/rocksdanister/lively/tree/core-separation/src/Lively/Lively.UI.WinUI) with Frame-work dependent (installer will install runtime on host system.) setting and copy to `Lively/Plugins/UI/`
5. Publish win-x64 build of [Lively core](https://github.com/rocksdanister/lively/tree/core-separation/src/Lively/Lively) with `Frame-work dependent` setting (visual studio will copy bundle and plugins to output.)
7. Package using [Inno installer script.](https://github.com/rocksdanister/lively/tree/core-separation/src/installer)

Microsoft store:
1. Set [IsMsixRelease](https://github.com/rocksdanister/lively/blob/core-separation/src/Lively/Lively.UI.WinUI/Directory.Build.props) in Build.props to true.
2. Same as installer.
3. Same as installer.
4. Same as installer.
5. Publish win-x64 build of [Lively core](https://github.com/rocksdanister/lively/tree/core-separation/src/Lively/Lively) with `Frame-work included` setting.
6. Copy (5) output to `Lively.UI.WinUI\Build` folder.
7. Package and publish `Lively.UI.WinUI` into msix.
8. Copy the msix file into src folder and convert to msixbundle file by using cmd:
``` "C:\Program Files (x86)\Windows Kits\10\bin\10.0.18362.0\x86\MakeAppx.exe" bundle /d "C:\src" /p C:\dest\out.msixbundle```