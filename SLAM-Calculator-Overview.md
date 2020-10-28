## TABLE OF CONTENTS

### &nbsp; [1&nbsp;&nbsp;&nbsp; SLAM CALCULATOR OVERVIEW](#section1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.1 &nbsp;&nbsp;&#8239; Query Open Topography for DEM File](#section1.1)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.1.0 &nbsp;&nbsp; Set DEM File Boundaries](#section1.1.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.1.1 &nbsp;&nbsp;&#8239; Get DEM File](#section1.1.1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.2 &nbsp;&nbsp; Get Quaternary Faults and Folds Shapefile](#section1.2)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.2.0 &nbsp;&nbsp; Instantiate QFaults Class](#section1.2.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.2.1 &nbsp;&nbsp;&#8239; Different Shape Files Available via USGS](#section1.2.1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3 &nbsp;&nbsp; Obtain Event Data](#section1.3)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.0 &nbsp;&nbsp; Instantiate the 'get_data' Class](#section1.3.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.1 &nbsp;&nbsp;&#8239; Query for Events within the DEM Area](#section1.3.1)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.2 &nbsp;&nbsp; Get Individual Focal Data](#section1.3.2)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.3 &nbsp;&nbsp; Viewing Error Data](#section1.3.3)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.4 &nbsp;&nbsp; Focal and Error Data Combined](#section1.3.4)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.4 &nbsp;&nbsp; Prepare Variables for Swath Calculations](#section1.4)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.4.0 &nbsp;&nbsp; Instantiate the 'swaths' Class](#section1.4.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.4.1 &nbsp;&nbsp;&#8239; Calculate Grid North Adjustment](#section1.4.1)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.4.2 &nbsp;&nbsp; Combine Focal Data Points](#section1.4.2)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.4.3 &nbsp;&nbsp; Computations of the 1st Nodal Plane](#section1.4.3)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.4.4 &nbsp;&nbsp; Determine Errors Relative to the Nodal Plane](#section1.4.4)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.4.5 &nbsp;&nbsp; Calculate Light Direction for DEM](#section1.4.5)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.5 &nbsp;&nbsp; Calculate Swaths and Seismo-Lineament Bounds](#section1.5)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.5.0 &nbsp;&nbsp; Calculate Swaths](#section1.5.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.5.1 &nbsp;&nbsp;&#8239; Determine Seismo-Lineament Bounds](#section1.5.1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.6 &nbsp;&nbsp; Visualize Seismo-Lineament Bounds](#section1.6)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.6.0 &nbsp;&nbsp; Instantiate the 'SLAM_Viz' Class](#section1.6.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.6.1 &nbsp;&nbsp;&#8239; Elevation Map using Open Topography DEM File](#section1.6.1)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.6.2 &nbsp;&nbsp; Physical Map using Stamen and OpenStreetMap](#section1.6.2)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.6.3 &nbsp;&nbsp; Multiple Solutions - Elevation Map](#section1.6.3)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.6.4 &nbsp;&nbsp; Multiple Solutions - Physical Map](#section1.6.4)

## <a name="section1">1&nbsp;&nbsp;&nbsp;&#8239; SLAM CALCULATOR OVERVIEW</a>

### <a name="section1.1">1.1&nbsp;&nbsp;&#8239; Query Open Topography for DEM File</a>

Import the SLAM calculator as 'slam'.

``` python
import geo_slam_calculator_v1 as slam
```

### <a name="section1.1.0">1.1.0&nbsp;&nbsp; Set DEM File Boundaries</a>

``` python
area = slam.DEM(longitude=-120.160, latitude=39.438, lon_del=0.2, lat_del=0.2)

lat_min, lat_max, lon_min, lon_max = area.get_bounds()

print(lat_min, lat_max, lon_min, lon_max)

```  

``` 
(39.238, 39.638000000000005, -119.96, -120.36)
```  


### <a name="section1.1.1">1.1.1&nbsp;&nbsp;&#8239; Get DEM File</a>

``` python
dem_file = area.get_dem(lat_min, lat_max, lon_min, lon_max)
```  

``` 
Begin Downloading DEM File...  
Downloaded DEM file in 7.6 seconds  
Processing...  
Complete.  
```  

### <a name="section1.2">1.2&nbsp;&nbsp; Get Quaternary Faults and Folds Shapefile</a>

``` python
from geo_slam_calculator_v1 import qFaults
```

### <a name="section1.2.0">1.2.0&nbsp;&nbsp; Instantiate QFaults Class</a>

``` python
qfaults = qFaults.get_qfaults()
```

