The WHOI HABHub application data visualizations are based on data provided by a REST API. This data is also available for public download as long as the WHOI HABHub [https://github.com/WHOIGit/whoi-hab-hub] is cited as the data source.

## Data Format

All API geospatial data is returned in standard GEOJSON format - https://geojson.org

## Data Sources

There are four different HAB data sources that are available from the API.

### Cell Concentrations (Fixed Locations)

This data source provides Cell Concentration data collected from IFCBs at fixed locations.

API Endpoint: https://habhub.whoi.edu/services/api/v1/ifcb-datasets/

Example request with date filters: https://habhub.whoi.edu/services/api/v1/ifcb-datasets/?start_date=2018-09-01&end_date=2023-09-01

Available filters:
* start_date (YYYY-MM-DD format) - start date of the requested date range. Defaults to 5 years before the current date. ex: `start_date=2020-12-01`
* end_date (YYYY-MM-DD format) - end date of the requested date range. Defaults to the current date. ex: `end_date=2023-12-31`
* seasonal (true/false) - if true, API will return yearly chunks of seasonal data based on the `start_date` month and the `end_date` month. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true` would return only the summer months of June-August for the years from 1989-2011. Defaults to `false`
* exclude_month_range (true/false) - Used in conjunction with the `seasonal` filter. If `seasonal` filter is `true`, setting `exclude_month_range=true` will return yearly chunks of data that exclude the selected start and end months. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true&exclude_month_range=true` would return all yearly data except for the summer months of June-August for the years from 1989-2011. Defaults to `false`

