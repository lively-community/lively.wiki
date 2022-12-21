### System Data

### --audio 
Lively can return a 128 length decimal number array with system audio data. 

The values will typically be between 0-1(not always, make sure to verify).

Add `--audio` to Arguments of `LivelyInfo.json` and create the following javascript event:
```js
function livelyAudioListener(audioArray)
{
 //will be called when data is available (usually <= 32ms)
}
```
[Download sample wallpapers](https://github.com/rocksdanister/audio-visualizer-wallpaper)

### --pause-event
To receive notification when wallpaper playback state is changed, add the following string to `LivelyInfo.json`:
```js
  "Arguments": "--pause-event true",
```
then handle it in the page:
```js
function livelyWallpaperPlaybackChanged(data)
{
 var obj = JSON.parse(data);
 console.log(obj.IsPaused);
}
```

### --system-information
Gets system hardware information.

Add `--system-information` argument string to LivelyInfo.json and then restart Lively to enable this feature.

[Download sample wallpapers](https://github.com/rocksdanister/system-stats-wallpaper)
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

### --system-nowplaying
**(THIS FEATURE IS NOT READY)** Gets the currently playing audio track from Windows - works with Browser, Spotify, Foobar, Media players etc..

Example:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Test</title>
    <style>
      body {
        display: flex;
        align-items: center;
        align-content: center;
        justify-content: center;
        height: 100vh;
      }
      img {
        border: solid 1px rgb(0 0 0 / 50%);
        width: 150px;
        height: 150px;
        box-shadow: 3px 3px 18px rgba(0, 0, 0, 0.5);
      }
      div {
        padding: 10px;
      }
      h1 {
        margin: 0;
      }
    </style>
  </head>
  <body>
    <div>
      <img src="" alt="" />
    </div>
    <div>
      <h1>Title <span>Subtitle</span></h1>
      <h2>Artist</h2>
      <h3>
        <span>Album</span> <span id="trackNum">Track Number</span>/<span id="trackCount"
          >Track Count</span
        >
      </h3>
      <span id="genre">Genre</span>
      <span id="type">Playback Type</span>
    </div>
    <div id="data" style="position: absolute; top: 0; left: 0">
      Received data goes here
    </div>
  </body>
  <script defer>
    function livelyCurrentTrack(data) {
      document.querySelector('#data').innerText = data;
      let obj = JSON.parse(data);
      document.querySelector("h2").innerText = obj.AlbumArtist;
      document.querySelector("h3 > span").innerText = obj.AlbumTitle;
      document.querySelector("#trackCount").innerText = obj.AlbumTrackCount;
      document.querySelector("h2").innerText = obj.Artist;
      document.querySelector("#genre").innerText = obj.Genres.join(", ");
      document.querySelector("#type").innerText = obj.PlaybackType;
      document.querySelector("h1 > span").innerText = obj.Subtitle;
      document.querySelector("img").src = 'data:image/png;base64, '+ obj.Thumbnail;
      document.querySelector("h1").innerText = obj.Title;
      document.querySelector("#trackNum").innerText = obj.TrackNumber;
    }
  </script>
</html>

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