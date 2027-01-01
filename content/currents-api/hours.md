---
title: "Available Hours"
weight: 1
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_hours"
    weight: 1
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/surface-currents/hours" title="Available Hours" request=`GET https://api.vectorcharts.com/api/v2/surface-currents/hours?bbox=-123,37,-122,38
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "hours": [
    "2026-06-01T12:00:00Z",
    "2026-06-01T13:00:00Z"
  ],
  "models": [
    "sfbofs"
  ],
  "start": "2026-06-01T12:00:00Z",
  "end": "2026-06-01T13:00:00Z",
  "count": 2
}` %}}

Lists UTC hours and models for S-111 surface currents available to your token. Use an entry from `hours` directly as the tile’s `hour`. When no hours match, `count` is zero and `start` and `end` are null.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **bbox** limits the search to datasets intersecting `west,south,east,north` in WGS84 degrees. You can also pass `west`, `south`, `east` and `north` separately. Split a viewport that crosses the date line into two requests.
- **model** filters the hours by model name, ignoring case. The `models` list still includes all models in the area. Omit the filter or use `Auto` for automatic selection.

Use the [forecast guide](/forecasts/) to choose between tiles and a [point time series](/currents-api/series/). The example dates are illustrative. Use the hours returned by your server.

{{% /apiEndpointCard %}}
