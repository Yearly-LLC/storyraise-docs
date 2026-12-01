---
title: Navigation options
keywords: menu, table of contents, section menu, menu title, previous next, slim bar, standard, right-to-left, rtl, subsections, who sees it, hide section, section thumbnail, tiles
section: Building Reports
status: draft
last_reviewed: 2026-12-01
---

# Navigation options

Published reports come with built-in navigation so readers can jump straight to what interests them — or simply scroll from top to bottom. This page covers what you can control.

## How report navigation works

Your report's **table of contents** — the ordered list of its sections — drives a navigation menu in the published report:

- On desktop, readers see a menu of your sections.
- On mobile, the menu always collapses into a menu button at the top right of the screen.
- The current section is highlighted as readers move through the report.
- [Subsections](adding-sections.md) are indented under their section, on desktop and on phones.

You don't build this menu by hand; it follows your sections automatically. Renaming or [reordering sections](reordering-sections.md) updates it.

## Section titles and pictures

Each section's title is its label in the navigation menu. Keep titles short and scannable — "Our Impact" navigates better than "A Look Back at Everything We Accomplished Together This Year."

To rename sections and change their pictures, open **Report settings** (the gear in the top bar) and go to the **Sections** tab. Click a section's picture to change it, or type a new name. You can also use the pencil on a section's thumbnail in the left bar (**Edit name**, **Add/edit thumbnail**).

A section without a picture shows a numbered tile in your brand colors in the reader's menu and in the previous / next links — "2" for the second section, "2.1" for its first subsection. Add a picture any time and it replaces the tile.

## Navigation settings

Open **Report settings** and go to the **Navigation** tab:

![Report settings on the Navigation tab: Show the section menu switched on, a Menu title field reading Sections, Where it sits on desktop with Top, Left, Right and Bottom, Previous / next links with Standard and Slim bar, and a Right-to-left layout switch](/assets/img/howto/report_settings_navigation.png)

- **Show the section menu** — turn the menu off entirely, on both desktop and mobile.
- **Menu title** — the label on the menu. Leave it blank for "Sections"; some reports prefer "Table of Contents."
- **Where it sits on desktop** — **Top**, **Left**, **Right**, or **Bottom**.
- **Previous / next links** — the links at the bottom of every section. **Standard** shows two large image cards; **Slim bar** is one short strip with small thumbnails. Most templates in the gallery start with **Slim bar**; new starter and empty reports start with **Standard**.
- **Right-to-left layout** — for languages like Arabic and Hebrew. It puts section thumbnails on the right.

Changes save as you make them. Republish to apply them to your live report.

## Showing a section to some readers only

On the **Precision** plan, the **Sections** tab has a **Who sees it** button beside each section. Use it to show a section only to some constituents — for example, people who gave to a particular fund:

1. Click **Who sees it** on the section.
2. Under **Show section when…**, enter the **Variable** — a merge tag for a field on your constituent records, such as `@@fund_name@@`. Pick a **Condition** (**is**, **is not**, or **contains**) and type the **Matching value**. Separate several values with commas to match any of them.
3. Click **Done**.

Leave it blank and the section shows to everyone. When a reader doesn't match, the section is left out of their report and their menu. The rule is checked against the reader's own record, so it's meant for readers on a [personalized link](../distribution-and-engagement/personalized-links.md) — check it with **Preview as** before you send.

## Tips

- **Aim for 5–9 menu items.** If your report has fifteen sections, consider combining the supporting ones, or make them subsections, so the menu shows just the landmarks.
- **Check the mobile menu.** Long section titles truncate sooner on phones — preview in mobile view. See [Mobile optimization](mobile-optimization.md).
