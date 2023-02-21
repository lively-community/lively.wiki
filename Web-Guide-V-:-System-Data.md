Lively provides powerful API to create interactive webpages, all these features work seamlessly without any tinkering from the user side.

## Contents
* [Audio data](https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data#--audio)
* [Hardware data](https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data#--system-information)
* [Music data](https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data#--system-nowplaying)
* [Pause status](https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data#--pause-event)
* [Weather data](https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data#--area-weather)

### --audio 
Lively can return a 128 length decimal number array with system audio data. 

The values will typically be between 0-1(not always, make sure to verify).

To enable this feature add the following to `LivelyInfo.json`:
```js
  "Arguments": "--audio",
```
then handle it in the page:
```js
function livelyAudioListener(audioArray)
{
 //will be called when data is available (usually <= 32ms)
}
```
[Download sample wallpapers](https://github.com/rocksdanister/audio-visualizer-wallpaper)

### --system-information
Gets system hardware information.

To enable this feature add the following to `LivelyInfo.json`:
```js
  "Arguments": "--system-information",
```
then handle it in the page:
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
[Download sample wallpapers](https://github.com/rocksdanister/system-stats-wallpaper)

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

### --system-nowplaying
**(THIS FEATURE IS NOT READY)** Gets the currently playing audio track from Windows - works with Browser, Spotify, Media players.

To enable this feature add the following to `LivelyInfo.json`:
```js
  "Arguments": "--system-nowplaying",
```
then handle it in page:
```js
function livelyCurrentTrack(data) {
  let obj = JSON.parse(data);
  //when no track is playing its null
  if (obj != null)
  {
    console.log(obj.Title);
    if (obj.Thumbnail != null)
    {
        //base64 string
        console.log(obj.Thumbnail);
    }
  }
}
```
Sample data:
```json
{
  "AlbumArtist": "Various Artists",
  "AlbumTitle": "NCS: The Best of 2015",
  "AlbumTrackCount": 0,
  "Artist": "Cartoon",
  "Genres": [],
  "PlaybackType": "Music",
  "Subtitle": "",
  "Thumbnail": "iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz3..",
  "Title": "On & On",
  "TrackNumber": 0
}
```
[Download sample wallpapers](https://github.com/rocksdanister/audio-visualizer-wallpaper)

**Note**

Any player that supports Windows media overlay will support this function, if not then check the player settings. Some data such as Subtitle may not be available unless the player supports it.

The event is fired whenever the track changes, wallpaper resuming from pause and if any new track data become available (thumbnail loaded.)

### --pause-event
To receive notification when wallpaper playback state is changed add the following string to `LivelyInfo.json`:
```js
  "Arguments": "--pause-event true",
```
then handle it in the page:
```js
function livelyWallpaperPlaybackChanged(data)
{
 var obj = JSON.parse(data);
 console.log(obj.IsPaused); //true or false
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