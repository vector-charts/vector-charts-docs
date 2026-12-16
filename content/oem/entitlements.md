---
title: "Entitlements and Packages"
menu:
  oem:
    title: "Entitlements and Packages"
    parent: "getting_started"
    weight: 5
---

An OEM instance phones the license server and stores the entitlements document locally. Chart requests then use that cache. A **scope** is the license key for one package, such as a chart region. A **package** is the chart data for that scope. A **chart product** is what an account buys, and it grants one or more scopes.

## What a Token Can See

An account API token is served the subscription rows whose `endUserId` is the account zid, except a row with `requiresEndUser` set. Those products are not drawn for an account token.

An end-user token is served the account-zid rows that are not `requiresEndUser`, plus the rows for that end user. If the token's `end_user_id` equals the account zid, only the account-zid rows are used.

The tile cache is partitioned by a published mask id (`maskScopeId`) for that account and end user. The account baseline is the empty end-user key. An end user with no published mask id uses the account baseline. Until a mask id is published, an account that still has account-keyed mask rows keeps those masks. Everyone else reads the shared masks.

`GET /api/v2/datasets/chart-packages` lists package installation state for the authenticated account. The first item is always `united-states`. Each other item is a scope id. `enabled` is true when that scope is on a live subscription. `loading` is true while an install, reprocess, remask, or public-chart refresh job for that scope is still queued. The route requires an API token.

## Sync Payload

The license server returns one document from `POST /api/v1/public/entitlements` (roster sync, `200`; `409` when a public key conflicts) and from `GET /api/v1/public/entitlements/account/{accountZid}` (`403` when that account is not registered to the calling instance). The older `GET /api/v1/public/entitlements` still returns the same document for every account key enrolled on the instance.

The document has:

- `entitlements`: scopes held by an account, keyed by account zid. A scope is copied here only from a subscription row whose `endUserId` is that account zid. Each entry has `status` (`active` or `canceled`), `expiresAt` (epoch milliseconds, or null when it does not lapse), `productCode`, and `requiresEndUser` when the product requires an end user. Expired rows are omitted. `subscriptionStatus` is present when a subscription backs the scope.
- `packages`: installed packages keyed by scope. Each value is `contentHash` and `licensed`.
- `packageCatalog`: the packages this instance should have installed, keyed by scope, with the same `contentHash` and `licensed` fields. Retired packages are omitted from both `packages` and `packageCatalog`.
- `planStanding`: cloud plan standing keyed by account.
- `productSubscriptions`: live end-user subscriptions keyed by account zid. Each item has `endUserId`, `productCode`, `displayName`, `scopes`, `paidThrough` (epoch milliseconds, or null), `renews`, and `subscriptionStatus`. `requiresEndUser` is included when the product requires an end user. A null `paidThrough` does not lapse. Expired rows are omitted. Registering an end user does not create a subscription.

`paidThrough` for a Stripe subscription is the period end plus the renewal padding. `renews` is true for an active monthly or yearly Stripe subscription whose end user is still on the roster.
