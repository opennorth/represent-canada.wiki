## Regular tasks

* [[Tasks: Data maintenance]]
* [[Tasks: Represent CSV Schema]]
* [[Tasks: Request boundaries]]
* [[Tasks: Miscellaneous]]
* [[Troubleshooting]]

## Overview

Browse the [Represent website](http://represent.opennorth.ca/) and read its API documentation to start.

At a high level, the [represent-canada](https://github.com/opennorth/represent-canada) Django project and its three Django apps run [represent.opennorth.ca](https://represent.opennorth.ca/) and rarely change. Most of the work is feeding them data for boundaries, representatives, and postcodes.

The service is heavily automated and can be maintained by a single highly trained developer. The service's data should be correct, complete, consistent, timely, and from authoritative sources. Many checks exist to ensure these service standards are maintained.

### Data sources

The project imports boundary data by cloning two repositories: one [public](https://github.com/opennorth/represent-canada-data) and one [private](https://github.com/opennorth/represent-canada-private-data). Read [[Tasks: Request boundaries]] for more.

The project imports representative data by requesting a `data_url` for each [representative set](https://represent.opennorth.ca/representative-sets/?limit=0). The requests are either to [scrapers_ca_app](https://github.com/opennorth/scrapers_ca_app) or [represent-canada-csv-proxy](https://github.com/opennorth/represent-canada-csv-proxy), both of which runn on Heroku.

`scrapers_ca_app` wraps [scrapers-ca](https://github.com/opencivicdata/scrapers-ca/), which contains HTML and CSV scrapers. HTML scrapers are more expensive to maintain, so we regularly [[request municipalities with open data catalogs to publish CSV data|Tasks: Represent CSV Schema]].

In rare cases, we work with external partners to manually fill a Google Sheet whose headers match our [CSV Schema](http://represent.opennorth.ca/government/). We do this rarely, because our automated systems can't determine when that manual data goes stale. We have done this for provincial elections and for major users who want to run a large campaign against multiple municipalities; in the latter case, we create a representative set with a slug like `campaign-set-#` to indicate to other users that it is an irregular representative set. We track the [contact information of the maintainers of these Google Sheets](https://docs.google.com/spreadsheets/d/1FGOwCh7zVDeB68JzNdGn5NdRw_r75BYTTh-9lqXLUZ0/edit#gid=0), and collect the Google Sheets into a [folder](https://drive.google.com/drive/u/0/folders/0B7gRCWnI02hoazF4cWY3dVRTN28).

A [representative set](http://represent.opennorth.ca/representative-sets/?limit=0) whose source is a Google Sheet has a `data_url` containing `represent-csv-proxy.herokuapp.com`. A representative set whose source is an HTML or CSV scraper has a `data_url` containing `"scrapers.herokuapp.com`.

### Other pieces

[Open Civic Data Division Identifiers (OCD-ID)](https://github.com/opencivicdata/ocd-division-ids/) hold many pieces together, [as described here](https://github.com/opencivicdata/ocd-division-ids/tree/master/scripts/country-ca#uses). Without OCD-IDs, it would be difficult to maintain a consistent and coherent database.

We have also created API clients, including a [Ruby client](https://github.com/opennorth/govkit-ca#represent-api), [Drupal module](https://www.drupal.org/project/represent) and [WordPress plugin](https://wordpress.org/plugins/represent-api/). Since the API has not changed in years, these have required no maintenance.

## Documentation

Read the documentation of:

* [Represent API](https://represent.opennorth.ca/api/)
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

### Deployment

In addition to the instructions below, add a new maintainer as a collaborator on Heroku.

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
