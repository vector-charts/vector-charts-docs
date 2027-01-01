---
title: "Elevation DEM"
weight: 1
menu:
  main:
    parent: "elevation_api"
    identifier: "elevation_api_unified_dem"
    weight: 1
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/tiles/elevation-unified-v1/{z}/{x}/{y}.png" title="Elevation DEM" request=`GET https://api.vectorcharts.com/api/v2/tiles/elevation-unified-v1/12/1205/1539.png
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: image/png

... binary PNG image ...` %}}

Returns a 256×256 elevation tile in [Mapbox Terrain-RGB](https://docs.mapbox.com/data/tilesets/reference/mapbox-terrain-rgb-v1/) encoding. Values are meters relative to mean sea level (MSL) and cover both land and sea, combining basemap terrain with chart bathymetry where available.

From zoom 10, enabled S-102 bathymetry takes priority over the basemap where available.

For WebP, request `GET /api/v2/tiles/elevation-unified-v1/{z}/{x}/{y}.webp`

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Path Parameters</b>

- **z** <span style="color:red;">(Required)</span>: Zoom level of the tile.
- **x** <span style="color:red;">(Required)</span>: X coordinate of the tile.
- **y** <span style="color:red;">(Required)</span>: Y coordinate of the tile.

<b>Decoding</b><br/><br/>

Decode elevation in meters from the red, green and blue channels of each pixel.

<pre class="light">
const heightM = -10000 + (R * 65536 + G * 256 + B) * 0.1;
</pre>

{{% /apiEndpointCard %}}
