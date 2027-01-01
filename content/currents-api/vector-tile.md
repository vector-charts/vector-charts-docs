---
title: "Vector Tile"
weight: 6
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_vector_tile"
    weight: 6
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/tiles/s111-v1/{z}/{x}/{y}.mvt" title="Vector Tile" request=`GET https://api.vectorcharts.com/api/v2/tiles/s111-v1/8/40/98.mvt?hour=2026-06-01T12:00:00Z&noCoverage=true
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/vnd.mapbox-vector-tile

... binary vector tile ...` %}}

Returns a vector tile for S-111 surface currents. Use Web Mercator XYZ coordinates at zoom levels 0 through 16. Replace `.mvt` with `.mlt` for MapLibre Tile format. The default tile includes current arrows in `currents` and the requested hour and coverage status in `current_coverage`.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **hour** is required. Use a UTC hour from [Available Hours](/currents-api/hours/) in `YYYY-MM-DDTHH:00:00Z` format. A current tile can use the nearest hour within three hours of the requested time. The earlier hour wins a tie.
- **model** limits results to one name from [Available Hours](/currents-api/hours/). Omit it for automatic selection.
- **renderSoloDatasetId** restricts the tile to one dataset accessible to your token.
- Set `noCoverage=true` to add a `no_coverage` line layer with `hatch` and `outline` features where data is missing. Use `noCoverage=only` to omit the current arrows and samples.
- Set `portrayal=cells` to request grid cells for the selected hour.

{{% /apiEndpointCard %}}
