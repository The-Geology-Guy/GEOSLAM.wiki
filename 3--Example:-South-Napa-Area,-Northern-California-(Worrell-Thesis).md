### &nbsp; [3&nbsp;&nbsp;&nbsp; SOUTH NAPA AREA, NORTHERN CALIFORNIA - WORRELL THESIS](#section3)  

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [3.1 &nbsp;&nbsp;&#8239; 2014 Magnitude 3.9 Earthquake](#section3.1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [3.2 &nbsp;&nbsp; 2014 Magnitude 3.8 Earthquake](#section3.2)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [3.3 &nbsp;&nbsp; 2014 Magnitude 3.6 Earthquake](#section3.3)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [3.4 &nbsp;&nbsp; Combined Solutions](#section3.4)

## <a name="section3">3&nbsp;&nbsp;&nbsp;&#8239; SOUTH NAPA AREA, NORTHERN CALIFORNIA - WORRELL THESIS</a>

#### Import the Slam Calculator Package

``` python
import geo_slam_calculator_v1 as slam
```

#### Define the DEM area

``` python
area = slam.DEM(longitude=-122.28996, latitude=38.17058, lon_del=0.2, lat_del=0.2)

lat_min, lat_max, lon_min, lon_max = area.get_bounds()
lat_min, lat_max, lon_min, lon_max

dem_file = area.get_dem(lat_min, lat_max, lon_min, lon_max)
```

``` 
Begin Downloading DEM File...  
Downloaded DEM file in 7.1 seconds  
Processing...  
Complete.  
```  

#### Get Quaternary Faults and Folds Shapefile

``` python
from geo_slam_calculator_v1 import qFaults

qfaults = qFaults.get_qfaults()
```

```
Warning: Be courteous to the USGS API and do not download this file more than once, as this is a very large file.
Downloaded Quaternary Faults and Folds Shape File in 1.3 seconds
```

### <a name="section3.1">3.1&nbsp;&nbsp;&#8239; 2014 Magnitude 3.9 Earthquake</a>

#### Get the Earthquake Data for the 2014 Magnitude 3.9 Earthquake

``` python
data = slam.get_data(lat_min=lat_min, lat_max=lat_max, lon_min=lon_min, lon_max=lon_max)
```

``` python
events_2014 = data.event_query(start_time='2014-08-25', end_time='2014-08-27', min_mag=3.9)
```

```
Downloaded Regional Earthquake Data in 0.6760 seconds
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014a_2.png)

``` python
focal_data_2014 = data.focal_data(earthquakes=events_2014)
focal_data_2014.focal_data
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014a_3.png)

``` python
focal_data_2014.error_data
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014a_4.png)

#### Filter the data for the earthquake of interest

``` python
eq1_2014 = focal_data_2014.data[focal_data_2014.data['ID']=='A'].reset_index(drop=True)
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014a_5.png)  
![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014a_6.png)

#### Prepare Variables for Swath Calculation

The `err_computations` function below is using the arguements provided in the Worrell thesis project.

``` python
swaths_init = slam.swaths(elevation=dem_file.elevation)

# Calculate the Grid North Adjustment
gridNorthAdjustment_2014 = swaths_init.grid_adjustment(longitude=-122.28996, latitude=38.17058, zoneMeridian=-123)

# Combine Focal Data Points
focal_data_2014 = swaths_init.focal_metrics(lon=eq1_2014.longitude[0], lat=eq1_2014.latitude[0], depth=10.183)

# Nodal 1 Computations
nodal_comps_2014 = swaths_init.nodal_comps(strike=eq1_2014.np2_strike, grid_adjust=gridNorthAdjustment_2014, 
                                      strike_uncert=eq1_2014.np2S_uncert, plunge=eq1_2014.np2_dip,
                                      dip_ang=eq1_2014.np2D_uncert)

# Determine Errors Relative to the Nodal Plane
err_comps_2014 = swaths_init.err_computations(eh1=26, eh2=26, eh1Az=90, ez=0.026, 
                                         grid_adjust=gridNorthAdjustment_2014)

# Calculate the Light Direction for the DEM map
lightDirection_2014 = swaths_init.light_direction(nodal_comps_2014[1])

```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014a_7.png)

#### Calculate Swath Bounds

