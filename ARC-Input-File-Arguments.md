Here is a table explaining what each of the different arguments do when you run ARC. This is a work in progress.

| Parameter String                | Required/Optional | Input Type | Default Value | Description |
|---------------------------------|------------------|------------|---------------|-------------|
| `'DEM_File'`                    | Optional         | `str`      | None          | Path to the DEM file |
| `'Stream_File'`                 | Optional         | `str`      | None          | Path to the stream file |
| `'LU_Raster_SameRes'`           | Optional         | `str`      | None          | Path to the land use raster file |
| `'LU_Manning_n'`                | Optional         | `str`      | None          | Path to the Manning's n file |
| `'Flow_File'`                   | Optional         | `str`      | None          | Path to the input flow file |
| `'Flow_File_ID'`                | Optional         | `str`      | None          | Method used to number the streams |
| `'Flow_File_BF'`                | Optional         | `str`      | None          | Flow method |
| `'Flow_File_QMax'`              | Optional         | `str`      | None          | Field that determines the maximum flow |
| `'Spatial_Units'`               | Optional         | `str`      | `'deg'`       | Spatial units |
| `'X_Section_Dist'`              | Optional         | `float`    | `5000.0`      | Cross-section distance |
| `'Print_VDT_Database'`          | Optional         | `str`      | None          | Path to the output velocity, depth, and top width database |
| `'Print_Curve_File'`            | Optional         | `str`      | None          | Path to the output curve file |
| `'Meta_File'`                   | Optional         | `str`      | None          | Path to the output metadata file |
| `'Degree_Manip'`                | Optional         | `float`    | `1.1`         | Degree manipulation attribute |
| `'Degree_Interval'`             | Optional         | `float`    | `1.0`         | Degree interval attribute |
| `'Low_Spot_Range'`              | Optional         | `int`      | `0`           | Low spot range attribute |
| `'Gen_Dir_Dist'`                | Optional         | `int`      | `10`          | General direction distance attribute |
| `'Gen_Slope_Dist'`              | Optional         | `int`      | `0`           | General slope distance attribute |
| `'Bathy_Trap_H'`                | Optional         | `float`    | `0.2`         | Bathymetry trapezoid height attribute |
| `'Bathy_Use_Banks'`             | Optional         | `bool`     | `False`       | Whether to use bank elevations to calculate bathymetry depth |
| `'AROutBATHY'`                  | Optional         | `str`      | None          | Path to the output bathymetry file |
| `'AROutDEPTH'`                  | Optional         | `str`      | None          | Path to the output depth file |
| `'AROutFLOOD'`                  | Optional         | `str`      | None          | Path to the output flood file |
| `'XS_Out_File'`                 | Optional         | `str`      | None          | Path to the output cross-section file |
| `'LC_Water_Value'`              | Optional         | `int`      | `80`          | Land cover water value |
| `'VDT_Database_NumIterations'`  | Optional         | `int`      | `15`          | Number of increments for VDT database and curve file |
| `'FindBanksBasedOnLandCover'`   | Optional         | `bool`     | `False`       | Whether to find banks based on land cover |
| `'Reach_Average_Curve_File'`    | Optional         | `bool`     | `False`       | Whether to use reach-average curve file |