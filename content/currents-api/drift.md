---
title: "Drift Prediction"
weight: 3
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_drift"
    weight: 3
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/surface-currents/drift" title="Drift Prediction" request=`GET https://api.vectorcharts.com/api/v2/surface-currents/drift?lat=37.8199&lon=-122.4783&start=2026-06-01T12:00:00Z&end=2026-06-02T12:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "status": "complete",
  "points": [
    {
      "time": "2026-06-01T12:00:00Z",
      "lat": 37.8199,
      "lon": -122.4783,
      "speedKn": 1.84,
      "directionDeg": 254.2
    }
  ]
}` %}}

Estimates passive drift from a WGS84 position using modeled S-111 surface currents for up to 5 days (`120` hours). Windage and wave drift are not included.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Query Parameters</b>

- **lat** <span style="color:red;">(Required)</span>: Starting latitude in WGS84 degrees.
- **lon** <span style="color:red;">(Required)</span>: Starting longitude in WGS84 degrees.
- **start** <span style="color:red;">(Required)</span>: UTC ISO-8601 start timestamp.
- **end** <span style="color:red;">(Required)</span>: UTC ISO-8601 end timestamp (after `start`, at most 120 hours ahead).
- **model**: Optional S-111 forecast model name.
- **tideModel**: Optional S-104 model name for attaching water height along the path.

{{% /apiEndpointCard %}}
