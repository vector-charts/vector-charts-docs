---
title: "Create End User"
weight: 3
menu:
  oem:
    parent: "portal_api_reference_end_users"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/portal/v1/endUsers" title="Create End User" request=`POST https://<your-host>:9909/api/portal/v1/endUsers
Authorization: Bearer <token>
Content-Type: application/json

{
    "label": "Harbor Pilot",
    "externalId": "vessel-14",
    "metadata": {
        "mmsi": "123456789",
        "locationType": "offshore"
    }
}` response=`Status Code: 201 Created
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "label": "Harbor Pilot",
    "token": "k7R2nQ8mV4pL0sYc3wHj6tB9uE1aZx5NfDg",
    "restrictions": null,
    "externalId": "vessel-14",
    "metadata": {
        "mmsi": "123456789",
        "ihoNumber": null,
        "locationType": "offshore"
    }
}` %}}

Create an end user on the signed-in account. The server assigns `endUserId` and, unless `createToken` is `false`, a bearer token. Creating an end user does not bill the account and does not subscribe it to a chart product. A new S-63 user permit and a new S-100 user permit are queued for the end user.

<b>Authentication</b>

This endpoint requires a Bearer token in the `Authorization` header.

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. Any account role is accepted. A tile API token or an end-user token is rejected.

<b>Request Body</b>

- **label** (Required): Display name, 1 to 256 characters after trimming.
- **restrictions** (Optional): `{ "hosts": ["example.com"] }`, or `null`. Ignored when `createToken` is `false`.
- **metadata** (Optional): Object with optional `mmsi`, `ihoNumber`, and `locationType`. `locationType` is `onshore` or `offshore`. Unknown keys are rejected. Strings are at most 64 characters.
- **externalId** (Optional): String of at most 256 characters, or `null`.
- **createToken** (Optional): Boolean. Defaults to `true`. `false` creates the end user with `token` and `restrictions` set to `null`.

<b>Error Responses</b>

- **400 Bad Request**: `label` is missing or invalid, `createToken` is not a boolean, `restrictions` is not a hosts object, `metadata` does not match the vessel fields, or `externalId` is not a string of at most 256 characters.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **403 Forbidden**: The caller used a tile API token or an end-user token.
- **409 Conflict**: The instance cannot store end users yet. The message is `Feature not supported`.

{{% /apiEndpointCard %}}
