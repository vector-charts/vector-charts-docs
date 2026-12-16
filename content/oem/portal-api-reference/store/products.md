---
title: "List Chart Products"
weight: 1
menu:
  oem:
    parent: "portal_api_reference_store"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/store/products" title="List Chart Products" request=`GET https://<your-host>:9909/api/portal/v1/store/products
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "products": [],
    "offline": false
}` %}}

List chart products for the signed-in account.

On OEM the body is `products` and `offline`. `offline` is true when the license server could not be reached and a cached catalog or local entitlements were used. Each product includes `code`, `displayName`, `description`, `source`, `coverage`, `price`, `enabled`, `hasAccess`, `willRenew`, `packageReady`, `scopes`, `expiresAt`, `requiresEndUser`, `assignedEndUserIds`, and `assignments`. An assignment has `endUserId`, `paidThrough`, `status`, and `renews`. `503` is returned when the instance has no license identity.

On Vector Charts Cloud the body is `billable` and `products`. `billable` is true for an enterprise price tier, and true when a payment method is on file. If the payment-method check itself fails, `billable` stays true. `500` is returned when the account has no global id. `404` and `400` and `409` from the license server are passed through. Any other license-server failure is `502` with message `Chart store is currently unavailable`.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A valid Portal API session token or API token.

{{% /apiEndpointCard %}}
