# OpusPages release notes

What changed in each version, newest first. All versions are Beta. Join the beta at [opusnex.us](https://opusnex.us).

## v0.1.7 Beta (2026-12-05)

### Fixed

1. Some PDFs still opened blank until Prepare form or a zoom redrew the page. These PDFs leave out a common font (often Arial). OpusPages asked Windows for its copy the first time it drew the page, and that request could stall, so the first draw never finished. OpusPages now uses the matching fonts that ship with it (Liberation Sans has the same letter widths as Arial), so nothing waits on Windows.
2. The bundled fonts and character maps were never actually loading, because their address was relative to the wrong folder. They now load, which also helps PDFs in Chinese, Japanese and Korean that rely on character maps.

### Added

1. Safety net: a page that is still drawing after 4 seconds is cancelled and drawn again once.

## v0.1.6 Beta (2026-12-05)

### Fixed

1. Some PDFs opened with no text on the page until something made the pages redraw (opening Prepare form or zooming). On Windows the first draw could happen before the PDF's fonts were ready. OpusPages now redraws a page once its fonts finish loading.
2. Placing a Checkbox in Prepare form with a single click put the box's left edge at the click, so it landed about 7 points to the right of where you aimed. The box is now centered on the click.

### Added

1. Find fields reads answer marks that are typed as characters, not only drawn shapes:
   1. Printed circles (a typed O, ○ or ◯, or a small drawn circle) become pick-one rows, with the column headings above as the choices (YES, NO). Choosing one fills a dot inside the printed circle.
   2. Rows of numbers to circle (0 1 2 3) become pick-one rows. Choosing one draws a ring around the number, so the saved PDF looks circled by hand. Numbers inside a sentence are left alone.
   3. Underscore lines (Child's name: ______) become text boxes named by the label before them. A Date label makes a date field.
2. Lettered sub-items get their own names (Q9a, Q9b) instead of sharing the main question's name.
3. Tables printed side by side keep their rows apart, each named by the label in its own column.
4. Clicking with the Checkbox field type near a printed circle, number or box snaps the field onto it, and it takes the matching look: a dot for a circle, a ring for a number, a normal checkbox for a box.
5. While filling, dot and ring fields show a faint dashed outline so you can see where to click, then the dot or ring once chosen. The saved PDF shows only the dot or ring, in any PDF reader.

### Notes

1. Detection was checked on a two-page screening form (15 YES/NO rows, 25 rows of 0 to 3, 5 side-by-side YES/NO rows, 5 answer lines: 50 fields) and on the Google Forms test file, which detects the same as before.

## v0.1.5 Beta (2026-10-23)

### Added

1. OpusPages registers for PDF files when installed, so it shows up in Open with and in Settings, Apps, Default apps. Right-click a PDF, choose Open with, then OpusPages. To make it the default, pick it under Choose another app with Always use this app checked, or set it in Default apps.
2. Opening a PDF from File Explorer while OpusPages is already running opens it in the running window and brings it to the front, instead of starting a second copy.

### Notes

1. Windows does not allow an app to set itself as the default, so the installer only offers OpusPages as a choice.

## v0.1.4 Beta (2026-09-28)

### Added

1. Recent list tools on the start screen. Hover a file (or tab to it) and a three-dot button appears at the right with Remove from list, Show in folder, and Delete file. Right-clicking a file opens the same menu, and the Delete key removes it from the list.
2. Remove from list only hides the file, with Undo. It comes back if you open the file again.
3. Delete file moves the file to the Recycle Bin after a confirm, so it can be restored from there.
4. Clear list beside the Recent heading hides every file in the list at once, with Undo. Your files are not touched.

### Notes

1. The Recent tools are shared with the other OpusNexus apps (`src/recent.js`), so they work the same everywhere.

## v0.1.3 Beta (2026-09-28)

### Added

1. The mark on the start screen animates: one sheet slides into place, then its top right corner folds over and stays. It plays each time the start screen opens, and shows the finished mark right away with reduced motion turned on.

## v0.1.2 Beta (2026-09-28)

One Save as, and a clearer Merge.

### Changed

1. The download button opens Save as directly (Ctrl+Shift+S too). It asks for a name, saves next to the original or in a folder you choose, and has a Pages choice: All pages (the default), Selected pages when thumbnails are selected, or Custom, such as 1-3, 5. Pages are saved in the order typed, and a range that does not fit the PDF gets a plain message before anything is saved.
2. The separate Save pages toolbar button is gone, since Save as covers it. Right-clicking thumbnails still offers Save these pages as a new PDF, which opens Save as with the selection chosen.
3. The Insert pages button is now Merge a PDF into this one, with a merge icon (two pages joining into one). Combine PDFs on the start screen uses the same icon.

## v0.1.1 Beta (2026-09-28)

Fixes from the first round of testing.

### Changed

1. Find fields gives each answer line its own text box, sitting right on the printed line, so typed text lines up with the form in every PDF reader. Before, stacked lines became one paragraph box, and readers spaced the text so it drifted off the lines. Stacked lines are numbered (Q7 Comments 1, 2, 3), only the first is marked required, and in OpusPages typing flows to the next line when one fills up. Enter or Down moves to the next line, Up and Backspace move back.
2. Save a copy asks for a name in a small box, saving next to the original, with Choose folder for anywhere else. It warns before replacing a file, and Ctrl+Shift+S opens it.
3. Save pages as a new PDF asks for a name the same way, instead of naming the file on its own.
4. The download button's hover text says Save a copy.

### Fixed

1. The Recent list on the start screen showed as plain bullets because its styles were missing. It now matches OpusType and OpusTables.
2. In dark mode, empty choice buttons on the page showed as black circles. Controls on the page now always use the light look, since pages stay white.

## v0.1.0 Beta (2026-09-28)

First release. A clean PDF app for Windows that reads, organizes, fills, signs, and marks up PDFs, and turns flat PDFs into fillable forms.

### Added

1. Start screen with Open PDF, Combine PDFs, and recent PDFs from anywhere on the PC. Nothing reopens on launch. PDFs can also be dropped on the window.
2. A page view built on pdf.js: continuous scrolling, pages drawn as they come into view, fit to width, zoom (Ctrl and the mouse wheel, Ctrl+= and Ctrl+-), and selectable text.
3. Find across every page (Ctrl+F), with matches highlighted and Enter to step through them.
4. Page thumbnails with drag to reorder, multi-select, and a right-click menu. Rotate, delete, insert pages from another PDF, and save pages as a new PDF.
5. Combine PDFs into a new file in `Documents\OpusPages`.
6. Form filling: text, paragraph, checkbox, radio, and dropdown fields, saved as standard PDF form values.
7. Prepare form, with Find fields (auto-detect) and manual placing of Text, Paragraph, Checkbox, Dropdown, and Date fields. Auto-detect turns answer lines into text boxes, rows of boxes into pick-one groups named by their row and column labels, and ovals into radio buttons, names each field after its numbered question, and marks it required when the question has an asterisk. Tested on a Google Forms printout, which it turns into 14 working fields with no cleanup.
8. Signatures: draw once, kept on this PC, placed with a click, then moved and resized.
9. Markup: highlight and underline on selected text, pen, text boxes, and sticky notes that open in any PDF reader. All movable and deletable while the file is open.
10. Undo and redo for page changes, form fields, and markup.
11. Autosave in place about 1.5 seconds after each change, with safe saving (a temp file swapped into place), plus Save a copy.
12. Password protected PDFs open read only when they can be displayed.
13. The Appearance panel from OpusType and OpusTables: System, Light, or Dark, and two-color themes.
14. A first-run tour of four cards: autosave, pages, fill and sign, and Prepare form.
15. Placeholder app icon (the O with a teal folded page) and wordmark, until the designer's files arrive.
