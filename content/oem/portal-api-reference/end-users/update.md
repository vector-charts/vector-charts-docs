---
title: "Update End User"
weight: 4
menu:
  oem:
    parent: "portal_api_reference_end_users"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-warning\">PATCH</div>"
---

{{% apiEndpointCard method="PATCH" path="/api/portal/v1/endUsers/{endUserId}" title="Update End User" request=`PATCH https://<your-host>:9909/api/portal/v1/endUsers/3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71
Authorization: Bearer <token>
Content-Type: application/json

{
    "label": "Harbor Pilot",
    "restrictions": {
        "hosts": ["app.example.com"]
    }
}` response=`Status Code: 200 OK
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "label": "Harbor Pilot",
    "restrictions": {
        "hosts": ["app.example.com"]
    },
    "externalId": null,
    "metadata": {
        "mmsi": null,
        "ihoNumber": null,
        "locationType": null
    }
}` %}}

Update the label, host allow-list, vessel metadata, or external id of an active end user. `endUserId` does not change. Send at least one of `label`, `restrictions`, `metadata`, or `externalId`. Omitted fields stay as they are. `restrictions` is written onto the end user's token rows.

<b>Authentication</b>

This endpoint requires a Bearer token in the `Authorization` header.

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. Any account role is accepted. A tile API token or an end-user token is rejected.

<b>Path Parameters</b>

- **endUserId**: UUID of the end user.

<b>Request Body</b>

The fields use the same limits as [Create End User](/oem/portal-api-reference/end-users/create/).

<b>Error Responses</b>

- **400 Bad Request**: `endUserId` is not a UUID, no updatable field was sent, or a field is invalid.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **403 Forbidden**: The caller used a tile API token or an end-user token.
- **409 Conflict**: The instance cannot store end users yet. The message is `Feature not supported`.
- **404 Not Found**: No active end user with that id is on the account.

{{% /apiEndpointCard %}}
