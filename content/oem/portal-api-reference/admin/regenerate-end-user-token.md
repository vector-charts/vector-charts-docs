---
title: "Regenerate Account End User Token"
weight: 18
menu:
  oem:
    parent: "portal_api_reference_admin"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-primary\">POST</div>"
---

{{% apiEndpointCard method="POST" path="/api/portal/v1/admin/accounts/{accountId}/endUsers/{endUserId}/token" title="Regenerate Account End User Token" request=`POST https://<your-host>:9909/api/portal/v1/admin/accounts/42/endUsers/3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71/token
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
    "token": "p9Lm4Qx2Va8Nc1Ws6Ht0Yb3Ke7Rf5UdJgZ"
}` %}}

Issue a new token and delete the previous ones. Same behavior as [Regenerate End User Token](/oem/portal-api-reference/end-users/regenerate-token/). The body is empty.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. A tile API token or an end-user token is `403 Forbidden`.
- **accountId**: Positive integer. `400` if it is not. `404` if no account has that id. `403` if the caller is not an administrator and `accountId` is not their account.

The response body matches the account route linked below.

{{% /apiEndpointCard %}}
