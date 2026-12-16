---
title: "Account End User Activity"
weight: 21
menu:
  oem:
    parent: "portal_api_reference_admin"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/admin/accounts/{accountId}/endUsers/activity" title="Account End User Activity" request=`GET https://<your-host>:9909/api/portal/v1/admin/accounts/42/endUsers/activity?duration=7
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
[
    [1736899200],
    [0]
]` %}}

Active end users per UTC day for the account. Same query and response as [End User Activity](/oem/portal-api-reference/end-users/activity/). `duration` is required, from 1 to 366.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. A tile API token or an end-user token is `403 Forbidden`.
- **accountId**: Positive integer. `400` if it is not. `404` if no account has that id. `403` if the caller is not an administrator and `accountId` is not their account.

The response body matches the account route linked below.

{{% /apiEndpointCard %}}
