## Chromium Embedded Framework
Lively bundles lightweight chromium rendering engine.

Everything that works on regular browser will work the same in addition some added features such as retrieving system information is available.

### Why bundle a full web browser, why not use already installed browser on the system?
Namely two reasons:
* To avoid --allow-file-access-from-files flag or server setup.  
* Fullcontrol

#### --allow-file-access-from-files
Web browsers block local disk file access to webpages for security reasons, inorder to make html files on disk work offline it is required to either set up a server or use the browser flag --allow-file-access-from-files. The flag option is highly dangerous because it exposes all your disk data to the website.

There is a third option, you can make a custom function that scans the subdirectories of the parent html and load only the required files which is what lively is doing with Cefsharp `RegisterScheme()` function.

#### Fullcontrol
Lively has complete control over the browser instance and its actions.

### Some difference between Lively browser from regular browser behavior
* Video/audio autoplay is allowed, no need to mute audio.
* Lively API support for [System Data](https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data) and [Input.](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction)
* Hyperlinks open in the same window.
* Custom link handling for Shadertoy and Youtube.
* Right click menu is disabled.
* File downloading is disabled.
* Uses memory cache, settings and cookie gets removed on exit (disk cache can be configured in lively settings.)
* Minimal - no extension support, less RAM usage...

## WebView2 (Microsoft Edge)
Uses the native operating system Chromium Edge browser, currently **under development.**

Follow the following steps to use WebView2 for rendering web wallpapers:
1. Download the WebView2 plugin from [Release page.](https://github.com/rocksdanister/lively/releases)
2. Extract and copy `Wv2` plugin folder to `<install_location>/Plugins/`
3. Installation WebView2 runtime `Evergreen Standalone Installer x86` [(Click here to download.)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section)
4. Enable `Lively settings -> Wallpaper -> Web Browser -> Engine -> WebView2`

Other application that require WebView2 will also make use of this and windows update will keep it up-to-date.