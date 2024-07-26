# Monitoring Mining Impacts on Natural Resources with Remote Sensing 

Earth observation data enable efficient monitoring of environmental impact. Such data is furthermore leveraged to monitor the post-operational phase of mines, particularly for site clean-up, rehabilitation and waste management.

## Water

****
### Mapping water extent and seasonality 
****
[Water Bodies 2020-present (raster 100 m), global, monthly – version 1](https://land.copernicus.eu/en/products/water-bodies/water-bodies-global-v1-0-100m)

Detects the areas covered by inland water along the year providing the maximum and the minimum extent of the water surface as well as the seasonal dynamics. Monthly updates are available at global scale in the spatial resolution of 100 m and with the temporal extent from 2020 to present.

[Water Bodies 2014-2020 (raster 300 m), global, 10-daily – version 1](https://land.copernicus.eu/en/products/water-bodies/water-bodies-global-v1-0-300m)

Detects the areas covered by inland water providing the maximum and the minimum extent of the water surface as well as the seasonal dynamics. 10-daly data are available at global scale in the spatial resolution of 300 m and with the temporal extent from 2014 to 2020.

[Water and Wetness status 2018 (raster 10 m and 100 m), Europe, 3-yearly](https://land.copernicus.eu/en/products/high-resolution-layer-water-and-wetness/water-and-wetness-status-2018)

This product leverages both Sentinel-1 and Sentinel-2 images to enable effective mapping of land cover characteristics such as permanent water bodies, transitional water bodies, and soil wetness. Provides at pan-European level in the spatial resolution of 10 m and 100 m the occurrence of water and wet surfaces over the period from 2012 to 2018. Updated 3-yearly.

[Global Surface Water Explorer](https://global-surface-water.appspot.com/#page-top)
[Map](https://global-surface-water.appspot.com/map)

A virtual time machine that maps the location and temporal distribution of water surfaces at the global scale over the past 3.8 decades, and provides statistics on their extent and change to support better informed water-management decision-making.

Jointly developed by the European Commission’s Joint Research Centre, UN Environment and Google.
Spatial resolution: 30 m
Time coverage: 1984-2021

- The Water Occurrence dataset shows where surface water occurred between 1984 and 2021 (Always water, sometimes water in %).

- The Water Occurrence Change Intensity product shows where surface water occurrence increased, decreased or remained invariant between 1984 and 2021.

- The Water Seasonality product (2021) provides information concerning the intra-annual behavior of water surfaces. It separates permanent water bodies from seasonal. 

- The Water Recurrence map (1984-2021) documents the inter-annual variability of water availability. Shows how frequently water returns from one year to another (expressed as a percentage). 

- [Related Scientific Paper](https://www.nature.com/articles/nature20584.epdf?author_access_token=C5JSvooRop4jWxyp_qRPLNRgN0jAjWel9jnR3ZoTv0MqBuzCNsmw_DFxRd7sX93nfPzcbm_xTiPLlZMl7XrUhadm6EiT9cGdDNgn1s6EWrPWH3IeadLUjApplBoaS6xH)

- [Data User Guide](https://storage.cloud.google.com/global-surface-water/downloads_ancillary/DataUsersGuidev2021.pdf)


****
### Water Level
****

It is more for scientific and research applications.

Applications:

- Measure water level in pounds 
- Monitor water usage 


Products:

[Lake Water Level 1992-present (vector), global, Near Real Time – version 2](https://land.copernicus.eu/en/products/water-bodies/water-level-lakes-near-real-time-v2.0)

Defined as the height, in meters above the geoid, of the reflecting surface of continental water bodies. It is observed by space radar altimeters 

Only water bodies located along the satellite's ground tracks can be monitored, with a quality of measurement that not only depends of the size of the water body, but also on the reflecting targets in its surroundings such as topography or vegetation. Water Level is computed as time series over lakes and at the intersections of rivers and the satellite ground tracks.

Lake time series quality is also assessed using both absolute (comparisons within the product) and relative (comparison to other satellite and in situ products) validation metrics. Correlation coefficients with both external altimetry datasets are very high (>0.9 most of the time). The RMS is of the order of 10-20 cm for most lakes. We nevertheless point out that absolute reference can be questioned on some lakes either in the C-GLOPS or the comparison datasets. Comparisons to In-Situ datasets present very high correlation coefficients (> 0.9) and u-RMSE with a median value of 13cm over 69 altimetric / in-situ timeseries comparisons.

(https://land.copernicus.eu/en/technical-library/product-user-manual-near-real-time-water-level-lakes-and-rivers-v2.0/@@download/file)

Lakes area: 
- Target = 1 km x 1 km 

Rivers width:  - Threshold = 500 m - Target = 100 m 

A monthly composite of the product shall be distributed 
A 10-day composite of the product shall be distributed 
A daily product should be distributed (especially for rivers) 

Accuracy: 
15 to 20 cm for high water  
10 to 15 cm for low water (highest and lowest third in the levels in the timeseries) 


Sentinel 3

https://sentiwiki.copernicus.eu/web/altimetry-products

[Level-2](https://sentiwiki.copernicus.eu/web/altimetry-products#L2-Products) products according to the surface covered:

[Land thematic Products](https://sentiwiki.copernicus.eu/web/altimetry-products#Land-Thematic-Products) generated by the Land Production Services.

The Sentinel-3 STM Hydrology Thematic Products (SR_2_LAN_HY[3](https://sentiwiki.copernicus.eu/web/altimetry-products#3%3A-Valid-only-for-Land-products-with-BC-005%2C-operational-after-October-2023)) contain surface topography estimations of lakes and rivers.

Difficuties in accesing the data.


https://sentinels.copernicus.eu/documents/247904/1848151/Sentinel-3_Altimetry_Data_Access_and_Products.pdf

[Sentinel-3 SRAL Level 2](https://documentation.dataspace.copernicus.eu/Data/SentinelMissions/Sentinel3.html#sentinel-3-sral-level-2)

The [Sentinel-3 SRAL Level-2](https://sentinels.copernicus.eu/web/sentinel/user-guides/sentinel-3-altimetry/processing-levels/level-2) product is a higher-level processed product that contains more detailed and refined geophysical parameters suitable for scientific and research applications. It contains advanced geophysical parameters such as sea surface height, significant wave height, and wind speed, that are derived from the SRAL Level-1 products using advanced processing algorithms and quality control procedures.

[HYDROCOASTAL Product](https://www.satoc.eu/projects/hydrocoastal/)

HYDROCOASTAL is a project funded by [ESA](https://eo4society.esa.int/) to maximise exploitation of SAR and SARin altimeter measurements in the coastal zone and inland waters, by evaluating and implementing new approaches to process SAR and SARin data from CryoSat-2, and SAR altimeter data from Sentinel-3A and Sentinel-3B.
The Final HYDROCOASTAL Product is now freely available on request. It contains L2 outputs from the different candidate algorithms over 25 regions, L3 water level and L4 River Discharge time series for nineteen inland water regions.

Validation:

https://sentinel.esa.int/web/success-stories/-/assuring-quality-for-copernicus-sentinel-3-altimetry-data-of-inland-water

Copernicus Sentinel-3 was found to provide remarkably accurate measurements, with a root mean square error of only 5 cm for the latest Sentinel-3 [hydrology data products](https://sentinels.copernicus.eu/web/sentinel/-/copernicus-sentinel-3-stm-land-thematic-products-operationa-release-of-pilot-data-set/1.6).

[WatAspace](https://business.esa.int/news/harnessing-space-technology-to-manage-water-levels-remote-areas)

The project uses satellite data (sentinel 3, 2 and 1) to estimate water levels. WatAspace technology uses three different sets of satellite data to create a unique picture of the status of a waterbody: radar altimeters provide a direct measurement of water level in rivers or reservoirs, optical sensors provide multi-band images containing different information about the water extent and shape of the water body, and Synthetic Aperture Radars provide images in which water bodies can be easily identified in dry areas. 


Papers:

- [Examining the performance of the Sentinel-3 coastal altimetry in the Baltic Sea using a regional high-resolution geoid model](https://ieeexplore.ieee.org/abstract/document/8453692/)

The Sentinel-3 data quality assessment yielded the root mean square error of 70 mm with respect to the TG+HDM derived SSH. The near-zero mean of discrepancies shows that there is no significant systematic bias between the land-bound geodetic infrastructure and Sentinel-3 SSH data. This accuracy is within the range aimed for modern marine geoid modelling (i.e. 5 cm).  

The SAR mode sharpens the signal over the conventionally formed footprint, squeezing it into rectangular area with 300 m width in the along-track direction

Sentinel-3A payload Ku/C SRAL altimeter operates always in SAR mode using LRM mode only as a backup. Its repetitive, sun synchronous orbit provides data on a track every 27 days (which will reach 13.5 days repeat cycle with Sentinel-3B). 

Companies:

[wataspace](https://business.esa.int/projects/wataspace)

Satellite images from different sensors (Sentinel-1, 2 and 3) have been used in order to enrich the information content and improve the update frequency. At the same time, meteorological data have been collected to provide valuable ancillary information to be later used in prediction mode. Then, tailored machine learning algorithms and physical models have been calibrated against historical water observations to estimate water discharge in rivers and water level in reservoirs.

(https://business.esa.int/news/harnessing-space-technology-to-manage-water-levels-remote-areas)

WatAspace technology uses three different sets of satellite data to create a unique picture of the status of a waterbody: radar altimeters provide a direct measurement of water level in rivers or reservoirs, optical sensors provide multi-band images containing different information about the water extent and shape of the water body, and Synthetic Aperture Radars provide images in which water bodies can be easily identified in dry areas. 

[Waterjade](https://waterjade.com/en/homepage/)

Waterjade Analytics is a decision support system for forecasting water in the environment and subsequent water supply planning.

[Tenevia](https://www.tenevia.com/en/)
monitor water levels to mitigate the threat of flood.


Sentinel 6

access data in [EUMETSAT data portal]
(https://data.eumetsat.int/extended?query=water%20level&filter=satellite__Sentinel-6&filter=instrument_type__Altimetric&filter=themes__Level%202%20Data)

****
### Water quality
****

[Lake Water Quality 2019-present (raster 100 m), global, 10-daily – version 1](https://land.copernicus.eu/en/products/water-bodies/lake-water-quality-v1-0-100m)

Provides semi-continuous observations for a large number of medium and large-sized lakes, according to the Global Lakes and Wetlands Database (GLWD) or otherwise of specific environmental monitoring interest. 10-daily observations are available in near real time in the spatial resolution of 100 m and and with the temporal extent from 2019 to present. Sensor: Sentinel-2 MSI. Update frequency as needed.

- [Algorithm theoretical basis document](https://land.copernicus.eu/en/technical-library/algorithm-theoretical-basis-document-lake-water-quality-v1.0/@@download/file)

Main layers of interest inside the product:
- turbidity_blended_mean
- trophic_state_index

Using Sentinel 2 and own processing schemes, this product could be improved for specific water bodies to 10 or 20 m resolution every 5 days.
[Acolite](https://github.com/acolite/acolite) software can be used for atmospheric correction and calculation of some water quality parameters.
[Acolite Manual](https://github.com/acolite/acolite/releases/download/20231023.0/acolite_manual_20231023.pdf)

Papers:

- [First Experiences in Mapping Lake Water Quality Parameters with Sentinel-2 MSI Imagery](https://www.mdpi.com/2072-4292/8/8/640): 
Water color can also be a variable of interest.

- [Optical remote sensing of large-scale water pollution in Angola and DR Congo caused by the Catoca mine tailings spill](https://www.sciencedirect.com/science/article/pii/S1569843223000596)
Sentinel-2 to track water pollution caused by tailings spill at Angolan diamond mine.

Companies:

- [WATERINSIGHT]( https://www.waterinsight.nl/)(Wageningen, Gelderland, The Netherlands):
Water quality information products with optical in situ sensor and satellite data processing.
Cyanobacteria monitoring systems. Operational water quality management.

- [Green Delta - Serene](https://www.greendelta.com/project/serene/) (Berlin, Germany)
The project foresees the upscaling of a water balance management system for mine sites, composed of remote sensing, Internet of Things (IoT) and data analytics. The combination of existing technologies with new ones developed during the project enables real time monitoring of water flows at mine sites, addressing water quality and quantity and the mine hydrogeological cycle.

****
### Water Temperature
****

[Lake Surface Water Temperature 2016-present (raster 1 km), global, Near Real Time – version 1](https://land.copernicus.eu/en/products/temperature-and-reflectance/lake-surface-water-temperature-near-real-time-v1-0-1km)

Provides the temperature of the lake surface. The near real time observations are available at global scale in the spatial resolution of 1 km and with the temporal extent from 2016 to present. AATSR (ENVISAT) and SLSTR-A/B (SENTINEL3) instruments. Update frequency as needed.

Water Temperature can be calculated also with Landsat (100m): [lakeCoSTR]( https://doi.org/10.1002/ecs2.4357): A tool to facilitate use of Landsat Collection 2 to estimate lake surface water temperatures.

Papers:

- [Lake Surface Water Temperature Derived from 35 Years of AVHRR Sensor Data for European Lakes](https://www.mdpi.com/2072-4292/10/7/990)

- [Thermal-infrared remote sensing of surface water–groundwater exchanges in a restored anastomosing channel (Upper Rhine River, France)](http://dx.doi.org/10.1002/hyp.11100 ). The potential for airborne thermal‐infrared remote sensing to map surface water–groundwater exchanges

****
### Soil Moisture
****
Applications:

- This variable is related to the content of water in the soil and with underground water.

Products:

[Copernicus Land Monitoring Service](https://land.copernicus.eu/en/products/soil-moisture) 

It provides a Surface Soil Moisture product over Europe, with 1 km resolution, for the period from 2014 to present. It uses Sentinel-1 C-SAR. 

Also the Soil Water Index products over Europe, with 1 km resolution, based on Surface Soil Moisture from Sentinel-1 C-band SAR and EUMETSAT H SAF Metop ASCAT surface soil moisture, for the period from 2015 to present. 

At a global scale it is provided with 0.1 degree or 12.5 km resolution, based on the same Metop ASCAT soil moisture observations, for the period from 2007 to present.

[Surface Soil Moisture 2014-present (raster 1 km), Europe, daily – version 1](https://land.copernicus.eu/en/products/soil-moisture/daily-surface-soil-moisture-v1.0)

Provides information on the relative water content of the top few centimeters soil, describing how wet or dry the soil is in its topmost layer, expressed in percent saturation. Daily observations are available for the continental Europe in the spatial resolution of 1 km and with the temporal extent from October 2014 to present. Archive with regular updates As Needed. Sensor Sentinel-1 C-SAR.

- [Product User Manual](https://land.copernicus.eu/en/technical-library/product-user-manual-surface-soil-moisture-version-1/@@download/file)

[Soil Water Index 2015-present (raster 1 km), Europe, daily – version 1](https://land.copernicus.eu/en/products/soil-moisture/daily-soil-water-index-europe-v1-0-1km)

Quantifies the moisture condition at various depths in the soil. Daily observations are available for the continental Europe in the spatial resolution of 1 km and with the temporal extent from January 2015 to present. Archive with regular updates as needed. Available within 2 days after observation. Sensor Sentinel-1 C-SAR and Metop ASCAT.

- [Product User Manual](https://land.copernicus.eu/en/technical-library/product-user-manual-soil-water-index-version-1/@@download/file)

The [Copernicus Climate Service](https://cds.climate.copernicus.eu/cdsapp#!/home) provides in the Climate Data Store:

[Soil moisture gridded data from 1978 to present](https://cds.climate.copernicus.eu/cdsapp#!/dataset/satellite-soil-moisture?tab=overview)

This dataset provides estimates of surface soil moisture over the globe from a large set of satellite sensors. It is based on the methodology developed in the ESA Climate Change Initiative for Soil Moisture and represents the current state-of-the-art for satellite-based soil moisture climate data record production. Spatial resolution of 0.25*0.25 (near the equator is equivalent to about 27-28 km). Temporal resolution: Daily, 10-day, Monthly.

Papers:

- [Long-term Landsat monitoring of mining subsidence based on spatiotemporal variations in soil moisture: A case study of Shanxi Province, China](https://www.sciencedirect.com/science/article/pii/S0303243421001549?via%3Dihub). Using NIR-SWIR, the soil moisture monitoring index (SMMI) was proposed and could be a good indicator of 0–5 cm topsoil moisture with an acceptable correlation (R2 = 0.53). The paper uses Landsat (30 m resolution) but it could also be aplicable using Sentinel 2 (20 m resolution).

- [Remote Sensing Monitoring of Soil Moisture in the Daliuta Coal Mine Based on SPOT 5/6 and Worldview-2](https://www.degruyter.com/document/doi/10.1515/geo-2019-0067/html). The Soil Moisture Monitor Index (SMMI) uses the distance from any point in the NIR-Red two-dimensional spectral feature space to the origin to characterize the soil moisture status in the study area. To understand the influence of underground mining disturbances on the shallow soil moisture.

- [ A roadmap for high-resolution satellite soil moisture applications – confronting product characteristics with user requirements]( https://doi.org/10.1016/j.rse.2020.112162)

Companies:

- [Satellite Imaging Corporation]( https://www.satimagingcorp.com/) is an official Value Added Reseller (VAR) of imaging and geospatial data products for: Satellogic, Planet, AT, SpaceWill. See [Soil Moisture and AI Water Management](https://www.satimagingcorp.com/applications/natural-resources/remote-sensing-climatology/)

- [ASTERRA](https://asterra.io/) (Rosh Ha'ayin, HaMerkaz, Israel): PolSAR Data to detect leaks, assess pipes and locate moisture near major installations. Soil Moisture monitoring for mining.

****
### Evaporation and evapotranspiration
****

Applications:

- Evaporation can be useful to monitor ponds or storage ponds in the mine.
- It can be used as an indirect proxy of water content in the ground or underground.

Products:

[ERA5-Land hourly data from 1950 to present](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-land?tab=overview)

Global coverage. Resolution of 0.1° x 0.1°. 4 levels of the ECMWF surface model: 0 -7cm, 7 -28cm, 28-100cm, 100-289cm 
Temporal coverage from January 1950 to present. Temporal resolution Hourly. Update Monthly with a delay of about three months relatively to actual date.

Variables availables (accumulated from the beginning of the forecast time to the end of the forecast step):

- Evaporation from bare soil (m of water equivalent): The amount of evaporation from bare soil at the top of the land surface. 
- Evaporation from open water surfaces excluding oceans (m of water equivalent): Amount of evaporation from surface water storage like lakes and inundated areas but excluding oceans. 
- Evaporation from the top of canopy (m of water equivalent): The amount of evaporation from the canopy interception reservoir at the top of the canopy. 
- Evaporation from vegetation transpiration (m of water equivalent): Amount of evaporation from vegetation transpiration. This has the same meaning as root extraction i.e. the amount of water extracted from the different soil layers. 

[OBSERVER: Evapotranspiration in the spotlight](https://www.copernicus.eu/en/news/news/observer-evapotranspiration-spotlight-how-copernicus-helps)

The ESA’s [Sentinels for Evapotranspiration project](https://www.esa-sen4et.org/) (or Sen-ET for short) aimed to develop a methodology for estimating evapotranspiration at the scale of tens of meters, which would enable parcel-specific rates to be obtained. The trick is in combining optical and thermal data from two satellite missions from the Copernicus Sentinel family - Sentinel-2 and Sentinel-3. The sea and land surface temperature radiometer on Sentinel-3 acquires thermal images at a resolution of around 1 km on a daily basis. Sentinel-2 can, on the other hand, acquire images at a resolution of 10–20 m every three to five days thanks to its multispectral instrument. By using innovative machine learning data fusion, the companies involved in the Sen-ET project (Denmark’s DHI GRAS, Spain’s Institute of Agrifood Research and Technology (IRTA) and Denmark’s Sandholt) were able to create a tool to merge data from both missions to produce maps of evapotranspiration at a smooth 20 m resolution. The tool is available via an open source license.

****
### Groundwater Monitoring
****

Direct underwater monitoring would be desirable but currently is still more complicated than monitoring it indirectly with the previous variables.

Papers:

[Remote Sensing of Groundwater: Current Capabilities and Future Directions](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/2022WR032219)

- GRACE and GRACE-FO: Measures groundwater storage change using gravimetric measurements at a 300 km2, 30-day resolution.

- Surface deformation measurements: Tracks ground movement to estimate changes in groundwater storage. Deformation is driven by changes in pore pressure and effective stress as groundwater storage changes.
  InSAR: mm-scale changes can be recorded in meter-scale track resolutions.
  GNSS: Provides point-based measurements but stations exist globally.
  Radar altimetry: >1 cm/yr vertical scales along 1-km track resolutions.
  Lidar: 3 cm vertical scales in 1-km grids (ICESat-2).

- Airborne Electromagnetic Systems (AEM): Electrical conductivity is measured to estimate water table. Shallow (1–3m) and deep (300–400m)
aquifers can be surveyed.

- Proxy measurements: Soil moisture and evapotranspiration can be used as proxies to groundwater use in regions that have vegetation reliant on
groundwater (e.g., arid regions, pumping/irrigation regions, and high-infiltration regions).

Companies:

- [RTI exploration - WATEX](https://www.rtiexploration.com/watex-tm-system.html) (Tarascon, Provence-Alpes-Cote d'Azur, France): The WATEX™ System invented in 2002 by Radar Technologies International (RTI) combines cutting-edge space technologies with the broad spectrum of geosciences: Detects and maps shallow and deep aquifers invisible at ground level. It is the perfect tool to launch and scale any groundwater development and groundwater management projects.

****
### Runoff
****

Some water from rainfall, melting snow, or deep in the soil, stays stored in the soil. Otherwise, the water drains away, either over the surface (surface runoff), or under the ground (sub-surface runoff) and the sum of these two is simply called 'runoff'.

[ERA5-Land hourly data from 1950 to present](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-land?tab=overview)

Global coverage. Resolution of 0.1° x 0.1°. 4 levels of the ECMWF surface model: 0 -7cm, 7 -28cm, 28-100cm, 100-289cm 
Temporal coverage from January 1950 to present. Temporal resolution Hourly. Update Monthly with a delay of about three months relatively to actual date.

Variables availables:

- Runoff (m):  This variable is the total amount of water accumulated from the beginning of the forecast time to the end of the forecast step. The units of runoff are depth in metres. This is the depth the water would have if it were spread evenly over the grid box. Care should be taken when comparing model variables with observations, because observations are often local to a particular point rather than averaged over a grid square area. Runoff is a measure of the availability of water in the soil, and can, for example, be used as an indicator of drought or flood. 

- Sub-surface runoff (m)

- Surface runoff (m) 

## Soil

***
### Land Surface Temperature 
***

Applications:

This variable can be used for many applications in the mining related sector. It is associated to soil type and soil moisture, especially if we use amplitude (day pass - night pass). It is also associated to land cover change and disturbance, to the detection of exposed soil, etc.

Products:

[Land Surface Temperature 2010-2021 (raster 5 km), global, hourly – version 1](https://land.copernicus.eu/en/products/temperature-and-reflectance/hourly-land-surface-temperature-global-v1-0-5km): Provides hourly land surface temperature from geostationary sensors observations. The data are available at global scale in the spatial resolution of about 5km and covers the period from July 2010 to January 2021. Imagers on-board geostationary satellites.

[MODIS Land Surface Temperature and Emissivity (MOD11)](https://modis.gsfc.nasa.gov/data/dataprod/mod11.php): MODIS LST (1km daily) to see moisture content (thermal amplitude day pass - night pass).

[Landsat Collection 2 Surface Temperature | U.S. Geological Survey](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature). Landsat LST at 100m with revisit 8 to 16 days.

[Planet Land Surface Temperature Product](https://assets.planet.com/docs/Planet_Land_Surface_Temperature_Product_specifications.pdf) Planet’s LST product provides near real-time measurements twice a day at 1:30 and 13:30 solar local time and at spatial resolutions of 100 m and 1000 m. It is unhindered by clouds and it is vailable since 2002 at 1km resolution, and since 2017 at 100m resolution. It uses AMSR-E (Aqua satellite) passive-microwave radiometer system and AMSR-2 multi-frequency microwave radiometer is onboard the GCOM-W1 satellite (JAXA). The retrieval algorithm of the 100m resolution product uses additional information from optical data from Sentinel-2 (NIR, SWIR). [Accesible in Sentinel Hub](https://custom-scripts.sentinel-hub.com/custom-scripts/planetary-variables/land-surface-temperature/)

[Land Surface Temperature derived from NOAA-AVHRR](https://data.europa.eu/data/datasets/b673f41b-d934-49e4-af6b-44bbdf164367?locale=en): spatial resolution of 1.1 km. Within 24 hours of acquiring data from the satellite, day-time and night-time LSTs are calculated. For the daily day-time LST maps, the compositing criterion for the three day-time passes is maximum NDVI value and for daily night-time LST maps, the criterion is the maximum night-time LST value of the three night-time passes. Weekly and monthly day-time or night-time LST composite products are also produced by averaging daily day-time or daily night-time LST values, respectively. Download from [EOWEB Geoportal ](https://sso.eoc.dlr.de/eoc/auth/login?service=https%3A%2F%2Feoweb.dlr.de%2Fegp%2Flogin%2Fcas)

Papers:

- [A novel index combining temperature and vegetation conditions for monitoring surface mining disturbance using Landsat time series]( https://doi.org/10.1016/j.catena.2023.107235). Mine Landscape reclamation index using temporal series of Landsat NDVI and LST to identify periods of damage and reclamation if coalfields.

***
### Land use/cover 
***

This can be used to see the previous cover before the mining, during to monitor the extent and the cover affected and after for recover monitoring.

[Land Cover 2019 (raster 100 m), global, yearly – version 3](https://land.copernicus.eu/en/products/global-dynamic-land-cover/copernicus-global-land-service-land-cover-100m-collection-3-epoch-2019-globe): Provides at global level spatial information on different types (classes) of physical coverage of the Earth's surface, e.g. forests, grasslands, croplands, lakes, wetlands for the 2019 base year. The data are updated annually and are available for the 2015-2019 years. Sensor PROBA-V, spataial resolution of 100 m. 23 classes: six types closed forest, six types open forest, Shrub, Herbaceous vegetation, Herbaceous wetland, Moss and lichen, Bare / sparse vegetation, Cultivated and managed vegetation (cropland), Urban / Built-up, Snow and Ice, Permanent inland water bodies, Missing data, Open sea. Also Forest type layer is available, where type of forest for all pixels where forest cover fraction exceeds 1% is classified in Six types: Evergreen, needle leaf forest (ENF), Evergreen, broad leaf forest (EBF), Deciduous, needle leaf forest (DNF), Deciduous, broad leaf forest (DBF), Mixed, Unknown / Other.

[CORINE Land Cover 2018 (vector/raster 100 m), Europe, 6-yearly](https://land.copernicus.eu/en/products/corine-land-cover/clc2018): Provides pan-European CORINE Land Cover inventory for 44 thematic classes for the 2018 reference year. The dataset has a Minimum Mapping Unit (MMU) of 25 hectares (ha) for areal phenomena and a Minimum Mapping Width (MMW) of 100 m for linear phenomena and is available as vector and as 100 m raster data. Sentinel 1 and 2.

[Land cover (Global - 10m - 2020) - ESA WorldCover]( https://esa-worldcover.org/en/data-access ): The European Space Agency (ESA) WorldCover 10 m 2020 product provides a global land cover map for 2020 at 10 m resolution based on Sentinel-1 and Sentinel-2 data. The WorldCover product comes with 11 land cover classes. The WorldCover 2020 v100 product is developed by a consortium lead by VITO Remote Sensing together with partners Brockmann Consult, CS SI, Gamma Remote Sensing AG, IIASA and Wageningen University.

[High-resolution annual continental European land use / land cover data since 2000]( https://opengeohub.org/datasets/high-resolution-annual-continental-european-land-use-land-cover-data-since-2000/): Annual land cover mapping for continental Europe based on Ensemble Machine Learning (EML), samples obtained from LUCAS (Land Use and Coverage Area frame Survey) and CLC (CORINE Land Cover) Maps, and several harmonized raster layers (e.g. [GLAD Landsat ARD](http://www.mdpi.com/2072-4292/12/3/426) imagery and [Continental EU DTM](http://zenodo.org/record/4483227)). The EML predicted the dominant land cover, probabilities and uncertainties for 33 classes compatible with CLC over 20 years (2000–2019). [Access data]( https://zenodo.org/records/4725429).

[New Copernicus Global Land Cover and Tropical Forest Mapping and Monitoring service](https://www.sinergise.com/en/news/beginning-copernicus-global-land-cover-and-tropical-forest-mapping-and-monitoring-service): The European Commission's Joint Research Centre (JRC) and a VITO-led consortium signed a four-year framework contract to implement the new LCFM to continue and enhance the 100m Copernicus Global Land Cover layers and provide a dynamic global land cover service at 10m resolution for the years 2020-2026. 

***
### Vegetation monitoring
***

[Copernicus Vegetation Products](https://land.copernicus.eu/en/products/vegetation)

This product is useful for continuous monitoring of deforestation or vegetation cover and health:

[Normalised Difference Vegetation Index 2016-present (raster 10 m), Europe, daily](https://land.copernicus.eu/en/products/vegetation/high-resolution-normalised-difference-vegetation-index): Describes the difference between visible and near infrared reflectance of vegetation cover. Daily updates of Normalised Difference Vegetation Index are provided at pan-European level and in near real time. The data are available at 10 m x 10 m spatial resolution with the temporal extent from October 2016 to present. Sentinel 2. [DATA VIEWER](https://land.copernicus.eu/en/map-viewer?dataset=d45d391b2b244a3e99b58f6fb1d8e8c3)

These products are more useful for characterizing the vegetation previous, during and after the mining activity:

[Leaf Area Index 2016-present (raster 10 m), Europe, daily](https://land.copernicus.eu/en/products/vegetation/high-resolution-leaf-area-index): Defined as half of the total area of green elements of the canopy per unit horizontal ground area daily updates of Leaf Area Index are provided at pan-European level and in near real time. The data are available at 10 m x 10 m spatial resolution with the temporal extent from October 2016 to present. This can be related to vegetation types (Biodiversity).

[Forest Type 2018 (raster 10 m and 100 m), Europe, 3-yearly](https://land.copernicus.eu/en/products/high-resolution-layer-forest-type/forest-type-2018): Provides at pan-European level in the spatial resolution of 10 m and 100 m a forest classification for three thematic classes (all non-forest areas / broadleaved forest / coniferous forest) with the agricultural/urban trees removed for the 2018 reference year. Sentinel-2A/2B.

[Tree Cover Density 2018 (raster 10 m and 100 m), Europe, 3-yearly](https://land.copernicus.eu/en/products/high-resolution-layer-tree-cover-density/tree-cover-density-2018): Provides at pan-European level in the spatial resolution of 10 m and 100 m the level of tree cover density in a range from 0% to 100% for the 2018 reference year. Sentinel-2A/2B.

[Small Woody Features 2018 (vector/raster 5 m and 100 m), Europe, 3-yearly](https://land.copernicus.eu/en/products/high-resolution-layer-small-woody-features/small-woody-features-2018): Provides at pan-European level information on information on linear structures such as hedgerows, as well as patches of woody features for the 2018 reference year. The data are available in vector format and as 5 m and aggregated 100 m raster files. Sensor: Pleiades 1A/1B, SuperView-1, KOMPSAT-3/3A, PlanetScope.

[Global map of tree canopy height at a 1-meter resolution](https://sustainability.fb.com/blog/2024/04/22/using-artificial-intelligence-to-map-the-earths-forests/)

- For mapping biodiveristy and forest carbon.

[Review of the product](https://www.earthblox.io/blog/earth-blox-dataset-review-meta-global-canopy-height-1m?utm_source=substack&utm_medium=email)

Meta and World Resources Institute are launching a global map of tree canopy height at a 1-meter resolution, allowing the detection of single trees at a global scale. In an effort to advance open source forest monitoring, all canopy height data and artificial intelligence models are free and publicly available.

Available in GEE: ee.ImageCollection("projects/meta-forest-monitoring-okw37/assets/CanopyHeight")

[Asociated paper of the product](https://www.sciencedirect.com/science/article/pii/S003442572300439X)


Papers:

- [Analysis of Post-Mining Vegetation Development Using Remote Sensing and Spatial Regression Approach: A Case Study of Former Babina Mine (Western Poland)](https://doi.org/10.3390/rs15030719): The research was carried out in an area of the former opencast and underground lignite mine, located in Western Poland, using Landsat TM/ETM+/OLI derived vegetation indices (NDVI, NDII, MTVI2) and GIS-based spatial regression. The results indicate a general improvement in flora condition, especially in the vicinity of post-mining waste heaps and former opencast excavations, with the exception of the northwestern part of the former mining field where the values of all of the analyzed vegetation indices have decreased.

Companies:

- [TerraEye] (https://terraeye.co/case-studies-form/satellite-driven-biodiversity-monitoring): By monitoring biodiversity and vegetation health, TerraEye ensures that mining and drilling activities comply with environmental regulations, thus avoiding potential fines and legal complications.

***
### Exposed rock detection
***

LST, classification, NDVI

***
### Soil attributes
***
[The use of remote sensing in soil and terrain mapping—A review](https://www.sciencedirect.com/science/article/pii/S0016706110003976?casa_token=g5D0apw_LvgAAAAA:BHyMdXItM62COY7GQaEjrI4jlGKcKv6niXZ7LdCaa_wAOTY6oTj1BZAh86If2PVZPv4F1N6u-H0)

Carbonate: Remote sensing Calcite index. Yoshiki et al. (2002)

Soil salinity: Remote sensing characterization by salt scalds, halophytic vegetation. Bell et al. (2001)	
               Remote sensing Salinity index. Taylor et al. (1996)	
               Normalized salinity index. Jabbar and Chen (2008)	

Soil iron content:Remote sensing Principal component analyses. Xu et al. (2004)	

Soil organic carbon (SOC): Remote sensing SOC indices. Bartholomeus et al. (2008)	

Soil moisture: Remote sensing Soil water index	Wagner et al. (2007).	

Clay/sand fraction – texture: Merged radar and spectral data. Singhroy et al. (2003)	
	                      Band ratios from ASTER data. Apan et al. (2002)
                              SWIR clay index. Breunig et al. (2008)

Mineralogy: Remote sensing Quartz index, Carbonate index, Mafic index in TIR. Ninomiya et al. (2005)
            Spectral angle mapper. Kruse et al. (1993)	

[Multi-temporal satellite images on topsoil attribute quantification and the relationship with soil classes and geology](https://www.mdpi.com/2072-4292/10/10/1571)

Design of BSCI

A composite image was constructed, adapted from Dematê et al. [ 18 ], which operated an algorithm in R program language [42]. The algorithm requires the bare soil mask image and the MID-Infrared index image as input files. The lowest value of the MID-Infrared index was established to standardize the multi-temporal occurrences of bare soil for the same pixel. This algorithm selected the pixel of lowest MID-Infrared index value from all possible occurrences for a given pixel to finally create the BSCI. (It uses NDVI and SWIR 1 and 2 of Landsat)
 
Bare Soil Composite Image Related to Soil and Geology

The variations in the BSCI are represented by the false color composition (R-TM5, G-TM4, B-TM3) (Figure 7), and are mostly related to clay proportions, soil color, and mineralogy (e.g., oxides, kaolinite, and quartz). The RGB values vary from 0 to 255, whereby low values (low reflectance) generate darker
colors that indicate higher amounts of clay and oxides. Lighter shades indicate sandy soils, which have higher reflectance due to lower clay and iron oxide content. Clearly, the BSCI variations represented by false color compositions are extremely important because they enable quick assessment of soil texture and mineral distribution across the study site.

Companies:

- https://www.stcorp.nl/terravisie-space-surveillance : Monitor soil displacement. They do Material Determination
The system differentiates materials based on colour, texture, structure, and moisture content, enhancing the ability to identify and address environmental crimes. 

- [TheiaX](https://www.theiax.de/): mineralogical information. raw material discovery and characterization.

***
### Soil contamination
***

Papers:

- [Satellite Imagery for Monitoring and Mapping Soil Chromium Pollution in a Mine Waste Dump](https://www.mdpi.com/2072-4292/13/7/1277/pdf)

As an alternative to traditional sampling and chemical analysis methods, the capability of proximal and remote sensing techniques was investigated in this study to predict Chromium (Cr) concentration in 120 soil samples collected from a dumpsite in Sarcheshmeh copper mine, Iran. The samples’ mineralogy and Cr concentration were determined and were then subjected to laboratory reflectance spectroscopy in the range of Visible–Near Infrared–Shortwave Infrared (VNIR–SWIR: 350–2500 nm). The raw spectra were pre-processed using Savitzky-Golay First-Derivative (SG-FD) and Savitzky-Golay Second-Derivative (SG-SD) algorithms. The important wavelengths were determined using Partial Least Squares Regression (PLSR) coefficients and Genetic Algorithm (GA). Artificial Neural Networks (ANN), Stepwise Multiple Linear Regression (SMLR) and PLSR data mining methods were applied to the selected spectral variables to assess Cr concentration. The developed models were then applied to the selected bands of Aster, Hyperion, Sentinel-2A, and Landsat 8-OLI satellite images of the area. Afterwards, rasters obtained from the best prediction model were segmented using a binary fitness function. According to the outputs of the laboratory reflectance spectroscopy, the highest prediction accuracy was obtained using ANN applied to the SD pre-processed spectra with R2 = 0.91, RMSE = 8.73 mg/kg and RPD = 2.76. SD-ANN also showed an acceptable performance on mapping the spatial distribution of Cr using the ordinary kriging technique. Using satellite images, SD-SMLR provided the best prediction models with R2 values of 0.61 and 0.53 for Hyperion and Sentinel-2A, respectively.

- [Monitoring of selected soil contaminants using proximal and remote sensing techniques: Background, state-of-the-art and future perspectives](https://doi.org/10.1080/10643389.2018.1447717)

Kemper and Sommer[125] used the HyMap (hyperespectral airborne) sensor with the aim of the extent of PTE contamination assessment in the dam of a mine tailings pond in Aznalcollar, Spain. They successfully measured the concentrations of As, Cd, Cu, Fe, Hg, Pb, S, Sb, and Zn. Using the unmixing technique of HyMap data also made the recognition of oxidation and associated acidification possible.

Swayze et al.[47] employed the AVIRIS airborne hyperspectral data to identify acid mine drainage sources at the California Gulch Superfund Site. They indicated that the contaminants were possible to be detected via Fe-bearing secondary minerals, which are spectrally unique. Fischer and Busch[126] used the HyMap data for an indirect assessment (using vegetation data as reference) of acid mine drainage and the pH range in coal mines and confirmed that semiquantified surface pH could be effectively obtained.

Van der Werff and Van der Meer[142] stated that Sentinel-2 brings us information on soil attributes, together with iron oxide (which has good correlation with PTEs) that previous multispectral missions could not. To the best of our knowledge, the Sentinel-2 actual data has not yet been commonly used to analyze and predict soil properties, including soil contamination.

The main difficulty in soil remote sensing is the presence of vegetation. The evaluation of extracted soil spectral information from satellite images is related to the bare soil availability. Additionally, Li et al.[167] and Solon et al.[168] investigated the relationship between soil characteristics and vegetation through satellite remote sensing, suggesting that these two elements are closely related. Thus, using vegetation as bioindicators of soil condition can be a solution in vegetated areas.[43] Roelofsen et al.[44] stated that deriving the soil conditions through their impact on the natural vegetation is an efficient alternative.

- [Application of hyperspectral remote sensing for environment monitoring in mining areas | Environmental Earth Sciences](https://link.springer.com/article/10.1007/s12665-011-1112-y)

Based on the analysis of the spectral features of the vegetation spectrums in the mining areas, two vegetation indices are introduced: VII and WDI. They are applied on HyMap and Hyperion hyperspectral data to monitor the vegetation growth condition and its growing environment in the Mount Lyell mining area and Dexing copper mine. Thus, the polluted environment caused by mining could be analyzed. The results showed that VII can effectively reflect the vegetation growth condition in mining areas and is more sensitive than NDVI to the vegetation growth condition. Unlike other vegetation indices, VII mainly reflects the inferiority or environmental stress of plants. VII value is high for vegetation growing on barren soil. Besides, VII can indirectly reflect the polluted environment in the vegetation areas. WDI can effectively identify the bare iron ore area and the vegetation area contaminated by iron ore, which can be used for direct extraction of polluted regions in mining areas. These two vegetation indices derived from the hyperspectral remote sensing data can be used to monitor the vegetation coerce effect and growing environment. 

***
### Soil stability (LiDAR)
***

Companies:

- https://skygeo.com/mining/ Mining stability monitoring, 
Tailings Dam Stability

***
### Soil erosion. Landslides
***

soil erosion. slopes (DEM)
Is there a high potential for erosion and sedimentation, such as excavated slopes, soil stockpiles or constructed facilities within the floodplain?

Companies:

- [TerraEye](https://terraeye.co/): ability to detect changes in vegetation and ground displacement can act as an early warning system for potential landslides, water encroachments, or other environmental hazards, ensuring the safety of operations and infrastructure.

- [Titan4](https://www.titan4.it/): utilizes satellite data by integrating it with other sensors and information to monitor the health of infrastructures. Titan4 enabling customers to predict potential failures, mitigate geological hazards, and reduce maintenance costs effectively.
With the Titan4 platform, users can assess and monitor public and private infrastructures, land stability, structural deformations, seismic areas, and more. Our automatic InSAR data processing tool delivers near real-time results at a millimeter scale, complemented by data fusion features, visual and historical reports, trend analysis, and critical deformation alerts.


***
### Subsidence (InSAR)
***

Applications:

- To monitor movement on structures.
- To detect sinking due to extraction.

Products:

[European Ground Motion Service](https://land.copernicus.eu/en/products/european-ground-motion-service)

The EGMS distributes [three levels of products](https://land.copernicus.eu/en/technical-library/egms-product-description-document/@@download/file) updated annually:

[Basic](https://land.copernicus.eu/en/products/european-ground-motion-service/egms-basic). Line of sight velocity maps in ascending and descending orbits with annotated geolocalisation and quality measures per measurement point. Basic products are referred to a local reference point.
[Calibrated](https://land.copernicus.eu/en/products/european-ground-motion-service/egms-calibrated). Line of sight velocity maps in ascending and descending orbits referenced to a model derived from global navigation satellite systems time-series data. Calibrated products are absolute, being no longer relative to a local reference point.
[Ortho](https://land.copernicus.eu/en/products/european-ground-motion-service/egms-ortho). Components of motion (horizontal and vertical) anchored to the reference geodetic model. Ortho products are resampled to a 100 m grid.
In addition, EGMS delivers to users the 50 by 50 km gridded velocity model used to calibrate the Basic product.

The EGMS first update covered the period 2015-2021. From the second update onwards, the EGMS update strategy follows a five years moving window approach, so that the current update covers the period 2018-2022. The next update will cover the period 2019-2023 and so on. Users can visualise and download the latest EGMS release on the [Explorer](https://egms.land.copernicus.eu/). Additionally, the previous data version is also available, but only for download.

- [Product Description Document](https://land.copernicus.eu/en/technical-library/egms-product-description-document/@@download/file)

Papers:

- [Caracterización de dinámicas hidrogeológicas en zonas de explotación minera de litio a partir del uso de productos satelitales](https://www.researchgate.net/profile/Anabella-Ferral/publication/353893153_Caracterizacion_de_dinamicas_hidrogeologicas_en_zonas_de_explotacion_minera_de_litio_a_partir_del_uso_de_productos_satelitales/links/628257434c05cb0540aa7a97/Caracterizacion-de-dinamicas-hidrogeologicas-en-zonas-de-explotacion-minera-de-litio-a-partir-del-uso-de-productos-satelitales.pdf)

Acces to raw Sentinel 1 images can be process to obtain better resolution (60 m).  
The actual accuracy for interferometric deformation series is usually not better than 5 to 8 mm per year.



Companies:

- [Descartes labs](https://descarteslabs.com/products/deformation): Detect anomalous movement at critical infrastructure.
- [Live-EO](https://www.live-eo.com/solution/surface-scout-monitoring): Mitigating the threat of third-party interference, a leading cause of pipeline failures.
- [DARES](http://dares.tech/):  ground displacement measurements and maps based on InSAR satellite monitoring. 
- [EFTAS](https://www.eftas.de/en/application-domains.php#section:energymining): Soil moving monitoring using globally available radar data from various sensors is one of our core competencies in this area.
- [tre ALTAMIRA](https://site.tre-altamira.com/industry/mining/): ground motion monitoring. Tailing dams stability.

## AIR

Applications:

- Emissions monitoring: 
     - Particulate matter from exposed mine disturbance areas, which includes mine tailings, tailings ponds, and waste rock.
     - Methane emissions from oil and gas production. 
     - Methane emissions from coal mining.

Products:

[Sentinel-5p](https://dataspace.copernicus.eu/explore-data/data-collections/sentinel-data/sentinel-5p)

The primary goal of TROPOMI is to provide daily global observations of key atmospheric constituents related to monitoring and forecasting air quality, the ozone layer, and climate change.
Level 2 data provide total columns of **ozone, sulfur dioxide, nitrogen dioxide, carbon monoxide, formaldehyde, tropospheric columns of ozone, vertical profiles of ozone and cloud & aerosol information**. The data has been available since April 2018. These measurements are used to improve air quality forecasts and monitor the concentrations of atmospheric constituents. The products are to be supplied within three hours after sensing.    
Also there availables products for **Glyoxal, Methane, UV index**.                            
Measurements are provided in parts per billion (ppb) with a spatial resolution of 7 km x 3.5 km.
Spatial resolution at beginning of mission: 7.0 x 7.0 Km (across x along track).
Since 6 August 2019: 7.0 x 5.5 Km (across x along track).

Web Access to visualize data:

[Copernicus Sentinel-5P Mapping Portal](https://maps.s5p-pal.com/no2-tropospheric/)

[EO Browser](http://apps.sentinel-hub.com/eo-browser/)

[Dataspace Copernicus](https://dataspace.copernicus.eu/browser/)

Papers:

- [Daily detection and quantification of methane leaks using Sentinel-3: a tiered satellite observation approach with Sentinel-2 and Sentinel-5p](https://www.sciencedirect.com/science/article/pii/S0034425723002675)
- [Big geospatial data analysis for Canada’s Air Pollutant Emissions Inventory (APEI): using google earth engine to estimate particulate matter from exposed mine disturbance areas](https://doi.org/10.1080/15481603.2019.1695407)
- [Understanding the potential of Sentinel-2 for monitoring methane point emissions](https://amt.copernicus.org/articles/16/89/2023/amt-16-89-2023.pdf)
- [Quantifying dust loading on mangroves using hyperspectral techniques](https://ieeexplore.ieee.org/document/976136)
- Elsy: iron bearing minerals can be well captured with Sentinel-2. 

[Copernicus Atmospheric Monitoring Service](https://atmosphere.copernicus.eu/)

For visualization of maps:

[European air quality hourly forecast of regulated air pollutants](https://atmosphere.copernicus.eu/charts/packages/cams_air_quality/products/europe-air-quality-forecast-regulated?base_time=202404150000&layer_name=composition_europe_pm10_forecast_surface&level=key_0&originating_centre=85_2&projection=opencharts_europe&valid_time=202404150000)

- Ozone
- Nitrogen dioxide
- PM 10
- PM 2.5
- Carbon monoxide
- Sulphur dioxide

Global:
[cams-global-atmospheric-composition-forecasts](https://www.copernicus.eu/en/access-data/copernicus-services-catalogue/cams-global-atmospheric-composition-forecasts)

CAMS produces global forecasts for atmospheric composition twice a day. The forecasts consist of more than 50 chemical species (e.g. ozone, nitrogen dioxide, carbon monoxide) and seven different types of aerosol (desert dust, sea salt, organic matter, black carbon, sulphate, nitrate and ammonium aerosol). In addition, several meteorological variables are available as well.

Horizontal coverage: Global
Horizontal resolution: 0.4°x0.4° (44km aprox.)


Companies:

- https://www.stcorp.nl/environment-sustainability Emission monitoring for industries
- https://terraeye.co/case-studies-form/revolution-in-ghg-management-and-sustainability : TerraEye provides accurate localization and quantification of GHG emissions using hyperspectral imagery, enabling businesses to pinpoint emission sources.
