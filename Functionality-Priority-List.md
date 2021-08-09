The Groundwater Portal is intended to be the clearinghouse for water data collected by the Utah Geological Survey Groundwater and Wetlands Group.  The UGS portal would function comparably to the USGS NWIS site (https://dashboard.waterdata.usgs.gov/app/nwd/?region=lower48&aoi=default).  If we had the option, we would just send all of our data to the USGS to host on their site, but they don't want our data.  

## Core Essential Components

A redesigned site should have all the core functionality of the [current site](https://apps.geology.utah.gov/gwdp/).  Loss of functionality would negate the need for a new site.  Here are the key functions:
1. Map of points designating stations and polygons designating project areas and site areas (projects contain sites, sites contain locations).
2. Ability to query sites by `altlocationid` or location name or project
3. Popup for each site that has site information and notes, data graph, and download options
4. ability to download time-series transducer data
5. ability to view time-series data via an interactive graph; water elevation and flow data are essential parameters to show in graphs; we are currently using am charts, which are nice; USGS uses a wrapper called gwis (https://github.com/usgs/GWIS) for the dygraphs library (dygraphs.com)
6. ability to see site notes for each station (see Kell (Beck) Spring for an example of Notes).

## Almost Essential Improvements

Some of the potential improvements, listed in order of priority:
1. must be a sustainable and maintainable design;  we have already been through this process twice;
2. Fast graphing of the dataset; for the graphs, its ok if the site displays aggregated or "dumbed-down" data if it means we can get a rapid look of the entire duration of measurement; see https://github.com/UGS-GIO/groundwater/issues/17 
3. Display of manual measurement points on the time series graphs; right now only the transducer data show up; see https://github.com/UGS-GIO/groundwater/issues/13 
4. it would be very useful to view other data in graph form (temperature, specific conductance) that exist in the same table as the water level data; see https://github.com/UGS-GIO/groundwater/issues/5  
5. it would be nice if there was an api to easily access data programmatically
6. ideally, the time series data should not be tied to an database wrapped in an esri product;
7. it would be cool to have some statistic or representations of the data gaps for each station (gantt charts or similar)
8. Ability to access chemistry data for a site; currently, we host chemistry data through the national portal, which is a nice site (https://www.waterqualitydata.us/portal/ )