``` python
swaths_2014 = swaths_init.swath_calc(npDipPlunge=nodal_comps_2014[3], npDipAngUncert=nodal_comps_2014[4], 
                                     npDipTr=nodal_comps_2014[1], npDipTrendUncert=nodal_comps_2014[2], 
                                     widthFactor=1.5, multiplier=1.5, cellsize=dem_file.cellsize, 
                                     cellsize_res=30, eh1=err_comps_2014[0], eh1Az=err_comps_2014[1], 
                                     eh2=err_comps_2014[2], ez=err_comps_2014[3], lat=focal_data_2014[0], 
                                     lon=focal_data_2014[1], focalDepth=focal_data_2014[2], 
                                     bounds=dem_file.bounds, thin=True)
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014a_8.png)

#### Calculate Swath Shading

``` python
swaths_shade_2014 = swaths_init.get_shade(swaths_2014.swaths, trend='NS')
```

```
Begin computing Seismo-Lineament boundary area
Finished assessment of Seismo-Lineament boundary area in 10.31 seconds
```

#### Plot Swaths for 2014 Earthquake

``` python
maps = slam.SLAM_viz(elevation=dem_file.elevation)
```

``` python
maps.elevation_map(middle_road=swaths_2014.middle_road, swaths_shade=swaths_shade_2014, 
                   lightDirection=lightDirection_2014, altDeg=12.5, lon=eq1_2014.longitude[0], lat=eq1_2014.latitude[0], 
                   lon_max=lon_max, lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, 
                   strike=eq1_2014.np1_strike, dip=eq1_2014.np1_dip, rake=eq1_2014.np1_rake, title='A1')
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/napa_elev_2014a.png"/></p>

``` python
maps.physical_map(middle_road=swaths_2014.middle_road, swaths_shade=swaths_shade_2014, 
                  lon=focal_data_2014[1], lat=focal_data_2014[0], lon_max=lon_max, 
                  lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, strike=eq1_2014.np1_strike, 
                  dip=eq1_2014.np1_dip, rake=eq1_2014.np1_rake, title='A1', tiler_size=11)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/napa_phys_2014a.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>

### <a name="section3.2">3.2&nbsp;&nbsp; 2014 Magnitude 3.8 Earthquake</a>

#### Get the Earthquake Data for the 2014 Magnitude 3.8 Earthquake

``` python
data = slam.get_data(lat_min=lat_min, lat_max=lat_max, lon_min=lon_min, lon_max=lon_max)
```

``` python
events_2014_b = data.event_query(start_time='2014-08-23', end_time='2014-08-25', min_mag=3.6)
```

```
Downloaded Regional Earthquake Data in 1.2241 seconds
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014b_2.png)

``` python
focal_data_2014_b = data.focal_data(earthquakes=events_2014_b)
focal_data_2014_b.focal_data
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014b_3.png)

``` python
focal_data_2014_b.error_data
```

![image](images/2014b_4.png)

#### Filter the data for the earthquake of interest

``` python
eq1_2014_b = focal_data_2014_b.data[focal_data_2014_b.data['ID']=='B'].reset_index(drop=True)
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014b_5.png)  
![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014b_6.png)

#### Prepare Variables for Swath Calculation

The `err_computations` function below is using the arguements provided in the Worrell thesis project.

``` python
swaths_init = slam.swaths(elevation=dem_file.elevation)

# Calculate the Grid North Adjustment
gridNorthAdjustment_2014_b = swaths_init.grid_adjustment(longitude=-122.28996, latitude=38.17058, zoneMeridian=-123)

# Combine Focal Data Points
focal_data_2014_b = swaths_init.focal_metrics(lon=eq1_2014_b.longitude[0], lat=eq1_2014_b.latitude[0], depth=9.121)

# Nodal 1 Computations
nodal_comps_2014_b = swaths_init.nodal_comps(strike=eq1_2014_b.np1_strike, grid_adjust=gridNorthAdjustment_2014_b, 
                                      strike_uncert=eq1_2014_b.np1S_uncert, plunge=eq1_2014_b.np1_dip,
                                      dip_ang=eq1_2014_b.np1D_uncert)

# Determine Errors Relative to the Nodal Plane
err_comps_2014_b = swaths_init.err_computations(eh1=14, eh2=14, eh1Az=90, ez=0.014, 
                                                grid_adjust=gridNorthAdjustment_2014_b)

# Calculate the Light Direction for the DEM map
lightDirection_2014_b = swaths_init.light_direction(nodal_comps_2014_b[1])

```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014b_7.png)

#### Calculate Swath Bounds

