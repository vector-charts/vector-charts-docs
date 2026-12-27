---
title: "Vector Charts Cloud Changelog"
menu:
  main:
    title: "Changelog"
    parent: "resources"
    weight: 1
---

_History of updates to the Vector Charts cloud service._

## December 2026

Vector Charts 1.0.0 style and layer updates.

- Replaced `s57_soundg` (`s57_soundg_0`, `s57_soundg_1`) with `rt_soundg_symbol` (`rt_soundg_c2`, `rt_soundg_b1`, `rt_soundg_font_bar`, `rt_soundg_font_main`).
- Added `theme=modern-light` and `theme=modern-dark`.
- Re-enabled `UWTROC` (underwater rocks) on the `day`, `dusk`, and `night` themes.
- Fixed `DISMAR` distance mark labels omitting `"km"` when `HUNITS` is missing, and mapped `HUNITS` `1`/`2` to `m`/`ft`.
- Improved night sounding readability (`SNDG1`/`SNDG2` contrast against night water).
- Added MapLibre Native compatibility for `rt_restrn_line` and `rt_newobj_line_dash` when `renderer=maplibre` is set, by splitting data-driven `line-dasharray` into constant dash arrays.

## October 2026

Tile performance improvements, new in-platform UI to view map coverage and data.

- Added a new map coverage viewer to the Vector Charts UI.
- Added a new test map viewer to the Vector Charts UI.
- Added an optional overlay layer for Maritime Boundaries
- Significant tile rendering performance improvements; in some places >5x faster.
- Improved color of red buoys and markers
- Fixed symbology for some buoy top marks
- Added data license & attribution information into the layers of vector tiles
- The datasets attributions endpoint (`GET /api/v1/datasets/attributions`) now requires an API token
- Improved cloud UI layout for small screens

## April 2026

Lighthouse light sectors and public chart updates.

- Lighthouse light sectors render on the map; toggle them in the style editor
- Public chart updates are now ingested once per week

## March 2026

Public chart updates and style customization.

- Customize sounding colors in the style editor
- Public chart updates appear automatically when new data is available

## February 2026

Added custom style editor and account settings.

- Customize chart appearance with your own colors, icon sizes, opacity, and imported styles (Business plan)
- Choose which email notifications you receive in account settings

## December 2025

More chart sources and style control.

- Added US inland waterway charts with expanded symbols and basemap detail
- Added API parameter to show or hide specific chart layers via the style API
- Updated getting-started guides in the portal

## November 2025

Pricing and Business plan APIs.

- Updated usage-based pricing.
- Query, GeoJSON, shoreline, and routing APIs available on the Business plan

## October 2025

Improved chart rendering, and metadata API.

- Added attributions endpoint for chart data sources
- More chart symbols and clearer icons, areas, and depth contours
- Portal UI: Added a Terms of Service agreement when signing in
- Portal UI: View pending invoices in the portal

## September 2025

Tweaks to chart rendering and billing.

- Render buoy marks and other symbols render more accurately on the map
- Increased API usage limits by plan

## August 2025

Added Business account APIs for raw data manipulation.

- Added GeoJSON query, elevation query, and general query API endpoints

## July 2025

Added Team / Business accounts, improvements to chart licensing.

- Share an account with your team; billing and usage are tracked at the account level
- View invoice history and monthly usage in the portal
- Added a feature request website
- Added internationalization/units: show depth labels in meters, feet, or fathoms
- Improved symbology of unsafe areas on the map
- Improved basemap coverage at lower zoom levels; map now covers the entire world
- Browse available charts in the portal

## April 2025

Added more granular API token security.

- Added feature to restrict API tokens to specific origins

## March 2025

Pricing and basemap.

- Updated the usage-based subscription pricing.
- Added symbology for Airports.

## February 2025

Improved rendering.

- Tweaked depth sounding font; soundings display more clearly
- Increased the maximum rendering of tiles to Z 14.
- Added overscale rendering to display tiles above Z 14.

## September 2024

Initial launch of Vector Charts Cloud!

- Added web portal: sign up, create API tokens, and track usage from the portal
- Added API server: Vector and raster chart tiles available via the API
- Initial release of documentation and setup guide
- Added a free tier to the API so you can try Vector Charts before subscribing
- Added a graph to track API usage in the portal UI
- Added warning when API usage is approaching your account's limit