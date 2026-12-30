---
title: "Currents Tile"
weight: 1
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_raster_tile"
    weight: 1
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/tiles/s111-raster-v1/{z}/{x}/{y}.png" title="Currents Tile" request=`GET https://api.vectorcharts.com/api/v2/tiles/s111-raster-v1/8/40/98.png?portrayal=uv12&hour=2026-06-01T12:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: image/png

... binary PNG image ...` %}}

Returns an S-111 surface current raster PNG tile for a single UTC hour.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Path Parameters</b>

- **z** <span style="color:red;">(Required)</span>: Zoom level of the tile.
- **x** <span style="color:red;">(Required)</span>: X coordinate of the tile.
- **y** <span style="color:red;">(Required)</span>: Y coordinate of the tile.

<b>Query Parameters</b>

- **hour** <span style="color:red;">(Required)</span>: UTC hour bucket in `YYYY-MM-DDTHH:00:00Z` format.
- **portrayal**: Pixel encoding mode:
  - `uv12`: Raw 12-bit signed east/north velocity in knots.
  - `field`: Color-mapped speed field.
  - `rgba`: Preview image.
  - `resolution`: Local grid spacing in meters (`256 * R + G`, saturating at `65535`).
- **model**: Optional forecast model name (from the Available Hours endpoint).

<b>Decoding (`portrayal=uv12`)</b><br/><br/>

`R` and `G` store the high 8 bits of east (`u`) and north (`v`) velocity, and `B` stores their residual 4-bit nibbles (high nibble = east, low nibble = north). Alpha `0` indicates no coverage.

<pre class="light">
const uCode = (R &lt;&lt; 4) | (B &gt;&gt; 4);
const vCode = (G &lt;&lt; 4) | (B &amp; 0x0f);
const uKnots = ((uCode - 2048) * 13) / 2047;
const vKnots = ((vCode - 2048) * 13) / 2047;
</pre>

{{% /apiEndpointCard %}}
