---
title: Images and videos
keywords: photos, stock photos, unsplash, photo credits, icons, iconify, size, shape, circle, rounded, pin to block, zoom, video fill, scale to fit, fill space, folders
section: Building Reports
status: draft
last_reviewed: 2026-12-01
---

# Images and videos

Photos and video carry the emotional weight of a report. This page covers getting media in, making it look great, and keeping it fast.

## Adding images

There are a few ways to get an image into your report:

- **Upload from your device** — click an image element and choose a file, or drag and drop straight onto the uploader.
- **Your images and logos** — every upload joins your organization's library, so teammates can reuse photos without re-uploading. In the sidebar's **Assets** tab, choose **Your images** or **Your logos**. If your team uses [brand kit folders](brand-kit.md), pick one from the **All folders** menu to narrow the list.
- **Stock photos** — in the **Assets** tab, choose **Stock photos** and search free photos from Unsplash, like *volunteers* or *campus*. Click **Load more** for more results. Each photo shows its photographer.
- **Icons** — in the **Assets** tab, choose **Icons** and search, like *heart* or *school*. On an icon inside a ready-made block, use the **Replace icon** card to search for a different one.
- **Generate with AI** — describe the image you want and let Storyraise create it. See [AI content generation](ai-content-generation.md).

Storyraise serves images through a CDN and optimizes them automatically, so you can upload high-resolution originals without slowing your report down. For the shape and size each block type expects, see [Image sizes and dimensions](image-sizes-and-dimensions.md).

### Photo credits for stock photos

Unsplash photos are free to use, and their license asks that photographers be credited. So a published page that shows an Unsplash photo gets a small **Photo credits** button at the very bottom, above "Powered by Storyraise". It opens a list of the photographers on that page, each linked to their Unsplash profile. Pages without an Unsplash photo don't show it.

The credit can't be turned off. To remove it from a page, replace the Unsplash photos on that page with your own.

## Image settings

Select an image to adjust:

- **Size** — set the width (**W**) in **px** (an exact size, which still shrinks to fit a narrower screen), **%** (a share of its column), or **auto** (the block's default size). The lock between **W** and **H** keeps the original proportions. Under the fields, Storyraise shows the size the image appears at and its original size.
- **Shape** — **Original**, **Rounded**, or **Circle**. Circle crops the image to a square first. Your uploaded file isn't changed. Fine-tune with **Corner Roundness (px)**.
- **Pin to Block** — fix the image to a spot in its block (top left, center, bottom right, and so on), with an **X offset (px)** and **Y offset (px)**. Other content stays put. **None** unpins it.
- **Shadow and margins** — depth and breathing room.

**Different sizes on tablets and phones.** Switch the top bar's **View** to tablet or phone and set a **Size** there. Until you do, the size reads **Same as Desktop**; once you have, **Use the Desktop size** puts it back. **Pin to Block** works the same way. See [Mobile optimization](mobile-optimization.md).

**Margins can go negative.** Every margin control accepts a negative value, which is how you pull an element outward or overlap it with the one above. Padding can't — a negative padding isn't a real thing — and the shorthand margin on Gallery and Stats blocks stays at zero or above, because a negative value there breaks their grid.

### Background images

For a block's background image, **Position & zoom** sets where the image sits and how far it's zoomed. Use the **−** and **+** buttons or your mouse wheel. Zoom goes below 100% (down to 10%), so you can show more of a photo than fits.

## Editing images

Storyraise includes a built-in image editor — crop, rotate, apply filters, and annotate without leaving the builder or round-tripping through other software. Select the image (or the block whose background you want to change) and click **Edit media** — the tune icon — in the settings panel.

## Adding video

1. Add a **Video** element (or a Video section for a full-page treatment).
2. Paste your video's URL — YouTube and Vimeo links work.
3. Pick an aspect ratio that fits your layout: widescreen 16:9, square 1:1, vertical 9:16, and several in between.

The video plays right inside your report. Host the file on YouTube or Vimeo (an unlisted video works fine if you don't want it discoverable there).

In a **Video** block, **Video Fill** chooses **Fill Space** (the video covers its whole area, trimming the edges if needed) or **Scale to Fit** (the whole video shows, with space around it if needed).

In a PDF, a YouTube or Vimeo video becomes a still image with a link and a QR code. See [PDF and print](../distribution-and-engagement/pdf-export.md).

## Personalizing images and video

On the **Use Data** tab of the settings panel, **Override Media** swaps a piece of media out per reader, using a merge tag rather than a fixed file. The **Use Data** tab is available on the Precision plan.

It works on images, on section backgrounds, and on video elements — for a video you can override both the file it plays and its poster frame. The static media you placed is what everyone else sees; the merge tag only takes over when the report is opened through a [personalized link](../distribution-and-engagement/personalized-links.md) and the tag resolves to a real URL.

That makes it possible to send one report where each donor sees a photo of the program they funded, or a thank-you video recorded for their region.

<!-- TEAM REVIEW: needs a screenshot of the Override Media card on the Personalize tab with a video selected. -->

## Audio and social media

Beyond images and video, you can embed:

- **Audio** — an audio player for interviews, messages, or ambient sound
- **Twitter and Facebook posts** — show real social proof inside the report
- **Anything embeddable** — the generic Embed element accepts other embeddable content

## Tips

- **Lead with people.** Faces outperform buildings and logos; choose photos of the people your work serves (with their permission).
- **One hero per section.** A single strong image beats a collage of small ones — use a Gallery section when you genuinely have a set.
- **Vertical video has a place.** The 9:16 ratio suits phone-shot footage and mobile readers.
