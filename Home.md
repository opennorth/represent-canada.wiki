## Maintenance tasks

Regularly

* [Check the status and warnings for scrapers](https://scrapers.herokuapp.com/)
* [Check the consistency of the database](https://github.com/opennorth/scrapers_ca_app#checking-consistency)

Quarterly

* Check the [Represent data request progress spreadsheet](https://docs.google.com/spreadsheets/d/1ihCIDc9EtvxF7kzPg3Yk6e928DN7JzaycH92IBYr0QU/edit#gid=25) for manual requests
* [ocd-division-ids](https://github.com/opencivicdata/ocd-division-ids/tree/master/scripts/country-ca#maintenance)
* [represent-canada-data](https://github.com/opennorth/represent-canada-data#regular-tasks) ([Troubleshooting](https://github.com/opennorth/represent-canada/wiki/Troubleshooting))
* [scrapers-ca](https://github.com/opencivicdata/scrapers-ca#maintenance)
* Run `./manage.py mappings` and `./manage.py checkmappings` from [scrapers_ca_app](https://github.com/opennorth/scrapers_ca_app)

Annually

* Purchase postal code centroids and run `loadpostcodes`
* Check for updates to postal code concordances and run `loadpostcodeconcordance`

## Represent CSV Schema

The [Represent CSV Schema](https://represent.opennorth.ca/government/) is a standardized CSV format for elected officials’ contact information.

The most expensive part of operating the [Represent Civic Information API](https://represent.opennorth.ca/) is maintaining the [scrapers](https://github.com/opencivicdata/scrapers-ca/) that collect this information from government websites.

By publishing this information in a standardized format at a stable URL, governments decrease the cost of operating this service.

### Orientation

We track adoption in the `CSV Schema` sheet of a [private spreadsheet](https://docs.google.com/spreadsheets/d/1AmLQD2KwSpz3B4eStLUPmUQJmOOjRLI3ZUZSD5xUTWM/edit#gid=743638453). *Note: The `Sheet1` sheet is used to generate [open_data_canada](https://github.com/jpmckinney/open_data_canada), so don't change its columns.*

The `Name` and `Code` columns should have the same values in the same order as `Sheet1`. `Actions this year` tracks any request activity in this year, and `Actions prior years` stores any from prior years.

At the start of each year, we move the values from `Actions this year` to `Actions prior years`, unless the status is `Done`. *Note: Cut-and-paste removes conditional formatting. Instead, copy-and-paste, and then delete the origin's cell contents.*

### 1. Sending a request to a government

If a government has an open data catalog according to `Sheet1`, we can send a request to the contact email in `Sheet1`.

If `Actions prior years` is empty, send this template email with an info sheet ([English](https://drive.google.com/open?id=0B9zgYYy0ZABtNFJCVjFqNkp4bVk), [French](https://drive.google.com/open?id=0B9zgYYy0ZABtaHA1bDJVbWpXOEU)) in attachment:

```
Hello,

Open North - a Canadian nonprofit working on open data and open government - is working with municipalities across Canada to publish their elected officials’ contact information in a standardized CSV format. Today, over 30 open data catalogs - including <nearby jurisdictions> - publish this dataset according to the format described at http://represent.opennorth.ca/government/ Could the <jurisdiction> adopt the format and publish it in its open data catalog? I’ve attached an info sheet with more information on the initiative and its benefits.

Thanks, and let me know if you have any questions.

<name>
```

Otherwise, find your prior correspondence and reply. You can use this template email:

```
Hi <name>,

In <month> last year, we discussed adding a new dataset for elected officials’ contact information, using a common CSV format (used by over 30 other data catalogs across Canada) described at http://represent.opennorth.ca/government/

Can you give me an update on the possibility of releasing this dataset?

Best,

<name>
```

Log your activity in `Actions this year` with a message like `2017: Sent Jan 15`.

### 2. Receiving a response from a government

Governments may respond saying that they forwarded your request, will look into it, will prepare the dataset, etc. In these cases, log the activity with a message like `2017: Responded Jan 20`.

If a government explicitly declines to adopt (this has only occurred once), ask whether there was any particular reason for not participating. Log the activity with a message like `2017: Declined Feb 1`.

If a government responds with a CSV attachment, thank them and ask them when they expect the CSV to be available online in their data catalog. Log the activity with a message like `2017: CSV attached Jan 25`.

If a government responds with a link to a CSV in a data catalog, log the activity as `Done`!

### 3. Importing the data into Represent

**TO DO:**

* Describe how to author and configure a `CSVScraper`
* If the scraper errors, describe how to report errors to governments

### 4. Recognizing the government

After successfully importing the data into Represent, recognize the government for adopting the standard. You can celebrate the adoption with a [tweet](https://twitter.com/opennorth/status/578960200620765184). Most importantly, add the adopter's logo to page for the [Represent CSV Schema](http://represent.opennorth.ca/government/).

In your browser:

* Search `<municipality> logo` on [Google Images](https://images.google.com/). If different municipalities have the same name, add the province. If the results are irrelevant, add a descriptor like `city` or `town` as appropriate.
* Click `Tools`, `Color`, `Black and white` to check if there are any official black-and-white logo. If not, set it back to `Any color`.
* Download a high resolution version of the logo, preferably in PNG format.

In an image editor:

* Change the image to grayscale if it is not black-and-white.
* Trim the borders. The image height should be 100 pixels or greater. If not, find another image.
* Resize the image height to 100 pixels.
* If the width is an odd number, increase the canvas width by 1 pixel.
* Save the image as PNG-24 with a filename like `<municipality>.png` to `finder/static/img/logos/`

In a text editor:

* Edit `finder/templates/government.html` and add a new `img` tag to the end

In a shell:

```
git add finder/static/img/logos
git commit finder/static/img/logos finder/templates/government.html -m 'Add logos'
git push
fab ohoh deploy
```
