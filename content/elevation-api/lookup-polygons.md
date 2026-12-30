---
title: "Polygon Lookup"
weight: 4
menu:
  main:
    parent: "elevation_api"
    identifier: "elevation_api_lookup_polygons"
    weight: 4
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/v2/elevation/lookup/polygons" title="Polygon Lookup" request=`POST https://api.vectorcharts.com/api/v2/elevation/lookup/polygons
Authorization: Bearer <token>
Content-Type: application/json

{
  "polygons": [
    {
      "coordinates": [
        { "latitude": 37.82, "longitude": -122.48 },
        { "latitude": 37.82, "longitude": -122.47 },
        { "latitude": 37.81, "longitude": -122.47 },
        { "latitude": 37.81, "longitude": -122.48 }
      ],
      "xSamples": 10,
      "ySamples": 10
    }
  ],
  "options": {
    "filterOutputReferences": ["MSL", "HAE"],
    "outputUnit": "meters"
  }
}` response=`Status Code: 200 OK
Content-Type: application/json

{
  "results": [
    [
      {
        "latitude": 37.82,
        "longitude": -122.48,
        "elevations": {
          "MSL": -41.2,
          "HAE": -73.4
        }
      }
    ]
  ]
}` %}}

Sample combined terrain and bathymetry elevation on a grid over one or more polygons.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Request Body</b>

- **polygons** <span style="color:red;">(Required)</span>: Array of polygon objects, each containing:
  - **coordinates** <span style="color:red;">(Required)</span>: At least 3 `{ latitude, longitude }` ring vertices in WGS84 degrees.
  - **xSamples** <span style="color:red;">(Required)</span>: Number of samples along the longitude axis.
  - **ySamples** <span style="color:red;">(Required)</span>: Number of samples along the latitude axis.
- **options**: Optional settings object:
  - **filterOutputReferences**: Array of vertical references to include (e.g. `["MSL", "HAE"]`).
  - **outputUnit**: Output height unit (`"meters"` or `"feet"`).

{{% /apiEndpointCard %}}