### <a name="section1.2.1">1.2.1&nbsp;&nbsp;&#8239; Different Shape Files Available via USGS</a>

Default value for `get_qfaults` for the file name of the shape file is 'Qfaults_GIS'. Other files can be found on the [qfaults](https://earthquake.usgs.gov/static/lfs/nshm/qfaults/) page. However, not all of the files are shapefiles. If the selection is not a shape file, it will return an error.

### <a name="section1.3">1.3&nbsp;&nbsp; Obtain Event Data</a>

### <a name="section1.3.0">1.3.0&nbsp;&nbsp; Instantiate the 'get_data' Class</a>

``` python 
data = slam.get_data(lat_min=lat_min, lat_max=lat_max, lon_min=lon_min, lon_max=lon_max)
``` 

### <a name="section1.3.1">1.3.1&nbsp;&nbsp;&#8239; Query for Events within the DEM Area</a>

``` python
events_1983 = data.event_query(start_time='1983-07-02', end_time='1983-07-04', min_mag=3)
```

```
Downloaded Regional Earthquake Data in 0.6760 seconds
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_1.png)

### <a name="section1.3.2">1.3.2&nbsp;&nbsp; Get Individual Focal Data</a>

``` python
focal_data_1983 = data.focal_data(earthquakes=events_1983)
focal_data_1983.focal_data
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_2.png)

### <a name="section1.3.3">1.3.3&nbsp;&nbsp; Viewing Error Data</a>

``` python
focal_data_1983.error_data
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_3.png)

### <a name="section1.3.4">1.3.4&nbsp;&nbsp; Focal and Error Data Combined</a>

``` python
eq1_1983 = focal_data_1983.data[focal_data_1983.data['ID']=='B2'].reset_index(drop=True)
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_4.png)  
![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_5.png)

### <a name="section1.4">1.4&nbsp;&nbsp; Prepare Variables for Swath Calculations</a>

### <a name="section1.4.0">1.4.0&nbsp;&nbsp; Instantiate the 'swaths' Class</a>

``` python
swaths_init = slam.swaths(elevation=dem_file.elevation)
```

### <a name="section1.4.1">1.4.1&nbsp;&nbsp;&#8239; Calculate Grid North Adjustment</a>

``` python
gridNorthAdjustment_1983 = swaths_init.grid_adjustment(longitude=-120.160, latitude=39.438, zoneMeridian=-123)
```

```
Grid North Adjustment: -1.80
```

### <a name="section1.4.2">1.4.2&nbsp;&nbsp; Combine Focal Data Points</a>

``` python
focal_data_1983 = swaths_init.focal_metrics(lon=-120.206, lat=39.412, depth=11.05)
```

```
Latitude: 39.412
Longitude: -120.206
Depth: -11050.0 meters
```

### <a name="section1.4.3">1.4.3&nbsp;&nbsp; Computations of the 1st Nodal Plane</a>

``` python
nodal_comps_1983 = swaths_init.nodal_comps(strike=eq1_1983.np1_strike, grid_adjust=gridNorthAdjustment_1983, 
                                           strike_uncert=eq1_1983.np1S_uncert, plunge=eq1_1983.np1_dip,
                                           dip_ang=eq1_1983.np1D_uncert)  

```  

```
Dip Trend: 300.0 
Dip Trend + North Grid Adjustment: 298.2 
Dip Trend Uncertainty: 8.0 
Dip Plunge: 80.0
Dip Angle Uncertainty: 13.0
```

### <a name="section1.4.4">1.4.4&nbsp;&nbsp; Determine Errors Relative to the Nodal Plane</a>

``` python
err_comps_1983 = swaths_init.err_computations(eh1=300, eh2=300, eh1Az=45, ez=0.8, grid_adjust=gridNorthAdjustment_1983)

``` 

```
eh1: 300.0 meters
eh1 Azimuth: 43.2 
eh2: 300.0 meters
ez: 800.0 meters
```

### <a name="section1.4.5">1.4.5&nbsp;&nbsp; Calculate Light Direction for DEM</a>

``` python
lightDirection_1983 = swaths_init.light_direction(nodal_comps_1983[1])
```

```
Light Direction: 61.80 
```

### <a name="section1.5">1.5&nbsp;&nbsp; Calculate Swaths and Seismo-Lineament Bounds</a>

### <a name="section1.5.0">1.5.0&nbsp;&nbsp; Calculate Swaths</a>

