---
title: "Point Time Series"
weight: 3
menu:
  main:
    parent: "tides_api"
    identifier: "tides_api_series"
    weight: 3
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/s104/series" title="Point Time Series" request=`GET https://api.vectorcharts.com/api/v2/s104/series?lon=-122.4783&lat=37.8199&start=2026-06-01T12:00:00Z&end=2026-06-01T12:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "lon": -122.4783,
  "lat": 37.8199,
  "radiusKm": 5,
  "products": [
    {
      "datasetId": 42,
      "chartName": "San Francisco Bay",
      "model": "sfbofs",
      "cycle": "2026-06-01T06:00:00Z",
      "verticalDatum": "MLLW",
      "samples": [
        {
          "time": "2026-06-01T12:00:00.000Z",
          "measurement": {
            "lon": -122.4781,
            "lat": 37.8198,
            "distanceKm": 0.021,
            "heightM": 1.27,
            "trend": 2,
            "uncertaintyM": null
          }
        }
      ]
    }
  ]
}` %}}

Returns the nearest valid measurement for each native sample time, grouped by product. Use this endpoint to plot S-104 water levels at a location, including samples between hourly tiles.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **lon** and **lat** are required WGS84 coordinates in degrees. Longitude ranges from −180 to 180 and latitude from −90 to 90.
- **start** and **end** are optional inclusive UTC timestamps. Include seconds and a trailing `Z`. Set both to the same instant to request a single sample time.
- **radiusKm** sets the search radius from 0.001 to 25 km. The default is 5 km for regional products and 25 km for global products.
- **model** limits results to one name from [Available Hours](/tides-api/hours/). Omit it for automatic selection.

<b>Reading the samples</b>

Each sample’s `measurement` includes the source coordinates and distance from the requested point. The source can change between samples. `heightM` is the water level in meters relative to the product’s `verticalDatum`. Check the datum before comparing products. It can be null. `trend` is 0 for unknown, 1 for falling, 2 for rising and 3 for steady. `uncertaintyM` is null when unavailable.

An empty `products` array means no product matched. A null `measurement` marks a gap in an otherwise available series. A sample’s `cycle` overrides the product’s forecast cycle when present.

Requests exceeding 512 samples per product, 128 products or 16,384 samples in total return HTTP 400. Narrow the time range or select a model and retry.

{{% /apiEndpointCard %}}
