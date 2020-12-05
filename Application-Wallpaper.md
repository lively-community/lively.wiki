Lively can set any application that can render its own gui window as wallpaper.

Lively can also handle games made in Unity and Godot engine.

## Note
* Wallpaper playback pause is currently disabled for application wallpapers due to bugs.
* Volume control is currently not enabled for application wallpapers.
* Make sure to check [Run in background](https://docs.unity3d.com/Manual/class-PlayerSettingsStandalone.html) before building Unity application.
* Godot application require selecting `Application Godot (*exe)` in file selection dialogue.
* If the application tries to enter fullscreen mode, Lively wallpaper import wizard will fail.
* Do not try to change application position or size during runtime, Lively will be managing this.
* If the application require commandline arguments, currently there is no gui way to enter this.
* Application that open multiple windows is not supported.