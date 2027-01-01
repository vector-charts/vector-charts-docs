---
title: "Point Lookup"
weight: 2
menu:
  main:
    parent: "elevation_api"
    identifier: "elevation_api_lookup_points"
    weight: 2
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/v2/elevation/lookup/points" title="Point Lookup" request=`POST https://api.vectorcharts.com/api/v2/elevation/lookup/points
Authorization: Bearer <token>
Content-Type: application/json

{
  "coordinates": [
    { "latitude": 37.82, "longitude": -122.48 },
    { "latitude": 37.82, "longitude": -122.47 }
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
  "data": {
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
}` %}}

Returns terrain and seafloor elevations at the supplied WGS84 coordinates.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Request Body</b>

- **coordinates** is a required array of 1 to 10,000 WGS84 points. Supply `latitude` and `longitude` in degrees for each point.
- **options.filterOutputReferences** selects mean sea level (`MSL`), height above the ellipsoid (`HAE`), or both.
- **options.outputUnit** selects `meters` or `feet`.
- **options.tileZoom** sets the source tile zoom from 0 to 30.

<b>Reading the response</b>

In `data`, pair `locations[i]` with `values[i]` for each reference in `elevations`. Check `failures` for missing values. A null value indicates an unavailable elevation.

{{% /apiEndpointCard %}}
