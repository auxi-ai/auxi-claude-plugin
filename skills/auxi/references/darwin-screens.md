# Darwin screens and Image to Slide

Read this before calling a `darwin_*` tool, or when the user wants a picture, PDF, deck or report turned into slides.

## What they are

Darwin is auxi's name for its AI features. Ten are screens of the Darwin web app: generate slides, add slides, rebrand, translate, resize, sanitise, PDF to PowerPoint, fill slides, summarise and proposal. The eleventh, Image to Slide, is part of Darwin too but opens a panel of its own. The same features are reachable from the chatbot inside the PowerPoint add-in, and this connector is one more way to reach them, so "Darwin can translate the slides" is a natural thing to say.

Each `darwin_*` tool only opens its screen. The user does the work there, so you call nothing else afterwards, you never start the work for them, and you never need their file: they choose it on the screen. Name a screen the way its window is named ("Darwin Translate"), with a plain description the first time ("Darwin Translate, the translation screen"). Every one of them produces a new file; the user's original is not changed.

## Which one

| The user wants | Tool | What they bring | What they get | Not for |
|---|---|---|---|---|
| A whole new deck made from a description | `darwin_generate_slides` | A brief and/or up to 5 files (.pptx, .pdf, .docx, .xlsx); a length (8, 12 or 20 slides, or automatic) and a language; a brand if they want one | A new deck. Darwin first proposes a storyline for them to approve, then builds the slides | Finding existing slides (`super_search`); one or two slides (`darwin_add_slides`); an image or PDF they already have; slides they already have to fill |
| One slide or a few written, or built into a deck | `darwin_add_slides` | A message saying what to add (speaker notes can be asked for here too); where the screen offers it, a deck to add into | The new slides alone, or the whole deck with the new slides in place, as a new file | A whole deck (`darwin_generate_slides`) |
| The presentation in another language | `darwin_translate` | A .pptx (in PowerPoint, the open presentation); the languages; optionally a glossary and layout options | The translated .pptx. They review the translation before downloading | A single sentence or title (translate it yourself) |
| The deck restyled to a brand | `darwin_rebrand` | A .pptx (in PowerPoint, the open presentation) and a brand: a slide master they have added to Darwin | The same deck on the brand's layouts, colours and fonts; every word and number stays, and so do notes, links, sections and hidden slides. Custom shows, animations and transitions are not kept. Slides appear as they are done | A brand set up as an auxi theme (`branding.md`); one colour or font change (`deck-edits.md`). Decks over 200 slides are refused |
| A different slide size | `darwin_resize` | A .pptx (in PowerPoint, the open presentation); a size | The same deck in the new size. Slides are laid out again, so a slide may look different from the original | The deck's own current size is not offered |
| A copy safe to share | `darwin_sanitise` | A .pptx (in PowerPoint, the open presentation); what to remove | A copy with client names, logos, people, confidential figures, notes, comments and hidden slides, and file properties removed as they choose. They review every replacement before the copy is made | Cleaning typos and stray spaces (`checker_scan`) |
| A PDF turned into an editable deck | `darwin_pdf_to_powerpoint` | One PDF of 1 to 40 pages, up to 250 MB | A deck with one slide per page, every word and number kept; text, tables and charts editable; a plain layout, no brand | An image (`darwin_image_to_slide`). Do not ask them to attach the PDF: they pick it on the screen |
| A template slide repeated with different content | `darwin_fill_slides` | A template (a .pptx, and the slide to use), and content: a Word file (one section per slide), an Excel file (one row per slide), or let Darwin write it | One filled slide per section or row, as a new file; numbers are placed exactly as in the sheet | Making a new deck from a description (`darwin_generate_slides`) |
| A long deck, report or PDF boiled down | `darwin_summarise` | One source file (.pptx, .pdf, .docx or .xlsx) and up to 4 guide files; instructions, a length (5, 10 or 15 slides, or Darwin decides) and an audience; optionally a brand | A new, shorter deck | A quick readout of the open deck (`executive_summary`) |
| A proposal, a response to an RfP or a tender, a technical offer | `darwin_proposal` | A brief in words, and the RfP and any other files (addenda, CVs, a pricing sheet, past proposals), attached to the message in PowerPoint or added on the screen; one of their firm's proposal templates and a language | A proposal on the firm's template: Darwin writes the brief, offers stories, picks the team and case studies from the firm's own records, then writes each section, the user checking every step | A deck on a topic (`darwin_generate_slides`). Do not ask for the RfP: attached, it goes with `use_attached_files`; otherwise they add it on the screen |
| An image turned into an editable slide | `darwin_image_to_slide` | An image (a screenshot, a whiteboard photo, a page from a PDF) | One editable slide (below) | A description with no image (`darwin_generate_slides`). Do not ask them to paste, attach or describe the image |

