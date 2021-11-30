### System Data

### --system-audio 
Lively can return a 128 length decimal number array with system audio data. Just write the function livelyAudioListener(audioArray) in javascript file, lively will call the function whenever audio data is available (typically >=33ms). The values will be between 0-1(not always, be sure to verify).

Open as `Website Audio (*.html)` wallpaper in add wallpaper page to enable this feature.
```js
function livelyAudioListener(audioArray)
{

}
```
[Download sample wallpapers](https://github.com/rocksdanister/WebGL-Fluid-Simulation)

### --system-information
Gets system hardware information.

Add `--system-information` argument string to LivelyInfo.json and then restart Lively to enable this feature (will make this easier in the future.)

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
Example:
```html
<!DOCTYPE html>
<head>
  <style>
    body{
      margin: 0;
      overflow: hidden;
    }
  </style>
</head>
<body>
  <h1 id="cpuText">i9 999990k : 10%</h1>
  <h1 id="gpuText">RTX 9900 : 15%</h1>
  <h1 id="netText">WIFI 10x : 99%</h1>
  <h1 id="ramText">Total: 2000 Free: 10000</h1>
</body>
<script type="text/javascript">
  function livelySystemInformation(data)
  {
      var obj = JSON.parse(data);
      document.getElementById("cpuText").innerText = obj.NameCpu + ": " + obj.CurrentCpu.toFixed(2) + "%";
      document.getElementById("gpuText").innerText = obj.NameGpu + ": " + obj.CurrentGpu3D.toFixed(2) + "%";
      document.getElementById("netText").innerText = obj.NameNetCard + ": " 
               + ((obj.CurrentNetDown*8)/(1024*1024)).toFixed(2) + " Mb/s(Down) " + ((obj.CurrentNetUp*8)/(1024*1024)).toFixed(2) + "Mb/s(Up)";
      document.getElementById("ramText").innerText = "Ram: " + obj.TotalRam + "MB(Total) " + (obj.TotalRam - obj.CurrentRamAvail) + "MB(Used)";
  }
</script>
</html>
```
[Download sample wallpapers](https://github.com/rocksdanister/system-stats-wallpaper)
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

### --area-weather
**(THIS FEATURE IS NOT READY)** Gets the current weather of the region.

```js
function livelyCurrentWeather(data)
{
   var obj = JSON.parse(data);
   console.log(obj.Units); // metric
   console.log(obj.Current.Temp + " " + obj.Current.TempMin + " " + obj.Current.TempMax + obj.Current.FeelsLike + " " + obj.Current.Humidity + " " + obj.Current.Description);
}
```