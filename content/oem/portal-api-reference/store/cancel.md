---
title: "Cancel Renewal"
weight: 6
menu:
  oem:
    parent: "portal_api_reference_store"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/portal/v1/store/cancel" title="Cancel Renewal" request=`POST https://<your-host>:9909/api/portal/v1/store/cancel
Authorization: Bearer <token>
Content-Type: application/json

{
    "productCode": "example-enc",
    "endUserIds": ["3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71"]
}` response=`Status Code: 202 Accepted
Response Body:
{
    "message": "OK"
}` %}}

Stop renewal of a chart product. Access remains until `paidThrough`. `endUserIds` is required when the product requires an end user. Those ids must belong to the account; a removed end user is still accepted. Omit `endUserIds` to cancel the account subscription.

On OEM the success status is `202` and the body is `{ "message": "OK" }`. On Vector Charts Cloud the success status is `200` and the body is `{ "canceled": true }`.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A valid Portal API session token or API token.

<b>Error Responses</b>

- **400 Bad Request**: `productCode` is missing, or `endUserIds` is required and missing, empty, or not UUIDs of end users on the account.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **404 Not Found**: Unknown product, or no active subscription for that product. On Cloud the license server's 404 is returned as `Product not found` in both cases.
- **409 Conflict**: On OEM, the account has no zid.
- **500 Internal Server Error**: On Cloud, the account has no global id.
- **502 Bad Gateway**: On Cloud, the chart store could not be reached.
- **503 Service Unavailable**: On OEM, the instance license identity is not available.

{{% /apiEndpointCard %}}
