Starting with **Version 0.9.6.0** Lively supports videos in webpages (web type wallpapers.)

### Setup
1. Video files need to be in **.webm** format with **vp9** or higher codec, this is a licensing limitation.
2. In order for video to autoplay the audio need to be muted, this is standard chromium behaviour.
3. Create a new html file and place the video file in the same folder, use the following code:

```
<video class="videofullscreen" width="100%" height="100%" playsinline autoplay muted loop 
style=" object-fit: fill; position: fixed; left: 0; top: 0;" 
src='video_file_name.webm'/>
```
4. Optionally use Livelypropertie's [Folder Dropdown](https://github.com/rocksdanister/lively/wiki/Web-Guide-IV-:-Interaction#folder-dropdown) to change video while playback.

### Converting existing videos to webm
1. To convert existing video files you can use third party software such as [HandBreak](https://handbrake.fr/)
2. Open handbreak & in Source selection select the video file.
3. In **Summary** under **Format** select **WebM.**
4. In **Video** select **VP9** as **Video Codec.**
4. Click on **Start Encode**.


