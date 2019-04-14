Write a time-continuous line data set to KML, the function `write_track_kml` creates a KMZ file which can be opened in Google Earth. Use the time slider to control the range. 

The Github version of trip is required. 

- [ ] support various colouring schemes
- [x] support elevation and the various altitude modes
- [x] integrate into trip (or appropriate format-writer)

You need at least vectors of `id`, `lon`, `lat`, `utc` (date-time in POSIXct), `z` (optional altitude), and can also supply `kml_file` and `name`, but an auto-temp file is created if these aren't supplied.  

Return value is the KMZ (or KML) file name. 

```R
## the github version of trip is required (1.5.0.9010 or later)
##remotes::install_github("Trackage/trip")
library(trip)
write_track_kml(id, lon, lat, utc)
```