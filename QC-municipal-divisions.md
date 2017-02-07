After receiving a new boundary file for all municipalities in Quebec, we need to update the `definition.py` file.

## `ca_qc_districts`

* Run `ruby boundaries/ca_qc_districts/sets.rb`
* Copy the output into the appropriate section of `qc/districts/definition.py`
* Comment out jurisdictions for which other sources have more complete data (Dorval, Kirkland)
* Separately define the boundaries of jurisdictions whose names duplicate others' (Plessisville (32045))

### `ca_qc_boroughs`

1. Open a municipal districts boundary file in QGIS
1. Right-click on the layer and select "Properties"
1. General > Data source encoding > latin1
1. Vector > Geoprocessing Tools > Dissolve
1. Dissolve field: ID_ARON
1. Output shapefile: same name in qc/boroughs

*Lévis and Québec error on dissolve.* (QGIS 2.2.0)