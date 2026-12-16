---
title: "Licensees"
weight: 5
menu:
  main:
    title: "Licensees"
    parent: "getting_started"
---

A Licensee is one end user of your application: a vessel, device, or operator that holds chart products and calls the API with its own token. The portal label is Licensee. The API name is end user.

Open **Licensees** in the cloud dashboard, or go to `/licensees`. The page subtitle is "End users of your app that can hold chart licenses."

## Add a Licensee

Click **Add Licensee**. The server assigns `endUserId`, a UUID, and a bearer token. You supply the label. You can also store an external id and vessel fields: MMSI, IHO number, and whether the licensee is `onshore` or `offshore`.

Copy the token from the licensee row. Send it on chart and tile requests. See [Authentication](/api-reference/api-authentication/).

## Edit, Permits, and Remove

Each row can be edited, can show the licensee's S-63 and S-100 user permits, and can be removed. Removing a licensee cancels renewal of chart products that renew for that end user, deletes the token, and keeps the end user row so the roster can still be synced. Chart requests that still send the old token are rejected.

Creating a licensee does not subscribe the account to a chart product. Assign products in the [chart store](/getting-started/chart-store/).

## Licensee Picker in the Map Viewer

The map viewer has a **Licensee** control. It lists **Account** and each licensee returned by the end user list.

**Account** uses the signed-in account token. Choosing a licensee loads that end user's token and draws the map with that token, so the viewer shows the scopes that end user holds. The control is hidden when the account has no end users.

The same control is available on Vector Charts OEM.
