---
title: Email sending limits
section: Sharing & Analytics
status: draft
keywords: limit, daily limit, monthly limit, quota, cap, paused, sending paused, bounce, bounces, spam reports, deliverability, storyraise send, emails left today
last_reviewed: 2026-12-01
---

# Email sending limits

Storyraise Send caps how many emails your organization sends each day and month, and pauses sending if a send bounces or draws spam reports. Here's how.

## Why there are limits

Every organization's email goes out through the same sending service. One send to an old list or to people who never signed up can hurt inbox placement for everyone, including you. The limits keep each send to a size that protects your sender reputation.

## Your limits

| Your sending setup | Per day | Per month |
|---|---|---|
| No verified sending domain yet (sends from a shared Storyraise address) | 100 | 500 |
| Domain verified less than 30 days ago | 1,000 | 10,000 |
| Domain verified 30 or more days ago | 5,000 | 25,000 |

- **Days reset at midnight Eastern time**, and months reset on the first of the month.
- **A scheduled send counts on the day it's scheduled for**, not the day you set it up.
- **Verifying your own domain raises your limits.** See [Setting up a custom sending domain](../account-and-settings/custom-sending-domain.md).
- If 3% or more of your emails over the last three months have bounced, your limits stay at the second row until that improves.

Need more for a big mailing? Contact Storyraise support.

## Seeing what's left

When you confirm a send, Send shows what you have left — for example, **4,200 of 5,000 emails left today · 21,300 of 25,000 this month**.

If a send won't fit, the **Email** option is turned off and the window explains why: how many emails the send needs, how many you have left, and what to do. You can:

- Send to fewer people now.
- [Schedule](email-distribution.md) some recipients for another day.
- Verify your domain to raise the limit, or contact support.

## When sending is paused

Storyraise pauses new email sends for your organization if a recent send:

- **bounced more than 5%** (after at least 25 emails delivered or bounced), or
- **drew 2 or more spam reports** (and more than 0.1% of emails delivered).

While sending is paused, Send says **Email sending is paused for this organization** and gives the reason. Sends you already scheduled still go out. Contact Storyraise support to review the list and turn sending back on.

> **Avoid a pause.** Send only to people who agreed to hear from you, remove addresses that bounced last time, and bring your unsubscribe list over from your old email tool. Old lists that haven't been emailed in a long time are a common cause of high bounces.

## Related

- [Email distribution](email-distribution.md)
- [Setting up a custom sending domain](../account-and-settings/custom-sending-domain.md)
- [Email compliance](../account-and-settings/email-compliance.md)
