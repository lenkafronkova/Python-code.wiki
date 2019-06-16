**1. convert raster to numpy array and read no data as NAN**
```
x = arcpy.RasterToNumpyArray(Raster, nodata_to_value = np.NAN)
```