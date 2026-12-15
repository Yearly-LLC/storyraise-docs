---
title: Sending an email
section: Sharing & Analytics
status: draft
keywords: storyraise send, review and send, send email, recipients, lists, schedule, scheduled send, schedule group, birthday, date tag, send info, subject, display name, mailing address, from email, ready to send, sent campaigns, delivery status, resend, failed, bounce, unsubscribed, test email
last_reviewed: 2026-12-14
---

# Sending an email

When your email is ready in the editor, click **Review & send**. Four steps follow: **Preview**, **Recipients**, **Schedule**, and **Send info**. Nothing is sent until you click **Send now** at the very end.

New to the editor? Start with [Building an email](building-an-email.md).

<!-- TEAM REVIEW: verified against storyraise-mail main (babdff3, #23) on 2026-12-14. Screenshots
     and clips are from the QA org with demo constituents and lists swapped in client-side; every
     send was faked, and the Sent campaigns pages use demo delivery data. Not documented here
     because they're not on main yet: the "N recipients will be skipped" warning, the Skipped count
     and "Allow emails again" (the suppressions work). SMS and Postcard stay hidden. There is no
     way to cancel a scheduled send after Send now, and no Reply-to or preheader field.
     The Sent campaigns page title is misspelled "Sent Campagins" in the product. -->

## Before you send

- **Your constituents are in Storyraise.** Recipients come from your constituent list. See [Importing constituent data](../crm-and-data/importing-constituent-data.md).
- **Your sending domain is set up.** Until it is, emails come from a shared Storyraise address with a low daily limit. See [Setting up a custom sending domain](../account-and-settings/custom-sending-domain.md).
- **You have a mailing address.** Every email must include your organization's postal address, and Send won't send without one.

## The four steps

The steps run across the top of the page. Click **Next** to move on, or click any step's name to jump straight to it. **Back to editor**, at the bottom left of the first step, takes you back to make changes, and your recipients are kept.

The bar at the bottom always shows how many people you've chosen, for example **Email · 7 recipients**.

## Step 1: Preview

Preview shows the email exactly as one recipient will get it, with their merge tags filled in.

![The Preview step: Preview, the device buttons with Widescreen 1920px selected, 4 links, and the recipient picker set to Elena Park, 1 of 7; below, the email reading Elena, see the difference you've made](/assets/img/howto/send_step_preview.png)

- **Switch devices** to see the email on **Widescreen**, **Desktop**, **Square**, **Tablet**, or **Phone**.
- **Check another recipient.** Open the picker at the top right and choose or search for anyone you've selected. Look at a few people whose records are least complete, since a missing field shows as a blank.
- **Refresh the preview** with the ↻ button if you've changed something.

<video controls preload="metadata" poster="/assets/img/howto/send-preview-recipients-poster.jpg" src="/assets/img/howto/send-preview-recipients.mp4"><track kind="captions" src="/assets/img/howto/send-preview-recipients.en.vtt" srclang="en" label="English"></video>

Until you pick recipients in step 2, the preview reads **No recipients yet — merge tags will stay literal**, and you'll see the tags themselves, such as `@@first_name@@`.

### Check your links

Click **links** (for example **4 links**) to see every link in the email in one list. Click any of them to open it and make sure it goes where you expect.

![Links in this email: Read the full story, https://example.org/stories/maya; Continue your impact, https://example.org/give; Unsubscribe and Manage preferences, each marked Becomes a real link when the email is sent](/assets/img/howto/send_preview_links.png)

Some links come with a note:

- **Becomes a real link when the email is sent.** Unsubscribe and similar links are filled in per person when the email goes out.
- **Contains a merge tag — it resolves per recipient at send time.** For example, a [personalized report link](personalized-links.md) ending in `?for=@@email@@`.
- **Opens without personalization — the real link is per recipient.** Opening it here shows the general version.

## Step 2: Recipients

Pick who gets the email. Click anyone under **Available** to add them to **Selected**, and click the **×** next to someone under **Selected** to take them off.

![The Recipients step: Add a recipient; the search box; Lists with Spring Gala 2026 guests (6), Monthly donors (5) and Board members (3); Filter by tag; Available with 5 people and Add all; Selected with 7 people and Clear](/assets/img/howto/send_step_recipients.png)

- **Search** by name or email.
- **Lists** narrows Available to the people on one of your organization's saved lists, with how many are on each. Lists are set up under Constituents in Storyraise.
- **Filter by tag** narrows Available to people who have a field filled in, such as `donor_type`.
- **Add all** adds everyone Available shows right now, so filter first to add a whole list at once. **Clear** empties Selected.

<video controls preload="metadata" poster="/assets/img/howto/send-pick-recipients-poster.jpg" src="/assets/img/howto/send-pick-recipients.mp4"><track kind="captions" src="/assets/img/howto/send-pick-recipients.en.vtt" srclang="en" label="English"></video>

Each person appears once, however many lists they're on. Only people with an email address can be selected.

### Add someone new

Click **Add a recipient**. Enter a **First name**, **Last name**, and **Email address**, and keep **Select this recipient for this message** ticked. Click **Add & select**. They're saved as a new constituent, so merge tags other than their name and email will be blank for them.

If that address already belongs to a constituent, Send tells you, and the button changes to **Add & update**. Saving updates that person's name rather than creating a second record.

Please only send to people who have agreed to hear from you by email.

## Step 3: Schedule

This step is optional. Everyone starts in **On send** and gets the email as soon as you send. To send to some people later, move them into a scheduled group.

<video controls preload="metadata" poster="/assets/img/howto/send-schedule-group-poster.jpg" src="/assets/img/howto/send-schedule-group.mp4"><track kind="captions" src="/assets/img/howto/send-schedule-group.en.vtt" srclang="en" label="English"></video>

1. Under **On send**, tick the people to send to later. Search or **Filter by tag** to find them, and **Select all visible** ticks everyone shown.
2. Click **Schedule group**.
3. Choose the **Date** and **Time**, then click **Schedule 2 selected** (the number matches how many you ticked). **Or schedule all** puts everyone in On send into the group.

![The Schedule step: 5 sending now, 2 scheduled; On send with 5 people; Scheduled with a group for Fri, Dec 18, 9:00 AM holding Marcus Bell and Grace Whitfield](/assets/img/howto/send_step_schedule.png)

- **Add more people to a group:** tick them and pick the group from **Add to existing**.
- **Take someone out of a group:** click the **×** next to them, and they go back to On send.
- **Remove a whole group:** click its trash icon. Everyone in it goes back to On send.

Times use your computer's time zone, and you can't pick a time that has already passed.

### Schedule by date tag

**Schedule by date tag** sends to each person on a date from their own record, such as a birthday or the anniversary of their first gift. Pick the date field, choose a **Time of day**, and click **Schedule**. Each person gets the email the next time that date comes around, and Send makes a scheduled group for each date.

The fields Send lists here are the ones that hold dates. If you see **No date-like fields found**, none of your selected recipients has a date field filled in.

## Step 4: Send info

Fill in the details recipients see in their inbox. Send remembers the subject, display name, and mailing address for your next email.

- **Subject:** the subject line. Merge tags work here too, for example `@@first_name@@, see the difference you made in 2026`.
- **From email:** comes from your verified sending domain, so you can't change it here. Without one, it's a shared Storyraise address.
- **Display name:** the name inboxes show as the sender, usually your organization's name.
- **Mailing address:** your organization's postal address, which goes in every email's footer. It's required by law.

When you click **Send**, Send checks these first. If anything is missing, it's marked in red and listed below the fields. Fix it and click **Send** again.

![Send info with Subject, From email noreply@message.storyraise.com, Display name Storyraise Demo, and an empty Mailing address outlined in red, with Mailing address required below](/assets/img/howto/send_step_info_missing.png)

If your sending domain has no DMARC record, or more than one, a warning appears here with a link to **Open email setup**. You can still send, but some inboxes may treat your email as spam until it's fixed.

## Ready to send?

**Ready to send?** sums up the send: how many people, how many go now and how many are scheduled, and how many emails your organization has left today and this month.

![Ready to send?: Email, 7 recipients · 5 sending now, 2 scheduled; 100 of 100 emails left today · 476 of 500 this month; Cancel and Send now](/assets/img/howto/send_ready_to_send.png)

Click **Send now**. A progress bar shows **Sending…**, then **Sent ✓**. **Keep the tab open until it finishes.**

If the send needs more emails than you have left, Send explains why and how many you have. Send to fewer people, or schedule some for another day. See [Email sending limits](email-sending-limits.md).

## After you send: Sent campaigns

When the send finishes, Send opens its **Campaign Delivery Status** page. You can find every email you've sent under **Sent campaigns** at the top of the send steps, or **Sent messages** in the editor.

![Sent campaigns: a list of sent emails with the subject and the date and time each was sent, sorted by Date](/assets/img/howto/send_sent_campaigns.png)

Click an email to see how its delivery went.

![Campaign Delivery Status: 9 Delivered, 1 Processing, 1 Failed and 1 Unsubscribed; Delivery in progress — this page updates on its own; then the Delivered list, Processing with one address Sent to SendGrid, Failed with a bounce and its reason and a Resend button, Unsubscribed, and Re-use Message at the bottom](/assets/img/howto/send_campaign_status_full.png)

- **Delivered:** the email reached the recipient's inbox provider.
- **Processing:** it's on its way. The page checks again on its own.
- **Failed:** it couldn't be delivered. The **Reason** column says why, for example an address that doesn't exist.
- **Unsubscribed:** the person clicked Unsubscribe in this email. Send won't email them again.

**Filter by Email** finds one person. Send doesn't track whether people open the email or click its links. To see who read your report, use [Analytics](understanding-report-metrics.md), which tracks each personalized link.

### Resending failed emails

Click **Resend** next to a failed address, or **Resend All** to try every one again. Each address can be resent up to three times. An address that bounced will usually fail again, so check it's correct in your constituent records first.

### Sending it again

**Re-use Message**, at the bottom of the page, opens a new email in the editor with the same content and recipients, ready to change and send again.

## Sending yourself a test

There's no separate test button. To see the real email in your own inbox:

1. In **Recipients**, click **Add a recipient** and add yourself, or search for yourself if you're already a constituent.
2. Select only yourself, and send.
3. Check it in your inbox, on your phone too, then come back and choose your real recipients.

Sends to three people or fewer show as **Test sent** on the draft rather than **Sent**, so your drafts list stays clear.

## If something goes wrong

| What you see | What to do |
|---|---|
| **Nothing to send yet** | The email is empty. Click **Open the editor** and add content. |
| **No recipients selected — add them in step 2** | Go to **Recipients** and select at least one person. |
| **No sending address — connect a sending domain first** | Set up your sending domain. See [Setting up a custom sending domain](../account-and-settings/custom-sending-domain.md). |
| **That time is in the past — pick a date and time in the future.** | Choose a later date or time for the schedule group. |
| **Send failed — no emails were sent.** | Nothing went out. Check your connection and try again. If it keeps happening, click **Copy diagnostics** and send that to Storyraise support. |
| A message that your organization has *N* of its daily or monthly emails left | The send is bigger than your limit. See [Email sending limits](email-sending-limits.md). |
| **Someone else changed this draft.** | A colleague saved the draft while you were sending. Your recipient choices are still used for this send but aren't saved to the draft. |

See also [Email distribution](email-distribution.md) and [Email compliance](../account-and-settings/email-compliance.md).
