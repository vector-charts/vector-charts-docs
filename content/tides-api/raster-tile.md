---
title: "Raster Tile"
weight: 5
menu:
  main:
    parent: "tides_api"
    identifier: "tides_api_raster_tile"
    weight: 5
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/tiles/s104-raster-v1/{z}/{x}/{y}.png" title="Raster Tile" request=`GET https://api.vectorcharts.com/api/v2/tiles/s104-raster-v1/8/40/98.png?portrayal=height&hour=2026-06-01T12:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: image/png

... binary PNG image ...` %}}

Returns a 256 × 256 PNG for S-104 water levels. Use Web Mercator XYZ coordinates at zoom levels 0 through 16. Read the original 8-bit RGBA channels. Skip pixels with zero alpha, which indicate missing coverage.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **hour** is required. Use a UTC hour from [Available Hours](/tides-api/hours/) in `YYYY-MM-DDTHH:00:00Z` format. Water level tiles require an exact hour match.
- **model** limits results to one name from [Available Hours](/tides-api/hours/). Omit it for automatic selection.
- **renderSoloDatasetId** restricts the tile to one dataset accessible to your token.
- **portrayal** defaults to a color preview. Use `height` for numeric water levels.

<b>Decoding `portrayal=height`</b>

Heights are relative to the product’s vertical datum. Values are rounded to millimeters and limited to −25.500 through 25.599 meters.

<pre class="light">
const heightM = (100 * (R - G) + B) / 1000;
</pre>

<b>Grid spacing</b>

Use `portrayal=resolution` to get the local grid spacing in meters. Compute `256 * R + G`. Zero means the spacing is unknown. Values above 65,535 meters are capped at 65,535.

{{% /apiEndpointCard %}}
