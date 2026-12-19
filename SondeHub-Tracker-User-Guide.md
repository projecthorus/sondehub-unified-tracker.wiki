The SondeHub Tracker provides live and historical view of the data contained within the [SondeHub Radiosonde telemetry database](https://github.com/projecthorus/sondehub-infra/wiki). This data is openly available, and licensed under [Creative Commons By-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).

While primarily designed to assist with the tracking, recovery and re-use of meteorological radiosondes, it also provides a view of the meteorological data (for [supported radiosonde types](https://github.com/projecthorus/sondehub-infra/wiki#sondehub-uploading-support)) gathered by these devices. 

We will endeavour to keep this page up-to-date, however some sections may become out-of-date. If you find an error, please contact Mark at `vk5qi<at>rfhead.net`.

### Acknowledgments
* SondeHub's operating costs were previously funded through a grant from [Amateur Radio Digital Communications](https://www.ampr.org/), but are now funded with regular contributions from our [Patreon](https://patreon.com/sondehub) supporters, and donations from [Graw](https://www.graw.de/).
* All of the data shown on SondeHub is contributed by hundreds of receiver stations all around the world! A huge thanks to these stations for freely contributing their data.
* The SondeHub Tracker map is based heavily on the [HabHub Tracker](https://tracker.habhub.org) (used for tracking hobbyist high-altitude balloon launches), and we thank [Rossen Georgiev](https://github.com/rossengeorgiev/habitat-mobile-tracker) for their excellent work! Our version of the tracker switches to using Leaflet instead of the Google Maps API, and including SondeHub database specific features.
* The [Tawhiri](https://github.com/cuspaceflight/tawhiri) flight-path prediction system used by SondeHub was developed by [Cambridge University Space-Flight](https://github.com/cuspaceflight). We run our own instance of Tawhiri, utilising wind data gathered from the [Global Forecast System S3 mirror](https://registry.opendata.aws/noaa-gfs-bdp-pds/).
* The Skew-T plot library was developed by [dfelix](https://github.com/dfelix/skewt-js) with upgrades by [rittels](https://github.com/rittels/skewt-js).

### How to access the tracker
* **Default Mode:** `https://tracker.sondehub.org/` or `https://sondehub.org/`
* **Single-Sonde View:** `https://sondehub.org/<serial_number_here>`  (Useful when linking to a particular radiosonde path!)

## SondeHub Tracker Overview
The following diagram shows the basic functions of the SondeHub Tracker in its default operating mode, when accessed via `https://sondehub.org`. 

![SondeHub Tracker Overview](https://rfhead.net/sondes/docs/sondehub_overview.jpg)

On first page load, all of the radiosondes on the left of the screen will be 'collapsed', only showing the radiosonde type and serial number. Clicking on an entry will expand it, showing detailed telemetry data. The map will automatically be panned and zoomed to show the selected radiosonde. Clicking a radiosonde on the map will also select and expand the corresponding list entry.

Like any other browser-based mapping system, you can pan around the map by clicking and dragging, and zoom using either the zoom controls at the bottom-right of the map, or by scrolling. The map layer can be changed using the control at the top-left of the map. If browser location services are enabled, you can pan to your own location by clicking the coordinates to the right of the search box, at the top-left of the map.

By default, only the last 3 hours of telemetry data is shown (along with any live data received since the page was loaded). Up to 12 hours of data can be loaded via this selection (a limitation designed to avoid too many datapoints appearing on the map). When requesting data for longer time periods, data will be ['decimated'](https://en.wikipedia.org/wiki/Downsampling_(signal_processing)) to limit download sizes. Clicking on a particular radiosonde will load in the full-resolution data for that radiosonde.

To search for data from older radiosondes, either enter the serial number (if known) in the search box at the top-left of the map, or use the Historical Launch Site Data feature (described further below).

### Map Legend
The following table provides some description of the different icons visible on the map.

| Icon  | Description | | Icon | Description |
| ------------- | ------------- |--|--|--|
| ![Receiver](https://rfhead.net/sondes/docs/green_receiver.jpg)  | Receiver Station  | | ![Radiosonde Landed](https://rfhead.net/sondes/docs/payload_icon.png) | Radiosonde (Landed) |
| ![Receiver - Patreon](https://rfhead.net/sondes/docs/bronze_receiver.jpg) ![Receiver - Patreon](https://rfhead.net/sondes/docs/silver_receiver.jpg) | Receiver Station ([Patreon](https://patreon.com/sondehub) Supporter!) | | ![Radiosonde Recovered](https://rfhead.net/sondes/docs/payload-recovered.png) | Radiosonde (Landed - Recently Recovered) |
| ![Launch Site Icon](https://rfhead.net/sondes/docs/launch_site_icon.jpg) | Launch Site | | ![Radiosonde Not Recovered](https://rfhead.net/sondes/docs/payload-not-recovered.png) | Radiosonde (Landed - Unsuccessful Recovery) |
| ![Balloon Ascending](https://rfhead.net/sondes/docs/balloon_icon.png) | Radiosonde (Ascending) | | ![Chase Car](https://rfhead.net/sondes/docs/car-blue.png) | Chase Car |
| ![Balloon Descending](https://rfhead.net/sondes/docs/parachute_icon.png) | Radiosonde (Descending) | | ![Predicted Burst](https://raw.githubusercontent.com/projecthorus/sondehub-unified-tracker/master/img/markers/balloon-pop.png) | Predicted Burst Location | 
| ![Observer Location](https://github.com/projecthorus/sondehub-unified-tracker/blob/master/img/marker-you.png) | Observer location (via browser geolocation) | | | |

Note that multiple colours are used to distinguish different radiosondes, landed payloads, and chase-cars. In many cases, these icons can be clicked on to bring up more information about each object. 

### A Closer Look at a Radiosonde In Flight
For radiosonde currently in flight, SondeHub automatically runs flight-path predictions showing where the radiosonde is expected to travel. When a radiosonde has been selected, green lines are drawn showing which receiver station contributed the current telemetry packet. 

![Radiosonde in Flight](https://rfhead.net/sondes/docs/prediction.jpg)

A recent feature in SondeHub is the 'Reverse' prediction. This provides an estimate of the launch site of a radiosonde that was first received in mid-air, and allows the SondeHub database to 'allocate' a radiosonde to a known launch site (Used in the Historical data view discussed further below). In the example shown above, the radiosonde was launched from a previously unknown launch site at [Bodega Marine Laboratory](https://marinescience.ucdavis.edu/bml/about)!

### Horizon Rings
<img width="400" height="352" alt="Screen Shot 2026-03-25 at 23 16 41" src="https://github.com/user-attachments/assets/441e695f-be32-48ba-be43-671ac4d1a249" />

Also shown around the currently selected radiosonde (either by clicking on a balloon/parachute icon, or selecting a sonde from the list on the left), are two circles. The blue circle represents the radio horizon of the selected radiosonde, where the sonde is just at 0 degrees elevation from a location on the circle at 0m ASL. The green circle is the '5 degree elevation horizon', and is used as an indication where the sonde is very likely to be received within. If you're within the green circle and can't receive signals from the radiosonde, then you may have a receiver issue!



## SondeHub Tracker Settings

### Settings Tab
The Settings Tab contains various adjustments to what and how data is shown on the map. These options are mostly self-explanatory, and may assist with de-cluttering the map in cases where lots of data is shown. You can turn them on and off to see how they affect the data on the map.

### Chase Car Tab
This tab has options to allow you to report your location when our chasing a radiosonde. **We strongly recommending enabling so that other hunters in your area know you are intending on recovering a sonde!**

Entering a callsign and enabling Chase Car mode will result in your location appearing on the map as a car icon for all users. This location will be based on whatever location your device can provide - ideally use something with a decent GPS receiver like a mobile phone! 

### Recoveries Tab
This tab has an interface to allow reporting of a radiosonde recovery. You can also report recoveries at https://sondehub.org/found

To mark a radiosonde as recovered (... or not recovered), enter the serial number, add some notes, and submit! The 'Report Result' area will indicate if there were any issues submitting the recovery information.

**If you recover a radiosonde, please report this! This helps avoid others going on a fruitless and frustrating search for a radiosonde that may have been already been collected!** 

If you make a mistake, or need to update the recovery status, you can submit the recovery report again. The newest report will be shown on the map.

There is also an option to mark a radiosonde as 'planned to be recovered'. **This is NOT intended for reserving radiosondes for long periods of time - radiosondes are always 'first-come-first-served'. If you really want a particular radiosonde, be there as soon as possible after landing, and use the [chase-car mode](https://github.com/projecthorus/sondehub-unified-tracker/wiki/SondeHub-Tracker-User-Guide#chase-car-tab) to let others know that you are out hunting!**

The planned recovery option is intended for scenarios like the following:
* You have located the radiosonde, but cannot physically access it and will be back with appropriate equipment (e.g. a big stick)
* The radiosonde has landed in private property and you have contacted the landowner and have organised recovery.
* You are on the way to the sonde *right now* and can't use the chase car mode for some reason.

If your plans change, submit another report with 'Not recovered' to let others know the sonde is fair game.

This tab also shows the last 3 days of reported radiosonde recoveries. These are also displayed on the map as grey payload icons (refer the Map Legend above).

### Weather Tab
This tab provides the ability to enable some weather overlays to the map, such as rain radar data. This can be useful when out chasing!

### SkewT Plot Tab
This tab displays [Skew-T](https://en.wikipedia.org/wiki/Skew-T_log-P_diagram) plots of radiosonde telemetry (if available). To generate a plot, chose a radiosonde from the list at the left of the tracker, then click 'SkewT'. Note that sensor data decoding is not supported for all radiosondes, and so these plots may not be available for all radiosondes types.

## Launch Site Predictions
![Launch Site Information](https://rfhead.net/sondes/docs/launch_site.jpg)

Clicking on a Launch Site icon (display of these may need to be enabled from the Settings Tab) brings up information about the launch site, including:
* Launch site name
* Known launch times

Clicking the 'Generate Predictions' button will query Tawhiri for flight-path predictions for the next week of launches from the site (limited by the forecast range of the GFS weather model).

![Launch Site Predictions](https://rfhead.net/sondes/docs/flight_path_predictions.jpg)

The landing site for each predictions is numbered incrementally starting from '1', which indicates the next launch from the site. Mousing over the landing icon will show the expected landing time (note that this is in your local timezone), and the parameters used in generating the prediction. Note that the start time used for each prediction is set to 45 minutes before the 'nominal' launch time (e.g. 00Z, 12Z). 

For many launch sites, the ascent rate, burst altitude and descent rate parameters are calculated based on the many previous radiosonde flights present in the SondeHub database. If a site appears to have incorrect or incomplete data, you can contribute by clicking the link on the launch site popup.

## Historical Launch Site Data
_**This feature is still being refined, and there may be some changes to functionality and display styling as improvements are made.**_

From the same Launch Site information popup, clicking 'Historical' will query SondeHub for 'summary' information on previous radiosondes flights that have been assigned to that launch site (based on reverse prediction and proximity data).

![Historical Data Selection](https://rfhead.net/sondes/docs/historical.jpg)

The user can then select the Year and Month of data they wish to plot (including an 'All' option, which can result in a lot of data being plotted), and then click 'Fetch' to plot the information on the map (be patient - this may take some time!):

![Adelaide 2021-12 Data](https://rfhead.net/sondes/docs/historical_map.jpg)

The last observed position of each radiosonde is plotted on the map as a coloured circle, with the 'cooler' colours representing last positions close to the ground, and 'warmer' colours representing last positions higher in the air (indicating the landing location is fairly uncertain). The circle being filled with dark grey indicates that the radiosonde has recovery information associated with it. (Note that recovery information only started being collected in the SondeHub DB in early 2021)

Clicking the marker brings up further details:
![Historical Sonde Details](https://rfhead.net/sondes/docs/historical_details.jpg)

Plotting the positions of all radiosondes (all years, and all months) from a given launch site can take some time, but gives an indication of the coverage of receivers for that launch site, based on the last observed altitude (and hence the colour):
![All Adelaide Radiosondes, 2018 through 2021](https://rfhead.net/sondes/docs/all_adelaide_sondes.jpg)

To clear the markers from the map, use the 'Delete Historical' button which will have been added at the top-left of the map.

At the current time, radiosonde that have not been assigned to a launch site cannot be queried via this tool. With further database refinements this may be possible in the future.