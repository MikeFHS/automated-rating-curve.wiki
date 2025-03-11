Now let's run ARC. [Here](https://github.com/MikeFHS/automated-rating-curve/blob/main/examples/example_step3.py) is a script that illustrates how ARC runs. ARC can also be called directly from the command line by entering `arc "path\to\input.txt"` into the command line window.

The only argument that needs to pass to the `Arc.run()` function is a path to your ARC input file. The file will be the "ARC_InputFiles\ARC_Input_File.txt" that you created in [Step 2](https://github.com/MikeFHS/automated-rating-curve/wiki/Processing-ARC-Geospatial-Inputs). 

When the ARC simulation completes, you should find a `CurveFile.csv` and `VDT_Database.txt` in your "VDT" folder. If you do, congrats! You've completed a successful ARC simulation!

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

You may wonder, "What has ARC done?", and that's a good question! 

ARC has used [Manning's equation](https://www.weather.gov/aprfc/NormalDepthCalc) to solve for the various hydraulic outputs contained in the `CurveFile.csv` for each stream cell in your domain of interest. ARC solved Manning's equation once for each stream cell, using the max_flow_field value we supplied to it. ARC then divided the resulting water surface elevation into 15 increments, reducing the original maximum water surface elevation by 1/15 each step of the way. For each of these water surface elevation increments, ARC again solved Manning's equation for each stream cell. The result is that for each stream cell, we have 15 separate sets of hydraulic outputs that Manning's equation produced. 

From these 15 sets of solutions, ARC then fits a power function (e.g., $depth = a * streamflow^b$) to the data to produce the rating curves described by the a and b variables above in the `CurveFile.csv`. 

The `VDT_Database.txt` file stores those 15 sets of solutions and looks like this:

![image](https://github.com/user-attachments/assets/efc2e991-c37e-47a1-8c8b-88fd7bb04587)

The q_* values represent the discharge in cubic meters per second, the v_* values represent the cross-sectional average velocity in meters per second, t_* values represent the top-width of the stream in meters, and the wse_* values represent the water surface elevation of the stream, in meters above the datum of your digital elevation model (DEM). 

If you're using the Shields Test Case, once you have a `CurveFile.csv` then let's proceed to Step 4: [Creating Inputs for the Flood Inundation Surface Topology (FIST) Flood Inundation Mapping Software](https://github.com/MikeFHS/automated-rating-curve/wiki/Creating-Inputs-for-the-Flood-Inudation-Surface-Topology-(FIST)-Flood-Inundation-Mapping-Software).
