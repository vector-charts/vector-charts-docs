---
title: "List End Users"
weight: 1
menu:
  oem:
    parent: "portal_api_reference_end_users"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/endUsers" title="List End Users" request=`GET https://<your-host>:9909/api/portal/v1/endUsers
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "endUsers": [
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
        }
    ]
}` %}}

List active end users on the signed-in account. Removed end users are omitted. The token is included. On Vector Charts Cloud, send this request to `https://cloud.vectorcharts.com/api/portal/v1/endUsers`.

<b>Authentication</b>

This endpoint requires a Bearer token in the `Authorization` header.

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. Any account role is accepted. A tile API token or an end-user token is rejected.

<b>Response Schema</b>

`endUsers` is the array described in [End Users](/oem/portal-api-reference/end-users/).

<b>Error Responses</b>

- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **403 Forbidden**: The caller used a tile API token or an end-user token.
- **409 Conflict**: The instance cannot store end users yet. The message is `Feature not supported`.

{{% /apiEndpointCard %}}
