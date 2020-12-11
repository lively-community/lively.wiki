### System Data
#### Note: This article is under construction, only the audio feature is currently ready.

### --system-audio 
Lively can return a 128 length decimal number array with system audio data. Just write the function livelyAudioListener(audioArray) in javascript file, lively will call the function whenever audio data is available (typically >=33ms). The values will be between 0-1(not always, be sure to verify).

```js
function livelyAudioListener(audioArray)
{

}
```

### --system-information
Gets system hardware information such as cpu, gpu usage, temperature etc.
```js
function livelySystemInformation(data)
{
   var obj = JSON.parse(data);
   console.log("CPU%:" + obj.CPU + " GPU%:" + obj.GPU + " RAM(Free):" + obj.RAM + 
		" NetDown(Byte/s):" + obj.NetDown + " NetUp(Byte/s):" + obj.NetUp);
}
```

### --system-nowplaying
Gets the currently playing audio track from Windows - works with youtube(chrome), spotify, foobar, media players... 

Any application that shows its track in Windows media control will work.
```js
function livelyCurrentTrack(data)
{
   var obj = JSON.parse(data);
   console.log(obj.Title + " " + obj.Artist);
}
```