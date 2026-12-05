GeoTIFF Terrain for Houdini
===========================

Install on Windows
------------------
1. Extract this ZIP. In Houdini's Python Shell, run:

       import sys
       print(hou.getenv("HOUDINI_USER_PREF_DIR"))
       print(f"{sys.version_info.major}.{sys.version_info.minor}")

2. Open the preferences directory printed above. Create a packages folder
   if needed and copy tiff_terrain.json and the tiff_terrain folder into it,
   side by side.
3. Install Rasterio for the same Python major/minor and architecture as
   Houdini. For example, if the Python Shell printed 3.11 on 64-bit Windows,
   run this command in PowerShell with a matching 64-bit Python installed.
   Replace the example path with your installed tiff_terrain folder path.

       py -3.11 -m pip install --only-binary=:all: --target "C:\path\to\packages\tiff_terrain\scripts\python" rasterio

   Install into a separate Houdini package folder for each Python version.
4. Restart Houdini. Use the plus menu beside the shelf tabs to add
   Shelves > TIFF Terrain to your current shelf set.

Import local tiles
------------------
Click Import TIFF Terrain and select one or more extracted .tif or .tiff
files. Use north-up, single-band elevation GeoTIFFs in the same projected
metre-based coordinate system. British National Grid (EPSG:27700) is valid.
Use DTM for bare ground or DSM for elevations that include surface objects.

The import window displays low-resolution shaded previews in their projected
positions. Click a preview or its checkbox to toggle the tile. Use Sample Spacing to
choose a target between 1 and 64 metres. It starts at 16 metres. The sample
count below the slider estimates the terrain cook. Thumbnails use a separate,
small preview read. Disabled tiles are skipped when cooking the heightfield.
Coarser spacing averages elevation
samples while keeping tile boundaries fixed. Actual spacing can vary slightly
so the samples fit the original bounds. The importer does not upsample.

The import creates one Geometry object with a terrain_tiles source SOP and
a display_terrain visualization SOP. Each enabled tile emits separate height,
mask, and nodata volumes with a stable integer tile attribute and a tile_NNNN
primitive group. Use Edit Tile Map on terrain_tiles to reopen the preview and
change the selection or spacing after import, including after reopening a HIP.

One Houdini unit represents one metre. X increases eastward, Z increases
southward, and Y is up. The first import anchors the scene at the westernmost
and northernmost edges of the selected files. Subsequent imports reuse that
origin. The CRS and origin are stored in /obj user data and in the source SOP.
For British National Grid tiles (EPSG:27700), check Use British National Grid
Coordinates to emit X = easting, Z = negative northing and Y = elevation.
Uncheck it to use the scene's local origin again. For older tiled nodes, open
Edit Tile Map and click Apply once to add the checkbox to the node. Hover a
tile in the map to see its projected north-west corner coordinates.

Source pixels marked NoData, or containing non-finite values, have zero
height and are marked 1 in the nodata layer. The standard mask layer starts
at zero. Use the nodata layer to exclude missing areas in downstream work.
The source SOP references the TIFF on disk. Keep it accessible or update the
GeoTIFF parameter after moving the project. Save downstream geometry to a
.bgeo.sc file if you need a snapshot without the TIFF or plugin dependency.

This release reads local GeoTIFFs. It expects the input CRS and grid to be
ready for use. Reproject rotated, angular or mixed-CRS inputs before import.

References
----------
https://environment.data.gov.uk/survey
https://www.sidefx.com/docs/houdini/ref/plugins.html
https://rasterio.readthedocs.io/en/stable/topics/georeferencing.html
