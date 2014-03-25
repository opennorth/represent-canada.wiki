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
* Comment out jurisdictions whose catalogs have more complete data (Dorval, Kirkland, Lévis).

```
invoke ogr2ogr --base=qc/districts
```

Four municipalities contain 7 Indian reserves and Indian settlements, which must be merged.

```
python qc/wip/run.py
ogr2ogr -f "ESRI Shapefile" qc/districts/Oka-2472032.shp qc/wip/Kanesatake-72802.shp -update -append
ogr2ogr -f "ESRI Shapefile" "qc/districts/La Tuque-2490012.shp" qc/wip/Wemotaci-90802.shp -update -append
ogr2ogr -f "ESRI Shapefile" "qc/districts/La Tuque-2490012.shp" qc/wip/Obedjiwan-90804.shp -update -append
ogr2ogr -f "ESRI Shapefile" "qc/districts/La Tuque-2490012.shp" qc/wip/Coucoucache-90801.shp -update -append
ogr2ogr -f "ESRI Shapefile" qc/districts/Val-d\'Or-2489008.shp qc/wip/Lac-Simon-89804.shp -update -append
ogr2ogr -f "ESRI Shapefile" qc/districts/Sept-Iles-2497007.shp qc/wip/Maliotenam-97804.shp -update -append
ogr2ogr -f "ESRI Shapefile" qc/districts/Sept-Iles-2497007.shp qc/wip/Uashat-97802.shp -update -append
```

1. Open a municipal districts boundary file in QGIS
1. Vector > Geoprocessing Tools > Dissolve
1. Dissolve field: NO_DIS

### Boroughs

1. Open a municipal districts boundary file in QGIS
1. Vector > Geoprocessing Tools > Dissolve
1. Dissolve field: ID_ARON
