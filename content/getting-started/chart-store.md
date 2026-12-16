---
title: "Chart Store"
weight: 6
menu:
  main:
    title: "Chart Store"
    parent: "getting_started"
---

The chart store subscribes an account to a chart product. A product is a priced set of license scopes. A package is the chart data published for a scope. Some products require an end user: checkout then assigns the product to the licensees you select.

Open the store from the Charts page. The API is the [Chart Store](/oem/portal-api-reference/store/) Portal API. On Cloud the host is `https://cloud.vectorcharts.com`.

## Store EULA

Checkout requires the current Store EULA. There is one PDF for the store. The portal loads it from `GET /api/portal/v1/store/eula/document` and sends the version from the checkout preview as `eulaVersion`. A per-product View EULA link is not shown.

The license server records the acceptance when `eulaVersion` matches the published version. Any other version is rejected.

## Subscribe

Preview the charge with `POST /api/portal/v1/store/checkout/preview`, then subscribe with `POST /api/portal/v1/store/checkout`. Send `productCode`. When the product requires an end user, also send `endUserIds`, the UUIDs of active licensees.

Pass `prorationDate` from the preview so the charge matches the quote, and `eulaVersion` from the preview. On Cloud a successful checkout returns `200` and `{ "message": "OK" }`.

Amounts are in the currency's smallest unit. `prorationDate` is unix seconds. Charge windows use epoch milliseconds. A monthly preview includes `dueToday` for the partial month charged to a card, or `null` when that partial month is deferred. A yearly preview charges the year on `dueToday` for a card, and puts it on `nextBill` for an emailed invoice.

## Cancel and Resume

Cancel renewal with `POST /api/portal/v1/store/cancel` and the same `productCode`. Include `endUserIds` when the product requires an end user. On Cloud the response is `200` and `{ "canceled": true }`. Access continues until `paidThrough`.

Resume is another checkout for those end users. The chart store calls it **Resume renewal**. There is no separate resume route. The previous `eulaVersion` must still be the current Store EULA, so send the version from a new preview.
