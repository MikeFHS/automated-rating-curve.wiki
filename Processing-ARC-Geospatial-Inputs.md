Once we have a streamflow dataset handy, we need to get to producing ARC's geospatial inputs and it's input file. 

It's important to remember that while we are inputting vector data, such our flowline shapefile, ARC requires all inputs to be raster and to share a common grid. 

The ARC streamline data must be converted into a raster in order to work properly. The "ARC_SetupProcess_using_Geospatial_Datasets.Process_AutoRoute_Geospatial_Data()" function will perform that conversion for you while building other datasets. 