Typical file limits, so you can warn a user in advance (the screen also says when a file is too big): .pptx files up to 100 MB for Generate, Add slides, Rebrand, Resize and Fill, and up to 250 MB for Translate and Sanitise; the source for Summarise and the PDF for PDF to PowerPoint up to 250 MB; other files attached to Generate up to 50 MB; Resize custom sizes between 2.54 and 142.24 cm. Old formats (.ppt, .potx, .key) must be saved as .pptx first.

## Choosing, and checking first

- **Small jobs are not Darwin's.** A sentence goes in the chat as wording the user can paste, and a small formatting job is a ribbon feature (`features.md`). A Darwin screen is for a whole deck or a whole file.
- **Generate or add.** In PowerPoint, check the open deck first: `query_objects(type="slides", filter_doc={}, select=["SlideNumber"], scope="deck")`. No deck or no slides means `darwin_generate_slides`; a deck with slides means `darwin_add_slides`. The user's own words override ("a whole deck", "one more slide"), and "the one we used last time" is a library search (`super_search`). In a browser you cannot see the deck: follow their words, and ask if they do not say.
- **An open presentation.** In PowerPoint, Translate, Rebrand, Resize and Sanitise work on the presentation that is open (they have no upload box there). Before opening one of them, run the same `query_objects` check. If it fails or returns no slides, ask the user to open the presentation first and try again. Generate, Add slides, PDF, Fill, Summarise and Proposal ask for a brief or files instead, so they do not need a deck open.

## Opening a screen with a value already filled in

Every Darwin tool but PDF to PowerPoint and Image to Slide opens its screen with the values you pass already filled in. Fill every one the user's request or the conversation settles; leave out only what nothing says, and never invent a fact. Opening it that way starts nothing: the user reads the values, changes them, and starts the work themselves.

- `darwin_generate_slides(brief=..., length=..., language=..., brand=...)`: what the deck is about (up to 600 characters), its length (`8`, `12`, `20` or `auto`), its language by name, and a brand by its name. In a browser you also pass the storyline you drafted (below).
- `darwin_add_slides(text=...)`: what they want added, up to 600 characters. `darwin_add_slides(into_deck=True)` opens it on "Into my deck" instead of "From scratch", for "add it to my deck"; the user still adds the deck on the screen.
- `darwin_translate(language=...)`: the language to translate into, by name, whenever the user named one; also `source`, `glossary` (`mine`, `company`, `off`), `numerals` (`western`, `arabic`), `masters`, `direction`, `mirror` and `keep_font_sizes` when their words say them.
- `darwin_sanitise(remove=[...], names=...)`: the kinds to remove (`client`, `logo`, `people`, `fig`, `notes`, `hidden`, `props`; all seven for a copy going outside the firm) and what names become (`label` or `none`).
- `darwin_summarise(text=..., length=..., audience=..., brand=...)`: what the summary should do, `5`, `10` or `15` slides, who it is for, and a brand by its name.
- `darwin_fill_slides(text=...)`: what the slides are filled with ("one slide per client").
- `darwin_proposal(text=..., language=..., template=..., use_attached_files=...)`: what the proposal is for (the client, what they need, the scope), up to 600 characters, which waits for the brief; the language by name; the firm's template in the user's words ("healthcare", "energy"), which the screen matches against the user's own firm's templates only (no match leaves the usual one and the screen says so); and `use_attached_files=True` when the user attached the RfP or other files to their message in PowerPoint, so they go into the brief. The user checks the template and continues.
- `darwin_rebrand(brand=...)`: the brand by its name. A name that is not one of the user's brands leaves the company's default.
- `darwin_resize(size=...)` with a named size (16:9 widescreen, 4:3 standard, A4 landscape, A4 portrait, 1:1 square), or `darwin_resize(width_cm=..., height_cm=...)` for exact dimensions in centimetres (convert inches: 1 in = 2.54 cm). Give both dimensions together, and do not pass `size` as well.

