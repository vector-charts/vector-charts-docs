---
title: "List Account End Users"
weight: 14
menu:
  oem:
    parent: "portal_api_reference_admin"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/admin/accounts/{accountId}/endUsers" title="List Account End Users" request=`GET https://<your-host>:9909/api/portal/v1/admin/accounts/42/endUsers
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "endUsers": []
}` %}}

List active end users on an account. Same response as [List End Users](/oem/portal-api-reference/end-users/list/).

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. A tile API token or an end-user token is `403 Forbidden`.
- **accountId**: Positive integer. `400` if it is not. `404` if no account has that id. `403` if the caller is not an administrator and `accountId` is not their account.

The response body matches the account route linked below.

{{% /apiEndpointCard %}}
