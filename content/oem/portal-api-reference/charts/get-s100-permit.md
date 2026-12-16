---
title: "Get S-100 Permit"
weight: 3
menu:
  oem:
    parent: "portal_api_reference_charts"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/charts/getS100Permit" title="Get S-100 Permit" request=`GET https://<your-host>:9909/api/portal/v1/charts/getS100Permit?endUserId=3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "permitId": "01234567ABCDEF0123456789ABCDEF01"
}` %}}

Return an S-100 user permit. Pass `endUserId` to read that end user's permit. Omit it to read the account permit, the row whose `end_user_id` is null. The response does not include `userStoreId`.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A valid Portal API session token or API token.

<b>Query Parameters</b>

- **endUserId** (Optional): UUID of an active end user on the account.

<b>Error Responses</b>

- **400 Bad Request**: `endUserId` is not a UUID, or that end user is not an active end user on the account.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **404 Not Found**: No S-100 user permit was found.

{{% /apiEndpointCard %}}
