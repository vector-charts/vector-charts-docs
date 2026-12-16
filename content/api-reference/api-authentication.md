---
title: "Authentication"
weight: 1
menu:
  main:
    parent: "api_reference"
    identifier: "api_reference_authentication"
---

The API uses tokens to manage authentication and track usage for billing. Each API request must be sent with an API token, and there are several methods to do so.

See the [API Tokens](/getting-started/tokens/) section for a step-by-step guide to create a new token.

## Header Authentication

API requests can be authenticated with an `Authorization` header:

<pre>
Authorization: Bearer &lt;token string&gt;
</pre>

## Query Parameter Authentication

Mapping libraries do not usually allow you to directly set request headers for a style. In this case, add the token as a request parameter: `?token=<token string>`.

For example, in Mapbox GL JS:
<pre>
const map = new mapboxgl.Map({
    ...
    style: "https://api.vectorcharts.com/api/v1/styles/base.json?token=&lt;token string&gt;"
});
</pre>

## End Users

An end user is one licensee of your application. The portal calls that person a Licensee. The API calls the same record an end user. Each end user has its own bearer token, stored on `api_tokens` with `end_user_id` set. Create end users with the [End Users](/oem/portal-api-reference/end-users/) Portal API. On Vector Charts Cloud those routes are served at `https://cloud.vectorcharts.com`.

Send that token with either method above, in place of the account API token. Do not add `endUserId` or `X-Vector-Charts-End-User`.

<pre>
https://api.vectorcharts.com/api/v1/styles/base.json?token=&lt;end user token&gt;
</pre>

An account API token serves the chart product subscriptions whose `endUserId` is the account zid, except products marked `requiresEndUser`. An end-user token serves those scopes plus the subscriptions for that end user. When the token's `end_user_id` equals the account zid, the request is treated as the account token.

An unknown bearer is `401 Unauthorized`:

<pre>
{
    "success": false,
    "timestamp": 1736942400000
}
</pre>

A token whose host allow-list does not include the request `Origin` is also `401`, with `message` set to `Origin <host> is not in scope for this token.` A token whose account is blocked for billing is `403 Forbidden` with `success` and `timestamp` only. That response has no `code` field.

Accounts whose chart products do not require an end user can keep sending an account API token. An end-user token is for chart and tile requests. Portal API calls still use a session token or a personal access token.
