Once we have a streamflow dataset handy, we need to get to producing ARC's geospatial inputs and it's input file. 

It's important to remember that while we are inputting vector data, such our flowline shapefile, ARC requires all inputs to be raster and to share a common grid structure. 

The geospatial inputs that ARC requires are:

  1. Digital Elevation Model (DEM) such as the [1/3 Arc Second Data from the U. S. Geological Survey (USGS) 3DEP Program](https://apps.nationalmap.gov/downloader/)
  2. Land Cover/Land Use (LU/LC) such as the [2011 National Landcover Database](https://www.mrlc.gov/data/nlcd-2011-land-cover-conus)
  3. Streamlines such as the [TDX-Hydro flowlines used by the GEOGLOWS ECMWF Streamflow Service](http://geoglows-v2.s3-website-us-west-2.amazonaws.com/#streams/). 

To achieve the needed consistence of a common grid, the `process_geospatial_data.Process_AutoRoute_Geospatial_Data()` function in the `process_geospatial_data.py` script within this repository functions to convert all input geospatial data into a raster that is the same grid as the DEM your utilizing.  

Here are the arguments for `process_geospatial_data.Process_AutoRoute_Geospatial_Data()`:

- Main_Directory (str): Path to the directory where ARC inputs are stored and where outputs will also be stored.
- id_field (str): Name of the ID field containing the unique identifier for your stream shapefile.
- max_flow_field (str): Name of the field containing the maximum streamflow input into ARC that is within the flow file you generated in [Step 1](https://github.com/MikeFHS/automated-rating-curve/wiki/Formatting-Streamflow-Data-for-ARC). 
- baseflow_field (str): Name of the field containing the baseflow input into ARC that is within the flow file you generated in [Step 1](https://github.com/MikeFHS/automated-rating-curve/wiki/Formatting-Streamflow-Data-for-ARC). 
- flow_file_path (str): Path to the flow file you generated in [Step 1](https://github.com/MikeFHS/automated-rating-curve/wiki/Formatting-Streamflow-Data-for-ARC).

`process_geospatial_data.Process_AutoRoute_Geospatial_Data()` also assumes that you've stored your inputs in a specific way. In the same directory where you're planning to store your inputs should be:

1. A "DEM" directory with a GeoTIFF named "DEM.tif" representing your DEM input.
2. A "LandCover" directory with a GeoTIFF named "LandCover.tif" representing your LU/LC input.
3. A "StrmShp" directory with a shapefile named "StreamShapefile.shp" representing your streamline input. 

The streamline data you use in your ARC simulation will need to be same that you used to create your flow inputs in [Step 1](https://github.com/MikeFHS/automated-rating-curve/wiki/Formatting-Streamflow-Data-for-ARC). 

Once the script is ran, you should be ready to run your ARC simulation. `process_geospatial_data.py` will let you know its ready by sending the message below. 

![image](https://github.com/user-attachments/assets/4616432a-01dc-4e8f-8474-4244a9f9e309)

After running the prompted command in the image above, you should find a `CurveFile.csv` and `VDT_Database.txt` in your "VDT" folder. If you do, congrats! You've completed an ARC simulation!

Here is what the `CurveFile.csv` looks like:

![image](https://github.com/user-attachments/assets/41b46994-2914-4a71-b44b-7d91a66a3695)

Here is a breakdown of what these values represent, each row in the CurveFile is a stream cell in your domain of interest:

- COMID - The unique identifier for the stream reach. Even if this is "rivid" or "HydroID" in the original stream network, ARC currently outputs the name as COMID in the CurveFile.
- Row - The row in the stream raster and DEM where the stream cell is located.
- Col - The column in the stream raster and DEM where the stream cell is located.
- BaseElev - The elevation of the channel bottom after bathymetry has been estimated where the stream cell is located.
- DEM_Elev - The elevation of the input DEM (before bathymetry estimation) where the stream cell is located.
- QMax - The maximum flow used to generate the rating curves for the stream cell. This should be nearly equal to the value for the stream reach in the - - max_flow_field. The value will not likely be identical to the value in the max_flow_field as ARC iteratively solves Manning's equation and does so by - iteratively increasing the streamflow. 
- depth_a - In the formula $depth = a * streamflow^b$, this value represent $a$. The value estimates a water depth at the stream channel thalweg for the stream cell. 
- depth_b - In the formula $depth = a * streamflow^b$, this value represent $b$. The value estimates a water depth at the stream channel thalweg for the stream cell. 
- tw_a - In the formula $top-width = a * streamflow^b$, this value represent $a$. The value estimates a top-width of the flow for the stream cell. 
- tw_b - In the formula $top-width = a * streamflow^b$, this value represent $b$. The value estimates a top-width of the flow for the stream cell.
- vel_a - In the formula $velocity = a * streamflow^b$, this value represent $a$. The value estimates a cross-section average velocity of the flow for the stream cell.
- vel_b - In the formula $velocity = a * streamflow^b$, this value represent $b$. The value estimates a cross-section average velocity of the flow for the stream cell.



