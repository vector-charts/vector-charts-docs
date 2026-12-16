---
title: "Account End Users By Day"
weight: 22
menu:
  oem:
    parent: "portal_api_reference_admin"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/admin/accounts/{accountId}/endUsers/byDay" title="Account End Users By Day" request=`GET https://<your-host>:9909/api/portal/v1/admin/accounts/42/endUsers/byDay?day=2026-12-16
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "day": "2026-12-16",
    "endUsers": []
}` %}}

End users active on one UTC day. Same response as [End Users By Day](/oem/portal-api-reference/end-users/by-day/). `day` is required as `YYYY-MM-DD`.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. A tile API token or an end-user token is `403 Forbidden`.
- **accountId**: Positive integer. `400` if it is not. `404` if no account has that id. `403` if the caller is not an administrator and `accountId` is not their account.

The response body matches the account route linked below.

{{% /apiEndpointCard %}}
