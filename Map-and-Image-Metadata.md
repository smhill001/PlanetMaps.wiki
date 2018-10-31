Following the precedent of other plotting software I've written, I'll start with two metadata files: plot configuration and file/observation lists.

### Plot Configuration
1. Plot title or ID
1. Latitude of bottom of map
1. Latitude of top of map
1. Longitude of left side of map
1. Longitude of right side of map
1. Is the plot labeled or 'bare'?
1. Is the plot color or grey scale?
1. Does the plot have a grid?
1. How many sub-maps are to be stacked? - Can grow this on a second iteration...maybe this should be an array of plots with shared axis labels?
1. What file contains the maps/observations to be plotted? - Can grow this into a list of files on a second iteration...

### Observation List
1. Name of map file (PNG, bare - for navigation, parsable for target, date-time, and filter band or else these need to be in this metadata file)
1. Valid latitude range
1. Valid longitude range
1. Color or grey scale - also could indicate which plane of an RGB map should be plotted as grey scale or if all three planes should be collapse to a grey scale. 
1. Color table if grey scale

