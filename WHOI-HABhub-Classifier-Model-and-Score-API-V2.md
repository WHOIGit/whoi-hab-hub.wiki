## Using the V2 API to get class scores from different classifier models

Classifer Scores Endpoint: https://habhub-api.whoi.edu/api/v2/ifcb-species-scores/

The endpoint returns one record per image per classifier model: the species the model classified the image as, and its score.

Example request with filters: https://habhub-api.whoi.edu/api/v2/ifcb-species-scores/?start_date=2023-06-01&end_date=2023-06-15&species=Alexandrium_catenella&model_id=HABLAB_20240110_Tripos2&score_gte=.9

Interactive documentation for all the HABhub API endpoints, where you can try out requests in the browser: https://habhub-api.whoi.edu/api/docs/

Available filters:
* start_date (YYYY-MM-DD format) - start date of the requested date range. Defaults to 1 year before the current date. ex: `start_date=2020-12-01`
* end_date (YYYY-MM-DD format) - end date of the requested date range, the whole day is included. Defaults to the current date. ex: `end_date=2023-12-31`
* seasonal (true/false) - if true, only return the same part of each year in the date range, from the `start_date` month and day to the `end_date` month and day. For example, `start_date=2020-06-01&end_date=2026-07-31&seasonal=true` returns only June-July data for the years 2020-2026. Seasons can span the new year, ex: November-February. Defaults to `false`
* exclude_month_range (true/false) - used with `seasonal=true`. Returns the rest of each year instead of the months between the start and end dates. For example, `start_date=2020-06-01&end_date=2026-07-31&seasonal=true&exclude_month_range=true` returns everything except June-July. Defaults to `false`
* species (string) - comma separated list of species IDs to find. ex: `species=Alexandrium_catenella,Margalefidinium`
* dataset_id (string) - comma separated list of dataset IDs to find. ex: `dataset_id=nauset,mvco`
* model_id (string) - comma separated list of classifier model IDs to find. ex: `model_id=HABLAB_20240110_Tripos2`
* score_gte (decimal) - classifiers score threshold to filter results that are greater than or equal to. ex: `score_gte=.9`

Geo filter - limit results to a given bounding box created by the SW and NE points of the box. Both points must be specified:
* bbox_sw (string) - comma separated longitude,latitude (GeoJSON order) for the SW point of the box. ex: `bbox_sw=-70.773926,41.508899`
* bbox_ne (string) - comma separated longitude,latitude (GeoJSON order) for the NE point of the box. ex: `bbox_ne=-69.697266,42.118917`

Boxes that cross the 180 degree meridian (ex: the Aleutian Islands) are supported, the west longitude is then greater than the east longitude. ex: `bbox_sw=170,50&bbox_ne=-170,58`

Map bookmark filter:
* bookmark (integer) - ID of a HABhub map bookmark. Applies the bookmark's date range, seasonal, species and map view filters. Any other filters in the request override the bookmark's. ex: `bookmark=12`

## Pagination

The API response is paginated with 1000 results per page by default. Use the `page_size` parameter to get up to 10000 results per page, larger pages are much faster for downloading lots of data. ex: `page_size=10000`

To get all the results for a query, follow the `links.next` URL in each response until it is `null`. Don't build the next page URLs yourself, the `search_after` value in the links marks the exact position in the results. An example of how to do this with Python is provided below.

Each response has:
* `links` - `next` and `previous` page URLs, `null` if there are no more pages
* `totalHits` - the total number of results for the query
* `page` - the current page number
* `pageSize` - the number of results per page
* `results` - the image score records. The record data is in `Source`: `binPid`, `imagePid`, `imageNumber`, `datasetId`, `sampleTime`, `point` (longitude, latitude), `mlAnalyzed`, `modelId`, `species` and `score`
* `bookmark` and `filters` - only for requests with a `bookmark`, the filters that were applied

Errors return an HTTP error status, ex: `400` for an invalid parameter and `502` if the database query failed.

Note: before December 2026, the pagination returned only the first 100 records of each IFCB bin and then skipped to the next bin. If you downloaded data with this endpoint before then, please download it again.

## Python code example

```
import requests

# set your filter parameters
# all parameters are optional, but unfiltered searches may return millions of results so use caution
start_date = "2023-06-01"
end_date = "2023-07-30"
species = "Alexandrium_catenella"
# dataset_id = ""
model_id = "HABLAB_20240110_Tripos2"
score_gte = ".9"
# bbox_sw = "longitude,latitude"
# bbox_ne = "longitude,latitude"


def fetch_paginated_results(api_url, params=None):
    """
    Fetch paginated results from an API and combine them into a single response.

    Args:
        api_url (str): The base URL of the API endpoint.
        params (dict, optional): Additional query parameters for the API request.

    Returns:
        list: A combined list of all results from all pages.
    """
    all_results = []

    while api_url:
        # Make the API request
        response = requests.get(api_url, params=params)

        # Raise an error if the request failed
        response.raise_for_status()

        # Parse the JSON response
        data = response.json()
        # Add the current page's results to the combined list
        all_results.extend(data["results"])
        print(f"Page {data['page']}: {len(all_results)} of {data['totalHits']} results")

        # The next page URL already has all the query parameters, or is None
        # when there are no more pages
        api_url = data["links"]["next"]
        params = None

    return all_results


# Example usage
if __name__ == "__main__":
    API_URL = "https://habhub-api.whoi.edu/api/v2/ifcb-species-scores/"
    PARAMS = {
        "start_date": start_date,
        "end_date": end_date,
        "species": species,
        # "dataset_id": dataset_id,
        "model_id": model_id,
        "score_gte": score_gte,
        # "bbox_sw": bbox_sw,
        # "bbox_ne": bbox_ne,
        # max results per page, larger pages download faster
        "page_size": 10000,
    }  # Adjust parameters as needed

    try:
        combined_results = fetch_paginated_results(API_URL, params=PARAMS)
        print(f"Fetched {len(combined_results)} items.")
    except requests.RequestException as e:
        print(f"An error occurred: {e}")

```
