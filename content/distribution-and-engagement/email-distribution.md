---
title: Email distribution
section: Sharing & Analytics
status: draft
keywords: send, campaign, newsletter, blast, schedule, storyraise send, limit, emails left today
last_reviewed: 2026-12-14
---

# Email distribution

**Storyraise Send** lets you deliver your reports and messages to constituents by email, right from Storyraise — personalized for each recipient, with no separate email platform required.

## What you can send

A Send message is built around your content: write a personal note, include a link to your report, and deliver it to each constituent with their own personalized link. Your organization's logo and branding frame the message, and a clear call-to-action takes recipients straight to your content.

## Where to start

The quickest route is from a published report:

1. Open the report in the builder and click **Share**. (The **Your report is live!** page that opens after you publish doesn't include Storyraise Send.)
2. Under **Send it with Storyraise Send**, choose **Email** and click **Draft the email**. Send opens in a new tab with a message already drafted around your report: its cover image and a [personalized link](personalized-links.md) for each recipient (the link ends in `?for=@@email@@`, which Send fills in per person).

If your organization hasn't set up a sending address yet, the button reads **Set up your sending address** instead and walks you through that first, then brings you back to your draft.

## Before you start

- **Add your constituents.** Your recipients come from your constituent list — import or sync them before you send, since that's also what powers per-recipient personalization. Only constituents with an email address can receive an email. See [Importing constituent data](../crm-and-data/importing-constituent-data.md).
- **Set up your sending domain.** Send delivers from your organization's own verified domain. See [Setting up a custom sending domain](../account-and-settings/custom-sending-domain.md).
- **Have a mailing address ready.** Every email carries your organization's postal address in its footer (a CAN-SPAM requirement), and Send won't send without one.

## Building and sending

1. **Build the email** in the editor: start from a template or your report's draft, add text, photos and buttons, and personalize it with merge tags such as `@@first_name@@`. See [Building an email](building-an-email.md).
2. **Click Review & send.** Four steps follow: **Preview** the email for each recipient, choose **Recipients**, optionally **Schedule** some of them for later, and confirm the **Send info**. Nothing goes out until you click **Send now**. See [Sending an email](sending-an-email.md).

Please send only to constituents who have agreed to hear from you by email.

## Sending addresses and your domain

Send is designed to deliver from your own domain, so messages arrive from an address your donors recognize and inbox providers can verify. Until your domain is verified, messages fall back to a shared Storyraise address. To connect your domain, see [Setting up a custom sending domain](../account-and-settings/custom-sending-domain.md). If your domain has no DMARC record (or more than one), Send shows a warning on the Send info step — add or fix it before large sends.

## Good to know

- **Schedule ahead.** You can send right away or schedule groups of recipients for any future date and time. A scheduled group counts toward the daily limit of the day it's sent.
- **Daily and monthly limits.** How many emails you can send depends on whether your domain is verified and for how long. A send that bounces heavily or draws spam reports pauses new sends until support turns them back on. See [Email sending limits](email-sending-limits.md).
- **Unsubscribes are handled for you.** Every email includes an unsubscribe link, and people who opt out are suppressed from future sends.
- **Delivery status, not opens.** Open **Sent campaigns** to see each recipient's status: **Delivered**, **Processing**, **Failed**, or **Unsubscribed**, with a resend option for failures. Email **open and click tracking aren't available** — to measure engagement, link to a report and use its [Analytics](understanding-report-metrics.md), where personalized links attribute each open to its constituent.

## Tips

- **Subject lines are personal too.** `Your 2026 impact, @@first_name@@` outperforms a generic subject.
- **Send yourself a test.** Use **Add a recipient** to add your own email, send to just yourself, and check the real message in your inbox before the full send.
- **Mind your data gaps.** A recipient missing the field a merge tag uses gets an awkward blank — preview a handful of recipients with the least-complete records first.
