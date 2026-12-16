---
title: "End User Activity"
weight: 8
menu:
  oem:
    parent: "portal_api_reference_end_users"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/endUsers/activity" title="End User Activity" request=`GET https://<your-host>:9909/api/portal/v1/endUsers/activity?duration=7
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
[
    [1736899200, 1736985600],
    [2, 0]
]` %}}

Count distinct active end users whose tokens made at least one request on each UTC day. The Usage page charts this series as **Active Licensees by Day**.

The response is two parallel arrays. The first is the unix-second timestamp of the start of each UTC day, from `duration - 1` days ago through today. The second is the count for that day. Days with no requests are `0`. If the instance has no activity table, every count is `0`.

<b>Authentication</b>

This endpoint requires a Bearer token in the `Authorization` header.

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. Any account role is accepted. A tile API token or an end-user token is rejected.

<b>Query Parameters</b>

- **duration** (Required): Number of days, from 1 to 366, including today.

<b>Error Responses</b>

- **400 Bad Request**: `duration` is missing or is not an integer from 1 to 366.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **403 Forbidden**: The caller used a tile API token or an end-user token.
- **404 Not Found**: The caller's account was not found.

{{% /apiEndpointCard %}}
