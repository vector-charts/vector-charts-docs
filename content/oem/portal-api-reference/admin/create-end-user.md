---
title: "Create Account End User"
weight: 16
menu:
  oem:
    parent: "portal_api_reference_admin"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/portal/v1/admin/accounts/{accountId}/endUsers" title="Create Account End User" request=`POST https://<your-host>:9909/api/portal/v1/admin/accounts/42/endUsers
Authorization: Bearer <token>
Content-Type: application/json

{
    "label": "Harbor Pilot"
}` response=`Status Code: 201 Created
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "label": "Harbor Pilot",
    "token": "k7R2nQ8mV4pL0sYc3wHj6tB9uE1aZx5NfDg",
    "restrictions": null,
    "externalId": null,
    "metadata": {
        "mmsi": null,
        "ihoNumber": null,
        "locationType": null
    }
}` %}}

Create an end user on the account. The body and `201` response match [Create End User](/oem/portal-api-reference/end-users/create/). `label` is required.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. A tile API token or an end-user token is `403 Forbidden`.
- **accountId**: Positive integer. `400` if it is not. `404` if no account has that id. `403` if the caller is not an administrator and `accountId` is not their account.

The response body matches the account route linked below.

{{% /apiEndpointCard %}}
