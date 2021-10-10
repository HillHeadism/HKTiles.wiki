## Obtain Rasterio and load on docker

Installation method is widely debated. Success was found using the [dockerfile](https://github.com/syncpoint/terrain-rgb/blob/master/tools/Dockerfile) provided by syncpoint.

## Convert 

### Option 1: Convert to .tif to .mbtiles

`rio rgbify -b -10000 -i 0.1 --min-z 9 --max-z 15 --format webp out.tif out.mbtiles`

In rio-rgbify, a problem with `EPSG` coded in lowercase causes the error `Invalid CRS: "init='epsg:3857' while creating mbtiles`.

Fix with pulling rio-rgbify source and replace all the `epsg` in mbtiler.py with `EPSG`.

From my experience, this results in massive 

---
Further reading:
- [syncpoint's tutorial](https://github.com/syncpoint/terrain-rgb)
- [nst-guide's tutorial](https://github.com/nst-guide/terrain)
- [rio-rgbify' issue thread](https://github.com/mapbox/rio-rgbify/issues/14)