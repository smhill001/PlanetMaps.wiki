Following the precedent of other plotting software I've written, I'll start with two metadata files: plot configuration and file/observation lists. 

### Plot Configuration
Looks like I can use the class /util/PlotSetup. Stacking of sub-maps will be added in a future iteration, possibly as an array of subplots on a figure with shared axes. A level of indirection for plotting reading multiple maps from a files list will be added in a future iteration to support stacking sub-maps and map aggregation. This configuration file will be kept in the /PlanetMaps directory and under version control.
1. Plot ID
1. PlotType - Bare/Labeled,Color/Grey,Grid/NoGrid
1. X0 - Longitude of left side of map plot
1. X1 - Longitude of right side of map plot
1. DX - Longitude tick interval
1. Xtype - always linear for maps - NOT NEEDED FOR THIS FUNCTION SINCE THERE'S ONLY ONE VALID VALUE
1. Y0 - Latitude of bottom of map plot
1. Y1 - Latitude of top of map plot
1. DY - Latitude tick interval
1. Ytype - always linear for maps - NOT NEEDED FOR THIS FUNCTION SINCE THERE'S ONLY ONE VALID VALUE
1. What file contains the map/observation to be plotted?

### Observation List
This is notional for a future iteration where I'm reading multiple map files for a single plot.
1. Name of map file (PNG, bare - for navigation, parsable for target, date-time, and filter band or else these need to be in this metadata file)
1. Valid latitude range
1. Valid longitude range
1. Color or grey scale - also could indicate which plane of an RGB map should be plotted as grey scale or if all three planes should be collapse to a grey scale. 
1. Color table if grey scale

### Map Object
This is description of what should be contained in a Python map object for my purposes. I should be thinking about how to make this fully compatible with [CartoPy](https://scitools.org.uk/cartopy/docs/latest/#), Python's mapping library. The data dimensions are not part of the metadata since they can be determined from the data array shape.
1. Map target object (planet name or "Moon")
1. Map name/ID (more detailed string name for particulars of map such as intent or spectral composition)
1. Map date (This is an effective date, since several epochs of observations may have been combined into this map.)
1. Long0 - Longitude of upper left pixel of Map
1. Long1 - Longitude of lower right pixel of Map
1. Lat0 - Latitude of upper right pixel of Map
1. Lat1 - Latitude of lower right pixel of Map
1. MapLay0 - layer 0 label, typically a filter, e.g., 650RED, 380NUV, 807NIR, etc. 
1. MapLay1 - layer 1 label, typically a filter, e.g., 650RED, 380NUV, 807NIR, etc. 
1. MapLay2 - layer 2 label, typically a filter, e.g., 650RED, 380NUV, 807NIR, etc. 

This assumes that any image read will be tricolor, even grey-scale images. This is not a 'free' dimension for any number of layers, it's just an accommodation for standard image file formats. In theory you could use this feature to have a single band represented in each of the RGB layers for a different epoch to display changes as color features.
1. Map projection ([Equirectangular](https://en.wikipedia.org/wiki/Equirectangular_projection) a.k.a. Equidistant Cylindrical or Plate Carrée projection is the only one initially allowed as input)