``` python
swaths_1983 = swaths_init.swath_calc(npDipPlunge=nodal_comps_1983[3], npDipAngUncert=nodal_comps_1983[4], 
                                     npDipTr=nodal_comps_1983[1], npDipTrendUncert=nodal_comps_1983[2], 
                                     widthFactor=1.5, multiplier=1.5, cellsize=dem_file.cellsize, 
                                     cellsize_res=30, eh1=err_comps_1983[0], eh1Az=err_comps_1983[1], 
                                     eh2=err_comps_1983[2], ez=err_comps_1983[3], lat=focal_data_1983[0], 
                                     lon=focal_data_1983[1], focalDepth=focal_data_1983[2], 
                                     bounds=dem_file.bounds, thin=False)
```                                     

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_7.png)

### <a name="section1.5.1">1.5.1&nbsp;&nbsp;&#8239; Determine Seismo-Lineament Bounds</a>

``` python
swaths_shade_1983 = swaths_init.get_shade(swaths_1983.swaths, corners_fill=['NE', 'SW'])
```

```
Begin computing Seismo-Lineament boundary area
Finished assessment of Seismo-Lineament boundary area in 10.39 seconds
```

### <a name="section1.6">1.6&nbsp;&nbsp; Visualize Seismo-Lineament Bounds</a>

### <a name="section1.6.0">1.6.0&nbsp;&nbsp; Instantiate the 'SLAM_Viz' Class</a>

``` python
maps = slam.SLAM_viz(elevation=dem_file.elevation)
```

### <a name="section1.6.1">1.6.1&nbsp;&nbsp;&#8239; Elevation Map using Open Topography DEM File</a>

``` python
maps.elevation_map(middle_road=swaths_1983.middle_road, swaths_shade=swaths_shade_1983, 
                   lightDirection=lightDirection_1983, altDeg=12.5, lon=-120.206, lat=39.412, 
                   lon_max=lon_max, lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, 
                   strike=eq1_1983.np1_strike, dip=eq1_1983.np1_dip, rake=eq1_1983.np1_rake, 
                   faults=qfaults, title='A2')
```  


<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_elev_1983.png"/></p>

### <a name="section1.6.2">1.6.2&nbsp;&nbsp; Physical Map using Stamen and OpenStreetMap</a>

``` python
maps.physical_map(middle_road=swaths_1983.middle_road, swaths_shade=swaths_shade_1983, 
                  lon=focal_data_1983[1], lat=focal_data_1983[0], lon_max=lon_max, 
                  lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, strike=eq1_1983.np1_strike, 
                  dip=eq1_1983.np1_dip, rake=eq1_1983.np1_rake, title='A2', tiler_size=11, faults=qfaults)
```  


<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_phys_1983.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>

### <a name="section1.6.3">1.6.3&nbsp;&nbsp; Multiple Solutions - Elevation Map</a>

_**These are the multiple solutions taken from section 2, the Ashburn thesis, section of this document.**_

Must put items into a list:

``` python
swaths_mult = [swaths.swaths, swaths_1983.swaths, swaths_1992.swaths]
middle_road_mult = [swaths.middle_road, swaths_1983.middle_road, swaths_1992.middle_road]
swaths_shade_mult = [swaths_shade, swaths_shade_1983, swaths_shade_1992]
lon_mult = [focal_data[1], focal_data_1983[1], focal_data_1992[1]]
lat_mult = [focal_data[0], focal_data_1983[0], focal_data_1992[0]]
strike_mult = [44, eq1_1983.np1_strike, eq1_1992.np1_strike]
dip_mult = [80, eq1_1983.np1_dip, eq1_1992.np1_dip]
rake_mult = [180, eq1_1983.np1_rake, eq1_1992.np1_rake]
title = ['A1', 'A2', 'A3']
colors_ = ['lightblue', 'green', 'yellow']
```

``` python
maps.elevation_mult(swaths_shade=swaths_shade_mult, lightDirection=lightDirection_1992, altDeg=12.5, 
                    lon=lon_mult, lat=lat_mult, lon_max=lon_max, lon_min=lon_min, 
                    lat_max=lat_max, lat_min=lat_min, strike=strike_mult, dip=dip_mult, 
                    rake=rake_mult, title=title, colors_=colors_, faults=qfaults)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_elev_all.png"/></p>

### <a name="section1.6.4">1.6.4&nbsp;&nbsp; Multiple Solutions - Physical Map</a>

``` python
maps.physical_mult(lon=lon_mult, lat=lat_mult, lon_max=lon_max, lon_min=lon_min, 
                   lat_max=lat_max, lat_min=lat_min, strike=strike_mult, 
                   dip=dip_mult, rake=rake_mult, title=title, tiler_size=11, 
                   faults=qfaults, focal_size=0.5)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_phys_all.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>