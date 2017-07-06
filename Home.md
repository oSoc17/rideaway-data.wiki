Welcome to the rideaway-data wiki!

# Useful links :

* Tags to use for the relations : <https://wiki.openstreetmap.org/wiki/Tag:network=lcn>
* Information about cycling mapping in OSM : <https://wiki.openstreetmap.org/wiki/Bicycle>

* What's already in OSM : [https://wiki.openstreetmap.org/wiki/WikiProject_Belgium/Cycle_Routes](https://wiki.openstreetmap.org/wiki/WikiProject_Belgium/Cycle_Routes#Itin.C3.A9raires_Cyclables_R.C3.A9gionaux_-_Gewestelijke_Fietsroute)

* overpass query to export a relation by it's id (e.g. : <http://overpass-turbo.eu/s/qeh>) :
```
[out:json][timeout:25];
// gather results
relation(115392);
// print results
out body;
>;
out skel qt;
```

* OSM Relation Analyzer : <http://ra.osmsurround.org/index>