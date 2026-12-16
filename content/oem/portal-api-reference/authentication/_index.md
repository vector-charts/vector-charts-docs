---
title: "Authentication"
weight: 2
menu:
  oem:
    parent: "portal_api_reference"
    identifier: "portal_api_reference_authentication"
---

The Portal API accepts bearer tokens in the `Authorization` header.

<pre>
Authorization: Bearer &lt;token string&gt;
</pre>

Session tokens and tile API tokens work on Portal API endpoints other than [Administration](/oem/portal-api-reference/admin/). Administration requires a personal access token (PAT). A portal session token is also accepted there. Tile API tokens are rejected.

## Session Tokens

A session token is obtained by exchanging a username and password at the [login endpoint](/oem/portal-api-reference/authentication/login/). Session tokens are intended for the admin UI and short-lived scripts.

<pre>
POST https://&lt;your-host&gt;:9909/api/portal/v1/auth/login
Content-Type: application/json

{
    "username": "admin",
    "password": "admin"
}
</pre>

The response includes a `token` object whose `id` field is the bearer string:

<pre>
{
    "token": {
        "id": "f3a1c0d4e5b6a7c8d9e0f1a2b3c4d5e6",
        "userId": 1
    },
    "user": {
        "userId": 1,
        "username": "admin",
        "isAdmin": true,
        "isAccountOwner": false,
        "account": {
            "id": 1,
            "name": "Default"
        }
    }
}
</pre>

Session tokens remain valid until they are explicitly invalidated via the [logout endpoint](/oem/portal-api-reference/authentication/logout/).

## Personal Access Tokens

A personal access token (PAT) is a long-lived credential for one portal user. [Administration](/oem/portal-api-reference/admin/) requires a PAT. Create one while authenticated with a session token:

<pre>
POST https://&lt;your-host&gt;:9909/api/portal/v1/personalAccessTokens
Authorization: Bearer &lt;session token&gt;
Content-Type: application/json

{
    "name": "admin-script"
}
</pre>

The response `id` is the bearer string.

## API Tokens

API tokens are long-lived tokens managed through the [API Tokens endpoints](/oem/portal-api-reference/api-tokens/). They are intended for headless integrations and CI/CD systems where storing user credentials is not appropriate.

The same API token can be used to authenticate against the [Core API](/oem/api-reference/) and against Portal API endpoints other than Administration.

An end-user token is an API token row whose `end_user_id` is set. Send it on [Core API](/oem/api-reference/) chart and tile requests. [End user management](/oem/portal-api-reference/end-users/) rejects it with `403 Forbidden`. A session token or a personal access token is required there.

## Default Credentials

A new OEM instance is provisioned with a default administrator account.

- **Username:** `admin`
- **Password:** `admin`

Both values can be overridden at first startup with the `INITIAL_ADMIN_USERNAME` and `INITIAL_ADMIN_PASSWORD` environment variables. See [Configuration](/oem/configuration/) for details.

<span style="color:#9e6c2e"><b>For production deployments, change the default password immediately after first login.</b></span>
