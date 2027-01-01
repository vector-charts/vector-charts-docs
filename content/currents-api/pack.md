---
title: "Playback Pack"
weight: 7
menu:
  main:
    parent: "currents_api"
    identifier: "currents_api_pack"
    weight: 7
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v2/tiles/s111-pack-v1/{z}/{x}/{y}" title="Playback Pack" request=`GET https://api.vectorcharts.com/api/v2/tiles/s111-pack-v1/8/40/98?frames=2026-06-01T12:00:00Z,2026-06-01T13:00:00Z
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/octet-stream

... binary VHPK data ...` %}}

Fetches multiple hours of S-111 surface currents for one tile in a single request. Use Web Mercator XYZ coordinates at zoom levels 0 through 16.

<b>Authentication</b>

Use a Bearer token in the `Authorization` header or pass the `token` query parameter. See [Authentication](/api-reference/api-authentication/).

<b>Query Parameters</b>

- **frames** requests version 2. Supply 1 to 12 comma-separated UTC hours from [Available Hours](/currents-api/hours/) in strictly increasing order. Each frame includes vector data and retains its place even when coverage is missing.
- **start** and **end** select an inclusive time range for version 1, which contains rasters for up to 24 available hours. Combining either parameter with `frames` returns HTTP 400.
- **renderSoloDatasetId** restricts the pack to one dataset accessible to your token.
- **model** limits results to one name from [Available Hours](/currents-api/hours/). Omit it for automatic selection.
- **noCoverage** set to `only` omits arrows and samples from the playback vector tiles.

<b>Reading the binary response</b>

1. Read the four ASCII bytes `VHPK`, a version byte, a product byte (`1` for S-111 surface currents) and a 16-bit frame count. All multibyte integers are unsigned and little-endian.
2. For each frame, read a one-byte length followed by that many UTF-8 bytes for the hour.
3. Read two fields, each prefixed with its length in bytes as a 32-bit integer. The first PNG contains velocity (8-bit in version 1, `uv12` in version 2). The second contains the speed field. See [Raster Tile](/currents-api/raster-tile/) for decoding.
4. In version 2, read a third length-prefixed field containing the [vector tile](/currents-api/vector-tile/) in MVT format.

{{% /apiEndpointCard %}}
