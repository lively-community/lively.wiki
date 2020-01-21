### Lively crashed, how do I share my problem?
After crash the next time you launch lively you will be prompted with a message asking weather to _restore previously running wallpaper_ & the log file will be copied to ErrorLogs folder (Documents/Lively Wallpaper)

Share the log file(s) with detailed information on steps you took when the crash happened by either Raising an **Issue** on github (recommended) / sending email / social media.

### Video is glitchy/ Lively UI is laggy/ Video related issues?
Change videoplayer from Mediafoundation to Directshow or mpv, install the codec & set hardware decoder to "**None/Software**".
Follow complete instructions on [Video Guide.](https://github.com/rocksdanister/lively/wiki/Video-Guide)

The UI lag is something I noticed in certain systems. Its when the gpu downclocks too much playing video thinking there is no load but the lively ui is fully gpu accelerated, resulting in laggy performance. 

_(alternatively always running gpu in fullperformance mode is also a fix, not recommended.)_

### Antivirus warning/ Files missing?
Some antivirus software's heuristics system will report lively as virus depending on its sensitivity, not a lot I can do here. 

**If you still wish to proceed exclude lively folder & exe in the antivirus software settings.**
 
Lively is fully opensource, meaning the whole [code](https://github.com/rocksdanister/lively) is visible to anyone - you are free to audit/ build the software.

### Some file access problem/ library empty?
Might require admin rights if you copied to system location, copy the extracted folder somewhere else.


