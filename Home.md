## Tasks

* [[Tasks: Data maintenance]]
* [[Tasks: Represent CSV Schema]]
* [[Tasks: Request boundaries]]
* [[Tasks: Miscellaneous]]
* [[Troubleshooting]]

## Documentation

Read the documentation of:

* [represent-canada](https://github.com/opennorth/represent-canada): the [represent.opennorth.ca](https://represent.opennorth.ca/) Django project, which depends on:
  * [represent-boundaries](https://github.com/opennorth/represent-boundaries): Django app
  * [represent-postcodes](https://github.com/opennorth/represent-postcodes): Django app
  * [represent-reps](https://github.com/opennorth/represent-reps): Django app
  * [represent-canada-data](https://github.com/opennorth/represent-canada-data): public boundary data
  * [represent-canada-private-data](https://github.com/opennorth/represent-canada-private-data): private boundary data
* [scrapers_ca_app](https://github.com/opennorth/scrapers_ca_app): the [scrapers.herokuapp.com](https://scrapers.herokuapp.com/) Django project, which uses:
  * [scrapers-ca](https://github.com/opencivicdata/scrapers-ca/)
* [represent-canada-csv-proxy](https://github.com/opennorth/represent-canada-csv-proxy): the [represent-csv-proxy.herokuapp.com](https://represent-csv-proxy.herokuapp.com/) Sinatra app
  * Issue: [Roll into `scrapers-ca`](https://github.com/opennorth/represent-canada/issues/98)

## Deployment

Read the deployment instructions of:

* [represent-canada](https://github.com/opennorth/represent-canada/tree/master/deployment#readme) on dedicated servers
* [scrapers_ca_app](https://github.com/opennorth/scrapers_ca_app/#deployment) on Heroku (`scrapers`)

Other deployments are:

* [image-proxy](https://github.com/jpmckinney/image-proxy/#deployment) on Heroku (`represent-image-proxy`)
  * Caches photos, used by the `scrapers-ca` `ca_sk` scraper via AWS Cloudfront
* [scrapers-ca-ruby](https://github.com/opennorth/scrapers-ca-ruby#deployment) on Heroku (`scrapers-ruby`)
  * Publishes MP's Twitter accounts, used by the `scrapers-ca` `ca` scraper
* [represent-canada-csv-proxy](https://github.com/opennorth/represent-canada-csv-proxy) on Heroku (`represent-csv-proxy`)
  * Issue: [Roll into `scrapers-ca`](https://github.com/opennorth/represent-canada/issues/98)

Add a maintainer as a collaborator on Heroku.
