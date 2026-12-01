---
title: Frequently asked questions
keywords: pdf, print, board, questions, help, troubleshooting, photo credits, unsplash, chat, support, likes
section: Best Practices & Reference
status: draft
last_reviewed: 2026-12-01
---

# Frequently asked questions

Quick answers to the questions we hear most. Each links to a fuller guide.

## Reports

**Do my readers need a Storyraise account?**
No. Published reports are regular web pages — readers just open the link on any device. No login, app, or download.

**Can I edit a report after publishing?**
Yes. Keep editing in the builder; your changes stay private until you click **Republish**. Readers always see the last published version. See [Publishing and sharing](../getting-started/publishing-and-sharing.md).

**What does my report's link look like?**
`https://your-organization.yearly.report/your-report` — based on your organization and the report's title.

**Can I put a report on my own website?**
Yes — the Share menu provides embed code (standard and fullscreen iframe variants). See [Sharing reports](../distribution-and-engagement/sharing-reports.md). Embedding somewhere with accessibility requirements? See [Accessibility at Storyraise](accessibility.md).

**Is Storyraise accessible / does it meet WCAG?**
Reports include built-in accessibility features, and how you build a report affects its accessibility too. See [Accessibility at Storyraise](accessibility.md) for what's built in, authoring guidance, and how to request a formal accessibility statement or VPAT.

**Can I get a PDF of my report?**
Yes. **Get PDF** in the Share menu provides a PDF of a published report, and **Preview → Open PDF preview** in the builder works before you publish. Each block starts its own page in the export, and long blocks continue onto extra pages — see [PDF and print](../distribution-and-engagement/pdf-export.md).

**What is the "Photo credits" link at the bottom of my report?**
It appears on any page that uses a free stock photo from Unsplash, which you can add from the builder's **Assets** tab. Unsplash's license asks that photographers be credited, so the link lists them. It can't be turned off; to remove it from a page, replace the Unsplash photos on that page with your own. See [Images and videos](../building-reports/images-and-videos.md).

**Can readers react to my report?**
Yes, if you turn it on. Readers can like a report and send your team a private note — see [Reader likes and comments](../distribution-and-engagement/likes-and-comments.md).

**The builder keeps logging me out, or a report won't load images and fonts on our network. Why?**
This is almost always a strict firewall or content-inspection proxy — common on school, hospital, and corporate networks — blocking the services Storyraise relies on. Test it in 30 seconds by opening the link on your phone over cellular: if it works there, it's the network. See [Network requirements and troubleshooting](network-requirements.md) for the exact allowlist to give your IT team.

## Constituents and personalization

**Which CRMs does Storyraise connect to?**
A lot of them — through the [Connections tab](../crm-and-data/connections-overview.md): Raiser's Edge NXT, Bloomerang, Salesforce, Virtuous, CiviCRM, Slate, Ellucian, Little Green Light, DonorPerfect, Neon CRM, and Funraise, plus giving platforms (Givebutter, Donorbox, Fundraise Up) and Mailchimp. Anything else works via CSV export/import. See [Supported integrations](../crm-and-data/supported-integrations.md).

**How does personalization work?**
Add merge tags like `@@first_name@@` to your report, then share each constituent's personalized link (their email appended as `?for=`). Their data fills in when they open it. See [Personalized links](../distribution-and-engagement/personalized-links.md).

**Why is a merge tag showing up blank?**
That constituent is missing the field. Check their record in your Constituents list and fill the gap in your CRM or CSV, then re-sync. See [Troubleshooting sync issues](../crm-and-data/troubleshooting-sync-issues.md).

**Does Storyraise change data in my CRM?**
Not unless you ask it to. Importing is read-only — Storyraise pulls constituent records in and doesn't change them. Two integrations offer optional engagement write-back: [Salesforce](../crm-and-data/integrations/salesforce.md) can log a completed Task on a Contact or update Contact fields you map, and [Raiser's Edge NXT](../crm-and-data/integrations/blackbaud-raisers-edge-nxt.md) can log a completed action on the constituent timeline or write custom fields. Each donor gets one Task or action, kept up to date as their engagement changes. Write-back stays off until you configure it.

## Analytics

**Why are my numbers lower than last year?**
They're more accurate. The old counter included repeat page loads from the same person; the new one counts people. Nothing about your performance changed. See [Analytics overview](../distribution-and-engagement/analytics-overview.md).

**Why does my older report look empty?**
It was published before the new engine and only ever recorded a running total. Open **The Story** tab, which is written for exactly this case. See [Analytics for older reports](../distribution-and-engagement/analytics-for-older-reports.md), and contact support if you'd like us to look at recovering more.

**Can I see exactly who opened my report?**
Only for constituents who opened a personalized link — they appear by name. Visitors using the public link are counted but stay anonymous. See [Personalized links](../distribution-and-engagement/personalized-links.md).

**Do my own team's views count in report metrics?**
Not when they use the team link: your report link with `/nr` on the end. Copy it from **Share** (**Copy team link**), or tick **Sending to my team** when you make a personalized link. A plain or personalized link without `/nr` is counted like anyone else's visit. See [Analytics exclusion](../distribution-and-engagement/analytics-exclusion.md).

**I opened my own report to test it and nothing happened.**
If you opened it through **View Link** on the dashboard, the **View report** button after publishing, or a team link, that's expected: those visits aren't recorded.

**How fresh is the data?**
A report's Analytics tab is near-live. Home tab cards refresh overnight, covering activity through the previous night.

**What do the stars mean?**
How much attention someone gave *this report* compared with everyone else who read it. One star is above-average reading time; two stars means they also read half of it; three stars means they also took an action. See [Understanding report metrics](../distribution-and-engagement/understanding-report-metrics.md).

## Account and team

**Can my colleagues work on reports with me?**
Yes — invite them to your organization with an invite link. Sections lock while a teammate edits them, so you won't overwrite each other. See [User roles and permissions](../getting-started/user-roles-and-permissions.md).

**Who can see my drafts and data?**
Only members of your organization. Publishing exposes the report itself at its public link — never your dashboard, drafts, or constituent data.

## Still have a question?

[Contact our support team](https://storyraise.com/support) — we're happy to help. In the builder, **Need live support?** in the app menu (**☰**) opens a chat with our team; on the dashboard, the chat button sits in the corner. Outside our team's hours, an AI assistant answers chats first from this help center and passes anything it can't solve to the team, who follow up by email.

<!-- TEAM REVIEW: the assistant's hours are a server setting (_chat_assistant/config mode, "after_hours" per PR #418: live outside weekdays 9 AM-5:30 PM ET, plus holiday mode). Update this line if the mode changes. -->
