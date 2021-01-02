### System Data
#### Note: This article is under construction, only the audio feature is currently ready.

### --system-audio 
Lively can return a 128 length decimal number array with system audio data. Just write the function livelyAudioListener(audioArray) in javascript file, lively will call the function whenever audio data is available (typically >=33ms). The values will be between 0-1(not always, be sure to verify).

Open as `Website Audio (*.html)` wallpaper in add wallpaper page to enable this feature.
```js
function livelyAudioListener(audioArray)
{

}
```

### --system-information
Gets system hardware information.

Add `--system-information` argument string to LivelyInfo.json and then restart Lively to enable this feature.
```js
function livelySystemInformation(data)
{
    var obj = JSON.parse(data);
    console.log(obj.NameCpu + " " + obj.CurrentCpu);
    console.log(obj.NameGpu + " " + obj.CurrentGpu3D);
    console.log(obj.NameNetCard + " NETDOWN(MB/s): " + obj.CurrentNetDown/(1024*1024) + 
                                  " NETUP(Bytes/s): " + obj.CurrentNetUp);
    console.log("RAM(Total): " + obj.TotalRam + " RAM(Free): " + obj.CurrentRamAvail);
}
```

### --system-nowplaying
**(THIS FEATURE IS NOT READY)** Gets the currently playing audio track from Windows - works with youtube(chrome), spotify, foobar, media players... 

Any application that shows its track in Windows media control will work.
```js
function livelyCurrentTrack(data)
{
   var obj = JSON.parse(data);
   console.log(obj.Title + " " + obj.Artist);
}
```