## Monitoring

* [Check the status and warnings for scrapers](https://scrapers.herokuapp.com/)
* [Check the consistency of the database](https://github.com/opennorth/scrapers_ca_app#checking-consistency)

## Maintenance

Quarterly

* Check the [Represent data request progress spreadsheet](https://docs.google.com/spreadsheets/d/1ihCIDc9EtvxF7kzPg3Yk6e928DN7JzaycH92IBYr0QU/edit#gid=25) for manual requests
* [ocd-division-ids](https://github.com/opencivicdata/ocd-division-ids/tree/master/scripts/country-ca#maintenance)
* [represent-canada-data](https://github.com/opennorth/represent-canada-data#regular-tasks) ([Troubleshooting](https://github.com/opennorth/represent-canada/wiki/Troubleshooting))
* [scrapers-ca](https://github.com/opencivicdata/scrapers-ca#maintenance)
* Run `./manage.py mappings` and `./manage.py checkmappings` from [scrapers_ca_app](https://github.com/opennorth/scrapers_ca_app)

Annually

* Purchase postal code centroids and run `loadpostcodes`
* Check for updates to postal code concordances and run `loadpostcodeconcordance`
