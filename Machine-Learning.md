<img width="500" src="https://github.com/rocksdanister/lively/assets/17554161/f01580a3-ea70-4afa-8164-a08a073dcc52">

Starting from v2.0.7 onwards Lively can leverage Machine Learning(ML) inferencing to create dynamic wallpapers.

## Types of ML operation
#### Depth Wallpaper
<img width="250" src="https://github.com/rocksdanister/lively/assets/17554161/af94a337-77d8-4b0f-a1f6-874caf036479">

Predict depth(distance from camera) of any 2D image and generate a 3D like parallax effect.

_More coming soon.._

## Frequently Asked Questions (FAQ)
#### Q. Download failed, what do I do?
First Verify that internet is working and try again. The files are hosted on github, some locations or network maybe blocking them.

You can download the files directly from the browser by following the link:
 
https://github.com/rocksdanister/lively-ml-models/releases

Depending on your Lively setup and the machine learning category the downloaded file needs to extracted to: 

##### Installer
`C:\Users\<UserName>\AppData\Local\Lively Wallpaper\ML\<ModelName>\`

##### Microsoft Store
`%LocalAppData%\Packages\12030rocksdanister.LivelyWallpaper_97hta09mmv6hy\LocalCache\Local\Lively Wallpaper\ML\<ModelName>\`

Where `<ModelName> ` are the following:

Depth wallpaper : `Midas`

Create directory if it does not exist.

#### Q. How does Depth Wallpaper work, can I modify it?
Depth information or Depth Map is generated on the fly when creating the wallpaper. Depth Map shows the distance of object from the camera, in the following example darker region is further away from the camera and brighter near.

<img width="500" src="https://github.com/rocksdanister/lively/assets/17554161/ab64bf01-d839-4fd7-9896-45f4085eeb4f">

Based on this information the image pixels are shifted more when closer and less when further away from camera. 

Lively leverages GPU shaders to shift the pixels for performance.

The generated wallpaper is a based on this webpage template:

https://github.com/rocksdanister/depthmap-wallpaper

As it is a standard webpage this can be further enhanced by users, for example add a visualizer using [Lively System API](https://github.com/rocksdanister/lively/wiki/Web-Guide-V-:-System-Data)