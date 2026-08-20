# Accessibility During Revision

Revision is the best moment to fix accessibility problems, because drafts—especially AI-generated and converted ones—arrive with the most common issues already built in. This file focuses on the repairs a revision pass should make. For the underlying requirements, consult WCAG 2.2 and the W3C tutorials listed in the [references](../references/standards-and-reading.md).

## Why Drafts Fail Accessibility

Three draft habits create most of the problems:

1. **Text as images.** AI-generated and converted decks often render text as pictures, which screen readers cannot read.
2. **No alt text.** Images are inserted for decoration or illustration and never described.
3. **Wrong reading order.** Elements are placed visually but not semantically, so a screen reader narrates the deck in the wrong sequence.

Each of these is a revision task, not a tool setting.

## The Revision-Specific Repair List

### Replace text-in-image with real text

- every title, label, and data value that matters must exist as text in the file;
- keep the image only where the visual itself is the content, and add a caption plus a text description;
- test by selecting the text with a cursor and by exporting to text.

### Write alt text for informative images

- describe what the image contributes to the slide's message, not what it looks like in general;
- mark decorative images as decorative so a screen reader skips them;
- for complex images (charts, maps, diagrams), put the full description in speaker notes or a companion text slide;
- verify alt text with a screen reader, not only by reading the field.

### Fix the reading order

- set the slide's reading order so it matches the visual sequence a sighted viewer follows;
- check that headings announce first, then the body, then captions;
- test with a screen reader on the three or four most complex slides.

### Check contrast while editing

- use a contrast checker (for example, the WebAIM contrast checker) when choosing colors;
- verify text over images; a photo background can make a headline unreadable;
- add labels or patterns to any comparison that currently uses color alone.

### Support magnification and motion

- test the deck at 200 percent magnification on the delivery device;
- remove or replace auto-advancing animations and flashing elements;
- provide captions and transcripts for embedded audio and video;
- keep the essential message in the slide body so zooming does not hide it.

## When to Add These Checks to the Revision Rounds

Accessibility repairs belong at the end of the surface round and again at the pre-delivery checklist. In a classroom, schedule the access round explicitly: learners who only see "make it accessible" at the end tend to treat it as an afterthought, while learners who run an access round after structure revision learn that accessibility changes layout, wording, and content choices.

## Practice Prompt for the Access Round

Ask learners to answer: *If a listener could not see the slides at all, would they still hear the argument?* Then ask them to prove it by exporting the deck to text or listening with a screen reader.

## Common Failure Modes

- **Alt text as a file description.** "IMG_014.jpg" or "Chart" tells the listener nothing.
- **Fixing the visible slide, not the file.** Adding a visible caption does not make text-in-image readable.
- **Accessibility as a final repair.** Contrast and layout choices made early are easier to fix than choices made at the end.
- **Testing only with the mouse.** Keyboard and screen-reader testing exposes reading order and navigation problems.
- **Assuming PDF is accessible.** A PDF needs tags and correct order; verify or provide an accessible alternative.

## When the Access Pass Is Complete

The access pass is complete when every informative image is described, every meaningful text element is real text, the reading order matches the visual order, contrast passes, magnification works, and embedded media has captions or transcripts. Record the pass in the sign-off log like any other check.
