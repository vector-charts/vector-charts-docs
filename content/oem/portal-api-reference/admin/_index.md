---
title: "Administration"
weight: 9
menu:
  oem:
    parent: "portal_api_reference"
    identifier: "portal_api_reference_admin"
---

The Administration endpoints manage the users, accounts, API tokens, and end users of an OEM deployment. User, account, and API token routes operate across every account and require an administrator. End-user routes under `/api/portal/v1/admin/accounts/{accountId}/endUsers` accept an administrator for any account, and accept a member of the account when `accountId` is their own.

## Admin-Only

All Administration endpoints are mounted under the `/api/portal/v1/admin/` path prefix. A personal access token (PAT) is required. A portal session token is also accepted. Tile API tokens (`api_tokens`) are rejected.

Every request is also checked for administrator privileges. A PAT or session that belongs to a non-administrator is rejected with `403 Forbidden`.

The default `admin` user provisioned at first startup is an administrator. See [Authentication](/oem/portal-api-reference/authentication/) for session tokens and personal access tokens.

## Accounts and Users

An OEM deployment is organized into accounts. Each account owns one or more users, a set of API tokens, and its end users. It is bound to a chart instance through its `planInstance`. Most administrative tasks follow the same shape: create an account, add users to it, and mint API tokens for those users so their applications can call the Core API. Chart products that require an end user use an [end-user token](/oem/portal-api-reference/end-users/) on each seat.

## Deletion is Asynchronous

Deleting a user or an account is asynchronous. The Portal API returns a `jobId` and enqueues a background job on the chart instance; that job removes the associated data and the record itself. Use the [Jobs](/oem/portal-api-reference/jobs/) endpoints to follow the cleanup job to completion.

## Endpoints

### Users

- [List Users](/oem/portal-api-reference/admin/list-users/)
- [Get User](/oem/portal-api-reference/admin/get-user/)
- [Create User](/oem/portal-api-reference/admin/create-user/)
- [Edit User](/oem/portal-api-reference/admin/edit-user/)
- [Delete User](/oem/portal-api-reference/admin/delete-user/)

### Accounts

- [List Accounts](/oem/portal-api-reference/admin/list-accounts/)
- [Get Account](/oem/portal-api-reference/admin/get-account/)
- [Create Account](/oem/portal-api-reference/admin/create-account/)
- [Edit Account](/oem/portal-api-reference/admin/edit-account/)
- [Delete Account](/oem/portal-api-reference/admin/delete-account/)

### API Tokens

- [List Account API Tokens](/oem/portal-api-reference/admin/list-api-tokens/)
- [Create API Token For User](/oem/portal-api-reference/admin/create-api-token/)

### End Users

These routes use the same handlers as [End Users](/oem/portal-api-reference/end-users/). `accountId` selects the account.

- [List Account End Users](/oem/portal-api-reference/admin/list-end-users/)
- [Get Account End User](/oem/portal-api-reference/admin/get-end-user/)
- [Create Account End User](/oem/portal-api-reference/admin/create-end-user/)
- [Get Account End User Token](/oem/portal-api-reference/admin/get-end-user-token/)
- [Regenerate Account End User Token](/oem/portal-api-reference/admin/regenerate-end-user-token/)
- [Update Account End User](/oem/portal-api-reference/admin/update-end-user/)
- [Remove Account End User](/oem/portal-api-reference/admin/delete-end-user/)
- [Get Account End User S-63 Permit](/oem/portal-api-reference/admin/get-end-user-s63-permit/)
- [Account End User Activity](/oem/portal-api-reference/admin/end-user-activity/)
- [Account End Users By Day](/oem/portal-api-reference/admin/end-users-by-day/)
