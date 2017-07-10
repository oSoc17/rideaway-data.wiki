# RideAway Data

Welcome to the wiki of the Brussels Mobility 1 team! Our mission is to integrate the data of the Brussels bicycle network provided by the government into [OpenStreetMap](http://www.openstreetmap.org/). This data is available [here](http://data-mobility.brussels/).

## Index

* [Battle Plan](https://github.com/oSoc17/rideaway-data/wiki/Battle-Plan)
* [Project Aim and Background](https://github.com/oSoc17/rideaway-data/wiki/Project-Aim-and-Background)

## Useful information

### Links

* Tags to use for the relations : <https://wiki.openstreetmap.org/wiki/Tag:network=lcn>
* Information about cycling mapping in OSM : <https://wiki.openstreetmap.org/wiki/Bicycle>
* What's already in OSM : [https://wiki.openstreetmap.org/wiki/WikiProject_Belgium/Cycle_Routes](https://wiki.openstreetmap.org/wiki/WikiProject_Belgium/Cycle_Routes#Itin.C3.A9raires_Cyclables_R.C3.A9gionaux_-_Gewestelijke_Fietsroute)
* OSM Relation Analyzer : <http://ra.osmsurround.org/index>

### Overpass query to export a relation by it's ID

(e.g. <http://overpass-turbo.eu/s/qeh>)

```
[out:json][timeout:25];
// gather results
relation(115392);
// print results
out body;
>;
out skel qt;
```