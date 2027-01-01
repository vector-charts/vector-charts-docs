---
title: "Coverage"
weight: 2
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_coverage"
    weight: 2
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/surface-currents/coverage" title="Coverage" request=`GET https://api.vectorcharts.com/api/v2/surface-currents/coverage?model=sfbofs
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/json

{
  "regions": [
    {
      "model": "sfbofs",
      "hours": [
        "2026-06-01T12:00:00Z",
        "2026-06-01T13:00:00Z"
      ],
      "bounds": [
        -122.6,
        37.7,
        -122.3,
        37.9
      ],
      "cells": [
        45777
      ]
    }
  ],
  "toleranceHours": 3
}` %}}

Finds the regions where S-111 surface currents may be available at a given time. Compare the time with each region’s `hours` using the response’s `toleranceHours`. A current tile can use the nearest hour within three hours of the requested time. The earlier hour wins a tie.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **model** limits results to one name from [Available Hours](/currents-api/hours/). Omit it for automatic selection.

<b>Reading a region</b>

- `bounds` gives the west, south, east and north limits in degrees.
- `cells` lists one-degree cells containing water. For a location inside the bounds, look for `floor(lat + 90) * 360 + floor(lon + 180)`. If the list is empty, use the bounds alone.

A region can include dry land. Check the [point time series](/currents-api/series/) for measurements near a specific location.

{{% /apiEndpointCard %}}
