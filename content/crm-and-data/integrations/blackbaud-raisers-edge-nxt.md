---
title: Blackbaud (Raiser's Edge NXT)
section: Donor Data & CRM
status: draft
last_reviewed: 2026-12-01
---

# Blackbaud (Raiser's Edge NXT)

Connect Storyraise to Blackbaud to sync constituents from Raiser's Edge NXT, so you can personalize reports for your donors and see who's engaging — and send report engagement back to Raiser's Edge so it shows up on each constituent's record.

## What you'll need

- A Blackbaud account with access to your organization's Raiser's Edge NXT environment and the constituent lists you want to sync.
- One or more **constituent lists** in Raiser's Edge NXT containing the people you want in Storyraise. If you don't have one yet, create a list in RE NXT first — syncing works list by list, which keeps you in control of exactly who comes over.
- The **Storyraise app enabled in your Raiser's Edge NXT environment**. This is a one-time step for an environment admin — see below.

## Before you connect: enable Storyraise in your environment

Blackbaud only lets an app reach an environment after one of that environment's admins has connected it. If nobody at your organization has done this yet, ask a Raiser's Edge NXT **environment admin** to:

1. Open the **Blackbaud Marketplace** and go to **Manage**.
2. Select **Connect app**.
3. Paste the Storyraise Application ID: `32dc2387-be8a-412f-b915-a09cab180367` (the app is named **Digital donor and impact reports**).
4. Click **Connect**.

This only needs doing once per environment. After that, anyone with access to the environment can connect it to Storyraise.

<!-- TEAM REVIEW: Marketplace > Manage > Connect app path taken from Blackbaud's current guidance (the old Control Panel > Applications page was retired in 2021). Confirm with a customer admin the first time. -->

## Connect and sync

Raiser's Edge NXT uses sign-in (OAuth), so there's no API key to copy:

1. Open the **[Connections](../connections-overview.md)** tab and find **Raiser's Edge NXT** under **Add a connection**.
2. Click **Connect**. You'll be sent to Blackbaud to sign in and authorize Storyraise.
3. If Blackbaud asks which environment to use, choose **your organization's environment**. Don't choose **SKY Developer Cohort** — that's Blackbaud's shared test environment for developers and holds only sample data.
4. Approve the authorization. You'll return to Storyraise automatically, and a picker opens: **Which lists should sync from Raiser's Edge NXT?**
5. Tick one or more **constituent lists**. Each shows how many records it holds.
6. Click **Sync Constituents**.

Each list becomes a Storyraise list of the same name. Someone on two lists is in both, and scheduled syncs follow the same lists.

Synced constituents appear in your constituent list tagged **Blackbaud**, and the connection shows as **Live**.

## What gets synced

**Into Storyraise**

- First name, last name, and email for each constituent in the selected lists, along with their Raiser's Edge constituent id (so engagement can be sent back to the right record).

That's it — custom fields from your RE NXT environment are **not** imported. Records are matched by email address — constituents without an email in RE NXT are skipped, and re-syncs update existing records rather than duplicating them.

To bring giving into Storyraise, use **Add data** on the connection row to sync gifts into a collection, with fields for **Amount**, **Date**, **Type**, **Fund**, **Campaign**, and **Appeal**. See [Syncing data to collections](../syncing-data-to-collections.md).

**Back into Raiser's Edge NXT**

- **Report engagement** — opens, reports viewed, minutes engaged, link clicks, and whether the donor is a returning visitor — logged on each constituent's record. See **Send engagement to Raiser's Edge** below.

## Keeping it fresh

- **Sync now.** Click the sync icon on the connection row to run a sync immediately. The list picker reopens, so you can confirm or change which lists to pull.
- **Auto-sync.** Open the connection's **⋯ More** menu and turn on **Auto-sync** (it's off by default), then set the **Frequency** to **Daily** or **Weekly** (weekly syncs run on Mondays). Scheduled syncs pull the lists you chose most recently.

Each sync re-pulls the chosen lists and updates existing records in place.

**Removing people who left your lists.** After a sync you run, if some constituents came from Raiser's Edge NXT but are no longer in any list you chose (for example, they were deleted in RE NXT or taken off the list), Storyraise asks whether to remove them. It tells you how many would be removed and how many stay. Click **OK** to remove them, or **Cancel** to keep them. Records you added by file or by hand are never touched, and someone who also came from another source is kept. Removal can't be undone. If it would remove most of your Raiser's Edge records, the message warns you — check that you connected the right environment before you agree. See [Data refreshes](../data-refreshes.md) and [Managing connections](../managing-connections.md).

Storyraise refreshes your Blackbaud authorization automatically; if it ever fully expires, just click **Connect** again.

## Send engagement to Raiser's Edge

On the connected Raiser's Edge NXT row, choose **Send to Raiser's Edge** to configure write-back:

- **Where to write it** — **Action** logs a completed action on the constituent timeline; **Custom fields** writes engagement into constituent custom fields (you map each RE custom field category to a metric: opens, reports, minutes, link clicks, engagement score, returning visitor, or last open).
- **Action summary** — the summary shown on each action. Defaults to *Storyraise report engagement*.
- **Action category** — **Email**, **Mailing**, **Phone Call**, **Meeting**, or **Task/Other**.
- **Assign the action to each donor's fundraiser** — optionally assign each action to the constituent's fundraiser, so the right person sees it.
- **Minimum engagement to send** — **Everyone with any activity**, **Opened a report (1★+)**, **Engaged — read in depth (2★+)**, or **High intent — clicked a link (3★)**.

Click **Save** to keep the settings, or **Save & send now** to send right away. Once saved, engagement is also sent on every scheduled sync while Auto-sync is on.

Each donor gets **one** Storyraise action, updated in place as their engagement changes — no duplicates pile up on the timeline. If someone deletes that action in Raiser's Edge, the next send creates a fresh one. Only constituents who came from Raiser's Edge NXT and have recorded engagement are sent.

Sign in with a Blackbaud account that has permission to add actions (or edit custom fields) on constituent records.

## Embedding Blackbaud donation forms

Beyond constituent data, you can embed a Blackbaud donation form inside a report: add the donation form element in the builder and paste your **Donation Form URL** from Blackbaud. Readers can give without leaving your report.

## Troubleshooting

- **Authorization errors** — reconnect via the **Connect** button, using a Blackbaud account with access to your lists.
- **Missing constituents** — check that they're in the synced list and have an email address in RE NXT.
- **Your organization's environment isn't offered, or Blackbaud says the application isn't connected** — the Storyraise app hasn't been enabled in your environment yet. Ask an environment admin to follow **Before you connect** above, then click **Connect** again.
- **Connected to the wrong environment** (for example **SKY Developer Cohort**) — open the connection's menu, choose **Disconnect** (leave **Also delete the data it synced** unticked unless you want those records gone), then click **Connect** and pick your organization's environment.

More help: [Troubleshooting sync issues](../troubleshooting-sync-issues.md).
