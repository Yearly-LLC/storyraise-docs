---
title: Filling a section from your data
section: Building Reports
status: draft
keywords: data tab, connect data, personalize, personalization, placeholder, repeater, repeating, collection, funds, gifts, review the setup, apply, preview as, precision plan, use data
last_reviewed: 2026-12-01
---

# Filling a section from your data

The builder's Data tab fills a section with each reader's own details, and repeats parts of it for lists like the funds a donor supports. Precision plan.

> **Plan requirement.** The **Data** tab is part of the **Precision** plan. On other plans the sidebar shows only **Blocks** and **Assets**.

## What it does

Write the section the way you'd write it for one person, with placeholders in square brackets where their details go:

> Thank you, [first name]. Your gift to [fund name] helped 40 students this year.

The **Data** tab matches each placeholder to a field in your constituent data. When a placeholder comes from a list where one person can have several items — funds, gifts, scholarships — it sets up a **repeating part**, so the block shows once for each of that reader's items.

Readers see their own details only when they open the report through their [personalized link](../distribution-and-engagement/personalized-links.md).

## Before you start

- **Your constituents need to be in Storyraise.** See [Importing constituent data](../crm-and-data/importing-constituent-data.md).
- **Lists like funds or gifts live in collections.** Bring them in with **Data Mapping** (under **Tools** on the dashboard) or by [syncing data to collections](../crm-and-data/syncing-data-to-collections.md).

## Step 1: Data

1. Open the section you want to personalize and type your placeholders, such as `[first name]` or `[fund name]`.
2. Open the **Data** tab in the sidebar. A number on the tab shows how many things in the section still need setting up.
3. Check what the section will use:
   - **Constituent info** is always included.
   - Under **Collections**, the ones this section uses are already ticked. Tick any others you need, or use **Find a collection**.
4. Click **Review the setup**.

![The Data tab on step 1 of the Data, Review, Check steps: "This section has 2 fields to fill in, like First name and Last name", Constituent info marked Always on, a Collections list with two unticked collections, and a Review the setup button](/assets/img/howto/data_tab.png)

If a placeholder isn't in your data yet, the panel lists it under **Not in your data yet** with a link to **Open Data Mapping**. Add the data there, then click **Check again** — or carry on and decide what to do with it in the next step.

## Step 2: Review

The review shows what each placeholder will become before anything changes.

- **Needs your answer** asks about placeholders Storyraise isn't sure of, such as "Is this the constituent's **fund name**?" Choose **Yes, use** the suggested field, **Pick another**, **Leave as typed**, or **Remove it**.
- **Fields** lists each placeholder (**In your text**) and the field it **Shows**.
- **Repeating parts** lists the blocks that will repeat, marked **New** or **Already set up**, with an example of what one reader will see. Click the target icon to find one on the canvas.
  - **Change matching** sets which items belong to each reader — for example, *Show funds whose Constituent ID **matches** the constituent's Storyraise ID*. Use **is listed in** when the reader's field holds a list of values, like `F001, F002`.
  - **Shown empty when none** / **Hidden when none** decides what a reader with no items sees. Click it to switch.

When it looks right, click **Apply**.

## Step 3: Check

Storyraise confirms **Applied to your draft. Nothing sent or published.** If something's wrong, click **Undo**.

Then check it as real people:

- Under **Preview as**, search for someone by name or email, or step through people with the arrows. **Open in a new tab** opens the report as that person.
- Turn on **Show [name]'s values on the canvas** to see their details in place. Editing pauses while it's on.

Click **Done for now**, or **Next** to set up the following section. [Republish](../getting-started/publishing-and-sharing.md) when you're ready for readers to see it.

## Changing a section you set up earlier

Open the **Data** tab on that section again. The review shows the existing repeating parts as **Already set up**, and you can change their matching and apply again.

To undo the repeating entirely, click **Remove these repeating parts…** and confirm. The text and fields stay; the blocks just show once, to everyone.

For finer control over one repeating part — its filter, sort order, or a maximum number of items — select it on the canvas and open its **Use Data** tab.

> **Where did the Repeater block go?** New repeating parts are made in the **Data** tab, so the **Repeater** block and the **Repeater** element are no longer in the Blocks panel or the Insert bar. Repeaters already in your reports keep working and stay editable.

## Related

- [Personalized links](../distribution-and-engagement/personalized-links.md)
- [Proofing a personalized report](../distribution-and-engagement/proofing-personalized-reports.md)
- [Using responses in a report](../storyraise-collect/using-responses-in-a-report.md)
- [Finding and adding blocks](block-library.md) — including blocks that change for each reader
