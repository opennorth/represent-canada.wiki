**TO DO**: Add all steps. This is just miscellaneous notes for now as I remember things.

If an upcoming federal, provincial or territorial election uses new boundaries, name the new boundary set with an appropriate parenthesized suffix. After the election, [rename the old boundary set](https://github.com/opennorth/represent-canada/issues/102) and update the representative set's boundary set in the [Django admin](http://represent.opennorth.ca/admin/representatives/representativeset/).

## 1. Updating the master spreadsheet

At the start of each year, update the conditional formatting of the `Next boundary` column in [the master spreadsheet](https://docs.google.com/spreadsheets/d/1ihCIDc9EtvxF7kzPg3Yk6e928DN7JzaycH92IBYr0QU/edit#gid=25) to highlight a cell if its text contains the prior year.

A low priority task is to determine whether municipalities without a value in the `Shapefile` column and with a value greater than 10,000 in the `Population` column have subdivisions, by finding the page for the municipal council on each website and evaluating whether members are elected per division or at-large. If the municipality has no subdivisions, put 'N/A' in columns G to N.

## 2. Sending a request to a government

## 3. Receiving a response from a government

## 4. Importing the data into Represent

If you need to know the EPSG code for a PRJ file, use the [Prj2EPSG](http://prj2epsg.org/search) service.