Words for `size`: "A4" alone means A4 portrait (that is how Darwin's own chat reads it, so preselect it and say landscape is on the screen), "16:9" or "widescreen" is 16:9 widescreen, "4:3" is 4:3 standard, "square" is 1:1 square. "So we can print it" points to an A4 size.

## Telling the user what to set

Pass what the tool takes (above). For a setting no tool argument covers, after the screen is open name the one or two settings their words point to, in the screen's own labels, so they do not have to hunt. Only what they said or clearly implied; never choose for them. The labels below are what the user sees.

| Screen | Settings the user's words may point to |
|---|---|
| Generate Slides | **How long?** 8, 12 (the default), 20 or Darwin decides: a target, not a limit. **Language**: English, Arabic, French, Spanish, German, Italian, Portuguese, Dutch, Turkish, Russian, Chinese (Simplified), Japanese, Korean, Hindi, Urdu, Persian, Hebrew, or Other (a language code). Who it is for and what they should decide belong in the brief. The storyline step is free; building is the charged step |
| Add Slides | Darwin decides from the words whether it is one slide or a section: a count of two or more, "a few" or "a section" makes a section (planned first, 2 to 40 slides, 4 when no count is given). **From scratch** is made on a brand; **Into my deck** takes the deck and a marker for where the slides go. A change or "try another layout" makes the slide again |
| Translate | **Into** and **From** (with no language named, an Arabic deck goes to English and any other to Arabic; both the same is refused). **Glossary**: My glossary or the Company glossary. **Advanced options**: include master slides and layouts, change content direction, output font, numerals (Western or Arabic-Indic), keep original font sizes, mirror layout. Right-to-left languages are the case for direction and mirroring |
| Rebrand | The **Brand** card. The company's default is preselected, and a brand named in the user's words may not be on the list: they pick it. A slide master (.potx, or a .pptx that is a template) can be given as the brand |
| Resize | **New size**, A4 landscape by default. For slides that do not fit as they are, they choose Split into two pages, Darwin lays it out again, or Shrink (the default). From a wide deck to portrait or square only Darwin laying it out again is offered |
| Sanitise | **What to remove**: client and company names; logos and brand marks; people's names and photos; confidential figures (replaced with ranges); speaker notes; comments and hidden slides; file properties. All but comments and hidden slides are ticked by default. For a copy going outside the firm ("share it with another client", "publicly") they will want all seven. **Replace names with**: a generic label (Client A, the default) or nothing. Text inside a picture cannot be replaced: they are asked what to do with it |
| PDF to PowerPoint | **Charts**: editable (default) or kept as pictures. **Scanned pages**: read so they are editable (the user checks the numbers) or kept as pictures. A rebuild takes minutes |
| Fill Slides | No fixed options: the user edits a sheet, one row per slide. The template is 1 to 3 slides with placeholders; content comes from a Word file, a sheet, or Darwin writes it with them |
| Summarise | **What should the summary do?** (up to 2,000 characters), **How long?** (Darwin decides, 5, 10, 15, or another number from 1 to 40), **For whom?**, and a **Brand** or the deck's own look. A guide file's own slide count wins unless they pick a number |

## What has no tool

- **Compare two versions of a deck ("what changed between v3 and v4"):** the Darwin web app has it as coming soon, so nothing opens it yet. Until it arrives, they open both versions side by side in PowerPoint.
- **Adding a slide master (a brand) to Darwin:** done in the Darwin web app under Brands, Upload a slide master (.potx or .pptx). Rebrand and the screens that use a brand need one added first, so when a user has no brand to pick, tell them that.

## What comes back

**In PowerPoint.** `success` true means the screen is open in PowerPoint's tool window: tell the user to continue there, and do not call the tool again. `success` false means nothing opened. Say why in the user's terms (their auxi licence does not include that screen; their add-in is too old or has not loaded its screens yet, and restarting PowerPoint loads them; PowerPoint is not open), offer an alternative if one fits (`find_features` for a ribbon equivalent, `super_search` for an existing slide), and do not retry.

**In a browser.** Generate Slides is a panel in the chat (below). Every other Darwin screen cannot open inside the chat yet, so its tool answers with the screen's address and a note, and the view shows a card: the screen's name, a line saying it opens in a new tab for now, and an "Open ... in a new tab" button. Where the person's organisation allows it, the screen may instead appear inside the card. Either way: tell them to use the button, say they will be asked to sign in if they are not already, do not paste the address yourself, and do not say a window or screen is open. **Say that this is temporary:** using it inside Claude is coming soon, and Image to Slide and Generate Slides already work right in the chat, so a screen that does not open in the chat is not broken and not the end of what they can do here. A value you prefilled travels with the button, so the same rules apply. In a browser the screen asks for the file itself.

**Generate Slides in a browser** opens its panel in the chat instead of a link, and you start it by drafting the storyline yourself. See the next section. The user edits your storyline in the panel, presses Generate, watches the slides appear in a rail on the left, can ask for a change to any slide in the edit panel on the right, and downloads the deck as a .pptx. Tell them to continue in the panel and call nothing else. It needs their auxi sign-in, which Claude's own sign-in stores: if the tool says auxi could not confirm it, they disconnect and reconnect the auxi connector in Claude once. It is not for adding to an existing deck (`darwin_add_slides`, which opens in a tab).

## Drafting the storyline for Generate Slides in a browser

The panel opens only on a storyline, so know what the deck should say before you call, and write the first draft yourself. When the request already says what the deck is about ("a deck on Gulf cold-chain entry for the board"), draft straight away; the user can change anything in the panel's first tab. When it does not ("generate slides"), ask the user in the chat what the storyline should be: what the deck is about, who it is for and roughly how long. Do not call the tool without a storyline: it opens nothing and tells you to ask.

Pass it as `slides`, one entry per slide, in order. Every slide is written completely, because a blank field makes a weaker slide:

- `title`: a headline that says something, not a label ("Cold-chain demand doubles by 2028", not "Market").
- `framework`: the layout idea ("2x2 matrix", "timeline", "KPI scorecard", "process flow").
- `description`: what the slide has to communicate.
- `bullets`: three or four supporting points.
- `type`: one of title, agenda, framework, data, process, quote, closing, comparison, timeline, kpi, market, org, divider, table, case-study, charter, synthesis, navigator, benchmark, scorecard, deep-dive, map. Use framework when unsure.

How long: the number they asked for; with none, about 8 to 12, and never more than 24. Start with a title slide and end with a closing or next-steps slide unless they said otherwise. Also pass `title`, `audience`, `language` (its English name, for example Arabic) and a one-sentence `summary` when you know them, and `brief` in their own words. When the deck should build on something in the conversation (a document, figures they gave you), put those facts into the bullets. After the call, say the storyline is open for them to edit and that Generate builds the slides; do not repeat the storyline back.

**What to expect.** Most screens read the file first, then work in the background with a progress view, and a large deck takes minutes. Most let the user stop a run and keep what was made. If a screen is greyed out or says the user has no seat, their plan or seat does not include it: tell them to ask their auxi administrator.

## Cost, and safety questions

- **Cost.** If the user asks, say the screen shows what it will cost before anything is charged (Translate and Sanitise show no charge). You do not know amounts.
- **Is it safe for our files?** If the user asks whether auxi or Darwin is safe for their material: say that their organisation's IT can review and control which connectors are installed, that Darwin is auxi's own service, and that auxi's privacy policy is at https://www.auxi.ai/privacy-policy. For specifics about how files are stored or processed, point them to their auxi administrator rather than guessing, and do not describe how Darwin works inside.

## Image to Slide

- **In PowerPoint:** the panel opens in PowerPoint's window. The user picks an image and converts it; the panel inserts the slide. The add-in signs the user in to the conversion service itself. If that sign-in has lapsed it shows its own sign-in window, once per PowerPoint session. If the user closes that window, the panel says auxi could not confirm their sign-in and to update the add-in and sign in to it again: tell them to sign in from the auxi ribbon and try again, and to update the add-in if no sign-in window appeared.
- **In a browser:** the panel appears in the chat and ends in a .pptx download instead of an insert. It needs the user's Claude sign-in: if it says auxi could not confirm the sign-in, they should disconnect and reconnect the auxi connector in Claude once and try again.
- **"Not available yet":** the conversion service is not set up for this deployment. Tell the user it is coming and do not retry.
- Either way, tell them to choose their image, and do not call the tool again once it has opened.

## Examples

**A screen with a prefilled value (PowerPoint).** "Make me a deck on our Q3 pricing for the board." No deck is open.

1. In PowerPoint: `darwin_generate_slides(brief="A deck on Q3 pricing for the board")`. They said what it is about, so the brief is theirs, not invented. In a browser, ask what the storyline should be if the request does not say, then draft it and pass it as `slides` (with `brief`, `title` and `audience`).
2. It answers `success`. Tell them: "Darwin Generate Slides, the screen that builds a whole deck, is open in PowerPoint. Pick your length and language there and start it; it will propose a storyline for you to approve." Call nothing else.

**Exact dimensions.** "Make the deck 25 by 14.25 centimetres."

1. Check that a presentation is open (`query_objects(type="slides", filter_doc={}, select=["SlideNumber"], scope="deck")`). Then `darwin_resize(width_cm=25, height_cm=14.25)`. For "make it A4 portrait" it is `darwin_resize(size="A4 portrait")` instead.
2. Tell them Darwin Resize is open with that size chosen and that they start it from there. The result is a new file; their deck is not changed.

**The browser flow.** A claude.ai user: "Translate this deck into French."

1. `darwin_translate()`. In a browser it answers with the screen's address, not an open window.
2. Tell them: "Darwin Translate, the translation screen, can't open inside this chat yet. That is temporary: using it right here in Claude is coming soon. For now, use the Open Darwin Translate button below to continue in a new browser tab; you will be asked to sign in if you are not already. Image to Slide and Generate Slides already work right here in the chat." You cannot see their deck in a browser, so do not describe it, and do not call the tool again.

**Image to Slide, two surfaces.** "Turn this screenshot into a slide."

1. `darwin_image_to_slide()`. Do not ask them to attach the image.
2. In PowerPoint: tell them to choose their image in the panel and that the slide is inserted into the open deck. In a browser: tell them to choose their image in the panel and that they will get a .pptx to download and open.
3. If the panel reports a sign-in problem, use the matching line under Image to Slide above, and stop.
