The WHOI HABHub application data visualizations are based on geospatial data provided by a REST API. This data is also available for public use as long as the WHOI HABHub [https://habhub.whoi.edu] is cited as the data source.

**Interactive API documentation:** https://habhub-api.whoi.edu/api/docs/ lists every endpoint with all of its parameters, and lets you try out requests in the browser.

> **The V1 IFCB endpoints are deprecated.** `/api/v1/ifcb-datasets/`, `/api/v1/ifcb-spatial-grid/` and `/api/v1/ifcb-bins/` will be removed in a future release. Please use the V2 endpoints below. V2 combines the results of several IFCB image classifier models, where V1 only uses one model. The shellfish toxicity and area closure data don't have V2 endpoints yet, so their V1 endpoints are still supported.

## Data Format

All API geospatial data is returned in standard GEOJSON format - https://geojson.org. Coordinates are in longitude, latitude order. Response keys are in camelCase, query parameters are in snake_case.

Errors return an HTTP error status, ex: `400` for an invalid parameter, `404` if something isn't found, and `502` if the database query failed.

## Data Sources

There are four different HAB data sources that are available from the API.

### IFCB Cell Concentration Data

Cell concentrations of the HABhub target species, from Imaging FlowCytobot (IFCB) instruments at fixed locations and on research cruises. Each IFCB sample is called a "bin". The images in each bin are classified by one or more machine learning classifier models, and the cell concentration of a species is the number of images classified as that species / mL of water analyzed, in cells/L.

To get the species IDs used by the `species` filter, see https://habhub-api.whoi.edu/api/v1/core/target-species/ (the `id` property).

#### Model agreement

Different classifier models don't always agree, and newer data is classified by more models than older data. The `agreement` filter sets how many of the models that ran on a bin need to classify an image as the species for it to count:
* `any` - at least one model
* `majority` - more than half of the models (default)
* `strict` - more than 80% of the models

If only one model ran on a bin, its images count for all three options. Each species also has a classifier score threshold: an image only counts for a model if the model's score is at least the species' threshold (minimum 0.5). Use `score_gte` to set your own threshold for all species.

The results include the number of models that ran (`modelsRun`), needed to agree (`modelsRequired`) and agreed (`modelsAgreed`), so you can see how certain each result is.

#### Common filters

All the V2 IFCB endpoints below take these filters:
* start_date (YYYY-MM-DD format) - start date of the requested date range. Defaults to 1 year before the current date (1 month for the Bins endpoint). ex: `start_date=2020-12-01`
* end_date (YYYY-MM-DD format) - end date of the requested date range, the whole day is included. Defaults to the current date. ex: `end_date=2023-12-31`
* seasonal (true/false) - if true, only return the same part of each year in the date range, from the `start_date` month and day to the `end_date` month and day. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true` would return only the summer months of June-August for the years from 1989-2011. Seasons can span the new year, ex: November-February. Defaults to `false`
* exclude_month_range (true/false) - Used in conjunction with the `seasonal` filter. If `seasonal` filter is `true`, setting `exclude_month_range=true` will return yearly chunks of data that exclude the selected start and end months. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true&exclude_month_range=true` would return all yearly data except for the summer months of June-August for the years from 1989-2011. Defaults to `false`
* dataset_id (string) - comma separated list of IFCB dataset IDs. ex: `dataset_id=harpswell,mvco`
* bbox_sw, bbox_ne (longitude,latitude) - limit results to a bounding box, from its south-west and north-east corners. Both are required. Boxes that cross the 180 degree meridian are supported (the west longitude is then greater than the east). ex: `bbox_sw=-70.77,41.51&bbox_ne=-69.70,42.12`

The endpoints that calculate cell concentrations (Spatial Grid and Bins) also take:
* species (string) - comma separated list of species IDs. Defaults to all target species. ex: `species=Alexandrium_catenella,Pseudo-nitzschia`
* agreement (any/majority/strict) - the model agreement option, see above. Defaults to `majority`
* score_gte (decimal) - classifier score threshold for all species, instead of each species' own threshold. ex: `score_gte=0.9`
* model_id (string) - comma separated list of classifier model IDs to use. Defaults to all models.

#### Spatial Grid

The IFCB data from all locations (fixed and cruise-based) binned into a geospatial grid that covers the HABhub's full geographic range. The All Grid Squares endpoint only returns aggregated Max/Mean data for each grid square. To view the full time-series data for a grid square, use the Grid Square Detail endpoint with the grid square's string geohash `id` property (ex: dry4r) and the same filters.

All Grid Squares Endpoint: https://habhub-api.whoi.edu/api/v2/ifcb-spatial-grid/

Example request: https://habhub-api.whoi.edu/api/v2/ifcb-spatial-grid/?start_date=2023-09-01&end_date=2023-09-30&grid_level=0.5&species=Alexandrium_catenella&agreement=majority

Grid Square Detail Endpoint: [https://habhub-api.whoi.edu/api/v2/ifcb-spatial-grid/[grid_id_string]/]

Example request: https://habhub-api.whoi.edu/api/v2/ifcb-spatial-grid/dry4r/?start_date=2018-06-01&end_date=2023-08-31&seasonal=true&grid_level=0.5&species=Alexandrium_catenella

Additional filters:
* grid_level (decimal format) - changes the size of the geospatial grid, in degrees. A smaller number means the data is binned into a smaller grid, larger number means larger grid squares. Defaults to `0.5`. ex: `grid_level=1`

#### Bins

Every IFCB bin matching the filters, newest first, with each species' cell concentration. This replaces the V1 fixed location (`ifcb-datasets`) endpoints: use the `dataset_id` filter to get the time series for one IFCB location.

Bins Endpoint: https://habhub-api.whoi.edu/api/v2/ifcb-bins/

Example request for one location: https://habhub-api.whoi.edu/api/v2/ifcb-bins/?dataset_id=harpswell&start_date=2026-06-01&end_date=2026-06-30&species=Alexandrium_catenella&page_size=1000

The list returns all the bins in one response, unless `page` or `page_size` is set. For long date ranges, paginate the results and follow the `next` URL in each response until it is `null` (see the Python example below). Paginated responses add `count` (the total number of bins), `next` and `previous`.

Additional filters:
* page (integer) - page number
* page_size (integer) - bins per page, up to 1000. Defaults to 100
* bookmark (integer) - ID of a HABhub map bookmark. Applies the bookmark's date range, seasonal, species, model agreement and map view filters, and always paginates the results. Other filters in the request override the bookmark's. ex: `bookmark=12`

Bin Detail Endpoint: [https://habhub-api.whoi.edu/api/v2/ifcb-bins/[bin_id]/]

Returns one bin with the IDs of the images that count for each species, most certain first. Takes the `species`, `agreement`, `score_gte` and `model_id` filters. ex: https://habhub-api.whoi.edu/api/v2/ifcb-bins/D20261102T235525_IFCB125/?species=Karenia

Bin Species Images Endpoint: [https://habhub-api.whoi.edu/api/v2/ifcb-bins/[bin_id]/get_species_images/?species=[species_id]]

Returns links to the images of one species that count in the bin. ex: https://habhub-api.whoi.edu/api/v2/ifcb-bins/D20261102T235525_IFCB125/get_species_images/?species=Karenia

#### IFCB Locations

A lightweight list of every location with IFCB data in the date range, as GeoJSON points, with the number of bins, the dataset IDs and the first and last sample times at each location. It doesn't calculate any cell concentrations, so it's fast. Use it to find dataset IDs, or to show all the sampling locations on a map. Takes the date, `dataset_id` and bounding box filters.

Endpoint: https://habhub-api.whoi.edu/api/v2/ifcb-bin-locations/

Example request: https://habhub-api.whoi.edu/api/v2/ifcb-bin-locations/?start_date=2026-01-01&end_date=2026-12-31

#### Classifier Scores

The individual classifier result for every image and model. See [WHOI HABhub Classifier Model and Score API V2](https://github.com/WHOIGit/whoi-hab-hub/wiki/WHOI-HABhub-Classifier-Model-and-Score-API-V2).

### Shellfish Toxicity Data

This data source provides shellfish toxicity measurements for _Alexandrium catenella_/PSP collected at a number of fixed data stations from Maine to Massachusetts

Endpoint: https://habhub-api.whoi.edu/api/v1/stations/

Example request with date filters: https://habhub-api.whoi.edu/api/v1/stations/?start_date=2020-09-01&end_date=2020-09-30

Available filters:
* start_date (YYYY-MM-DD format) - start date of the requested date range. Defaults to 1 year before the current date. ex: `start_date=2020-12-01`
* end_date (YYYY-MM-DD format) - end date of the requested date range. Defaults to the current date. ex: `end_date=2023-12-31`
* seasonal (true/false) - if true, API will return yearly chunks of seasonal data based on the `start_date` month and the `end_date` month. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true` would return only the summer months of June-August for the years from 1989-2011. Defaults to `false`
* exclude_month_range (true/false) - Used in conjunction with the `seasonal` filter. If `seasonal` filter is `true`, setting `exclude_month_range=true` will return yearly chunks of data that exclude the selected start and end months. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true&exclude_month_range=true` would return all yearly data except for the summer months of June-August for the years from 1989-2011. Defaults to `false`

### State Shellfish Area Closures

This data source provides past biotoxin-based shellfish area closures from state governments. Each GeoJSON object represents a polygonal shellfishing area defined as by each state's government with a list of closure notices related to each shellfish area. 

This resource does not provide up-to-date information of HAB-related shellfishing closures. Check with state and/or local authorities before harvesting. For the most up-to-date information, see sites maintained by [Maine Department of Marine Resources](https://www.maine.gov/dmr/fisheries/shellfish/closures), [New Hampshire Department of Environmental Services](https://www4.des.state.nh.us/CoastalAtlas/Atlas.html), and [Massachusetts Division of Marine Fisheries](https://www.mass.gov/lists/biotoxin-notices) and seek guidance from local town managers before harvesting.

Example request with all filters: https://habhub-api.whoi.edu/api/v1/area-closures/?start_date=2018-09-18&end_date=2023-09-18&seasonal=false&exclude_month_range=false&states=MA,NH

* start_date (YYYY-MM-DD format) - start date of the requested date range. Defaults to 1 year before the current date. ex: `start_date=2020-12-01`
* end_date (YYYY-MM-DD format) - end date of the requested date range. Defaults to the current date. ex: `end_date=2023-12-31`
* seasonal (true/false) - if true, API will return yearly chunks of seasonal data based on the `start_date` month and the `end_date` month. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true` would return only the summer months of June-August for the years from 1989-2011. Defaults to `false`
* exclude_month_range (true/false) - Used in conjunction with the `seasonal` filter. If `seasonal` filter is `true`, setting `exclude_month_range=true` will return yearly chunks of data that exclude the selected start and end months. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true&exclude_month_range=true` would return all yearly data except for the summer months of June-August for the years from 1989-2011. Defaults to `false`
* states (comma separated list of state abbreviations) - filter results to only selected states. ex `states=MA,NH`

## Python Usage Example

Below is a code example of how to use the [Python Requests](https://requests.readthedocs.io) library to get all the IFCB bins for one location, following the `next` links to get every page:

~~~
import requests

params = {
    "dataset_id": "harpswell",
    "start_date": "2026-06-01",
    "end_date": "2026-08-31",
    "species": "Alexandrium_catenella,Pseudo-nitzschia",
    "agreement": "majority",
    "page_size": 1000,
}
url = "https://habhub-api.whoi.edu/api/v2/ifcb-bins/"
bins = []

while url:
    r = requests.get(url, params=params)
    r.raise_for_status()
    data = r.json()
    bins.extend(data["features"])
    print(f"{len(bins)} of {data['count']} bins")
    # the next page URL already has all the parameters, or is None on the last page
    url = data["next"]
    params = None

for feature in bins[:5]:
    properties = feature["properties"]
    for result in properties["cellConcentrationData"]:
        print(properties["sampleTime"], result["species"], result["cellConcentration"], "cells/L")
~~~
