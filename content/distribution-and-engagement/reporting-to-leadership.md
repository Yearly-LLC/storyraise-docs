---
title: Reporting your numbers to leadership
section: Sharing & Analytics
keywords: export, board report, CMO, leadership, metrics, UTM, google analytics, GA4, data export, quarterly, comparison, benchmark
status: draft
last_reviewed: 2026-12-01
---

# Reporting your numbers to leadership

At some point someone asks for the numbers in a deck. This page covers what you can get out of Storyraise, what you can't, and how to build a defensible summary from what's available.

## What you can get out today

| You want | Available? | How |
|---|---|---|
| A narrative summary of a report's performance | **Yes** | **The Story** — a plain-English PDF summary. See [Analytics overview](analytics-overview.md) |
| Per-constituent engagement | **Yes** | In the dashboard, and as a CSV from **All Constituents by Engagement** — see [Analytics overview](analytics-overview.md) and [Tracking engagement](tracking-engagement.md) |
| Poll and quiz results as data | **Yes** | **Download CSV** on the report's **Poll Results** tab (**Polls & Quizzes** when the report has a quiz) in Analytics — see [Adding a poll](../building-reports/adding-a-poll.md) and [Adding a quiz](../building-reports/adding-a-quiz.md) |
| Form responses as data | **Yes** | CSV export from the collection — see [Managing responses](../storyraise-collect/managing-responses.md) |
| The report's analytics as a file | **Yes** | **Export** on **The Numbers** downloads a PDF (headline numbers, visits, locations, clicks, and your constituents) or a CSV (locations, and every constituent ranked by engagement with % read and sessions). **Label constituents by** names people by any field. See [Analytics overview](analytics-overview.md) |
| Reader likes and private notes | **Yes** | **Download CSV** on the **Reader Feedback** tab — see [Reader likes and comments](likes-and-comments.md) |
| Email open and click rates | **No** | Not available; see [Email distribution](email-distribution.md) |
| Engagement written back to your CRM | **Salesforce and Raiser's Edge NXT** | Optional, opt-in write-back — see [Salesforce](../crm-and-data/integrations/salesforce.md) and [Raiser's Edge NXT](../crm-and-data/integrations/blackbaud-raisers-edge-nxt.md) |

<!-- TEAM REVIEW: the analytics export now exists (The Numbers > Export, PDF/CSV, and
     All Constituents by Engagement > Export CSV) and is documented above. Still open:
     whether there is an analytics API, whether UTM parameters can be appended to a
     report URL alongside ?for=, and whether a GA4 or GTM tag can be added to a
     published report; all are currently unanswered anywhere. -->

## Define your metrics before you present them

Numbers that aren't defined get challenged in the room. Two worth being precise about:

**Views are activity, not people.** [Understanding report metrics](understanding-report-metrics.md) describes Views as the clearest read on whether distribution worked — how many people arrived. It isn't a count of unique individuals: one person who opens the report three times adds three Views. For a count of people, use **Constituents Opened**, which comes from personalized links.

**The Engagement Score is relative, not absolute.** It's benchmarked against the median reading time among identified constituents *on that report*. That makes it useful for ranking readers within one report and misleading if you compare it across reports or against last year — every report is scored against its own median. If you put it in a deck, say what it's relative to.

**Named engagement is a conversation starter, not proof.** A forwarded personalized link is attributed to the original recipient, so "Maria read it for six minutes" may mean Maria's colleague did. [Tracking engagement](tracking-engagement.md) is explicit about this, and it's better to say it yourself than have someone discover it later.

**Location is approximate.** Read regions, not cities.

## A quarterly summary that holds up

Built only from what's actually available:

1. **Reach** — Views (and, for personalized sends, Constituents Opened), with the caveat above stated once.
2. **Depth** — time spent and how far through the report people got, as a measure of whether the content held.
3. **Named engagement** — how many identified constituents engaged, and the list of who, for follow-up. This is the number that matters most to fundraising leadership and it's the one Storyraise is strongest on.
4. **Action** — clicks on your donate or contact calls to action.
5. **What you did about it** — who was followed up with and what happened. See [Acting on analytics](acting-on-analytics.md).

Point 5 is the one that changes the conversation. Most channel reporting stops at reach; this product's advantage is that it tells you which named people to call.

## What to say about channel attribution

Views are not currently broken down by source, so you can't split "arrived from email" from "arrived from LinkedIn" inside Storyraise. If channel attribution matters to your leadership, either:

- Publish separate report links per channel so each has its own numbers, or
- Track the click side in the tools you already own — your email platform's click stats and your social scheduler's link stats — and treat Storyraise's numbers as what happened *after* the click.

## Related

- [Analytics overview](analytics-overview.md) — what the dashboard shows
- [Understanding report metrics](understanding-report-metrics.md) — what each number means
- [Acting on analytics](acting-on-analytics.md) — turning engagement into follow-up
- [Analytics exclusion](analytics-exclusion.md) — keeping your own team out of the numbers
