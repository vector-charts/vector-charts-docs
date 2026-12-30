---
title: "Available Hours"
weight: 3
menu:
  main:
    parent: "tides_api"
    identifier: "tides_api_hours"
    weight: 3
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/s104/hours" title="Available Hours" request=`GET https://api.vectorcharts.com/api/v2/s104/hours?bbox=-123,37,-122,38
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "hourFormat": "YYYY-MM-DDTHH:00:00Z",
  "models": ["stofs"],
  "hours": [
    { "hour": "2026-06-01T12:00:00Z", "datasetCount": 1 }
  ]
}` %}}

Lists the UTC hour buckets and forecast models with live S-104 water level data.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Query Parameters</b>

- **bbox**: Optional geographic bounding box as `west,south,east,north` in WGS84 degrees.
- **model**: Optional forecast model name filter.

{{% /apiEndpointCard %}}
