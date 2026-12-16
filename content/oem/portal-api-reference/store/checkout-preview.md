---
title: "Preview Checkout"
weight: 4
menu:
  oem:
    parent: "portal_api_reference_store"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/portal/v1/store/checkout/preview" title="Preview Checkout" request=`POST https://<your-host>:9909/api/portal/v1/store/checkout/preview
Authorization: Bearer <token>
Content-Type: application/json

{
    "productCode": "example-enc",
    "endUserIds": ["3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71"]
}` response=`Status Code: 200 OK
Response Body:
{
    "currency": "usd",
    "prorationDate": 1736942400,
    "dueToday": null,
    "nextBill": {
        "date": 1739520000000,
        "charges": []
    },
    "interval": "month",
    "quantity": 1,
    "unitAmount": 12000,
    "eulaVersion": "2026-12-16"
}` %}}

Quote a subscription without charging. The portal adds `eulaVersion`, the current Store EULA version, onto the license-server preview.

`prorationDate` is unix seconds. `dueToday` and each charge use `start`, `end`, and `amount`. `start` and `end` are epoch milliseconds. `amount` and `unitAmount` are in the smallest unit of `currency`. A monthly quote sets `dueToday` to the partial month for a card customer, or `null` when that partial month is invoiced later. A yearly quote uses `interval` `year` and also returns `amount` and `perEndUser`.

Send `endUserIds` when the product requires an end user. Each id must be an active end user on the account. Omit `endUserIds` to quote the account itself. A quote that adds nobody returns `409`.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A valid Portal API session token or API token.

<b>Request Body</b>

- **productCode** (Required): Chart product code.
- **endUserIds** (Conditional): Array of UUIDs. Required when the product has `requiresEndUser`. Must not be empty. Duplicates are collapsed.

<b>Error Responses</b>

- **400 Bad Request**: `productCode` is missing, `endUserIds` is required and missing, or an id is not an active end user on the account.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **404 Not Found**: The license server does not know the product. On Cloud this message is `Product not found`.
- **409 Conflict**: On OEM, the account has no zid. On either host, the account is already subscribed for every requested end user, or it has no signup subscription to add the product to.
- **500 Internal Server Error**: On Cloud, the account has no global id.
- **502 Bad Gateway**: On Cloud, the chart store could not be reached.
- **503 Service Unavailable**: On OEM, the instance license identity is not available.

{{% /apiEndpointCard %}}
