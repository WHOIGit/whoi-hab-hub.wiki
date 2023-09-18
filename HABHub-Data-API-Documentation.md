The WHOI HABHub application data visualizations are based on data provided by a REST API. This data is also available for public download as long as the WHOI HABHub [https://github.com/WHOIGit/whoi-hab-hub] is cited as the data source.

## Data Format

All API geospatial data is returned in standard GEOJSON format - https://geojson.org

## Data Sources

There are four different HAB data sources that are available from the API.

### Cell Concentration and Biovolume Data (Fixed Locations)

This data source provides Cell Concentration data collected from IFCBs at fixed locations. The All Locations endpoint only returns aggregated Max/Mean data for each location. To view the full time-series data for each location, you need to use the Location Detail endpoint to view a specific location by its numeric `id` (ex: 1)

All Locations Endpoint: https://habhub.whoi.edu/services/api/v1/ifcb-datasets/

Example request with date filters: https://habhub.whoi.edu/services/api/v1/ifcb-datasets/?start_date=2023-09-01&end_date=2023-09-30

Location Detail Endpoint: [https://habhub.whoi.edu/services/api/v1/ifcb-datasets/[location_id_number]]

Example request with date filters: https://habhub.whoi.edu/services/api/v1/ifcb-datasets/2/?start_date=2023-09-01&end_date=2023-09-30

Available filters:
* start_date (YYYY-MM-DD format) - start date of the requested date range. Defaults to 1 year before the current date. ex: `start_date=2020-12-01`
* end_date (YYYY-MM-DD format) - end date of the requested date range. Defaults to the current date. ex: `end_date=2023-12-31`
* seasonal (true/false) - if true, API will return yearly chunks of seasonal data based on the `start_date` month and the `end_date` month. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true` would return only the summer months of June-August for the years from 1989-2011. Defaults to `false`
* exclude_month_range (true/false) - Used in conjunction with the `seasonal` filter. If `seasonal` filter is `true`, setting `exclude_month_range=true` will return yearly chunks of data that exclude the selected start and end months. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true&exclude_month_range=true` would return all yearly data except for the summer months of June-August for the years from 1989-2011. Defaults to `false`

### Cell Concentrations and Biovolume Data (Spatial Grid)

This data source provides Cell Concentration data collected from IFCBs at all locations (including both fixed and cruise-based datasets) that is then collected and binned into a geospatial grid that covers the HABHub's full geographic range.

Endpoint: https://habhub.whoi.edu/services/api/v1/ifcb-spatial-grid/

Example request with date filters: https://habhub.whoi.edu/services/api/v1/ifcb-spatial-grid/?start_date=2023-09-01&end_date=2023-09-30&grid_level=0.5

Available filters:
* start_date (YYYY-MM-DD format) - start date of the requested date range. Defaults to 1 year before the current date. ex: `start_date=2020-12-01`
* end_date (YYYY-MM-DD format) - end date of the requested date range. Defaults to the current date. ex: `end_date=2023-12-31`
* grid_level (decimal format) - changes the size of the geospatial grid. A smaller number means the data is binned into a smaller grid, larger number means larger grid squares. ex: `grid_level=0.5`
* seasonal (true/false) - if true, API will return yearly chunks of seasonal data based on the `start_date` month and the `end_date` month. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true` would return only the summer months of June-August for the years from 1989-2011. Defaults to `false`
* exclude_month_range (true/false) - Used in conjunction with the `seasonal` filter. If `seasonal` filter is `true`, setting `exclude_month_range=true` will return yearly chunks of data that exclude the selected start and end months. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true&exclude_month_range=true` would return all yearly data except for the summer months of June-August for the years from 1989-2011. Defaults to `false`

### Shellfish Toxicity Data

This data source provides shellfish toxicity measurements for _Alexandrium catenella_/PSP collected at a number of fixed data stations from Maine to Massachusetts

Endpoint: https://habhub.whoi.edu/services/api/v1/stations/

Example request with date filters: https://habhub.whoi.edu/services/api/v1/stations/?start_date=2023-09-01&end_date=2023-09-30

Available filters:
* start_date (YYYY-MM-DD format) - start date of the requested date range. Defaults to 1 year before the current date. ex: `start_date=2020-12-01`
* end_date (YYYY-MM-DD format) - end date of the requested date range. Defaults to the current date. ex: `end_date=2023-12-31`
* seasonal (true/false) - if true, API will return yearly chunks of seasonal data based on the `start_date` month and the `end_date` month. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true` would return only the summer months of June-August for the years from 1989-2011. Defaults to `false`
* exclude_month_range (true/false) - Used in conjunction with the `seasonal` filter. If `seasonal` filter is `true`, setting `exclude_month_range=true` will return yearly chunks of data that exclude the selected start and end months. For example, a request of `start_date=1989-06-01&end_date=2011-08-31&seasonal=true&exclude_month_range=true` would return all yearly data except for the summer months of June-August for the years from 1989-2011. Defaults to `false`
