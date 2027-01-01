---
title: "Available Hours"
weight: 1
menu:
  main:
    parent: "tides_api"
    identifier: "tides_api_hours"
    weight: 1
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/s104/hours" title="Available Hours" request=`GET https://api.vectorcharts.com/api/v2/s104/hours?bbox=-123,37,-122,38
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "hourFormat": "YYYY-MM-DDTHH:00:00Z",
  "hours": [
    {
      "hour": "2026-06-01T12:00:00Z",
      "datasetCount": 1
    },
    {
      "hour": "2026-06-01T13:00:00Z",
      "datasetCount": 1
    }
  ],
  "models": [
    "sfbofs"
  ]
}` %}}

Lists UTC hours and models for S-104 water levels available to your token. Pass `hours[i].hour` to the tile endpoint. Each `datasetCount` counts the datasets available for that hour.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **bbox** limits the search to datasets intersecting `west,south,east,north` in WGS84 degrees. You can also pass `west`, `south`, `east` and `north` separately. Split a viewport that crosses the date line into two requests.
- **model** filters the hours by model name, ignoring case. The `models` list still includes all models in the area. Omit the filter or use `Auto` for automatic selection.

Use the [forecast guide](/forecasts/) to choose between tiles and a [point time series](/tides-api/series/). The example dates are illustrative. Use the hours returned by your server.

{{% /apiEndpointCard %}}
