Write a time-continuous line data set to KML, the function `write_track_kml` creates a KMZ file which can be opened in Google Earth. Use the time slider to control the range. 

The Github version of trip is required. 

- [ ] support various colouring schemes
- [ ] support elevation (currently ignored, clamped to the ground)
- [ ] integrate into trip (or appropriate format-writer)

You need at least vectors of `id`, `lon`gitude, `lat`itude, `utc` (date-time in POSIXct), and can also supply `kml_file` and `name`, but auto-temp file is created. 

Return value is the KMZ file name. 

```R
source("https://raw.githubusercontent.com/Trackage/trip/master/inst/misc/write_track_kml.R")

## the github version of trip is required
##remotes::install_github("Trackage/trip")
library(trip)
library(glue)
write_track_kml(id, lon, lat, utc)
```