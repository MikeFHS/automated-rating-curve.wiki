Once you have ARC output, mainly your `Curvefile.csv`, we can use this to create flood inundation maps. 

For the same stream network you used to create your `CurveFile.csv`, you'll also need to retrieve the streamflow's you'll want to use for your FIST simulation and a means to convert those into inputs for your simulation. For instance, you may want to download the latest [GEOGLOWS ECMWF forecast](http://geoglows-v2-forecasts.s3-website-us-west-2.amazonaws.com/) and simulate the mean of the this forecast ensemble. For FIST, the streamflow input will need to be in the same format you generated in [Step 1](https://github.com/MikeFHS/automated-rating-curve/wiki/Formatting-Streamflow-Data-for-ARC). 

To create the inputs for FIST, the Python script `Curves_to_GeoJSON.py` was created. The script does two things. 

1. Builds the SEED dataset which determines the locations of all stream outlets in the stream raster shapefile we built in [Step 2](https://github.com/MikeFHS/automated-rating-curve/wiki/Processing-ARC-Geospatial-Inputs). 

2. Creates a GeoJSON file that will be used by FIST to simulate flood inundation. 

The process of creating the SEED dataset can be quite a slow process but it is only required before the first simulation. Once the "SEED_Points.txt" file is built, the script can by-pass creating the file and just read it into memory instead.

