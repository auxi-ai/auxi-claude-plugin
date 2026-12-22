# Ribbon features

Read this when the request is not covered by a dedicated tool, or before you call `find_features`, `select_shapes` or `invoke_feature`.

The auxi ribbon has about 280 buttons. The dedicated tools wrap the big workflows; the rest of the ribbon is reachable only through `find_features` and `invoke_feature`. These are the everyday formatting jobs users expect auxi to do: lining shapes up, making them the same size, changing text case, adding table rows, removing shadows. **When no dedicated tool covers the request, search the features before telling the user auxi cannot do it.**

This is a helper path, not the strongest one. `invoke_feature` presses a button, and some buttons only open a window for the user to finish. That is a fine result: tell them which button it was, and its shortcut if they want it, so they can find it next time. The path also teaches the add-in, and many of these jobs are cheaper than a Darwin screen because they need no AI.

In a browser, `find_features` still searches, but `invoke_feature` and `select_shapes` need PowerPoint. Use a search there to tell the user which button to click in PowerPoint's auxi ribbon.

## The loop: find, select, invoke, check

1. **Find.** `find_features` with a short, ribbon-style query (see below). Read the Label and Description of every result and choose the one that matches the *scope* the user asked for.
2. **Confirm if it is deck-wide.** A feature "in Deck" or one that touches every slide changes the whole presentation. Say what it will do in one line and wait for a yes. Selection and slide scope need no confirmation.
3. **Select.** If the Description talks about selected shapes or objects, or about aligning, sizing, positioning, ordering or grouping, the feature acts on the current selection. Find the shape indices (`query_objects`, see `inspecting.md`), then `select_shapes`. Skip this step for features that act on a whole slide or the deck.
4. **Invoke.** `invoke_feature` with the ButtonId from the search. It presses the ribbon button, exactly as if the user had clicked it.
5. **Check.** `success` means the button was pressed. It does not mean the result is right. Read the property the feature changes (`query_objects`) and compare it with what the user asked for. If the feature opened a dialog, say so and ask the user to finish it.

## Writing a search that finds the feature

`find_features` is a keyword search over the Label and Description, not a language model. It matches whole words and their inflections (`aligning` finds Align), ignores filler words, weights Label hits above Description hits, and knows a handful of everyday phrasings. It does not know what you mean, so write the words a ribbon button would use.

- Use one to four keywords, not a sentence: `remove shadows deck`, not `can you get rid of all the shadows in my presentation`.
- Name the action and the object: `delete row`, `distribute horizontally`, `same width`, `uppercase`.
- Add the scope word when the user gave one: `deck`, `slide`, `selection`.
- If nothing fits, try a different word for the same thing before giving up: `align` or `distribute`, `remove` or `delete` or `clear`, `bigger` or `increase`, `behind` or `send to back`. Two or three differently worded searches is the standard before telling the user auxi cannot do it.

| The user says | Search for |
|---|---|
| "line these up", "centre them" | `align`, `align center` |
| "make them all the same width" | `same width` |
| "get rid of the shadows" | `remove shadows` |
| "capitals", "all caps" | `upper case` |
| "add a row" | `add row` |
| "put it behind the others" | `send to back` |
| "space them out evenly" | `distribute horizontally` |
| "make the corners rounder" | `rounded rectangles` |
| "turn the pie into a donut" | `pie doughnut` |
| "hide this slide" | `hide slide` |
| "number the pages" | `page number` |

## Scope: selection, slide, deck

Many features come in three versions that differ only in what they act on. Match the user's words to the scope, and when they did not say, ask rather than assume the deck.

| Family | On the selection | On the slide | In the deck |
|---|---|---|---|
| Shadows | Remove Shadows on Selection | Remove Shadows on Slide | Remove Shadows in Deck |
| Rounded corners | Adjust Rounded Rectangles on Selection | Adjust Rounded Rectangles on Slide | Adjust Rounded Rectangles in Deck |
| Bullets | Adjust Bullets on Selection | Adjust Bullets on Slide | Adjust Bullets in Deck |
| Charts | Transform Charts on Selection | Transform Charts on Slide | Transform Charts in Deck |
| Tables | Transform Tables on Selection | Transform Tables on Slide | Transform Tables in Deck |
| Table to shapes | Convert Selected Tables to Shapes | Convert Slide Tables to Shapes | Convert Deck Tables to Shapes |
| Chart shadows | Apply Chart Shadows on Selection | Apply Chart Shadows on Slide | Apply Chart Shadows in Deck |
| Font family | | Change Slide Font Family | Change All Text Font Family |
| Layout | | Apply Layout to Slide | Apply Layout to All Slides |

"This one", "these" and "the selected" mean the selection. "This slide" means the slide. "Everything", "all slides" and "the deck" mean the deck, which needs a confirmation first.

## Selecting shapes

Features that act on shapes work on the **current selection**, not on a shape you name. So the order is: find the indices, select them, invoke.

