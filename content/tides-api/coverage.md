---
title: "Coverage"
weight: 2
menu:
  main:
    parent: "tides_api"
    identifier: "tides_api_coverage"
    weight: 2
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/s104/coverage" title="Coverage" request=`GET https://api.vectorcharts.com/api/v2/s104/coverage?model=sfbofs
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
  "toleranceHours": 0
}` %}}

Finds the regions where S-104 water levels may be available at a given time. Compare the time with each region’s `hours` using the response’s `toleranceHours`. Water level tiles require an exact hour match.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **model** limits results to one name from [Available Hours](/tides-api/hours/). Omit it for automatic selection.

<b>Reading a region</b>

- `bounds` gives the west, south, east and north limits in degrees.
- `cells` lists one-degree cells containing water. For a location inside the bounds, look for `floor(lat + 90) * 360 + floor(lon + 180)`. If the list is empty, use the bounds alone.

A region can include dry land. Check the [point time series](/tides-api/series/) for measurements near a specific location.

{{% /apiEndpointCard %}}
