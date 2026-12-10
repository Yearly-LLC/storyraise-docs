---
title: AI content generation
section: Building Reports
status: draft
keywords: ai, gpt, generate, draft, write, build a block from your words, draft a block with ai, draft it, use my exact words, polish it, rewrite, keep, discard, remix
last_reviewed: 2026-12-01
---

# AI content generation

Storyraise has AI built in to help with the hardest part of any report: the blank page. Use it to build new blocks from your words and to generate imagery — then make the results your own.

## Build a block from your words

**Build a block from your words** sits at the bottom of the builder's **Blocks** panel. It writes new blocks for the section you're working on, and nothing is added until you keep it.

![The Build a block from your words card: Start from… suggestions (Thank our donors, Show our impact, Tell one person's story, Where your gift goes, Ask for a gift), Size and Goes dropdowns, a "Describe a block or paste text" box, and the Add blank block button below](/assets/img/howto/blocks_ai_draft.png)

**Describe a block**

1. Click into **Describe a block or paste text** — or pick a suggestion under **Start from…**. With a block selected, **Remix** rewrites that block instead.
2. Describe the block — for example, *"Our youth mentorship program matched 120 students with mentors this year, with 94% reporting improved confidence."*
3. Optionally set **Size** (**Auto**, **1 block**, or **A section (2-4 blocks)**) and where it **Goes**.
4. Click **Draft it**. The first time, Storyraise asks a few questions **About your organization**; answer them or click **Skip**.

**Turn your own text into blocks**

Paste a letter, a report excerpt, or bullet notes into the same box. Longer text — a few paragraphs, a list, or more than about 60 words — is treated as your own content rather than a description. Choose how to use it:

- **Use my exact words** (the default) — your sentences go in as written; only headings are added.
- **Polish it** — light edits for flow, with no new facts.

You'll see an outline of the blocks first. Click **Back** to change it, or write the blocks. Paste up to about 2,000 words at a time.

**Review the draft**

The draft appears on the page with a review bar above it:

- **Rewrite** makes it **Shorter**, **Warmer**, or **More formal**, or **Tell it what to change…**. **Back to previous version** undoes a rewrite.
- **Check** lists things to confirm, such as facts the draft took from your organization's details.
- **Phone** shows the draft at phone size. **Donor** shows it as a named donor, then as a donor with no name on file, so you can check any personalization.
- **Keep** adds the draft to your report. **Discard** throws it away.

> **Numbers come from you.** Storyraise removes any statistic, chart figure, name, or quote that isn't in what you typed or pasted, rather than invent one. If a number you expected is missing, add it to your description and draft again.

### Getting good drafts

- **Give it your numbers and names.** "We served 3,400 meals at our downtown shelter" produces a far better draft than "write about our food program."
- **One block per ask.** Describe a single topic; build the section block by block.
- **Treat it as a first draft.** The AI gets you from blank to rough; your voice and your details make it real. Always review before publishing.

## Generate images with AI

Select an image in your report and, in the right-hand panel, type what you want into **Description** (for example, *"a dog wearing an astronaut's helmet"*), then click **Generate Image**. Useful for illustrative and decorative imagery when you don't have a photo that fits.

A word of advice: for impact storytelling, real photos of your real work will always beat generated images. Use AI imagery for abstract or decorative spots, not in place of authentic photography.

## What AI can see

The AI works from what you type in your prompt and the context of your report. Prompts are processed through OpenAI's API. For questions about how AI providers handle your data, contact privacy@storyraise.com.

<!-- TEAM REVIEW: confirm we can make this privacy claim as written, and adjust to match our actual data policy (text and image generation go to OpenAI via gpt_chat_completion / gpt_image). Entry points verified 2026-12-01: block drafting is "Build a block from your words" (renamed from "Draft a block with AI" in PR #434) at the bottom of the Blocks panel (composer v2, on for every org, app.js COMPOSER_V2); the image "Generate Image" control is ungated. -->
