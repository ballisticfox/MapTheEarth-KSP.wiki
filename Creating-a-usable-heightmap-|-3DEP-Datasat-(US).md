This tutorial is specifically for the 3DEP Dataset and areas within the US.
To create this I will be following my process that I followed for developing the Vandenberg Spaceforce Base, tile n35w121.

Requirements:
- Gimp or Photoshop
    - [GIMP Download](https://www.gimp.org/downloads/)
- ImageMagick
    - [IM for Windows](https://imagemagick.org/script/download.php#windows)
- Blender
    - [Blender on Steam](https://store.steampowered.com/app/365670/Blender/)
- [BlenderGIS](https://github.com/domlysz/BlenderGIS/releases/tag/228)
- [KSP .Mu Import/Exporter](https://forum.kerbalspaceprogram.com/index.php?/topic/40056-12-17-blender-283-mu-importexport-addon/)

---

### Creating a Heightmap Model
The first thing you're going to need to do is make an account with [TNM](https://apps.nationalmap.gov/downloader/).
After doing this select the area that you wish to download, for the dataset we're using select 3DEP Elevation Products and select the 1/3 arc-second DEM, hit search products and it'll give you the one you need. Download the tiff and copy it to your workspace.

Opening the tiff at this point will yield an image with a variety of layers, coastlines may have some detail but a vast majority will be pure white.
This is because the tiffs are stored with the max value being the real world height in meters, gimp which likes to use a scale of 0-1 really doesn't like this and will display it as pure white.
![image](https://github.com/ballisticfox/MapTheEarth-KSP/assets/77298148/af517c1e-4ddd-40f7-9199-8ddbef0f2aff)

To fix the issue we'll need to normalize the values using imagemagick, luckily you can pretty do this without really thinking.
The first command we're going to use is a info command to get the min and max values of the image. To open a command prompt window in your workspace click on the filepath bar and type 'cmd'.


``magick -quiet *FILENAME*[0] -define quantum:format=floating-point -verbose info:``

To break this command down for future reference: call magic, suppress errors, select file, [0] defines layer 0 only, define special characteristic, floating point format, detailed info.
In my case I will use:

``magick -quiet USGS_13_n35w121_20210301.tif[0] -define quantum:format=floating-point -verbose info:``

This will give us quite a bit of information but we're only really interested in this part

![image](https://github.com/ballisticfox/MapTheEarth-KSP/assets/77298148/7516c2b4-86d4-4aee-a9b1-b1bd17ed0417)

The min and mean values don't mean much but the max value is what we're after, I also *highly* suggest you save this for later as you'll need it for the model.

Next, let's normalize it

``magick -quiet *FILENAME*[0] -define quantum:format=floating-point -evaluate divide *MAXHEIGHT* -clamp *NEW FILENAME*``

Once again to break it down, call magic, suppress errors, select file, layer 0, define as floating point, perform math operation: divide by MAXHEIGHT, clamp the minimum value to 0, new filename

In my case I will use:

``magick -quiet USGS_13_n35w121_20210301.tif[0] -define quantum:format=floating-point -evaluate divide 1471.98 -clamp n35w121_height.tif``

![image](https://github.com/ballisticfox/MapTheEarth-KSP/assets/77298148/a6641f2f-ef32-468f-ba37-c17f767b99c1)
Now that looks a lot more like a heightmap!

Continue on to: 