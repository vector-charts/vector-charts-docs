---
title: "Available Hours"
weight: 4
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_hours"
    weight: 4
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/surface-currents/hours" title="Available Hours" request=`GET https://api.vectorcharts.com/api/v2/surface-currents/hours?bbox=-123,37,-122,38
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "hourFormat": "YYYY-MM-DDTHH:00:00Z",
  "models": ["sfbofs", "hycom"],
  "hours": [
    { "hour": "2026-06-01T12:00:00Z", "datasetCount": 2 }
  ]
}` %}}

Lists the UTC hour buckets and forecast models with live S-111 surface current data.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Query Parameters</b>

- **bbox**: Optional geographic bounding box as `west,south,east,north` in WGS84 degrees.
- **model**: Optional forecast model name filter.

{{% /apiEndpointCard %}}
