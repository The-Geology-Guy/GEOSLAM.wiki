### &nbsp; [2&nbsp;&nbsp;&nbsp; TRUCKEE AREA, NORTHERN CALIFORNIA - ASHBURN THESIS](#section2)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.1 &nbsp;&nbsp;&#8239; 1966 Magnitude 6.0 Earthquake](#section2.1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.2 &nbsp;&nbsp; 1983 Magnitude 4.0 Earthquake](#section2.2)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.3 &nbsp;&nbsp; 1992 Magnitude 3.2 Earthquake](#section2.3)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.4 &nbsp;&nbsp; Combined Solutions](#section2.4)

## <a name="section2">2&nbsp;&nbsp;&nbsp;&#8239; TRUCKEE AREA, NORTHERN CALIFORNIA - ASHBURN THESIS</a>

#### Import the Slam Calculator Package

``` python
import geo_slam_calculator_v1 as slam
```

#### Define the DEM area

``` python
area = slam.DEM(longitude=-120.160, latitude=39.438, lon_del=0.2, lat_del=0.2)

lat_min, lat_max, lon_min, lon_max = area.get_bounds()
lat_min, lat_max, lon_min, lon_max

dem_file = area.get_dem(lat_min, lat_max, lon_min, lon_max)
```

``` 
Begin Downloading DEM File...  
Downloaded DEM file in 7.6 seconds  
Processing...  
Complete.  
```  

#### Get Quaternary Faults and Folds Shapefile

``` python
from geo_slam_calculator_v1 import qFaults

qfaults = qFaults.get_qfaults(qfaults_file='hazfaults2014')
```

```
Warning: Be courteous to the USGS API and do not download this file more than once, as this is a very large file.
Downloaded Quaternary Faults and Folds Shape File in 1.9 seconds
```

### <a name="section2.1">2.1&nbsp;&nbsp;&#8239; 1966 Magnitude 6.0 Earthquake</a>

#### Get the Earthquake Data for the 1966 Earthquake (not available from USGS)

Since the strike, dip, and rake for the nodal planes are not yet available via the API, these must be manually entered into the `nodal_comps` function below.

Additionally, since the error calculations are not available via the API, the error calculations should be entered in the `err_computations` function below.

``` python
swaths_init = slam.swaths(elevation=dem_file.elevation)

# Calculate the Grid North Adjustment
gridNorthAdjustment = swaths_init.grid_adjustment(longitude=-120.160, latitude=39.438, zoneMeridian=-123)

# Combine Focal Data Points
focal_data = swaths_init.focal_metrics(lon=-120.160, lat=39.438, depth=10)

# Nodal 1 Computations
nodal_comps = swaths_init.nodal_comps(strike=44, grid_adjust=gridNorthAdjustment, 
                                      strike_uncert=0, plunge=80,
                                      dip_ang=0)

# Determine Errors Relative to the Nodal Plane
err_comps = swaths_init.err_computations(eh1=2000, eh2=2000, eh1Az=45, ez=2, 
                                         grid_adjust=gridNorthAdjustment)

# Calculate the Light Direction for the DEM map
lightDirection = swaths_init.light_direction(nodal_comps[1])

```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1966_1.png)

#### Calcualte Swath Bounds

``` python
swaths = swaths_init.swath_calc(npDipPlunge=nodal_comps[3], npDipAngUncert=nodal_comps[4], 
                                npDipTr=nodal_comps[1], npDipTrendUncert=nodal_comps[2], 
                                widthFactor=1, multiplier=1.5, cellsize=dem_file.cellsize, 
                                cellsize_res=30, eh1=err_comps[0], eh1Az=err_comps[1], 
                                eh2=err_comps[2], ez=err_comps[3], lat=focal_data[0], 
                                lon=focal_data[1], focalDepth=focal_data[2], 
                                bounds=dem_file.bounds, thin=True)
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1966_2.png)

#### Calculate Swath Shading

``` python
swaths_shade = swaths_init.get_shade(swaths.swaths, trend='EW')
```

```
Begin computing Seismo-Lineament boundary area
Finished assessment of Seismo-Lineament boundary area in 9.81 seconds
```

#### Plot Swaths for the 1966 Earthquake

``` python
maps = slam.SLAM_viz(elevation=dem_file.elevation)
```

``` python
maps.elevation_map(middle_road=swaths.middle_road, swaths_shade=swaths_shade, lightDirection=lightDirection, altDeg=12.5, 
                   lon=focal_data[1], lat=focal_data[0], lon_max=lon_max, lon_min=lon_min, 
                   lat_max=lat_max, lat_min=lat_min, strike=44, dip=80, 
                   rake=180, title='A1', faults=qfaults, facecolor='w', bgcolor='k')
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_elev_1966.png"/></p>

