---
title: "End Users"
weight: 4
menu:
  oem:
    parent: "portal_api_reference"
    identifier: "portal_api_reference_end_users"
---

An end user is the API record for one Licensee. The portal page is [Licensees](/getting-started/licensees/). Every end user has a UUID `endUserId` assigned by the server, a label, and usually a bearer token stored on `api_tokens` with `end_user_id` set.

Account routes are mounted at `/api/portal/v1/endUsers` on OEM (`https://<your-host>:9909`) and on Vector Charts Cloud (`https://cloud.vectorcharts.com`). The examples use the OEM host. Send the same path and body to the Cloud host for the signed-in account.

An administrator, or a member acting on their own account, can call the same handlers under `/api/portal/v1/admin/accounts/{accountId}/endUsers`. Those routes are listed under [Administration](/oem/portal-api-reference/admin/).

## Authentication

Every account route requires a Portal API session token or a personal access token. Any account role is accepted. A tile API token or an end-user token receives `403 Forbidden`.

## End User Object

List and get return active end users (`removed_at` is null). Each object has:

- `endUserId`: Server-assigned UUID.
- `label`: Display name.
- `firstSeenAt`: When the end user was created.
- `token`: The current bearer token, or `null` when no token row exists.
- `lastUsedAt`: When that token was last used, or `null`.
- `restrictions`: Host allow-list `{ "hosts": ["example.com"] }`, or `null` when the token can be used from any origin.
- `externalId`: Caller-supplied id, or `null`. Stored with the vessel fields, and returned on its own.
- `metadata`: `{ "mmsi", "ihoNumber", "locationType" }`. Empty strings are stored as `null`. `locationType` is `onshore`, `offshore`, or `null`.
- `subscriptions`: Chart products from the local entitlements cache that are still paid through. A subscription is included when `subscriptionStatus` is `active`, `ending`, `canceled`, or `null`, and `paidThrough` is `null` or still in the future.

Each subscription has `endUserId`, `productCode`, `displayName` (falls back to `productCode`), `scopes`, `paidThrough` (epoch milliseconds, or `null`), `renews`, and `subscriptionStatus`. `requiresEndUser` is present only when it is `true`.

## Endpoints

- [List End Users](/oem/portal-api-reference/end-users/list/)
- [Get End User](/oem/portal-api-reference/end-users/get/)
- [Create End User](/oem/portal-api-reference/end-users/create/)
- [Update End User](/oem/portal-api-reference/end-users/update/)
- [Remove End User](/oem/portal-api-reference/end-users/delete/)
- [Get End User Token](/oem/portal-api-reference/end-users/get-token/)
- [Regenerate End User Token](/oem/portal-api-reference/end-users/regenerate-token/)
- [End User Activity](/oem/portal-api-reference/end-users/activity/)
- [End Users By Day](/oem/portal-api-reference/end-users/by-day/)
