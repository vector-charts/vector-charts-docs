---
title: "Polyline Lookup"
weight: 3
menu:
  main:
    parent: "elevation_api"
    identifier: "elevation_api_lookup_polylines"
    weight: 3
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/v2/elevation/lookup/polylines" title="Polyline Lookup" request=`POST https://api.vectorcharts.com/api/v2/elevation/lookup/polylines
Authorization: Bearer <token>
Content-Type: application/json

{
  "polylines": [
    {
      "coordinates": [
        { "latitude": 37.82, "longitude": -122.48 },
        { "latitude": 37.82, "longitude": -122.47 }
      ],
      "totalSamples": 2
    }
  ],
  "options": {
    "filterOutputReferences": [
      "MSL"
    ],
    "outputUnit": "meters"
  }
}` response=`Status Code: 200 OK
Content-Type: application/json

{
  "metadata": {
    "unit": "meters"
  },
  "data": [
    {
      "locations": [
        { "latitude": 37.82, "longitude": -122.48 },
        { "latitude": 37.82, "longitude": -122.47 }
      ],
      "elevations": [
        {
          "reference": "MSL",
          "values": [
            -82.4,
            -68.7
          ]
        }
      ],
      "failures": []
    }
  ]
}` %}}

Samples elevation along each polyline to build a terrain or seafloor profile.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Request Body</b>

- **polylines** is a required array of up to 1,000 paths. Each path needs at least two WGS84 points in `coordinates`. Set `totalSamples` on each path to choose the number of samples (default 10). Each request supports up to 10,000 input coordinates and 100,000 requested samples in total.
- **options.filterOutputReferences** selects mean sea level (`MSL`), height above the ellipsoid (`HAE`), or both.
- **options.outputUnit** selects `meters` or `feet`.
- **options.tileZoom** sets the source tile zoom from 0 to 30.

<b>Reading the response</b>

`data` contains one result for each input shape in order. For each result, pair `locations[i]` with `values[i]` for each reference in `elevations`. Check `failures` for missing values. A null value indicates an unavailable elevation.

{{% /apiEndpointCard %}}
