---
title: "Playback Pack"
weight: 7
menu:
  oem:
    parent: "tides_api"
    identifier: "oem_tides_api_pack"
    weight: 7
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/tiles/s104-pack-v1/{z}/{x}/{y}" title="Playback Pack" request=`GET https://<your-host>:9909/api/v2/tiles/s104-pack-v1/8/40/98?frames=2026-06-01T12:00:00Z,2026-06-01T13:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/octet-stream

... binary VHPK data ...` %}}

Fetches multiple hours of S-104 water levels for one tile in a single request. Use Web Mercator XYZ coordinates at zoom levels 0 through 16.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/oem/api-reference/).

<b>Query Parameters</b>

- **frames** requests version 2. Supply 1 to 12 comma-separated UTC hours from [Available Hours](/oem/tides-api/hours/) in strictly increasing order. Each frame includes vector data and retains its place even when coverage is missing.
- **start** and **end** select an inclusive time range for version 1, which contains rasters for up to 24 available hours. Combining either parameter with `frames` returns HTTP 400.
- **renderSoloDatasetId** restricts the pack to one dataset accessible to your token.
- **model** limits results to one name from [Available Hours](/oem/tides-api/hours/). Omit it for automatic selection.
- **portrayal** set to `height` replaces each color preview with a numeric height PNG.
- **symbols** set to `points` requests point heights in the playback vector tiles.

<b>Reading the binary response</b>

1. Read the four ASCII bytes `VHPK`, a version byte, a product byte (`2` for S-104 water levels) and a 16-bit frame count. All multibyte integers are unsigned and little-endian.
2. For each frame, read a one-byte length followed by that many UTF-8 bytes for the hour.
3. Read two fields, each prefixed with its length in bytes as a 32-bit integer. The first field has zero length. The second contains the preview or height PNG. See [Raster Tile](/oem/tides-api/raster-tile/) for decoding.
4. In version 2, read a third length-prefixed field containing the [vector tile](/oem/tides-api/vector-tile/) in MVT format.

{{% /apiEndpointCard %}}
