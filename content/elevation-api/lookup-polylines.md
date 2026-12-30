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
        { "latitude": 37.8199, "longitude": -122.4783 },
        { "latitude": 37.8077, "longitude": -122.475 }
      ],
      "totalSamples": 25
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
        "latitude": 37.8199,
        "longitude": -122.4783,
        "elevations": {
          "MSL": -82.4,
          "HAE": -114.6
        }
      }
    ]
  ]
}` %}}

Sample combined terrain and bathymetry elevation along one or more polylines.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Request Body</b>

- **polylines** <span style="color:red;">(Required)</span>: Array of polyline objects, each containing:
  - **coordinates** <span style="color:red;">(Required)</span>: At least 2 `{ latitude, longitude }` vertices in WGS84 degrees.
  - **totalSamples** <span style="color:red;">(Required)</span>: Number of evenly spaced samples along the polyline.
- **options**: Optional settings object:
  - **filterOutputReferences**: Array of vertical references to include (e.g. `["MSL", "HAE"]`).
  - **outputUnit**: Output height unit (`"meters"` or `"feet"`).

{{% /apiEndpointCard %}}
