Following the precedent of other plotting software I've written, I'll start with two metadata files: plot configuration and file/observation lists. 

### Plot Configuration
Looks like I can use the class /util/PlotSetup. Stacking of sub-maps will be added in a future iteration, possibly as an array of subplots on a figure with shared axes. A level of indirection for plotting reading multiple maps from a files list will be added in a future iteration to support stacking sub-maps and map aggregation.
1. Plot ID
1. PlotType - Bare/Labeled,Color/Grey,Grid/NoGrid
1. X0 - Longitude of left side of map plot
1. X1 - Longitude of right side of map plot
1. DX - Longitude tick interval
1. Xtype - always linear for maps
1. Y0 - Latitude of bottom of map plot
1. Y1 - Latitude of top of map plot
1. DY - Latitude tick interval
1. Ytype - always linear for maps
1. What file contains the map/observation to be plotted?

### Observation List
This is notional for a future iteration where I'm reading multiple map files for a single plot.
1. Name of map file (PNG, bare - for navigation, parsable for target, date-time, and filter band or else these need to be in this metadata file)
1. Valid latitude range
1. Valid longitude range
1. Color or grey scale - also could indicate which plane of an RGB map should be plotted as grey scale or if all three planes should be collapse to a grey scale. 
1. Color table if grey scale

### Map Object
This is description of what should be contained in a Python map object for my purposes. I should be thinking about how to make this fully compatible with [CartoPy](https://scitools.org.uk/cartopy/docs/latest/#), Python's mapping library.
1. Map name
1. Map data dimensions
1. Map coordinate dimensions
1. Map spectral band(s)
1. Map projection (Lambert equal area is only one initially allowed)