``` python
swaths_2014_b = swaths_init.swath_calc(npDipPlunge=nodal_comps_2014_b[3], npDipAngUncert=nodal_comps_2014_b[4], 
                                       npDipTr=nodal_comps_2014_b[1], npDipTrendUncert=nodal_comps_2014_b[2], 
                                       widthFactor=1.5, multiplier=1.5, cellsize=dem_file.cellsize, 
                                       cellsize_res=30, eh1=err_comps_2014_b[0], eh1Az=err_comps_2014_b[1], 
                                       eh2=err_comps_2014_b[2], ez=err_comps_2014_b[3], lat=focal_data_2014_b[0], 
                                       lon=focal_data_2014_b[1], focalDepth=focal_data_2014_b[2], 
                                       bounds=dem_file.bounds, thin=True)
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014b_8.png)

#### Calculate Swath Shading

``` python
swaths_shade_2014_b = swaths_init.get_shade(swaths_2014_b.swaths, corners_fill=['NW', 'SW', 'SE'], trend='NS')
```

```
Begin computing Seismo-Lineament boundary area
Finished assessment of Seismo-Lineament boundary area in 10.91 seconds
```

#### Plot Swaths for 2014 Earthquake

``` python
maps = slam.SLAM_viz(elevation=dem_file.elevation)
```

``` python
maps.elevation_map(middle_road=swaths_2014_b.middle_road, swaths_shade=swaths_shade_2014_b, 
                   lightDirection=lightDirection_2014_b, altDeg=12.5, lon=focal_data_2014_b[1], 
                   lat=focal_data_2014_b[0], lon_max=lon_max, lon_min=lon_min, 
                   lat_max=lat_max, lat_min=lat_min, strike=eq1_2014_b.np2_strike, dip=eq1_2014_b.np2_dip, 
                   rake=eq1_2014_b.np2_rake, faults=qfaults, title='A2')
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/napa_elev_2014b.png"/></p>

``` python
maps.physical_map(middle_road=swaths_2014_b.middle_road, swaths_shade=swaths_shade_2014_b, 
                  lon=focal_data_2014_b[1], lat=focal_data_2014_b[0], lon_max=lon_max, lon_min=lon_min, 
                  lat_max=lat_max, lat_min=lat_min, strike=eq1_2014_b.np2_strike, 
                  dip=eq1_2014_b.np2_dip, rake=eq1_2014_b.np2_rake, title='A2', faults=qfaults, tiler_size=11)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/napa_phys_2014b.png"/></p>

Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a>

### <a name="section3.3">3.3&nbsp;&nbsp; 2014 Magnitude 3.6 Earthquake</a>

#### Get the Earthquake Data for the 2014 Magnitude 3.6 Earthquake

This keys off of the data pulled in the previous section.  

``` python
focal_data_2014_b = data.focal_data(earthquakes=events_2014_b)
eq1_2014_c = focal_data_2014_b.data[focal_data_2014_b.data['ID']=='A'].reset_index(drop=True)
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014c_4.png)  
![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014c_5.png)

#### Prepare Variables for Swath Calculation

The `err_computations` function below is using the arguements provided in the Worrell thesis project.

``` python
swaths_init = slam.swaths(elevation=dem_file.elevation)

# Calculate the Grid North Adjustment
gridNorthAdjustment_2014_c = swaths_init.grid_adjustment(longitude=-122.28996, latitude=38.17058, zoneMeridian=-123)

# Combine Focal Data Points
focal_data_2014_c = swaths_init.focal_metrics(lon=eq1_2014_c.longitude[0], lat=eq1_2014_c.latitude[0], depth=9.121)

# Nodal 1 Computations
nodal_comps_2014_c = swaths_init.nodal_comps(strike=eq1_2014_c.np2_strike, grid_adjust=gridNorthAdjustment_2014_c, 
                                      strike_uncert=eq1_2014_c.np2S_uncert, plunge=eq1_2014_c.np2_dip,
                                      dip_ang=eq1_2014_c.np2D_uncert)

# Determine Errors Relative to the Nodal Plane
err_comps_2014_c = swaths_init.err_computations(eh1=20, eh2=20, eh1Az=90, ez=0.021, 
                                                grid_adjust=gridNorthAdjustment_2014_c)

# Calculate the Light Direction for the DEM map
lightDirection_2014_c = swaths_init.light_direction(nodal_comps_2014_c[1])

```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014c_6.png)

