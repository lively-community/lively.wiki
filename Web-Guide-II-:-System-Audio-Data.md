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