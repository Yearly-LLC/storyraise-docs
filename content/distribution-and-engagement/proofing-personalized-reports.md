---
title: Proofing a personalized report
section: Sharing & Analytics
keywords: proof, preview, test, check before sending, merge tag, blank field, salutation, major donor, stewardship, quality check
status: draft
last_reviewed: 2026-12-01
---

# Proofing a personalized report

Before a report that carries a donor's name — or their gift — goes out to a few hundred people, you want to see exactly what they'll see. This page is the check to run first.

> **Tip:** Prefer to see it? [Watch the two-minute tour and explore the interactive demo](/personalization/): import donors, add variables and Show When content, then preview the report as two different donors.

The stakes are asymmetric. A typo in body copy is forgettable; a wrong salutation or a wrong amount in front of a major donor is a phone call from a board member.

## Preview as a constituent

You don't need a live link to see what one person sees. On the Precision plan:

- **In the builder**, open **Preview**, choose **Open web preview**, and click **Previewing as** to pick a constituent. This shows your unpublished edits, so you can proof before you publish. **PDF preview** in the same bar shows the print version for that person.
- **Preview as a Constituent** under **Tools** in the dashboard shows a published report as one reader sees it, and can put two readers side by side (or a reader next to **Someone with no personalized link**). Switch **Version** to **Draft** to check your unpublished edits.

Two other tools under **Tools** help before a big send: **Report Preflight** checks a published report for unresolved merge tags, broken links, and missing descriptions, and **Data Health** (Precision plan) finds constituents with missing or invalid emails and incomplete fields.

## Open the report as a specific constituent

A personalized link renders the report as it will appear for one person:

```
https://your-organization.yearly.report/your-report?for=maria@example.com
```

Substitute a real constituent's email and open it. That's what they'll see. See [Personalized links](personalized-links.md) for how the links are built.

> **Check the `?for=` sits before any `#`.** If the URL has a section anchor, `?for=` must come before it or the personalization is silently dropped and everyone gets the same generic report. This is the most common mistake in a personalized send.

## Proof against the worst records, not the best

Testing with your own record proves very little — your data is complete. The failure modes live in the incomplete records:

- **A constituent with no first name.** What does the greeting look like?
- **A constituent missing whatever field you merged.** [Best practices](../resources/best-practices.md) warns that a missing field means an awkward blank — look at exactly how awkward.
- **A very long name or organization name.** Does it wrap or overflow?
- **Someone with an unusual character in their name** — an accent, an apostrophe, a hyphen.
- **The plain link with no `?for=` at all.** Someone will open it. Make sure it reads sensibly.

Pick four or five real records that break in different ways and open the report as each.

For the whole list at once, generate your links with **Generate Report Links** (under **Tools**). Its **Check before you send** card counts how many people have data for this report, flags anyone who would get an empty letter or a half-empty report, and lets you **Leave them out** of the download. See [Personalized links](personalized-links.md).

## Check the numbers, not just the names

If the report merges giving data — an amount, a level, a fund name, a date — proof that separately and harder:

- Is the amount formatted the way you'd write it in a letter, or is it raw?
- Is the date readable?
- Does the figure match what the donor believes they gave? A pledge, a matched gift, or a gift made by a family foundation can all read as surprising to the person named.

## Keep your proofing out of the numbers

Opening the report a dozen times while checking it will show up in analytics as engagement, under the name of whichever constituent's link you opened. Proof through **Preview as a Constituent**, which is never counted, or add `/nr` straight after the report name in any link you open or send to reviewers:

```
https://your-organization.yearly.report/your-report/nr?for=maria@example.com
```

See [Analytics exclusion](analytics-exclusion.md) for the team link and where to copy it.

## A word on forwarding

A personalized link renders that constituent's merged data for anyone who opens it. If your report includes giving amounts or capacity-related fields, a forwarded link hands a third party private information about the original recipient.

Two practical rules:

- Don't merge sensitive financial detail into a report you expect to be forwarded or posted.
- Treat a personalized link as confidential correspondence, and say so when you send it.

See the privacy note in [Personalized links](personalized-links.md).

## The pre-send checklist

- [ ] Opened the report as at least four real constituents, including incomplete records
- [ ] Opened the plain link with no `?for=`
- [ ] Ran **Check before you send** and decided what to do about anyone without data
- [ ] Every merged number checked for formatting and accuracy
- [ ] `?for=` placed before any `#` in the URL you're actually sending
- [ ] Reviewers sent team links (`/nr`), not live links
- [ ] Read on a phone, not just a laptop
- [ ] Someone other than the author has read it

## Related

- [Personalized links](personalized-links.md) — building the links
- [Analytics exclusion](analytics-exclusion.md) — keeping internal views out
- [Email distribution](email-distribution.md) — sending the finished thing
