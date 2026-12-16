---
title: "Get Store EULA"
weight: 2
menu:
  oem:
    parent: "portal_api_reference_store"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/store/eula" title="Get Store EULA" request=`GET https://<your-host>:9909/api/portal/v1/store/eula
Authorization: Bearer <token>` response=`Status Code: 200 OK
Response Body:
{
    "version": "2026-12-16"
}` %}}

Return the current Store EULA version. Checkout must send this string as `eulaVersion`. There is one Store EULA for the store, not one file per chart product. The PDF is [Get Store EULA PDF](/oem/portal-api-reference/store/eula-document/).

On Cloud, a `404` from the license server is returned as `404`, and any other failure is `502`. On OEM, a `4xx` from the license server is returned with that status. `503` means the instance has no license identity.

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A valid Portal API session token or API token.

{{% /apiEndpointCard %}}
