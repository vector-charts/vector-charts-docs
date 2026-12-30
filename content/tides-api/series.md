---
title: "Point Lookup"
weight: 2
menu:
  main:
    parent: "tides_api"
    identifier: "tides_api_series"
    weight: 2
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/s104/series" title="Point Lookup" request=`GET https://api.vectorcharts.com/api/v2/s104/series?lat=37.8199&lon=-122.4783&start=2026-06-01T12:00:00Z&end=2026-06-02T12:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "products": [
    {
      "model": "stofs",
      "verticalDatum": "LMSL",
      "samples": [
        {
          "time": "2026-06-01T12:00:00Z",
          "heightM": 0.42,
          "trend": "rising",
          "uncertaintyM": null,
          "lat": 37.8198,
          "lon": -122.4781
        }
      ]
    }
  ]
}` %}}

Returns native S-104 water level height (`heightM`, meters relative to each product's `verticalDatum`) over time near a WGS84 position.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Query Parameters</b>

- **lat** <span style="color:red;">(Required)</span>: Latitude in WGS84 degrees (`-90` to `90`).
- **lon** <span style="color:red;">(Required)</span>: Longitude in WGS84 degrees (`-180` to `180`).
- **start**: Optional UTC ISO-8601 start timestamp.
- **end**: Optional UTC ISO-8601 end timestamp.
- **radiusKm**: Optional search radius in kilometers (`0.001` to `25`). Defaults to `5` km locally and `25` km on coarse global grids.
- **model**: Optional forecast model name filter.

{{% /apiEndpointCard %}}
