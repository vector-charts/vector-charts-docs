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
    { "latitude": 37.8199, "longitude": -122.4783 },
    { "latitude": 37.8077, "longitude": -122.475 }
  ],
  "options": {
    "filterOutputReferences": ["MSL", "HAE"],
    "outputUnit": "meters"
  }
}` response=`Status Code: 200 OK
Content-Type: application/json

{
  "results": [
    {
      "latitude": 37.8199,
      "longitude": -122.4783,
      "elevations": {
        "MSL": -82.4,
        "HAE": -114.6
      }
    }
  ]
}` %}}

Look up combined terrain and bathymetry elevation at one or more WGS84 coordinates.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Request Body</b>

- **coordinates** <span style="color:red;">(Required)</span>: Array of `{ latitude, longitude }` objects in WGS84 degrees.
- **options**: Optional settings object:
  - **filterOutputReferences**: Array of vertical references to include (e.g. `["MSL", "HAE"]`).
  - **outputUnit**: Output height unit (`"meters"` or `"feet"`).

{{% /apiEndpointCard %}}
