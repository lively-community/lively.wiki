## Chromium Embedded Framework
Lively bundles lightweight chromium rendering engine CEF. 

Everything that works on regular browser will work the same, including some added features such as retrieving system information.

## Why bundle a full web browser, why not use already installed browser on the system?
Namely two reasons:
* To avoid --allow-file-access-from-files flag or server setup.  
* Fullcontrol

#### --allow-file-access-from-files
Web browsers block local disk file access to webpages for security reasons, inorder to make html files on disk work offline it is required to either set up a server or use the browser flag --allow-file-access-from-files. The flag option is highly dangerous because it exposes all your disk data to the website.

There is a third option, you can make a custom function that scans the subdirectories of the parent html and load only the required files which is what lively is doing with Cefsharp using `RegisterScheme()` function that came with it.

#### Fullcontrol
Lively has complete control over the browser instance and its actions.

## Difference between Lively browser and chromium?
* Video/audio autoplay is allowed, no need to mute audio.
* Lively API support for [System Data](https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data) and [Input.](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction)
* Hyperlinks open in the same window.
* Custom link handling for Shadertoy.
* Right click menu is disabled.
* File downloading is disabled.
* Uses memory cache, settings and cookie gets removed on exit (disk cache can be configured in lively settings.)
* Minimal - no extension support etc.. less RAM usage.

## WebView2 (Microsoft Edge)
Chromium Edge is currently under development and not ready for regular use, this uses the native browser that comes with the operating system.

Currently require Edge Canary build to be installed in the host system and setting `Lively settings -> Wallpaper -> Web Browser -> Engine` engine to `MS Edge`

https://www.microsoftedgeinsider.com/en-us/download