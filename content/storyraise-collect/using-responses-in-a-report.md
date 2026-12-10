---
title: Using responses in a report
section: Storyraise Collect
keywords: repeater, data tab, repeating parts, testimonial, collection, story into report, quotes, from form to report, precision plan
status: draft
last_reviewed: 2026-12-01
---

# Using responses in a report

Collecting stories is only half of it. This page traces one story from submission to a published report.

> **Tip:** Prefer to see it? [Watch the walkthrough and explore the interactive demo](/collect-stories/): build a form, collect stories and photos, and show each donor the stories their gift supports.

There are two ways to get collected material into a report: copy it in by hand, which works on any plan, or connect a section to the collection with the builder's **Data** tab, which keeps the report in step with the responses.

## Before you start

Tidy the response first. Raw submissions are rarely publishable as-is:

- Fix spelling and trim the quote to its strongest two or three sentences
- Check the [consent record](consent-and-permissions.md) — story, image, and name are separate permissions
- Confirm how the person wants to be credited
- Tag the response to the constituent it came from — click its **Constituents** cell in the [response table](managing-responses.md) — so you know whose story is whose later

## Option 1 — copy it into a Testimonial block

Works on every plan, and is the right choice for a handful of hand-picked stories.

1. Open the response in your collection and copy the quote you want.
2. In the report builder, add a **Testimonial** block — see [Adding sections](../building-reports/adding-sections.md).
3. Paste the quote, add the attribution the person agreed to, and add their photograph if they consented to it.

There is no automatic "insert from collection" picker for Testimonial blocks; this is a copy-and-paste workflow. For two or three stories in an annual report, that's usually the right amount of control anyway.

## Option 2 — connect a section to the collection

Better when you have many similar items — quotes, participants, project summaries — and you'd rather not paste each one. It's built for personalized reports: each donor sees the stories connected to them, such as the students their scholarship supports.

> **Plan requirement.** The **Data** tab needs a **Precision** plan. Without it, Option 1 is your route.

1. Lay out one item the way you want every item to look — for example, a quote card with `[quote]`, `[first name]`, and `[class year]` as placeholders.
2. Open the builder's **Data** tab, tick your collection under **Collections**, and click **Review the setup**.
3. Check that each placeholder points at the right column, and that the block is listed under **Repeating parts**. Use **Change matching** to say which stories belong to which reader — for example, stories whose fund matches the donor's fund.
4. Click **Apply**, then preview the section as a few constituents.

The full walkthrough is in [Filling a section from your data](../building-reports/connecting-data-to-a-section.md).

The repeating part reads the collection each time someone opens the report, so responses you add, edit, or delete show up in the published report without republishing.

### Fine-tuning which responses repeat

The Data tab sets up which items belong to which reader. For more control — a filter on another column, a sort order, or a maximum number of rows — select the repeating part on the canvas, open its **Use Data** tab, and pick the collection under **Select a Collection**. Then, under **Repeat When..**, set the rule that decides which rows appear:

- **Pick a column to check** — the column to test.
- **Select Condition** — **is**, **is not**, **contains**, **does not contain**, **is one of** (comma-separated values), **greater than**, **greater than or equal**, **less than**, or **less than or equal**.
- **Enter the value to look for** — the value to compare against. It can be a merge tag such as `@@email@@`, so each reader sees only their own rows.

**Sort and Limit** sets the order (**Sort by column**, **Sort direction**) and a maximum number of rows.

> **A repeating part with no Repeat When rule shows nothing.** If the value is blank, or is a merge tag that has no value for this reader, it's removed from the page rather than listing every row. To show every response, give it a rule every row passes — for example, **is not** with a value no row has in that column.

**is** is an exact match, and it's case-sensitive: `Volunteer` doesn't match `volunteer`. **Case-insensitive matching** (on by default) applies to **contains** and **does not contain** only, so use **contains** when capitalization in your data varies.

<!-- TEAM REVIEW: this is the headline promise of Collect ("your annual report
     writes itself from real voices") and it is currently documented in one line
     in adding-sections.md. To finish this section we need:
       1. RESOLVED 2026-12-01: new repeaters are made in the builder's Data tab
          (Precision); the Repeater block/element is hidden from the palettes.
          Documented in building-reports/connecting-data-to-a-section.md.
       2. RESOLVED 2026-10-28: it binds to a filtered view (Repeat When rule,
          documented above; report.js expandRepeatersPass + fetch_collection).
          Still open: whether responses can be excluded individually.
       3. RESOLVED 2026-10-15: live, not a snapshot. The published reader's
          fetch_collection (public/js/report.js:5068) calls report_collection at
          view time, which returns the collection's current responses.
       4. Whether photographs uploaded through a form can be used in the report,
          and how they are referenced. No page currently says where uploaded
          files land.
     Until item 4 is answered this page says nothing about form photos in Option 2. -->

## Photographs submitted through a form

<!-- TEAM REVIEW: no page in the knowledge base states where files uploaded
     through a Collect form are stored, or whether they can be reused as report
     imagery. Storytelling teams collect photos specifically to publish them, so
     this is a real gap. Document and replace this placeholder. -->

If you collected photographs alongside stories, check the consent record before using them — agreeing to share a story is not the same as agreeing to appear in a photograph.

## Keeping the story true

The person who wrote it is not in the room when you edit it. A few habits that keep the result honest:

- Trim, don't rewrite. If you find yourself improving their phrasing, you're writing your own copy in their voice.
- Don't merge two people's stories into a composite and present it as one person's.
- If you use AI to help draft surrounding copy, keep the quoted material untouched — see [AI content generation](../building-reports/ai-content-generation.md).
- Send the person the published link. It's the difference between a subject and a participant.

## Related

- [Managing responses](managing-responses.md) — reviewing and tidying submissions
- [Consent, releases, and dignity](consent-and-permissions.md) — what you're allowed to publish
- [Adding sections](../building-reports/adding-sections.md) — the Testimonial block
- [Filling a section from your data](../building-reports/connecting-data-to-a-section.md) — the Data tab
