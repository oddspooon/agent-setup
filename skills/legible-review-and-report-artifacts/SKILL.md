---
name: "Legible review and report artifacts"
description: "Use whenever building a review page, report, dashboard or other visual artifact for the owner, especially one read on a phone: the standard for clean, simple, minimal, highly legible layout, type, controls, working links and durable saving of responses."
---
# Legible review and report artifacts

Clean, simple, minimal, and above all legible. If the team keeps a taste file, read it first. For a new interactive flow, look at 3-5 relevant reference designs before designing, and note what makes them legible.

## Layout
- Design for a phone about 390 px wide, and check at that width before delivering, with a screenshot when possible. Use one column, at most 640 px wide on larger screens, with 20 px side padding.
- In a review, show one item at a time. Stack answers as full-width rows, never in side-by-side columns.
- By default, show only the items that still need the person's review, and count progress against that set. An option to see everything is fine.
- Put the evidence beside the answers as a short, highlighted snippet. Keep the full text behind one "Show full text" control.
- Use 16 px between answers, 32 px between sections and 16-20 px inside rows. No horizontal scrolling or fixed widths.

## Type and color
- All text is at least 17 px with a line height of at least 1.45. Titles are 26-28 px, and short answers are 20 px.
- Use the primary text color for all text, with no small grey text. Aim for 7:1 contrast and never go below 4.5:1. Support light and dark mode.
- Build hierarchy with size, weight and spacing. Use color only for evidence or a selection, and also mark a selection with words or a check.
- Say each thing once. Leave out repeated quotes, legends, on-screen keyboard hints, hashes and save-status messages.

## Controls
- Use one action area, in the normal page flow at the end of the item: the main action plus Back. Don't duplicate controls.
- Every control is at least 48 px tall and has a plain-language label.
- No floating or fixed controls, and no content under the host app's top bar. Leave room at the top on a phone, plus room for the home indicator.
- Secondary options go at the bottom of the page.

## Links and saving
- Links must work. Every link is a real `<a href="https://...">` with a full address, `target="_blank"` and `rel="noopener noreferrer"`. Page addresses shown to the reader are links to that page. Test each one by tapping it at phone width. If the host's sandbox blocks new tabs, say so, and also show the full address as selectable text so it can be copied.
- Text that isn't a link, including buttons that expand, switch views or export, must not be underlined or otherwise look like a link.
- Save responses durably. Store marks and other responses outside the browser, somewhere that survives a reload and a device switch and that the Bot can read without anyone pasting them. A file in the owner's connected cloud drive works. Browser storage alone isn't enough, so keep it only as a fallback. Show a quiet "Saved" only after the durable save succeeds, and a clear warning if it fails. Record where responses are stored and how to read them.

## Reports
- Open with the main finding in 1-2 sentences, then the details in short sections.
- On phones, turn wide tables into stacked rows or cut them to the columns that matter.
- Put sources, methods and metadata last or in a collapsed section.

## Capturing and exporting marks
- Tapping an answer marks it right, and tapping again unmarks it. Several answers can be right.
- Shuffle answers and hide which system produced them. Hide AI reviewers' verdicts until the person has marked that item, or leave them out.
- When editing an existing page, keep the same storage key and data shape so earlier marks survive.
- Export the marks as plain text, one `<id> <mark>` line per marked item in the original order, in a format the project's scorer accepts. Provide a Copy button and a selectable text box. Exporting never sends anything.
- A mark can be changed or cleared at any time.
