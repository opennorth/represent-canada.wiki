**TO DO**: Add all steps. This is just miscellaneous notes for now as I remember things.

If a federal, provincial or territorial election uses new boundaries, remember to update the representative set's boundary set in the [Django admin](http://represent.opennorth.ca/admin/representatives/representativeset/).

Update the conditional formatting of the `Next boundary` column in [this master spreadsheet](https://docs.google.com/spreadsheets/d/1ihCIDc9EtvxF7kzPg3Yk6e928DN7JzaycH92IBYr0QU/edit#gid=25) to highlight a cell if its text contains the prior year.

Determine whether municipalities without a value in the 'Shapefile' column and with a population greater than 10,000 have subdivisions, by finding the page for municipal council on each website. If the municipality has no subdivisions, put 'N/A' in columns G to N.

https://github.com/opennorth/represent-canada/issues/102

If you need to know the EPSG code for a PRJ file, use the [Prj2EPSG](http://prj2epsg.org/search) service.