``` python
maps.physical_map(middle_road=swaths.middle_road, swaths_shade=swaths_shade, lon=focal_data[1], lat=focal_data[0], lon_max=lon_max, 
                  lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, strike=44, 
                  dip=80, rake=180, title='A1', faults=qfaults, 
                  facecolor='w', bgcolor='k', tiler_size=11)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_phys_1966.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>

### <a name="section2.2">2.2&nbsp;&nbsp; 1983 Magnitude 4.0 Earthquake</a>

#### Get the Earthquake Data for the 1983 Earthquake

``` python
data = slam.get_data(lat_min=lat_min, lat_max=lat_max, lon_min=lon_min, lon_max=lon_max)
```

``` python
events_1983 = data.event_query(start_time='1983-07-02', end_time='1983-07-04', min_mag=3)
```

```
Downloaded Regional Earthquake Data in 0.6760 seconds
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_1.png)

``` python
focal_data_1983 = data.focal_data(earthquakes=events_1983)
focal_data_1983.focal_data
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_2.png)

``` python
focal_data_1983.error_data
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_3.png)

---

#### Filter the data for the earthquake of interest

``` python
eq1_1983 = focal_data_1983.data[focal_data_1983.data['ID']=='B2'].reset_index(drop=True)
``` 

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_4.png)  
![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_5.png)

#### Prepare Variables for Swath Calculation

The `err_computations` function below is using the arguements provided in the Ashburn thesis project.

``` python
swaths_init = slam.swaths(elevation=dem_file.elevation)

# Calculate the Grid North Adjustment
gridNorthAdjustment_1983 = swaths_init.grid_adjustment(longitude=-120.160, latitude=39.438, zoneMeridian=-123)

# Combine Focal Data Points
focal_data_1983 = swaths_init.focal_metrics(lon=-120.206, lat=39.412, depth=11.05)

# Nodal 1 Computations
nodal_comps_1983 = swaths_init.nodal_comps(strike=eq1_1983.np1_strike, grid_adjust=gridNorthAdjustment_1983, 
                                      strike_uncert=eq1_1983.np1S_uncert, plunge=eq1_1983.np1_dip,
                                      dip_ang=eq1_1983.np1D_uncert)

# Determine Errors Relative to the Nodal Plane
err_comps_1983 = swaths_init.err_computations(eh1=300, eh2=300, eh1Az=45, ez=0.8, 
                                         grid_adjust=gridNorthAdjustment_1983)

# Calculate the Light Direction for the DEM map
lightDirection_1983 = swaths_init.light_direction(nodal_comps_1983[1])

```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/overview_6.png)

#### Calcualte Swath Bounds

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

#### Calculate Swath Shading

``` python
swaths_shade_1983 = swaths_init.get_shade(swaths_1983.swaths, corners_fill=['NE', 'SW'])
```

```
Begin computing Seismo-Lineament boundary area
Finished assessment of Seismo-Lineament boundary area in 10.39 seconds
```

#### Plot Swaths for 1983 Earthquake

``` python
maps = slam.SLAM_viz(elevation=dem_file.elevation)
```

``` python
maps.elevation_map(middle_road=swaths_1983.middle_road, swaths_shade=swaths_shade_1983, 
                   lightDirection=lightDirection_1983, altDeg=12.5, lon=-120.206, lat=39.412, 
                   lon_max=lon_max, lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, 
                   strike=eq1_1983.np1_strike, dip=eq1_1983.np1_dip, rake=eq1_1983.np1_rake, 
                   faults=qfaults, title='A2')
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_elev_1983.png"/></p>

``` python
maps.physical_map(middle_road=swaths_1983.middle_road, swaths_shade=swaths_shade_1983, 
                  lon=focal_data_1983[1], lat=focal_data_1983[0], lon_max=lon_max, 
                  lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, strike=eq1_1983.np1_strike, 
                  dip=eq1_1983.np1_dip, rake=eq1_1983.np1_rake, title='A2', tiler_size=11, faults=qfaults)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_phys_1983.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>


### <a name="section2.3">2.3&nbsp;&nbsp; 1992 Magnitude 3.2 Earthquake</a>

#### Get the Earthquake Data for the 1992 Earthquake

``` python
events_1992 = data.event_query(start_time='1992-08-29', end_time='1992-08-31', min_mag=3)
```

```
Downloaded Regional Earthquake Data in 1.1810 seconds
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1992_1.png)

``` python
focal_data_1992 = data.focal_data(earthquakes=events_1992)
focal_data_1992.focal_data
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1992_2.png)

