---
title: "Drift Estimate"
weight: 4
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_drift"
    weight: 4
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/surface-currents/drift" title="Drift Estimate" request=`GET https://api.vectorcharts.com/api/v2/surface-currents/drift?lon=-122.4783&lat=37.8199&start=2026-06-01T12:00:00Z&end=2026-06-01T12:15:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "reason": "complete",
  "points": [
    {
      "lon": -122.4783,
      "lat": 37.8199,
      "time": "2026-06-01T12:00:00.000Z",
      "currentModel": "sfbofs",
      "estimatedRadiusM": 0,
      "heightM": null,
      "tideModel": null,
      "verticalDatum": null
    },
    {
      "lon": -122.4876,
      "lat": 37.8178,
      "time": "2026-06-01T12:15:00.000Z",
      "currentModel": "sfbofs",
      "estimatedRadiusM": 108.3,
      "heightM": null,
      "tideModel": null,
      "verticalDatum": null
    }
  ],
  "uncertainty": {
    "baseKnots": 0.05,
    "speedFraction": 0.1,
    "correlationHours": 6
  }
}` %}}

Estimates how a passive object moves with surface currents in steps of up to 15 minutes. The estimate omits wind and wave drift. Water levels provide context along the path and do not affect motion.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **lon** and **lat** are the required starting position in WGS84 degrees. Longitude ranges from −180 to 180 and latitude from −85.05112878 to 85.05112878.
- **start** and **end** are required UTC timestamps. The end must follow the start by at most 120 hours.
- **model** limits results to one name from [Available Hours](/currents-api/hours/). Omit it for automatic selection.
- **tideModel** optionally selects a [water level model](/tides-api/hours/) for the heights along the path.

<b>Reading the path</b>

Check `reason` before drawing the track. Only `complete` reaches the requested end time. The path can stop at `land`, run out of current data (`no-current`) or leave the map (`outside-map`). The points array may be empty.

`estimatedRadiusM` is a rough estimate of accumulated position error using the returned `uncertainty` parameters. Water height, tide model and vertical datum can be null even when the track is complete.

{{% /apiEndpointCard %}}
