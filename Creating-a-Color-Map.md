This is the 4th tutorial in the series and meant for both US and non-US datasets.

Once again to create this I will be following my process that I followed for developing the Vandenberg Spaceforce Base, tile n35w121.

Requirements:
- Gimp or Photoshop
    - [GIMP Download](https://www.gimp.org/downloads/)
- Blender
    - [Blender on Steam](https://store.steampowered.com/app/365670/Blender/)
- [BlenderGIS](https://github.com/domlysz/BlenderGIS/releases/tag/228)
---

This is by far the most *tedious* part of the whole process.
The first thing I suggest you do is look at google maps and grab a few landmarks that are near the edges of the lat long tile.

![image](https://github.com/ballisticfox/MapTheEarth-KSP/assets/77298148/6f254896-9169-4923-bfe3-7161de12f8d8)

This is the tile I'm looking at and I see for the bottom I need about half the island, I need the city in the middle for the middle tile, and I can just generate above that for the top tile.

Create a new blender scene, once blenderGIS is installed hit ``GIS>Web Geodata>Basemap``, google is fine as a source unless you would like to use something else.

Zoom in on your area of interest until you get to zoom 12, once you've found a nice spot, hit ``L`` and zoom in to zoom level 14, let it render.

Once it's done mosaicing press ``E`` to export. Export the tile to a folder, we'll stack them later.
Repeat the process moving the camera up and rexporting until you hit your landmark at the top of the tile.

Should look like this once you've exported all three tiles:

<img src="https://github.com/ballisticfox/MapTheEarth-KSP/assets/77298148/01fbf86c-48f3-4be1-a1ea-bcf755fc690b" width="512">

After that you're free to close blender.

Open all of the tiles in gimp and stack them properly, lining up the features, this is what it should look like when it's done:

<img src="https://github.com/ballisticfox/MapTheEarth-KSP/assets/77298148/20421ada-5381-441c-9ad6-f63fe6d667c9" width="512">

Looking at google maps, find a landmark at the edge of the the tile and then find the corresponding landmark to said tile, this should give you the proper region to keep.

<img src="https://github.com/ballisticfox/MapTheEarth-KSP/assets/77298148/71551ed7-ebec-46ff-b6fd-1045fa1dd4c4" width="512">

Crop to your guides and congrats you now have a color map! Export it as a .tif and move onto the next tutorial.
![image](https://github.com/ballisticfox/MapTheEarth-KSP/assets/77298148/2baa2103-a9ab-4612-8598-1e8569fced71)

Continue to: [Prepping for KSP](https://github.com/ballisticfox/MapTheEarth-KSP/wiki/Prepping-for-KSP)