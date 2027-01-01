---
title: "Tides and Surface Currents"
menu:
  main:
    parent: "getting_started"
    weight: 6
---

Use **Surface Currents** (S-111) to see how fast the water moves and in which direction. Use **Tides** (S-104) to see the water level relative to a model’s vertical datum. Some models, including STOFS-2D, combine tide and storm surge.

## Explore a forecast in Map Viewer

1. In **Charts**, check which forecasts are enabled. The thumbnail and solo view outline each forecast’s coverage. Reload open maps after enabling or disabling a forecast.
2. Open **Surface Currents** or **Tides** in Map Viewer. Drag the timeline to a time or start playback to animate the forecast.
3. Open **Forecast settings** to change **Model**, **Time range** or **Display**. Leave the model on **Auto** to use available coverage, or choose a model to follow a single forecast. Currents can show particles, arrows or both. Tides can show icons, a contour line or both.
4. Click the water to see a time series at that location. In **Surface Currents**, pause playback to see the estimated drift path from that point. Press **Escape** to clear the selection.

Turn on **Show grid spacing** in map settings to see the distance between model samples. Zooming in does not increase the forecast’s resolution.

## Request a forecast from the API

Use an [API token](/api-reference/api-authentication/) for each request. Start with the map bounds and choose an hour returned by the server. The two APIs represent hours differently.

| Task | Surface currents | Tides |
| --- | --- | --- |
| Find available times and models | [`hours[i]`](/currents-api/hours/) | [`hours[i].hour`](/tides-api/hours/) |
| Check approximate coverage | [Current regions](/currents-api/coverage/) | [Tide regions](/tides-api/coverage/) |
| Plot a time series | [Speed and direction](/currents-api/series/) | [Height and trend](/tides-api/series/) |
| Draw a map | [Velocity raster](/currents-api/raster-tile/) and [arrows](/currents-api/vector-tile/) | [Height raster](/tides-api/raster-tile/) and [symbols](/tides-api/vector-tile/) |
| Animate a tile | [Current frames](/currents-api/pack/) | [Tide frames](/tides-api/pack/) |

For a ready-to-render style, request `GET /api/v1/styles/base.json` with one of these query strings. Replace the example timestamp with an available UTC hour.

- `?surfaceCurrentsView=true&surfaceCurrentTime=2026-06-01T12:00:00Z`
- `?waterLevelsView=true&waterLevelHour=2026-06-01T12:00:00Z`

If you select a model, pass the same `model` value when requesting the style, tiles and point series. To estimate movement from a point, request a [drift path](/currents-api/drift/) with a start and end time.

## Preview one forecast

To show a thumbnail with the coverage outline and the forecast hour closest to now, request `GET /api/v1/coverage/{regionId}/thumbnail.png`. Use a feed name for `regionId`.

| Forecast | Feed names |
| --- | --- |
| Surface currents | `noaa-s111`, `noaa-rtofs-alaska`, `hycom-espc-global` |
| Tides | `noaa-s104`, `noaa-stofs`, `noaa-stofs-global` |

For example, `GET /api/v1/coverage/noaa-s111/thumbnail.png?width=400&height=300` returns a PNG. Add `model` to limit the preview to one model in the feed. Width and height each accept 64 to 1,024 pixels.

For an interactive solo view, pass the numeric collection ID as `renderSoloCollectionId` to both the available hours and style requests. Add `renderSoloModel` to both requests to restrict the forecast and its outline to one model. Choose an hour from the filtered response for the style.
