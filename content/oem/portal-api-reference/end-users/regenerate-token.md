---
title: "Regenerate End User Token"
weight: 7
menu:
  oem:
    parent: "portal_api_reference_end_users"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/portal/v1/endUsers/{endUserId}/token" title="Regenerate End User Token" request=`POST https://<your-host>:9909/api/portal/v1/endUsers/3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71/token
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "token": "p9Lm4Qx2Va8Nc1Ws6Ht0Yb3Ke7Rf5UdJgZ"
}` %}}

Issue a new bearer token for an active end user. The previous token rows for that end user are deleted. Host restrictions on the newest previous token are copied onto the new token. The request body is empty.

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
- **404 Not Found**: No active end user with that id is on the account.

{{% /apiEndpointCard %}}
