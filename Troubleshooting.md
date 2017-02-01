## Django app

### Load time dependencies

When running a management command, you get this error:

    OSError: dlopen(/usr/local/lib/libgdal.dylib, 6): Symbol not found: _GEOSArea

Add these lines to the top of `represent/settings.py` (but don't commit this change!):

```python
GDAL_LIBRARY_PATH = '/usr/local/lib/libgdal.dylib'
import ctypes
ctypes.CDLL(GDAL_LIBRARY_PATH)
```

[Source](https://gist.github.com/acdha/ee4e4efee0f47e6953c05b2f060eb4ad#gistcomment-1889163)

### Missing gettext binaries

When running the `makemessages` or `compilemessages` management commands, you get an error like:

    CommandError: Can't find msguniq. Make sure you have GNU gettext tools 0.15 or newer installed.

Link some binaries:

    brew info gettext
    cd /usr/local/Cellar/gettext/VERSION/bin
    ln -ns msgattrib msgfmt msgmerge msguniq xgettext /usr/local/bin

### 3D features

When running `python manage.py loadshapefiles`, you get this error:

    django.db.utils.IntegrityError: new row for relation "boundaries_boundary" violates check constraint "enforce_dims_shape"

Shapefiles with 3D features cause this error. To correct it, run:

    ogr2ogr -f "ESRI Shapefile" -overwrite . SHAPEFILE.shp -nlt POLYGON

replacing `SHAPEFILE` with the name of your shapefile.

### Missing projection file

When running `python manage.py loadshapefiles`, you get this error:

    TypeError: source and target must be of type SpatialReference

It's because you are missing a `.prj` file.
