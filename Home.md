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

The [ Copernicus Land Monitoring Service](https://land.copernicus.eu/en/products/soil-moisture) provides this Surface Soil Moisture product over Europe, with 1 km resolution, for the period from 2014 to present. Sentinel-1 C-SAR. Also the Soil Water Index products over Europe, with 1 km resolution, based on Surface Soil Moisture from Sentinel-1 C-band SAR and EUMETSAT H SAF Metop ASCAT surface soil moisture, for the period from 2015 to present. At a global scale it is provided with 0.1 degree or 12.5 km resolution, based on the same Metop ASCAT soil moisture observations, for the period from 2007 to present.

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

****
### Evaporation and evapotranspiration
****

Evaporation it can be useful to monitor ponds or storage ponds in the mine.
Evapotraspiration can be used as an indirect proxy of water content in the ground or underground.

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

### Water Companies:

https://watereurope.eu/our-members/
                                          
https://www.greendelta.com/project/serene/ (water balance control capability, reduce water related risks, and increase water recycling)

https://www.satimagingcorp.com/applications/natural-resources/remote-sensing-climatology/
Soil Moisture and AI Water Management

https://www.rtiexploration.com/watex-tm-system.html
The WATEX™ System invented in 2002 by Radar Technologies International (RTI) combines cutting-edge space technologies with the broad spectrum of geosciences:

Detects and maps shallow and deep aquifers invisible at ground level
Scans entire countries in just a few weeks instead of years
Uses powerful algorithms to deliver actionable water & climate insight

https://asterra.io/ detect leaks, assess pipes,  and locate moisture near major installations.

ASTERRA is the first technology capable of monitoring soil characteristics such as underground moisture over immense areas quickly, easily, continually. This is our expertise:

PolSAR Data
PolSAR, or polarimetric synthetic aperture radar, carried on a wavelength that can provide subsurface data on soil characteristics.

Satellite-Based
We gather data from low Earth orbit satellite systems. We revisit the same regions every few days or weeks as needed to monitor vast expanses.

AI-Driven Insights
A series of patented image & signal processing algorithms and AI models translate the raw data into visualizations of the location and concentration of soil phenomena.

- SRK consulting: [The Application Of Satellite Remote Sensing In The Mining Sector](https://www.srk.com/en/publications/the-application-of-satellite-remote-sensing-in-the-mining-sector)

- https://eos.com/industries/minerals-and-mining/ 

Mining Pits: It is necessary to collect detailed information about the open pit mining market, such as climatic and environmental changes, and detection of illegal mining operations.

Ground Subsidence Open Pit Performance Monitoring: It is necessary to have the ability to monitor mining production operations worldwide at 5 days cadence for purposes of commodities pricing.



