---
title: "Get End User"
weight: 2
menu:
  oem:
    parent: "portal_api_reference_end_users"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/endUsers/{endUserId}" title="Get End User" request=`GET https://<your-host>:9909/api/portal/v1/endUsers/3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "label": "Harbor Pilot",
    "firstSeenAt": "2026-12-16T00:00:00.000Z",
    "token": "k7R2nQ8mV4pL0sYc3wHj6tB9uE1aZx5NfDg",
    "lastUsedAt": null,
    "restrictions": null,
    "externalId": null,
    "metadata": {
        "mmsi": null,
        "ihoNumber": null,
        "locationType": null
    },
    "subscriptions": []
}` %}}

Return one active end user on the signed-in account. The shape matches one entry from [List End Users](/oem/portal-api-reference/end-users/list/).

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
