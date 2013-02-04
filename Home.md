# Home

* [[Operating the throttle]]
* [[Troubleshooting]]
* [[HowdTheyVote.ca Transition Guide]]
* [[Postal code data sources]]

## Boundaries

### Territory boundaries

The territories either didn't respond or responded negatively to requests for shapefiles (elections.yukon@gov.yk.ca, electionsnwt@gov.nt.ca, info@elections.nu.ca). [Google](http://support.google.com/fusiontables/bin/answer.py?hl=en&answer=1223347) has boundaries, uploaded by James Swansburg, CTO of Landmax Canada, a real estate brokerage, but these don't correspond to electoral boundaries. [CloudMade](http://downloads.cloudmade.com/americas/northern_america/canada) has OpenStreetMap-based boundaries, but the `*.shapefiles.zip` files seem to be useless.

### Municipal boundaries

We currently use Census subdivisions. Alternatives include:

* [GeoBase Municipal Boundaries](http://www.geobase.ca/geobase/en/search.do?produit=muni&language=en) (SK, MB, ON, QC, NB, YT, NT, NU)
* [StatCan Urban Area Boundary files](http://geodepot.statcan.gc.ca/2006/040120011618150421032019/02152114040118250609120519/021521140401182519011205_05-eng.jsp?catno=92-164-XWE2006001)
* [Manitoba Land Initiative](https://mli2.gov.mb.ca/) registration required
* AltaLIS (AB) [Municipal Boundary file](http://www.altalis.com/prod_prop_mb.html) $625 and then $200/year
* Information Services Corporation (SK) [Administrative Boundary Overlays](http://www.isc.ca/MapsandPhotos/GISData/Pages/AdministrativeBoundaryOverlays.aspx) $160/year
* [Geomatics Yukon Municipal Boundaries](http://www.geomaticsyukon.ca/data/datasets)
* [Elections PEI](http://www.electionspei.ca/municipalities) as KML or SHP

### Ward boundaries

The following municipalities on Montreal Island have no subdivisions:

* Baie-d'Urfé
* Hampstead
* L'Île-Dorval
* Mont-Royal
* Montréal-Ouest

### Other boundaries

[DataBC](http://www.data.gov.bc.ca/dbc/geo/wms/index.page) offers school, police and other district boundaries.

## Miscellaneous

There are listings of municipalities per province. Some listings provide a URL and phone number, others just a unique numeric ID.

* [Federation of Canadian Municipalities](http://www.fcm.ca/home/about-us/membership/our-members.htm) URL
* [Alberta](http://www.municipalaffairs.alberta.ca/am_municipal_codes.cfm) unique ID
* [Ontario](http://www.mah.gov.on.ca/Page1591.aspx) URL, phone
* [Quebec](http://www.toponymie.gouv.qc.ca/ct/toponymie-municipale/municipalites-arrondissements/toponymie_municipale.aspx)
* [Prince Edward Island](http://www.electionspei.ca/municipalities) address, phone
* [Association francophone des municipalités du Nouveau-Brunswick](http://afmnb.org/municipalite_membre.cfm?id=12) URL, phone, email

Alberta offers [Excel files](http://municipalaffairs.alberta.ca/mc_municipal_profiles.cfm?fuseaction=Advanced) with the following information on municipalities: Finance & Debt Limit, Assessment, Grants, Property Tax Rates, Statistics.

If desperate, we may look into using LinkedIn, Twitter, or Yellow Pages for local representative data.