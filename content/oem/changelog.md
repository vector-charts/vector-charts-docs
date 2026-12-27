---
title: "Vector Charts OEM Changelog"
menu:
  oem:
    title: "Changelog"
    parent: "resources"
    weight: 1
---

_History of latest OEM releases._

## Version 1.0.0

Style and layer updates for the vector chart style.

- Replaced `s57_soundg` (`s57_soundg_0`, `s57_soundg_1`) with `rt_soundg_symbol` (`rt_soundg_c2`, `rt_soundg_b1`, `rt_soundg_font_bar`, `rt_soundg_font_main`).
- Added `theme=modern-light` and `theme=modern-dark`.
- Re-enabled `UWTROC` (underwater rocks) on the `day`, `dusk`, and `night` themes.
- Fixed `DISMAR` distance mark labels omitting `"km"` when `HUNITS` is missing, and mapped `HUNITS` `1`/`2` to `m`/`ft`.
- Improved night sounding readability (`SNDG1`/`SNDG2` contrast against night water).
- Added MapLibre Native compatibility for `rt_restrn_line` and `rt_newobj_line_dash` when `renderer=maplibre` is set, by splitting data-driven `line-dasharray` into constant dash arrays.

## Version 0.7.0
_Released August 17th, 2026_

- x86_64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.7.0-36d7149-x86_64`
- aarch64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.7.0-36d7149-aarch64`

Australia and New Zealand charts are now available in the Vector Charts store.

- Added the Vector Charts store to the Charts page for subscribing to licensed chart regions, including Australia and New Zealand coverage: the full Australian ENC dataset, with Papua New Guinea, Solomon Islands, and New Zealand coverage, sourced from the Australian Hydrographic Office
- Added a Licenses view on the Charts page to see the status of your data permits

## Version 0.6.7
_Released August 14th, 2026_

- x86_64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.6.7-1aa5e37-x86_64`
- aarch64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.6.7-1aa5e37-aarch64`

Major performance improvements to tile rendering.

- Significantly improved tile renderer performance, including faster tile API response times
- Simplified chart rendering at low zoom levels for clearer, more efficient map views
- Improved S-63 permit renewal when updating permit files
- Improved reliability of S-63 chart updates when re-uploading cells

## Version 0.5.5
_Released July 7th, 2026_

- x86_64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.5.5-7581d02-x86_64`
- aarch64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.5.5-7581d02-aarch64`

Improvements to OEM licensing, bugfixes to chart cache, UI tweaks.

- Improved OEM license validation to better persist across Docker container restarts
- Fixed bug where deleting overlapping S-63 cells could leave outdated tiles in cache
- Improved the display of some jobs in the Admin dashboard

## Version 0.5.3
_Released June 12th, 2026_

- x86_64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.5.3-5907a55-x86_64`
- aarch64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.5.3-5907a55-aarch64`

Improvements to S-63 encrypted chart features and admin functionality.

- Improved support for S-63 exchange sets from SevenCs/ChartWorld
- Added internal development flags to support S-63 debugging
- Added admin page to edit accounts/users globally for an OEM instance

## Version 0.5.0
_Released June 2nd, 2026_

- x86_64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.5.0-924f2b3-x86_64`
- aarch64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.5.0-924f2b388-aarch64`

Various bugfixes and improvements to the OEM server.

- Exposed more [Administration APIs](/oem/portal-api-reference/admin/) for use in multitenant deployments: Create tokens for accounts, list tokens for accounts.
- Fixed encoding format of S-63 User Permit strings
- Updated license management to use more secure public/private key encryption
- Added ability to activate licenses while offline
- Added ability to remove a license from a server


## Version 0.4.1
_Released May 31st, 2026_

- x86_64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.4.1-ead25fb-x86_64`
- aarch64 artifact: `402590802363.dkr.ecr.us-east-2.amazonaws.com/vector-charts-oem:0.4.1-ead25fb6-aarch64`

This is the first public beta release of the Vector Charts OEM server. This release includes improved license management, an Administration API for multi-tenancy in the OEM server, and more.