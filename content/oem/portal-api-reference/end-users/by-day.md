---
title: "End Users By Day"
weight: 9
menu:
  oem:
    parent: "portal_api_reference_end_users"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/endUsers/byDay" title="End Users By Day" request=`GET https://<your-host>:9909/api/portal/v1/endUsers/byDay?day=2026-12-16
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "day": "2026-12-16",
    "endUsers": [
        {
            "endUserId": "3f1a8c20-9b7e-4d62-8a15-6c0e4b2d9f71",
            "label": "Harbor Pilot",
            "metadata": {
                "mmsi": null,
                "ihoNumber": null,
                "locationType": null
            },
            "firstSeenAt": "2026-12-16T00:00:00.000Z",
            "lastSeenAt": "2026-12-16T18:00:00.000Z"
        }
    ]
}` %}}

List active end users that made at least one request on a UTC day. A missing label is returned as `Untitled`. If the instance has no activity table, `endUsers` is empty.

<b>Authentication</b>

This endpoint requires a Bearer token in the `Authorization` header.

- **Authorization**: `Bearer <token>`. A Portal API session token or a personal access token. Any account role is accepted. A tile API token or an end-user token is rejected.

<b>Query Parameters</b>

- **day** (Required): UTC calendar day, `YYYY-MM-DD`.

<b>Error Responses</b>

- **400 Bad Request**: `day` is missing or is not a UTC date in `YYYY-MM-DD` form.
- **401 Unauthorized**: The `Authorization` header is missing or the token is not valid.
- **403 Forbidden**: The caller used a tile API token or an end-user token.
- **409 Conflict**: The instance cannot store end users yet. The message is `Feature not supported`.

{{% /apiEndpointCard %}}
