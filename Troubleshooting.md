## 3D features

When running `python manage.py loadshapefiles`, you get this error:

    django.db.utils.IntegrityError: new row for relation "boundaries_boundary" violates check constraint "enforce_dims_shape"

Shapefiles with 3D features cause this error. To correct it, run:

    ogr2ogr -f "ESRI Shapefile" -overwrite . SHAPEFILE.shp -nlt POLYGON

replacing `SHAPEFILE` with the name of your shapefile.

## Missing projection file

If you get this error:

    TypeError: source and target must be of type SpatialReference

It's because you are missing a `.prj` file.