- Shape indices are 1-based and come from `query_objects` (the `_index` and `_slide` fields of each result). `select_shapes(shape_indices=[...], slide_index=N)` moves PowerPoint to slide N and selects those shapes. Leave `shape_indices` out to select every shape on the slide.
- If the user has already selected shapes and says "these", read their selection with `query_objects(scope="selected")` instead of choosing for them.
- **The anchor.** Alignment, sizing and swapping are relative to one shape, the anchor. `select_shapes` selects in the order you give; auxi's own setting decides whether the anchor is the first or the last shape selected (the Description says "First Shape/Last Shape"). When the choice matters ("same size as the big one"), put that shape first, say which shape you treated as the anchor, and check the result.
- A slide-level feature acts on the slide PowerPoint is showing. `select_shapes` with `slide_index` is also how you get PowerPoint onto the right slide first.

## Shapes on different slides: multi-selection mode

`select_shapes` selects shapes on one slide. When the shapes are on different slides, or inside different groups, use multi-selection mode: while it is on, every selection is **added** to a list instead of replacing the last one, and the ribbon offers only the features that work on such a list.

1. `invoke_feature("btnMultiSelectionMode")`. Its Label is "Activate Multi-Selection Mode" and it is a **toggle**: pressing it again exits the mode and clears the list.
2. `select_shapes(shape_indices=[...], slide_index=N)` for each group of shapes, one call per slide. Each call adds to the list; nothing is replaced. The first shape you select is the anchor (unless the user's auxi setting says Last Shape).
3. Find the feature (`find_features`) and invoke it. Only the features flagged `WorksInMultiSelectMode` or `OnlyInMultiSelectMode` work on the list. Align Left with shapes chosen on two slides aligns all of them to the first shape you selected.
4. **Exit the mode** with `invoke_feature("btnMultiSelectionMode")` again, even if something went wrong along the way. Left on, every click the user makes afterwards keeps adding to the list. Check the result first (`query_objects` on each slide), then exit.

Works in multi-selection mode: Adjust Angle, Align to Bottom Edge of Slide, Align to Left Edge of Slide, Align to Right Edge of Slide, Align to Top Edge of Slide, Bold, Bottom, Center, Change Icons, Clear Selection Content, Copy Position, Decrease Font Size, Delete Shapes in Multi-Selection, Edit Margins and Spacing, Enclose Icons, Highlight Text, Increase Font Size, Italic, Left, Make Same Size, Middle, Paste Position, Remove Highlight Text, Resize Selection, Right, Same Height, Same Width, Swap, Top, Underline.

Bold, Italic, Underline, Increase Font Size and Decrease Font Size work **only** in this mode. Delete Shapes in Multi-Selection deletes every shape on the list: confirm first. Edit Margins and Spacing is a settings change and is never run for you.

**Example.** "Line up the title on slide 2 with the title on slide 1 (left edges)."

1. `query_objects(type="shapes", filter_doc={}, select=["Name"], scope="slide:1")` and the same for `slide:2` to find the two titles' indices, say 1 and 1.
2. `invoke_feature("btnMultiSelectionMode")`.
3. `select_shapes(shape_indices=[1], slide_index=1)`, then `select_shapes(shape_indices=[1], slide_index=2)`.
4. `invoke_feature("btnObjectsAlignLeftSmart")`: the title on slide 2 moves to the left edge of the title on slide 1.
5. Check `Left` on both with `query_objects`, then `invoke_feature("btnMultiSelectionMode")` to exit.

## Reading a result

- The **Description** is the contract. It says what the feature acts on, and when it opens an interface: wording such as "opens", "the panel opens", "dialog", "the user can choose" means the user has to finish something in PowerPoint. After invoking, tell them what has appeared and stop; do not claim the work is done.
- `WorksInMultiSelectMode` and `OnlyInMultiSelectMode` mark the buttons that work in multi-selection mode (see "Shapes on different slides" below). A button with neither flag works on an ordinary selection.
- `Shortcut` is the keyboard shortcut. Mention it only if the user asks.
- If `invoke_feature` says the feature is not available, it is not in this user's setup or licence. Retrying cannot change that; tell them, or search for a different way.

## What the ribbon contains

Illustrative, not complete: search rather than relying on this list. Names are the ribbon Labels.

- **Align and distribute:** Align Central, Align Matrix, Left, Right, Top, Bottom, Center, Middle, Align to Left Edge of Slide, Align to Slide Center Horizontally, Distribute Horizontally, Distribute Vertically, Distribute Horizontally Without Overlapping, Increase Horizontal Spacing, Decrease Horizontal Spacing, Collate Shapes, Adjust Angle.
- **Size and position:** Make Same Size, Same Width, Same Height, Increase Width, Decrease Width, Increase Height, Decrease Height, Stretch Left, Stretch Right, Resize Selection, Copy Position, Paste Position, Copy Formatting, Paste Formatting, Swap, Swap Advanced, Send to Back, Bring to Front, Send Backward, Bring Forward, Group, Transparency.
- **Shapes:** Combine Shapes, Union Shapes, Fragment Shapes, Intersect Shapes, Subtract Shapes, Split shape, Outline Objects, Insert Rectangle, Insert Rounded Rectangle, Insert Chevron, Insert Oval, Insert Arrow, Insert Harvey Ball.
- **Text:** Autofit Text, Autofit Shape, Autofit Font Sizes, Change to Normal Case, Change to Lower Case, Change to Upper Case, Change to Title Case, Remove End Period From Text, Highlight Text, Remove Highlight Text, Split Text Box, Merge Text Boxes, Align Text Top, Align Text Middle, Align Text Bottom, Paste and Keep Text Only, Insert TextBox, Fix Slide Title, Add Item Footnote, Add Bottom Key Takeaway.
- **Tables:** Add Bottom Row, Add Top Row, Delete Bottom Row, Delete Top Row, Add Right Column, Add Left Column, Delete Right Column, Delete Left Column, Insert auxi Table, Group Into auxi Table, Unlink auxi Table, Convert Selected Tables to Shapes, Transform Cells (Header), Transform Cells (Total), Remove Cell Highlight, Align Shapes Over Tables.
- **Charts:** Insert Chart, Import Chart From Excel, Transform Pie Chart to Doughnut Chart, Apply Client Colors to Charts on Slide.
- **Look and polish:** Apply Shadow, Remove Shadows on Selection, Adjust Radius to Anchor Shape, Fix Slide Colors, Remove Margins, Shade Fill Color, Zoom In Effect.
- **Connectors and flow charts:** Connect, Connect to TextBox, Reroute Connectors, Set Connector Line to Dashed, Set Connector Line to Straight Line, Set Connector End Tip to Arrow, Swap Connector Tips, Remove Connector Arrow Tips, Start Flow Chart, Start Tree Flow Chart, Build Decision Tree.
- **Slides and deck:** Hide Selected Slide(s), Unhide Selected Slide(s), Send to Appendix, Clear Slide(s) Content, Clear Selection Content, Flip Slide Content, Flip Presentation Content, Add Page Number, Add Client Name, Remove Client Name, Insert Stamp, Remove Stamp, Slide Work Zone, Compress Images, Insert Hyperlink, Insert Picture.

## Not for this path

- **A dedicated tool exists, so use it:** Edit Colors (`get_presentation_colors`, `edit_colors`), Edit Font Families (`change_fonts`, `replace_fonts`), Checker (`checker_scan`, `checker_fix`), Insert Bios (`search_bios`), Insert Icons (`search_icons`), Super Search (`super_search`), the saved-slide and snippet libraries (`search_assets`). The ribbon version of these opens a dialog the user would have to operate; the tool does the work. Resizing and translating are Darwin screens (`darwin_resize`, `darwin_translate`; see `SKILL.md`), the more thorough AI-powered versions. The ribbon's Translate Presentation and Translate Current Slide open that same Darwin Translate screen, so there is no separate quick route for translation. The ribbon's Resize Slides is different: it is the add-in's own dialog and the quicker version. Offer Darwin Resize, and name the ribbon button when the user wants it quick or asks where it is.
- **Never run for you:** features that send, upload or change settings (Email Slide(s), Save Slide(s), Export Slide(s), the uploads, Settings, Sign In, Update, feedback and referral). `invoke_feature` refuses them. Tell the user which button to click in the auxi ribbon.
- **Gen AI features** (Labels starting "Gen AI -", such as Gen AI - Rewrite text) run an AI model over the selected text (rewrite, shorten, fix grammar, summarise). Nothing else edits the words inside a shape, so when the user wants that kind of small edit these are the route: use the feature or point them to the button. Do not open a Darwin screen for a sentence.

## Worked examples

**Same width.** "Make the three boxes on slide 4 the same width as the first one."

1. `query_objects(type="shapes", filter_doc={}, select=["Name", "Left", "Width"], scope="slide:4")`: the three boxes come back with `_index` 2, 3 and 4.
2. `find_features("same width")`: the top result is Same Width, "Resize selected shapes to match the width of the anchor shape".
3. `select_shapes(shape_indices=[2, 3, 4], slide_index=4)`: the first box is listed first, so it is the anchor.
4. `invoke_feature("btnSWidth")`: success.
5. Query the widths again; they match. Tell the user: "Done: the three boxes on slide 4 now match the width of the first."

**Deck-wide.** "Remove all the shadows."

1. `find_features("remove shadows")`: three results, on Selection, on Slide, in Deck. "All" means the deck.
2. Confirm: "That removes shadow effects from every object in the whole presentation. Go ahead?" Wait for the yes.
3. `invoke_feature("btnRemoveShadowsInDeck")`. No selection is needed. Spot-check one shape that had a shadow.

**Nothing fits.** "Animate each bullet on slide 3."

1. `find_features("animate bullets")`, then `find_features("animation")`. Neither result describes animation.
2. Tell the user plainly that auxi has no ribbon feature for this and suggest PowerPoint's own Animations tab. Do not try to improvise it with other tools.
