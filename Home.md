# Tracking COVID-19 in Illinois

This wiki documents the various components of the coronavirus tracking project by WBEZ Chicago and the Chicago Reporter. It explains how the charts on the [Coronavirus in Illinois: Today's Case Count and Death Toll](https://www.wbez.org/stories/coronavirus-in-illinois-updated-cases-and-deaths/749dc1ea-1ca8-40df-915d-d74a5c673085?utm_source=Contact%20Master&utm_medium=WBEZEmail&utm_campaign=Daily_Newsletter_Daily-Rundown_%2020201013&utm_content=10%2F13%2F2020&DE=WBEZEmail) and the [MAP: Find the Number of COVID-19 Cases in Illinois by ZIP Code](https://www.wbez.org/stories/map-by-zip-code-of-coronavirus-covid-19-cases-illinois/90ca85cd-bdf4-423a-a7bc-924fcee9d0f3) pages are built, and also describes how they might break.

This wiki is currently a work-in-progress. If you have any corrections or suggestions, please submit an issue.

## FAQ
### Where do the data for these charts come from?
The charts are based on data compiled by a team of volunteers, led by [David Eads](https://github.com/eads), on COVID-19 in Illinois and IDPH. For more detailed descriptions about how these data were compiled, read the [COVID-19 in Illinois - Historical Counts notebook](https://observablehq.com/@chicagoreporter/coronavirus-illinois-historical-counts). 

#### I. Vaccination data
The IDPH data are queried and called using [GraphQL](https://graphql.org/) and [Hasura](https://hasura.io/). Eads wrote a [light wrapper](https://observablehq.com/@eads/covid-19-graphql-helpers) which returns the data as a JSON object, which is then used as input for the time-series chart and the interactive map.

#### II. Census demographic data
The demographic data in the [COVID-19 in <insert ZIP code> by race and age](https://www.wbez.org/stories/map-by-zip-code-of-coronavirus-covid-19-cases-illinois/90ca85cd-bdf4-423a-a7bc-924fcee9d0f3) charts are loaded by [several scripts](https://github.com/wbez/il-covid19-api/tree/master/scripts) and saved to an AWS S3 bucket. The data is [scheduled](https://github.com/wbez/il-covid19-api/blob/master/.github/workflows/load.yml) to refresh every 15 minutes, every day. 

### How does the map work?
The map widget’s default location is based on the user’s IP address and shows its best guess for their ZIP code. It searches for the user’s IP address using [an IP geolocation API](https://ipdata.co/), and then displays COVID-19-related data specific to its best guess for their ZIP code. Users can also manually change the selected/highlighted ZIP code by toggling the map or by using the dropdown menu below. The basemap layers of the ZIP code boundaries and streets come from Mapbox. Mapbox serves the tiles and provides geolocation services. 

### How do I use the embeds?
You can copy the embed code for the desired graphic and/or widget from [the "Embed _Tracking COVID-19 in Illinois_ graphics and tools" Observable notebook](https://observablehq.com/@chicagoreporter/embed-il-coronavirus-map?collection=@chicagoreporter/illinois-coronavirus-data) and paste it into your content management system (CMS). Your content management system must allow unrestricted HTML access for these embed codes to work, such as a "custom HTML" block in WordPress. 

### How are the charts integrated into WBEZ's website?
The charts are embedded as elements that build at runtime with JavaScript, using embed code from [this Observable notebook](https://observablehq.com/@chicagoreporter/embed-il-coronavirus-map?collection=@chicagoreporter/illinois-coronavirus-data). 

### What are potential points of failure?

#### I. GitHub Actions
[GitHub actions](https://github.com/features/actions) automate workflows. While they are free to use for public repositories and self-hosted runners, they have a few critical limits. For more information, please refer to the GitHub Actions documentation on [usage limits and billing](https://docs.github.com/en/actions/reference/usage-limits-billing-and-administration).

* A job on a workflow can run for a maximum of 6 hours of execution time after which they terminate and fail to complete. 
* A workflow can run for a maximum of 72 hours (i.e., 3 days) after which the workflow terminates.
* Scheduled workflows are automatically disabled when no repository activity has occurred in 60 days.

#### II. Mapbox API
#### III. Scraper

## Additional resources
* [Observable embeds](https://observablehq.com/@observablehq/downloading-and-embedding-notebooks)
* [Mapbox APIs and SDKs](https://docs.mapbox.com/)
* [IP geolocation](https://docs.ipdata.co/)