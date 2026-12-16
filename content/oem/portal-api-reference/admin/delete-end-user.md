---
title: "Remove Account End User"
weight: 20
menu:
  oem:
    parent: "portal_api_reference_admin"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-warning\">DELETE</div>"
---

{{% apiEndpointCard method="DELETE" path="/api/portal/v1/admin/accounts/{accountId}/endUsers/{endUserId}" title="Remove Account End User" request=`DELETE https://<your-host>:9909/api/portal/v1/admin/accounts/42/endUsers/3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "removed": true
}` %}}

Remove the end user. Same cancel-then-delete behavior as [Remove End User](/oem/portal-api-reference/end-users/delete/), including `409` when the account has no zid and `502` when a renewal cannot be canceled.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. A tile API token or an end-user token is `403 Forbidden`.
- **accountId**: Positive integer. `400` if it is not. `404` if no account has that id. `403` if the caller is not an administrator and `accountId` is not their account.

The response body matches the account route linked below.

{{% /apiEndpointCard %}}
