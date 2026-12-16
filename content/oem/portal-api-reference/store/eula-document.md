---
title: "Get Store EULA PDF"
weight: 3
menu:
  oem:
    parent: "portal_api_reference_store"
    pre: "<div class=\"bp3-tag bp3-minimal bp3-intent-success\">GET</div>"
---

{{% apiEndpointCard method="GET" path="/api/portal/v1/store/eula/document" title="Get Store EULA PDF" request=`GET https://<your-host>:9909/api/portal/v1/store/eula/document
Authorization: Bearer <token>` response=`Status Code: 200 OK
Content-Type: application/pdf` %}}

Return the current Store EULA as a PDF. The chart store opens this document from the checkout confirmation and does not offer a separate per-product EULA link.

Errors match [Get Store EULA](/oem/portal-api-reference/store/eula/).

<b>Authentication</b>

- **Authorization**: `Bearer <token>`. A valid Portal API session token or API token.

{{% /apiEndpointCard %}}
