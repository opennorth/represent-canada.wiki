## NB

See [esri-dump](https://github.com/openaddresses/esri-dump/).

```
npm install -g esri-dump
esri-dump http://geonb.snb.ca/ArcGIS/rest/services/ElectionsNB/GeoNB_ENB_MunicipalWards/MapServer/0 > nb/wards/wards.geojson
ogr2ogr -f "ESRI Shapefile" nb/wards nb/wards/wards.geojson
invoke ogr2ogr --base=nb/wards
```

## QC

### Districts

```
ruby qc/districts/sets.rb
```

* Copy the output into `qc/districts/definition.py`
* Comment out jurisdictions whose catalogs have more complete data (Dorval, Kirkland).
* Remove jurisdictions whose name duplicates anothers: Plessisville (32045).

```
invoke ogr2ogr --base=qc/districts
```

Four municipalities contain 7 Indian reserves and Indian settlements, which must be merged.

```
python qc/wip/run.py
ogr2ogr -f "ESRI Shapefile" qc/wip/Oka-2472032.shp qc/wip/Kanesatake-2472802.shp -update -append
ogr2ogr -f "ESRI Shapefile" "qc/wip/La Tuque-2490012.shp" qc/wip/Wemotaci-2490802.shp -update -append
ogr2ogr -f "ESRI Shapefile" "qc/wip/La Tuque-2490012.shp" qc/wip/Obedjiwan-2490804.shp -update -append
ogr2ogr -f "ESRI Shapefile" "qc/wip/La Tuque-2490012.shp" qc/wip/Coucoucache-2490801.shp -update -append
ogr2ogr -f "ESRI Shapefile" qc/wip/Val-d\'Or-2489008.shp qc/wip/Lac-Simon-2489804.shp -update -append
ogr2ogr -f "ESRI Shapefile" qc/wip/Sept-Iles-2497007.shp qc/wip/Maliotenam-2497804.shp -update -append
ogr2ogr -f "ESRI Shapefile" qc/wip/Sept-Iles-2497007.shp qc/wip/Uashat-2497802.shp -update -append
```

1. Open a municipal districts boundary file in QGIS
1. Right-click on the layer and select "Properties"
1. General > Data source encoding > latin1
1. Vector > Geoprocessing Tools > Dissolve
1. Dissolve field: NO_DIS
1. Output shapefile: same name in qc/districts

*Sept-Îles and La Tuque error on dissolve.* For now, the unmerged files are under `qc/districts`.

### Boroughs

1. Open a municipal districts boundary file in QGIS
1. Right-click on the layer and select "Properties"
1. General > Data source encoding > latin1
1. Vector > Geoprocessing Tools > Dissolve
1. Dissolve field: ID_ARON
1. Output shapefile: same name in qc/boroughs

*Lévis and Québec error on dissolve.* (QGIS 2.2.0)