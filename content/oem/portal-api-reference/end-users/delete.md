---
title: "Remove End User"
weight: 5
menu:
  oem:
    parent: "portal_api_reference_end_users"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-warning\">DELETE</div>"
---

{{% apiEndpointCard method="DELETE" path="/api/portal/v1/endUsers/{endUserId}" title="Remove End User" request=`DELETE https://<your-host>:9909/api/portal/v1/endUsers/3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "removed": true
}` %}}

Remove an end user. For each chart product on that end user with `renews` true, renewal is canceled first. The end user's `api_tokens` rows are deleted, its `productSubscriptions` entries are dropped from the local entitlements cache, and `removed_at` is set. The end user row is kept. Tile requests that still send the deleted token fail on the next request.

If a renewal cannot be canceled, the end user is not removed.

<b>Authentication</b>

This endpoint requires a Bearer token in the `Authorization` header.

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. Any account role is accepted. A tile API token or an end-user token is rejected.

<b>Path Parameters</b>

- **endUserId**: UUID of the end user.

<b>Error Responses</b>

- **400 Bad Request**: `endUserId` is not a UUID.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **403 Forbidden**: The caller used a tile API token or an end-user token.
- **409 Conflict**: The instance cannot store end users yet. The message is `Feature not supported`.
- **404 Not Found**: No end user with that id is on the account.
- **409 Conflict**: The account has no zid, so a renewing chart product could not be canceled. The end user was not removed. This is distinct from `Feature not supported`.
- **502 Bad Gateway**: A chart product renewal could not be canceled. The end user was not removed.

{{% /apiEndpointCard %}}
