Detailed instructions will be provided once code cleanup is done: https://github.com/rocksdanister/lively/issues/33
### Lively
Lively is a native windows WPF application.

Open in visual studio 2019 & let nuget package manage import the necessary libraries.

**.NET 4.7.2 developer pack is required.**

### Cef Browser
Cefsharp is a windowsform application, build process is similar to lively; once build copy the extracted folder to **external/cef**

_Only 32bit or 64bit components are required, both are not needed._

### livelymonitor
Lively background console subprocess, similar build process; copy the built exe file to **root directory**.