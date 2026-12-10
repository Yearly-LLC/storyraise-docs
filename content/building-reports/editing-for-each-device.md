---
title: Editing for each device
section: Building Reports
status: draft
keywords: device, devices, per-device, desktop, tablet, mobile, phone, pdf, print, device switch, responsive, override, different on mobile, mobile only, tablet only, reset, inherit, same on all devices, edit on desktop, column order, show on, control visibility, hidden on mobile
last_reviewed: 2026-12-09
---

# Editing for each device

Your report can look different on Desktop, Tablet, Mobile, and in the PDF. The words, photos, and chart data stay the same everywhere. What you can change per device is styling and layout, such as spacing, text size, colors, and column layout, and whether a block appears at all.

<!-- TEAM REVIEW: the sidebar note says "Layout and content remain the same across devices" (rb3 app.js device_note), but layout, columns and justification are per-device (device-overrides.js OVERRIDABLE), as is Column order. Suggest the product string read "Changes here affect styling only. Content stays the same on every device." -->

## The device switch

The device switch sits in the middle of the builder's top bar: **Desktop**, **Tablet**, **Mobile**, and **PDF**. Click one to see and edit your report as it looks there.

![The device switch: Desktop selected, Tablet, Mobile showing "2 changes", PDF, and the eye button at the end](/assets/img/howto/device_switch.png)

- **Desktop** is where every device starts. Anything you don't change on another device uses the Desktop design.
- **Tablet**, **Mobile**, and **PDF** each keep their own changes. A change on one of them never affects the others.

When you select a block or element, each device button shows how many differences from Desktop that selection has there, for example **3 changes · 1 hidden**. The number includes theme defaults as well as your own edits. Hover over it to see how many are yours.

## Changing one device

1. Build your report in **Desktop** first.
2. Click **Tablet**, **Mobile**, or **PDF** in the device switch.
3. Select a block or element and change its settings in the sidebar as usual.

A note at the top of the sidebar reads **Editing Mobile** (or Tablet, or PDF) to remind you that your changes apply only to that device.

Here, a large total fits on one line on Desktop but breaks in two on a phone. A smaller Size on Mobile fixes it, and Desktop keeps its size:

<video controls preload="metadata" poster="/assets/img/howto/device-mobile-number-size-poster.jpg" src="/assets/img/howto/device-mobile-number-size.mp4"><track kind="captions" src="/assets/img/howto/device-mobile-number-size.en.vtt" srclang="en" label="English"></video>

And side padding that frames a quote on Desktop squeezes it to a word per line on a phone. Setting the padding to 0 on Mobile lets it read normally:

<video controls preload="metadata" poster="/assets/img/howto/device-mobile-quote-padding-poster.jpg" src="/assets/img/howto/device-mobile-quote-padding.mp4"><track kind="captions" src="/assets/img/howto/device-mobile-quote-padding.en.vtt" srclang="en" label="English"></video>

A few settings are the same on every device, such as the typeface. On Tablet, Mobile, and PDF these show **Same on all devices**. Click **Edit on Desktop** to switch back and change them there.

![Text Type and Font settings on Mobile, each locked with "Same on all devices" and an Edit on Desktop link](/assets/img/howto/device_same_on_all_devices.png)

## Undoing a device's changes

To remove a selection's changes on the current device, click **Reset** in the note at the top of the sidebar. It reads **Reset all** when elements inside the selection have changes too, and clears those as well. The selection then matches Desktop on that device.

![The sidebar note on Mobile: "Editing Mobile", the change count "2 changes", and the Reset link](/assets/img/howto/device_note_reset.png)

To undo one setting, clear the field or choose **Inherit**. Either way, that setting goes back to the Desktop value.

## Column order

On Tablet, Mobile, or the PDF you can move a column to the front or back when columns sit side by side:

1. Switch to **Tablet**, **Mobile**, or **PDF**.
2. Select the column you want to move, or anything inside it.
3. In **Set Formatting**, set **Column order** to **First** or **Last**. **Normal** puts it back.

![The Column order row in Set Formatting on Mobile, with Normal, First and Last, and First selected](/assets/img/howto/device_column_order.png)

Desktop always keeps the block's original order. On Story, Letter, and Highlight blocks, use **Content Stack Order (Mobile)** instead. It's set on Desktop: on other devices it shows **Same on all devices**, so click **Edit on Desktop** to change it. Here, a Story block's photo fills the whole phone screen before any words, until it's set to **Content First**:

<video controls preload="metadata" poster="/assets/img/howto/device-story-stack-order-poster.jpg" src="/assets/img/howto/device-story-stack-order.mp4"><track kind="captions" src="/assets/img/howto/device-story-stack-order.en.vtt" srclang="en" label="English"></video>

See also [Mobile optimization](mobile-optimization.md).

<!-- TEAM REVIEW: Content Stack Order (Mobile) is locked to "Same on all devices" on Mobile, so the one setting named for Mobile can't be edited there. Consider making it editable on Mobile. -->


## Hiding content on a device

1. Select the block or element.
2. Click the eye at the right end of the device switch.
3. Turn off each device where it shouldn't appear.

A crossed-out eye then marks those devices in the switch. This is the same setting as **Control Visibility** in the sidebar.

![The Show this block on popover with Mobile switched off and tagged Hidden; Mobile in the switch has a crossed-out eye](/assets/img/howto/device_show_on_popover.png)

### Finding hidden content

On a device where something is hidden, the builder still shows you where it is:

- **A hidden block** stays on the canvas under a hatched overlay tagged **Block hidden on Mobile** (or Tablet, or Desktop). You can select it and edit it as usual.

![A block on Mobile under a hatched overlay, tagged "Block hidden on Mobile"](/assets/img/howto/device_hidden_block.png)

- **A hidden element** is taken out, and a dashed line with its name marks where it was. The sidebar note also lists it, for example **Button "Make a Contribution" is hidden here · Select**. Click the dashed line, or **Select**, and the device switch moves to the next device where the element shows, with it selected and ready to edit.

<video controls preload="metadata" poster="/assets/img/howto/device-hidden-element-poster.jpg" src="/assets/img/howto/device-hidden-element.mp4"><track kind="captions" src="/assets/img/howto/device-hidden-element.en.vtt" srclang="en" label="English"></video>

### Different content on different devices

To show *different* content on a device, duplicate the block. Then hide one copy on Mobile and the other on Desktop, Tablet, and PDF.

## Editing the PDF

**PDF** shows your Desktop layout with lines marking where each page ends, styled as it will print. A block hidden in the PDF appears as a slim, faded strip labelled **Hidden in PDF**, followed by where it does show, so you can still find and select it.

![A striped strip in PDF view reading "Hidden in PDF · Digital only" below a Letter block](/assets/img/howto/device_pdf_hidden_stub.png)

To check page breaks and print text sizes, open **Preview** and choose **Open PDF preview**. For exporting, see [PDF export](../distribution-and-engagement/pdf-export.md).

## Tips

- **Check other devices after big Desktop edits.** Every device starts from Desktop, so a Desktop change can shift how your Tablet or Mobile changes look.
- **Republish when you're done.** Device changes reach your live report only after you republish.
- **Test on a real phone and tablet.** Open the published link on your own devices before you send it.

## Related

- [Mobile optimization](mobile-optimization.md)
- [PDF export](../distribution-and-engagement/pdf-export.md)
