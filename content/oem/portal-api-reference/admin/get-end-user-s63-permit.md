---
title: "Get Account End User S-63 Permit"
weight: 23
menu:
  oem:
    parent: "portal_api_reference_admin"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/admin/accounts/{accountId}/endUsers/{endUserId}/s63Permit" title="Get Account End User S-63 Permit" request=`GET https://<your-host>:9909/api/portal/v1/admin/accounts/42/endUsers/3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71/s63Permit
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "permitId": "01234567ABCDEF0123456789ABCDEF01"
}` %}}

Return the S-63 user permit stored for one active end user. This route does not return `userStoreId`. The account-scoped equivalent is [Get S-63 Permit](/oem/portal-api-reference/charts/get-permit/) with `endUserId`.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. A tile API token or an end-user token is `403 Forbidden`.
- **accountId**: Positive integer. `400` if it is not. `404` if no account has that id. `403` if the caller is not an administrator and `accountId` is not their account.

<b>Error Responses</b>

- **400 Bad Request**: `endUserId` is not a UUID, or that end user is not active on the account.
- **404 Not Found**: No S-63 user permit row exists for that end user.
- **409 Conflict**: End users are not available on this instance yet.

{{% /apiEndpointCard %}}
