---
title: "Get S-63 Permit"
weight: 2
menu:
  oem:
    parent: "portal_api_reference_charts"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/charts/getPermit" title="Get S-63 Permit" request=`GET https://<your-host>:9909/api/portal/v1/charts/getPermit?endUserId=3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "permitId": "01234567ABCDEF0123456789ABCDEF01",
    "userStoreId": null
}` %}}

Return an S-63 user permit. Pass `endUserId` to read that end user's permit. Omit it to read the account permit, the row whose `end_user_id` is null.

The permit is the identifier you provide to a chart distributor when requesting encrypted S-63 charts. The distributor uses the permit to encrypt charts so that they can only be decrypted by the matching user permit on this instance.

If a chart distributor has issued you a `.prm` file, upload it through [Upload Chart](/oem/portal-api-reference/charts/upload/) to install the permit on the account. A cell permit must match a user permit on the account.

<b>Authentication</b>

This endpoint requires a Bearer token in the `Authorization` header.

- **Authorization**: `Bearer <token>`. A valid Portal API session token or API token.

<b>Query Parameters</b>

- **endUserId** (Optional): UUID of an active end user on the account. Omit it for the account permit.

<b>Response Schema</b>

- `permitId`: The S-63 user permit string, or `null` when the account lookup has a store shortcode but no permit row.
- `userStoreId`: The account store shortcode when `endUserId` is omitted and a shortcode can be issued. `null` when `endUserId` is set.

The account lookup returns `200` when either `permitId` or `userStoreId` is present. An end-user lookup returns `200` only when that end user has a permit.

<b>Error Responses</b>

- **400 Bad Request**: `endUserId` is not a UUID, or that end user is not an active end user on the account.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **404 Not Found**: No permit was found, and the account lookup has no store shortcode.

{{% /apiEndpointCard %}}
