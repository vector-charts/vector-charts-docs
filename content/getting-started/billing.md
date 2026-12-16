---
title: "Usage & Billing"
weight: 3
menu:
  main:
    title: "Usage & Billing"
    parent: "getting_started"
---

## Overview

Vector Charts charges based on number of requests using the [Pricing structure defined here](https://vectorcharts.com/pricing/).

Requests are free until they pass a minimum quantity. When API usage passes the free tier:

- Accounts without payment method are frozen until the end of the month
- Accounts with payment method begin counting paid requests

The usage tracker resets once a month (30 days), and users are billed once a month. The day that billing occurs may differ from the first of the month, and can be viewed under `Settings > Next Invoice Date`.

## Viewing your API Usage

To view your API usage, click the Usage tab in the cloud dashboard.

This page shows the date and amount for your next bill, along with a chart of historical API usage. The time window can be adjusted on the graph using the dropdown in the top right.

The same page charts licensee activity. **Active Licensees by Day** counts distinct licensees whose tokens made at least one request on each UTC day. Click a day to list those licensees. The series covers the selected window, up to 366 days, and days with no requests are shown as zero.

![usage 1](/img/usage.png)

## Add a Payment Method

To use Vector Charts above the free usage tier, you must add a payment method.

Navigate to the Settings page, and click Edit Payment Method.

![payment 1](/img/payment1.png)

Enter a credit card number for payment, and click Confirm:

![payment 2](/img/payment2.png)

Your credit card will be saved for payment. The card will not be billed until you go over the free usage tier.

## Remove a Payment Method

To remove your payment method, click the Cancel Subscription button on the settings page. This will return your account to the free tier after the current billing cycle ends.

![payment 3](/img/payment3.png)


## Invoices

Whenever you are billed, you will be sent an invoice by email that shows the breakdown of fees. You will not receive an invoice on months when the bill is $0.