---
title: "Core API Overview"
weight: 1
menu:
  oem:
    title: "Overview"
    parent: "api_reference"
    weight: 1
---

The Core API serves chart tiles, ENC feature queries, and dataset attributions. It is the runtime surface that client applications call when rendering or querying charts.

The Core API is mounted at the root of the OEM server. For an OEM instance running at `https://<your-host>:9909`, the Core API base URL is:

<pre>
https://&lt;your-host&gt;:9909
</pre>

## Authentication

Core API requests are authenticated with an API token. Tokens are created and managed through the [Portal API](/oem/portal-api-reference/api-tokens/).

### Header Authentication

For server-side requests, send the token in an `Authorization` header:

<pre>
Authorization: Bearer &lt;token string&gt;
</pre>

### Query Parameter Authentication

Mapping libraries usually do not allow setting custom request headers when fetching tiles or styles. In that case, pass the token as a `token` query parameter instead:

<pre>
https://&lt;your-host&gt;:9909/api/v2/tiles/enc-v2/{z}/{x}/{y}.mvt?token=&lt;token string&gt;
</pre>

For example, in Mapbox GL JS:

<pre>
const map = new mapboxgl.Map({
    ...
    style: "https://&lt;your-host&gt;:9909/api/v1/styles/base.json?token=&lt;token string&gt;"
});
</pre>

### End Users

An end user is one licensee of your application. Each end user has its own bearer token. Create and read those tokens with the [End Users](/oem/portal-api-reference/end-users/) Portal API.

Send the end-user token with either method above. Do not add `endUserId` or `X-Vector-Charts-End-User`.

<pre>
https://&lt;your-host&gt;:9909/api/v1/styles/base.json?token=&lt;end user token&gt;
</pre>

An account API token serves chart product subscriptions whose `endUserId` is the account zid, except products with `requiresEndUser` set. An end-user token also serves the subscriptions for that end user. A token whose `end_user_id` equals the account zid is treated as the account token.

Which cells are drawn is the mask for that token. When a published mask id exists for the end user, tiles use that mask. Otherwise they use the account mask. See [Entitlements and Packages](/oem/entitlements/).

An unknown bearer is `401 Unauthorized` with `success` and `timestamp`. A host allow-list miss is `401` and includes `message`. A billing block is `403 Forbidden` with `success` and `timestamp`, and no `code` field.

Chart products that do not require an end user still accept an account API token. Portal API calls use a session token or a personal access token. The same end-user routes are on Vector Charts Cloud at `https://cloud.vectorcharts.com`.
