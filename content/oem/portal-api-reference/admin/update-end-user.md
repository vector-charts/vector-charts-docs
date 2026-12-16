---
title: "Update Account End User"
weight: 19
menu:
  oem:
    parent: "portal_api_reference_admin"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-warning\">PATCH</div>"
---

{{% apiEndpointCard method="PATCH" path="/api/portal/v1/admin/accounts/{accountId}/endUsers/{endUserId}" title="Update Account End User" request=`PATCH https://<your-host>:9909/api/portal/v1/admin/accounts/42/endUsers/3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71
Authorization: Bearer <token>
Content-Type: application/json

{
    "label": "Harbor Pilot"
}` response=`Status Code: 200 OK
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "label": "Harbor Pilot",
    "restrictions": null,
    "externalId": null,
    "metadata": {
        "mmsi": null,
        "ihoNumber": null,
        "locationType": null
    }
}` %}}

Update label, restrictions, metadata, or externalId. Same rules as [Update End User](/oem/portal-api-reference/end-users/update/).

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. A tile API token or an end-user token is `403 Forbidden`.
- **accountId**: Positive integer. `400` if it is not. `404` if no account has that id. `403` if the caller is not an administrator and `accountId` is not their account.

The response body matches the account route linked below.

{{% /apiEndpointCard %}}
