---
title: Building an email
section: Sharing & Analytics
status: draft
keywords: storyraise send, email editor, email builder, compose, template, blocks, columns, row, image, button, merge tags, personalize, drafts, preview, newsletter, appeal, thank you
last_reviewed: 2026-12-14
---

# Building an email

The **Storyraise Send** editor is where you write and design an email: pick a template or start blank, add blocks of text, photos and buttons, lay them out in columns, and personalize them for each person. When it looks right, click **Review & send** to choose recipients and send it. See [Sending an email](sending-an-email.md).

<!-- TEAM REVIEW: verified against storyraise-mail main (babdff3, #23) on 2026-12-14. Screenshots
     and clips are from the QA org with demo constituents, demo lists and demo drafts swapped in
     client-side; sends were faked. Product notes from writing this page:
     - Preview's subject line shows @@first_name@@ unresolved even with a recipient picked
       (the body resolves). /send/ Preview doesn't show the subject at all.
     - The email footer reads "You're receiving this mail from <org slug>", not the org's name.
     - Templates tab empty state says "Save Current"; the button is "Save template". -->

![The Storyraise Send editor: the top bar with Back to dashboard, Manage messaging, Preview, Review & send and Sent messages; the email in the middle with its toolbar of blocks above it; the Edit, Drafts and Templates tabs on the right](/assets/img/howto/send_builder_overview.png)

## The editor at a glance

- **The top bar.** **Preview** shows the email as a recipient will see it. **Review & send** takes it to the send steps. **Sent messages** opens what you've already sent.
- **The toolbar** above the email. On the left, the draft's name, which you click to rename. Then a button for each kind of block, and **Columns**. On the right, **Resize editor**, **Undo**, **Redo**, and **@** for merge tags.
- **The sidebar.** **Edit** holds the settings for the block you've selected. **Drafts** lists your organization's emails in progress, and **Templates** is where you start from a design.

Your email saves itself as you work, so there's no Save button.

## Ways to start

- **From a template.** Open **Templates** in the sidebar and click one. See [Starting from a template](#starting-from-a-template).
- **From a report.** Open a published report, click **Share**, and choose **Draft the email**. The email arrives with the report's cover and a personalized link for each recipient. See [Email distribution](email-distribution.md).
- **From a video.** Click **Send to constituents** on a Storyraise Video. If you already have a draft for that video, Send asks whether to **Open saved draft** or **Start new**. See [Sending, sharing, and downloading](../storyraise-video/sending-and-recipients.md).
- **From a sent email.** On a campaign in **Sent messages**, click **Re-use Message** to start a new email with the same content and recipients.
- **From scratch.** Click **Compose new message** at the top of **Drafts**, or pick the **Blank** template.

## Starting from a template

Open the **Templates** tab. **Official Templates** has eight designs to start from: **Blank**, **Thank-you Note**, **Fundraising Appeal**, **Newsletter**, **Announcement**, **Invitation**, **Impact**, and **Donor Report**. Each has placeholder text in brackets, such as **[Beneficiary Name]**, and empty image spaces for your own photos.

<img src="/assets/img/howto/send_template_impact.png" width="480" alt="The Impact template just after loading: a heading reading @@first_name@@, see the difference you've made; three [#] stats for individuals served, programs delivered and communities reached; an empty image space beside A story of impact, [How one life changed]; a quote from [Beneficiary Name]; a bulleted list; and a Continue your impact button">

If your current email has content, Send asks **Hold on a moment!** before replacing it. Click **Save & Load** to keep your email as a template first, **Yes Load** to replace it, or **No Thanks** to stay where you are.

### Your own templates

Made a design you'll want again, like a monthly newsletter layout? Under **Your Templates**, click **Save template** and give it a name. Your templates show up for everyone in your organization. Each one's **⋮** menu has **Rename** and **Delete**.

## Adding and arranging blocks

Click a block to select it, then click a block type in the toolbar. The new block goes right below the one you selected. You can also drag a block type from the toolbar to exactly where you want it.

<video controls preload="metadata" poster="/assets/img/howto/send-add-blocks-poster.jpg" src="/assets/img/howto/send-add-blocks.mp4"><track kind="captions" src="/assets/img/howto/send-add-blocks.en.vtt" srclang="en" label="English"></video>

- **Edit a block:** click it. Its settings open in the **Edit** tab.
- **Move a block:** drag it, or use **Move up** and **Move down** at the top of its settings. For text blocks, drag the grip that appears to the left of the block.
- **Delete a block:** click **Delete** at the top of its settings.
- **Undo a change:** **Undo** and **Redo** in the toolbar, or Ctrl+Z and Ctrl+Y (⌘Z and ⌘Y on a Mac).

To copy a block, add a new one of the same kind and set it up the same way. Only whole emails can be duplicated, from **Drafts**.

## The blocks

| Block | What it's for | Settings |
|---|---|---|
| **Text** | Paragraphs | Alignment, font, size, and bold, italic, underline. Highlight words to style just those. |
| **Heading** | Titles | The same as Text. |
| **List** | Bulleted, numbered, or lettered points | The same as Text, plus **Bullet**, **Number**, or **Alpha**. |
| **Quote** | A pull quote or testimonial | The same as Text. |
| **Link** | A line of linked text | The web address, the link text, alignment, font, size, and color. **Open Link** tests it. |
| **Button** | A call to action, like Give or Read more | The web address, the button text, alignment, background and text color, roundness, and outline. |
| **Image** | Photos and graphics | See [Images](#images). |
| **Divider** | Space, with an optional line | Height, and whether to show a line, with its thickness, color, width, and alignment. |
| **Social** | Icons that link to your social pages | Facebook, X, Instagram, YouTube, LinkedIn, and TikTok links; color or mono icons; size, spacing, and alignment. |
| **Columns** | Put blocks side by side | See [Columns](#columns). |

Fonts are limited to ones that look the same in every inbox: Arial, Courier New, Georgia, Helvetica, Palatino, Tahoma, Times New Roman, Trebuchet MS, and Verdana. Email programs don't load web fonts reliably, so a brand font could look different, or fall back to a default, for many of your recipients.

### Images

An empty image block offers **Upload an image** from your computer, **Your library** for images you've used before, and **Use a link** for an image already on the web.

![An image in a column selected, with the breadcrumb Email › Row › Column 1 › Image above the email and the Image settings: Move up, Move down, Delete, Move left, Move right; Image Source with Image URL and Select File; Size with Resize Image; Corners with Square, Soft, Round and Circle; and Link](/assets/img/howto/send_image_settings.png)

Select the image to change it:

- **Image Source:** paste a new **Image URL** or click **Select File**. Uploaded images are stored for you, so they keep working in every inbox.
- **Size:** click **Resize Image** and drag the handles. **Lock aspect ratio** is on, so the photo doesn't stretch.
- **Corners:** **Square**, **Soft**, **Round**, or **Circle**.
- **Link:** add a web address to make the image clickable. **Add a play button** draws a play icon on the image, which is handy for a thumbnail that links to a video.
- **Your Library:** pick from images you've uploaded before, or **Browse all**.
- **Alt Text:** a short description of the image, up to 125 characters. Screen readers read it aloud, and some inboxes show it when images are turned off.

## Columns

**Columns** puts text, photos, and buttons side by side. Click **Columns** in the toolbar and pick a layout: **1 : 1**, **1 : 1 : 1**, **2 : 1**, **1 : 2**, **4 up**, or **Image | text**. **Starter sections** add a ready-made **Footer** or **Card grid**.

![The Insert row picker: layouts 1:1, 1:1:1, 2:1, 1:2, 4 up and Image | text, then Starter sections Footer and Card grid](/assets/img/howto/send_row_picker.png)

Each column has its own **+ Add a block**. A column can hold any block except another set of columns.

<video controls preload="metadata" poster="/assets/img/howto/send-columns-row-poster.jpg" src="/assets/img/howto/send-columns-row.mp4"><track kind="captions" src="/assets/img/howto/send-columns-row.en.vtt" srclang="en" label="English"></video>

When you select a block inside columns, a trail above the email shows where you are, for example **Email › Row › Column 2 › Text**. Click **Row** in it to select the whole row. The row's settings are:

- **Layout:** switch to a different arrangement. Going to fewer columns moves the extra blocks into the last column, so nothing is lost.
- **Gap** between columns, and **Vertical align**: **Top**, **Middle**, or **Bottom**.
- **Mobile:** **Stack columns** (on by default) puts the columns one above the other on phones. **Reverse order** flips which one comes first.
- **Style:** a **Background** color, **Padding**, **Full width**, and **Columns as cards**.

To move a block to the next column, select it and use **Move left** or **Move right**.

## Personalizing with merge tags

A merge tag is a placeholder that Send fills in for each recipient. `@@first_name@@` becomes "Elena" for Elena and "Marcus" for Marcus.

Click **@** in the toolbar to see your organization's merge tags. They come from the fields on your constituent records, and the number next to each one is how many people have that field filled in. Click a tag to copy it, then paste it into any text, heading, button, or link.

![The Merge Tags menu open from the @ button: @@birthday@@ (6), @@donor_type@@ (12), @@email@@ (12), @@first_name@@ (12), @@id@@ (12), @@last_gift_amount@@ (12), @@last_name@@ (12)](/assets/img/howto/send_merge_tags.png)

- A low number means some people don't have that field, and they'll see a blank where the tag is. Check them in Preview before you send.
- Merge tags work in the subject line too.
- In a link, `?for=@@email@@` at the end of a report address gives each person their own [personalized link](personalized-links.md).

## Width

Most emails are 600 pixels wide, the width that suits the most inboxes. To change it, click **Resize editor** in the toolbar, drag the handles (anywhere from 400 to 1200 pixels), and click **Confirm Size**. Templates you save keep their width.

## Drafts

Every email is a draft that saves itself a few seconds after you change something. A new one is called **Untitled draft** until you click its name in the toolbar and rename it.

Drafts are shared with everyone in your organization. Open **Drafts** in the sidebar to switch between them or pick one up later.

![The Drafts tab: Compose new message, Search drafts, the filters All 4, Mine 3 and Not sent 2, the open draft Year-end impact update at the top, then Monthly donor welcome (Not sent, Test sent 1×) and 2026 Annual Report (Report, Not sent); under Sent from a draft, Spring Gala invitation (Sent to 342 · Dec 13, Test sent 2×) and Thank you from our team (Video, Sent to 58 · Dec 11)](/assets/img/howto/send_drafts_tab.png)

- **Find a draft:** search by name, or filter by **All**, **Mine**, or **Not sent**.
- **Read the labels:** **Video** and **Report** show where a draft started. **Sent to 342 · Dec 13** shows its last send, and **Test sent 2×** counts sends to three people or fewer. Sent drafts move down to **Sent from a draft**.
- **The ⋮ menu:** **Rename**, **Edit subject**, **Duplicate**, and **Delete**. Deleting removes the draft for everyone in your organization.

If a colleague saves the draft you have open, a banner tells you, and saving pauses so neither of you loses work. Click **Load *their* version** to switch to their copy, or **Save mine as a copy** to keep yours as a separate draft.

## Previewing

Click **Preview** in the top bar to see the email at different screen sizes, from **Widescreen** down to **Phone**. Pick a constituent in the menu at the top right to see the email with their details filled in.

![The Preview window on Phone (375px), previewing as Elena Park: the subject and sender, then the email with the heading Elena, see the difference you've made; Email Tips on the right](/assets/img/howto/send_builder_preview_phone.png)

Every email also gets a footer with your mailing address and an **Unsubscribe** link, which Send adds when it sends. And Send includes a plain-text version of the email automatically, for inboxes that don't show designs.

## Next: send it

When the email is ready, click **Review & send**. Nothing goes out until you confirm on the last step. See [Sending an email](sending-an-email.md).

## Tips

- **Keep the key message near the top.** Many people only read what's on screen when they open an email, especially on a phone.
- **Don't send one big image.** An email that's mostly images can land in spam, and nothing shows when images are off. Use real text for anything people need to read, and add alt text to every image.
- **Use one main button.** A single clear call to action, like **Give** or **Read the report**, gets more clicks than several competing ones.
- **Check on a phone.** Use **Preview** at **Phone** size, especially after building columns.
