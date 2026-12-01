---
title: Donor lists and honor rolls
section: Building Reports
keywords: donor list, honor roll, recognition levels, giving levels, donor wall, anonymous donor, listed as, deceased, joint names, acknowledgment, thank you
status: draft
last_reviewed: 2026-12-01
---

# Donor lists and honor rolls

The **Donor List** block acknowledges and celebrates your contributors — see [Adding sections](adding-sections.md). For many readers it's the first page they look for, and it's the one place in a report where a small mistake costs you a phone call.

## Getting names in

A **Donor List** block has a heading, a subheading, and a list of names, one per line. Click into the list and type or paste your names — there's no CSV import or automatic sorting, so get the list in order before you paste it. Under the block's settings, **Number of Columns** spreads the names across 1 to 5 columns. **Column Spacing (px)** sets the gap between columns, and **Left Padding (px)** and **Right Padding (px)** add space at the sides of the list.

Recognition levels aren't a built-in grouping. Add one Donor List block per level and use each block's heading for the level name (for example, "Gold Donors — up to $20,000").

<!-- TEAM REVIEW: still open — (1) does pasting from Excel/Google Sheets keep one name per line, or does it bring table formatting with it? (2) is there a practical row limit, and how does a 400-name list behave on mobile and in the PDF export? Evidence for the paragraphs above: public/blocks/scenes/donor-list.js (names are a plain <p> with <br> line breaks; data-columns trait 1-5; header h3/h2). -->

## Getting the names right

This is the part worth slowing down for. Before a donor list goes anywhere near publish:

- **Anonymous donors.** Anyone who asked to be anonymous must not appear. If your CRM flags this, check the flag — don't rely on memory. Consider a line at the end of the relevant level: *"and 12 donors who wish to remain anonymous."*
- **"Listed as" preferences.** Many donors want to appear differently from how their record reads — a couple listed jointly, a family foundation, a maiden name, initials. Use the recognition name, not the record name.
- **Joint and household gifts.** *Mr. and Mrs.* conventions vary and increasingly annoy people. Follow whatever your organization has agreed, and apply it consistently.
- **Corporate and foundation names.** Check the legal name and the punctuation. *The Smith Foundation* and *Smith Foundation* are different organizations to the person who runs one.
- **Deceased donors.** Decide in advance whether to include them and how — many organizations use a symbol with a key, or a separate memorial section. Check with anyone who might be reading before you publish.
- **Spelling and accents.** Names with accents, hyphens, and capitalisation inside them (*McAllister*, *van der Berg*, *O'Neill*) are the ones that get flattened.

## Choosing levels

Recognition levels are an editorial decision more than a design one:

- Fewer levels read better. Four or five bands is usually plenty.
- Give the bands names people can say out loud, and put the range next to the name if you use one.
- Order within a level is almost always alphabetical by surname. Anything else invites questions.
- Consider whether you want dollar ranges published at all. Some organizations list levels by name only.

## Layout

- A long list in one narrow column scrolls forever on a phone. Break it by level, with a heading for each.
- On the [PDF export](../distribution-and-engagement/pdf-export.md), each block starts its own page, and a very long list continues onto extra pages, with its heading repeated as "(continued)". Splitting the list into one block per recognition level gives you control over where the breaks land.
- Set the names at a comfortable reading size. This is the section people scan for their own name and their friends' names, not body copy to be read through.

## Before you publish

- [ ] Anonymous donors removed, and accounted for if you're counting them
- [ ] "Listed as" preferences applied
- [ ] Spellings checked against the CRM, not typed from memory
- [ ] Deceased donors handled the way your organization has agreed
- [ ] Someone other than you has read the whole list
- [ ] Checked on a phone and in the PDF

## Related

- [Adding sections](adding-sections.md) — the Donor List block among the others
- [What goes in an annual report](../getting-started/what-goes-in-an-annual-report.md) — where the list sits in the whole
- [PDF and print](../distribution-and-engagement/pdf-export.md) — how a long list breaks across pages
