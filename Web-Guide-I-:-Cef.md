## Chromium Embedded Framework
Lively bundles lightweight chromium rendering engine CEF. 

Everything that works on regular browser will work the same, including some added features such as retrieving system information.

## Difference between Lively browser and chromium?
* Video/audio autoplay is allowed, no need to mute audio.
* Additional Lively API Support: https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data
* Hyperlinks open in the same window.
* Custom link handling for Shadertoy and error.
* Right click menu is disabled.
* File downloading is disabled.

## Why bundle a full web browser, why not use already installed browser on the system?
Namely two reasons:
* To avoid --allow-file-access-from-files flag or server setup.  
* Lively API and Full control

#### --allow-file-access-from-files
Web browsers block local disk file access to webpages for security reasons, inorder to make html files on disk work offline it is required to either set up a server or use the browser flag --allow-file-access-from-files. The flag option is highly dangerous because it exposes all your disk data to the website.

There is a third option, you can make a custom function that scans the subdirectories of the parent html and load only the required files which is what lively is doing with Cefsharp using `RegisterScheme()` function that came with it.

#### Lively API
Lively has fullcontrol over the browser and this allows interesting applications through Lively API:
https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data
