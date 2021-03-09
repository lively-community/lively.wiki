Lively can set any application that can render its own gui window as wallpaper.

Lively can also handle games made in Unity and Godot engine.

**_It goes without saying, do not run random applications you find on the internet as wallpaper unless you are sure it is safe._**

This feature is not available in Windows store version of Lively.

## Note
* Wallpaper playback pause is currently disabled for application wallpapers due to bugs.
* Make sure to check [Run in background](https://docs.unity3d.com/Manual/class-PlayerSettingsStandalone.html) for Unity application.
* Make sure to set [Fullscreen Mode](https://docs.unity3d.com/Manual/class-PlayerSettingsStandalone.html) to Windowed for Unity application.
* Godot games might require selecting `Application Godot (*exe)` in file selection dialogue.
* If the application tries to enter fullscreen mode, Lively wallpaper import wizard will fail.
* Do not try to change application position or size during runtime, Lively should be managing this.
* If the application require commandline arguments, currently there is no gui way to enter this at the moment.
* Application that open multiple window is not supported.