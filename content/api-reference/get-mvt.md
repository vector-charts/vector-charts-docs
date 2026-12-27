---
title: "Get Vector Style"
weight: 2
menu:
  main:
    parent: "api_reference"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/v1/styles/base.json" title="Get Vector Style" request=`GET https://api.vectorcharts.com/api/v1/styles/base.json?theme=day&depthLimit=10
Authorization: Bearer <token>` response=`... style json document ...` %}}
Returns the vector style JSON for use in Mapbox and other map renderers which support vector rendering.

This URL should be used as the base style.

<b>Authentication</b>

This endpoint accepts a Bearer token in the `Authorization` header or a `token` query parameter. See [Authentication](/api-reference/api-authentication/) for details.

<b>Query Parameters</b>

- **styleId**: Identifier for a custom style.
- **styleName**: Identifier for a custom style (Finds the style by name)
- **theme**: Color palette. One of `day`, `dusk`, `night`, `modern-light`, or `modern-dark`. Defaults to `day`. The `modern-light` and `modern-dark` themes use a modern color palette, enable the safety contour by default, fade deep soundings, draw symbolized boundaries, and scale rock icons to `0.75`.
- **renderer**: Target map renderer. One of `mapbox` or `maplibre`. Defaults to `mapbox`. Set `renderer=maplibre` for MapLibre GL JS and MapLibre Native compatibility.
- **depthLimit**: Sets the safety contour value in meters.
- **depthUnits**: Sets the units for depth soundings: `meters`, `feet`, or `fathoms` are valid.
- **showEncBoundaries**: Show an outline of the S-57 ENC chart cells. Defaults to `false`.
- **showMaritimeBoundaries** (Optional): Display non-ENC maritime administrative boundaries. One of `false` (hidden), `lines` (boundary lines and labels), or `full` (lines, labels, and area fills). Defaults to `false`.
- **showPlaceNames**: Show names of landmarks & built-up areas. Defaults to `true`.
- **showOverscale**: Show an indication when the map is zoomed in too far. Defaults to `true`.
- **showNoData**: Show an indication where there is no ENC data. Defaults to `true`.
- **showSatellite**: Render a satellite imagery basemap underneath the chart. Defaults to `false`.
- **maskLandAreas**: When `showSatellite` is enabled, removes the basemap's flat land fill so satellite imagery shows through on land outside charted coverage. Defaults to `false`.
- **satelliteTileUrl**: Raster tile URL template to use for the satellite basemap instead of the built-in imagery source, e.g. from Mapbox or another provider. Must be a URL-encoded string containing `{z}`, `{x}`, and `{y}` placeholders. Only used when `showSatellite` is `true`.
- **roundOffSoundings**: Round soundings to the nearest (localized) whole number. Defaults to `false`.
- **showLightSectors**: Toggle the visibility of lighthouse sector visualization. Defaults to `true`.
- **showUserReports**: Include crowdsourced [user report](/crowdsourced/) markers on the chart. Defaults to `false`.
- **glyphs**: Override the glyphs (fonts) for the style with another URL. Must be a URL-encoded string.
- **font**: Override the font used for soundings and other textual elements.

<b>Example Usage</b><br/><br/>
in Mapbox GL JS:

<pre class="light">
const map = new mapboxgl.Map({
    ...
    style: "https://api.vectorcharts.com/api/v1/styles/base.json?token=&lt;token&gt;&theme=day&depthLimit=10"
});
</pre>

{{% /apiEndpointCard %}}
