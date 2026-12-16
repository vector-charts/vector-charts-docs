---
title: "Checkout"
weight: 5
menu:
  oem:
    parent: "portal_api_reference_store"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/portal/v1/store/checkout" title="Checkout" request=`POST https://<your-host>:9909/api/portal/v1/store/checkout
Authorization: Bearer <token>
Content-Type: application/json

{
    "productCode": "example-enc",
    "endUserIds": ["3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71"],
    "prorationDate": 1736942400,
    "eulaVersion": "2026-12-16"
}` response=`Status Code: 202 Accepted
Response Body:
{
    "message": "OK"
}` %}}

Subscribe the account to a chart product. `eulaVersion` is required and must be the current Store EULA version. The license server records that acceptance. Any other version is rejected. Resume renewal uses this same route after a new [preview](/oem/portal-api-reference/store/checkout-preview/).

On OEM the success status is `202` and the body is `{ "message": "OK" }`. On Vector Charts Cloud the success status is `200` and the body is `{ "message": "OK" }`.

`endUserIds` is required when the product requires an end user. Omit it to subscribe the account zid. `prorationDate` is optional; when present it must be a positive integer of unix seconds, taken from the preview.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A valid Portal API session token or API token.

<b>Error Responses</b>

- **400 Bad Request**: `productCode` is missing, `eulaVersion` is missing or not the current version, `prorationDate` is not a positive integer, or `endUserIds` is required and missing or names an end user that is not active.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **404 Not Found**: Unknown product.
- **409 Conflict**: On OEM, the account has no zid. The license server also returns `409` when the purchase cannot be added to a signup subscription.
- **500 Internal Server Error**: On Cloud, the account has no global id.
- **502 Bad Gateway**: On Cloud, the chart store could not be reached.
- **503 Service Unavailable**: On OEM, the instance license identity is not available.

{{% /apiEndpointCard %}}
