---
title: "Raster Tile"
weight: 5
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_raster_tile"
    weight: 5
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/tiles/s111-raster-v1/{z}/{x}/{y}.png" title="Raster Tile" request=`GET https://api.vectorcharts.com/api/v2/tiles/s111-raster-v1/8/40/98.png?portrayal=uv12&hour=2026-06-01T12:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: image/png

... binary PNG image ...` %}}

Returns a 256 × 256 PNG for S-111 surface currents. Use Web Mercator XYZ coordinates at zoom levels 0 through 16. Read the original 8-bit RGBA channels. Skip pixels with zero alpha, which indicate missing coverage.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **hour** is required. Use a UTC hour from [Available Hours](/currents-api/hours/) in `YYYY-MM-DDTHH:00:00Z` format. A current tile can use the nearest hour within three hours of the requested time. The earlier hour wins a tie.
- **model** limits results to one name from [Available Hours](/currents-api/hours/). Omit it for automatic selection.
- **renderSoloDatasetId** restricts the tile to one dataset accessible to your token.
- **portrayal** selects the pixel encoding. Omit it for 8-bit east and north velocity in the red and green channels. Decode each channel as `(channel / 255 * 2 - 1) * 13` knots. Use `field` for a speed map or `rgba` for a preview.

<b>Decoding `portrayal=uv12`</b>

Each component has 12 bits of precision and a range of −13 to 13 knots. Red and green hold the high bits. Blue holds the low four bits of each component.

<pre class="light">
const eastKn = (((R &lt;&lt; 4) | (B &gt;&gt; 4)) - 2048) * 13 / 2047;
const northKn = (((G &lt;&lt; 4) | (B &amp; 15)) - 2048) * 13 / 2047;
</pre>

<b>Grid spacing</b>

Use `portrayal=resolution` to get the local grid spacing in meters. Compute `256 * R + G`. Zero means the spacing is unknown. Values above 65,535 meters are capped at 65,535.

{{% /apiEndpointCard %}}
