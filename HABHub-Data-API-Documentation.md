The WHOI HABHub application data visualizations are based on data provided by a REST API. This data is also available for public download as long as the WHOI HABHub [https://github.com/WHOIGit/whoi-hab-hub] is cited as the data source.

## Data Format

All API geospatial data is returned in standard GEOJSON format [https://geojson.org]

## Data Sources

There are four different HAB data sources that are available from the API.

### Cell Concentrations (Fixed Locations)

This data source provides Cell Concentration data collected from IFCBs at fixed locations.

API Endpoint: https://habhub.whoi.edu/services/api/v1/ifcb-datasets/

Available filters:
* start_date (YYYY-MM-DD format) - ex: start_date=2020-12-01
* end_date (YYYY-MM-DD format) - ex: start_date=2023-12-31
* seasonal (true/false) - ex: seasonal=false
* exclude_month_range (true/false) - ex: exclude_month_range=false