``` python
focal_data_1992.error_data
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1992_3.png)

``` python
eq1_1992 = focal_data_1992.data[focal_data_1992.data['ID']=='A2'].reset_index(drop=True)
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1992_4.png)
![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1992_5.png)

#### Prepare Variables for Swath Calculation

The `err_computations` function below is using the arguments provided in the Ashburn thesis project.

``` python
# Calculate the Grid North Adjustment
gridNorthAdjustment_1992 = swaths_init.grid_adjustment(longitude=-120.160, latitude=39.438, zoneMeridian=-123)

# Combine Focal Data Points
focal_data_1992 = swaths_init.focal_metrics(lon=eq1_1992.longitude[0], lat=eq1_1992.latitude[0], depth=5.344)

# Nodal 1 Computations
nodal_comps_1992 = swaths_init.nodal_comps(strike=eq1_1992.np2_strike, grid_adjust=gridNorthAdjustment_1992, 
                                      strike_uncert=eq1_1992.np2S_uncert, plunge=eq1_1992.np2_dip,
                                      dip_ang=eq1_1992.np2D_uncert)

# Determine Errors Relative to the Nodal Plane
err_comps_1992 = swaths_init.err_computations(eh1=539, eh2=26, eh1Az=64, ez=0.154, 
                                         grid_adjust=gridNorthAdjustment_1992)

# Calculate the Light Direction for the DEM map
lightDirection_1992 = swaths_init.light_direction(nodal_comps_1992[1])
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1992_6.png)

#### Calculate Swath Bounds

``` python
swaths_1992 = swaths_init.swath_calc(npDipPlunge=nodal_comps_1992[3], npDipAngUncert=nodal_comps_1992[4], 
                                     npDipTr=nodal_comps_1992[1], npDipTrendUncert=nodal_comps_1992[2], 
                                     widthFactor=1.5, multiplier=1.5, cellsize=dem_file.cellsize, 
                                     cellsize_res=30, eh1=err_comps_1992[0], eh1Az=err_comps_1992[1], 
                                     eh2=err_comps_1992[2], ez=err_comps_1992[3], lat=focal_data_1992[0], 
                                     lon=focal_data_1992[1], focalDepth=focal_data_1992[2], 
                                     bounds=dem_file.bounds, thin=False)
```

![image](https://github.com/The-Geology-Guy/SLAM/blob/main/images/1992_7.png)

#### Calculate Swath Shading

``` python
swaths_shade_1992 = swaths_init.get_shade(swaths_1992.swaths, corners_fill=['NE', 'SW'])
```

```
Begin computing Seismo-Lineament boundary area
Finished assessment of Seismo-Lineament boundary area in 10.36 seconds
```

#### Plot Swaths for 1992 Earthquake

``` python
maps.elevation_map(middle_road=swaths_1992.middle_road, swaths_shade=swaths_shade_1992, lightDirection=lightDirection_1992, altDeg=12.5, 
                   lon=focal_data_1992[1], lat=focal_data_1992[0], lon_max=lon_max, lon_min=lon_min, 
                   lat_max=lat_max, lat_min=lat_min, strike=eq1_1992.np2_strike, dip=eq1_1992.np2_dip, 
                   rake=eq1_1992.np2_rake, title='A3', faults=qfaults)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/truckee_elev_1992.png"/></p>

``` python
maps.physical_map(middle_road=swaths_1992.middle_road, swaths_shade=swaths_shade_1992, lon=focal_data_1992[1], lat=focal_data_1992[0], 
                  lon_max=lon_max, lon_min=lon_min, lat_max=lat_max, lat_min=lat_min, strike=eq1_1992.np2_strike, 
                  dip=eq1_1992.np2_dip, rake=eq1_1992.np2_rake, title='A3', tiler_size=11, faults=qfaults)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_phys_1992.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>

### <a name="section2.4">2.4&nbsp;&nbsp; Combined Solutions</a>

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

``` python
maps.physical_mult(lon=lon_mult, lat=lat_mult, lon_max=lon_max, lon_min=lon_min, 
                   lat_max=lat_max, lat_min=lat_min, strike=strike_mult, 
                   dip=dip_mult, rake=rake_mult, title=title, tiler_size=11, 
                   faults=qfaults, focal_size=0.5)
```

<p align="center"><img src="https://github.com/The-Geology-Guy/SLAM/blob/main/images/truckee_phys_all.png"/></p>

<p align="center">Map tiles by <a href='http://stamen.com'>Stamen Design</a>, under <a href='http://creativecommons.org/licenses/by/3.0'>CC BY 3.0</a>. Data by <a href='http://openstreetmap.org'>OpenStreetMap</a>, under <a href='http://www.openstreetmap.org/copyright'>ODbL</a></p>

---