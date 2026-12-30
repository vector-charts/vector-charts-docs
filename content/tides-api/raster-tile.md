---
title: "Tides Tile"
weight: 1
menu:
  main:
    parent: "tides_api"
    identifier: "tides_api_raster_tile"
    weight: 1
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/tiles/s104-raster-v1/{z}/{x}/{y}.png" title="Tides Tile" request=`GET https://api.vectorcharts.com/api/v2/tiles/s104-raster-v1/8/40/98.png?portrayal=height&hour=2026-06-01T12:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: image/png

... binary PNG image ...` %}}

Returns an S-104 water level raster PNG tile for a single UTC hour.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Path Parameters</b>

- **z** <span style="color:red;">(Required)</span>: Zoom level of the tile.
- **x** <span style="color:red;">(Required)</span>: X coordinate of the tile.
- **y** <span style="color:red;">(Required)</span>: Y coordinate of the tile.

<b>Query Parameters</b>

- **hour** <span style="color:red;">(Required)</span>: UTC hour bucket in `YYYY-MM-DDTHH:00:00Z` format.
- **portrayal**: Pixel encoding mode:
  - `height`: Raw millimeter-precision water height in meters.
  - `resolution`: Local grid spacing in meters (`256 * R + G`, saturating at `65535`).
  - Omit for a color-mapped preview image.
- **model**: Optional forecast model name (from the Available Hours endpoint).

<b>Decoding (`portrayal=height`)</b><br/><br/>

Decode water height in meters from each pixel's RGB channels with (alpha `0` indicates no coverage):

<pre class="light">
const heightMeters = (100 * (R - G) + B) / 1000;
</pre>

{{% /apiEndpointCard %}}
