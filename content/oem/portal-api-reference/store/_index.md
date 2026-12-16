---
title: "Chart Store"
weight: 6
menu:
  oem:
    parent: "portal_api_reference"
    identifier: "portal_api_reference_store"
---

The chart store lists chart products, serves the Store EULA, and subscribes or cancels renewal. The same paths exist on Vector Charts OEM and on Vector Charts Cloud at `https://cloud.vectorcharts.com`. Examples use the OEM host.

A chart product grants one or more license scopes. When `requiresEndUser` is true, checkout and cancel take `endUserIds`. Omit `endUserIds` to assign the product to the account zid. Creating an end user does not subscribe anyone.

Cloud and OEM differ on a few status codes. Each page states both.

See [Chart Store](/getting-started/chart-store/) for the dashboard flow, including resume, which is a second checkout.

## Authentication

A Portal API session token or an API token.

## Endpoints

- [List Chart Products](/oem/portal-api-reference/store/products/)
- [Get Store EULA](/oem/portal-api-reference/store/eula/)
- [Get Store EULA PDF](/oem/portal-api-reference/store/eula-document/)
- [Preview Checkout](/oem/portal-api-reference/store/checkout-preview/)
- [Checkout](/oem/portal-api-reference/store/checkout/)
- [Cancel Renewal](/oem/portal-api-reference/store/cancel/)