#### Calculate Swath Bounds

``` python
swaths_2014_c = swaths_init.swath_calc(npDipPlunge=nodal_comps_2014_c[3], npDipAngUncert=nodal_comps_2014_c[4], 
                                       npDipTr=nodal_comps_2014_c[1], npDipTrendUncert=nodal_comps_2014_c[2], 
                                       widthFactor=1.5, multiplier=1.5, cellsize=dem_file.cellsize, 
                                       cellsize_res=30, eh1=err_comps_2014_c[0], eh1Az=err_comps_2014_c[1], 
                                       eh2=err_comps_2014_c[2], ez=err_comps_2014_c[3], lat=focal_data_2014_c[0], 
                                       lon=focal_data_2014_c[1], focalDepth=focal_data_2014_c[2], 
                                       bounds=dem_file.bounds, thin=True)
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/2014c_7.png)

#### Calculate Swath Shading

``` python
swaths_shade_2014_c = swaths_init.get_shade(swaths_2014_c.swaths, trend='NS', corners_fill=['SW'])

```

```
Begin computing Seismo-Lineament boundary area
Finished assessment of Seismo-Lineament boundary area in 10.91 seconds
```

#### Plot Swaths for 2014 Earthquake

``` python
maps = slam.SLAM_viz(elevation=dem_file.elevation)
```

``` python
maps.elevation_map(middle_road=swaths_2014_c.middle_road, swaths_shade=swaths_shade_2014_c, 
                   lightDirection=lightDirection_2014_c, altDeg=12.5, 
                   lon=focal_data_2014_c[1], lat=focal_data_2014_c[0], lon_max=lon_max, lon_min=lon_min, 
                   lat_max=lat_max, lat_min=lat_min, strike=eq1_2014_c.np2_strike, dip=eq1_2014_c.np2_dip, 
                   rake=eq1_2014_c.np2_rake, faults=qfaults, title='A3')
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/napa_elev_2014c.png"/></p>

``` python
maps.physical_map(middle_road=swaths_2014_c.middle_road, swaths_shade=swaths_shade_2014_c, 
                  lon=focal_data_2014_c[1], lat=focal_data_2014_c[0], 
                  lon_max=lon_max, lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, strike=eq1_2014_c.np2_strike, 
                  dip=eq1_2014_c.np2_dip, rake=eq1_2014_c.np2_rake, title='A3', faults=qfaults, tiler_size=11)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/napa_phys_2014c.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>

### <a name="section3.4">3.4&nbsp;&nbsp; Combined Solutions</a>

``` python
swaths_mult = [swaths_2014.swaths, swaths_2014_b.swaths, swaths_2014_c.swaths]
middle_road_mult = [swaths_2014.middle_road, swaths_2014_b.middle_road, swaths_2014_c.middle_road]
swaths_shade_mult = [swaths_shade_2014, swaths_shade_2014_b, swaths_shade_2014_c]
lon_mult = [focal_data_2014[1], focal_data_2014_b[1], focal_data_2014_c[1]]
lat_mult = [focal_data_2014[0], focal_data_2014_b[0], focal_data_2014_c[0]]
strike_mult = [eq1_2014.np1_strike, eq1_2014_b.np1_strike, eq1_2014_c.np1_strike]
dip_mult = [eq1_2014.np1_dip, eq1_2014_b.np1_dip, eq1_2014_c.np1_dip]
rake_mult = [eq1_2014.np1_rake, eq1_2014_b.np1_rake, eq1_2014_c.np1_rake]
title = ['A1', 'A2', 'A3']
colors_ = ['lightblue', 'green', 'yellow']
```

``` python
maps.elevation_mult(swaths_shade=swaths_shade_mult, lightDirection=lightDirection_2014, altDeg=12.5, 
                    lon=lon_mult, lat=lat_mult, lon_max=lon_max, lon_min=lon_min, 
                    lat_max=lat_max, lat_min=lat_min, strike=strike_mult, dip=dip_mult, 
                    rake=rake_mult, title=title, colors_=colors_)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/napa_elev_all.png"/></p>

``` python
maps.physical_mult(lon=lon_mult, lat=lat_mult, lon_max=lon_max, lon_min=lon_min, 
                   lat_max=lat_max, lat_min=lat_min, strike=strike_mult, 
                   dip=dip_mult, rake=rake_mult, title=title, tiler_size=11, focal_size=0.5)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/napa_phys_all.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>

---